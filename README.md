--[[
=====================================================================
  MCP PAINEL - SERVIDOR MCP DENTRO DO DELTA EXECUTOR (Luau)
---------------------------------------------------------------------
  Base: "meu-script-de-IA", "versionV2.0" e "test_bugs".
  Este e o script que voce executa no Delta.

  O cerebro do servidor MCP roda AQUI: protocolo JSON-RPC, ferramentas,
  senha obrigatoria, limite de IAs, expulsar/bloquear e blacklist.

  O Roblox nao aceita conexao de entrada (ninguem "entra" no celular).
  Por isso o script DISCA para fora no endereco configurado. Do outro
  lado fica a PONTE (PONTE_MCP.py), que so repassa bytes. Quem manda
  as regras e este script Lua, nao a ponte.

  USO RAPIDO (detalhes na aba Instrucoes do painel):
   1) PC/Termux: python PONTE_MCP.py --serve --token SUA_SENHA
   2) Delta: execute este arquivo e SEGURE o botao "MCP" (0,3s).
   3) Painel: URL = http://IP-DO-PC:8765 | Senha = SUA_SENHA
      Salvar -> Armar servidor. (LAN/Tailscale sao extras opcionais.)
   4) IA: rode  python PONTE_MCP.py --stdio --token SUA_SENHA
      (ou aponte para http://IP-DO-PC:8765/mcp com Bearer SUA_SENHA)

  TRANSPORTE (v2.4): reconexao com backoff, ping e watchdog no WebSocket,
  timeout em toda chamada HTTP e polling com um pedido por thread. Isto
  corrige quedas silenciosas; NAO resolve bloqueio de rede (Android,
  Tailscale, ACL): para isso use  python PONTE_MCP.py --doctor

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
    if not hp:match(":%d+$") then hp = hp .. ":" .. portText() end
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
    local oldPrint = print
    local function capture(...)
        local parts = {}
        for i = 1, select("#", ...) do parts[#parts + 1] = tostring(select(i, ...)) end
        logs[#logs + 1] = table.concat(parts, " ")
        if #logs > 200 then table.remove(logs, 1) end
    end
    local hooked = pcall(function() print = capture end)
    local ok, res = pcall(fn)
    if hooked then pcall(function() print = oldPrint end) end
    local text = ""
    if #logs > 0 then text = table.concat(logs, "\n") end
    return { ok = ok, output = text, result = tostring(res) }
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
                if ip ~= "" then add(scheme .. ip .. ":" .. port .. "/mcp") end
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
        local args = params.arguments or {}
        local t = findTool(name)
        if not t then
            return {
                jsonrpc = "2.0", id = id,
                result = { content = { { type = "text", text = "ferramenta desconhecida: " .. tostring(name) } }, isError = true },
            }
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
        task.spawn(function()
            local resp = handleEnvelope(msg)
            wsSend({ type = "response", id = msg.id, body = resp or "" })
        end)
    elseif t == "error" then
        local m = tostring(msg.message or "erro")
        log("Ponte: " .. m)
        if m:lower():find("senha", 1, true) then
            STATE.armed = false
            STATE.link = "senha da ponte recusada"
            pcall(toast, "A ponte recusou a senha. Confira e arme de novo.")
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
    task.spawn(function()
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
    end)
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
    task.spawn(function()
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
                log("Ponte recusou a senha da ponte (403).")
                pcall(toast, "A ponte recusou a senha. Confira e arme de novo.")
                STATE.polling = nil
                return
            end
            if not cid then
                fails = fails + 1
                local delay = backoffDelay(fails)
                STATE.link = "offline"
                log(string.format("Ponte offline (%s). Tentando em %.0fs.", tostring(herr or code), delay))
                task.wait(delay)
            else
                fails = 0
                STATE.link = "conectado (polling)"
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
                            task.spawn(function()
                                local resp = handleEnvelope(env)
                                httpJson("POST", base.http .. "/send", { id = env.id, peer = env.peer, body = resp or "" }, 15)
                            end)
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
    end)
    return true
end

startServer = function()
    if CFG.password == "" then
        STATE.link = "sem senha"
        pcall(toast, "Crie uma senha antes de armar.")
        return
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
    task.spawn(function()
        local ok = false
        if wsConnect then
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
                toast("Executor sem WebSocket e sem request().")
                log("Sem transporte de rede.")
            end
        end
    end)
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
    btn.Activated:Connect(function() set(not checked) end)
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
    b.Activated:Connect(function() selectTab(t.id) end)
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

clipCloseBtn.Activated:Connect(closeClipWindow)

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
  a) No PC/Termux, rode a ponte:
       python PONTE_MCP.py --serve --token SUA_SENHA

  b) No Delta, execute este script e SEGURE o botao "MCP" (0,3s).
     A URL do campo abaixo e o endereco que o DELTA usa para achar a
     ponte. Se a ponte roda no mesmo aparelho, use 127.0.0.1 (padrao).
     A IA pode precisar de outro IP (LAN/Tailscale). O pacote copiado
     lista os IPs que a ponte informou.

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
  Opcao A - stdio (recomendada):
    No MCP da IA, use o comando:
       python PONTE_MCP.py --stdio --token SUA_SENHA --url http://127.0.0.1:8765/mcp
    (se a ponte ja estiver rodando com --serve, o --url acima aponta
     para ela; se nao estiver, o --stdio sobe a ponte sozinho)

  Opcao B - HTTP:
    URL:    http://IP-DO-PC:8765/mcp
    Header: Authorization: Bearer SUA_SENHA
    Opcional: X-Client-Name: NomeDoAgente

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
  - LINK "offline": a ponte nao esta rodando ou o IP/porta esta errado.
    Confira se o celular e o PC estao na mesma rede (ou no Tailscale).
  - IA recebeu HTTP 000 / timeout: quase sempre a ponte nao estava no ar,
    presa em 127.0.0.1 (rode com --host 0.0.0.0) ou o Tailscale/ACL
    bloqueando a porta. Teste de outro aparelho:
       curl http://IP-DA-PONTE:8765/health
    Se /health nao abrir, o problema e rede/firewall, nao o Lua.
  - A ponte mostra no inicio um "Teste local de GET /health por interface".
    Se 100.x passa ali mas falha de fora, e Shields up/ACL/rota, nao bind.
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
humanBtn.Activated:Connect(function() setHelpMode("humano") end)
aiBtn.Activated:Connect(function() setHelpMode("ia") end)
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
        kb.Activated:Connect(function()
            s.kicked = true
            toast("IA expulsa: " .. tostring(ip))
            refreshUI()
        end)
        local bb = button(row, "Bloquear", innerW - 76, 11, 68, 28, C.danger, C.text)
        bb.Activated:Connect(function()
            addBlacklist(ip)
            s.kicked = true
            toast("IP bloqueado: " .. tostring(ip))
            refreshUI()
        end)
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
        rb.Activated:Connect(function()
            removeBlacklist(ip)
            toast("Removido: " .. tostring(ip))
            refreshUI()
        end)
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
    statusBox.Text = "Ponte: " .. tostring(STATE.link)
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
    local portPart = hp:match("(:%d+)$") or (":" .. portText())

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

-- Texto copiado: dados de conexao + MINI-INSTRUCAO. O guia completo
-- (ferramentas, permissoes, regras) vem do proprio servidor no initialize.
local function buildAiPackage()
    local urls = publicUrlList()
    local main = urls[1] or (effectiveUrl() .. "/mcp")
    local senha = (CFG.password ~= "" and CFG.password) or "<DEFINA-UMA-SENHA-NO-PAINEL>"
    local health = main:gsub("/mcp$", "") .. "/health"
    local modes = securityModes()

    local lines = {
        "MINI-INSTRUCAO: conecte-se ao meu servidor MCP do Roblox (Delta Executor).",
        "",
        "1) Transporte: JSON-RPC 2.0 via HTTP POST (Streamable HTTP simples, sem SSE).",
        "2) URL principal: " .. main,
        "3) Header obrigatorio: Authorization: Bearer " .. senha,
        "4) Opcional: X-Client-Name: SeuNome (aparece na lista de IAs do painel).",
        "5) Cliente que so fala stdio: python PONTE_MCP.py --stdio --token "
            .. senha .. " --url " .. main,
        "6) Teste sem senha: GET " .. health,
        "   - nao respondeu: ponte offline, Termux dormindo ou Tailscale 'Shields up'.",
        "   - respondeu mas /mcp deu 503: painel nao armado. Avise o dono.",
    }
    if CFG.lan_only or CFG.tailscale then
        lines[#lines + 1] = "7) Filtro de rede ativo: " .. modes .. ". Fora disso a resposta e 403."
    else
        lines[#lines + 1] = "7) Modo publico: aceita qualquer IP, mas SEMPRE exige a senha acima."
    end
    lines[#lines + 1] = "8) Ao conectar, siga initialize.instructions / mcp://painel/guia"
    lines[#lines + 1] = "   e comece com status {} e depois map_scan {depth=2, limit=400}."

    if #urls > 1 then
        lines[#lines + 1] = ""
        lines[#lines + 1] = "OUTRAS URLS (se a principal nao abrir):"
        for i = 2, #urls do
            lines[#lines + 1] = "   - " .. urls[i]
        end
    end

    local host = main:match("^%a+://([^:/]+)")
    if host and isLoopback(host) then
        lines[#lines + 1] = ""
        lines[#lines + 1] = "ATENCAO: 127.0.0.1 so vale no proprio aparelho da ponte."
        lines[#lines + 1] = "Use uma URL de LAN/Tailscale para a IA de outro aparelho."
    end
    return table.concat(lines, "\n")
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

-- Tenta todos os escritores e confere a leitura quando possivel.
-- Devolve true + nome do metodo que funcionou.
local function writeClipboard(text)
    local reader = clipboardReader()
    local writers = clipboardWriters()
    for i = 1, #writers do
        local w = writers[i]
        local ok, res = pcall(w.f, text)
        if ok and res ~= false then
            if reader then
                local ok2, got = pcall(reader)
                if ok2 and sameClip(got, text) then return true, w.nome end
            else
                return true, w.nome
            end
        end
    end
    return false, nil
end

loadAll()
urlBox.Text = CFG.url
portBox.Text = tostring(CFG.port)
pwdBox.Text = CFG.password
maxBox.Text = tostring(CFG.max_ais)
folderBox.Text = CFG.folder
lanCheck.set(CFG.lan_only)
tailCheck.set(CFG.tailscale)

saveBtn.Activated:Connect(function()
    syncForm()
    saveAll()
    ensureDir()
    toast("Senha salva. URL/porta/extras nao sao salvos.")
    refreshUI()
end)

armBtn.Activated:Connect(function()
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
        toast("Armando servidor MCP...")
    end
    refreshUI()
end)

copyBtn.Activated:Connect(function()
    syncForm()
    if CFG.password == "" then
        toast("Crie uma senha antes de copiar o pacote.")
        refreshUI()
        return
    end
    -- pcall: um erro ao montar o texto nao pode "matar" o botao em silencio
    local built, pkg = pcall(buildAiPackage)
    if not built or type(pkg) ~= "string" or pkg == "" then
        toast("Falha ao montar o pacote: " .. tostring(pkg))
        return
    end
    local ok, via = writeClipboard(pkg)
    if ok then
        copyBtn.Text = "Pacote copiado!"
        toast("Pacote copiado (" .. tostring(via) .. "). Cole na IA.")
        task.delay(2.2, function()
            if copyBtn and copyBtn.Parent then copyBtn.Text = "Copiar pacote para IA" end
        end)
    else
        local opened = pcall(openClipWindow, pkg)
        if opened then
            toast("Clipboard falhou. Copie manualmente na janela que abriu.")
        else
            toast("Clipboard falhou. Use a URL: " .. effectiveUrl() .. "/mcp")
        end
    end
end)

clipCopyBtn.Activated:Connect(function()
    local pkg = clipText.Text or ""
    if pkg == "" then
        toast("Nada para copiar.")
        return
    end
    local ok, via = writeClipboard(pkg)
    if ok then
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
end)

testBtn.Activated:Connect(function()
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
    task.spawn(function()
        local ok, res = pcall(requestFn, {
            Url = base.http .. "/health",
            Method = "GET",
            Headers = { Accept = "application/json" },
        })
        local code, body = 0, ""
        if ok and type(res) == "table" then
            code = tonumber(res.StatusCode or res.status or res.Status or 0) or 0
            body = tostring(res.Body or res.body or "")
        end
        if code == 200 then
            local okj, data = pcall(HttpService.JSONDecode, HttpService, body)
            if okj and type(data) == "table" then
                if type(data.ips) == "table" then STATE.hostIps = data.ips end
                if type(data.host_ip) == "string" and data.host_ip ~= "" then
                    STATE.hostIp = data.host_ip
                end
                refreshUI()
            end
            local waiting = body:find('"aguardando_painel":true', 1, true) ~= nil
                or body:find('"aguardando_painel": true', 1, true) ~= nil
            if waiting then
                toast("Ponte OK, mas o painel ainda nao conectou. Veja o LINK.")
            else
                toast("Ponte OK e painel conectado. Pode usar a IA.")
            end
        elseif code == 0 then
            toast("Nao alcancei a ponte. Confira IP, porta, Termux e Tailscale.")
        else
            toast("A ponte respondeu HTTP " .. tostring(code) .. ".")
        end
        testBtn.Text = old
    end)
end)

refreshAisBtn.Activated:Connect(function()
    lastAisSig = nil
    refreshUI()
    toast("Lista atualizada.")
end)

blAdd.Activated:Connect(function()
    local ip = trim(blInput.Text)
    if ip == "" then toast("Digite um IP."); return end
    addBlacklist(ip)
    blInput.Text = ""
    toast("Adicionado: " .. ip)
    refreshUI()
end)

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

closeBtn.Activated:Connect(function() setOpen(false) end)
minBtn.Activated:Connect(function() setOpen(false) end)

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

log("Painel MCP carregado. Configure a URL, a senha e clique em Salvar.")
=== ARQUIVO: PONTE_MCP.py ===
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
=====================================================================
  PONTE_MCP.py  -  cabo entre a sua IA e o painel MCP do Delta
---------------------------------------------------------------------
  O servidor MCP de verdade (JSON-RPC, ferramentas, senha, limite de
  IAs, expulsar/bloquear, blacklist) roda no script Luau dentro do
  Delta. Esta ponte so repassa bytes:

      IA (Claude Code / Cursor / HTTP)  <->  PONTE_MCP.py  <->  Delta

  O Roblox nao aceita conexao de entrada, entao quem conecta e o Lua.

  MODO SERVIDOR (deixe rodando no PC/Termux):
      python PONTE_MCP.py --serve --token SUA_SENHA

  MODO DIAGNOSTICO (rode ANTES de culpar o codigo; nao precisa de IA):
      python PONTE_MCP.py --doctor
      (abre a ponte por 90 s, testa cada IP e MOSTRA quando outro
       aparelho consegue chegar ate ela; use --doctor-wait N)

  MODO IA / stdio (use como comando do servidor MCP):
      python PONTE_MCP.py --stdio --token SUA_SENHA
      (se a ponte ainda nao estiver rodando, o --stdio sobe uma)

  So usa a biblioteca padrao do Python. Nada para instalar.

  v1.3.0 - correcoes: fila de conexoes maior (backlog 128), timeout e
  keepalive TCP, WebSocket com ping/pong e deteccao de painel morto,
  corpo chunked, validacao do handshake WS, /health sem bloquear,
  contadores de conexoes EXTERNAS, veredito em uma linha, --doctor.
=====================================================================
"""

import argparse
import base64
import binascii
import errno
import hashlib
import json
import os
import secrets
import shutil
import signal
import socket
import struct
import subprocess
import sys
import threading
import time
import traceback
import urllib.error
import urllib.request
import uuid
from collections import deque
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import urlparse, parse_qs

VERSION = "1.3.0"
WS_GUID = "258EAFA5-E914-47DA-95CA-C5AB0DC85B11"
MAX_BODY = 8 * 1024 * 1024
POLL_HOLD = 10.0          # segundos que /next segura a conexao
CLIENT_TTL = 180.0        # cliente polling sem falar por 3 min some
BACKLOG = 128             # fila de conexoes pendentes do listen() (era 5)
HANDLER_TIMEOUT = 120.0   # timeout de socket dos handlers HTTP (keep-alive ocioso)
WS_IO_TIMEOUT = 5.0       # granularidade da leitura WS (para o keepalive rodar)
WS_PING_EVERY = 20.0      # ping de aplicacao {"type":"ping"} para o painel
WS_DEAD_AFTER = 90.0      # sem receber NADA por tanto tempo = painel morto
IP_REFRESH_EVERY = 5.0    # releitura das interfaces (fora do caminho do request)
DEFAULT_PORT = 8765

VERBOSE = False


def log(*args):
    print("[ponte]", *args, file=sys.stderr, flush=True)


def vlog(*args):
    if VERBOSE:
        log(*args)


def now():
    return time.time()


def client_ip(addr):
    ip = (addr or ("?", 0))[0]
    if ip.startswith("::ffff:"):
        ip = ip[7:]
    return ip


def detect_host_ip():
    s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    try:
        s.connect(("8.8.8.8", 80))
        return s.getsockname()[0]
    except OSError:
        return "127.0.0.1"
    finally:
        s.close()


def ip_class(ip):
    """Classifica o IP do cliente: loopback, tailscale, lan ou publico."""
    ip = (ip or "").strip()
    if ip.startswith("::ffff:"):
        ip = ip[7:]
    if ip == "::1" or ip.startswith("127."):
        return "loopback"
    parts = ip.split(".")
    if len(parts) == 4:
        try:
            a, b = int(parts[0]), int(parts[1])
        except ValueError:
            return "desconhecido"
        if a == 100 and 64 <= b <= 127:
            return "tailscale"
        if a == 10 or (a == 192 and b == 168) or (a == 172 and 16 <= b <= 31):
            return "lan"
        if a == 169 and b == 254:
            return "lan"
        return "publico"
    if ":" in ip:
        return "ipv6"
    return "desconhecido"


def _ips_from_ip_command():
    """Le os IPv4 das interfaces com `ip -4 -o addr` (melhor esforco)."""
    exe = shutil.which("ip")
    if not exe:
        return []
    try:
        out = subprocess.run([exe, "-4", "-o", "addr", "show"], capture_output=True,
                             text=True, timeout=2).stdout
    except Exception:
        return []
    found = []
    for line in out.splitlines():
        parts = line.split()
        if "inet" in parts:
            idx = parts.index("inet")
            if idx + 1 < len(parts):
                found.append(parts[idx + 1].split("/")[0])
    return found


def _ips_from_hostname(timeout=1.5):
    """getaddrinfo(hostname) pode travar no Android; roda com limite de tempo."""
    box = []

    def work():
        try:
            for info in socket.getaddrinfo(socket.gethostname(), None, socket.AF_INET):
                box.append(info[4][0])
        except OSError:
            pass

    t = threading.Thread(target=work, daemon=True)
    t.start()
    t.join(timeout)
    return list(box)


def detect_ips():
    """IPs uteis desta maquina: LAN, Tailscale (100.64/10) e loopback."""
    ips = []

    def add(ip):
        if ip and ip not in ips and not ip.startswith("0."):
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
    # Interfaces reais (acha o 100.x do Tailscale mesmo sem rota de teste).
    via_ip = [ip for ip in _ips_from_ip_command()
              if not ip.startswith("127.") and not ip.startswith("169.254.")]
    for ip in via_ip:
        add(ip)
    # Alguns Androids nao tem rota default no momento do teste nem o comando
    # `ip`; entao tenta resolver o proprio hostname para achar a IP.
    if not via_ip:
        for ip in _ips_from_hostname():
            if ip and not ip.startswith("127."):
                add(ip)
    add("127.0.0.1")
    # deixa loopback por ultimo
    ips.sort(key=lambda ip: ip.startswith("127."))
    return ips


def pick_host_ip(ips):
    return next((ip for ip in ips if not ip.startswith("127.")), detect_host_ip())


def token_ok(a, b):
    if not a or not b:
        return False
    try:
        return secrets.compare_digest(str(a), str(b))
    except Exception:
        return False


def is_termux():
    return "com.termux" in os.environ.get("PREFIX", "") or "com.termux" in os.environ.get("HOME", "")


def _local_opener():
    """Opener sem proxy: http_proxy no ambiente nao pode desviar teste local."""
    return urllib.request.build_opener(urllib.request.ProxyHandler({}))


# ------------------------------------------------------------------
#  CLIENTES (o Lua conectado) e PEDIDOS PENDENTES (a IA esperando)
# ------------------------------------------------------------------
class Pending:
    __slots__ = ("event", "body", "created")

    def __init__(self):
        self.event = threading.Event()
        self.body = None
        self.created = now()


class Client:
    """Um painel Lua conectado, por WebSocket ou por polling."""

    def __init__(self, cid, transport, token="", name="", peer="", ws=None):
        self.id = cid
        self.transport = transport      # "ws" ou "poll"
        self.token = token
        self.name = name or ("painel-" + cid[:6])
        self.peer = peer
        self.ws = ws
        self.queue = deque()
        self.cond = threading.Condition()
        self.last = now()
        self.dead = False
        self.host_ip = None

    def alive(self):
        if self.dead:
            return False
        if self.transport == "ws":
            return self.ws is not None and not self.ws.closed
        return now() - self.last <= CLIENT_TTL

    def deliver(self, env):
        """Entrega um envelope para o Lua. Levanta excecao se falhar."""
        payload = json.dumps(env, ensure_ascii=False)
        self.last = now()
        if self.transport == "ws" and self.ws is not None:
            try:
                self.ws.send_text(payload)
            except Exception:
                self.dead = True
                raise
            return
        with self.cond:
            if len(self.queue) >= 256:
                raise RuntimeError("fila do painel cheia")
            self.queue.append(payload)
            self.cond.notify_all()

    def next_poll(self, timeout):
        with self.cond:
            if not self.queue:
                self.cond.wait(timeout)
            self.last = now()           # o painel acabou de falar: esta vivo
            if self.queue:
                return self.queue.popleft()
        return None


class Registry:
    def __init__(self):
        self.lock = threading.RLock()
        self.clients = {}
        self.pending = {}

    def add_client(self, client):
        with self.lock:
            self.clients[client.id] = client
        return client

    def remove(self, cid):
        with self.lock:
            self.clients.pop(cid, None)

    def get(self, cid):
        with self.lock:
            return self.clients.get(cid)

    def active(self):
        """Painel mais recente que ainda parece vivo."""
        with self.lock:
            alive = [c for c in self.clients.values() if c.alive()]
        if not alive:
            return None
        alive.sort(key=lambda c: c.last, reverse=True)
        return alive[0]

    def sweep(self):
        with self.lock:
            for cid, c in list(self.clients.items()):
                if not c.alive():
                    self.clients.pop(cid, None)
                    if c.transport == "ws" and c.ws is not None:
                        c.ws.close()
            for pid, p in list(self.pending.items()):
                if now() - p.created > 600:
                    self.pending.pop(pid, None)

    def wait_active(self, timeout=8.0):
        """Espera um painel aparecer (util quando a IA liga primeiro)."""
        deadline = now() + timeout
        while True:
            cl = self.active()
            if cl is not None:
                return cl
            if now() >= deadline:
                return None
            time.sleep(0.1)

    def add_pending(self):
        env_id = uuid.uuid4().hex
        p = Pending()
        with self.lock:
            self.pending[env_id] = p
        return env_id, p

    def resolve(self, env_id, body):
        with self.lock:
            p = self.pending.pop(env_id, None)
        if not p:
            return False
        p.body = body
        p.event.set()
        return True


# ------------------------------------------------------------------
#  WEBSOCKET (minimo, RFC 6455, so o que o Delta precisa)
# ------------------------------------------------------------------
def _unmask(data, mask):
    """XOR com a mascara de 4 bytes, rapido (o loop byte a byte era lento)."""
    n = len(data)
    if n == 0:
        return data
    key = (mask * (n // 4 + 1))[:n]
    return (int.from_bytes(data, "big") ^ int.from_bytes(key, "big")).to_bytes(n, "big")


class WSPeer:
    def __init__(self, sock, peer):
        self.sock = sock
        self.peer = peer
        self.lock = threading.Lock()
        self.closed = False
        self.rbuf = b""
        self.last_rx = now()
        self.last_ping = now()
        try:
            self.sock.settimeout(WS_IO_TIMEOUT)
        except OSError:
            pass

    # ---- envio ----
    def _send(self, opcode, payload):
        if isinstance(payload, str):
            payload = payload.encode("utf-8")
        header = bytearray()
        header.append(0x80 | opcode)
        n = len(payload)
        if n < 126:
            header.append(n)
        elif n < 65536:
            header.append(126)
            header += struct.pack(">H", n)
        else:
            header.append(127)
            header += struct.pack(">Q", n)
        with self.lock:
            if self.closed:
                raise ConnectionError("websocket fechado")
            try:
                self.sock.sendall(bytes(header) + payload)
            except OSError as exc:
                # envio parcial/timeout deixa o fluxo corrompido: derruba
                self.closed = True
                try:
                    self.sock.close()
                except OSError:
                    pass
                raise ConnectionError("falha ao enviar: %s" % exc)

    def send_text(self, text):
        self._send(0x1, text)

    def send_pong(self, data=b""):
        self._send(0xA, data)

    def send_close(self, code=1000):
        try:
            self._send(0x8, struct.pack(">H", code))
        except Exception:
            pass

    def close(self):
        self.closed = True
        try:
            self.sock.shutdown(socket.SHUT_RDWR)
        except OSError:
            pass
        try:
            self.sock.close()
        except OSError:
            pass

    # ---- keepalive ----
    def _tick(self):
        """Chamado a cada WS_IO_TIMEOUT sem dados: ping e deteccao de morte."""
        t = now()
        if t - self.last_rx > WS_DEAD_AFTER:
            raise ConnectionError("painel sem sinal ha %.0fs" % (t - self.last_rx))
        if t - self.last_ping >= WS_PING_EVERY:
            self.last_ping = t
            self.send_text(json.dumps({"type": "ping", "t": int(t)}))

    # ---- recebimento ----
    def _recv_exact(self, n):
        while len(self.rbuf) < n:
            if self.closed:
                raise ConnectionError("websocket fechado")
            try:
                chunk = self.sock.recv(max(65536, n - len(self.rbuf)))
            except socket.timeout:
                self._tick()
                continue
            if not chunk:
                raise ConnectionError("conexao encerrada")
            self.last_rx = now()
            self.rbuf += chunk
        out, self.rbuf = self.rbuf[:n], self.rbuf[n:]
        return out

    def _read_frame(self):
        head = self._recv_exact(2)
        b1, b2 = head[0], head[1]
        fin = bool(b1 & 0x80)
        if b1 & 0x70:
            raise ValueError("bits RSV ligados")
        opcode = b1 & 0x0F
        masked = bool(b2 & 0x80)
        length = b2 & 0x7F
        if opcode >= 0x8 and (not fin or length > 125):
            raise ValueError("frame de controle invalido")
        if length == 126:
            length = struct.unpack(">H", self._recv_exact(2))[0]
        elif length == 127:
            length = struct.unpack(">Q", self._recv_exact(8))[0]
        if length > MAX_BODY:
            raise ValueError("frame gigante")
        mask = self._recv_exact(4) if masked else None
        data = self._recv_exact(length) if length else b""
        if mask:
            data = _unmask(data, mask)
        return fin, opcode, data

    def read_loop(self, on_text, on_open, on_close):
        """on_open() -> bool (False encerra). on_text(str). on_close()."""
        parts = []
        size = 0
        try:
            if not on_open():
                return
            while not self.closed:
                fin, opcode, data = self._read_frame()
                if opcode in (0x0, 0x1, 0x2):
                    if opcode == 0x0 and not parts:
                        continue            # continuacao sem inicio: ignora
                    parts.append(data)
                    size += len(data)
                    if size > MAX_BODY:
                        raise ValueError("mensagem gigante")
                    if fin:
                        blob = b"".join(parts)
                        parts = []
                        size = 0
                        try:
                            on_text(blob.decode("utf-8", "replace"))
                        except Exception as exc:
                            log("erro ao tratar mensagem:", exc)
                elif opcode == 0x8:
                    code = struct.unpack(">H", data[:2])[0] if len(data) >= 2 else 1000
                    self.send_close(code)
                    return
                elif opcode == 0x9:
                    self.send_pong(data)
                elif opcode == 0xA:
                    pass
        except (ConnectionError, OSError, ValueError, struct.error) as exc:
            vlog("ws encerrado (%s): %s" % (self.peer, exc))
        finally:
            self.closed = True
            try:
                on_close()
            except Exception:
                pass
            self.close()


# ------------------------------------------------------------------
#  HTTP / WEBHOOK / MCP
# ------------------------------------------------------------------
def rpc_err(mid, code, message):
    return {"jsonrpc": "2.0", "id": mid, "error": {"code": code, "message": message}}


class BodyError(Exception):
    def __init__(self, status, message):
        Exception.__init__(self, message)
        self.status = status
        self.message = message


def make_verdict(server):
    """Uma linha dizendo o que provavelmente esta errado. -> (nivel, texto)."""
    host = server.server_address[0]
    ips = list(server.ips)
    outside = [ip for ip in ips if ip_class(ip) != "loopback"]
    ts = [ip for ip in outside if ip_class(ip) == "tailscale"]
    st = server.stats_snapshot()
    up = now() - server.started
    cl = server.registry.active()
    if host in ("127.0.0.1", "localhost", "::1"):
        return ("ERRO", "ponte presa em loopback (%s): so este aparelho conecta. "
                        "Reinicie sem --host ou com --host 0.0.0.0." % host)
    if not outside:
        return ("AVISO", "nenhum IP de rede alem do loopback: Wi-Fi/dados/Tailscale desligados? "
                         "So este aparelho consegue conectar.")
    extra = "" if ts else " (Tailscale nao detectado nas interfaces)"
    if st["externas"] == 0:
        if up < 20:
            return ("INFO", "ponte escutando; ainda nenhuma conexao de outro aparelho "
                            "(uptime %ds)%s." % (up, extra))
        return ("AVISO", "nenhuma conexao de OUTRO aparelho chegou ate esta ponte em %ds "
                         "(conexoes locais: %d)%s. Se a IA ja tentou, os pacotes estao sendo barrados "
                         "ANTES do Termux: Termux em segundo plano/economia de bateria, VPN/Tailscale, "
                         "ACL, firewall ou isolamento do Wi-Fi. Rode: python PONTE_MCP.py --doctor"
                % (up, st["locais"], extra))
    if cl is None:
        return ("OK", "ponte alcancavel de fora (ultimo: %s); falta armar o painel no Delta." % st["ultimo_externo_ip"])
    return ("OK", "ponte alcancavel e painel conectado.")


class Handler(BaseHTTPRequestHandler):
    protocol_version = "HTTP/1.1"
    server_version = "PonteMCP/" + VERSION
    timeout = HANDLER_TIMEOUT

    # ---------- utilidades ----------
    def log_message(self, fmt, *args):
        if not VERBOSE:
            path = (getattr(self, "path", "") or "").split("?", 1)[0]
            if path in ("/next", "/health", "/favicon.ico"):
                return      # ruido: long-poll a cada poucos segundos
        log("%s %s" % (client_ip(self.client_address), fmt % args))

    def _path(self):
        return urlparse(self.path).path.rstrip("/") or "/"

    def _read_chunked(self):
        out = bytearray()
        while True:
            line = self.rfile.readline(65537)
            if not line:
                raise BodyError(400, "corpo chunked truncado")
            try:
                size = int(line.split(b";", 1)[0].strip(), 16)
            except ValueError:
                raise BodyError(400, "tamanho de chunk invalido")
            if size < 0:
                raise BodyError(400, "tamanho de chunk invalido")
            if size == 0:
                while True:                 # descarta trailers
                    tail = self.rfile.readline(65537)
                    if not tail or tail in (b"\r\n", b"\n"):
                        break
                return bytes(out)
            if len(out) + size > MAX_BODY:
                raise BodyError(413, "corpo maior que %d bytes" % MAX_BODY)
            chunk = self.rfile.read(size)
            if len(chunk) != size:
                raise BodyError(400, "corpo chunked truncado")
            out += chunk
            self.rfile.read(2)              # CRLF depois do chunk

    def _read_body(self):
        te = (self.headers.get("Transfer-Encoding") or "").lower()
        if "chunked" in te:
            return self._read_chunked()
        raw_len = self.headers.get("Content-Length")
        if raw_len is None or raw_len.strip() == "":
            return b""
        try:
            n = int(raw_len)
        except ValueError:
            raise BodyError(400, "Content-Length invalido")
        if n < 0:
            raise BodyError(400, "Content-Length invalido")
        if n > MAX_BODY:
            self.close_connection = True    # corpo nao sera lido
            raise BodyError(413, "corpo maior que %d bytes" % MAX_BODY)
        if n == 0:
            return b""
        data = self.rfile.read(n)
        if len(data) != n:
            raise BodyError(400, "corpo incompleto")
        return data

    def _body_or_reply(self, rpc=False):
        """Devolve (True, bytes) ou responde o erro e devolve (False, None)."""
        try:
            return True, self._read_body()
        except BodyError as exc:
            if rpc:
                self._json(exc.status, rpc_err(None, -32600, exc.message))
            else:
                self._json(exc.status, {"error": exc.message})
            return False, None

    def _json(self, code, obj=None, raw=None):
        if raw is None:
            data = b"" if obj is None else json.dumps(obj, ensure_ascii=False).encode("utf-8")
        elif isinstance(raw, str):
            data = raw.encode("utf-8")
        else:
            data = raw
        self.send_response(code)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.send_header("Content-Length", str(len(data)))
        self.send_header("Access-Control-Allow-Origin", "*")
        self.send_header("Access-Control-Allow-Headers",
                         "Authorization, Content-Type, X-MCP-Token, X-Client-Name")
        self.send_header("Access-Control-Allow-Methods", "GET, POST, OPTIONS")
        self.send_header("Cache-Control", "no-store")
        self.end_headers()
        if data:
            self.wfile.write(data)
        self.wfile.flush()

    def _empty(self, code):
        self.send_response(code)
        self.send_header("Content-Length", "0")
        self.send_header("Access-Control-Allow-Origin", "*")
        self.end_headers()
        self.wfile.flush()

    def _ai_token(self):
        auth = self.headers.get("Authorization") or ""
        if auth.lower().startswith("bearer "):
            return auth[7:].strip()
        got = self.headers.get("X-MCP-Token")
        if got:
            return got.strip()
        q = parse_qs(urlparse(self.path).query)
        return (q.get("token") or [""])[0]

    def _peer(self):
        ip = client_ip(self.client_address)
        fwd = self.headers.get("X-Forwarded-For")
        if fwd and ip in ("127.0.0.1", "::1"):
            ip = fwd.split(",")[0].strip()
        return ip

    # ---------- GET ----------
    def do_GET(self):
        path = self._path()
        if path == "/ws":
            return self._do_ws()
        if path == "/":
            return self._json(200, {
                "ponte": "PONTE_MCP.py",
                "versao": VERSION,
                "mcp": "/mcp",
                "health": "/health",
                "clients": "/clients",
            })
        if path == "/health":
            return self._do_health()
        if path == "/clients":
            if not token_ok(self._ai_token(), self.server.token):
                return self._json(401, {"error": "token invalido"})
            reg = self.server.registry
            out = []
            with reg.lock:
                for c in reg.clients.values():
                    out.append({
                        "id": c.id,
                        "nome": c.name,
                        "transporte": c.transport,
                        "ip": c.peer,
                        "ultimo_visto": round(now() - c.last, 1),
                        "vivo": c.alive(),
                    })
            return self._json(200, {"clientes": out})
        if path == "/next":
            q = parse_qs(urlparse(self.path).query)
            cid = (q.get("id") or [""])[0]
            cl = self.server.registry.get(cid)
            if not cl:
                return self._json(410, {"error": "cliente desconhecido; refaca /hello"})
            try:
                wait = float((q.get("wait") or [POLL_HOLD])[0])
            except (TypeError, ValueError):
                wait = POLL_HOLD
            wait = max(1.0, min(25.0, wait))
            cl.last = now()                 # chegou um /next: o painel esta vivo
            payload = cl.next_poll(wait)
            if payload is None:
                return self._empty(204)
            return self._json(200, raw=payload)
        if path == "/mcp":
            return self._json(405, rpc_err(None, -32600, "use POST em /mcp"))
        return self._json(404, {"error": "rota desconhecida", "path": path})

    def _do_health(self):
        self.server.refresh_ips()           # so sinaliza; a leitura e em segundo plano
        reg = self.server.registry
        cl = reg.active()
        host, port = self.server.server_address[0], self.server.server_address[1]
        ips = list(self.server.ips)
        urls = ["http://%s:%d/mcp" % (ip, port) for ip in ips]
        peer = self._peer()
        loop_only = host in ("127.0.0.1", "localhost", "::1")
        st = self.server.stats_snapshot()
        nivel, texto = make_verdict(self.server)
        out = {
            "ok": True,
            "ponte": "PONTE_MCP.py",
            "versao": VERSION,
            "token_requerido": True,
            "painel": cl.name if cl else None,
            "painel_transporte": cl.transport if cl else None,
            "painel_idade": round(now() - cl.last, 1) if cl else None,
            "aguardando_painel": cl is None,
            "host_ip": self.server.host_ip,
            "ips": ips,
            "ips_classes": {ip: ip_class(ip) for ip in ips},
            "tailscale_detectado": any(ip_class(ip) == "tailscale" for ip in ips),
            "urls": urls,
            "escutando": "%s:%d" % (host, port),
            "bind_host": host,
            "loopback_only": loop_only,
            "ip_cliente": peer,
            "classe_cliente": ip_class(peer),
            "clientes": len(reg.clients),
            "uptime": round(now() - self.server.started, 1),
            "conexoes_tcp": st["total"],
            "conexoes_locais": st["locais"],
            "conexoes_externas": st["externas"],
            "ultimo_externo": ({"ip": st["ultimo_externo_ip"],
                                "classe": ip_class(st["ultimo_externo_ip"]),
                                "ha_s": round(now() - st["ultimo_externo_ts"], 1)}
                               if st["ultimo_externo_ip"] else None),
            "veredito": "%s: %s" % (nivel, texto),
        }
        if loop_only:
            out["aviso"] = ("a ponte esta presa em 127.0.0.1; outros aparelhos "
                            "nao conectam. Rode com --host 0.0.0.0")
        return self._json(200, out)

    # ---------- POST ----------
    def do_POST(self):
        path = self._path()
        if path == "/hello":
            return self._do_hello()
        if path == "/send":
            return self._do_send()
        if path == "/mcp":
            return self._do_mcp()
        if path == "/ws":
            return self._json(400, {"error": "websocket exige GET com Upgrade"})
        return self._json(404, {"error": "rota desconhecida", "path": path})

    def do_OPTIONS(self):
        self.send_response(204)
        self.send_header("Access-Control-Allow-Origin", "*")
        self.send_header("Access-Control-Allow-Headers",
                         "Authorization, Content-Type, X-MCP-Token, X-Client-Name")
        self.send_header("Access-Control-Allow-Methods", "GET, POST, OPTIONS")
        self.send_header("Content-Length", "0")
        self.end_headers()

    # ---------- endpoints ----------
    def _do_hello(self):
        ok, raw = self._body_or_reply()
        if not ok:
            return
        try:
            data = json.loads(raw.decode("utf-8")) if raw else {}
        except Exception:
            return self._json(400, {"error": "json invalido"})
        if not isinstance(data, dict):
            return self._json(400, {"error": "json invalido"})
        if not token_ok(data.get("token"), self.server.token):
            log("hello recusado:", client_ip(self.client_address), "(senha da ponte diferente)")
            return self._json(403, {"error": "senha da ponte invalida"})
        info = data.get("client") or {}
        if not isinstance(info, dict):
            info = {}
        self.server.refresh_ips()
        cid = uuid.uuid4().hex
        cl = Client(cid, "poll", token=self.server.token,
                    name=str(info.get("user") or "painel")[:40],
                    peer=client_ip(self.client_address))
        cl.host_ip = self.server.host_ip
        self.server.registry.add_client(cl)
        log("painel conectado (polling):", cl.name, cl.peer)
        return self._json(200, {"id": cid, "clientId": cid,
                                "hostIp": self.server.host_ip,
                                "ips": list(self.server.ips)})

    def _do_send(self):
        ok, raw = self._body_or_reply()
        if not ok:
            return
        try:
            data = json.loads(raw.decode("utf-8")) if raw else {}
        except Exception:
            return self._json(400, {"error": "json invalido"})
        if not isinstance(data, dict):
            return self._json(400, {"error": "json invalido"})
        env_id = str(data.get("id") or "")
        body = data.get("body")
        if not env_id:
            return self._json(400, {"error": "falta id"})
        if body is None:
            body = ""
        resolved = self.server.registry.resolve(env_id, body)
        return self._json(200, {"ok": resolved})

    def _do_mcp(self):
        ok, raw = self._body_or_reply(rpc=True)
        if not ok:
            return
        if not raw:
            return self._json(400, rpc_err(None, -32700, "corpo vazio"))
        try:
            msg = json.loads(raw.decode("utf-8"))
        except Exception:
            return self._json(400, rpc_err(None, -32700, "JSON invalido"))
        if not isinstance(msg, dict) or "method" not in msg:
            return self._json(400, rpc_err(None, -32600, "JSON-RPC invalido"))

        mid = msg.get("id")
        is_note = mid is None
        reg = self.server.registry

        cl = reg.active()
        if is_note and cl is None:
            # notificacao nunca deve travar o cliente
            return self._json(202, {"ok": True})
        if cl is None:
            # espera curta: se o painel nao esta armado, falha rapido e claro
            cl = reg.wait_active(1.5)
        if cl is None:
            reason = ("painel MCP offline: arme o servidor no Delta e confira o LINK. "
                      "Teste GET /health nesta mesma URL.")
            log("MCP 503:", self._peer(), reason)
            return self._json(503, rpc_err(mid, -32000, reason))

        env = {
            "type": "request",
            "id": uuid.uuid4().hex,
            "peer": self._peer(),
            "token": self._ai_token(),
            "name": (self.headers.get("X-Client-Name")
                     or self.headers.get("User-Agent") or "IA")[:40],
            "body": raw.decode("utf-8", "replace"),
        }

        if is_note:
            try:
                cl.deliver(env)
            except Exception as exc:
                log("falha ao entregar notificacao:", exc)
                return self._json(502, rpc_err(None, -32000, "painel nao aceitou: %s" % exc))
            return self._json(202, {"ok": True})

        # Pedido: se o painel escolhido estiver morto, tenta o proximo vivo.
        env_id, pending = reg.add_pending()
        env["id"] = env_id
        last_exc = None
        delivered = False
        for _ in range(3):
            try:
                cl.deliver(env)
                delivered = True
                break
            except Exception as exc:
                last_exc = exc
                log("falha ao entregar pedido a %s: %s" % (cl.name, exc))
                nxt = reg.active()      # painel WS morto ja saiu da lista
                if nxt is None or nxt is cl:
                    break
                cl = nxt
        if not delivered:
            reg.resolve(env_id, None)
            return self._json(502, rpc_err(mid, -32000, "painel nao aceitou: %s" % last_exc))

        if not pending.event.wait(self.server.mcp_timeout):
            reg.resolve(env_id, None)
            return self._json(504, rpc_err(mid, -32001, "o painel nao respondeu a tempo"))
        body = pending.body
        if not body:
            return self._json(200, {
                "jsonrpc": "2.0",
                "id": mid,
                "result": {"content": [{"type": "text", "text": "(sem resposta)"}], "isError": False},
            })
        if isinstance(body, str):
            return self._json(200, raw=body)
        return self._json(200, body)

    # ---------- websocket ----------
    def _do_ws(self):
        key = self.headers.get("Sec-WebSocket-Key")
        upgrade = (self.headers.get("Upgrade") or "").lower()
        if not key or "websocket" not in upgrade:
            return self._json(400, {"error": "esperando handshake websocket"})
        version = (self.headers.get("Sec-WebSocket-Version") or "13").strip()
        if version != "13":
            self.send_response(426)
            self.send_header("Sec-WebSocket-Version", "13")
            self.send_header("Content-Length", "0")
            self.end_headers()
            return
        try:
            if len(base64.b64decode(key.strip(), validate=True)) != 16:
                raise ValueError("tamanho")
        except (binascii.Error, ValueError):
            return self._json(400, {"error": "Sec-WebSocket-Key invalida"})
        accept = base64.b64encode(
            hashlib.sha1((key.strip() + WS_GUID).encode("ascii")).digest()
        ).decode("ascii")
        self.send_response(101)
        self.send_header("Upgrade", "websocket")
        self.send_header("Connection", "Upgrade")
        self.send_header("Sec-WebSocket-Accept", accept)
        self.end_headers()

        peer = client_ip(self.client_address)
        ws = WSPeer(self.connection, peer)
        reg = self.server.registry
        state = {"cid": None}
        self.server.refresh_ips()
        host_ip = self.server.host_ip

        def welcome():
            ws.send_text(json.dumps({"type": "welcome", "hostIp": self.server.host_ip,
                                     "ips": list(self.server.ips)}))

        def on_text(text):
            try:
                msg = json.loads(text)
            except Exception:
                return
            if not isinstance(msg, dict):
                return
            kind = msg.get("type")
            if kind == "hello":
                if state["cid"]:
                    welcome()
                    return
                if not token_ok(msg.get("token"), self.server.token):
                    log("hello ws recusado:", peer, "(senha da ponte diferente)")
                    ws.send_text(json.dumps({"type": "error", "message": "senha da ponte invalida"}))
                    ws.send_close(4001)
                    ws.closed = True
                    return
                info = msg.get("client") or {}
                if not isinstance(info, dict):
                    info = {}
                cid = uuid.uuid4().hex
                cl = Client(cid, "ws", token=self.server.token,
                            name=str(info.get("user") or "painel")[:40],
                            peer=peer, ws=ws)
                cl.host_ip = host_ip
                reg.add_client(cl)
                state["cid"] = cid
                log("painel conectado (ws):", cl.name, peer)
                welcome()
            elif kind == "response":
                reg.resolve(str(msg.get("id") or ""), msg.get("body") or "")
            elif kind == "ping":
                ws.send_text(json.dumps({"type": "pong", "t": msg.get("t")}))
            elif kind == "pong":
                pass
            cid = state["cid"]
            if cid:                         # qualquer mensagem prova que o painel vive
                c = reg.get(cid)
                if c is not None:
                    c.last = now()

        def on_close():
            if state["cid"]:
                reg.remove(state["cid"])
                log("painel saiu (ws):", state["cid"][:6])
                state["cid"] = None

        ws.read_loop(on_text, lambda: True, on_close)
        self.close_connection = True


class PonteServer(ThreadingHTTPServer):
    daemon_threads = True
    allow_reuse_address = True
    request_queue_size = BACKLOG

    def __init__(self, addr, token, timeout, announce=True):
        super().__init__(addr, Handler)
        self.registry = Registry()
        self.token = token
        self.mcp_timeout = timeout
        self.started = now()
        self.announce = announce
        self._stats_lock = threading.Lock()
        self._stats = {"total": 0, "locais": 0, "externas": 0,
                       "ultimo_externo_ip": None, "ultimo_externo_ts": None}
        self._announced = {}
        self._ip_event = threading.Event()
        self._stop_bg = threading.Event()
        self.ips = detect_ips()
        self.host_ip = pick_host_ip(self.ips)

    # --- IPs: a leitura roda em segundo plano, o /health nunca espera ---
    def refresh_ips(self):
        """Pede releitura das interfaces (Tailscale pode subir DEPOIS da ponte)."""
        self._ip_event.set()

    def _ip_loop(self):
        last_run = 0.0
        while not self._stop_bg.is_set():
            self._ip_event.wait(IP_REFRESH_EVERY)
            self._ip_event.clear()
            if self._stop_bg.is_set():
                return
            gap = 2.0 - (now() - last_run)
            if gap > 0:
                time.sleep(gap)         # /health em rajada nao pode disparar leituras em rajada
            last_run = now()
            try:
                ips = detect_ips()
                self.ips = ips
                self.host_ip = pick_host_ip(ips)
            except Exception:
                pass

    def start_background(self):
        threading.Thread(target=self._ip_loop, daemon=True).start()

        def sweeper():
            while not self._stop_bg.wait(30):
                try:
                    self.registry.sweep()
                except Exception:
                    pass

        threading.Thread(target=sweeper, daemon=True).start()

    # --- contabilidade de conexoes: prova se pacotes de fora chegam aqui ---
    def get_request(self):
        conn, addr = super().get_request()
        try:
            conn.setsockopt(socket.SOL_SOCKET, socket.SO_KEEPALIVE, 1)
            conn.setsockopt(socket.IPPROTO_TCP, socket.TCP_NODELAY, 1)
            for opt, val in (("TCP_KEEPIDLE", 60), ("TCP_KEEPINTVL", 20), ("TCP_KEEPCNT", 4)):
                if hasattr(socket, opt):
                    conn.setsockopt(socket.IPPROTO_TCP, getattr(socket, opt), val)
        except OSError:
            pass
        self._note_connection(addr)
        return conn, addr

    def _note_connection(self, addr):
        ip = client_ip(addr)
        own = set(self.ips) | {self.host_ip}
        external = ip_class(ip) != "loopback" and ip not in own
        announce = False
        with self._stats_lock:
            self._stats["total"] += 1
            if external:
                self._stats["externas"] += 1
                self._stats["ultimo_externo_ip"] = ip
                self._stats["ultimo_externo_ts"] = now()
                last = self._announced.get(ip, 0)
                if now() - last > 60:
                    self._announced[ip] = now()
                    announce = True
            else:
                self._stats["locais"] += 1
        if announce and self.announce:
            log("conexao EXTERNA recebida de %s (%s)  <- a rede ate aqui esta aberta"
                % (ip, ip_class(ip)))

    def stats_snapshot(self):
        with self._stats_lock:
            return dict(self._stats)

    def handle_error(self, request, client_address):
        exc = sys.exc_info()[1]
        if isinstance(exc, (ConnectionError, TimeoutError, socket.timeout)):
            vlog("conexao de %s encerrada: %s" % (client_ip(client_address), exc))
            return
        log("erro no handler de %s: %r" % (client_ip(client_address), exc))
        if VERBOSE:
            traceback.print_exc(file=sys.stderr)

    def close_panels(self):
        reg = self.registry
        with reg.lock:
            clients = list(reg.clients.values())
        for c in clients:
            if c.transport == "ws" and c.ws is not None:
                c.ws.send_close(1001)
                c.ws.close()

    def stop_background(self):
        self._stop_bg.set()
        self._ip_event.set()


def start_sweeper(server):
    """Compatibilidade: sobe as threads de fundo (IPs e limpeza)."""
    server.start_background()


def explain_bind_error(host, port, exc):
    code = getattr(exc, "errno", None)
    log("nao consegui abrir %s:%d -> %s" % (host, port, exc))
    if code == errno.EADDRINUSE:
        log("a porta %d ja esta em uso: provavelmente outra ponte ainda esta rodando." % port)
        log("veja com:  pgrep -af PONTE_MCP    e encerre com:  pkill -f PONTE_MCP.py")
        log("ou troque a porta com --port (e use a mesma no painel).")
    elif code == errno.EACCES:
        log("sem permissao: portas abaixo de 1024 exigem root. Use a 8765 ou outra acima de 1024.")
    elif code == errno.EADDRNOTAVAIL:
        log("o endereco --host %s nao existe neste aparelho. Use --host 0.0.0.0." % host)


# ------------------------------------------------------------------
#  MODO IA (stdio) e MODO SERVIDOR (--serve)
# ------------------------------------------------------------------
def hub_base(url):
    if url.endswith("/mcp"):
        return url[:-4]
    return url.rstrip("/")


def hub_health(url, timeout=2.0):
    try:
        req = urllib.request.Request(hub_base(url) + "/health",
                                     headers={"Accept": "application/json"})
        with _local_opener().open(req, timeout=timeout) as r:
            return r.status == 200
    except Exception:
        return False


def post_mcp(url, token, raw, name="stdio", timeout=180.0):
    data = raw.encode("utf-8") if isinstance(raw, str) else raw
    req = urllib.request.Request(url, data=data, method="POST", headers={
        "Content-Type": "application/json",
        "Accept": "application/json",
        "Authorization": "Bearer " + token,
        "X-Client-Name": name,
    })
    try:
        with _local_opener().open(req, timeout=timeout) as r:
            return r.status, r.read().decode("utf-8", "replace")
    except urllib.error.HTTPError as exc:
        try:
            return exc.code, exc.read().decode("utf-8", "replace")
        except Exception:
            return exc.code, ""


def stdio_error(mid, code, message):
    return json.dumps({"jsonrpc": "2.0", "id": mid,
                       "error": {"code": code, "message": message}}, ensure_ascii=False)


def run_stdio(args):
    target = args.url or ("http://127.0.0.1:%d/mcp" % args.port)
    parsed = urlparse(target)
    is_local = parsed.hostname in ("127.0.0.1", "localhost", "::1", "0.0.0.0")

    if not hub_health(target):
        if not is_local:
            log("a ponte em %s nao respondeu." % target)
            log("rode primeiro:  python PONTE_MCP.py --serve --token SENHA")
            return 2
        log("ponte nao encontrada; subindo uma embutida em %s:%d" % (args.host, args.port))
        try:
            server = PonteServer((args.host, args.port), args.token, args.timeout)
        except OSError as exc:
            explain_bind_error(args.host, args.port, exc)
            return 2
        server.start_background()
        threading.Thread(target=server.serve_forever, daemon=True).start()
        for _ in range(50):
            if hub_health(target, 0.3):
                break
            time.sleep(0.1)
        log("ponte embutida no ar. No painel use: http://%s:%d" % (server.host_ip, args.port))
    else:
        log("usando a ponte existente em", hub_base(target))

    out_lock = threading.Lock()
    gate = threading.Semaphore(8)

    def emit(text):
        with out_lock:
            sys.stdout.write(text + "\n")
            sys.stdout.flush()

    def handle(line, mid, is_note):
        try:
            try:
                status, body = post_mcp(target, args.token, line, timeout=args.timeout + 15)
            except Exception as exc:
                if is_note:
                    log("falha ao enviar notificacao:", exc)
                else:
                    emit(stdio_error(mid, -32000, "ponte: %s" % exc))
                return
            body = (body or "").strip()
            if not body:
                if status in (200, 202) or is_note:
                    return
                body = stdio_error(mid, -32000, "ponte respondeu HTTP %s" % status)
            if is_note:
                return              # notificacao nao recebe resposta
            emit(body)
        finally:
            gate.release()

    while True:
        line = sys.stdin.readline()
        if not line:
            break
        line = line.strip()
        if not line:
            continue
        mid = None
        is_note = False
        try:
            msg = json.loads(line)
            if isinstance(msg, dict):
                mid = msg.get("id")
                is_note = mid is None
        except Exception:
            pass
        gate.acquire()
        threading.Thread(target=handle, args=(line, mid, is_note), daemon=True).start()
    return 0


def tcp_probe(ip, port, timeout=1.5):
    """Conecta TCP e devolve (ok, ms, erro)."""
    t0 = time.time()
    try:
        s = socket.create_connection((ip, port), timeout=timeout)
        s.close()
        return True, (time.time() - t0) * 1000.0, ""
    except OSError as exc:
        return False, (time.time() - t0) * 1000.0, "%s" % type(exc).__name__


def http_health(ip, port, timeout=1.5):
    try:
        with _local_opener().open("http://%s:%d/health" % (ip, port), timeout=timeout) as r:
            return r.status == 200, ""
    except Exception as exc:
        return False, type(exc).__name__


def start_selftest(server):
    """Depois de subir, testa TCP e /health em cada IP local.
    ATENCAO: isto so prova que a ponte escuta nesse IP. O trafego de um
    aparelho para o proprio IP nao passa pela rede nem pela VPN."""
    def work():
        time.sleep(0.4)
        port = server.server_address[1]
        log(" Autoteste local (so prova que a ponte escuta; NAO prova acesso de fora):")
        for ip in list(server.ips):
            ok_tcp, ms, err = tcp_probe(ip, port)
            ok_http, herr = http_health(ip, port) if ok_tcp else (False, err)
            log("   %-15s %s  tcp %s (%.0f ms)  http %s"
                % (ip, ip_class(ip), "OK" if ok_tcp else "FALHOU " + err, ms,
                   "OK" if ok_http else "FALHOU " + herr))
        log(" Teste de verdade, em OUTRO aparelho:  nc -vz IP %d   ou   curl -m 5 http://IP:%d/health" % (port, port))
    threading.Thread(target=work, daemon=True).start()


def acquire_wake_lock():
    exe = shutil.which("termux-wake-lock")
    if not exe:
        log("--wake-lock: termux-wake-lock nao encontrado (esta no pacote termux-tools).")
        return False
    try:
        subprocess.run([exe], timeout=5)
        log("termux-wake-lock ativado (a CPU nao dorme com o Termux aberto).")
        return True
    except Exception as exc:
        log("--wake-lock falhou:", exc)
        return False


def release_wake_lock():
    exe = shutil.which("termux-wake-unlock")
    if exe:
        try:
            subprocess.run([exe], timeout=5)
        except Exception:
            pass


def install_signal_handlers(server):
    def stop(signum, frame):
        log("sinal %s recebido; encerrando..." % signum)
        threading.Thread(target=server.shutdown, daemon=True).start()

    for name in ("SIGTERM", "SIGHUP"):
        sig = getattr(signal, name, None)
        if sig is not None:
            try:
                signal.signal(sig, stop)
            except (ValueError, OSError):
                pass


def run_serve(args):
    try:
        server = PonteServer((args.host, args.port), args.token, args.timeout)
    except OSError as exc:
        explain_bind_error(args.host, args.port, exc)
        log("a ponte ja esta rodando? use --stdio para falar com ela.")
        return 2
    server.start_background()
    wake = acquire_wake_lock() if args.wake_lock else False
    install_signal_handlers(server)
    log("=================================================")
    log(" PONTE MCP v%s no ar" % VERSION)
    log(" escutando em:   %s:%d  (fila %d)" % (args.host, args.port, BACKLOG))
    if args.host in ("127.0.0.1", "localhost", "::1"):
        log(" AVISO: --host de loopback. Outros aparelhos NAO vao conectar.")
        log("        Use o padrao --host 0.0.0.0 para LAN/Tailscale.")
    log(" IPs da maquina: %s" % ", ".join("%s (%s)" % (ip, ip_class(ip)) for ip in server.ips))
    log(" URL do painel:  http://%s:%d" % (server.host_ip, args.port))
    for ip in server.ips:
        log(" URL via %-15s http://%s:%d" % (ip, ip, args.port))
    log(" Saude:          http://%s:%d/health" % (server.host_ip, args.port))
    log(" senha/token:    %s" % args.token)
    log(" IA via HTTP:    http://%s:%d/mcp   (Bearer %s)"
        % (server.host_ip, args.port, args.token))
    log(" IA via stdio:   python PONTE_MCP.py --stdio --token %s" % args.token)
    ts_ips = [ip for ip in server.ips if ip_class(ip) == "tailscale"]
    if ts_ips:
        log(" Tailscale ON:   http://%s:%d/mcp" % (ts_ips[0], args.port))
    else:
        log(" Tailscale:      NAO detectado nas interfaces (abra o app e conecte a VPN)")
    nivel, texto = make_verdict(server)
    log(" VEREDITO:       %s: %s" % (nivel, texto))
    log(" Mantenha o Termux aberto (use --wake-lock) e o Android sem restricao de bateria.")
    log(" Se de outro aparelho nao abrir:  python PONTE_MCP.py --doctor")
    log("=================================================")
    start_selftest(server)

    def watcher():
        time.sleep(45)
        st = server.stats_snapshot()
        if st["externas"] == 0 and server.registry.active() is None:
            n, t = make_verdict(server)
            log("45s sem nenhuma conexao externa nem painel -> %s: %s" % (n, t))

    threading.Thread(target=watcher, daemon=True).start()
    try:
        server.serve_forever()
    except KeyboardInterrupt:
        log("encerrando...")
    finally:
        server.stop_background()
        server.close_panels()
        server.server_close()
        if wake:
            release_wake_lock()
    return 0


# ------------------------------------------------------------------
#  --doctor
# ------------------------------------------------------------------
class _ProbeHandler(BaseHTTPRequestHandler):
    protocol_version = "HTTP/1.0"

    def do_GET(self):
        body = b"PONTE_MCP doctor: esta porta esta aberta\n"
        self.send_response(200)
        self.send_header("Content-Type", "text/plain; charset=utf-8")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def log_message(self, fmt, *a):
        return


class _ProbeServer(ThreadingHTTPServer):
    daemon_threads = True
    allow_reuse_address = True
    request_queue_size = 16

    def __init__(self, addr, owner):
        super().__init__(addr, _ProbeHandler)
        self.owner = owner

    def get_request(self):
        conn, addr = super().get_request()
        self.owner._note_connection(addr)
        return conn, addr


def run_doctor(args):
    port = args.port
    wait_s = max(0, args.doctor_wait)
    verdicts = []

    def ok(msg):
        log("  [ OK ] " + msg)

    def warn(msg):
        log("  [AVISO] " + msg)
        verdicts.append(("AVISO", msg))

    def bad(msg):
        log("  [FALHA] " + msg)
        verdicts.append(("FALHA", msg))

    log("=================================================")
    log(" PONTE MCP --doctor  (v%s)" % VERSION)
    log("=================================================")
    log("1) Ambiente")
    log("  Python %s em %s | Termux: %s" % (sys.version.split()[0], sys.platform,
                                            "sim" if is_termux() else "nao detectado"))
    if shutil.which("termux-wake-lock"):
        ok("termux-wake-lock disponivel (rode a ponte com --wake-lock)")
    else:
        warn("termux-wake-lock nao encontrado: sem ele o Android pode dormir o Termux")

    log("2) Interfaces de rede")
    ips = detect_ips()
    for ip in ips:
        log("  %-16s %s" % (ip, ip_class(ip)))
    outside = [ip for ip in ips if ip_class(ip) != "loopback"]
    ts = [ip for ip in outside if ip_class(ip) == "tailscale"]
    lan = [ip for ip in outside if ip_class(ip) == "lan"]
    if not outside:
        bad("so existe loopback: sem Wi-Fi/dados/VPN. Nenhum outro aparelho vai alcancar este.")
    if ts:
        ok("Tailscale detectado (%s)" % ", ".join(ts))
    else:
        warn("nenhum IP 100.64.0.0/10: o Tailscale esta desconectado neste aparelho "
             "(abra o app e ligue a chave/VPN) ou voce vai usar so a LAN")
    if lan:
        ok("LAN detectada (%s)" % ", ".join(lan))
    if shutil.which("tailscale"):
        try:
            out = subprocess.run(["tailscale", "status"], capture_output=True, text=True, timeout=4)
            first = (out.stdout or out.stderr or "").strip().splitlines()[:6]
            log("  tailscale status:")
            for line in first:
                log("    " + line)
        except Exception as exc:
            log("  tailscale status falhou: %s" % exc)
    else:
        log("  (CLI `tailscale` nao existe aqui: normal no app Android; confira pelo app)")

    log("3) Porta %d" % port)
    server = None
    probes = []
    reuse_running = False
    try:
        server = PonteServer((args.host, port), args.token or "doctor", args.timeout, announce=False)
    except OSError as exc:
        if getattr(exc, "errno", None) == errno.EADDRINUSE:
            good, _ = http_health("127.0.0.1", port)
            if good:
                reuse_running = True
                ok("a porta %d ja tem uma PONTE rodando (otimo). O doctor so vai testar de dentro." % port)
            else:
                bad("a porta %d esta ocupada por OUTRO programa. Troque com --port." % port)
        else:
            bad("nao abriu %s:%d -> %s" % (args.host, port, exc))
    else:
        server.start_background()
        threading.Thread(target=server.serve_forever, daemon=True).start()
        ok("bind %s:%d aberto (fila %d)" % (args.host, port, BACKLOG))
        for extra in args.doctor_ports:
            if extra == port:
                continue
            try:
                ps = _ProbeServer((args.host, extra), server)
                threading.Thread(target=ps.serve_forever, daemon=True).start()
                probes.append(extra)
                ok("porta de comparacao %d aberta" % extra)
            except OSError as exc:
                warn("porta de comparacao %d nao abriu: %s" % (extra, exc))

    log("4) TCP e HTTP de DENTRO deste aparelho (so prova que escuta; nao passa pela rede)")
    for ip in ips:
        tcp_ok, ms, err = tcp_probe(ip, port)
        if tcp_ok:
            good, herr = http_health(ip, port)
            if good:
                ok("%-15s tcp+http (%.0f ms)" % (ip, ms))
            else:
                bad("%-15s tcp abre mas /health falhou (%s)" % (ip, herr))
        else:
            bad("%-15s %s" % (ip, err))

    def ext_state():
        """(contador de conexoes externas, ip do ultimo) ou None se indisponivel."""
        if server is not None:
            st = server.stats_snapshot()
            return st["externas"], st["ultimo_externo_ip"]
        try:
            with _local_opener().open("http://127.0.0.1:%d/health" % port, timeout=2) as r:
                h = json.loads(r.read().decode("utf-8", "replace"))
            last = (h.get("ultimo_externo") or {}).get("ip")
            return int(h.get("conexoes_externas", 0)), last
        except Exception:
            return None

    if (server is not None or reuse_running) and wait_s > 0:
        log("5) TESTE DE FORA: agora use OUTRO aparelho durante %d s" % wait_s)
        log("   Mantenha ESTA tela do Termux aberta e a tela do celular ligada.")
        for ip in outside:
            log("   de outro aparelho:  nc -vz %s %d" % (ip, port))
            log("                       curl -v --connect-timeout 5 http://%s:%d/health" % (ip, port))
        for extra in probes:
            log("   porta de comparacao: nc -vz %s %d" % ((outside or ["IP"])[0], extra))
        log("   Resultado de nc: 'succeeded/open' = alcancou | 'refused' = chegou ate o aparelho")
        log("   mas nada escutava | 'timed out' = pacote descartado no caminho.")
        first = ext_state()
        base = first[0] if first else 0
        deadline = now() + wait_s
        seen = base
        next_tick = now() + 15
        while now() < deadline:
            time.sleep(0.5)
            cur = ext_state()
            if cur and cur[0] != seen:
                seen = cur[0]
                log("   >>> CONEXAO EXTERNA RECEBIDA de %s (%s)  [total %d]"
                    % (cur[1], ip_class(cur[1] or ""), seen))
            if now() >= next_tick:
                next_tick = now() + 15
                log("   ... %ds restantes, conexoes externas ate agora: %d"
                    % (max(0, int(deadline - now())), seen))
        got = seen - base if reuse_running else seen
    else:
        got = None

    log("=================================================")
    log(" VEREDITO")
    log("=================================================")
    fails = [m for n, m in verdicts if n == "FALHA"]
    if fails:
        log(" Problema NESTE aparelho (corrija primeiro):")
        for m in fails:
            log("   - " + m)
    if got is None:
        log(" Teste de fora NAO executado (use --doctor-wait 90 e teste do outro aparelho).")
    elif got > 0:
        log(" A ponte RECEBEU conexao de outro aparelho (%d). O caminho de rede ate aqui esta aberto." % got)
        log(" Se a IA ainda falha, o problema nao e rede: confira senha, URL /mcp e se o painel esta armado.")
    else:
        log(" NENHUMA conexao de outro aparelho chegou em %d s." % wait_s)
        log(" Se voce testou durante a espera, os pacotes estao sendo descartados ANTES do Termux.")
        log(" Distinga a causa (veja o RELATORIO_CORRECAO.txt para o passo a passo):")
        log("   a) Teste pela LAN com o Tailscale DESLIGADO nos dois aparelhos. Se a LAN tambem")
        log("      falha, a causa NAO e Tailscale/ACL: e Android/HyperOS (Termux restrito em segundo")
        log("      plano, economia de bateria) ou isolamento de clientes do Wi-Fi.")
        log("   b) Se so o 100.x falha e a LAN funciona: Tailscale (Shields up / ACL da tailnet).")
        log("   c) Rode com --doctor-ports 8080 e teste tambem a 8080: se so a %d falha, e ACL por porta." % port)
        log("   d) 'refused' em vez de 'timed out' = nada escutando: a ponte nao estava rodando.")
    log("=================================================")
    if server is not None:
        server.stop_background()
        server.close_panels()
        server.shutdown()
        server.server_close()
    return 0


def parse_ports(text):
    ports = []
    for part in (text or "").split(","):
        part = part.strip()
        if not part:
            continue
        try:
            n = int(part)
        except ValueError:
            raise argparse.ArgumentTypeError("porta invalida: %r" % part)
        if not 1 <= n <= 65535:
            raise argparse.ArgumentTypeError("porta fora de 1-65535: %d" % n)
        ports.append(n)
    return ports


def main(argv=None):
    global VERBOSE
    p = argparse.ArgumentParser(
        description="Ponte entre a IA e o painel MCP do Delta (Luau, sem compilar nada).")
    p.add_argument("--serve", action="store_true",
                   help="roda o relay e deixa aberto (PC/Termux)")
    p.add_argument("--stdio", action="store_true",
                   help="modo MCP stdio para a IA (Claude Code, Cursor...)")
    p.add_argument("--doctor", action="store_true",
                   help="diagnostico de rede: testa bind, IPs e mostra se outro aparelho alcanca a ponte")
    p.add_argument("--doctor-wait", type=int, default=90,
                   help="segundos que o --doctor espera conexoes de fora (padrao 90; 0 = pula)")
    p.add_argument("--doctor-ports", type=parse_ports, default=[],
                   help="portas extras para comparar no --doctor (ex.: 8080,9000)")
    p.add_argument("--host", default="0.0.0.0",
                   help="endereco IPv4 de escuta (padrao 0.0.0.0 = todas as interfaces)")
    p.add_argument("--port", type=int, default=DEFAULT_PORT, help="porta (padrao 8765)")
    p.add_argument("--token", default="", help="senha da ponte, igual a do painel")
    p.add_argument("--url", default="", help="no --stdio: URL /mcp da ponte")
    p.add_argument("--timeout", type=float, default=120.0,
                   help="espera maxima por resposta do painel (padrao 120s)")
    p.add_argument("--wake-lock", action="store_true",
                   help="no --serve: roda termux-wake-lock (Termux) enquanto a ponte vive")
    p.add_argument("--verbose", action="store_true", help="mostra todos os pedidos HTTP e detalhes")
    p.add_argument("--version", action="store_true", help="mostra a versao e sai")
    args = p.parse_args(argv)

    VERBOSE = args.verbose
    if args.version:
        print("PONTE_MCP.py", VERSION)
        return 0
    if not 1 <= args.port <= 65535:
        log("--port fora de 1-65535")
        return 1
    if args.doctor:
        return run_doctor(args)
    if not args.serve and not args.stdio:
        p.print_help()
        return 1
    if not args.token:
        args.token = secrets.token_urlsafe(6)
        log("SENHA GERADA:", args.token)
        log("use essa mesma senha no painel do Delta e na configuracao da IA")
    if args.serve:
        return run_serve(args)
    return run_stdio(args)


if __name__ == "__main__":
    try:
        sys.exit(main())
    except KeyboardInterrupt:
        sys.exit(130)
