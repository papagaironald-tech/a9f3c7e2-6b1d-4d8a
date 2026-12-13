--[[
=====================================================================
  MCP PAINEL - SERVIDOR MCP DENTRO DO DELTA EXECUTOR (Luau)
---------------------------------------------------------------------
  Base: "meu-script-de-IA", "versionV2.0" e "test_bugs".
  Este e o script que voce executa no Delta.

  O cerebro do servidor MCP roda AQUI: protocolo JSON-RPC, ferramentas,
  senha obrigatoria, limite de IAs, expulsar/bloquear e blacklist.

  O Roblox nao aceita conexao de entrada (ninguem "entra" no celular) e
  nenhum script de executor consegue abrir uma porta. Por isso o script
  DISCA para fora, para uma PONTE que so repassa bytes. Quem manda as
  regras e este script Lua, nao a ponte.

  v2.6 - ARQUIVO UNICO: o codigo da ponte (Python, ~13 KB) vem DENTRO
  deste script. Voce nao baixa nem leva nenhum outro arquivo: o botao
  "Copiar pacote para IA" entrega a ponte pronta para a IA subir do
  lado dela, e o celular so precisa deste script (e da Tailscale, se
  for usar). Uma copia da ponte tambem e gravada em
  mcp_painel/PONTE_MCP.py, caso queira roda-la no Termux.

  v2.6: antes de conectar, o painel confere o /health da ponte (com tempo
  limite). Com a ponte compacta vai direto ao polling HTTP (sem tentar
  WebSocket) e, se nao alcancar a ponte, avisa na hora com a URL que falhou.

  v2.7: erros e incompatibilidades viram uma notificacao no topo (10 s) com
  os botoes Fechar e Copiar log; o log traz executor, capacidades, config,
  estado e eventos, e tambem e salvo em mcp_painel/ultimo_erro.txt. O botao
  Copiar pacote confirma a copia, tenta de novo e cai para uma janela de
  texto. Todos os botoes sao protegidos contra erro silencioso.

  USO RAPIDO (detalhes na aba Instrucoes do painel):
   1) Delta: execute este arquivo, SEGURE o botao "MCP" (0,3s), crie a
      senha e toque em "Copiar pacote para IA". Cole na IA.
   2) A IA sobe a ponte do lado dela e responde com a URL.
   3) Painel: URL = a que a IA mandou | Salvar -> Armar servidor.
   4) A IA fala MCP em http://127.0.0.1:8765/mcp (Bearer SUA_SENHA).

  TRANSPORTE (v2.4): reconexao com backoff, ping e watchdog no WebSocket,
  timeout em toda chamada HTTP e polling com um pedido por thread. Isto
  corrige quedas silenciosas; NAO resolve bloqueio de rede (Android,
  Tailscale, ACL): para isso existe o --doctor da ponte COMPLETA (1.3.0)

  PERSISTENCIA (v2.3): so a SENHA fica salva. URL, porta, pasta,
  limite de IAs e os extras de rede voltam ao padrao toda vez que o
  script roda. Isso evita discar para um IP antigo quando a VPN muda.

  SEGURANCA (v2.3): a SENHA e sempre obrigatoria. "Extra: so LAN" e
  "Extra: so Tailscale" vem DESLIGADOS por padrao:
  com os dois desligados o servidor e publico (qualquer IP, so senha);
  ligue um ou os dois para filtrar. Blacklist e limite de IAs sempre
  valem. Se /health abrir mas /mcp der 503, o painel nao esta armado.
  Se /health nao abrir, e rede/firewall/Tailscale, nao o Lua.
=====================================================================
]]

-- ================= SERVICOS =================
local Players = game:GetService("Players")
local HttpService = game:GetService("HttpService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local MarketplaceService = game:GetService("MarketplaceService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local player = Players.LocalPlayer
while not player do task.wait(0.1) player = Players.LocalPlayer end

-- ================= COMPATIBILIDADE COM EXECUTORES =================
local requestFn = (syn and syn.request) or (http and http.request) or http_request or request or (fluxus and fluxus.request)
local wsConnect = (syn and syn.websocket and syn.websocket.connect) or (WebSocket and WebSocket.connect) or (websocket and websocket.connect)
local writefile = writefile or (syn and syn.writefile)
local readfile = readfile or (syn and syn.readfile)
local isfile = isfile or (syn and syn.isfile)
local isfolder = isfolder or (syn and syn.isfolder)
local makefolder = makefolder or (syn and syn.makefolder)
local listfiles = listfiles or (syn and syn.listfiles)
local delfile = delfile or (syn and syn.delfile)
local setclipboard = setclipboard or (syn and syn.setclipboard) or toclipboard
local loadstr = loadstring or load

-- ================= CONFIG / ESTADO =================
local CONFIG_DIR = "mcp_painel"
local CONFIG_PATH = CONFIG_DIR .. "/config.json"
local BLACKLIST_PATH = CONFIG_DIR .. "/blacklist.json"

local CFG = {
    url = "http://127.0.0.1",
    port = 8765,
    password = "",
    lan_only = false,
    tailscale = false,
    max_ais = 5,
    folder = CONFIG_DIR .. "/arquivos",
}

local STATE = {
    armed = false,
    welcomed = false,
    fallback = false,
    link = "desarmado",
    gen = 0,
    ws = nil,
    hostIp = nil,
    hostIps = {},
    sessions = {},
    blacklist = {},
    logs = {},
    placeName = nil,
    toastToken = 0,
}

-- ================= UTILITARIOS =================
local function trim(s)
    if type(s) ~= "string" then return "" end
    return (s:gsub("^%s+", ""):gsub("%s+$", ""))
end

local function nowStr()
    local ok, d = pcall(os.date, "%H:%M:%S")
    return ok and d or "?"
end

local function timeNow()
    local ok, t = pcall(os.time)
    if ok and type(t) == "number" then return t end
    return 0
end

local function log(msg)
    local line = "[" .. nowStr() .. "] " .. tostring(msg)
    STATE.logs[#STATE.logs + 1] = line
    if #STATE.logs > 120 then table.remove(STATE.logs, 1) end
    pcall(print, "[MCP] " .. tostring(msg))
end

-- ================= DIAGNOSTICO E ERROS (v2.7) =================
-- Um unico local (limite de 200 por funcao): tudo fica dentro da tabela DIAG.
-- DIAG.report registra o erro, mostra a notificacao no topo (com botoes Fechar e
-- Copiar log) e grava mcp_painel/ultimo_erro.txt. DIAG.safe embrulha uma funcao:
-- se ela levantar erro, o erro vira relatorio em vez de sumir em silencio.
local DIAG = { errors = {}, queue = {}, lastReport = "", version = "2.7" }

function DIAG.trace(e)
    local tb = ""
    pcall(function() tb = debug.traceback("", 2) end)
    return tostring(e) .. "\n" .. tb
end

-- level: "erro" (padrao) ou "aviso". short: texto curto para a notificacao.
function DIAG.report(title, detail, level, short)
    local d = tostring(detail or "")
    local entry = {
        t = nowStr(),
        title = tostring(title or "Erro"),
        detail = d,
        level = level or "erro",
        short = short or (d:gsub("\r", ""):match("^[^\n]*") or ""),
    }
    DIAG.errors[#DIAG.errors + 1] = entry
    if #DIAG.errors > 40 then table.remove(DIAG.errors, 1) end
    pcall(log, (entry.level == "aviso" and "[AVISO] " or "[ERRO] ") .. entry.title .. ": " .. d:sub(1, 300):gsub("\n", " | "))
    if DIAG.show then
        local ok, why = pcall(DIAG.show, entry)
        if not ok then pcall(print, "[MCP] falha ao mostrar o erro: " .. tostring(why)) end
    else
        DIAG.queue[#DIAG.queue + 1] = entry
    end
    if DIAG.save then pcall(DIAG.save) end
end

function DIAG.safe(nome, fn)
    return function(...)
        local args = table.pack(...)
        local res = table.pack(xpcall(function() return fn(table.unpack(args, 1, args.n)) end, DIAG.trace))
        if not res[1] then
            DIAG.report("Erro em " .. tostring(nome), res[2])
            return nil
        end
        return table.unpack(res, 2, res.n)
    end
end

local function ensureDir()
    if not makefolder or not isfolder then return end
    pcall(function()
        if not isfolder(CONFIG_DIR) then makefolder(CONFIG_DIR) end
        if not isfolder(CFG.folder) then makefolder(CFG.folder) end
    end)
end

local function readJson(path, fallback)
    if not readfile or not isfile then return fallback end
    local ok, exists = pcall(isfile, path)
    if not ok or not exists then return fallback end
    local ok2, raw = pcall(readfile, path)
    if not ok2 or type(raw) ~= "string" or raw == "" then return fallback end
    local ok3, data = pcall(HttpService.JSONDecode, HttpService, raw)
    if not ok3 then return fallback end
    return data
end

local function writeJson(path, data)
    if not writefile then return false end
    local ok, raw = pcall(HttpService.JSONEncode, HttpService, data)
    if not ok then return false end
    ensureDir()
    local ok2 = pcall(writefile, path, raw)
    return ok2
end

local function loadAll()
    local c = readJson(CONFIG_PATH, nil)
    -- Persistencia minima (schema 3): SO a senha e reaproveitada.
    -- URL, porta, pasta, limite e extras de rede sempre voltam ao padrao
    -- a cada execucao. Assim o painel nunca disca para um IP antigo
    -- (ex.: config salva com Tailscale ligado e depois VPN desligada,
    -- ou Wi-Fi/PC diferente). Era exatamente isso que travava a conexao.
    if type(c) == "table" and type(c.password) == "string" then
        CFG.password = c.password
    end
    -- Volta TUDO ao padrao, exceto a senha lida acima.
    CFG.url = "http://127.0.0.1"
    CFG.port = 8765
    CFG.max_ais = 5
    CFG.folder = CONFIG_DIR .. "/arquivos"
    CFG.lan_only = false
    CFG.tailscale = false
    -- Limpa o config antigo (schema < 3) uma unica vez: apaga IP/porta/
    -- pasta/extras salvos e regrava apenas a senha.
    if type(c) == "table" then
        if tonumber(c.schema) ~= 3 or c.url ~= nil or c.port ~= nil
            or c.max_ais ~= nil or c.folder ~= nil
            or c.lan_only ~= nil or c.tailscale ~= nil then
            writeJson(CONFIG_PATH, { password = CFG.password, schema = 3 })
        end
    end
    local b = readJson(BLACKLIST_PATH, nil)
    if type(b) == "table" then
        STATE.blacklist = {}
        for i = 1, #b do
            local ip = tostring(b[i])
            if ip ~= "" then STATE.blacklist[#STATE.blacklist + 1] = ip end
        end
    end
end

local function saveAll()
    -- Grava APENAS a senha. Nada de IP/porta/pasta/extras: se um dia a
    -- rede mudar (VPN, Tailscale, outro PC), nao existe valor velho para
    -- atrapalhar. O resto e sempre digitado/descoberto na hora.
    writeJson(CONFIG_PATH, {
        password = CFG.password,
        schema = 3,
    })
end

local function saveBlacklist()
    writeJson(BLACKLIST_PATH, STATE.blacklist)
end

-- ================= ENDERECO =================
local function parseBase(url)
    local u = trim(url)
    if u == "" then return nil end
    local secure = false
    if u:sub(1, 8) == "https://" then secure = true; u = u:sub(9)
    elseif u:sub(1, 7) == "http://" then u = u:sub(8)
    elseif u:sub(1, 6) == "wss://" then secure = true; u = u:sub(7)
    elseif u:sub(1, 5) == "ws://" then u = u:sub(6) end
    u = u:gsub("/+$", "")
    local hostport = u:match("^([^/]+)")
    if not hostport or hostport == "" then return nil end
    local scheme = secure and "https://" or "http://"
    return {
        secure = secure,
        hostport = hostport,
        http = scheme .. hostport,
        ws = (secure and "wss://" or "ws://") .. hostport,
    }
end

local function portText()
    local n = tonumber(CFG.port)
    if not n or n < 1 or n > 65535 then n = 8765 end
    return tostring(math.floor(n))
end

local function effectiveUrl()
    local base = parseBase(CFG.url)
    if not base then return "http://127.0.0.1:" .. portText() end
    local hp = base.hostport
    -- https sem porta explicita usa a 443 (URL publica de tunel); so http recebe a porta do campo
    if not hp:match(":%d+$") and not base.secure then hp = hp .. ":" .. portText() end
    return (base.secure and "https://" or "http://") .. hp
end

-- So considera prefixo /24 de faixas privadas (LAN real).
-- 100.x (Tailscale) e IP publico ficam de fora de proposito.
local function lanPrefix(ip)
    if type(ip) ~= "string" then return nil end
    local a, b, c = ip:match("^(%d+)%.(%d+)%.(%d+)%.")
    if not a then return nil end
    a, b = tonumber(a), tonumber(b)
    local priv = (a == 10) or (a == 192 and b == 168)
        or (a == 172 and b and b >= 16 and b <= 31)
    if not priv then return nil end
    return a .. "." .. b .. "." .. c
end

local function isLoopback(ip)
    if type(ip) ~= "string" then return false end
    if ip == "::1" or ip == "localhost" then return true end
    return ip:match("^127%.") ~= nil
end

-- Faixa do Tailscale: 100.64.0.0/10 (100.64.x.x ate 100.127.x.x)
local function isTailscaleIp(ip)
    if type(ip) ~= "string" then return false end
    local a, b = ip:match("^(%d+)%.(%d+)%.")
    a, b = tonumber(a), tonumber(b)
    return a == 100 and b ~= nil and b >= 64 and b <= 127
end

local function isPrivateIp(ip)
    if type(ip) ~= "string" then return false end
    local a, b = ip:match("^(%d+)%.(%d+)%.")
    a, b = tonumber(a), tonumber(b)
    if a == 10 then return true end
    if a == 192 and b == 168 then return true end
    if a == 172 and b and b >= 16 and b <= 31 then return true end
    return false
end

-- Compara o /24 do peer com TODOS os IPs conhecidos da ponte.
-- Se a ponte nao informou nenhum IP de LAN (ex.: so 100.x), aceita
-- qualquer IP privado, para o modo LAN nao travar o usuario.
local function sameLan(peer)
    if isLoopback(peer) then return true end
    local pp = lanPrefix(peer)
    local known = false
    local function match(ip)
        local p = lanPrefix(ip)
        if p then known = true; return p == pp end
        return false
    end
    if match(STATE.hostIp or "") then return true end
    if type(STATE.hostIps) == "table" then
        for i = 1, #STATE.hostIps do
            if match(tostring(STATE.hostIps[i])) then return true end
        end
    end
    if pp == nil then return false end
    if not known then return isPrivateIp(peer) end
    return false
end

local function isBlacklisted(ip)
    for i = 1, #STATE.blacklist do
        if STATE.blacklist[i] == ip then return true end
    end
    return false
end

local function addBlacklist(ip)
    if type(ip) ~= "string" or ip == "" then return end
    if not isBlacklisted(ip) then
        STATE.blacklist[#STATE.blacklist + 1] = ip
        saveBlacklist()
    end
end

local function removeBlacklist(ip)
    for i = #STATE.blacklist, 1, -1 do
        if STATE.blacklist[i] == ip then table.remove(STATE.blacklist, i) end
    end
    saveBlacklist()
end

local function activeCount()
    local n = 0
    for _, s in pairs(STATE.sessions) do
        if not s.kicked then n = n + 1 end
    end
    return n
end

local function pruneSessions()
    local now = timeNow()
    for ip, s in pairs(STATE.sessions) do
        if (not s.kicked) and (now - (s.last or now) > 120) then
            STATE.sessions[ip] = nil
        end
    end
end

-- ================= LEITURA DO JOGO =================
local function resolvePath(path)
    if type(path) ~= "string" or trim(path) == "" then return nil end
    local cur = game
    for part in string.gmatch(path, "[^/%.]+") do
        if part == "game" or part == "Game" then
            cur = game
        elseif part == "workspace" or part == "Workspace" then
            cur = game:GetService("Workspace")
        else
            local found = nil
            local kids = cur:GetChildren()
            for i = 1, #kids do
                if kids[i].Name == part then found = kids[i]; break end
            end
            if not found then
                local low = string.lower(part)
                for i = 1, #kids do
                    if string.lower(kids[i].Name) == low then found = kids[i]; break end
                end
            end
            if not found then return nil end
            cur = found
        end
    end
    return cur
end

local function getProp(inst, name)
    local ok, v = pcall(function() return inst[name] end)
    if not ok then return nil end
    if typeof(v) == "Vector3" then
        return string.format("(%.1f, %.1f, %.1f)", v.X, v.Y, v.Z)
    elseif typeof(v) == "CFrame" then
        local p = v.Position
        return string.format("(%.1f, %.1f, %.1f)", p.X, p.Y, p.Z)
    elseif typeof(v) == "Instance" then
        return v:GetFullName()
    elseif typeof(v) == "Color3" then
        return string.format("#%02X%02X%02X", math.floor(v.R * 255 + 0.5), math.floor(v.G * 255 + 0.5), math.floor(v.B * 255 + 0.5))
    elseif type(v) == "boolean" or type(v) == "number" or type(v) == "string" then
        return v
    end
    return tostring(v)
end

local function snapshotTree(root, depthMax, limit)
    local out = {}
    local count = 0
    local function walk(inst, depth, path)
        if count >= limit then return end
        count = count + 1
        out[#out + 1] = { path = path, class = inst.ClassName, name = inst.Name }
        if depth >= depthMax then return end
        local kids = inst:GetChildren()
        for i = 1, #kids do
            if count >= limit then break end
            walk(kids[i], depth + 1, path .. "/" .. kids[i].Name)
        end
    end
    walk(root, 0, root.Name)
    return out
end

local function listRemotes(limit)
    limit = limit or 300
    local classes = {
        RemoteEvent = true,
        RemoteFunction = true,
        UnreliableRemoteEvent = true,
        BindableEvent = true,
        BindableFunction = true,
    }
    local roots = {
        game:GetService("ReplicatedStorage"),
        game:GetService("ReplicatedFirst"),
        game:GetService("Workspace"),
        game:GetService("StarterGui"),
    }
    local out, seen = {}, {}
    for r = 1, #roots do
        local root = roots[r]
        local list = root:GetDescendants()
        for i = 1, #list do
            local inst = list[i]
            if classes[inst.ClassName] then
                local full = inst:GetFullName()
                if not seen[full] then
                    seen[full] = true
                    out[#out + 1] = { path = full, class = inst.ClassName, name = inst.Name }
                    if #out >= limit then return out end
                end
            end
        end
    end
    return out
end

local function readObject(inst)
    local info = {
        name = inst.Name,
        class = inst.ClassName,
        path = inst:GetFullName(),
        parent = inst.Parent and inst.Parent:GetFullName() or nil,
    }
    local attrs = {}
    local okA, a = pcall(function() return inst:GetAttributes() end)
    if okA and type(a) == "table" then
        for k, v in pairs(a) do attrs[k] = tostring(v) end
    end
    if next(attrs) then info.attributes = attrs end

    if inst:IsA("BasePart") then
        info.position = getProp(inst, "Position")
        info.size = getProp(inst, "Size")
        info.anchored = getProp(inst, "Anchored")
        info.can_collide = getProp(inst, "CanCollide")
        info.transparency = getProp(inst, "Transparency")
    elseif inst:IsA("ValueBase") then
        info.value = getProp(inst, "Value")
    elseif inst:IsA("TextLabel") or inst:IsA("TextButton") or inst:IsA("TextBox") then
        info.text = getProp(inst, "Text")
        info.visible = getProp(inst, "Visible")
    elseif inst:IsA("Humanoid") then
        info.health = getProp(inst, "Health")
        info.max_health = getProp(inst, "MaxHealth")
        info.walk_speed = getProp(inst, "WalkSpeed")
        info.jump_power = getProp(inst, "JumpPower")
    elseif inst:IsA("Model") then
        info.primary_part = inst.PrimaryPart and inst.PrimaryPart:GetFullName() or nil
    elseif inst:IsA("Player") then
        info.display_name = inst.DisplayName
        info.user_id = inst.UserId
        info.team = inst.Team and inst.Team.Name or nil
    end

    local kids = inst:GetChildren()
    local names = {}
    for i = 1, #kids do
        if i > 80 then break end
        names[i] = kids[i].Name .. " [" .. kids[i].ClassName .. "]"
    end
    if #names > 0 then info.children = names end
    return info
end

local function getPlayers()
    local out = {}
    local ps = Players:GetPlayers()
    for i = 1, #ps do
        local p = ps[i]
        local row = { name = p.Name, display = p.DisplayName, user_id = p.UserId }
        if p.Team then row.team = p.Team.Name end
        local ls = p:FindFirstChild("leaderstats")
        if ls then
            local stats = {}
            for _, c in ipairs(ls:GetChildren()) do
                if c:IsA("ValueBase") then stats[c.Name] = c.Value end
            end
            row.leaderstats = stats
        end
        local ch = p.Character
        local hum = ch and ch:FindFirstChildOfClass("Humanoid")
        if hum then
            row.health = hum.Health
            row.max_health = hum.MaxHealth
        end
        local root = ch and ch:FindFirstChild("HumanoidRootPart")
        if root then row.position = getProp(root, "Position") end
        out[#out + 1] = row
    end
    return out
end

local function runLua(code)
    if type(loadstr) ~= "function" then
        return { ok = false, error = "executor sem loadstring/load" }
    end
    local fn, err = loadstr(code, "mcp_run")
    if not fn then return { ok = false, error = tostring(err) } end
    local logs = {}
    local function capture(...)
        local first = ...
        if type(first) == "string" and first:sub(1, 5) == "[MCP]" then return end   -- logs do proprio painel nao entram na saida da IA
        local parts = {}
        for i = 1, select("#", ...) do parts[#parts + 1] = tostring(select(i, ...)) end
        logs[#logs + 1] = table.concat(parts, " ")
        if #logs > 200 then table.remove(logs, 1) end
    end
    -- Gancho do print REENTRANTE: a IA pode mandar pedidos em paralelo; com o gancho antigo, duas
    -- execucoes ao mesmo tempo podiam deixar o print trocado para sempre (saida de todo o jogo engolida).
    -- Cada execucao recebe o que a sua propria thread imprime; threads filhas caem em todas as ativas.
    local hk = STATE.printHook
    if not hk then hk = { active = 0, sinks = {} }; STATE.printHook = hk end
    if hk.active == 0 then
        hk.orig = print
        hk.installed = pcall(function()
            print = function(...)
                local sink = hk.sinks[coroutine.running()]
                if sink then return sink(...) end
                local any = false
                for _, sk in pairs(hk.sinks) do sk(...); any = true end
                if not any and hk.orig then return hk.orig(...) end
            end
        end)
    end
    hk.active = hk.active + 1
    local me = coroutine.running()
    hk.sinks[me] = capture
    local ok, res = pcall(fn)
    hk.sinks[me] = nil
    hk.active = hk.active - 1
    if hk.active <= 0 then
        hk.active = 0
        if hk.installed then pcall(function() print = hk.orig end) end
    end
    local text = ""
    if #logs > 0 then text = table.concat(logs, "\n") end
    local out = { ok = ok, output = text, result = tostring(res) }
    if not ok then out.error = tostring(res) end
    return out
end

local function listScripts(limit)
    limit = limit or 200
    local out = {}
    local roots = { game:GetService("ReplicatedStorage"), game:GetService("StarterGui"), game:GetService("Workspace") }
    for r = 1, #roots do
        local list = roots[r]:GetDescendants()
        for i = 1, #list do
            local inst = list[i]
            if inst:IsA("LuaSourceContainer") then
                out[#out + 1] = { path = inst:GetFullName(), class = inst.ClassName, name = inst.Name }
                if #out >= limit then return out end
            end
        end
    end
    return out
end

local function decompileScript(inst)
    local dec = decompile or (getgenv and getgenv().decompile)
    if type(dec) ~= "function" then
        return { ok = false, error = "executor sem decompiler (funcao decompile)" }
    end
    local ok, src = pcall(dec, inst)
    if not ok then return { ok = false, error = tostring(src) } end
    src = tostring(src)
    if #src > 200000 then src = src:sub(1, 200000) .. "\n--[truncado]" end
    return { ok = true, path = inst:GetFullName(), source = src }
end

-- ================= ARQUIVOS (script mcpe / mapeamento) =================
local function safeJoin(rel)
    rel = tostring(rel or ""):gsub("\\", "/")
    rel = trim(rel)
    if rel == "" then return CFG.folder end
    if rel:find("..", 1, true) then return nil end
    if rel:sub(1, 1) == "/" then return nil end
    return CFG.folder .. "/" .. rel
end

-- ================= GUIA DA IA (vai no initialize e no recurso) =================
local AI_GUIDE = [==[
Voce e um agente de IA conectado ao servidor MCP "mcp-painel-delta".

Esse servidor roda dentro do Roblox, no cliente do jogador, via Delta
Executor. Tudo o que voce fizer acontece no cliente: leitura da arvore
do jogo, scripts, remotes, execucao de Luau e arquivos da pasta do jogo.
O servidor SEMPRE exige a senha. Alem dela, o dono pode ligar dois
filtros opcionais de rede: LAN e Tailscale. Se os dois estiverem
desligados, o servidor aceita qualquer IP com a senha correta (modo
publico). Se um deles estiver ligado, so entra quem estiver naquela
rede. A blacklist e o limite de IAs valem sempre. Se uma chamada for
recusada, pare e peca ao dono do painel; nao tente burlar. Se receber
403 de rede, a IA esta fora da LAN/tailnet permitida: peca ao dono para
ajustar os filtros (ou desligar) no painel.

FORMATO DAS RESPOSTAS
As ferramentas devolvem texto JSON. "ok": false indica erro. Em
tools/call o resultado vem em content[1].text (JSON em texto). Leia o
JSON e so entao decida o proximo passo.

FERRAMENTAS
status {}
  Estado do servidor, jogo, URL MCP, IAs e blacklist. Comece por aqui.

map_scan {path="game", depth=2, limit=400}
  Arvore de objetos a partir de "game" ou de um caminho como
  "Workspace.Mapa". depth 1..6, limit 1..2000. Aumente aos poucos.

list_remotes {limit=300}
  RemoteEvent/RemoteFunction/UnreliableRemoteEvent visiveis no cliente.

read_object {path="Workspace.Modelo.Porta"}
  Classe, propriedades, atributos e filhos. Separador e ponto.

get_players {}
  Jogadores, time, leaderstats, vida e posicao.

run_lua {code="print('oi')"}
  Executa Luau no cliente e devolve o que foi impresso. Use para acoes
  que as outras ferramentas nao cobrem. Codigo curto, sem loop infinito,
  com task.wait em loops. Teste com print antes de alterar algo.

list_scripts {limit=200}
  Script/LocalScript/ModuleScript visiveis.

decompile_script {path="ReplicatedStorage.Modulo"}
  Decompila se o executor tiver decompiler. Se falhar, use list_scripts
  e read_object.

list_files {folder=""}
read_file {path="mapa.txt"}
write_file {path="mapa.txt", content="..."}
delete_file {path="mapa.txt"}
  Arquivos ficam na pasta do jogo (mcp_painel/arquivos). Caminhos
  relativos, sem "..", sem barra inicial. Confirme antes de apagar.

list_ais {}
kick_ai {ip="192.168.0.20"}
block_ai {ip="192.168.0.20"}
unblock_ai {ip="192.168.0.20"}
get_blacklist {}
  Gerenciam outras IAs. Use apenas se o dono pedir.

FLUXO RECOMENDADO
1. status
2. map_scan depth=2 limit=400
3. list_remotes / read_object / list_scripts no que interessar
4. run_lua para agir, em passos pequenos e verificaveis
5. Ao terminar, resuma o que mudou e o que ficou pendente.

REGRAS
- Nao apague arquivos nem rode codigo destrutivo sem confirmacao.
- Respeite o limite de IAs e a blacklist; nao tente outro IP ou token.
- Prefira leituras pequenas (depth/limit baixos) para nao travar o jogo.
- Se o LINK estiver offline, pare e avise: a ponte nao esta rodando.
- Se /health abrir mas /mcp devolver 503, o painel ainda nao esta armado.
- Se a URL usada estiver 127.0.0.1, ela so vale no aparelho da ponte.
  Use uma das URLs de status.mcp_urls ou o IP 100.x da tailnet.
- Se nem /health abrir, e rede/firewall/Tailscale, nao o script Lua.
- Nao invente caminhos: confirme com map_scan ou read_object.

O guia completo tambem esta no recurso mcp://painel/guia e no botao
"Guia da IA" da aba Instrucoes do painel.
]==]

-- ================= PONTE EMBUTIDA (v2.5) =================
-- Codigo da ponte (Python 3, so biblioteca padrao). Vai no "Copiar pacote
-- para IA" e e gravado em mcp_painel/PONTE_MCP.py ao iniciar.
local BRIDGE_SRC = [==[
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
PONTE_MCP.py (compacta) - cabo entre a IA e o painel MCP do Delta.
Roda do lado da IA (PC, VPS ou ambiente do agente). So biblioteca padrao.

    python3 PONTE_MCP.py --token SENHA            (porta 8765)

O celular NAO precisa rodar nada alem do script do Delta: o painel liga
PARA ESTA ponte (polling HTTP). A senha e conferida pelo painel Lua.
IA -> POST http://127.0.0.1:PORTA/mcp  (Authorization: Bearer SENHA)
"""
import argparse
import json
import shutil
import socket
import subprocess
import sys
import threading
import time
import urllib.request
import uuid
from collections import deque
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import urlparse, parse_qs

VERSION = "min-1.2"
MAX_BODY = 8 * 1024 * 1024
TTL = 180.0


def log(*a):
    print("[ponte]", *a, file=sys.stderr, flush=True)


def now():
    return time.time()


def cip(addr):
    ip = addr[0]
    return ip[7:] if ip.startswith("::ffff:") else ip


def klass(ip):
    p = ip.split(".")
    if ip.startswith("127.") or ip == "::1":
        return "loopback"
    if len(p) == 4 and p[0].isdigit() and p[1].isdigit():
        a, b = int(p[0]), int(p[1])
        if a == 100 and 64 <= b <= 127:
            return "tailscale"
        if a == 10 or (a == 192 and b == 168) or (a == 172 and 16 <= b <= 31):
            return "lan"
        return "publico"
    return "outro"


def local_ips(ts_socket=None):
    ips = []

    def add(ip):
        if ip and ip not in ips and not ip.startswith(("0.", "127.", "169.254.")):
            ips.append(ip)

    for probe in ("8.8.8.8", "100.100.100.100"):
        s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
        try:
            s.connect((probe, 80))
            add(s.getsockname()[0])
        except OSError:
            pass
        finally:
            s.close()
    exe = shutil.which("ip")
    if exe:
        try:
            out = subprocess.run([exe, "-4", "-o", "addr", "show"], capture_output=True,
                                 text=True, timeout=2).stdout
            for line in out.splitlines():
                w = line.split()
                if "inet" in w and w.index("inet") + 1 < len(w):
                    add(w[w.index("inet") + 1].split("/")[0])
        except Exception:
            pass
    ts = shutil.which("tailscale")
    if ts:   # tambem funciona com o Tailscale em modo userspace (sem interface 100.x)
        cmd = [ts] + (["--socket", ts_socket] if ts_socket else []) + ["ip", "-4"]
        try:
            for ip in subprocess.run(cmd, capture_output=True, text=True, timeout=3).stdout.split():
                add(ip)
        except Exception:
            pass
    return ips


class Client:
    def __init__(self, name, peer):
        self.id = uuid.uuid4().hex
        self.name = name
        self.peer = peer
        self.q = deque()
        self.cond = threading.Condition()
        self.last = now()

    def alive(self):
        return now() - self.last <= TTL

    def push(self, payload):
        with self.cond:
            if len(self.q) >= 256:
                raise RuntimeError("fila do painel cheia")
            self.q.append(payload)
            self.cond.notify_all()

    def pull(self, wait):
        with self.cond:
            if not self.q:
                self.cond.wait(wait)
            self.last = now()
            return self.q.popleft() if self.q else None


class Pending:
    def __init__(self):
        self.ev = threading.Event()
        self.body = None


class Server(ThreadingHTTPServer):
    daemon_threads = True
    allow_reuse_address = True
    request_queue_size = 128

    def __init__(self, addr, token, timeout, ts_socket):
        super().__init__(addr, H)
        self.token = token
        self.mcp_timeout = timeout
        self.lock = threading.Lock()
        self.clients = {}
        self.pending = {}
        self.started = now()
        self.ts_socket = ts_socket
        self.ips = local_ips(ts_socket)
        self.ext = 0
        self.last_ext = None
        self._seen = {}
        self.hello_ok = 0
        self.hello_negado = 0
        self.ultimo_hello = None    # (ip, quando)
        self.ultimo_painel = None   # (nome, quando)

    def get_request(self):
        conn, addr = super().get_request()
        ip = cip(addr)
        if klass(ip) != "loopback" and ip not in self.ips:
            self.ext += 1
            self.last_ext = (ip, now())
            if now() - self._seen.get(ip, 0) > 60:
                self._seen[ip] = now()
                log("conexao recebida de %s (%s)" % (ip, klass(ip)))
        return conn, addr

    def active(self):
        with self.lock:
            live = [c for c in self.clients.values() if c.alive()]
            for cid in [k for k, c in self.clients.items() if not c.alive()]:
                self.clients.pop(cid, None)
        live.sort(key=lambda c: c.last, reverse=True)
        return live[0] if live else None

    def verdict(self):
        """Diz por que o painel ainda nao esta conectado. -> (nivel, texto)."""
        c = self.active()
        if c is not None:
            return "OK", "painel conectado (%s)." % c.name
        up = now() - self.started
        if self.hello_ok == 0 and self.hello_negado == 0:
            if up < 15:
                return "INFO", "ponte no ar; aguardando o painel do celular."
            return "AVISO", ("nenhum painel chegou ate esta ponte (/hello recebidos: 0). O celular nao esta "
                             "alcancando este endereco. No celular: a URL do painel deve ser a que a IA informou "
                             "(nunca 127.0.0.1), o servidor precisa estar ARMADO (LINK) e o endereco precisa ser "
                             "alcancavel de fora (Tailscale, tunel ou porta publicada).")
        if self.hello_ok == 0:
            return "AVISO", ("o celular chegou, mas a SENHA do painel e diferente da desta ponte (%d recusas)."
                             % self.hello_negado)
        ago = round(now() - self.ultimo_painel[1]) if self.ultimo_painel else -1
        return "AVISO", ("o painel conectou antes (visto ha %ds) e parou de falar: confira o LINK no celular "
                         "(Delta fechado, rede ou Tailscale)." % ago)

    def handle_error(self, request, client_address):
        exc = sys.exc_info()[1]
        if not isinstance(exc, (ConnectionError, TimeoutError)):
            log("erro:", repr(exc))


class H(BaseHTTPRequestHandler):
    protocol_version = "HTTP/1.1"
    server_version = "PonteMCP/" + VERSION
    timeout = 120

    def log_message(self, fmt, *a):
        path = (getattr(self, "path", "") or "").split("?", 1)[0]
        if path not in ("/next", "/health"):
            log(cip(self.client_address), fmt % a)

    def _read(self):
        if "chunked" in (self.headers.get("Transfer-Encoding") or "").lower():
            out = bytearray()
            while True:
                line = self.rfile.readline(65537)
                size = int(line.split(b";", 1)[0].strip() or b"x", 16)
                if size == 0:
                    while self.rfile.readline(65537) not in (b"\r\n", b"\n", b""):
                        pass
                    return bytes(out)
                if len(out) + size > MAX_BODY:
                    raise ValueError("413")
                out += self.rfile.read(size)
                self.rfile.read(2)
        n = int(self.headers.get("Content-Length") or 0)
        if n > MAX_BODY:
            self.close_connection = True
            raise ValueError("413")
        return self.rfile.read(n) if n > 0 else b""

    def _send(self, code, obj=None, raw=None):
        data = raw if raw is not None else (b"" if obj is None else json.dumps(obj).encode())
        if isinstance(data, str):
            data = data.encode("utf-8")
        self.send_response(code)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.send_header("Content-Length", str(len(data)))
        self.send_header("Access-Control-Allow-Origin", "*")
        self.end_headers()
        if data:
            self.wfile.write(data)

    def _body(self):
        try:
            return self._read()
        except ValueError as e:
            self._send(413 if str(e) == "413" else 400, {"error": "corpo invalido"})
        except Exception:
            self._send(400, {"error": "corpo invalido"})
        return None

    def _token(self):
        a = self.headers.get("Authorization") or ""
        if a.lower().startswith("bearer "):
            return a[7:].strip()
        return (self.headers.get("X-MCP-Token") or "").strip()

    def _peer(self):
        ip = cip(self.client_address)
        fwd = self.headers.get("X-Forwarded-For")
        return fwd.split(",")[0].strip() if fwd and klass(ip) == "loopback" else ip

    def do_OPTIONS(self):
        self.send_response(204)
        self.send_header("Access-Control-Allow-Origin", "*")
        self.send_header("Access-Control-Allow-Headers", "Authorization, Content-Type, X-MCP-Token, X-Client-Name")
        self.send_header("Access-Control-Allow-Methods", "GET, POST, OPTIONS")
        self.send_header("Content-Length", "0")
        self.end_headers()

    def do_GET(self):
        u = urlparse(self.path)
        s = self.server
        if u.path == "/health":
            c = s.active()
            return self._send(200, {
                "ok": True, "ponte": "PONTE_MCP.py", "versao": VERSION,
                "painel": c.name if c else None, "aguardando_painel": c is None,
                "ips": s.ips, "porta": s.server_address[1], "uptime": round(now() - s.started),
                "conexoes_externas": s.ext,
                "ultimo_externo": ({"ip": s.last_ext[0], "ha_s": round(now() - s.last_ext[1])} if s.last_ext else None),
                "hellos_ok": s.hello_ok,
                "hellos_recusados": s.hello_negado,
                "ultimo_hello": ({"ip": s.ultimo_hello[0], "ha_s": round(now() - s.ultimo_hello[1])} if s.ultimo_hello else None),
                "ultimo_painel": ({"nome": s.ultimo_painel[0], "ha_s": round(now() - s.ultimo_painel[1])} if s.ultimo_painel else None),
                "veredito": "%s: %s" % s.verdict(),
            })
        if u.path == "/next":
            q = parse_qs(u.query)
            c = s.clients.get((q.get("id") or [""])[0])
            if not c:
                return self._send(410, {"error": "cliente desconhecido; refaca /hello"})
            try:
                w = max(1.0, min(25.0, float((q.get("wait") or ["10"])[0])))
            except ValueError:
                w = 10.0
            c.last = now()
            s.ultimo_painel = (c.name, now())
            p = c.pull(w)
            if p is None:
                self.send_response(204)
                self.send_header("Content-Length", "0")
                self.end_headers()
                return
            return self._send(200, raw=p)
        if u.path == "/":
            return self._send(200, {"ponte": "PONTE_MCP.py", "versao": VERSION, "mcp": "/mcp", "health": "/health"})
        return self._send(404, {"error": "rota desconhecida"})

    def do_POST(self):
        path = urlparse(self.path).path.rstrip("/")
        s = self.server
        raw = self._body()
        if raw is None:
            return
        if path == "/hello":
            try:
                d = json.loads(raw.decode("utf-8") or "{}")
            except Exception:
                return self._send(400, {"error": "json invalido"})
            if not isinstance(d, dict) or d.get("token") != s.token:
                s.hello_negado += 1
                s.ultimo_hello = (self._peer(), now())
                log("hello recusado de", self._peer(), "(senha diferente)")
                return self._send(403, {"error": "senha da ponte invalida"})
            info = d.get("client") if isinstance(d.get("client"), dict) else {}
            c = Client(str(info.get("user") or "painel")[:40], cip(self.client_address))
            with s.lock:
                s.clients[c.id] = c
            s.hello_ok += 1
            s.ultimo_hello = (self._peer(), now())
            s.ultimo_painel = (c.name, now())
            log("painel conectado:", c.name, self._peer())
            return self._send(200, {"id": c.id, "clientId": c.id, "hostIp": (s.ips or ["127.0.0.1"])[0], "ips": s.ips})
        if path == "/send":
            try:
                d = json.loads(raw.decode("utf-8") or "{}")
            except Exception:
                return self._send(400, {"error": "json invalido"})
            with s.lock:
                p = s.pending.pop(str(d.get("id") or ""), None)
            if p:
                p.body = d.get("body") or ""
                p.ev.set()
            return self._send(200, {"ok": bool(p)})
        if path == "/mcp":
            if not raw:
                return self._send(400, {"jsonrpc": "2.0", "id": None, "error": {"code": -32700, "message": "corpo vazio"}})
            try:
                msg = json.loads(raw.decode("utf-8"))
                assert isinstance(msg, dict) and "method" in msg
            except Exception:
                return self._send(400, {"jsonrpc": "2.0", "id": None, "error": {"code": -32600, "message": "JSON-RPC invalido"}})
            mid = msg.get("id")
            c = s.active()
            t0 = now()
            while c is None and mid is not None and now() - t0 < 1.5:
                time.sleep(0.1)
                c = s.active()
            if c is None:
                if mid is None:
                    return self._send(202, {"ok": True})
                nivel, texto = s.verdict()
                log("MCP 503 para", self._peer(), "->", texto)
                return self._send(503, {"jsonrpc": "2.0", "id": mid, "error": {
                    "code": -32000, "message": "painel MCP offline: %s (arme o servidor no Delta e confira o LINK)" % texto}})
            eid = uuid.uuid4().hex
            env = {"type": "request", "id": eid, "peer": self._peer(), "token": self._token(),
                   "name": (self.headers.get("X-Client-Name") or self.headers.get("User-Agent") or "IA")[:40],
                   "body": raw.decode("utf-8", "replace")}
            p = Pending()
            if mid is not None:
                with s.lock:
                    s.pending[eid] = p
            try:
                c.push(json.dumps(env))
            except Exception as e:
                with s.lock:
                    s.pending.pop(eid, None)
                return self._send(502, {"jsonrpc": "2.0", "id": mid, "error": {"code": -32000, "message": "painel nao aceitou: %s" % e}})
            if mid is None:
                return self._send(202, {"ok": True})
            if not p.ev.wait(s.mcp_timeout):
                with s.lock:
                    s.pending.pop(eid, None)
                return self._send(504, {"jsonrpc": "2.0", "id": mid, "error": {"code": -32001, "message": "o painel nao respondeu a tempo"}})
            if not p.body:
                return self._send(200, {"jsonrpc": "2.0", "id": mid, "result": {"content": [{"type": "text", "text": "(sem resposta)"}], "isError": False}})
            return self._send(200, raw=p.body)
        return self._send(404, {"error": "rota desconhecida"})


def main():
    ap = argparse.ArgumentParser(description="Ponte MCP compacta (lado da IA)")
    ap.add_argument("--token", required=True, help="senha: a mesma do painel do Delta")
    ap.add_argument("--port", type=int, default=8765)
    ap.add_argument("--host", default="0.0.0.0")
    ap.add_argument("--timeout", type=float, default=120.0)
    ap.add_argument("--ts-socket", default=None, help="socket do tailscaled (modo userspace)")
    ap.add_argument("--serve", action="store_true", help="aceito por compatibilidade (e o padrao)")
    ap.add_argument("--stdio", action="store_true", help="so existe na ponte completa")
    a = ap.parse_args()
    if a.stdio:
        log("--stdio so existe na ponte COMPLETA. Aqui use HTTP: POST /mcp com Authorization: Bearer <senha>.")
        return 2
    try:
        srv = Server((a.host, a.port), a.token, a.timeout, a.ts_socket)
    except OSError as e:
        log("nao abriu %s:%d -> %s" % (a.host, a.port, e))
        info = None
        try:
            op = urllib.request.build_opener(urllib.request.ProxyHandler({}))
            with op.open("http://127.0.0.1:%d/health" % a.port, timeout=2) as r:
                info = json.loads(r.read().decode("utf-8", "replace"))
        except Exception:
            info = None
        if isinstance(info, dict) and info.get("ponte") == "PONTE_MCP.py":
            log("ja existe uma ponte (versao %s) rodando nesta porta. Encerre-a com:  pkill -f PONTE_MCP.py  e rode de novo." % info.get("versao"))
        else:
            log("a porta pode estar em uso por outro programa: tente --port com outro numero.")
        return 2
    log("ponte no ar em %s:%d (v%s)" % (a.host, a.port, VERSION))
    for ip in srv.ips:
        log("  URL para o PAINEL do celular: http://%s  porta %d   [%s]" % (ip, a.port, klass(ip)))
    if not srv.ips:
        log("  nenhum IP de rede achado: informe o endereco que o celular alcanca")
    log("  IA (mesma maquina): POST http://127.0.0.1:%d/mcp  Authorization: Bearer <senha>" % a.port)
    log("  teste: curl -s http://127.0.0.1:%d/health   (campo veredito explica o que falta)" % a.port)

    def watcher():
        while True:
            time.sleep(60)
            if srv.active() is None:
                n, t = srv.verdict()
                log("aguardando o painel ha %ds -> %s: %s" % (round(now() - srv.started), n, t))

    threading.Thread(target=watcher, daemon=True).start()
    try:
        srv.serve_forever()
    except KeyboardInterrupt:
        pass
    return 0


if __name__ == "__main__":
    sys.exit(main())
]==]

-- ================= FERRAMENTAS MCP =================
local TOOLS = {}

local function addTool(name, description, props, required, fn)
    TOOLS[#TOOLS + 1] = {
        name = name,
        description = description,
        inputSchema = { type = "object", properties = props or {}, required = required or {} },
        fn = fn,
    }
end

local function findTool(name)
    for i = 1, #TOOLS do
        if TOOLS[i].name == name then return TOOLS[i] end
    end
    return nil
end

addTool("status", "Retorna o estado do servidor MCP, do jogo e das conexoes.", {}, {}, function()
    if not STATE.placeName then
        pcall(function()
            local info = MarketplaceService:GetProductInfo(game.PlaceId)
            STATE.placeName = info and info.Name or nil
        end)
    end
    return {
        ok = true,
        armed = STATE.armed,
        link = STATE.link,
        bridge = effectiveUrl(),
        host_ip = STATE.hostIp,
        host_ips = STATE.hostIps,
        security = (function()
            local m = {}
            if CFG.lan_only then m[#m + 1] = "LAN" end
            if CFG.tailscale then m[#m + 1] = "Tailscale" end
            if #m == 0 then return "publico (somente senha)" end
            return table.concat(m, "+")
        end)(),
        public_access = (not CFG.lan_only and not CFG.tailscale),
        place = { id = game.PlaceId, name = STATE.placeName, job_id = game.JobId },
        player = player.Name,
        connected = activeCount(),
        max_ais = CFG.max_ais,
        password_set = (CFG.password ~= ""),
        lan_only = CFG.lan_only,
        tailscale = CFG.tailscale,
        folder = CFG.folder,
        mcp_url = effectiveUrl() .. "/mcp",
        mcp_urls = (function()
            local t, seen = {}, {}
            local base = parseBase(effectiveUrl())
            local scheme = "http://"
            local port = tostring(CFG.port)
            if base then
                scheme = base.secure and "https://" or "http://"
                port = base.hostport:match(":(%d+)$") or port
            end
            local function add(u)
                if not seen[u] then seen[u] = true; t[#t + 1] = u end
            end
            for i = 1, #STATE.hostIps do
                local ip = tostring(STATE.hostIps[i] or "")
                if ip ~= "" and not (base and base.secure) then add(scheme .. ip .. ":" .. port .. "/mcp") end
            end
            if #t == 0 then add(effectiveUrl() .. "/mcp") end
            return t
        end)(),
        guide = "mcp://painel/guia",
        tools = #TOOLS,
        blacklist = #STATE.blacklist,
    }
end)

addTool("map_scan", "Le um retrato da arvore do jogo (Workspace, servicos, etc.) com limite de profundidade e nos.",
    { path = { type = "string" }, depth = { type = "number" }, limit = { type = "number" } }, {},
    function(args)
        local root = game
        local p = trim(args.path or "")
        if p ~= "" and p ~= "game" and p ~= "Game" then
            root = resolvePath(p)
            if not root then return { ok = false, error = "caminho nao encontrado: " .. p } end
        end
        local depth = math.clamp(tonumber(args.depth) or 2, 1, 6)
        local limit = math.clamp(tonumber(args.limit) or 400, 1, 2000)
        return { ok = true, root = root:GetFullName(), nodes = snapshotTree(root, depth, limit) }
    end)

addTool("list_remotes", "Lista RemoteEvent, RemoteFunction e UnreliableRemoteEvent alcancaveis pelo cliente.",
    { limit = { type = "number" } }, {},
    function(args)
        return { ok = true, remotes = listRemotes(math.clamp(tonumber(args.limit) or 300, 1, 1000)) }
    end)

addTool("read_object", "Le classe, propriedades e filhos de um objeto pelo caminho (ex: Workspace.Modelo.Porta).",
    { path = { type = "string" } }, { "path" },
    function(args)
        local inst = resolvePath(args.path)
        if not inst then return { ok = false, error = "objeto nao encontrado: " .. tostring(args.path) } end
        return { ok = true, object = readObject(inst) }
    end)

addTool("get_players", "Lista jogadores, time, leaderstats, vida e posicao.", {}, {}, function()
    return { ok = true, players = getPlayers() }
end)

addTool("run_lua", "Executa um bloco Luau no cliente e devolve o resultado e o que foi impresso.",
    { code = { type = "string" } }, { "code" },
    function(args)
        local code = tostring(args.code or "")
        if trim(code) == "" then return { ok = false, error = "codigo vazio" } end
        return runLua(code)
    end)

addTool("list_scripts", "Lista Script, LocalScript e ModuleScript visiveis no cliente.",
    { limit = { type = "number" } }, {},
    function(args)
        return { ok = true, scripts = listScripts(math.clamp(tonumber(args.limit) or 200, 1, 800)) }
    end)

addTool("decompile_script", "Decompila um script pelo caminho (se o executor tiver decompiler).",
    { path = { type = "string" } }, { "path" },
    function(args)
        local inst = resolvePath(args.path)
        if not inst then return { ok = false, error = "script nao encontrado: " .. tostring(args.path) } end
        if not inst:IsA("LuaSourceContainer") then return { ok = false, error = "o objeto nao e um script" } end
        return decompileScript(inst)
    end)

addTool("list_files", "Lista arquivos da pasta do jogo (ou de uma subpasta).",
    { folder = { type = "string" } }, {},
    function(args)
        if not listfiles then return { ok = false, error = "executor sem listfiles" } end
        local dir = CFG.folder
        if trim(args.folder or "") ~= "" then
            dir = safeJoin(args.folder)
            if not dir then return { ok = false, error = "caminho invalido" } end
        end
        ensureDir()
        local ok, items = pcall(listfiles, dir)
        if not ok or type(items) ~= "table" then return { ok = false, error = "nao consegui listar: " .. dir } end
        local out = {}
        for i = 1, #items do
            local full = tostring(items[i])
            local name = full:match("([^/\\]+)$") or full
            local isdir = false
            if isfolder then
                local ok2, v = pcall(isfolder, full)
                if ok2 then isdir = v and true or false end
            end
            out[#out + 1] = { name = name, path = full, is_dir = isdir }
        end
        return { ok = true, folder = dir, files = out }
    end)

addTool("read_file", "Le um arquivo de texto da pasta do jogo.",
    { path = { type = "string" } }, { "path" },
    function(args)
        if not readfile then return { ok = false, error = "executor sem readfile" } end
        if trim(tostring(args.path or "")) == "" then return { ok = false, error = "informe o caminho do arquivo (path)" } end
        local p = safeJoin(args.path)
        if not p then return { ok = false, error = "caminho invalido" } end
        local ok, data = pcall(readfile, p)
        if not ok then return { ok = false, error = "nao consegui ler: " .. p } end
        data = tostring(data)
        if #data > 200000 then data = data:sub(1, 200000) .. "\n--[truncado]" end
        return { ok = true, path = p, content = data }
    end)

addTool("write_file", "Cria ou sobrescreve um arquivo de texto na pasta do jogo.",
    { path = { type = "string" }, content = { type = "string" } }, { "path", "content" },
    function(args)
        if not writefile then return { ok = false, error = "executor sem writefile" } end
        if trim(tostring(args.path or "")) == "" then return { ok = false, error = "informe o caminho do arquivo (path)" } end
        local p = safeJoin(args.path)
        if not p then return { ok = false, error = "caminho invalido" } end
        ensureDir()
        local ok = pcall(writefile, p, tostring(args.content or ""))
        if not ok then return { ok = false, error = "nao consegui escrever: " .. p } end
        return { ok = true, path = p, bytes = #tostring(args.content or "") }
    end)

addTool("delete_file", "Apaga um arquivo da pasta do jogo.",
    { path = { type = "string" } }, { "path" },
    function(args)
        if not delfile then return { ok = false, error = "executor sem delfile" } end
        if trim(tostring(args.path or "")) == "" then return { ok = false, error = "informe o caminho do arquivo (path)" } end
        local p = safeJoin(args.path)
        if not p then return { ok = false, error = "caminho invalido" } end
        local ok = pcall(delfile, p)
        return { ok = ok, path = p }
    end)

addTool("list_ais", "Lista as IAs que ja falaram com o servidor (IP, nome, desde, status).", {}, {}, function()
    local out = {}
    for ip, s in pairs(STATE.sessions) do
        out[#out + 1] = { ip = ip, name = s.name, since = s.since, last = s.last, calls = s.count, kicked = s.kicked and true or false }
    end
    table.sort(out, function(a, b) return (a.last or 0) > (b.last or 0) end)
    return { ok = true, ais = out, max_ais = CFG.max_ais }
end)

addTool("kick_ai", "Expulsa uma IA conectada pelo IP.",
    { ip = { type = "string" } }, { "ip" },
    function(args)
        local ip = tostring(args.ip or "")
        local s = STATE.sessions[ip]
        if not s then return { ok = false, error = "IP nao conectado: " .. ip } end
        s.kicked = true
        log("IA expulsa: " .. ip)
        return { ok = true, ip = ip }
    end)

addTool("block_ai", "Expulsa e adiciona o IP na blacklist.",
    { ip = { type = "string" } }, { "ip" },
    function(args)
        local ip = tostring(args.ip or "")
        if ip == "" then return { ok = false, error = "IP vazio" } end
        addBlacklist(ip)
        if STATE.sessions[ip] then STATE.sessions[ip].kicked = true end
        log("IP bloqueado: " .. ip)
        return { ok = true, ip = ip }
    end)

addTool("unblock_ai", "Remove um IP da blacklist.",
    { ip = { type = "string" } }, { "ip" },
    function(args)
        local ip = tostring(args.ip or "")
        removeBlacklist(ip)
        return { ok = true, ip = ip }
    end)

addTool("get_blacklist", "Retorna os IPs bloqueados.", {}, {}, function()
    return { ok = true, blacklist = STATE.blacklist }
end)

-- ================= PROTOCOLO MCP (JSON-RPC) =================
local refreshUI
local toast
local startServer
local stopServer

local function rpcError(id, code, message)
    return { jsonrpc = "2.0", id = id, error = { code = code, message = message } }
end

local dispatch
dispatch = function(body, ctx)
    local id = body.id
    local method = body.method
    local params = body.params or {}

    if method == "initialize" then
        return {
            jsonrpc = "2.0", id = id,
            result = {
                protocolVersion = "2024-11-05",
                serverInfo = { name = "mcp-painel-delta", version = "1.3.0" },
                capabilities = { tools = {}, resources = {}, prompts = {} },
                instructions = AI_GUIDE,
            },
        }
    elseif method == "notifications/initialized" or method == "initialized" or method == "notifications/cancelled" then
        return nil
    elseif method == "ping" then
        return { jsonrpc = "2.0", id = id, result = {} }
    elseif method == "tools/list" then
        local specs = {}
        for i = 1, #TOOLS do
            local t = TOOLS[i]
            specs[i] = { name = t.name, description = t.description, inputSchema = t.inputSchema }
        end
        return { jsonrpc = "2.0", id = id, result = { tools = specs } }
    elseif method == "tools/call" then
        local name = params.name
        local args = params.arguments
        if type(args) ~= "table" then args = {} end
        local t = findTool(name)
        if not t then
            return {
                jsonrpc = "2.0", id = id,
                result = { content = { { type = "text", text = "ferramenta desconhecida: " .. tostring(name) } }, isError = true },
            }
        end
        -- argumento obrigatorio ausente: erro claro (antes aparecia "nil" no meio da mensagem)
        local missing = {}
        for _, rk in ipairs(t.inputSchema.required or {}) do
            if args[rk] == nil then missing[#missing + 1] = rk end
        end
        if #missing > 0 then
            local okm, textm = pcall(HttpService.JSONEncode, HttpService,
                { ok = false, error = "argumento obrigatorio ausente: " .. table.concat(missing, ", ") })
            return { jsonrpc = "2.0", id = id, result = { content = { { type = "text", text = okm and textm or "argumento obrigatorio ausente" } }, isError = false } }
        end
        local ok, res = pcall(t.fn, args, ctx)
        if not ok then res = { ok = false, error = tostring(res) } end
        local okj, text = pcall(HttpService.JSONEncode, HttpService, res)
        if not okj then text = tostring(res) end
        return { jsonrpc = "2.0", id = id, result = { content = { { type = "text", text = text } }, isError = false } }
    elseif method == "resources/list" then
        return { jsonrpc = "2.0", id = id, result = { resources = {
            { uri = "mcp://painel/guia", name = "Guia do MCP Painel",
              description = "Instrucoes completas para a IA usar as ferramentas.",
              mimeType = "text/markdown" },
            { uri = "mcp://painel/estado", name = "Estado atual",
              description = "Status do servidor, do jogo e das conexoes.",
              mimeType = "application/json" },
        } } }
    elseif method == "resources/read" then
        local uri = tostring(params.uri or "")
        if uri == "mcp://painel/guia" then
            return { jsonrpc = "2.0", id = id, result = { contents = {
                { uri = uri, mimeType = "text/markdown", text = AI_GUIDE },
            } } }
        elseif uri == "mcp://painel/estado" then
            local t = findTool("status")
            local st = t and t.fn({}) or { ok = false, error = "status indisponivel" }
            local okj, txt = pcall(HttpService.JSONEncode, HttpService, st)
            if not okj then txt = tostring(st) end
            return { jsonrpc = "2.0", id = id, result = { contents = {
                { uri = uri, mimeType = "application/json", text = txt },
            } } }
        end
        return rpcError(id, -32602, "Recurso desconhecido: " .. uri)
    elseif method == "prompts/list" then
        return { jsonrpc = "2.0", id = id, result = { prompts = {
            { name = "guia", description = "Guia de uso das ferramentas do painel." },
        } } }
    elseif method == "prompts/get" then
        return { jsonrpc = "2.0", id = id, result = {
            description = "Guia de uso das ferramentas do painel.",
            messages = { { role = "user", content = { type = "text", text = AI_GUIDE } } },
        } }
    end
    return rpcError(id, -32601, "Metodo nao encontrado: " .. tostring(method))
end

local function authorize(peer, token, cname)
    if isBlacklisted(peer) then return false, 403, "IP na blacklist" end
    if CFG.password == "" then return false, 403, "Servidor sem senha definida" end
    if token ~= CFG.password then return false, 401, "Senha invalida" end
    -- LAN e Tailscale sao EXTRAS opcionais. Com os dois desligados o
    -- servidor fica publico, mas continua exigindo a senha acima.
    if CFG.lan_only or CFG.tailscale then
        if not isLoopback(peer) then
            local okLan = CFG.lan_only and sameLan(peer)
            local okTs = CFG.tailscale and isTailscaleIp(peer)
            if not (okLan or okTs) then
                if CFG.tailscale and not CFG.lan_only then
                    return false, 403, "IP fora da tailnet (modo Tailscale)"
                elseif CFG.lan_only and not CFG.tailscale then
                    return false, 403, "IP fora da rede local (modo LAN)"
                end
                return false, 403, "IP fora da LAN e da tailnet"
            end
        end
    end
    local s = STATE.sessions[peer]
    if s and s.kicked then return false, 403, "Sessao expulsa; rearme o servidor" end
    if not s then
        if activeCount() >= CFG.max_ais then return false, 429, "Limite de IAs atingido" end
        s = { ip = peer, name = (trim(cname) ~= "" and cname or ("IA-" .. peer)), since = nowStr(), last = timeNow(), count = 0, kicked = false }
        STATE.sessions[peer] = s
    end
    s.last = timeNow()
    s.count = (s.count or 0) + 1
    if trim(cname) ~= "" then s.name = cname end
    return true, 200, "ok"
end

local function handleEnvelope(env)
    local peer = tostring(env.peer or "desconhecido")
    local token = tostring(env.token or "")
    local cname = tostring(env.name or "")
    local raw = env.body

    local body = raw
    if type(raw) == "string" then
        local ok, dec = pcall(HttpService.JSONDecode, HttpService, raw)
        if not ok or type(dec) ~= "table" then
            return HttpService:JSONEncode(rpcError(nil, -32700, "JSON invalido"))
        end
        body = dec
    elseif type(raw) ~= "table" then
        return HttpService:JSONEncode(rpcError(nil, -32700, "Corpo vazio"))
    end

    local isNote = (body.id == nil)
    local okAuth, _, msg = authorize(peer, token, cname)
    if not okAuth then
        log("Recusado " .. peer .. ": " .. tostring(msg))
        if isNote then return nil end
        return HttpService:JSONEncode(rpcError(body.id, -32000, msg))
    end

    local resp = dispatch(body, { peer = peer, name = cname, token = token })
    if resp == nil then return nil end
    return HttpService:JSONEncode(resp)
end

-- ================= TRANSPORTE =================
do  -- escopo proprio (libera variaveis locais; limite de 200 por funcao)
-- v2.4: reconexao do WebSocket com backoff (antes, se a primeira nova
-- tentativa falhasse, nada mais tentava), ping + watchdog (conexao muda
-- por NAT/Doze/rede = conexao morta), timeout em toda chamada HTTP (um
-- request() preso congelava o polling) e cada pedido do polling roda
-- em sua propria thread.
local TRANSPORT = {
    pingEvery = 20,         -- s entre pings da aplicacao no WebSocket
    deadAfter = 70,         -- s sem NENHUMA mensagem da ponte = conexao morta
    welcomeWait = 8,        -- s esperando o "welcome" antes de cair para polling
    backoffMin = 2,         -- s: primeira espera entre tentativas
    backoffMax = 30,        -- s: teto da espera
    wsFailsToPolling = 5,   -- falhas seguidas do WebSocket ate usar polling
    httpTimeout = 30,       -- s: limite de uma chamada HTTP (o /next segura ~8 s)
}

local handleWs, wsClosed, startWebSocket, startPolling, scheduleWsRetry

local function backoffDelay(n)
    n = math.max(1, math.floor(tonumber(n) or 1))
    local d = TRANSPORT.backoffMin * (2 ^ math.min(n - 1, 6))
    if d > TRANSPORT.backoffMax then d = TRANSPORT.backoffMax end
    return d + math.random() * 1.5
end

local function wsSend(tbl)
    local ws = STATE.ws
    if not ws then return false end
    local okE, raw = pcall(HttpService.JSONEncode, HttpService, tbl)
    if not okE then return false end
    return pcall(function() ws:Send(raw) end)
end

-- Chama o tratador de pedidos da IA sem deixar um erro interno virar silencio: a IA
-- recebe um erro JSON-RPC imediato (em vez de esperar o tempo limite) e o erro vira relatorio.
local function safeHandle(e)
    local ok, resp = xpcall(handleEnvelope, function(m) return tostring(m) .. "\n" .. tostring(debug.traceback("", 2)) end, e)
    if ok then return resp end
    DIAG.report("Erro ao tratar um pedido da IA", resp)
    local id
    pcall(function() id = HttpService:JSONDecode(e.body).id end)
    local okj, out = pcall(HttpService.JSONEncode, HttpService, {
        jsonrpc = "2.0", id = id,
        error = { code = -32603, message = "erro interno do painel: " .. tostring(resp):gsub("\n.*", ""):sub(1, 200) },
    })
    return okj and out or ""
end

handleWs = function(raw, gen)
    local ok, msg = pcall(HttpService.JSONDecode, HttpService, raw)
    if not ok or type(msg) ~= "table" then return end
    local t = msg.type
    if t == "welcome" then
        STATE.welcomed = true
        STATE.wsFails = 0
        STATE.link = "conectado"
        STATE.hostIp = msg.hostIp or STATE.hostIp
        if type(msg.ips) == "table" then STATE.hostIps = msg.ips end
        log("Ponte conectada. IP da ponte: " .. tostring(STATE.hostIp or "?"))
    elseif t == "ping" then
        wsSend({ type = "pong", t = msg.t })
    elseif t == "pong" then
        -- resposta ao nosso ping: so prova que a ponte esta viva (lastRx ja foi atualizado)
    elseif t == "request" then
        task.spawn(DIAG.safe("pedido da IA (WebSocket)", function()
            local resp = safeHandle(msg)
            wsSend({ type = "response", id = msg.id, body = resp or "" })
        end))
    elseif t == "error" then
        local m = tostring(msg.message or "erro")
        log("Ponte: " .. m)
        if m:lower():find("senha", 1, true) then
            STATE.armed = false
            STATE.link = "senha da ponte recusada"
            DIAG.report("Senha recusada pela ponte", "A ponte recusou a senha do painel: ela foi iniciada com outra senha. Confira a senha e arme de novo.")
        end
    end
end

startWebSocket = function(gen)
    if not wsConnect then return false, "sem WebSocket.connect" end
    local base = parseBase(effectiveUrl())
    if not base then return false, "URL invalida" end
    local ok, ws = pcall(wsConnect, base.ws .. "/ws")
    if not ok or not ws then return false, tostring(ws) end
    if STATE.gen ~= gen or not STATE.armed then
        pcall(function() ws:Close() end)    -- desarmado enquanto conectava
        return false, "desarmado"
    end
    STATE.ws = ws
    STATE.welcomed = false
    STATE.lastRx = timeNow()
    STATE.link = "conectando"
    pcall(function()
        ws.OnMessage:Connect(function(m)
            if STATE.gen == gen and STATE.ws == ws then
                STATE.lastRx = timeNow()
                handleWs(m, gen)
            end
        end)
        ws.OnClose:Connect(function()
            if STATE.gen == gen and STATE.ws == ws then wsClosed(gen) end
        end)
    end)
    wsSend({
        type = "hello",
        token = CFG.password,
        client = { user = player.Name, placeId = game.PlaceId, jobId = game.JobId },
    })
    -- Sem "welcome" a tempo: cai para polling (ou tenta o WebSocket de novo).
    task.delay(TRANSPORT.welcomeWait, function()
        if STATE.gen == gen and STATE.armed and STATE.ws == ws and not STATE.welcomed then
            log("Ponte nao confirmou o WebSocket; usando polling.")
            STATE.ws = nil
            pcall(function() ws:Close() end)
            if requestFn then
                STATE.fallback = true
                startPolling(gen)
            else
                wsClosed(gen)
            end
        end
    end)
    -- Watchdog: ping periodico e deteccao de conexao muda.
    task.spawn(DIAG.safe("watchdog do WebSocket", function()
        local lastPing = timeNow()
        while STATE.armed and STATE.gen == gen and STATE.ws == ws do
            task.wait(2)
            if not (STATE.armed and STATE.gen == gen and STATE.ws == ws) then return end
            local t = timeNow()
            if STATE.welcomed and t - lastPing >= TRANSPORT.pingEvery then
                lastPing = t
                wsSend({ type = "ping", t = t })
            end
            local silent = t - (STATE.lastRx or t)
            if silent > TRANSPORT.deadAfter then
                log("Ponte sem sinal ha " .. tostring(silent) .. "s; reconectando.")
                STATE.ws = nil
                STATE.welcomed = false
                pcall(function() ws:Close() end)
                wsClosed(gen)
                return
            end
        end
    end))
    return true
end

wsClosed = function(gen)
    if STATE.gen ~= gen then return end
    STATE.ws = nil
    STATE.welcomed = false
    if STATE.armed and not STATE.fallback then
        scheduleWsRetry(gen)
    end
end

-- Agenda a proxima tentativa do WebSocket com espera crescente. Se a tentativa
-- falhar, agenda outra (o codigo antigo parava aqui e a ponte ficava "reconectando"
-- para sempre). Depois de muitas falhas seguidas, usa polling HTTP.
scheduleWsRetry = function(gen)
    if STATE.gen ~= gen or not STATE.armed or STATE.fallback then return end
    if STATE.retrying == gen then return end
    STATE.wsFails = (STATE.wsFails or 0) + 1
    if STATE.wsFails > TRANSPORT.wsFailsToPolling and requestFn then
        STATE.fallback = true
        log("WebSocket instavel (" .. tostring(STATE.wsFails - 1) .. " falhas); usando polling HTTP.")
        startPolling(gen)
        return
    end
    STATE.retrying = gen
    local delay = backoffDelay(STATE.wsFails)
    STATE.link = "reconectando (" .. tostring(STATE.wsFails) .. ")"
    log(string.format("Conexao caiu. Nova tentativa em %.0fs (tentativa %d).", delay, STATE.wsFails))
    task.delay(delay, function()
        if STATE.retrying == gen then STATE.retrying = nil end
        if STATE.armed and STATE.gen == gen and not STATE.ws and not STATE.fallback then
            local good, err = startWebSocket(gen)
            if not good then
                log("Falha ao reconectar: " .. tostring(err))
                scheduleWsRetry(gen)
            end
        end
    end)
end

-- Chamada HTTP com tempo limite: alguns executores nao tem timeout em request()
-- e uma rede "sumida" deixava o polling preso para sempre.
local function httpJson(method, url, body, timeout)
    if not requestFn then return nil, "executor sem request()" end
    local opts = { Url = url, Method = method, Headers = {} }
    if body ~= nil then
        local okE, raw = pcall(HttpService.JSONEncode, HttpService, body)
        if not okE then return nil, "json" end
        opts.Headers["Content-Type"] = "application/json"
        opts.Body = raw
    end
    local box = { done = false }
    task.spawn(function()
        local ok, res = pcall(requestFn, opts)
        box.ok, box.res, box.done = ok, res, true
    end)
    local limit = timeout or TRANSPORT.httpTimeout
    local t0 = os.clock()
    while not box.done and (os.clock() - t0) < limit do
        task.wait(0.1)
    end
    if not box.done then return nil, "tempo esgotado (" .. tostring(limit) .. "s)" end
    if not box.ok then return nil, tostring(box.res) end
    return box.res
end

local function resStatus(res)
    if type(res) ~= "table" then return 0, nil end
    local code = tonumber(res.StatusCode or res.status or res.Status or 0) or 0
    local body = res.Body or res.body
    return code, body
end

startPolling = function(gen)
    if not requestFn then return false, "sem request()" end
    local base = parseBase(effectiveUrl())
    if not base then return false, "URL invalida" end
    if STATE.polling == gen then return true end    -- ja existe um laco para esta geracao
    STATE.polling = gen
    task.spawn(DIAG.safe("polling HTTP", function()
        local fails = 0
        while STATE.armed and STATE.gen == gen do
            STATE.link = "conectando (polling)"
            local hello, herr = httpJson("POST", base.http .. "/hello", {
                token = CFG.password,
                client = { user = player.Name, placeId = game.PlaceId, jobId = game.JobId },
            }, 15)
            if STATE.gen ~= gen or not STATE.armed then break end   -- re-armado/desarmado enquanto esperava
            local code, body = resStatus(hello)
            local cid = nil
            if code == 200 and body then
                local ok, data = pcall(HttpService.JSONDecode, HttpService, body)
                if ok and type(data) == "table" then
                    cid = data.id or data.clientId
                    STATE.hostIp = data.hostIp or STATE.hostIp
                    if type(data.ips) == "table" then STATE.hostIps = data.ips end
                end
            end
            if code == 403 then
                STATE.link = "senha da ponte recusada"
                STATE.lastHello = "recusado (HTTP 403)"
                DIAG.report("Senha recusada pela ponte", "A ponte respondeu 403: a senha do painel e diferente da senha com que a ponte foi iniciada. Confira a senha e arme de novo.")
                STATE.polling = nil
                return
            end
            if not cid then
                fails = fails + 1
                local delay = backoffDelay(fails)
                STATE.link = "offline"
                local why = tostring(herr or code)
                if code ~= 0 and not herr then
                    why = "HTTP " .. tostring(code) .. " " .. ((tostring(body or ""):sub(1, 60)):gsub("%s+", " "))
                end
                STATE.lastHello = "falhou: " .. why
                log(string.format("Ponte offline em %s (%s). Tentando em %.0fs.", base.http, why, delay))
                if fails == 1 and STATE.warned ~= gen then
                    STATE.warned = gen
                    DIAG.report("Ponte offline", "Nao alcancei a ponte em " .. base.http .. " (" .. why .. "). Confira a URL que a IA mandou e se a ponte esta rodando.")
                end
                task.wait(delay)
            else
                fails = 0
                STATE.link = "conectado (polling)"
                STATE.lastHello = "ok (id " .. tostring(cid):sub(1, 6) .. ")"
                log("Polling conectado: " .. tostring(cid))
                while STATE.armed and STATE.gen == gen do
                    local r, err = httpJson("GET", base.http .. "/next?id=" .. cid .. "&wait=8&t=" .. tostring(timeNow()))
                    if STATE.gen ~= gen or not STATE.armed then break end -- thread velha nao suja o estado novo
                    local c, b = resStatus(r)
                    if c == 200 and b and b ~= "" then
                        STATE.link = "conectado (polling)"
                        local ok, env = pcall(HttpService.JSONDecode, HttpService, b)
                        if ok and type(env) == "table" and env.type == "request" then
                            -- cada pedido na propria thread: uma ferramenta lenta
                            -- nao pode travar o recebimento dos proximos
                            task.spawn(DIAG.safe("pedido da IA (polling)", function()
                                local resp = safeHandle(env)
                                httpJson("POST", base.http .. "/send", { id = env.id, peer = env.peer, body = resp or "" }, 15)
                            end))
                        else
                            task.wait(0.15)    -- resposta inesperada: nunca girar sem pausa
                        end
                    elseif c == 204 then
                        task.wait(0.15)
                    else
                        STATE.link = "offline"
                        log("Polling caiu: " .. tostring(err or c))
                        break
                    end
                end
                if STATE.armed and STATE.gen == gen then task.wait(backoffDelay(1)) end
            end
        end
        if STATE.polling == gen then STATE.polling = nil end
    end))
    return true
end

startServer = function()
    if CFG.password == "" then
        STATE.link = "sem senha"
        pcall(toast, "Crie uma senha antes de armar.")
        return
    end
    -- Compatibilidade: so arma se o executor consegue falar com a ponte
    if DIAG.compat then
        local okc, fatal, warns = pcall(DIAG.compat)
        if okc and type(fatal) == "table" and #fatal > 0 then
            STATE.link = "incompativel"
            DIAG.report("Incompatibilidade ao armar", table.concat(fatal, "\n"), "erro", fatal[1])
            return
        end
        if okc and type(warns) == "table" and #warns > 0 and not DIAG.warnedCompat then
            DIAG.warnedCompat = true
            DIAG.report("Compatibilidade parcial", table.concat(warns, "\n"), "aviso", warns[1])
        end
    end
    STATE.gen = STATE.gen + 1
    STATE.armed = true
    STATE.welcomed = false
    STATE.fallback = false
    STATE.wsFails = 0
    STATE.retrying = nil
    STATE.polling = nil
    STATE.lastRx = timeNow()
    STATE.sessions = {}
    STATE.link = "abrindo"
    log("Armando servidor em " .. effectiveUrl())
    local gen = STATE.gen
    task.spawn(DIAG.safe("armar servidor", function()
        -- Pre-checagem com tempo limite: wsConnect nao tem timeout e pode travar por
        -- minutos num endereco que nao responde, sem nenhuma mensagem. O /health ou
        -- responde logo ou falha logo, e diz se a ponte e a compacta (so HTTP).
        local reachable, pollingOnly = true, false
        if requestFn then
            local pb = parseBase(effectiveUrl())
            if pb then
                local pr, perr = httpJson("GET", pb.http .. "/health", nil, 6)
                local pcode, pbody = resStatus(pr)
                STATE.lastCheck = string.format("GET %s/health -> %s", pb.http, pcode == 200 and "HTTP 200" or ("falhou: " .. tostring(perr or pcode)))
                if STATE.gen ~= gen or not STATE.armed then return end
                if pcode == 200 then
                    local okj, hd = pcall(HttpService.JSONDecode, HttpService, tostring(pbody or ""))
                    if okj and type(hd) == "table" and tostring(hd.versao or ""):sub(1, 4) == "min-" then
                        pollingOnly = true
                    end
                else
                    reachable = false
                    STATE.warned = gen
                    local phost = pb.hostport:match("^([^:]+)") or ""
                    if phost == "127.0.0.1" or phost == "localhost" then
                        DIAG.report("Nenhuma ponte em 127.0.0.1", "Nada respondeu em " .. pb.http .. " (" .. tostring(perr or pcode) .. "): nao ha ponte rodando neste aparelho. Copie o pacote para a IA e use a URL que ela mandar.")
                    else
                        DIAG.report("Ponte inalcancavel", "Nao alcancei a ponte em " .. pb.http .. " (" .. tostring(perr or pcode) .. "). Confira a URL que a IA mandou e se a ponte esta rodando.")
                    end
                    -- sonda de internet (para o relatorio): separa "a ponte nao responde" de "o executor esta sem rede"
                    task.spawn(DIAG.safe("sonda de internet", function()
                        local nr, ne = httpJson("GET", "https://www.google.com/generate_204", nil, 6)
                        local nc = resStatus(nr)
                        STATE.internet = nc ~= 0 and ("HTTP " .. tostring(nc)) or ("falhou: " .. tostring(ne))
                        if DIAG.save then pcall(DIAG.save) end
                    end))
                end
            end
        end
        local ok = false
        if wsConnect and reachable and not pollingOnly then
            local good, err = startWebSocket(gen)
            if good then
                ok = true
            else
                log("WebSocket falhou: " .. tostring(err))
            end
        end
        if not ok then
            if requestFn then
                STATE.fallback = true
                startPolling(gen)
            elseif wsConnect then
                scheduleWsRetry(gen)    -- sem request(): so resta insistir no WebSocket
            else
                STATE.link = "sem transporte"
                DIAG.report("Sem transporte de rede", "Executor sem WebSocket e sem request(): nao ha como falar com a ponte.")
            end
        end
    end))
end

stopServer = function()
    STATE.armed = false
    STATE.fallback = false
    STATE.gen = STATE.gen + 1
    STATE.link = "desarmado"
    STATE.retrying = nil
    STATE.polling = nil
    STATE.wsFails = 0
    local ws = STATE.ws
    STATE.ws = nil
    if ws then pcall(function() ws:Close() end) end
    STATE.sessions = {}
    log("Servidor desarmado.")
end
end -- fim do escopo do transporte

-- ================= INTERFACE (celular deitado) =================
local C = {
    bg = Color3.fromRGB(6, 10, 19),
    panel = Color3.fromRGB(12, 19, 34),
    panel2 = Color3.fromRGB(17, 27, 48),
    field = Color3.fromRGB(8, 14, 26),
    line = Color3.fromRGB(35, 49, 76),
    text = Color3.fromRGB(229, 236, 246),
    dim = Color3.fromRGB(112, 130, 156),
    accent = Color3.fromRGB(14, 165, 233),
    accent2 = Color3.fromRGB(34, 211, 238),
    accent3 = Color3.fromRGB(139, 92, 246),
    ok = Color3.fromRGB(52, 211, 153),
    okBg = Color3.fromRGB(12, 47, 38),
    warn = Color3.fromRGB(251, 191, 36),
    danger = Color3.fromRGB(248, 113, 113),
    dangerBg = Color3.fromRGB(58, 27, 35),
    ink = Color3.fromRGB(4, 8, 16),
}
local FONT = Enum.Font.Gotham
local FONTB = Enum.Font.GothamBold
local FONTM = Enum.Font.Code

local function mk(class, props, parent)
    local inst = Instance.new(class)
    for k, v in pairs(props or {}) do inst[k] = v end
    if parent then inst.Parent = parent end
    return inst
end

local function corner(inst, r)
    return mk("UICorner", { CornerRadius = UDim.new(0, r) }, inst)
end

local function stroke(inst, color, transparency, thickness)
    return mk("UIStroke", {
        Color = color or C.line,
        Transparency = transparency == nil and 0.4 or transparency,
        Thickness = thickness or 1,
        ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
    }, inst)
end

local function label(parent, text, x, y, w, h, size, color, bold)
    local lbl = mk("TextLabel", {
        BackgroundTransparency = 1,
        Position = UDim2.fromOffset(x, y),
        Size = UDim2.fromOffset(w, h),
        Text = text,
        TextColor3 = color or C.dim,
        Font = bold and FONTB or FONT,
        TextSize = size or 12,
        TextXAlignment = Enum.TextXAlignment.Left,
        TextYAlignment = Enum.TextYAlignment.Center,
        TextWrapped = true,
        ZIndex = 4,
    }, parent)
    if bold and color == C.accent2 then
        local bar = mk("Frame", {
            Position = UDim2.fromOffset(-9, 3),
            Size = UDim2.fromOffset(3, 11),
            BackgroundColor3 = C.accent2,
            BorderSizePixel = 0,
            ZIndex = 5,
        }, lbl)
        corner(bar, 2)
        mk("UIGradient", { Color = ColorSequence.new(C.accent2, C.accent3), Rotation = 90 }, bar)
    end
    return lbl
end

local BTN_BASE = {}

local function button(parent, text, x, y, w, h, bg, fg)
    local base = bg or C.panel2
    local b = mk("TextButton", {
        Position = UDim2.fromOffset(x, y),
        Size = UDim2.fromOffset(w, h),
        BackgroundColor3 = base,
        BorderSizePixel = 0,
        Text = text,
        TextColor3 = fg or C.text,
        Font = FONTB,
        TextSize = 12,
        AutoButtonColor = false,
        ZIndex = 5,
    }, parent)
    BTN_BASE[b] = base
    corner(b, 10)
    mk("UIGradient", {
        Color = ColorSequence.new(Color3.new(1, 1, 1), Color3.fromRGB(206, 219, 240)),
        Rotation = 90,
    }, b)
    local st = stroke(b, C.line, 0.55, 1)
    local sc = mk("UIScale", { Scale = 1 }, b)
    local hover, pressed = false, false
    local function paint()
        local cur = BTN_BASE[b] or base
        if pressed then
            b.BackgroundColor3 = cur:Lerp(Color3.new(0, 0, 0), 0.14)
        elseif hover then
            b.BackgroundColor3 = cur:Lerp(Color3.new(1, 1, 1), 0.10)
        else
            b.BackgroundColor3 = cur
        end
        st.Color = hover and C.accent2 or C.line
        st.Transparency = hover and 0.15 or 0.55
    end
    b.MouseEnter:Connect(function() hover = true; paint() end)
    b.MouseLeave:Connect(function()
        hover, pressed = false, false
        paint()
        TweenService:Create(sc, TweenInfo.new(0.12), { Scale = 1 }):Play()
    end)
    b.MouseButton1Down:Connect(function()
        pressed = true
        paint()
        TweenService:Create(sc, TweenInfo.new(0.08), { Scale = 0.96 }):Play()
    end)
    b.MouseButton1Up:Connect(function()
        pressed = false
        paint()
        TweenService:Create(sc, TweenInfo.new(0.12), { Scale = 1 }):Play()
    end)
    return b
end

local function fieldBox(parent, x, y, w, placeholder)
    local t = mk("TextBox", {
        Position = UDim2.fromOffset(x, y),
        Size = UDim2.fromOffset(w, 34),
        BackgroundColor3 = C.field,
        BorderSizePixel = 0,
        Text = "",
        PlaceholderText = placeholder or "",
        PlaceholderColor3 = C.dim,
        TextColor3 = C.text,
        Font = FONTM,
        TextSize = 12,
        TextXAlignment = Enum.TextXAlignment.Left,
        ClearTextOnFocus = false,
        MultiLine = false,
        ZIndex = 4,
    }, parent)
    mk("UICorner", { CornerRadius = UDim.new(0, 9) }, t)
    local st = mk("UIStroke", { Color = C.line, Thickness = 1, Transparency = 0.25 }, t)
    mk("UIPadding", { PaddingLeft = UDim.new(0, 10), PaddingRight = UDim.new(0, 10) }, t)
    t.Focused:Connect(function()
        st.Color, st.Thickness, st.Transparency = C.accent2, 1.5, 0.05
    end)
    t.FocusLost:Connect(function()
        st.Color, st.Thickness, st.Transparency = C.line, 1, 0.35
    end)
    return t
end

local function checkbox(parent, text, x, y, w)
    local btn = mk("TextButton", {
        Position = UDim2.fromOffset(x, y),
        Size = UDim2.fromOffset(w, 28),
        BackgroundTransparency = 1,
        Text = "",
        AutoButtonColor = false,
        ZIndex = 5,
    }, parent)
    local sq = mk("Frame", {
        Position = UDim2.fromOffset(0, 5),
        Size = UDim2.fromOffset(18, 18),
        BackgroundColor3 = C.field,
        BorderSizePixel = 0,
        ZIndex = 5,
    }, btn)
    mk("UICorner", { CornerRadius = UDim.new(0, 5) }, sq)
    local sqSt = mk("UIStroke", { Color = C.line, Thickness = 1 }, sq)
    local tick = mk("TextLabel", {
        Size = UDim2.new(1, 0, 1, 0),
        BackgroundTransparency = 1,
        Text = "x",
        TextColor3 = C.panel,
        Font = FONTB,
        TextSize = 12,
        Visible = false,
        ZIndex = 6,
    }, sq)
    local lbl = mk("TextLabel", {
        Position = UDim2.fromOffset(28, 0),
        Size = UDim2.fromOffset(w - 28, 28),
        BackgroundTransparency = 1,
        Text = text,
        TextColor3 = C.text,
        Font = FONT,
        TextSize = 12,
        TextXAlignment = Enum.TextXAlignment.Left,
        ZIndex = 5,
    }, btn)
    local checked = false
    local function set(v)
        checked = v and true or false
        tick.Visible = checked
        sq.BackgroundColor3 = checked and C.accent or C.field
        sqSt.Color = checked and C.accent2 or C.line
        lbl.TextColor3 = checked and C.text or C.dim
    end
    btn.Activated:Connect(DIAG.safe("btn", function() set(not checked) end))
    return { set = set, get = function() return checked end, button = btn }
end

local function guiHost()
    if gethui then
        local ok, h = pcall(gethui)
        if ok and h then return h end
    end
    local ok2, core = pcall(function() return game:GetService("CoreGui") end)
    if ok2 and core then return core end
    local ok3, pg = pcall(function() return player:WaitForChild("PlayerGui", 6) end)
    if ok3 and pg then return pg end
    return nil
end

local host = guiHost()
if not host then error("Sem CoreGui/PlayerGui para desenhar o painel.") end
local old = host:FindFirstChild("MCPPainelDelta")
if old then old:Destroy() end

local gui = mk("ScreenGui", {
    Name = "MCPPainelDelta",
    ResetOnSpawn = false,
    ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
    IgnoreGuiInset = true,
    DisplayOrder = 999,
}, host)

local function viewportSize()
    local cam = workspace.CurrentCamera
    if cam then return cam.ViewportSize end
    return Vector2.new(1280, 720)
end
local vp = workspace.CurrentCamera and workspace.CurrentCamera.ViewportSize or Vector2.new(1280, 720)
-- Espera a camera ter um viewport valido (evita tamanho negativo no inicio)
local vpGuard = 0
while (vp.X < 320 or vp.Y < 240) and vpGuard < 50 do
    vpGuard = vpGuard + 1
    task.wait(0.1)
    local cam = workspace.CurrentCamera
    if cam and cam.ViewportSize then vp = cam.ViewportSize end
end
if vp.X < 320 or vp.Y < 240 then vp = Vector2.new(1280, 720) end
local W = math.floor(vp.X * 0.88)
if W > 900 then W = 900 end
if W < 340 then W = 340 end
if W > vp.X - 16 then W = vp.X - 16 end
local H = math.floor(W * 0.60)
if H > 540 then H = 540 end
if H < 300 then H = 300 end
if H > vp.Y - 40 then H = vp.Y - 40 end
local innerW = W - 36
local colW = math.floor((innerW - 16) / 2)

-- botao flutuante (segure para abrir; arraste com trava de tela)
local launcher = mk("TextButton", {
    AnchorPoint = Vector2.new(0.5, 0.5),
    Position = UDim2.new(1, -58, 1, -58),
    Size = UDim2.fromOffset(64, 64),
    BackgroundColor3 = Color3.new(1, 1, 1),
    BorderSizePixel = 0,
    Text = "MCP",
    TextColor3 = C.ink,
    Font = FONTB,
    TextSize = 13,
    AutoButtonColor = false,
    ZIndex = 90,
}, gui)
corner(launcher, 32)
mk("UIGradient", { Color = ColorSequence.new(C.accent2, C.accent3), Rotation = 135 }, launcher)
local launcherStroke = stroke(launcher, C.accent2, 0.12, 2)
local launcherInner = mk("Frame", {
    AnchorPoint = Vector2.new(0.5, 0.5),
    Position = UDim2.new(0.5, 0, 0.5, 0),
    Size = UDim2.new(1, -12, 1, -12),
    BackgroundTransparency = 1,
    BorderSizePixel = 0,
    ZIndex = 92,
}, launcher)
corner(launcherInner, 32)
stroke(launcherInner, Color3.new(1, 1, 1), 0.55, 1)
local launcherPulse = mk("Frame", {
    AnchorPoint = Vector2.new(0.5, 0.5),
    Position = UDim2.new(0.5, 0, 0.5, 0),
    Size = UDim2.new(1, 0, 1, 0),
    BackgroundTransparency = 1,
    BorderSizePixel = 0,
    ZIndex = 91,
}, launcher)
corner(launcherPulse, 32)
local launcherPulseStroke = stroke(launcherPulse, C.accent2, 0.25, 2)
local launcherPulseScale = mk("UIScale", { Scale = 1 }, launcherPulse)
TweenService:Create(launcherPulseScale, TweenInfo.new(2.4, Enum.EasingStyle.Quad, Enum.EasingDirection.Out, -1, false, 0.2), { Scale = 1.55 }):Play()
TweenService:Create(launcherPulseStroke, TweenInfo.new(2.4, Enum.EasingStyle.Quad, Enum.EasingDirection.Out, -1, false, 0.2), { Transparency = 1 }):Play()
local launcherDot = mk("Frame", {
    AnchorPoint = Vector2.new(0.5, 0.5),
    Position = UDim2.new(1, -10, 0, 10),
    Size = UDim2.fromOffset(11, 11),
    BackgroundColor3 = C.danger,
    BorderSizePixel = 0,
    ZIndex = 93,
}, launcher)
corner(launcherDot, 6)
stroke(launcherDot, C.ink, 0.15, 2)

-- janela
local root = mk("Frame", {
    Name = "Root",
    AnchorPoint = Vector2.new(0.5, 0.5),
    Position = UDim2.new(0.5, 0, 0.5, 0),
    Size = UDim2.fromOffset(W, H),
    BackgroundColor3 = C.panel,
    BorderSizePixel = 0,
    ClipsDescendants = true,
    Visible = false,
    ZIndex = 2,
}, gui)
mk("UICorner", { CornerRadius = UDim.new(0, 18) }, root)
local rootStroke = mk("UIStroke", { Thickness = 1.4, Transparency = 0.15 }, root)
mk("UIGradient", { Color = ColorSequence.new(C.accent2, C.accent3), Rotation = 30 }, rootStroke)
mk("UIGradient", {
    Color = ColorSequence.new(C.panel, C.bg),
    Rotation = 90,
}, root)

local header = mk("Frame", {
    Size = UDim2.new(1, 0, 0, 56),
    BackgroundColor3 = C.panel2,
    BorderSizePixel = 0,
    ZIndex = 3,
}, root)
mk("UIGradient", { Color = ColorSequence.new(C.panel2, Color3.fromRGB(27, 22, 47)), Rotation = 10 }, header)
mk("Frame", {
    Position = UDim2.fromOffset(-30, -10),
    Size = UDim2.fromOffset(150, 80),
    BackgroundColor3 = Color3.new(1, 1, 1),
    BackgroundTransparency = 0.94,
    Rotation = -18,
    BorderSizePixel = 0,
    ZIndex = 3,
}, header)
local headerHair = mk("Frame", {
    Position = UDim2.new(0, 0, 1, -2),
    Size = UDim2.new(1, 0, 0, 2),
    BackgroundColor3 = C.accent,
    BorderSizePixel = 0,
    ZIndex = 4,
}, header)
mk("UIGradient", { Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, C.accent2),
    ColorSequenceKeypoint.new(0.55, C.accent3),
    ColorSequenceKeypoint.new(1, C.panel2),
}), Rotation = 0 }, headerHair)

local dragZone = mk("Frame", {
    Size = UDim2.fromOffset(math.max(120, W - 330), 56),
    BackgroundTransparency = 1,
    Active = true,
    ZIndex = 4,
}, header)

local title = label(header, "MCP PAINEL", 20, 8, 220, 24, 18, C.accent2, true)
mk("UIGradient", { Color = ColorSequence.new(C.accent2, Color3.fromRGB(196, 181, 253)), Rotation = 0 }, title)
label(header, "SERVIDOR MCP  /  DELTA", 20, 30, 260, 16, 10, C.dim, false)

local pill = mk("Frame", {
    Position = UDim2.new(1, -206, 0.5, -14),
    Size = UDim2.fromOffset(118, 28),
    BackgroundColor3 = C.dangerBg,
    BorderSizePixel = 0,
    ZIndex = 5,
}, header)
mk("UICorner", { CornerRadius = UDim.new(1, 0) }, pill)
local pillDot = mk("Frame", {
    Position = UDim2.fromOffset(10, 9),
    Size = UDim2.fromOffset(10, 10),
    BackgroundColor3 = C.danger,
    BorderSizePixel = 0,
    ZIndex = 6,
}, pill)
corner(pillDot, 5)
local pillText = mk("TextLabel", {
    Size = UDim2.new(1, 0, 1, 0),
    BackgroundTransparency = 1,
    Text = "DESARMADO",
    TextColor3 = C.danger,
    Font = FONTB,
    TextSize = 11,
    ZIndex = 6,
}, pill)

local minBtn = button(header, "-", W - 78, 14, 28, 28, C.field, C.text)
local closeBtn = button(header, "X", W - 44, 14, 28, 28, C.dangerBg, C.danger)

local tabBar = mk("Frame", {
    Position = UDim2.fromOffset(0, 56),
    Size = UDim2.new(1, 0, 0, 46),
    BackgroundColor3 = C.panel,
    BorderSizePixel = 0,
    ZIndex = 3,
}, root)

local content = mk("Frame", {
    Position = UDim2.fromOffset(0, 102),
    Size = UDim2.new(1, 0, 1, -102),
    BackgroundColor3 = C.panel,
    BorderSizePixel = 0,
    ZIndex = 3,
}, root)

local TABS = {
    { id = "config", nome = "Configuracoes" },
    { id = "ais", nome = "IAs Conectadas" },
    { id = "bl", nome = "Blacklist" },
    { id = "help", nome = "Instrucoes" },
}
local tabButtons, tabUnder, panes, activeTab = {}, {}, {}, "config"

local function makePane()
    local f = mk("ScrollingFrame", {
        Size = UDim2.new(1, 0, 1, 0),
        BackgroundTransparency = 1,
        BorderSizePixel = 0,
        ScrollBarThickness = 4,
        ScrollBarImageColor3 = C.line,
        ScrollingDirection = Enum.ScrollingDirection.Y,
        AutomaticCanvasSize = Enum.AutomaticSize.Y,
        CanvasSize = UDim2.new(0, 0, 0, 0),
        ZIndex = 3,
    }, content)
    mk("UIPadding", {
        PaddingLeft = UDim.new(0, 18),
        PaddingRight = UDim.new(0, 18),
        PaddingTop = UDim.new(0, 14),
        PaddingBottom = UDim.new(0, 18),
    }, f)
    return f
end

local function selectTab(id)
    activeTab = id
    for tid, b in pairs(tabButtons) do
        local col = (tid == id) and C.accent or C.panel2
        BTN_BASE[b] = col
        b.BackgroundColor3 = col
        if tid == id then
            b.TextColor3 = C.panel
        else
            b.TextColor3 = C.dim
        end
        if tabUnder[tid] then tabUnder[tid].Visible = (tid == id) end
    end
    for tid, p in pairs(panes) do p.Visible = (tid == id) end
    if id == "ais" then refreshUI() elseif id == "bl" then refreshUI() end
end

local tabW = math.floor((W - 32 - 18) / 4)
for i = 1, #TABS do
    local t = TABS[i]
    local b = button(tabBar, t.nome, 16 + (i - 1) * (tabW + 6), 7, tabW, 32, C.panel2, C.dim)
    b.TextSize = 11
    b.Activated:Connect(DIAG.safe("b", function() selectTab(t.id) end))
    local u = mk("Frame", {
        AnchorPoint = Vector2.new(0, 1),
        Position = UDim2.new(0, 8, 1, -3),
        Size = UDim2.new(1, -16, 0, 2),
        BackgroundColor3 = C.accent2,
        BorderSizePixel = 0,
        Visible = false,
        ZIndex = 7,
    }, b)
    corner(u, 1)
    mk("UIGradient", { Color = ColorSequence.new(C.accent2, C.accent3), Rotation = 0 }, u)
    tabUnder[t.id] = u
    tabButtons[t.id] = b
end
mk("UICorner", { CornerRadius = UDim.new(0, 9) }, tabBar)

local configPane = makePane()
local aisPane = makePane()
local blPane = makePane()
local helpPane = makePane()
panes.config = configPane
panes.ais = aisPane
panes.bl = blPane
panes.help = helpPane
aisPane.Visible = false
blPane.Visible = false
helpPane.Visible = false

-- ---------- CONFIGURACOES ----------
label(configPane, "URL DO SERVIDOR MCP", 0, 0, colW, 16, 10, C.accent2, true)
local urlBox = fieldBox(configPane, 0, 18, colW, "http://127.0.0.1")

label(configPane, "PORTA", 0, 62, colW, 16, 10, C.accent2, true)
local portBox = fieldBox(configPane, 0, 80, 110, "8765")

label(configPane, "SENHA OBRIGATORIA", 0, 124, colW, 16, 10, C.accent2, true)
local pwdBox = fieldBox(configPane, 0, 142, colW, "crie uma senha")

label(configPane, "PASTA DO JOGO (ARQUIVOS)", 0, 186, colW, 16, 10, C.accent2, true)
local folderBox = fieldBox(configPane, 0, 204, colW, "mcp_painel/arquivos")

local rx = colW + 16
label(configPane, "MAXIMO DE IAs", rx, 0, colW, 16, 10, C.accent2, true)
local maxBox = fieldBox(configPane, rx, 18, 110, "5")

local lanCheck = checkbox(configPane, "Extra: so LAN", rx, 62, colW)
local tailCheck = checkbox(configPane, "Extra: so Tailscale", rx, 94, colW)

label(configPane, "LINK", rx, 130, colW, 16, 10, C.accent2, true)
local valLink = label(configPane, "desarmado", rx, 146, colW, 18, 12, C.dim, false)

label(configPane, "IP DA PONTE", rx, 168, colW, 16, 10, C.accent2, true)
local valHost = label(configPane, "-", rx, 184, colW, 18, 12, C.text, false)

label(configPane, "AUTENTICACAO", rx, 206, colW, 16, 10, C.accent2, true)
local valAuth = label(configPane, "SEM SENHA", rx, 222, colW, 18, 12, C.warn, false)

local saveBtn = button(configPane, "Salvar senha", 0, 252, colW, 38, C.accent, C.panel)
local armBtn = button(configPane, "Armar servidor MCP", rx, 252, colW, 38, C.ok, C.panel)
local testBtn = button(configPane, "Testar conexao", 0, 298, 150, 38, C.accent2, C.panel)
local copyBtn = button(configPane, "Copiar pacote para IA", 158, 298, innerW - 158, 38, C.accent3, C.text)

local hint = label(configPane,
    "Senha e obrigatoria. LAN e Tailscale sao extras opcionais (padrao desligado).\n" ..
    "Sem os dois, o servidor fica publico e protegido so pela senha.\n" ..
    "So a SENHA fica salva: URL, porta, pasta, limite e extras voltam ao padrao.",
    0, 344, innerW, 58, 11, C.dim, false)
hint.TextYAlignment = Enum.TextYAlignment.Top

local statusBox = label(configPane, "", 0, 410, innerW, 52, 11, C.dim, false)
statusBox.TextYAlignment = Enum.TextYAlignment.Top
statusBox.BackgroundColor3 = C.field
statusBox.BackgroundTransparency = 0.15
corner(statusBox, 10)
stroke(statusBox, C.line, 0.55, 1)
mk("UIPadding", {
    PaddingLeft = UDim.new(0, 10),
    PaddingRight = UDim.new(0, 10),
    PaddingTop = UDim.new(0, 8),
    PaddingBottom = UDim.new(0, 8),
}, statusBox)

-- ---------- JANELA DE COPIA MANUAL (fallback quando o clipboard falha) ----------
local clipW = math.min(math.max(W, 360), math.max(320, vp.X - 32))
local clipH = math.min(math.max(H, 320), math.max(260, vp.Y - 48))

local clipOverlay = mk("Frame", {
    Name = "ClipOverlay",
    Size = UDim2.new(1, 0, 1, 0),
    BackgroundColor3 = C.ink,
    BackgroundTransparency = 0.35,
    BorderSizePixel = 0,
    Visible = false,
    Active = true,
    ZIndex = 94,
}, gui)

local clipWin = mk("Frame", {
    AnchorPoint = Vector2.new(0.5, 0.5),
    Position = UDim2.new(0.5, 0, 0.5, 0),
    Size = UDim2.fromOffset(clipW, clipH),
    BackgroundColor3 = C.panel,
    BorderSizePixel = 0,
    ZIndex = 95,
}, clipOverlay)
corner(clipWin, 16)
stroke(clipWin, C.accent2, 0.2, 1.4)
mk("UIGradient", { Color = ColorSequence.new(C.panel, C.bg), Rotation = 90 }, clipWin)

label(clipWin, "COPIE E ENVIE PARA A IA", 16, 10, clipW - 32, 22, 15, C.accent2, true)
local clipHint = label(clipWin, "", 16, 34, clipW - 32, 30, 11, C.dim, false)
clipHint.Text = "O clipboard do executor falhou. Toque no texto, segure e use Selecionar tudo > Copiar."
clipHint.TextYAlignment = Enum.TextYAlignment.Top

local clipText = mk("TextBox", {
    Position = UDim2.fromOffset(16, 68),
    Size = UDim2.new(1, -32, 1, -136),
    BackgroundColor3 = C.field,
    BorderSizePixel = 0,
    Text = "",
    TextColor3 = C.text,
    Font = FONTM,
    TextSize = 11,
    TextXAlignment = Enum.TextXAlignment.Left,
    TextYAlignment = Enum.TextYAlignment.Top,
    TextWrapped = true,
    MultiLine = true,
    ClearTextOnFocus = false,
    TextEditable = true,
    ZIndex = 96,
}, clipWin)
corner(clipText, 10)
stroke(clipText, C.line, 0.4, 1)
mk("UIPadding", {
    PaddingLeft = UDim.new(0, 10),
    PaddingRight = UDim.new(0, 10),
    PaddingTop = UDim.new(0, 8),
    PaddingBottom = UDim.new(0, 8),
}, clipText)

local clipCopyBtn = button(clipWin, "Tentar copiar de novo", 16, clipH - 56, 200, 40, C.accent, C.panel)
local clipCloseBtn = button(clipWin, "Fechar", clipW - 136, clipH - 56, 120, 40, C.panel2, C.text)

local function openClipWindow(text)
    clipText.Text = tostring(text or "")
    clipOverlay.Visible = true
    task.defer(function()
        pcall(function()
            clipText:CaptureFocus()
            clipText.CursorPosition = #clipText.Text + 1
            clipText.SelectionStart = 1
        end)
    end)
end

local function closeClipWindow()
    pcall(function() clipText:ReleaseFocus() end)
    clipOverlay.Visible = false
end

clipCloseBtn.Activated:Connect(DIAG.safe("clipCloseBtn", closeClipWindow))

-- ---------- IAs CONECTADAS ----------
label(aisPane, "IAs que ja falaram com o servidor", 0, 0, innerW - 120, 18, 10, C.accent2, true)
local refreshAisBtn = button(aisPane, "Atualizar", innerW - 110, 0, 110, 28, C.panel2, C.text)
local aisRows = {}
local blRows = {}

local function clearRows(rows)
    for i = #rows, 1, -1 do
        if rows[i] and rows[i].Parent then rows[i]:Destroy() end
        rows[i] = nil
    end
end

local renderAis

-- ---------- BLACKLIST ----------
label(blPane, "IPs bloqueados desde o inicio", 0, 0, innerW, 18, 10, C.accent2, true)
local blInput = fieldBox(blPane, 0, 26, innerW - 132, "192.168.0.20")
local blAdd = button(blPane, "Adicionar", innerW - 122, 26, 122, 34, C.danger, C.text)

-- ---------- INSTRUCOES ----------
local HELP = [==[
COMO ESTE SERVIDOR MCP FUNCIONA

O cerebro do servidor esta AQUI, neste script Luau: protocolo MCP
(JSON-RPC), ferramentas, senha, limite de IAs, expulsar, bloquear e
blacklist. O Roblox nao aceita conexao de entrada, entao este script
"disca" para o endereco configurado. A PONTE_MCP.py e apenas o cabo:
ela repassa os bytes entre a sua IA de terminal e este painel. Nenhuma
regra fica na ponte; quem decide e este Lua.

------------------------------------------------------------------
0) BOTAO FLUTUANTE E COPIA RAPIDA
------------------------------------------------------------------
  - O botao redondo "MCP" fica sempre ACIMA do painel.
  - SEGURE o botao (uns 0,3s) para abrir o menu.
  - Com o menu aberto, TOQUE no botao para fechar.
  - Arraste o botao para mover. Ele trava dentro da tela e nao
    escapa para fora, mesmo em tela pequena.
  - Na aba Configuracoes, "Copiar pacote para IA" copia a URL, a senha
    e uma MINI-INSTRUCAO de conexao para colar no agente.
  - Se o clipboard do executor falhar, abre uma janela com o texto:
    segure, Selecionar tudo > Copiar (e "Tentar copiar de novo").
  - A aba Instrucoes tem o botao "Guia da IA", com as mesmas
    instrucoes que o servidor entrega no initialize do MCP.

------------------------------------------------------------------
1) LIGAR O SERVIDOR
------------------------------------------------------------------
  a) A PONTE JA VEM DENTRO DESTE SCRIPT. No Delta, execute este script,
     SEGURE o botao "MCP" (0,3s), crie a senha e toque em "Copiar pacote
     para IA". Cole na IA: ela salva a ponte, sobe do lado dela e responde
     com a URL que o celular deve usar. Nada para baixar no celular.
     (Alternativa: rodar a ponte no proprio celular, no Termux, com o
     arquivo mcp_painel/PONTE_MCP.py que este script grava na pasta do
     Delta:  python PONTE_MCP.py --token SUA_SENHA)

  b) No painel, a URL do campo e o endereco que o DELTA usa para achar a
     ponte. Use a URL que a IA mandar. 127.0.0.1 (padrao) so vale se a
     ponte roda NESTE aparelho. URL https:// sem porta usa a 443.

     IMPORTANTE: so a SENHA fica salva. URL, porta, pasta, limite de
     IAs e os extras de rede voltam ao padrao a cada execucao. Assim
     nunca sobra um IP antigo de quando a VPN/Tailscale estava de um
     jeito. Se a ponte nao roda no mesmo aparelho, digite o IP de novo.

  c) Aba Configuracoes:
       URL   = http://IP-DO-PC:8765
               (ou o IP do Tailscale, ex: http://100.x.y.z:8765)
       Porta = 8765
       Senha = SUA_SENHA  (a mesma da ponte)
       Pasta = mcp_painel/arquivos  (arquivos do jogo)
       Maximo de IAs = 5
     "Extra: so LAN" e "Extra: so Tailscale" sao OPCIONAIS e vem
     desligados. Sem eles, o servidor e publico e a senha e a unica
     protecao. Ligue um ou os dois se quiser filtrar.
     Clique em "Salvar senha" e depois "Armar servidor MCP".

  d) O selo no topo muda para ARMADO e o LINK fica "conectado".

------------------------------------------------------------------
2) CONECTAR A IA (Claude Code, Cursor, outro cliente MCP)
------------------------------------------------------------------
  Opcao A - HTTP (a que o pacote copiado usa):
    URL:    http://127.0.0.1:8765/mcp  (de dentro da maquina da ponte)
            ou http://IP-DA-PONTE:8765/mcp de fora
    Header: Authorization: Bearer SUA_SENHA
    Opcional: X-Client-Name: NomeDoAgente

  Opcao B - stdio (so com a ponte COMPLETA PONTE_MCP.py 1.3.0, se tiver):
       python PONTE_MCP.py --stdio --token SUA_SENHA --url http://127.0.0.1:8765/mcp

  A senha e a mesma em todos os lugares. E ela que permite a IA
  reutilizar a mesma conexao MCP sem criar outra configuracao.

------------------------------------------------------------------
3) SEGURANCA
------------------------------------------------------------------
  - A senha e OBRIGATORIA: sem ela o servidor NAO arma.
  - So a SENHA fica salva entre execucoes. O resto nao e gravado:
    URL, porta, pasta, limite e extras sempre comecam no padrao.
  - LAN e Tailscale sao EXTRAS opcionais, desligados por padrao:
      "Extra: so LAN"        -> so IPs da mesma LAN.
      "Extra: so Tailscale"  -> so IPs 100.64.0.0/10.
  - Com os dois DESLIGADOS: modo publico. Qualquer IP entra, desde
    que acerte a senha. Funciona com Tailscale, LAN ou internet.
  - Com um ligado: so aquela rede entra (mais loopback).
  - Com os dois ligados: aceita LAN ou tailnet.
  - Loopback (127.0.0.1, mesma maquina) continua liberado.
  - "Maximo de IAs": recusa novas IAs quando o limite enche.
  - "Expulsar": derruba aquela sessao (o IP precisa rearmar).
  - "Bloquear": expulsa e joga o IP na blacklist.
  - A blacklist e recusada desde o inicio, antes de qualquer senha.

------------------------------------------------------------------
4) FERRAMENTAS MCP (nome e argumentos)
------------------------------------------------------------------
  status {}
    Estado do servidor, do jogo e das conexoes.

  map_scan {"path":"game","depth":2,"limit":400}
    Retrato da arvore: Workspace, servicos, modelos e filhos.

  list_remotes {"limit":300}
    RemoteEvent, RemoteFunction e UnreliableRemoteEvent.

  read_object {"path":"Workspace.Modelo.Porta"}
    Classe, propriedades, atributos e filhos do objeto.

  get_players {}
    Jogadores, time, leaderstats, vida e posicao.

  run_lua {"code":"print('oi')"}
    Executa Luau no cliente e devolve o que foi impresso.

  list_scripts {"limit":200}
    Script, LocalScript e ModuleScript visiveis.

  decompile_script {"path":"ReplicatedStorage.Modulo"}
    Decompila o script (se o Delta tiver decompiler).

  list_files {"folder":""}
    Lista a pasta do jogo (ou uma subpasta).

  read_file {"path":"mapa.txt"}
    Le um arquivo de texto da pasta do jogo.

  write_file {"path":"mapa.txt","content":"texto"}
    Cria ou sobrescreve um arquivo.

  delete_file {"path":"mapa.txt"}
    Apaga um arquivo.

  list_ais {}
    Lista as IAs conectadas (IP, nome, desde, chamadas).

  kick_ai {"ip":"192.168.0.20"}
    Expulsa a IA pelo IP.

  block_ai {"ip":"192.168.0.20"}
    Expulsa e adiciona o IP na blacklist.

  unblock_ai {"ip":"192.168.0.20"}
    Remove o IP da blacklist.

  get_blacklist {}
    Lista os IPs bloqueados.

------------------------------------------------------------------
5) PROBLEMAS COMUNS
------------------------------------------------------------------
  - Notificacao vermelha no topo (dura 10 s): e um erro do painel. Toque
    em "Copiar log" e cole no chat; o mesmo log fica salvo em
    mcp_painel/ultimo_erro.txt. "Fechar" esconde a notificacao. Se o
    clipboard falhar, o log abre numa janela de texto para copiar na mao.
  - LINK "offline": a ponte nao esta rodando ou a URL esta errada. Com
    127.0.0.1 so ha ponte se algo roda NESTE aparelho; no modo arquivo
    unico use a URL que a IA mandar e confira se a IA subiu a ponte.
  - IA recebeu HTTP 000 / timeout: quase sempre a ponte nao estava no ar,
    presa em 127.0.0.1 (rode com --host 0.0.0.0) ou o Tailscale/ACL
    bloqueando a porta. Teste de outro aparelho:
       curl http://IP-DA-PONTE:8765/health
    Se /health nao abrir, o problema e rede/firewall, nao o Lua.
  - A ponte imprime as URLs que o celular pode usar. Teste de outro
    aparelho:  curl http://IP-DA-PONTE:8765/health  ("painel" traz o
    nome do jogador quando este script esta conectado; o campo
    "veredito" explica o que falta quando ele esta null).
  - Tailscale: os dois aparelhos precisam estar na MESMA tailnet; desligue
    "Shields up" / "Bloquear conexoes de entrada" no Android; confira se a
    ACL da tailnet permite a porta 8765. Use o IP 100.x, nunca 127.0.0.1
    de outro aparelho.
  - Android dormindo: mantenha o Termux aberto, rode termux-wake-lock e
    desative a otimizacao de bateria do Termux.
  - IA na nuvem (Manus etc.): ela precisa de Tailscale na mesma tailnet ou
    de um IP/porta realmente publicos; LAN nao funciona fora de casa.
  - LINK "conectando": a ponte respondeu, mas o WebSocket nao abriu.
    O script cai sozinho para polling HTTP.
  - "Senha invalida": use exatamente a mesma senha no painel, na ponte
    e na configuracao da IA.
  - "executor sem request()": o Delta nao expoe rede neste build.
  - "executor sem writefile": os arquivos do jogo ficam so na memoria.

------------------------------------------------------------------
6) ARQUIVOS GERADOS
------------------------------------------------------------------
  mcp_painel/config.json     configuracoes do painel
  mcp_painel/blacklist.json  IPs bloqueados
  mcp_painel/PONTE_MCP.py    copia da ponte (para rodar no Termux)
  mcp_painel/arquivos/       pasta do jogo para as ferramentas
]==]

label(helpPane, "CENTRAL DE AJUDA  /  SUBSTITUI O PAINEL JALIRBEAK", 0, 0, innerW, 18, 10, C.accent2, true)
local helpTabW = math.floor((innerW - 8) / 2)
local humanBtn = button(helpPane, "Para voce", 0, 24, helpTabW, 30, C.panel2, C.accent2)
local aiBtn = button(helpPane, "Guia da IA", helpTabW + 8, 24, helpTabW, 30, C.panel2, C.dim)
local function helpUnderline(parent, x, w)
    local u = mk("Frame", {
        AnchorPoint = Vector2.new(0, 1),
        Position = UDim2.new(0, x, 1, -3),
        Size = UDim2.new(0, w - 16, 0, 2),
        BackgroundColor3 = C.accent2,
        BorderSizePixel = 0,
        ZIndex = 7,
    }, parent)
    corner(u, 1)
    mk("UIGradient", { Color = ColorSequence.new(C.accent2, C.accent3), Rotation = 0 }, u)
    return u
end
local humanUnder = helpUnderline(humanBtn, 8, helpTabW)
local aiUnder = helpUnderline(aiBtn, 8, helpTabW)
local helpText = mk("TextLabel", {
    Position = UDim2.fromOffset(0, 64),
    Size = UDim2.new(1, -6, 0, 0),
    AutomaticSize = Enum.AutomaticSize.Y,
    BackgroundTransparency = 1,
    Text = HELP,
    TextColor3 = C.text,
    Font = FONTM,
    TextSize = 12,
    TextXAlignment = Enum.TextXAlignment.Left,
    TextYAlignment = Enum.TextYAlignment.Top,
    TextWrapped = true,
    RichText = false,
    ZIndex = 4,
}, helpPane)
local function setHelpMode(mode)
    local ia = (mode == "ia")
    helpText.Text = ia and AI_GUIDE or HELP
    humanBtn.TextColor3 = ia and C.dim or C.accent2
    aiBtn.TextColor3 = ia and C.accent2 or C.dim
    humanUnder.Visible = not ia
    aiUnder.Visible = ia
end
humanBtn.Activated:Connect(DIAG.safe("humanBtn", function() setHelpMode("humano") end))
aiBtn.Activated:Connect(DIAG.safe("aiBtn", function() setHelpMode("ia") end))
setHelpMode("humano")

-- ---------- TOAST ----------
local toastFrame = mk("Frame", {
    AnchorPoint = Vector2.new(0.5, 1),
    Position = UDim2.new(0.5, 0, 1, -22),
    Size = UDim2.fromOffset(math.min(380, W - 30), 40),
    BackgroundColor3 = C.panel2,
    BorderSizePixel = 0,
    Visible = false,
    ZIndex = 80,
}, gui)
mk("UICorner", { CornerRadius = UDim.new(0, 10) }, toastFrame)
mk("UIStroke", { Color = C.accent, Thickness = 1, Transparency = 0.2 }, toastFrame)
local toastBar = mk("Frame", {
    Position = UDim2.fromOffset(0, 7),
    Size = UDim2.fromOffset(3, 26),
    BackgroundColor3 = C.accent2,
    BorderSizePixel = 0,
    ZIndex = 82,
}, toastFrame)
corner(toastBar, 2)
mk("UIGradient", { Color = ColorSequence.new(C.accent2, C.accent3), Rotation = 90 }, toastBar)
local toastText = mk("TextLabel", {
    Size = UDim2.new(1, -20, 1, 0),
    Position = UDim2.fromOffset(10, 0),
    BackgroundTransparency = 1,
    Text = "",
    TextColor3 = C.text,
    Font = FONT,
    TextSize = 12,
    TextWrapped = true,
    ZIndex = 81,
}, toastFrame)

toast = function(msg)
    STATE.toastToken = STATE.toastToken + 1
    local my = STATE.toastToken
    toastText.Text = tostring(msg)
    toastFrame.Visible = true
    task.delay(2.6, function()
        if STATE.toastToken == my and toastFrame.Parent then toastFrame.Visible = false end
    end)
end

-- ---------- RENDERIZACAO ----------
renderAis = function()
    clearRows(aisRows)
    local list = {}
    for ip, s in pairs(STATE.sessions) do list[#list + 1] = { ip = ip, s = s } end
    table.sort(list, function(a, b) return (a.s.last or 0) > (b.s.last or 0) end)
    if #list == 0 then
        aisRows[#aisRows + 1] = label(aisPane, "Nenhuma IA conectada ainda.", 2, 42, innerW - 4, 24, 12, C.dim, false)
        return
    end
    for i = 1, #list do
        local ip = list[i].ip
        local s = list[i].s
        local y = 42 + (i - 1) * 56
        local row = mk("Frame", {
            Position = UDim2.fromOffset(0, y),
            Size = UDim2.fromOffset(innerW, 50),
            BackgroundColor3 = C.panel2,
            BorderSizePixel = 0,
            ZIndex = 4,
        }, aisPane)
        mk("UICorner", { CornerRadius = UDim.new(0, 10) }, row)
        mk("UIStroke", { Color = C.line, Thickness = 1, Transparency = 0.4 }, row)
        label(row, tostring(s.name or ip), 12, 4, innerW - 170, 18, 12, C.text, true)
        local st = s.kicked and "EXPULSA" or "ATIVA"
        label(row, tostring(ip) .. "   " .. tostring(s.since or "?") .. "   " .. st .. "   " .. tostring(s.count or 0) .. " chamadas",
            12, 26, innerW - 170, 16, 11, s.kicked and C.warn or C.ok, false)

        local kb = button(row, "Expulsar", innerW - 148, 11, 68, 28, C.field, C.text)
        kb.Activated:Connect(DIAG.safe("kb", function()
            s.kicked = true
            toast("IA expulsa: " .. tostring(ip))
            refreshUI()
        end))
        local bb = button(row, "Bloquear", innerW - 76, 11, 68, 28, C.danger, C.text)
        bb.Activated:Connect(DIAG.safe("bb", function()
            addBlacklist(ip)
            s.kicked = true
            toast("IP bloqueado: " .. tostring(ip))
            refreshUI()
        end))
        aisRows[#aisRows + 1] = row
    end
end

local renderBl
local lastAisSig, lastBlSig = nil, nil

renderBl = function()
    clearRows(blRows)
    if #STATE.blacklist == 0 then
        blRows[#blRows + 1] = label(blPane, "Blacklist vazia.", 2, 76, innerW - 4, 24, 12, C.dim, false)
        return
    end
    for i = 1, #STATE.blacklist do
        local ip = STATE.blacklist[i]
        local y = 72 + (i - 1) * 44
        local row = mk("Frame", {
            Position = UDim2.fromOffset(0, y),
            Size = UDim2.fromOffset(innerW, 38),
            BackgroundColor3 = C.panel2,
            BorderSizePixel = 0,
            ZIndex = 4,
        }, blPane)
        mk("UICorner", { CornerRadius = UDim.new(0, 9) }, row)
        mk("UIStroke", { Color = C.line, Thickness = 1, Transparency = 0.4 }, row)
        label(row, ip, 12, 9, innerW - 110, 20, 12, C.text, false)
        local rb = button(row, "Remover", innerW - 90, 5, 80, 28, C.field, C.text)
        rb.Activated:Connect(DIAG.safe("rb", function()
            removeBlacklist(ip)
            toast("Removido: " .. tostring(ip))
            refreshUI()
        end))
        blRows[#blRows + 1] = row
    end
end

refreshUI = function()
    pruneSessions()
    if STATE.armed then
        pillText.Text = "ARMADO"
        pill.BackgroundColor3 = C.okBg
        pillText.TextColor3 = C.ok
        pillDot.BackgroundColor3 = C.ok
        armBtn.Text = "Desarmar servidor MCP"
        BTN_BASE[armBtn] = C.danger
        armBtn.BackgroundColor3 = C.danger
    else
        pillText.Text = "DESARMADO"
        pill.BackgroundColor3 = C.dangerBg
        pillText.TextColor3 = C.danger
        pillDot.BackgroundColor3 = C.danger
        armBtn.Text = "Armar servidor MCP"
        BTN_BASE[armBtn] = C.ok
        armBtn.BackgroundColor3 = C.ok
    end
    valLink.Text = tostring(STATE.link)
    if STATE.link == "conectado" then
        valLink.TextColor3 = C.ok
    elseif tostring(STATE.link):find("conect") then
        valLink.TextColor3 = C.warn
    else
        valLink.TextColor3 = C.dim
    end
    if launcherDot then launcherDot.BackgroundColor3 = STATE.armed and C.ok or C.danger end
    local base = parseBase(effectiveUrl())
    valHost.Text = STATE.hostIp or (base and base.hostport) or "-"
    if CFG.password ~= "" then
        valAuth.Text = "senha definida"
        valAuth.TextColor3 = C.ok
    else
        valAuth.Text = "SEM SENHA"
        valAuth.TextColor3 = C.warn
    end
    local secNow = (CFG.lan_only and "LAN" or "")
        .. ((CFG.lan_only and CFG.tailscale) and "+" or "")
        .. (CFG.tailscale and "Tailscale" or "")
    if secNow == "" then secNow = "publico (so senha)" end
    statusBox.Text = "Ponte: " .. tostring(STATE.link) .. " @ " .. tostring(effectiveUrl())
        .. "   |   Seguranca: " .. secNow
        .. "   |   IAs: " .. tostring(activeCount()) .. "/" .. tostring(CFG.max_ais)
        .. "   |   Blacklist: " .. tostring(#STATE.blacklist)
        .. "\n" .. tostring(STATE.logs[#STATE.logs] or "sem eventos")
    if activeTab == "ais" then
        local parts = {}
        for ip, s in pairs(STATE.sessions) do
            parts[#parts + 1] = tostring(ip) .. ":" .. tostring(s.last)
                .. ":" .. tostring(s.kicked) .. ":" .. tostring(s.count)
        end
        table.sort(parts)
        local sig = table.concat(parts, "|")
        if sig ~= lastAisSig then
            lastAisSig = sig
            renderAis()
        end
    elseif activeTab == "bl" then
        local sig = table.concat(STATE.blacklist, "|")
        if sig ~= lastBlSig then
            lastBlSig = sig
            renderBl()
        end
    end
end

-- ---------- FORM / BOTOES ----------
local function syncForm()
    CFG.url = trim(urlBox.Text)
    CFG.port = tonumber(portBox.Text) or CFG.port
    CFG.password = pwdBox.Text
    CFG.max_ais = math.max(1, tonumber(maxBox.Text) or CFG.max_ais)
    CFG.folder = trim(folderBox.Text)
    if CFG.folder == "" then CFG.folder = CONFIG_DIR .. "/arquivos" end
    CFG.lan_only = lanCheck.get()
    CFG.tailscale = tailCheck.get()
end

local function validHost(h)
    if type(h) ~= "string" or h == "" then return false end
    if h:find("[", 1, true) or h:find("]", 1, true) then return false end
    if h:match("^%d+%.%d+%.%d+%.%d+$") then return true end
    return h:match("^[%w][%w%.%-]*$") ~= nil
end

local function publicUrlList()
    local urls, seen = {}, {}
    local function add(u)
        if type(u) == "string" and u ~= "" and not seen[u] then
            seen[u] = true
            urls[#urls + 1] = u
        end
    end
    local base = parseBase(effectiveUrl())
    local scheme = (base and base.secure) and "https://" or "http://"
    local hp = (base and base.hostport) or ""
    local host = hp:match("^([^:]+)") or ""
    local portPart = hp:match("(:%d+)$") or ((base and base.secure) and "" or (":" .. portText()))

    local hosts, seenH = {}, {}
    local function push(h, sch)
        h = tostring(h or "")
        if not validHost(h) or isLoopback(h) or seenH[h] then return end
        seenH[h] = true
        hosts[#hosts + 1] = { h = h, sch = sch or "http://" }
    end

    -- Host digitado pelo usuario: respeita http/https. IPs descobertos
    -- pela ponte usam http, porque a PONTE_MCP.py e HTTP puro.
    if validHost(host) and not isLoopback(host) then push(host, scheme) end
    -- Em modo publico, liste TODOS os IPs conhecidos (LAN e Tailscale).
    -- Com filtro ligado, liste apenas as redes aceitas, para nao entregar
    -- uma URL que vai responder 403.
    local function allowed(ip)
        if not CFG.lan_only and not CFG.tailscale then return true end
        if CFG.tailscale and isTailscaleIp(ip) then return true end
        if CFG.lan_only and not isTailscaleIp(ip) then return true end
        return false
    end
    -- Tailscale primeiro quando o host digitado e loopback: uma IA em
    -- outro aparelho/rede costuma alcancar 100.x, mas nao a LAN.
    local ts, lan, other = {}, {}, {}
    local function bucket(ip)
        ip = tostring(ip or "")
        if ip == "" or not validHost(ip) or isLoopback(ip) or not allowed(ip) then return end
        if isTailscaleIp(ip) then ts[#ts + 1] = ip
        elseif isPrivateIp(ip) then lan[#lan + 1] = ip
        else other[#other + 1] = ip end
    end
    for i = 1, #STATE.hostIps do bucket(STATE.hostIps[i]) end
    bucket(STATE.hostIp)
    for i = 1, #ts do push(ts[i]) end
    for i = 1, #lan do push(lan[i]) end
    for i = 1, #other do push(other[i]) end

    if #hosts == 0 then
        local fallback = (base and base.http) or ("http://127.0.0.1:" .. portText())
        add(fallback .. "/mcp")
    else
        for i = 1, #hosts do
            add(hosts[i].sch .. hosts[i].h .. portPart .. "/mcp")
        end
    end
    return urls
end

local function securityModes()
    local m = {}
    if CFG.lan_only then m[#m + 1] = "LAN" end
    if CFG.tailscale then m[#m + 1] = "Tailscale" end
    if #m == 0 then return "publico (somente senha)" end
    return table.concat(m, " + ")
end

-- Texto copiado: instrucoes passo a passo para a IA (+ o codigo da ponte quando withCode ~= false).
-- A versao curta (withCode == false) fica em ~2 KB, o tamanho que o Delta ja copiou com sucesso.
local function buildAiPackage(withCode)
    local senha = (CFG.password ~= "" and CFG.password) or "<DEFINA-UMA-SENHA-NO-PAINEL>"
    local base = parseBase(effectiveUrl())
    local hp = base and base.hostport or ("127.0.0.1:" .. portText())
    local host = hp:match("^([^:]+)") or ""
    local port = hp:match(":(%d+)$") or portText()
    local remote = (host ~= "" and not isLoopback(host))
    local ver = BRIDGE_SRC:match('VERSION = "([^"]+)"') or "?"
    local L = {}
    local function add(s) L[#L + 1] = s end
    add("INSTRUCAO PARA A IA: conecte-se ao meu servidor MCP do Roblox (Delta Executor).")
    add("O celular nao aceita conexao de entrada: o painel (script Luau no Delta) liga PARA uma ponte que roda do SEU lado.")
    add("")
    if withCode == false then
        add("1) PONTE (Python 3, so biblioteca padrao). O dono anexa o arquivo PONTE_MCP.py, ou o script EXECUTAR_NO_DELTA.txt;")
        add("   dele, extraia a ponte com:")
        add([===[   python3 -c "s=open('EXECUTAR_NO_DELTA.txt').read();a=s.index('BRIDGE_SRC = [==[')+18;open('PONTE_MCP.py','w').write(s[a:s.index(']==]',a)])"]===])
    else
        add("1) PONTE (Python 3, so biblioteca padrao): salve o codigo da secao CODIGO DA PONTE (no fim) como PONTE_MCP.py.")
    end
    add("   Rode:  pkill -f PONTE_MCP.py; nohup python3 PONTE_MCP.py --token " .. senha .. " --port " .. port .. " > ponte.log 2>&1 &")
    add("   Confira:  curl -s http://127.0.0.1:" .. port .. "/health   (\"versao\" deve ser \"" .. ver .. "\"; outra = ponte antiga ainda rodando)")
    add("")
    if remote then
        add("2) URL: o painel ja esta configurado para discar em " .. (base and base.http or hp) .. ". Suba a ponte nessa maquina/porta e avise o dono.")
    else
        add("2) URL: descubra o endereco que o CELULAR alcanca e me responda  URL=<endereco>  (eu colo no painel e armo):")
        add("   - URL publica de porta exposta ou de tunel de SAIDA (ex.: cloudflared tunnel --url http://localhost:" .. port .. ")")
        add("   - Tailscale: tailscale ip -4   (modo userspace: tailscale serve --bg --tcp " .. port .. " tcp://localhost:" .. port .. ")")
        add("   - Mesma rede Wi-Fi: o IP de LAN da sua maquina")
    end
    add("")
    add("3) Depois que eu armar:  curl -s http://127.0.0.1:" .. port .. "/health  -> \"painel\" traz o nome do jogador.")
    add("   \"painel\": null = o celular nao chegou: leia o \"veredito\" do /health e o ponte.log. Peca ao dono o botao")
    add("   \"Testar conexao\" do painel: ele copia um diagnostico para colar aqui.")
    add("")
    add("4) MCP: POST http://127.0.0.1:" .. port .. "/mcp  Authorization: Bearer " .. senha .. "  (JSON-RPC 2.0, sem SSE). Exemplo:")
    add("   curl -s http://127.0.0.1:" .. port .. "/mcp -H 'Authorization: Bearer " .. senha .. "' -H 'Content-Type: application/json' \\")
    add([==[        -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"status","arguments":{}}}']==])
    add("   Depois siga initialize.instructions. HTTP 503 = painel nao armado; erro de senha = senha diferente.")
    add("")
    add("SENHA: " .. senha)
    if CFG.lan_only or CFG.tailscale then
        add("Filtro de rede ativo (" .. securityModes() .. "): fora dele a resposta e 403.")
    else
        add("Modo publico: qualquer IP, mas SEMPRE com a senha acima.")
    end
    if withCode ~= false then
        add("")
        add("==================== CODIGO DA PONTE (PONTE_MCP.py) ====================")
        add(BRIDGE_SRC)
        add("==================== FIM DO CODIGO DA PONTE ====================")
    end
    return table.concat(L, "\n")
end

-- Resolve getgenv() e _G com seguranca: alguns executores so expoem
-- setclipboard/getclipboard depois que o script ja comecou.
local function clipEnv()
    local ok, g = pcall(function() return getgenv and getgenv() end)
    if ok and type(g) == "table" then return g end
    return nil
end

local function clipGlobal(name)
    local ok, v = pcall(function() return _G[name] end)
    if ok and type(v) == "function" then return v end
    return nil
end

local function clipboardWriters()
    local out, seen = {}, {}
    local env = clipEnv()
    local function add(nome, f)
        if type(f) == "function" and not seen[f] then
            seen[f] = true
            out[#out + 1] = { nome = nome, f = f }
        end
    end
    add("setclipboard", setclipboard)
    if env then add("env.setclipboard", env.setclipboard) end
    add("_G.setclipboard", clipGlobal("setclipboard"))
    if type(syn) == "table" then add("syn.setclipboard", syn.setclipboard) end
    add("toclipboard", toclipboard)
    add("set_clipboard", set_clipboard)
    add("writeclipboard", writeclipboard)
    return out
end

local function clipboardReader()
    local env = clipEnv()
    local cands = {}
    local function add(f)
        if type(f) == "function" then cands[#cands + 1] = f end
    end
    add(getclipboard)
    if env then add(env.getclipboard) end
    add(clipGlobal("getclipboard"))
    if type(syn) == "table" then add(syn.getclipboard) end
    if type(clipboard) == "table" then add(clipboard.get) end
    return cands[1]
end

-- Compara tolerando CRLF e espacos no fim (alguns executores alteram)
local function sameClip(a, b)
    local function norm(x)
        local v = tostring(x or "")
        v = v:gsub("\r\n", "\n"):gsub("\r", "\n")
        v = v:gsub("%s+$", "")
        return v
    end
    return norm(a) == norm(b)
end

-- Tenta todos os escritores e confere a leitura quando possivel (v2.7).
-- Devolve: ok, nomeDoMetodo, status. Status:
--   "confirmado"      a leitura devolveu exatamente o texto
--   "sem_leitura"     o executor nao tem getclipboard: so sabemos que nao deu erro
--   "nao_confirmado"  escreveu sem erro, mas a leitura nao bateu (clipboard assincrono?)
--   "truncado"        o executor cortou o texto (texto grande demais)
--   "falhou"          nenhum escritor funcionou
local function writeClipboard(text)
    local reader = clipboardReader()
    local writers = clipboardWriters()
    local wrote, truncated = nil, false
    for i = 1, #writers do
        local w = writers[i]
        local ok, res = pcall(w.f, text)
        if ok and res ~= false then
            wrote = wrote or w.nome
            if not reader then return true, w.nome, "sem_leitura" end
            local got
            for attempt = 1, 4 do      -- o clipboard do Android pode ser assincrono: ate ~0,45 s
                local ok2, g = pcall(reader)
                if ok2 then got = g end
                if ok2 and sameClip(g, text) then return true, w.nome, "confirmado" end
                if attempt < 4 then task.wait(0.15) end
            end
            if type(got) == "string" and #got > 0 and #got < #text and text:sub(1, #got) == got then
                truncated = true
            end
        end
    end
    if truncated then return false, wrote, "truncado" end
    if wrote then return true, wrote, "nao_confirmado" end
    return false, nil, "falhou"
end

-- ---------- DIAGNOSTICO: capacidades, compatibilidade e relatorio ----------
-- valor de uma consulta que pode falhar em alguns executores (nunca mostra mensagem de erro crua)
function DIAG.try(fn)
    local ok, v = pcall(fn)
    if ok and v ~= nil then return tostring(v) end
    return "indisponivel"
end

function DIAG.execName()
    local ok, n, v = pcall(function()
        if identifyexecutor then return identifyexecutor() end
    end)
    if ok and n then return tostring(n) .. (v and (" " .. tostring(v)) or "") end
    return "desconhecido"
end

-- { nome, presente, efeito se faltar, grupo }  (grupo "arq" = funcoes de arquivo)
function DIAG.caps()
    local function f(x) return type(x) == "function" end
    return {
        { "request/http_request", requestFn ~= nil, "sem isso o painel nao fala com a ponte por HTTP" },
        { "WebSocket.connect", wsConnect ~= nil, "so afeta a ponte completa (a compacta usa HTTP)" },
        { "loadstring", f(loadstr), "a ferramenta run_lua (executar scripts) nao funciona", "w" },
        { "writefile", f(writefile), "senha nao e salva; ferramentas de arquivo falham", "arq" },
        { "readfile", f(readfile), "senha nao e carregada; ferramentas de arquivo falham", "arq" },
        { "isfile", f(isfile), "idem", "arq" },
        { "isfolder", f(isfolder), "pasta mcp_painel nao e criada", "arq" },
        { "makefolder", f(makefolder), "pasta mcp_painel nao e criada", "arq" },
        { "listfiles", f(listfiles), "listar arquivos nao funciona", "arq" },
        { "delfile", f(delfile), "apagar arquivos nao funciona", "arq" },
        { "setclipboard (algum)", #clipboardWriters() > 0, "os botoes de copiar usam a janela de texto", "w" },
        { "getclipboard", clipboardReader() ~= nil, "a copia nao pode ser confirmada" },
        { "decompile", f(decompile), "a ferramenta decompile_script nao funciona", "w" },
        { "getgenv", f(getgenv), "alguns recursos avancados" },
        { "gethui", f(gethui), "o painel usa CoreGui/PlayerGui" },
    }
end

-- Devolve fatal (impede de armar) e warns (recursos limitados).
function DIAG.compat()
    local fatal, warns = {}, {}
    if requestFn == nil and wsConnect == nil then
        fatal[#fatal + 1] = "Executor (" .. DIAG.execName() .. ") sem request() e sem WebSocket: nao ha como falar com a ponte."
    end
    local okj, back = pcall(function()
        return HttpService:JSONDecode(HttpService:JSONEncode({ a = 1, b = { 1, 2 }, c = "x" }))
    end)
    if not okj or type(back) ~= "table" or back.a ~= 1 or type(back.b) ~= "table" or back.c ~= "x" then
        fatal[#fatal + 1] = "HttpService nao codifica/decodifica JSON direito (" .. tostring(back) .. ")."
    end
    if not parseBase(effectiveUrl()) then
        fatal[#fatal + 1] = "URL invalida: confira o campo URL (exemplo: http://192.168.0.10:8765)."
    end
    local missingFiles = {}
    for _, c in ipairs(DIAG.caps()) do
        if not c[2] then
            if c[4] == "arq" then missingFiles[#missingFiles + 1] = c[1]
            elseif c[4] == "w" then warns[#warns + 1] = "Falta " .. c[1] .. ": " .. c[3] .. "." end
        end
    end
    if #missingFiles > 0 then
        warns[#warns + 1] = "Faltam funcoes de arquivo (" .. table.concat(missingFiles, ", ") .. "): a senha nao sera salva e as ferramentas de arquivo falham."
    end
    return fatal, warns
end

function DIAG.mask(text)
    local pw = CFG.password
    if type(pw) == "string" and #pw >= 4 then
        local plain = pw:gsub("[%^%$%(%)%%%.%[%]%*%+%-%?]", "%%%0")
        text = text:gsub(plain, "***")
    end
    return text
end

function DIAG.buildFull()
    local L = {}
    local function add(s) L[#L + 1] = tostring(s) end
    add("===== RELATORIO DE ERRO - PAINEL MCP v" .. DIAG.version .. " =====")
    add("Gerado em: " .. DIAG.try(function() return os.date("%Y-%m-%d %H:%M:%S") end))
    add("")
    add("--- ERROS (do mais recente para o mais antigo) ---")
    if #DIAG.errors == 0 then add("(nenhum erro registrado nesta sessao)") end
    for i = #DIAG.errors, math.max(1, #DIAG.errors - 11), -1 do
        local e = DIAG.errors[i]
        add(string.format("[%s] %s %s", e.t, string.upper(e.level), e.title))
        add("   " .. e.detail:gsub("\n", "\n   "))
    end
    add("")
    add("--- AMBIENTE ---")
    add("Executor: " .. DIAG.execName())
    add("Roblox: " .. DIAG.try(function() return version() end))
    add("Plataforma: " .. DIAG.try(function() return UserInputService:GetPlatform() end) ..
        "  toque=" .. DIAG.try(function() return UserInputService.TouchEnabled end))
    add("Jogo: PlaceId=" .. tostring(game.PlaceId) .. " JobId=" .. tostring(game.JobId) .. " jogador=" .. tostring(player and player.Name))
    add("")
    add("--- CAPACIDADES DO EXECUTOR ---")
    for _, c in ipairs(DIAG.caps()) do
        add(string.format("%-24s %s%s", c[1], c[2] and "ok" or "FALTA", c[2] and "" or ("  <- " .. c[3])))
    end
    local fatal, warns = {}, {}
    local okc, f1, w1 = pcall(DIAG.compat)
    if okc then fatal, warns = f1 or {}, w1 or {} end
    add("Compatibilidade: " .. (#fatal == 0 and "ok para armar" or "IMPEDE ARMAR") .. "; avisos: " .. #warns)
    for _, x in ipairs(fatal) do add("   FATAL: " .. x) end
    for _, x in ipairs(warns) do add("   aviso: " .. x) end
    add("")
    add("--- CONFIGURACAO ---")
    add("URL usada: " .. DIAG.try(effectiveUrl))
    add("Campo URL: " .. tostring(CFG.url) .. "   porta: " .. tostring(CFG.port))
    add("Senha definida: " .. ((CFG.password or "") ~= "" and ("sim (" .. #CFG.password .. " caracteres)") or "NAO"))
    add("Filtros: so LAN=" .. tostring(CFG.lan_only) .. "  so Tailscale=" .. tostring(CFG.tailscale) .. "  max IAs=" .. tostring(CFG.max_ais))
    add("Pasta de arquivos: " .. tostring(CFG.folder))
    add("")
    add("--- ESTADO ---")
    local nSessions = 0
    for _ in pairs(STATE.sessions or {}) do nSessions = nSessions + 1 end
    local nBlack = 0
    for _ in pairs(STATE.blacklist or {}) do nBlack = nBlack + 1 end
    add("Armado=" .. tostring(STATE.armed) .. "  LINK=" .. tostring(STATE.link) .. "  fallback(polling)=" .. tostring(STATE.fallback))
    add("welcomed=" .. tostring(STATE.welcomed) .. "  wsFails=" .. tostring(STATE.wsFails) .. "  geracao=" .. tostring(STATE.gen))
    add("IP da ponte=" .. tostring(STATE.hostIp) .. "  IAs conectadas=" .. nSessions .. "  blacklist=" .. nBlack)
    add("Ultimo teste do /health: " .. tostring(STATE.lastCheck or "(nao feito)"))
    add("Ultimo /hello (polling): " .. tostring(STATE.lastHello or "(nao feito)"))
    add("Internet do executor (generate_204): " .. tostring(STATE.internet or "(nao testado)"))
    add("Ultima copia: " .. tostring(DIAG.lastCopy or "(nenhuma)"))
    add("")
    add("--- LOGS (" .. #STATE.logs .. " linhas) ---")
    for _, line in ipairs(STATE.logs) do add(line) end
    add("===== FIM DO RELATORIO =====")
    return DIAG.mask(table.concat(L, "\n"))
end

-- Relatorio COMPACTO para o clipboard (o Delta so copiou, de forma comprovada, textos de ~2,5 KB):
-- o resumo vem primeiro, o orcamento de bytes limita o resto e o fim traz a marca FIM
-- (se a marca nao aparecer ao colar, o texto foi cortado). O relatorio completo vai para o arquivo.
-- mode: nil/"compacto" (~2,4 KB) ou "ultra" (~1 KB). budget: limite de bytes opcional.
function DIAG.buildReport(mode, budget)
    local ultra = (mode == "ultra")
    budget = budget or (ultra and 1000 or 2400)
    local function cut(s, n)
        s = tostring(s):gsub("%s+", " ")
        if #s > n then return s:sub(1, n - 3) .. "..." end
        return s
    end
    local H = {}
    local function h(s) H[#H + 1] = s end
    h("PAINEL MCP v" .. DIAG.version .. " | " .. DIAG.try(function() return os.date("%H:%M:%S") end))
    h(cut(DIAG.execName(), 40) .. " | " .. DIAG.try(function() return tostring(UserInputService:GetPlatform()):gsub("Enum.Platform.", "") end)
        .. " | Roblox " .. DIAG.try(function() return version() end))
    h("URL: " .. DIAG.try(effectiveUrl) .. " | senha: " .. ((CFG.password or "") ~= "" and "sim" or "NAO")
        .. " | armado: " .. tostring(STATE.armed) .. " | LINK: " .. tostring(STATE.link))
    h("/health: " .. cut(STATE.lastCheck or "(nao testado)", 150))
    h("/hello: " .. cut(STATE.lastHello or "(nao testado)", 110))
    h("internet: " .. cut(STATE.internet or "(nao testado)", 80))
    local seen, shown = {}, 0
    for i = #DIAG.errors, 1, -1 do
        local e = DIAG.errors[i]
        local key = e.title .. "|" .. e.detail
        if not seen[key] and shown < (ultra and 1 or 3) then
            seen[key] = true
            shown = shown + 1
            h(string.upper(e.level) .. " [" .. e.t .. "] " .. e.title .. ": " .. cut(e.detail, ultra and 130 or 240))
        end
    end
    if shown == 0 then h("(nenhum erro registrado)") end
    if not ultra then
        local missing = {}
        for _, c in ipairs(DIAG.caps()) do if not c[2] then missing[#missing + 1] = c[1] end end
        h("funcoes ausentes: " .. (#missing == 0 and "nenhuma" or table.concat(missing, ", ")))
        local fatal, warns = {}, {}
        local okc, f1, w1 = pcall(DIAG.compat)
        if okc then fatal, warns = f1 or {}, w1 or {} end
        h("compat: " .. (#fatal == 0 and "ok para armar" or ("IMPEDE: " .. cut(fatal[1], 100))) .. " | avisos: " .. #warns)
        local nS, nB = 0, 0
        for _ in pairs(STATE.sessions or {}) do nS = nS + 1 end
        for _ in pairs(STATE.blacklist or {}) do nB = nB + 1 end
        h(string.format("LAN=%s TS=%s max=%s | IAs=%d black=%d | IP ponte=%s | ws=%s poll=%s",
            tostring(CFG.lan_only), tostring(CFG.tailscale), tostring(CFG.max_ais), nS, nB, tostring(STATE.hostIp),
            tostring(STATE.welcomed), tostring(STATE.fallback)))
        h("copia: " .. cut(DIAG.lastCopy or "-", 90))
    end
    local head = DIAG.mask(table.concat(H, "\n"))
    local room = budget - #head - 40
    local lines, reps = {}, {}
    local lastNorm
    local seenCopy = false
    for i = #STATE.logs, 1, -1 do
        local raw = STATE.logs[i]
        local isCopy = raw:find("Copia: ", 1, true) ~= nil
        if not (isCopy and seenCopy) then
            if isCopy then seenCopy = true end
            -- linhas repetidas (mesmo texto, so muda hora e numeros) viram uma linha com (xN)
            local norm = (raw:gsub("^%[[%d:]+%] ", ""))
            norm = (norm:gsub("%d+", "#"))
            if norm == lastNorm and #lines > 0 then
                reps[#lines] = reps[#lines] + 1
            else
                lastNorm = norm
                local ln = cut(raw, 105)
                if room - (#ln + 7) < 0 or #lines >= (ultra and 4 or 40) then break end
                room = room - (#ln + 7)
                lines[#lines + 1] = ln
                reps[#lines] = 1
            end
        end
    end
    local out = { head }
    if #lines > 0 then
        out[#out + 1] = "-- ultimos eventos --"
        for i = #lines, 1, -1 do
            out[#out + 1] = DIAG.mask(lines[i]) .. (reps[i] > 1 and (" (x" .. reps[i] .. ")") or "")
        end
    end
    out[#out + 1] = "FIM"
    local text = table.concat(out, "\n")
    if #text > budget then text = text:sub(1, budget - 5) .. "\nFIM" end
    return text
end

function DIAG.save()
    if not writefile then return false end
    local ok, report = pcall(DIAG.buildFull)
    if not ok then return false end
    DIAG.lastReport = report
    pcall(function()
        if makefolder and isfolder and not isfolder(CONFIG_DIR) then makefolder(CONFIG_DIR) end
        writefile(CONFIG_DIR .. "/ultimo_erro.txt", report)
    end)
    return true
end

-- Copia um texto com plano B: clipboard confirmado -> versao curta (se o texto for
-- grande demais) -> janela de texto para copiar na mao. Devolve "ok", "curto" ou "janela".
function DIAG.copyText(text, label, alt, prefix, suffix)
    local function say(msg) toast((prefix and (tostring(prefix) .. "  ") or "") .. msg) end
    local ok, via, st = writeClipboard(text)
    DIAG.lastCopy = string.format("%s: %s via %s (%s), %d bytes", label, ok and "ok" or "FALHOU", tostring(via), tostring(st), #text)
    log("Copia: " .. DIAG.lastCopy)
    if ok and st ~= "truncado" and st ~= "nao_confirmado" then
        say(label .. " copiado (" .. tostring(via) .. "). " .. (suffix or "Cole no chat."))
        return "ok", via, st
    end
    if (st == "truncado" or st == "falhou") and alt then
        local ok2, via2, st2 = writeClipboard(alt)
        DIAG.lastCopy = DIAG.lastCopy .. " | versao curta: " .. tostring(st2)
        if ok2 and st2 ~= "truncado" then
            say("O executor nao copia texto grande. Copiei a versao curta de " .. label .. ".")
            return "curto", via2, st2
        end
    end
    pcall(openClipWindow, alt or text)
    pcall(DIAG.save)
    if st == "nao_confirmado" then
        say("Nao consegui confirmar a copia. Se colar vier vazio, copie na janela de texto que abriu (segure o texto > Selecionar tudo > Copiar).")
    else
        say("O clipboard falhou. Copie na janela de texto que abriu (segure o texto > Selecionar tudo > Copiar).")
    end
    return "janela"
end

-- ---------- NOTIFICACAO DE ERRO (topo da tela, ~10 s) ----------
-- Dentro de do...end: os locais da notificacao saem de escopo e nao gastam o limite de 200.
do
local errW = math.min(560, W)
local errFrame = mk("Frame", {
    AnchorPoint = Vector2.new(0.5, 0),
    Position = UDim2.new(0.5, 0, 0, 8),
    Size = UDim2.fromOffset(errW, 108),
    BackgroundColor3 = C.dangerBg,
    BorderSizePixel = 0,
    Visible = false,
    ZIndex = 99,
}, gui)
corner(errFrame, 10)
local errStroke = stroke(errFrame, C.danger, 0.1, 1.5)
local errBar = mk("Frame", {
    Position = UDim2.fromOffset(0, 9),
    Size = UDim2.fromOffset(4, 90),
    BackgroundColor3 = C.danger,
    BorderSizePixel = 0,
    ZIndex = 100,
}, errFrame)
corner(errBar, 2)
local errTitle = mk("TextLabel", {
    Position = UDim2.fromOffset(16, 6),
    Size = UDim2.fromOffset(errW - 32, 18),
    BackgroundTransparency = 1,
    Text = "",
    TextColor3 = C.danger,
    Font = FONTB,
    TextSize = 13,
    TextXAlignment = Enum.TextXAlignment.Left,
    TextTruncate = Enum.TextTruncate.AtEnd,
    ZIndex = 100,
}, errFrame)
local errMsg = mk("TextLabel", {
    Position = UDim2.fromOffset(16, 26),
    Size = UDim2.fromOffset(errW - 32, 40),
    BackgroundTransparency = 1,
    Text = "",
    TextColor3 = C.text,
    Font = FONT,
    TextSize = 11,
    TextWrapped = true,
    TextXAlignment = Enum.TextXAlignment.Left,
    TextYAlignment = Enum.TextYAlignment.Top,
    ZIndex = 100,
}, errFrame)
local errCloseBtn = button(errFrame, "Fechar", errW - 16 - 190 - 8 - 90, 74, 90, 26, C.field, C.text)
local errCopyBtn = button(errFrame, "Copiar log", errW - 16 - 190, 74, 190, 26, C.danger, C.ink)

function DIAG.show(entry)
    local aviso = entry.level == "aviso"
    local col = aviso and C.warn or C.danger
    errTitle.Text = (aviso and "AVISO: " or "ERRO: ") .. entry.title
    errTitle.TextColor3 = col
    errBar.BackgroundColor3 = col
    errStroke.Color = col
    errFrame.BackgroundColor3 = aviso and C.panel2 or C.dangerBg
    errMsg.Text = tostring(entry.short or ""):sub(1, 180)
    errCopyBtn.Text = "Copiar log"
    errFrame.Visible = true
    DIAG.token = (DIAG.token or 0) + 1
    local my = DIAG.token
    task.delay(10, function()
        if DIAG.token == my and errFrame.Parent then errFrame.Visible = false end
    end)
end

local function keepBanner()
    DIAG.token = (DIAG.token or 0) + 1
    local my = DIAG.token
    task.delay(10, function()
        if DIAG.token == my and errFrame.Parent then errFrame.Visible = false end
    end)
end

function DIAG.copyReport()
    -- segundo toque logo depois de copiar = "nao colou": mostra o texto para copiar na mao
    if DIAG.copiedAt and os.clock() - DIAG.copiedAt < 20 then
        DIAG.copiedAt = nil
        local okb, rep = pcall(DIAG.buildReport, "compacto")
        pcall(openClipWindow, okb and rep or "(falha ao montar o relatorio)")
        toast("Janela aberta: segure o texto > Selecionar tudo > Copiar. O log completo esta em mcp_painel/ultimo_erro.txt")
        errCopyBtn.Text = "Copiar log"
        keepBanner()
        return
    end
    local okb, report = pcall(DIAG.buildReport, "compacto")
    if not okb then report = "Falha ao montar o relatorio: " .. tostring(report) end
    local oku, alt = pcall(DIAG.buildReport, "ultra")
    DIAG.lastReport = report
    pcall(DIAG.save)
    local result = DIAG.copyText(report, "Log", oku and alt or nil)
    if result ~= "janela" then
        DIAG.copiedAt = os.clock()
        errCopyBtn.Text = "Copiado! Nao colou? Toque"
        task.delay(20, function()
            if errCopyBtn.Parent and errCopyBtn.Text == "Copiado! Nao colou? Toque" then errCopyBtn.Text = "Copiar log" end
        end)
    end
    keepBanner()
end

errCloseBtn.Activated:Connect(DIAG.safe("errCloseBtn", function()
    errFrame.Visible = false
    DIAG.token = (DIAG.token or 0) + 1
end))
errCopyBtn.Activated:Connect(DIAG.safe("errCopyBtn", function()
    DIAG.copyReport()
end))

-- erros que aconteceram antes da interface existir
for _, entry in ipairs(DIAG.queue) do pcall(DIAG.show, entry) end
DIAG.queue = {}
end -- fim do escopo da notificacao de erro

loadAll()
urlBox.Text = CFG.url
portBox.Text = tostring(CFG.port)
pwdBox.Text = CFG.password
maxBox.Text = tostring(CFG.max_ais)
folderBox.Text = CFG.folder
lanCheck.set(CFG.lan_only)
tailCheck.set(CFG.tailscale)

saveBtn.Activated:Connect(DIAG.safe("saveBtn", function()
    syncForm()
    saveAll()
    ensureDir()
    toast("Senha salva. URL/porta/extras nao sao salvos.")
    refreshUI()
end))

armBtn.Activated:Connect(DIAG.safe("armBtn", function()
    syncForm()
    if STATE.armed then
        stopServer()
        toast("Servidor desarmado.")
    else
        if CFG.password == "" then
            toast("Crie uma senha antes de armar.")
            refreshUI()
            return
        end
            saveAll()
        startServer()
        if STATE.armed then toast("Armando servidor MCP...") end
    end
    refreshUI()
end))

copyBtn.Activated:Connect(DIAG.safe("copyBtn", function()
    syncForm()
    if CFG.password == "" then
        toast("Crie uma senha antes de copiar o pacote.")
        refreshUI()
        return
    end
    -- segundo toque (ate 8 s depois): abre o pacote COMPLETO numa janela para copiar na mao
    local offer = DIAG.offerFull
    if offer and os.clock() < offer.untilT then
        DIAG.offerFull = nil
        openClipWindow(offer.text)
        toast("Pacote completo na janela: segure o texto > Selecionar tudo > Copiar.")
        copyBtn.Text = "Copiar pacote para IA"
        return
    end
    -- pcall: um erro ao montar o texto nao pode "matar" o botao em silencio
    local built, full = pcall(buildAiPackage, true)
    if not built or type(full) ~= "string" or full == "" then
        DIAG.report("Falha ao montar o pacote para a IA", tostring(full))
        return
    end
    local okS, short = pcall(buildAiPackage, false)
    if not okS then short = nil end
    -- o pacote completo tambem vai para um arquivo: se o texto nao colar inteiro, anexe o arquivo na IA
    local saved = false
    pcall(function()
        if writefile and makefolder and isfolder then
            if not isfolder(CONFIG_DIR) then makefolder(CONFIG_DIR) end
            writefile(CONFIG_DIR .. "/PACOTE_PARA_IA.txt", full)
            saved = true
        end
    end)
    if clipboardReader() ~= nil then
        -- da para conferir a copia: tenta o completo e cai para o curto se o executor cortar
        local result = DIAG.copyText(full, "Pacote", short)
        if result ~= "janela" then
            copyBtn.Text = "Pacote copiado!"
            task.delay(2.2, function()
                if copyBtn and copyBtn.Parent then copyBtn.Text = "Copiar pacote para IA" end
            end)
        end
    else
        -- sem getclipboard nao ha como saber se um texto grande foi copiado inteiro: copia o curto (seguro)
        local result = DIAG.copyText(short or full, "Instrucoes", nil, nil,
            "O codigo da ponte vai em arquivo" .. (saved and " (mcp_painel/PONTE_MCP.py ou PACOTE_PARA_IA.txt)" or "") ..
            ": anexe na IA. Ou toque de novo aqui para o pacote completo.")
        if result ~= "janela" then
            copyBtn.Text = "Abrir pacote completo"
            DIAG.offerFull = { text = full, untilT = os.clock() + 8 }
            task.delay(8, function()
                if copyBtn and copyBtn.Parent and copyBtn.Text == "Abrir pacote completo" then
                    copyBtn.Text = "Copiar pacote para IA"
                end
            end)
        end
    end
end))

clipCopyBtn.Activated:Connect(DIAG.safe("clipCopyBtn", function()
    local pkg = clipText.Text or ""
    if pkg == "" then
        toast("Nada para copiar.")
        return
    end
    local ok, via, st = writeClipboard(pkg)
    if ok and st ~= "truncado" then
        toast("Copiado (" .. tostring(via) .. "). Cole na IA.")
        closeClipWindow()
    else
        pcall(function()
            clipText:CaptureFocus()
            clipText.CursorPosition = #clipText.Text + 1
            clipText.SelectionStart = 1
        end)
        toast("Ainda sem clipboard. Segure o texto e escolha Copiar.")
    end
end))

testBtn.Activated:Connect(DIAG.safe("testBtn", function()
    syncForm()
    local base = parseBase(effectiveUrl())
    if not base then
        toast("URL invalida. Confira o campo URL.")
        return
    end
    if not requestFn then
        toast("Este executor nao tem request(); nao da para testar daqui.")
        return
    end
    local old = testBtn.Text
    testBtn.Text = "Testando..."
    task.spawn(DIAG.safe("Testar conexao", function()
        -- request() sem tempo limite trava em endereco que nao responde: limite de 8 s por teste
        local function probe(url)
            local box = { done = false }
            local t0 = os.clock()
            task.spawn(function()
                local ok, res = pcall(requestFn, { Url = url, Method = "GET", Headers = { Accept = "application/json" } })
                box.ok, box.res, box.done = ok, res, true
            end)
            while not box.done and (os.clock() - t0) < 8 do task.wait(0.1) end
            local r = { ms = math.floor((os.clock() - t0) * 1000), code = 0, body = "" }
            if not box.done then
                r.err = "sem resposta em 8 s"
            elseif not box.ok then
                r.err = tostring(box.res)
            elseif type(box.res) == "table" then
                r.code = tonumber(box.res.StatusCode or box.res.status or box.res.Status or 0) or 0
                r.body = tostring(box.res.Body or box.res.body or "")
            end
            return r
        end
        local function show(r) return r.code ~= 0 and ("HTTP " .. r.code .. " em " .. r.ms .. " ms") or ("FALHOU em " .. r.ms .. " ms: " .. tostring(r.err)) end
        local main = probe(base.http .. "/health")
        local host = base.hostport:match("^([^:]+)") or ""
        local loop
        if host ~= "127.0.0.1" and host ~= "localhost" then
            loop = probe("http://127.0.0.1:" .. portText() .. "/health")
        end
        local net = probe("https://www.google.com/generate_204")
        STATE.internet = show(net)
        local info
        if main.code == 200 then
            local okj, data = pcall(HttpService.JSONDecode, HttpService, main.body)
            if okj and type(data) == "table" then
                info = data
                if type(data.ips) == "table" then STATE.hostIps = data.ips end
                if type(data.host_ip) == "string" and data.host_ip ~= "" then
                    STATE.hostIp = data.host_ip
                end
                refreshUI()
            end
        end
        local short
        if main.code == 200 then
            local ver = info and tostring(info.versao or "?") or "?"
            if info and info.painel ~= nil then
                short = "Ponte OK (" .. ver .. ") e painel conectado. Pode usar a IA."
            else
                short = "Ponte OK (" .. ver .. "), mas o painel ainda nao conectou. Arme o servidor e veja o LINK."
                if info and info.veredito then short = short .. " " .. tostring(info.veredito) end
            end
        elseif main.code == 0 then
            short = "Nao alcancei a ponte em " .. base.http .. " (" .. tostring(main.err) .. ")."
            if net.code ~= 0 then
                short = short .. " A internet do executor funciona, entao o problema e a ponte/URL: use a URL que a IA mandar."
            else
                short = short .. " O executor tambem nao acessa a internet (" .. tostring(net.err) .. "): confira a rede/VPN do celular."
            end
        else
            short = "A ponte respondeu HTTP " .. tostring(main.code) .. ". Esse endereco nao parece ser a ponte MCP."
        end
        -- relatorio completo, copiado para colar no chat
        local L = {}
        local function add(line) L[#L + 1] = line end
        add("DIAGNOSTICO DO PAINEL MCP (v" .. DIAG.version .. ")")
        add("Resultado: " .. short)
        add("URL usada: " .. base.http)
        add("Senha definida: " .. (CFG.password ~= "" and "sim" or "NAO"))
        add("Armado: " .. (STATE.armed and "sim" or "NAO") .. "   LINK: " .. tostring(STATE.link))
        add(string.format("Executor: request=%s websocket=%s clipboard=%s writefile=%s",
            tostring(requestFn ~= nil), tostring(wsConnect ~= nil), tostring(setclipboard ~= nil), tostring(writefile ~= nil)))
        add("GET " .. base.http .. "/health -> " .. show(main))
        if main.code ~= 0 then add("Corpo: " .. main.body:sub(1, 400)) end
        if loop then add("GET http://127.0.0.1:" .. portText() .. "/health (neste aparelho) -> " .. show(loop)) end
        add("GET https://www.google.com/generate_204 (internet do executor) -> " .. show(net))
        add("")
        add(DIAG.buildReport("compacto", 1500))
        local report = table.concat(L, "\n")
        DIAG.copyText(report, "Diagnostico", nil, short)
        testBtn.Text = old
    end))
end))

refreshAisBtn.Activated:Connect(DIAG.safe("refreshAisBtn", function()
    lastAisSig = nil
    refreshUI()
    toast("Lista atualizada.")
end))

blAdd.Activated:Connect(DIAG.safe("blAdd", function()
    local ip = trim(blInput.Text)
    if ip == "" then toast("Digite um IP."); return end
    addBlacklist(ip)
    blInput.Text = ""
    toast("Adicionado: " .. ip)
    refreshUI()
end))

-- ---------- JANELA: ABRIR / FECHAR / ARRASTAR COM TRAVA ----------
local function setRootOffset(ox, oy)
    local v = viewportSize()
    local maxX = math.max(0, math.floor(v.X / 2 - W / 2 - 10))
    local maxY = math.max(0, math.floor(v.Y / 2 - H / 2 - 10))
    ox = math.clamp(ox, -maxX, maxX)
    oy = math.clamp(oy, -maxY, maxY)
    root.Position = UDim2.new(0.5, ox, 0.5, oy)
end

local function setOpen(v)
    root.Visible = v and true or false
    if root.Visible then
        setRootOffset(0, 0)
        launcher.Text = "X"
        launcher.TextSize = 18
    else
        launcher.Text = "MCP"
        launcher.TextSize = 13
    end
end

closeBtn.Activated:Connect(DIAG.safe("closeBtn", function() setOpen(false) end))
minBtn.Activated:Connect(DIAG.safe("minBtn", function() setOpen(false) end))

local panelDrag, pStart, pStartPos = false, nil, nil
dragZone.InputBegan:Connect(function(input)
    if not gui.Parent then return end
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        panelDrag = true
        pStart = input.Position
        pStartPos = Vector2.new(root.Position.X.Offset, root.Position.Y.Offset)
    end
end)

-- ---------- BOTAO FLUTUANTE: SEGURAR / ARRASTAR / TRAVA ----------
local function launcherCenter()
    local v = viewportSize()
    return Vector2.new(
        launcher.Position.X.Scale * v.X + launcher.Position.X.Offset,
        launcher.Position.Y.Scale * v.Y + launcher.Position.Y.Offset
    )
end

local function setLauncherCenter(p)
    local v = viewportSize()
    local sz = launcher.AbsoluteSize
    if sz.X < 10 then sz = Vector2.new(64, 64) end
    local m = 8
    local x, y = p.X, p.Y
    local minX, maxX = sz.X / 2 + m, v.X - sz.X / 2 - m
    local minY, maxY = sz.Y / 2 + m, v.Y - sz.Y / 2 - m
    if maxX < minX then x = v.X / 2 else x = math.clamp(x, minX, maxX) end
    if maxY < minY then y = v.Y / 2 else y = math.clamp(y, minY, maxY) end
    launcher.Position = UDim2.fromOffset(x, y)
end

local hold = { active = false, moved = false, fired = false, token = 0, start = nil, startPos = nil }
launcher.InputBegan:Connect(function(input)
    if not gui.Parent then return end
    if input.UserInputType ~= Enum.UserInputType.MouseButton1
        and input.UserInputType ~= Enum.UserInputType.Touch then return end
    hold.active = true
    hold.moved = false
    hold.fired = false
    hold.start = input.Position
    hold.startPos = launcherCenter()
    hold.token = hold.token + 1
    local my = hold.token
    task.delay(0.32, function()
        if not gui.Parent then return end
        if hold.active and not hold.moved and hold.token == my then
            hold.fired = true
            hold.token = hold.token + 1
            setOpen(not root.Visible)
        end
    end)
end)

UserInputService.InputChanged:Connect(function(input)
    if not gui.Parent then return end
    if hold.active then
        if input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch then
            local d = input.Position - hold.start
            if d.Magnitude > 8 then
                if not hold.moved then
                    hold.moved = true
                    hold.token = hold.token + 1
                end
                setLauncherCenter(Vector2.new(hold.startPos.X + d.X, hold.startPos.Y + d.Y))
            end
        end
    end
    if panelDrag and (input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch) then
        local d = input.Position - pStart
        setRootOffset(pStartPos.X + d.X, pStartPos.Y + d.Y)
    end
end)

UserInputService.InputEnded:Connect(function(input)
    if not gui.Parent then return end
    if input.UserInputType ~= Enum.UserInputType.MouseButton1
        and input.UserInputType ~= Enum.UserInputType.Touch then return end
    panelDrag = false
    if hold.active then
        local moved, fired = hold.moved, hold.fired
        hold.active = false
        hold.token = hold.token + 1
        setLauncherCenter(launcherCenter())
        if not moved and not fired then
            if root.Visible then
                setOpen(false)
            else
                toast("Segure o botao MCP para abrir o menu.")
            end
        end
    end
end)

pcall(function()
    local cam = workspace.CurrentCamera
    if cam then
        cam:GetPropertyChangedSignal("ViewportSize"):Connect(function()
            setRootOffset(root.Position.X.Offset, root.Position.Y.Offset)
            setLauncherCenter(launcherCenter())
        end)
    end
end)

-- ---------- INICIO ----------
ensureDir()
pcall(function()
    if writefile and isfolder and isfolder(CONFIG_DIR) then
        writefile(CONFIG_DIR .. "/PONTE_MCP.py", BRIDGE_SRC)
    end
end)
selectTab("config")
refreshUI()
task.defer(function()
    setLauncherCenter(launcherCenter())
    setRootOffset(0, 0)
end)

task.spawn(function()
    while gui.Parent do
        task.wait(1)
        pcall(refreshUI)
    end
end)

log("Painel MCP v" .. DIAG.version .. " carregado. Configure a URL, a senha e clique em Salvar.")
task.delay(1, function()
    pcall(toast, "Painel MCP v" .. DIAG.version .. ". Cole no campo URL o endereco que a IA mandou (127.0.0.1 so vale se a ponte roda neste aparelho), salve e arme.")
end)
