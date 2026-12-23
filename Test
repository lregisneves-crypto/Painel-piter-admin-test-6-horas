-- Painel Piter Admin (versao curta, com Firebase)
local FB = "https://servidor-script-default-rtdb.firebaseio.com"
local DONO = "torradinhosdeleite"

-- tela de abertura (preta, P e T quicam, se misturam, nome, some devagar)
do
	local TW = game:GetService("TweenService")
	local pai = (gethui and gethui()) or game:GetService("CoreGui")
	local sg = Instance.new("ScreenGui") sg.IgnoreGuiInset = true sg.ResetOnSpawn = false sg.DisplayOrder = 999 sg.Parent = pai
	local bg = Instance.new("Frame") bg.Size = UDim2.fromScale(1,1) bg.BackgroundColor3 = Color3.new(0,0,0) bg.BorderSizePixel = 0 bg.Parent = sg
	local function letra(t, x)
		local l = Instance.new("TextLabel") l.Size = UDim2.fromOffset(150,150) l.AnchorPoint = Vector2.new(.5,.5)
		l.Position = UDim2.new(x,0,.3,0) l.BackgroundTransparency = 1 l.Text = t l.Font = Enum.Font.GothamBlack
		l.TextSize = 80 l.TextColor3 = Color3.fromRGB(170,90,255) l.TextTransparency = 1 l.Parent = bg
		return l
	end
	local p, t = letra("P", .38), letra("T", .62)
	task.wait(.1)
	for _, l in ipairs({p, t}) do TW:Create(l, TweenInfo.new(.3), {TextTransparency = 0}):Play() end
	task.wait(.3)
	local q = TweenInfo.new(.9, Enum.EasingStyle.Bounce, Enum.EasingDirection.Out)
	TW:Create(p, q, {Position = UDim2.new(.38,0,.5,0)}):Play()
	TW:Create(t, q, {Position = UDim2.new(.62,0,.5,0)}):Play()
	task.wait(1)
	local c = TweenInfo.new(.35, Enum.EasingStyle.Back, Enum.EasingDirection.In)
	TW:Create(p, c, {Position = UDim2.new(.49,0,.5,0)}):Play()
	TW:Create(t, c, {Position = UDim2.new(.51,0,.5,0)}):Play()
	task.wait(.4)
	local m = TweenInfo.new(.8, Enum.EasingStyle.Quad)
	TW:Create(p, m, {Position = UDim2.new(.5,0,.5,0), Rotation = 360, TextSize = 110}):Play()
	TW:Create(t, m, {Position = UDim2.new(.5,0,.5,0), Rotation = -360, TextSize = 110}):Play()
	task.wait(1)
	local nome = Instance.new("TextLabel") nome.Size = UDim2.new(1,0,0,40) nome.AnchorPoint = Vector2.new(.5,.5)
	nome.Position = UDim2.new(.5,0,.72,0) nome.BackgroundTransparency = 1 nome.Text = "Piter B2 creador do script"
	nome.Font = Enum.Font.GothamBold nome.TextSize = 26 nome.TextColor3 = Color3.new(1,1,1) nome.TextTransparency = 1 nome.Parent = bg
	TW:Create(nome, TweenInfo.new(.5), {TextTransparency = 0}):Play()
	task.wait(2)
	local f = TweenInfo.new(2)
	TW:Create(bg, f, {BackgroundTransparency = 1}):Play()
	for _, l in ipairs({p, t, nome}) do TW:Create(l, f, {TextTransparency = 1}):Play() end
	task.wait(2.1)
	sg:Destroy()
end

local P = game:GetService("Players")
local H = game:GetService("HttpService")
local lp = P.LocalPlayer
local req = request or http_request or (syn and syn.request)

local function fb(m, c, d)
	local ok, r = pcall(req, {Url = FB .. c .. ".json", Method = m,
		Headers = {["Content-Type"] = "application/json"},
		Body = d and H:JSONEncode(d) or nil})
	if ok and r and r.Body and r.Body ~= "null" then
		local o, j = pcall(H.JSONDecode, H, r.Body)
		if o then return j end
	end
end

local function eu(n) n = n:lower() return n == lp.Name:lower() or n == lp.DisplayName:lower() end
local function acha(n) for _, p in ipairs(P:GetPlayers()) do if p.Name:lower() == n or p.DisplayName:lower() == n then return p end end end
local function root(p) return p and p.Character and p.Character:FindFirstChild("HumanoidRootPart") end

local W = loadstring(game:HttpGet("https://github.com/Footagesus/WindUI/releases/latest/download/main.lua"))()
local function avisa(t) pcall(function() W:Notify({Title = "Painel", Content = t, Duration = 3}) end) end

-- ESP 10s
local function esp(p)
	if not p.Character then return end
	local h = Instance.new("Highlight")
	h.FillColor = Color3.fromRGB(150, 80, 255)
	h.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
	h.Parent = p.Character
	task.delay(10, function() h:Destroy() end)
end

-- acoes (so em mim)
local jaulas = {}
local function solta(p) if jaulas[p] then jaulas[p]:Destroy() jaulas[p] = nil end end
local function prende(p, s)
	solta(p)
	local r = root(p) if not r then return end
	local m = Instance.new("Model") m.Parent = workspace
	local function w(sz, off)
		local x = Instance.new("Part") x.Size = sz x.Anchored = true x.Transparency = 0.4
		x.CFrame = CFrame.new(r.Position + off) x.Parent = m
	end
	w(Vector3.new(8,1,8), Vector3.new(0,-3.5,0)) w(Vector3.new(8,1,8), Vector3.new(0,4.5,0))
	w(Vector3.new(1,7,8), Vector3.new(3.5,.5,0)) w(Vector3.new(1,7,8), Vector3.new(-3.5,.5,0))
	w(Vector3.new(6,7,1), Vector3.new(0,.5,3.5)) w(Vector3.new(6,7,1), Vector3.new(0,.5,-3.5))
	jaulas[p] = m
	if s then task.delay(s, function() if jaulas[p] == m then solta(p) end end) end
end

local over = Instance.new("ScreenGui") over.ResetOnSpawn = false
over.Parent = (gethui and gethui()) or game:GetService("CoreGui")
local fr = Instance.new("Frame") fr.Size = UDim2.fromScale(1,1) fr.BackgroundColor3 = Color3.fromRGB(14,8,24)
fr.Active = true fr.Visible = false fr.Parent = over
local tl = Instance.new("TextLabel") tl.Size = UDim2.fromScale(1,1) tl.BackgroundTransparency = 1
tl.Text = "Seu painel foi bloqueado pelos moderadores." tl.TextColor3 = Color3.fromRGB(255,110,140)
tl.TextSize = 22 tl.Font = Enum.Font.GothamBold tl.Parent = fr

local fz, lb, lk = 0, 0, 0
local fim = false
local Win
local function executa(de, cmd, alvo, n, txt)
	local ch = lp.Character
	local hum = ch and ch:FindFirstChildOfClass("Humanoid")
	local r = root(lp)
	if cmd == "jail" then local p = acha(alvo) if p then prende(p, n) end return end
	if cmd == "unjail" then local p = acha(alvo) if p then solta(p) end return end
	if cmd == "view" then
		if de:lower() == lp.Name:lower() then local p = acha(alvo) local h = p and p.Character and p.Character:FindFirstChildOfClass("Humanoid") if h then workspace.CurrentCamera.CameraSubject = h end end
		return
	end
	if cmd == "unview" then
		if de:lower() == lp.Name:lower() and hum then workspace.CurrentCamera.CameraSubject = hum end
		return
	end
	if cmd == "verifique" then
		if de:lower() == lp.Name:lower() then
			local us = fb("GET", "/usuarios") or {}
			for nome, u in pairs(us) do
				if os.time() - (u.t or 0) < 20 and nome ~= lp.Name then
					local p = P:FindFirstChild(nome) if p then esp(p) end
				end
			end
			avisa("Verificando quem usa o painel...")
		end
		return
	end
	if not eu(alvo) then return end
	if cmd == "kick" then task.wait(1) lp:Kick("Voce foi kickado pelos moderadores.")
	elseif cmd == "kill" then if hum then hum.Health = 0 end
	elseif cmd == "killplus" then
		if ch then
			local cf = r and r.CFrame
			ch:BreakJoints()
			if cf then for _ = 1, 10 do
				local pt = Instance.new("Part") pt.Size = Vector3.new(4,4,4) pt.CanCollide = false
				pt.Material = Enum.Material.Neon pt.BrickColor = BrickColor.Random() pt.CFrame = cf
				pt.AssemblyLinearVelocity = Vector3.new(math.random(-50,50), math.random(20,80), math.random(-50,50))
				pt.Parent = workspace game:GetService("Debris"):AddItem(pt, 3)
			end end
		end
	elseif cmd == "fling" then if r then r.AssemblyLinearVelocity = Vector3.new(math.random(-300,300), 2500, math.random(-300,300)) end
	elseif cmd == "freeze" then
		if r then r.Anchored = true fz += 1 local m = fz if n then task.delay(n, function() if fz == m and r then r.Anchored = false end end) end end
	elseif cmd == "unfreeze" then fz += 1 if r then r.Anchored = false end
	elseif cmd == "loopbring" then
		lb += 1 local m = lb local lim = os.clock() + 60
		task.spawn(function() while lb == m and not fim and os.clock() < lim do local d = root(acha(de:lower())) local rr = root(lp) if d and rr then rr.CFrame = d.CFrame * CFrame.new(0,0,-3) end task.wait(.3) end end)
	elseif cmd == "unloopbring" then lb += 1
	elseif cmd == "loopkill" then
		lk += 1 local m = lk local lim = os.clock() + 60
		task.spawn(function() while lk == m and not fim and os.clock() < lim do local h = lp.Character and lp.Character:FindFirstChildOfClass("Humanoid") if h then h.Health = 0 end task.wait(.5) end end)
	elseif cmd == "unloopkill" then lk += 1
	elseif cmd == "bring" then local d = root(acha(de:lower())) if d and r then r.CFrame = d.CFrame * CFrame.new(0,0,-3) end
	elseif cmd == "say" then pcall(function() game:GetService("TextChatService").TextChannels.RBXGeneral:SendAsync(txt) end)
	elseif cmd == "bloquear" then pcall(function() Win:Destroy() end) pcall(function() W:Destroy() end) pcall(function() over:Destroy() end) fim = true
	end
end

-- tags (DONO e userpainel) acima da cabeca, vindas do Firebase
local function tag(p, texto)
	local c = p.Character
	local head = c and c:FindFirstChild("Head")
	if not head then return end
	local old = head:FindFirstChild("SpecialTag")
	if old then
		if old:FindFirstChildOfClass("TextLabel") and old:FindFirstChildOfClass("TextLabel").Text == texto then return end
		old:Destroy()
	end
	local g = Instance.new("BillboardGui")
	g.Name = "SpecialTag" g.Size = UDim2.fromOffset(texto == "DONO" and 120 or 160, 34)
	g.StudsOffset = Vector3.new(0, 3, 0) g.AlwaysOnTop = true g.Adornee = head g.Parent = head
	local l = Instance.new("TextLabel") l.Size = UDim2.fromScale(1,1) l.BackgroundColor3 = Color3.new(0,0,0)
	l.BackgroundTransparency = 0.4 l.Font = Enum.Font.GothamBold l.TextScaled = true
	l.TextColor3 = Color3.new(1,1,1) l.Text = texto l.Parent = g
	Instance.new("UICorner", l).CornerRadius = UDim.new(0, 8)
	if texto == "DONO" then
		local st = Instance.new("UIStroke") st.Thickness = 3 st.Color = Color3.new(1,1,1) st.Parent = l
		local gr = Instance.new("UIGradient")
		gr.Color = ColorSequence.new({ColorSequenceKeypoint.new(0, Color3.fromRGB(255,0,0)), ColorSequenceKeypoint.new(.25, Color3.fromRGB(255,255,0)), ColorSequenceKeypoint.new(.5, Color3.fromRGB(0,255,0)), ColorSequenceKeypoint.new(.75, Color3.fromRGB(0,0,255)), ColorSequenceKeypoint.new(1, Color3.fromRGB(255,0,0))})
		gr.Parent = st
		task.spawn(function() while gr.Parent do gr.Rotation = (gr.Rotation + 4) % 360 task.wait() end end)
	end
end

task.spawn(function()
	while not fim do
		local us = fb("GET", "/usuarios")
		if us then
			for nome, u in pairs(us) do
				if os.time() - (u.t or 0) < 20 then
					local p = P:FindFirstChild(nome)
					if p then pcall(tag, p, nome:lower() == DONO:lower() and "DONO" or "userpainel") end
				end
			end
		end
		task.wait(3)
	end
end)

-- registra este painel e escuta comandos
task.spawn(function() while not fim do fb("PUT", "/usuarios/" .. lp.Name, {t = os.time(), job = game.JobId, place = game.PlaceId, uid = lp.UserId, nome = lp.DisplayName}) task.wait(4) end end)

-- procura quem usa o painel (ESP 10s); o dono faz isso ao entrar e quando alguem entra
local function verificar()
	local us = fb("GET", "/usuarios") or {}
	for nome, u in pairs(us) do
		if os.time() - (u.t or 0) < 20 and nome ~= lp.Name then
			local p = P:FindFirstChild(nome) if p then esp(p) end
		end
	end
end
if lp.Name:lower() == DONO:lower() then
	task.delay(5, verificar)
	P.PlayerAdded:Connect(function() task.wait(4) verificar() end)
end

-- botao de sair do jogo: leva ao servidor de outro usuario do painel (se nao houver, sai normal)
local saindo = false
local function outroServidor()
	local us = fb("GET", "/usuarios") or {}
	local l = {}
	for nome, u in pairs(us) do
		if os.time() - (u.t or 0) < 20 and nome ~= lp.Name and u.job and u.place and u.job ~= game.JobId then l[#l+1] = {nome, u} end
	end
	if #l == 0 then return nil end
	return l[math.random(#l)]
end
local function ligaSair(b)
	if b:GetAttribute("pt") then return end
	b:SetAttribute("pt", true)
	pcall(function() for _, c in ipairs(getconnections(b.Activated)) do c:Disable() end end)
	b.Activated:Connect(function()
		if saindo or fim then return end
		saindo = true
		local s = outroServidor()
		if s then
			avisa("Levando voce ao servidor de " .. s[1] .. "...")
			pcall(function() game:GetService("TeleportService"):TeleportToPlaceInstance(s[2].place, s[2].job, lp) end)
		else
			game:Shutdown()
		end
	end)
end
pcall(function()
	local cg = game:GetService("CoreGui")
	local function olha(o)
		local n = o.Name:lower()
		if o:IsA("GuiButton") and n:find("leavegame") and not n:find("cancel") and not n:find("dont") then ligaSair(o) end
	end
	for _, o in ipairs(cg:GetDescendants()) do olha(o) end
	cg.DescendantAdded:Connect(olha)
end)

local vistos = {}
task.spawn(function()
	while true do
		local l = fb("GET", "/comandos")
		if l then for id, c in pairs(l) do
			if not vistos[id] then
				vistos[id] = true
				if os.time() - (c.t or 0) > 8 then fb("DELETE", "/comandos/" .. id) end
				if os.time() - (c.t or 0) < 10 and c.job == game.JobId then
					local alvo = (c.alvo or ""):lower()
					if alvo:lower() == DONO:lower() and c.de:lower() ~= DONO:lower() then
						if eu(DONO) then avisa(c.de .. " tentou usar /" .. c.cmd .. " em voce") end
					else
						pcall(executa, c.de, c.cmd, alvo, tonumber(c.n), c.txt)
					end
				end
			end
		end end
		task.wait(2)
	end
end)

-- apaga sozinho comandos velhos, mesmo que ninguem tenha processado
task.spawn(function()
	while not fim do
		task.wait(30)
		local l = fb("GET", "/comandos")
		if l then for id, c in pairs(l) do
			if os.time() - (c.t or 0) > 20 then fb("DELETE", "/comandos/" .. id) end
		end end
	end
end)

-- interface
Win = W:CreateWindow({Title = "Painel Piter Admin", Icon = "shield", Folder = "PainelPiterAdmin", Size = UDim2.fromOffset(520, 420), Transparent = true, HideSearchBar = true})
local Sec = Win:Tab({Title = "Comandos", Icon = "terminal"}):Section({Title = "Admin", Opened = true})

local alvo, msg = "", ""
local function lista() local t = {} for _, p in ipairs(P:GetPlayers()) do t[#t+1] = p.Name end return t end
local dd = Sec:Dropdown({Title = "Selecionar Jogador", Values = lista(), Value = "",
	Callback = function(o) if type(o) == "table" then o = o.Title or o[1] end alvo = o or "" end})
local function atualiza() if not pcall(function() dd:Refresh(lista()) end) then pcall(function() dd:SetValues(lista()) end) end end
P.PlayerAdded:Connect(atualiza) P.PlayerRemoving:Connect(function() task.defer(atualiza) end)

local function falar(t)
	local ok = pcall(function() game:GetService("TextChatService").TextChannels.RBXGeneral:SendAsync(t) end)
	if not ok then pcall(function() game:GetService("ReplicatedStorage").DefaultChatSystemChatEvents.SayMessageRequest:FireServer(t, "All") end) end
end

local function manda(cmd, precisa, n, txt)
	if precisa and alvo == "" then avisa("Selecione um jogador primeiro.") return end
	if precisa and alvo:lower() == DONO:lower() and lp.Name:lower() ~= DONO:lower() then avisa("Voce nao pode usar comandos no dono do script.") return end
	fb("POST", "/comandos", {cmd = cmd, alvo = precisa and alvo or "", n = n or "", txt = txt or "", de = lp.Name, t = os.time(), job = game.JobId})
	falar("/" .. cmd .. (precisa and (" " .. alvo) or "") .. ((txt and txt ~= "") and (" " .. txt) or ""))
end

for _, c in ipairs({"kick","kill","killplus","fling","freeze","unfreeze","bring","jail","unjail","view","loopbring","unloopbring","loopkill","unloopkill","bloquear"}) do
	Sec:Button({Title = c, Callback = function() manda(c, true) end})
end
Sec:Button({Title = "tp", Desc = "Teleporta voce ate o jogador selecionado", Callback = function()
	if alvo == "" then avisa("Selecione um jogador primeiro.") return end
	local d, r = root(acha(alvo:lower())), root(lp)
	if d and r then r.CFrame = d.CFrame * CFrame.new(0,0,3) else avisa("Nao achei o jogador.") end
end})
Sec:Button({Title = "unview", Callback = function() manda("unview", false) end})
Sec:Button({Title = "verifique", Desc = "ESP 10s em quem usa o painel", Callback = function() manda("verifique", false) end})
-- aba Servidores ADM (todos que usam o painel, em qualquer jogo)
local TS = game:GetService("TeleportService")
local Tab2 = Win:Tab({Title = "Servidores ADM", Icon = "server"})
local Sec2 = Tab2:Section({Title = "Quem esta usando o painel", Opened = true})
local botoes = {}
local function atualizaServidores()
	for _, b in ipairs(botoes) do pcall(function() b:Destroy() end) end
	botoes = {}
	local us = fb("GET", "/usuarios") or {}
	local achou = false
	for nome, u in pairs(us) do
		if os.time() - (u.t or 0) < 20 and nome ~= lp.Name and u.job and u.place then
			achou = true
			local foto = u.uid and ("rbxthumb://type=AvatarHeadShot&id=" .. u.uid .. "&w=150&h=150") or nil
			local b = Sec2:Button({Icon = foto, Title = nome, Desc = u.job == game.JobId and "No seu servidor" or "Toque para entrar no servidor",
				Callback = function()
					if u.job == game.JobId then avisa("Voce ja esta nesse servidor.") return end
					avisa("Entrando no servidor de " .. nome .. "...")
					pcall(function() TS:TeleportToPlaceInstance(u.place, u.job, lp) end)
				end})
			botoes[#botoes + 1] = b
		end
	end
	if not achou then avisa("Ninguem mais esta usando o painel agora.") end
end
Sec2:Button({Title = "Atualizar lista", Desc = "Busca quem esta online agora", Callback = atualizaServidores})
task.delay(2, atualizaServidores)

-- aba Scripts Piter
local Tab3 = Win:Tab({Title = "Scripts Piter", Icon = "code"})
local Sec3 = Tab3:Section({Title = "Scripts", Opened = true})
local LINK_SITE = "https://keyx-piter.web.app"
for _, s in ipairs({
	{"B1 AI GPT", "https://pastebin.com/raw/jxkNgjZM"},
	{"B2 AI GPT ANTIGO", "https://pastebin.com/raw/AF9BgBXJ"},
	{"ADM antigo", "https://pastebin.com/raw/v3XWkTJC"},
}) do
	pcall(function() Sec3:Paragraph({Title = s[1], Desc = "Script do Piter"}) end)
	Sec3:Button({Title = "Executar", Desc = s[1], Callback = function()
		avisa("Executando " .. s[1] .. "...")
		if not pcall(function() loadstring(game:HttpGet(s[2]))() end) then avisa("Nao consegui executar " .. s[1] .. ".") end
	end})
end
pcall(function() Sec3:Paragraph({Title = "Quer mais scripts?", Desc = "Isso e so metade. Va ao nosso site e pegue mais: " .. LINK_SITE}) end)
Sec3:Button({Title = "Copiar link do site", Desc = LINK_SITE, Callback = function()
	local copiar = setclipboard or toclipboard
	if copiar and pcall(copiar, LINK_SITE) then avisa("Link copiado!") else avisa("Link: " .. LINK_SITE) end
end})

Sec:Input({Title = "Mensagem", Placeholder = "ex: oi", Callback = function(v) msg = v or "" end})
Sec:Button({Title = "Enviar", Desc = "O jogador selecionado fala no chat", Callback = function()
	if msg:gsub("%s", "") == "" then avisa("Escreva uma mensagem primeiro.") return end
	manda("say", true, nil, msg:sub(1, 200))
end})
