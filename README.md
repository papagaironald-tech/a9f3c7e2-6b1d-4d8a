--[[
=====================================================================================
  PAINEL MCP v3.0  |  Delta / Android  |  nenhuma instalação externa
=====================================================================================

  POR QUE A VERSAO ANTIGA NUNCA SAIA DE "offline"
  ------------------------------------------------
  Luau dentro do Roblox NAO abre porta de rede. Nao existe "escutar conexao"
  em executor nenhum (Delta incluso). O painel antigo tentava conversar com
  http://127.0.0.1:8765 como se houvesse um servidor rodando no aparelho.
  Resultado: ConnectFail eterno, com o log repetindo "Ponte offline" de 3 em 3s.

  Esta versao INVERTE a direcao:
    - a conversa acontece por FORA (o script pergunta, o outro lado responde),
      nunca por dentro esperando alguem bater na porta;
    - e o MODO MANUAL funciona sem nada instalado: a IA manda o comando no chat,
      voce cola no painel, ele executa e o resultado ja vai pro clipboard pronto
      pra colar de volta.

  MODOS DE OPERACAO
  -----------------
  1) MANUAL (padrao, 100% offline, zero instalação)
     - Cole um JSON de comando (ou codigo Luau puro) no campo do painel
     - Toque em EXECUTAR
     - O resultado e copiado automaticamente para a area de transferencia
     - Cole no chat da IA

  2) RELAY (opcional, se voce tiver uma URL de ponte)
     - O painel faz POST em <url>/poll pedindo comandos e devolve em <url>/result
     - Trabalha em segundo plano, sem travar o jogo
     - Se a URL nao responder, ele avisa UMA vez e para de tentar em loop infinito

  PROTOCOLO DO RELAY (JSON sobre HTTPS)
  -------------------------------------
     POST /poll   {"sid":"...","token":"...","after":12}
                  -> {"commands":[{"id":13,"tool":"tree","args":{"path":"game"}}]}
     POST /result {"sid":"...","token":"...","id":13,"ok":true,"result":{...}}
     GET  /health -> {"ok":true}

  FORMATO DE COMANDO (manual ou relay)
  ------------------------------------
     {"tool":"exec","args":{"code":"print(game.PlaceId)"}}
     {"tool":"tree","args":{"path":"game.Workspace","depth":2}}
     {"tool":"fire","args":{"path":"ReplicatedStorage.MeuRemote","args":[1,"texto"]}}

  Use {"tool":"help"} para a IA ver todas as ferramentas disponiveis.
=====================================================================================
--]]

--=====================================================================================
-- 0) SERVICOS E AMBIENTE
--=====================================================================================

local Players          = game:GetService("Players")
local HttpService      = game:GetService("HttpService")
local UserInputService = game:GetService("UserInputService")
local RunService       = game:GetService("RunService")
local TweenService     = game:GetService("TweenService")

local LP = Players.LocalPlayer

-- ambiente do executor (Delta e afins)
local ENV = _G
pcall(function()
	if type(getgenv) == "function" then
		local g = getgenv()
		if type(g) == "table" then ENV = g end
	end
end)

local function envFn(name)
	if type(ENV) == "table" and type(ENV[name]) == "function" then return ENV[name] end
	if type(_G[name]) == "function" then return _G[name] end
	return nil
end

-- correcao do bug "funcoes ausentes: getclipboard"
-- getclipboard e raro em Android. Aqui o clipboard e SEMPRE escrita,
-- com fallback para arquivo quando setclipboard nao existe.
local fn_setclipboard = envFn("setclipboard")
local fn_writefile    = envFn("writefile")
local fn_readfile     = envFn("readfile")
local fn_isfile       = envFn("isfile")
local fn_listfiles    = envFn("listfiles")
local fn_delfile      = envFn("deletefile")
local fn_makefolder   = envFn("makefolder")
local fn_isfolder     = envFn("isfolder")
local fn_getcustomasset = envFn("getcustomasset")
local fn_keypress     = envFn("keypress") or envFn("key_press")
local fn_keyrelease   = envFn("keyrelease") or envFn("key_release")
local fn_identifyexecutor = envFn("identifyexecutor")

-- HTTP do executor (Delta expoe "request")
local HTTP_FN = nil
do
	local list = {}
	local function push(v)
		if type(v) == "function" then table.insert(list, v) end
	end
	pcall(function()
		if type(ENV) == "table" then
			push(ENV.request)
			if type(ENV.http) == "function" then push(ENV.http) end
			if type(ENV.http) == "table" then push(ENV.http.request) end
			if type(ENV.syn) == "table" then push(ENV.syn.request) end
			push(ENV.http_request)
			push(ENV.syn_request)
		end
		push(_G.request)
	end)
	HTTP_FN = list[1]
end

--=====================================================================================
-- 1) CONFIGURACAO
--=====================================================================================

local CFG_FILE = "mcp_panel_v3_config.json"

local CFG = {
	url       = "http://127.0.0.1:8765",
	senha     = "",
	intervalo = 2,
	autoArmar = false,
	travado   = true,
	oculto    = false,
	autoCopia = true,
}

local function carregarConfig()
	if not (fn_isfile and fn_readfile) then return end
	local ok, bruto = pcall(fn_readfile, CFG_FILE)
	if not ok or type(bruto) ~= "string" or bruto == "" then return end
	local ok2, dado = pcall(function() return HttpService:JSONDecode(bruto) end)
	if not ok2 or type(dado) ~= "table" then return end
	for k, v in pairs(dado) do
		if CFG[k] ~= nil and type(v) == type(CFG[k]) then CFG[k] = v end
	end
end

local function salvarConfig()
	if not (fn_writefile and fn_makefolder) then return false end
	pcall(fn_makefolder, "mcp")
	pcall(fn_writefile, CFG_FILE, HttpService:JSONEncode(CFG))
	return true
end

carregarConfig()
CFG.oculto = false -- sempre abre visivel (evita "carregou e nao aparece nada")

--=====================================================================================
-- 2) LOG
--=====================================================================================

local LOG = {}
local LOG_MAX = 90
local logHooks = {}

local function agora()
	local ok, t = pcall(function() return os.date("*t") end)
	if ok and type(t) == "table" then
		return string.format("%02d:%02d:%02d", t.hour, t.min, t.sec)
	end
	return tostring(math.floor(os.clock()))
end

local function log(tipo, msg)
	local linha = string.format("[%s] %s", agora(), tostring(msg))
	table.insert(LOG, 1, { tipo = tipo, texto = linha })
	while #LOG > LOG_MAX do table.remove(LOG) end
	for _, hook in ipairs(logHooks) do
		pcall(hook, linha, tipo)
	end
end

local function logTexto()
	local out = {}
	for _, e in ipairs(LOG) do table.insert(out, e.texto) end
	return table.concat(out, "\n")
end

--=====================================================================================
-- 3) JSON + EMPACOTAMENTO DE VALORES
--=====================================================================================

local function jenc(v)
	local ok, s = pcall(function() return HttpService:JSONEncode(v) end)
	if ok and type(s) == "string" then return s end
	return '{"erro":"falha ao gerar JSON"}'
end

local function jdec(s)
	if type(s) ~= "string" or s == "" then return nil end
	local ok, v = pcall(function() return HttpService:JSONDecode(s) end)
	if ok and type(v) == "table" then return v end
	return nil
end

local function caminhoDe(inst)
	if typeof(inst) ~= "Instance" then return nil end
	local ok, p = pcall(function() return inst:GetFullName() end)
	if ok and type(p) == "string" then return p end
	return tostring(inst)
end

local packv

packv = function(v, prof, vistos)
	prof = prof or 0
	vistos = vistos or {}
	local t = typeof(v)

	if v == nil then return "<nil>" end
	if t == "boolean" or t == "number" then return v end
	if t == "string" then
		if #v > 6000 then return string.sub(v, 1, 6000) .. "...<cortado>" end
		return v
	end

	if t == "Instance" then
		local nome = "<destruido>"
		pcall(function() nome = v.Name end)
		return { __t = "Instance", caminho = caminhoDe(v), classe = v.ClassName, nome = nome }
	end

	if prof > 4 then return "<" .. t .. ">" end

	if t == "Vector3" then return { __t = "Vector3", x = v.X, y = v.Y, z = v.Z } end
	if t == "Vector2" then return { __t = "Vector2", x = v.X, y = v.Y } end
	if t == "Color3" then return { __t = "Color3", r = v.R, g = v.G, b = v.B } end
	if t == "UDim2" then return { __t = "UDim2", texto = tostring(v) } end
	if t == "UDim" then return { __t = "UDim", texto = tostring(v) } end
	if t == "CFrame" then
		local ok, p = pcall(function() return v.Position end)
		if ok then return { __t = "CFrame", x = p.X, y = p.Y, z = p.Z } end
		return { __t = "CFrame", texto = tostring(v) }
	end
	if t == "EnumItem" then return { __t = "Enum", valor = tostring(v) } end
	if t == "RBXScriptSignal" then return "<sinal>" end

	if t == "table" then
		if vistos[v] then return "<ciclo>" end
		vistos[v] = true
		local out = {}
		local n = 0
		for k, val in pairs(v) do
			n = n + 1
			if n > 250 then
				out["..."] = "cortado em 250 chaves"
				break
			end
			local chave = k
			if type(chave) ~= "string" and type(chave) ~= "number" then
				chave = tostring(chave)
			end
			-- chaves numericas ficam numericas: array continua array no JSON
			out[chave] = packv(val, prof + 1, vistos)
		end
		return out
	end

	return "<" .. t .. ">"
end

local function empacotar(v)
	local ok, r = pcall(packv, v, 0, {})
	if ok then return r end
	return "<nao serializavel: " .. tostring(r) .. ">"
end

--=====================================================================================
-- 4) CLIPBOARD (com fallback pra arquivo)
--=====================================================================================

local ULTIMO_RESULTADO = ""

local function copiar(texto)
	texto = tostring(texto or "")
	if texto == "" then return false, "vazio" end
	if fn_setclipboard then
		local ok = pcall(fn_setclipboard, texto)
		if ok then return true, "clipboard" end
	end
	if fn_writefile then
		local ok = pcall(fn_writefile, "mcp_ultimo_resultado.json", texto)
		if ok then return true, "arquivo mcp_ultimo_resultado.json" end
	end
	return false, "sem clipboard e sem writefile"
end

--=====================================================================================
-- 5) RESOLVER CAMINHO DE INSTANCIA
--=====================================================================================

local function resolver(caminho)
	if type(caminho) ~= "string" or caminho == "" then return nil, "caminho vazio" end
	local p = caminho
	if p == "game" then return game end
	if string.sub(p, 1, 5) == "game." then p = string.sub(p, 6) end

	local atual = game
	for parte in string.gmatch(p, "[^%.]+") do
		local prox = nil
		if parte == "LocalPlayer" and atual == game then
			prox = LP
		elseif parte == "Players" and atual == game then
			prox = Players
		else
			pcall(function() prox = atual:FindFirstChild(parte) end)
			if not prox then
				pcall(function() prox = atual:FindFirstChild(parte, true) end)
			end
		end
		if not prox then
			return nil, "nao encontrei '" .. parte .. "' dentro de " .. tostring(atual)
		end
		atual = prox
	end
	return atual
end

--=====================================================================================
-- 6) CONVERSAO DE VALOR PARA SET
--=====================================================================================

local function converter(atual, valor)
	local t = typeof(atual)
	if t == "Vector3" and type(valor) == "table" then
		return Vector3.new(valor.x or valor[1] or 0, valor.y or valor[2] or 0, valor.z or valor[3] or 0)
	end
	if t == "Vector2" and type(valor) == "table" then
		return Vector2.new(valor.x or valor[1] or 0, valor.y or valor[2] or 0)
	end
	if t == "Color3" and type(valor) == "table" then
		local r = valor.r or valor[1] or 0
		local g = valor.g or valor[2] or 0
		local b = valor.b or valor[3] or 0
		if r > 1 or g > 1 or b > 1 then
			return Color3.fromRGB(r, g, b)
		end
		return Color3.new(r, g, b)
	end
	if t == "CFrame" and type(valor) == "table" then
		return CFrame.new(valor.x or 0, valor.y or 0, valor.z or 0)
	end
	if t == "UDim2" and type(valor) == "table" then
		return UDim2.new(valor.xs or 0, valor.xo or 0, valor.ys or 0, valor.yo or 0)
	end
	if t == "EnumItem" then
		local ok, item = pcall(function() return atual.EnumType[valor] end)
		if ok and item then return item end
		return nil, "valor de Enum invalido: " .. tostring(valor)
	end
	if t == "boolean" then
		return valor == true or valor == "true"
	end
	if t == "number" and type(valor) == "string" then
		local n = tonumber(valor)
		if n then return n end
	end
	return valor
end

--=====================================================================================
-- 7) FERRAMENTAS (o que a IA pode fazer no jogo)
--=====================================================================================

local httpRequest -- declarado aqui, implementado na secao 9

local Tools = {}

Tools.ping = function()
	return { ok = true, pong = true, t = os.time() }
end

Tools.exec = function(a)
	local code = a.code or a.script or a.lua
	if type(code) ~= "string" then
		return { ok = false, erro = "envie {code='...'}" }
	end
	local loader = loadstring or load
	if type(loader) ~= "function" then
		return { ok = false, erro = "executor sem loadstring" }
	end
	local chunk, cerr = loader(code)
	if not chunk then
		return { ok = false, erro = "erro de sintaxe: " .. tostring(cerr) }
	end
	local embalar = table.pack or function(...) return { n = select("#", ...), ... } end
	local ok, res = pcall(function()
		return embalar(chunk())
	end)
	if not ok then
		return { ok = false, erro = tostring(res) }
	end
	local saida = {}
	for i = 1, (res.n or 0) do
		table.insert(saida, empacotar(res[i]))
	end
	return { ok = true, retornos = saida }
end

Tools.place = function()
	local nome = "?"
	pcall(function()
		local info = game:GetService("MarketplaceService"):GetProductInfo(game.PlaceId)
		if info and info.Name then nome = info.Name end
	end)
	return {
		ok = true,
		PlaceId = game.PlaceId,
		JobId = game.JobId,
		Nome = nome,
		Cliente = "Roblox " .. tostring(game.Version and game.Version or "?"),
	}
end

Tools.players = function()
	local out = {}
	for _, p in ipairs(Players:GetPlayers()) do
		local item = { nome = p.Name, display = p.DisplayName, userId = p.UserId, time = p.Team and p.Team.Name or nil }
		local char = p.Character
		if char then
			local hrp = char:FindFirstChild("HumanoidRootPart")
			if hrp then
				item.pos = { x = hrp.Position.X, y = hrp.Position.Y, z = hrp.Position.Z }
			end
		end
		table.insert(out, item)
	end
	return { ok = true, total = #out, jogadores = out }
end

Tools.tree = function(a)
	local inst, err = resolver(a.path or "game")
	if not inst then return { ok = false, erro = err } end
	local maxProf = math.clamp(tonumber(a.depth) or 3, 1, 6)
	local maxFilhos = math.clamp(tonumber(a.max) or 120, 1, 300)
	local contador = 0
	local teto = tonumber(a.teto) or 1200

	local function andar(no, prof)
		contador = contador + 1
		local item = { nome = no.Name, classe = no.ClassName }
		if contador >= teto then return item end
		if prof < maxProf then
			local filhos = {}
			local ok, lista = pcall(function() return no:GetChildren() end)
			if ok and type(lista) == "table" then
				for i, f in ipairs(lista) do
					if i > maxFilhos then break end
					table.insert(filhos, andar(f, prof + 1))
				end
			end
			if #filhos > 0 then item.filhos = filhos end
		end
		return item
	end

	return { ok = true, arvore = andar(inst, 0) }
end

Tools.children = function(a)
	local inst, err = resolver(a.path)
	if not inst then return { ok = false, erro = err } end
	local out = {}
	for _, f in ipairs(inst:GetChildren()) do
		table.insert(out, { nome = f.Name, classe = f.ClassName })
	end
	return { ok = true, caminho = caminhoDe(inst), total = #out, filhos = out }
end

Tools.find = function(a)
	local raiz, err = resolver(a.path or "game")
	if not raiz then return { ok = false, erro = err } end
	local alvo = tostring(a.name or "")
	if alvo == "" then return { ok = false, erro = "informe o nome" } end
	local out, limite = {}, math.clamp(tonumber(a.max) or 40, 1, 200)
	local visitados = 0
	local tetoVisita = tonumber(a.teto) or 5000
	local alvoMin = string.lower(alvo)

	local function procurar(no)
		if #out >= limite or visitados >= tetoVisita then return end
		visitados = visitados + 1
		local ok, filhos = pcall(function() return no:GetChildren() end)
		if not ok or type(filhos) ~= "table" then return end
		for _, f in ipairs(filhos) do
			if #out >= limite or visitados >= tetoVisita then return end
			if string.find(string.lower(f.Name), alvoMin, 1, true) then
				table.insert(out, { caminho = caminhoDe(f), classe = f.ClassName })
			end
			procurar(f)
		end
	end
	procurar(raiz)
	return { ok = true, total = #out, achados = out }
end

Tools.get = function(a)
	local inst, err = resolver(a.path)
	if not inst then return { ok = false, erro = err } end
	local prop = tostring(a.prop or "")
	if prop == "" then return { ok = false, erro = "informe prop" } end
	local ok, valor = pcall(function() return inst[prop] end)
	if not ok then return { ok = false, erro = tostring(valor) } end
	return { ok = true, caminho = caminhoDe(inst), prop = prop, valor = empacotar(valor) }
end

Tools.set = function(a)
	local inst, err = resolver(a.path)
	if not inst then return { ok = false, erro = err } end
	local prop = tostring(a.prop or "")
	if prop == "" then return { ok = false, erro = "informe prop" } end
	local atual, leituraOk = nil, false
	pcall(function() atual = inst[prop]; leituraOk = true end)
	local novo = a.valor
	if leituraOk then
		local conv, cerr = converter(atual, novo)
		if cerr then return { ok = false, erro = cerr } end
		novo = conv
	end
	local ok, erro = pcall(function() inst[prop] = novo end)
	if not ok then return { ok = false, erro = tostring(erro) } end
	return { ok = true, caminho = caminhoDe(inst), prop = prop, novo = empacotar(a.valor) }
end

Tools.remotes = function(a)
	local raiz, err = resolver(a.path or "ReplicatedStorage")
	if not raiz then return { ok = false, erro = err } end
	local out = {}
	for _, d in ipairs(raiz:GetDescendants()) do
		if d:IsA("RemoteEvent") or d:IsA("RemoteFunction") or d:IsA("UnreliableRemoteEvent") or d:IsA("BindableEvent") then
			table.insert(out, { caminho = caminhoDe(d), classe = d.ClassName })
			if #out >= 300 then break end
		end
	end
	return { ok = true, total = #out, remotes = out }
end

local function lerArgs(args)
	if type(args) ~= "table" then return {} end
	local out = {}
	for i = 1, #args do table.insert(out, args[i]) end
	return out
end

Tools.fire = function(a)
	local inst, err = resolver(a.path)
	if not inst then return { ok = false, erro = err } end
	local args = lerArgs(a.args)
	local unpackFn = table.unpack or unpack
	if inst:IsA("RemoteEvent") or inst:IsA("UnreliableRemoteEvent") then
		local ok, e = pcall(function() inst:FireServer(unpackFn(args)) end)
		if not ok then return { ok = false, erro = tostring(e) } end
		return { ok = true, disparou = caminhoDe(inst), args = #args }
	end
	if inst:IsA("BindableEvent") then
		local ok, e = pcall(function() inst:Fire(unpackFn(args)) end)
		if not ok then return { ok = false, erro = tostring(e) } end
		return { ok = true, disparou = caminhoDe(inst), args = #args }
	end
	return { ok = false, erro = "nao e RemoteEvent/BindableEvent: " .. inst.ClassName }
end

Tools.invoke = function(a)
	local inst, err = resolver(a.path)
	if not inst then return { ok = false, erro = err } end
	if not inst:IsA("RemoteFunction") then
		return { ok = false, erro = "nao e RemoteFunction: " .. inst.ClassName }
	end
	local args = lerArgs(a.args)
	local unpackFn = table.unpack or unpack
	local ok, res = pcall(function() return inst:InvokeServer(unpackFn(args)) end)
	if not ok then return { ok = false, erro = tostring(res) } end
	return { ok = true, retorno = empacotar(res) }
end

Tools.files = function(a)
	local op = tostring(a.op or "list")
	local caminho = a.path
	if op == "list" then
		if not fn_listfiles then return { ok = false, erro = "executor sem listfiles" } end
		local ok, lista = pcall(fn_listfiles, caminho or "")
		if not ok then return { ok = false, erro = tostring(lista) } end
		return { ok = true, arquivos = empacotar(lista) }
	end
	if op == "read" then
		if not fn_readfile then return { ok = false, erro = "executor sem readfile" } end
		local ok, dados = pcall(fn_readfile, caminho)
		if not ok then return { ok = false, erro = tostring(dados) } end
		if type(dados) == "string" and #dados > 20000 then
			dados = string.sub(dados, 1, 20000) .. "...<cortado>"
		end
		return { ok = true, conteudo = dados }
	end
	if op == "write" then
		if not fn_writefile then return { ok = false, erro = "executor sem writefile" } end
		local ok, e = pcall(fn_writefile, caminho, tostring(a.content or ""))
		if not ok then return { ok = false, erro = tostring(e) } end
		return { ok = true, gravado = caminho, bytes = #tostring(a.content or "") }
	end
	if op == "append" then
		if not (fn_readfile and fn_writefile) then return { ok = false, erro = "executor sem readfile/writefile" } end
		local atual = ""
		if fn_isfile then
			local existe = pcall(fn_isfile, caminho)
			if existe then
				local ok, dados = pcall(fn_readfile, caminho)
				if ok and type(dados) == "string" then atual = dados end
			end
		end
		local ok, e = pcall(fn_writefile, caminho, atual .. tostring(a.content or ""))
		if not ok then return { ok = false, erro = tostring(e) } end
		return { ok = true, anexado = caminho }
	end
	if op == "delete" then
		if not fn_delfile then return { ok = false, erro = "executor sem delfile" } end
		local ok, e = pcall(fn_delfile, caminho)
		if not ok then return { ok = false, erro = tostring(e) } end
		return { ok = true, apagado = caminho }
	end
	return { ok = false, erro = "op invalida (use list/read/write/append/delete)" }
end

Tools.console = function()
	local out = {}
	for _, e in ipairs(LOG) do table.insert(out, e.texto) end
	return { ok = true, linhas = out }
end

Tools.wait = function(a)
	local t = tonumber(a.segundos or a.t) or 1
	if t > 30 then t = 30 end
	task.wait(t)
	return { ok = true, esperou = t }
end

Tools.key = function(a)
	local k = tostring(a.key or "")
	if k == "" then return { ok = false, erro = "informe key" } end
	if fn_keypress and fn_keyrelease then
		pcall(fn_keypress, k)
		task.wait(tonumber(a.hold) or 0.06)
		pcall(fn_keyrelease, k)
		return { ok = true, via = "keypress", tecla = k }
	end
	local VirtualUser = game:GetService("VirtualUser")
	VirtualUser:CaptureController()
	local KeyCodes = {
		space = Enum.KeyCode.Space, w = Enum.KeyCode.W, a = Enum.KeyCode.A,
		s = Enum.KeyCode.S, d = Enum.KeyCode.D, e = Enum.KeyCode.E,
		q = Enum.KeyCode.Q, r = Enum.KeyCode.R, f = Enum.KeyCode.F,
	}
	local code = KeyCodes[string.lower(k)]
	if not code then return { ok = false, erro = "tecla nao mapeada: " .. k } end
	VirtualUser:ButtonDown({ code })
	task.wait(tonumber(a.hold) or 0.08)
	VirtualUser:ButtonUp({ code })
	return { ok = true, via = "VirtualUser", tecla = k }
end

Tools.http = function(a)
	if type(a.url) ~= "string" then return { ok = false, erro = "informe url" } end
	local res, err = httpRequest({
		Url = a.url,
		Method = a.method or "GET",
		Headers = type(a.headers) == "table" and a.headers or {},
		Body = a.body,
	})
	if not res then return { ok = false, erro = err } end
	local corpo = tostring(res.Body or "")
	if #corpo > 6000 then corpo = string.sub(corpo, 1, 6000) .. "...<cortado>" end
	return { ok = res.Success ~= false, status = res.StatusCode, corpo = corpo }
end

Tools.clipboard_copiar = function(a)
	local ok, via = copiar(tostring(a.texto or ""))
	return { ok = ok, via = via }
end

Tools.help = function()
	local nomes = {}
	for k in pairs(Tools) do table.insert(nomes, k) end
	table.sort(nomes)
	return {
		ok = true,
		ferramentas = nomes,
		exemplos = {
			{ tool = "exec", args = { code = "return game.PlaceId" } },
			{ tool = "tree", args = { path = "game.Workspace", depth = 2 } },
			{ tool = "get", args = { path = "game.Workspace", prop = "Name" } },
			{ tool = "remotes", args = { path = "ReplicatedStorage" } },
			{ tool = "fire", args = { path = "ReplicatedStorage.MeuRemote", args = { 1, "x" } } },
			{ tool = "players", args = {} },
			{ tool = "place", args = {} },
			{ tool = "files", args = { op = "list" } },
			{ tool = "console", args = {} },
		},
	}
end

--=====================================================================================
-- 8) DESPACHO DE COMANDO
--=====================================================================================

local function despachar(cmd)
	if type(cmd) ~= "table" then
		return { ok = false, erro = "comando nao e tabela" }
	end
	local nome = cmd.tool or cmd.name
	local args = cmd.args or cmd.arguments or {}
	if type(nome) ~= "string" then
		return { ok = false, erro = "comando sem tool" }
	end
	local fn = Tools[nome]
	if type(fn) ~= "function" then
		return { ok = false, erro = "ferramenta desconhecida: " .. nome }
	end
	local ok, res = pcall(fn, args)
	if not ok then
		log("erro", nome .. " falhou: " .. tostring(res))
		return { ok = false, erro = tostring(res) }
	end
	if type(res) ~= "table" then res = { ok = true, valor = empacotar(res) } end
	if res.ok == nil then res.ok = true end
	return res
end

--=====================================================================================
-- 9) HTTP (ponte) — usada so no modo relay
--=====================================================================================

httpRequest = function(opts)
	if not HTTP_FN then return nil, "executor sem funcao HTTP (request)" end
	local ok, res = pcall(HTTP_FN, opts)
	if not ok then return nil, tostring(res) end
	if type(res) ~= "table" then return nil, "resposta invalida do executor" end
	return res
end

local SESSAO = tostring(math.floor(os.time())) .. "-" .. tostring(math.random(1000, 9999))

local Ponte = {
	armado = false,
	thread = nil,
	ultimoId = 0,
	falhas = 0,
	online = false,
}

local function urlBase()
	local u = tostring(CFG.url or "")
	u = string.gsub(u, "/+$", "")
	return u
end

local function pontePost(rota, dados)
	dados.sid = SESSAO
	dados.token = CFG.senha
	local res, err = httpRequest({
		Url = urlBase() .. rota,
		Method = "POST",
		Headers = {
			["Content-Type"] = "application/json",
			["X-Token"] = tostring(CFG.senha or ""),
		},
		Body = jenc(dados),
	})
	if not res then return nil, err end
	local code = tonumber(res.StatusCode) or 0
	if code < 200 or code >= 300 then
		return nil, "HTTP " .. tostring(code)
	end
	return jdec(tostring(res.Body or "{}")) or {}
end

--=====================================================================================
-- 10) INTERFACE
--=====================================================================================

local COR = {
	fundo   = Color3.fromRGB(17, 17, 23),
	card    = Color3.fromRGB(27, 27, 36),
	card2   = Color3.fromRGB(35, 35, 46),
	acento  = Color3.fromRGB(126, 94, 255),
	verde   = Color3.fromRGB(64, 199, 126),
	vermelho= Color3.fromRGB(233, 84, 84),
	amarelo = Color3.fromRGB(240, 190, 70),
	texto   = Color3.fromRGB(236, 236, 246),
	fraco   = Color3.fromRGB(148, 148, 166),
}

local UI = {}
local estado = { destruido = false }

local function novo(classe, props, pai)
	local obj = Instance.new(classe)
	for k, v in pairs(props or {}) do
		pcall(function() obj[k] = v end)
	end
	if pai then obj.Parent = pai end
	return obj
end

local function canto(obj, r)
	local c = Instance.new("UICorner")
	c.CornerRadius = UDim.new(0, r or 8)
	c.Parent = obj
	return c
end

local function contorno(obj, cor, esp)
	local s = Instance.new("UIStroke")
	s.Color = cor or COR.card2
	s.Thickness = esp or 1
	s.Parent = obj
	return s
end

local function botao(pai, texto, cor, altura)
	local b = novo("TextButton", {
		Text = texto,
		Font = Enum.Font.GothamMedium,
		TextSize = 12,
		TextColor3 = COR.texto,
		BackgroundColor3 = cor or COR.card2,
		BackgroundTransparency = 0,
		AutoButtonColor = true,
		Size = UDim2.new(1, 0, 0, altura or 30),
		TextWrapped = true,
	}, pai)
	canto(b, 8)
	return b
end

local function entrada(pai, placeholder, texto, altura)
	local t = novo("TextBox", {
		Text = texto or "",
		PlaceholderText = placeholder or "",
		PlaceholderColor3 = COR.fraco,
		Font = Enum.Font.Code,
		TextSize = 12,
		TextColor3 = COR.texto,
		BackgroundColor3 = COR.card2,
		ClearTextOnFocus = false,
		Size = UDim2.new(1, 0, 0, altura or 28),
		TextXAlignment = Enum.TextXAlignment.Left,
		TextWrapped = (altura or 28) > 40,
		MultiLine = (altura or 28) > 40,
	}, pai)
	canto(t, 8)
	return t
end

local function raizHui()
	if type(gethui) == "function" then
		local ok, h = pcall(gethui)
		if ok and h then return h end
	end
	return LP:WaitForChild("PlayerGui")
end

local function atualizarStatus()
	if not UI.status then return end
	local modo = "MANUAL"
	if Ponte.armado then
		modo = "RELAY " .. (Ponte.online and "ONLINE" or "OFFLINE")
	elseif urlBase() ~= "" then
		modo = "RELAY PARADO"
	end
	local trava = CFG.travado and "ON" or "OFF"
	local linha = string.format(
		"modo: %s  |  trava: %s\nURL: %s\nlink: %s  |  falhas: %d  |  HTTP: %s",
		modo, trava, urlBase() ~= "" and urlBase() or "(vazio)",
		Ponte.online and "online" or "offline", Ponte.falhas,
		HTTP_FN and "ok" or "ausente"
	)
	UI.status.Text = linha
	local cor = COR.fraco
	if Ponte.online then cor = COR.verde elseif Ponte.armado then cor = COR.amarelo end
	UI.status.TextColor3 = cor
	if UI.link then
		UI.link.Text = Ponte.online and "LINK: online" or "LINK: offline"
		UI.link.TextColor3 = Ponte.online and COR.verde or COR.vermelho
	end
end

local function empurrarLog(linha, tipo)
	if not (UI.log and UI.logFrame) then return end
	local cor = COR.fraco
	if tipo == "erro" then cor = COR.vermelho
	elseif tipo == "ok" then cor = COR.verde
	elseif tipo == "aviso" then cor = COR.amarelo
	end
	local l = Instance.new("TextLabel")
	l.Text = linha
	l.Font = Enum.Font.Code
	l.TextSize = 10
	l.TextColor3 = cor
	l.TextXAlignment = Enum.TextXAlignment.Left
	l.TextWrapped = true
	l.BackgroundTransparency = 1
	l.Size = UDim2.new(1, -6, 0, 0)
	l.AutomaticSize = Enum.AutomaticSize.Y
	l.Parent = UI.log
end

local function arrastavel(frame, alca)
	local arrastando, inicio, posIni = false, nil, nil
	alca.InputBegan:Connect(function(input)
		if CFG.travado then return end
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			arrastando = true
			inicio = input.Position
			posIni = frame.Position
			input.Changed:Connect(function()
				if input.UserInputState == Enum.UserInputState.End then
					arrastando = false
				end
			end)
		end
	end)
	UserInputService.InputChanged:Connect(function(input)
		if not arrastando then return end
		if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
			local d = input.Position - inicio
			frame.Position = UDim2.new(
				posIni.X.Scale, posIni.X.Offset + d.X,
				posIni.Y.Scale, posIni.Y.Offset + d.Y
			)
			if UI.orbita then
				UI.orbita.Position = UDim2.new(frame.Position.X.Scale, frame.Position.X.Offset, frame.Position.Y.Scale, frame.Position.Y.Offset)
			end
		end
	end)
end

local executarManual

local function construir()

	local vp = workspace.CurrentCamera and workspace.CurrentCamera.ViewportSize or Vector2.new(400, 700)
	local larg = math.min(340, math.max(280, vp.X - 24))
	local alt = math.min(520, math.max(360, vp.Y - 120))

	local gui = Instance.new("ScreenGui")
	gui.Name = "MCPPainelV3"
	gui.ResetOnSpawn = false
	gui.IgnoreGuiInset = true
	gui.DisplayOrder = 2147483647
	gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
	gui.Parent = raizHui()

	gui.Destroying:Connect(function()
		estado.destruido = true
	end)

	UI.gui = gui

	local painel = novo("Frame", {
		Name = "Painel",
		Size = UDim2.fromOffset(larg, alt),
		Position = UDim2.new(1, -larg - 12, 0, 70),
		BackgroundColor3 = COR.fundo,
		BackgroundTransparency = 0.03,
		Visible = not CFG.oculto,
	}, gui)
	canto(painel, 14)
	contorno(painel, COR.card2, 1)
	UI.painel = painel

	-- cabecalho
	local cab = novo("Frame", {
		Name = "Cabecalho",
		Size = UDim2.new(1, 0, 0, 34),
		BackgroundColor3 = COR.card,
		BackgroundTransparency = 0,
	}, painel)
	canto(cab, 14)

	local titulo = novo("TextLabel", {
		Text = "PAINEL MCP v3.0",
		Font = Enum.Font.GothamBold,
		TextSize = 13,
		TextColor3 = COR.texto,
		BackgroundTransparency = 1,
		Position = UDim2.fromOffset(12, 0),
		Size = UDim2.new(1, -110, 1, 0),
		TextXAlignment = Enum.TextXAlignment.Left,
	}, cab)

	UI.link = novo("TextLabel", {
		Text = "LINK: offline",
		Font = Enum.Font.Code,
		TextSize = 10,
		TextColor3 = COR.vermelho,
		BackgroundTransparency = 1,
		Position = UDim2.new(1, -70, 0, 0),
		Size = UDim2.fromOffset(60, 34),
	}, cab)

	local btnTrava = novo("TextButton", {
		Text = "🔒",
		Font = Enum.Font.GothamBold,
		TextSize = 14,
		TextColor3 = CFG.travado and COR.verde or COR.fraco,
		BackgroundTransparency = 1,
		Position = UDim2.new(1, -100, 0, 0),
		Size = UDim2.fromOffset(28, 34),
	}, cab)

	local btnOcultar = novo("TextButton", {
		Text = "➖",
		Font = Enum.Font.GothamBold,
		TextSize = 14,
		TextColor3 = COR.fraco,
		BackgroundTransparency = 1,
		Position = UDim2.new(1, -32, 0, 0),
		Size = UDim2.fromOffset(28, 34),
	}, cab)

	arrastavel(painel, cab)

	-- corpo com lista
	local corpo = novo("ScrollingFrame", {
		Size = UDim2.new(1, -16, 1, -42),
		Position = UDim2.fromOffset(8, 38),
		BackgroundTransparency = 1,
		BorderSizePixel = 0,
		ScrollBarThickness = 2,
		CanvasSize = UDim2.new(0, 0, 0, 0),
		AutomaticCanvasSize = Enum.AutomaticSize.Y,
	}, painel)

	local lista = Instance.new("UIListLayout")
	lista.Padding = UDim.new(0, 6)
	lista.SortOrder = Enum.SortOrder.LayoutOrder
	lista.Parent = corpo

	UI.status = novo("TextLabel", {
		Text = "",
		Font = Enum.Font.Code,
		TextSize = 10,
		TextColor3 = COR.fraco,
		BackgroundColor3 = COR.card,
		TextXAlignment = Enum.TextXAlignment.Left,
		TextYAlignment = Enum.TextYAlignment.Top,
		TextWrapped = true,
		Size = UDim2.new(1, 0, 0, 56),
		LayoutOrder = 1,
	}, corpo)
	canto(UI.status, 8)
	local padStatus = Instance.new("UIPadding")
	padStatus.PaddingLeft = UDim.new(0, 8)
	padStatus.PaddingRight = UDim.new(0, 8)
	padStatus.PaddingTop = UDim.new(0, 4)
	padStatus.Parent = UI.status

	UI.url = entrada(corpo, "URL da ponte (relay) - vazio = manual", CFG.url, 28)
	UI.url.LayoutOrder = 2

	UI.senha = entrada(corpo, "senha / token", CFG.senha, 28)
	UI.senha.LayoutOrder = 3

	local linhaBtn = novo("Frame", {
		Size = UDim2.new(1, 0, 0, 30),
		BackgroundTransparency = 1,
		LayoutOrder = 4,
	}, corpo)
	local lb = Instance.new("UIListLayout")
	lb.FillDirection = Enum.FillDirection.Horizontal
	lb.Padding = UDim.new(0, 6)
	lb.Parent = linhaBtn
	for i = 1, 3 do
		local holder = novo("Frame", { Size = UDim2.new(0.33, -4, 1, 0), BackgroundTransparency = 1 }, linhaBtn)
		holder.LayoutOrder = i
		if i == 1 then
			UI.btnSalvar = botao(holder, "SALVAR", COR.acento, 30)
			UI.btnSalvar.Size = UDim2.new(1, 0, 1, 0)
		elseif i == 2 then
			UI.btnArmar = botao(holder, "ARMAR", COR.card2, 30)
			UI.btnArmar.Size = UDim2.new(1, 0, 1, 0)
		else
			UI.btnTestar = botao(holder, "TESTAR", COR.card2, 30)
			UI.btnTestar.Size = UDim2.new(1, 0, 1, 0)
		end
	end

	UI.logFrame = novo("ScrollingFrame", {
		Size = UDim2.new(1, 0, 0, 108),
		BackgroundColor3 = COR.card,
		BackgroundTransparency = 0,
		BorderSizePixel = 0,
		ScrollBarThickness = 3,
		CanvasSize = UDim2.new(0, 0, 0, 0),
		AutomaticCanvasSize = Enum.AutomaticSize.Y,
		LayoutOrder = 5,
	}, corpo)
	canto(UI.logFrame, 8)
	local padding = Instance.new("UIPadding")
	padding.PaddingLeft = UDim.new(0, 6)
	padding.PaddingRight = UDim.new(0, 4)
	padding.PaddingTop = UDim.new(0, 4)
	padding.Parent = UI.logFrame
	local ll = Instance.new("UIListLayout")
	ll.Padding = UDim.new(0, 2)
	ll.SortOrder = Enum.SortOrder.LayoutOrder
	ll.Parent = UI.logFrame
	UI.log = UI.logFrame

	UI.comando = entrada(corpo, '{"tool":"place"}  ou codigo Luau puro', "", 62)
	UI.comando.LayoutOrder = 6

	local linha2 = novo("Frame", {
		Size = UDim2.new(1, 0, 0, 30),
		BackgroundTransparency = 1,
		LayoutOrder = 7,
	}, corpo)
	local lb2 = Instance.new("UIListLayout")
	lb2.FillDirection = Enum.FillDirection.Horizontal
	lb2.Padding = UDim.new(0, 6)
	lb2.Parent = linha2

	local h1 = novo("Frame", { Size = UDim2.new(0.42, -3, 1, 0), BackgroundTransparency = 1 }, linha2)
	h1.LayoutOrder = 1
	UI.btnExec = botao(h1, "EXECUTAR", COR.verde, 30)
	UI.btnExec.Size = UDim2.new(1, 0, 1, 0)
	UI.btnExec.TextColor3 = Color3.fromRGB(12, 30, 20)

	local h2 = novo("Frame", { Size = UDim2.new(0.29, -3, 1, 0), BackgroundTransparency = 1 }, linha2)
	h2.LayoutOrder = 2
	UI.btnCopiar = botao(h2, "COPIAR RES.", COR.card2, 30)
	UI.btnCopiar.Size = UDim2.new(1, 0, 1, 0)

	local h3 = novo("Frame", { Size = UDim2.new(0.29, -3, 1, 0), BackgroundTransparency = 1 }, linha2)
	h3.LayoutOrder = 3
	UI.btnLog = botao(h3, "COPIAR LOG", COR.card2, 30)
	UI.btnLog.Size = UDim2.new(1, 0, 1, 0)

	UI.resultado = novo("TextLabel", {
		Text = "resultado: (nada ainda)",
		Font = Enum.Font.Code,
		TextSize = 10,
		TextColor3 = COR.fraco,
		BackgroundColor3 = COR.card,
		TextXAlignment = Enum.TextXAlignment.Left,
		TextYAlignment = Enum.TextYAlignment.Top,
		TextWrapped = true,
		Size = UDim2.new(1, 0, 0, 34),
		LayoutOrder = 8,
	}, corpo)
	canto(UI.resultado, 8)
	local padRes = Instance.new("UIPadding")
	padRes.PaddingLeft = UDim.new(0, 8)
	padRes.PaddingRight = UDim.new(0, 8)
	padRes.PaddingTop = UDim.new(0, 4)
	padRes.Parent = UI.resultado

	-- orbita (painel oculto)
	local orb = novo("TextButton", {
		Text = "MCP",
		Font = Enum.Font.GothamBold,
		TextSize = 11,
		TextColor3 = COR.texto,
		BackgroundColor3 = COR.acento,
		Size = UDim2.fromOffset(52, 52),
		Position = UDim2.new(1, -66, 0, 140),
		Visible = CFG.oculto,
		AutoButtonColor = true,
	}, gui)
	canto(orb, 26)
	contorno(orb, COR.acento, 1)
	UI.orbita = orb
	arrastavel(orb, orb)

	-- eventos
	btnTrava.MouseButton1Click:Connect(function()
		CFG.travado = not CFG.travado
		btnTrava.Text = CFG.travado and "🔒" or "🔓"
		btnTrava.TextColor3 = CFG.travado and COR.verde or COR.fraco
		log("ok", CFG.travado and "Trava ATIVADA: o painel nao sai mais da tela." or "Trava desligada: pode arrastar o painel.")
		salvarConfig()
		atualizarStatus()
	end)

	btnOcultar.MouseButton1Click:Connect(function()
		CFG.oculto = true
		painel.Visible = false
		orb.Visible = true
		salvarConfig()
		log("ok", "Painel oculto. Toque na bolinha MCP para voltar.")
	end)

	orb.MouseButton1Click:Connect(function()
		CFG.oculto = false
		painel.Visible = true
		orb.Visible = false
		salvarConfig()
	end)

	UI.btnSalvar.MouseButton1Click:Connect(function()
		CFG.url = UI.url.Text
		CFG.senha = UI.senha.Text
		local ok = salvarConfig()
		log("ok", ok and ("Config salva. URL: " .. (urlBase() ~= "" and urlBase() or "(manual)")) or "Nao consegui salvar (executor sem writefile), mas a config vale nesta sessao.")
		atualizarStatus()
	end)

	UI.btnArmar.MouseButton1Click:Connect(function()
		if Ponte.armado then
			Ponte.armado = false
			Ponte.online = false
			log("aviso", "Relay desarmado.")
			atualizarStatus()
			return
		end
		if urlBase() == "" then
			log("aviso", "Sem URL: use o MODO MANUAL. Cole o comando e toque em EXECUTAR.")
			return
		end
		if not HTTP_FN then
			log("erro", "Este executor nao expoe funcao HTTP. Use o MODO MANUAL.")
			return
		end
		Ponte.falhas = 0
		Ponte.online = false
		log("ok", "Armando relay em " .. urlBase())
		armar()
		atualizarStatus()
	end)

	UI.btnTestar.MouseButton1Click:Connect(function()
		if urlBase() == "" then
			log("aviso", "URL vazia. Modo manual ativo.")
			return
		end
		task.spawn(function()
			local res, err = httpRequest({ Url = urlBase() .. "/health", Method = "GET" })
			if not res then
				log("erro", "/health falhou: " .. tostring(err))
			else
				log("ok", "/health -> HTTP " .. tostring(res.StatusCode))
			end
		end)
	end)

	UI.btnExec.MouseButton1Click:Connect(function()
		executarManual(UI.comando.Text)
	end)

	UI.btnCopiar.MouseButton1Click:Connect(function()
		if ULTIMO_RESULTADO == "" then
			log("aviso", "Nada para copiar ainda.")
			return
		end
		local ok, via = copiar(ULTIMO_RESULTADO)
		log(ok and "ok" or "erro", ok and ("Resultado copiado via " .. via) or ("Falha ao copiar: " .. via))
	end)

	UI.btnLog.MouseButton1Click:Connect(function()
		local ok, via = copiar(logTexto())
		log(ok and "ok" or "erro", ok and ("Log copiado via " .. via) or ("Falha ao copiar log: " .. via))
	end)

	logHooks = { empurrarLog }

	-- repovoar log existente
	for i = #LOG, 1, -1 do
		empurrarLog(LOG[i].texto, LOG[i].tipo)
	end

	atualizarStatus()
end

--=====================================================================================
-- 11) EXECUCAO MANUAL
--=====================================================================================

local function mostrarResultado(res)
	local texto = jenc(res)
	ULTIMO_RESULTADO = texto

	local resumo = texto
	if #resumo > 220 then resumo = string.sub(resumo, 1, 220) .. "..." end
	if UI.resultado then
		UI.resultado.Text = "resultado: " .. resumo
		UI.resultado.TextColor3 = (res.ok == false) and COR.vermelho or COR.verde
	end

	if CFG.autoCopia then
		local ok, via = copiar(texto)
		if ok then
			log("ok", "Resultado copiado para " .. via .. " - cole no chat da IA.")
		else
			log("erro", "Nao consegui copiar: " .. tostring(via))
		end
	end
end

executarManual = function(textoBruto)
	local texto = tostring(textoBruto or "")
	texto = string.gsub(texto, "^%s+", "")
	texto = string.gsub(texto, "%s+$", "")
	if texto == "" then
		log("aviso", "Campo vazio. Cole um comando JSON ou codigo Luau.")
		return
	end

	local cmd = jdec(texto)
	if cmd and (cmd.tool or cmd.name) then
		log("ok", "Comando recebido: " .. tostring(cmd.tool or cmd.name))
		mostrarResultado(despachar(cmd))
		return
	end

	log("ok", "Rodando como codigo Luau (" .. #texto .. " bytes)")
	mostrarResultado(Tools.exec({ code = texto }))
end

--=====================================================================================
-- 12) LOOP DA PONTE
--=====================================================================================

local function loopPonte()
	while Ponte.armado do
		local dados, err = pontePost("/poll", { after = Ponte.ultimoId })
		if dados then
			Ponte.falhas = 0
			if not Ponte.online then
				Ponte.online = true
				log("ok", "LINK ONLINE: ponte respondendo.")
				atualizarStatus()
			end
			local cmds = dados.commands
			if type(cmds) == "table" then
				for _, cmd in ipairs(cmds) do
					if type(cmd) == "table" then
						local id = tonumber(cmd.id) or 0
						if id > Ponte.ultimoId then Ponte.ultimoId = id end
						local res = despachar(cmd)
						pontePost("/result", { id = id, ok = res.ok ~= false, result = res })
					end
				end
			end
		else
			Ponte.falhas = Ponte.falhas + 1
			if Ponte.falhas == 1 then
				Ponte.online = false
				log("erro", "Ponte nao respondeu (" .. tostring(err) .. "). Vou tentar de novo com intervalo maior.")
				atualizarStatus()
			elseif Ponte.falhas == 4 then
				log("aviso", "Nada em " .. urlBase() .. ". Se esse endereco nao existe no aparelho, use o MODO MANUAL: cole o comando e toque em EXECUTAR.")
			end
			task.wait(math.min(3 * Ponte.falhas, 15))
		end
		task.wait(tonumber(CFG.intervalo) or 2)
	end
end

local function armar()
	if Ponte.thread then return end
	Ponte.armado = true
	Ponte.thread = task.spawn(function()
		local ok, err = pcall(loopPonte)
		if not ok then
			log("erro", "Loop da ponte caiu: " .. tostring(err))
		end
		Ponte.thread = nil
		Ponte.armado = false
	end)
end

--=====================================================================================
-- 13) TRAVA DE TELA (watchdog)
--=====================================================================================

task.spawn(function()
	while true do
		task.wait(0.4)
		local gui = UI.gui
		if gui and not estado.destruido then
			if CFG.travado then
				pcall(function()
					if gui.Parent == nil then
						gui.Parent = raizHui()
					end
					gui.DisplayOrder = 2147483647
					gui.Enabled = true
				end)
			end
		elseif estado.destruido then
			estado.destruido = false
			log("aviso", "Painel tinha sido removido. Recriando...")
			pcall(construir)
		end
	end
end)

--=====================================================================================
-- 14) START
--=====================================================================================

local okBuild, errBuild = pcall(construir)
if not okBuild then
	warn("[PAINEL MCP] falha ao montar interface: " .. tostring(errBuild))
end

log("ok", "Painel MCP v3.0 carregado.")
log("aviso", "Modo padrao: MANUAL. Cole o comando da IA e toque em EXECUTAR - o resultado sai copiado.")
if not HTTP_FN then
	log("aviso", "Executor sem funcao HTTP: relay desativado, mas o modo MANUAL funciona normal.")
end

if CFG.autoArmar and urlBase() ~= "" and HTTP_FN then
	armar()
end

-- fecha o script com sucesso
return "MCP_OK"
