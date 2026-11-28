--[[
  🏗 BUILDER SL  —  Plugin de construção para Studio Lite (rodar no Delta)
  by Luiz

  • Explorer estilo Dex (árvore, busca, multi-seleção) leve e otimizado
  • Selecionar tocando nas peças do mapa (🎯)
  • Mover / Girar / Tamanho com botões que repetem ao segurar
  • Duplicar, duplicar colado, array, espelhar, alinhar, distribuir
  • Agrupar / Desagrupar / Copiar / Colar / Deletar
  • Cores, materiais, transparência, ancorar, colisão, travar
  • Propriedades editáveis (nome, posição, rotação, tamanho)
  • Desfazer / Refazer em tudo
  • Aba Mapa: contador + ancorar/desancorar tudo (sem congelar personagens)
]]

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local StarterGui = game:GetService("StarterGui")
local lp = Players.LocalPlayer
local ws = workspace
local function Cam() return ws.CurrentCamera end

---------------------------------------------------------------- GUI parent
local function guiParent()
	local ok, h = pcall(function() return gethui and gethui() end)
	if ok and h then return h end
	local ok2, cg = pcall(function() return game:GetService("CoreGui") end)
	if ok2 and cg then
		local t = Instance.new("Folder")
		local ok3 = pcall(function() t.Parent = cg end)
		t:Destroy()
		if ok3 then return cg end
	end
	return lp:WaitForChild("PlayerGui")
end
local PARENT = guiParent()
for _, p in ipairs({ PARENT, lp:FindFirstChild("PlayerGui") }) do
	local o = p and p:FindFirstChild("BuilderSL")
	if o then o:Destroy() end
end

---------------------------------------------------------------- tema / helpers
local C = {
	bg = Color3.fromRGB(22, 24, 30), panel = Color3.fromRGB(30, 33, 41), item = Color3.fromRGB(46, 50, 63),
	accent = Color3.fromRGB(0, 150, 255), text = Color3.fromRGB(236, 239, 246), dim = Color3.fromRGB(150, 158, 178),
	good = Color3.fromRGB(46, 170, 105), bad = Color3.fromRGB(200, 65, 65), sel = Color3.fromRGB(0, 105, 190),
}
local S = { camRel = true, group = false, oneSide = true, mirClone = true, pick = false, multi = false, model = false }
local B = {} -- caixas de texto numéricas
local function N(k, d) local b = B[k]; local n = b and tonumber(b.Text); return n or d end

local conns = {}
local function on(sig, fn) local c = sig:Connect(fn); conns[#conns + 1] = c; return c end

local function mk(class, props, parent)
	local o = Instance.new(class)
	for k, v in pairs(props or {}) do o[k] = v end
	if parent then o.Parent = parent end
	return o
end
local function corner(o, r) return mk("UICorner", { CornerRadius = UDim.new(0, r or 6) }, o) end
local function btn(parent, text, size, pos, cb, color)
	local b = mk("TextButton", {
		Text = text, Size = size, Position = pos, BackgroundColor3 = color or C.item, TextColor3 = C.text,
		Font = Enum.Font.GothamMedium, TextSize = 12, BorderSizePixel = 0, TextWrapped = true,
	}, parent)
	corner(b, 5)
	if cb then b.MouseButton1Click:Connect(cb) end
	return b
end
local function isPress(i)
	return i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch
end
local function holdBtn(parent, text, fn, color)
	local b = btn(parent, text, nil, nil, nil, color)
	local down, token = false, 0
	b.InputBegan:Connect(function(i)
		if isPress(i) then
			down = true; token += 1
			local my = token
			fn()
			task.delay(0.45, function()
				while down and token == my and b.Parent do
					fn()
					task.wait(0.07)
				end
			end)
		end
	end)
	b.InputEnded:Connect(function(i) if isPress(i) then down = false end end)
	on(UIS.InputEnded, function(i) if isPress(i) then down = false end end)
	return b
end
local function makeDrag(handle, onStart, onDelta)
	handle.InputBegan:Connect(function(i)
		if not isPress(i) then return end
		local s = i.Position
		local st = onStart()
		local c1, c2
		c1 = UIS.InputChanged:Connect(function(j)
			if j == i or j.UserInputType == Enum.UserInputType.MouseMovement then
				onDelta(st, j.Position.X - s.X, j.Position.Y - s.Y)
			end
		end)
		c2 = i.Changed:Connect(function()
			if i.UserInputState == Enum.UserInputState.End then c1:Disconnect(); c2:Disconnect() end
		end)
	end)
end

---------------------------------------------------------------- janela
local gui = mk("ScreenGui", { Name = "BuilderSL", ResetOnSpawn = false, IgnoreGuiInset = true, DisplayOrder = 999, ZIndexBehavior = Enum.ZIndexBehavior.Sibling }, PARENT)
local vp = Cam().ViewportSize
local W = math.clamp(vp.X - 20, 360, 640)
local H = math.clamp(vp.Y - 20, 230, 380)
local win = mk("Frame", { Name = "Win", Size = UDim2.fromOffset(W, H), Position = UDim2.fromOffset(10, 10), BackgroundColor3 = C.bg, BorderSizePixel = 0, Active = true, ClipsDescendants = true }, gui)
corner(win, 10)
mk("UIStroke", { Color = C.accent, Thickness = 1.2, Transparency = 0.4 }, win)

local title = mk("Frame", { Size = UDim2.new(1, 0, 0, 28), BackgroundColor3 = C.panel, BorderSizePixel = 0, Active = true }, win)
mk("TextLabel", { Size = UDim2.new(1, -90, 1, 0), Position = UDim2.fromOffset(10, 0), BackgroundTransparency = 1, Text = "🏗  Builder SL  •  Studio Lite  •  by Luiz", TextColor3 = C.text, Font = Enum.Font.GothamBold, TextSize = 13, TextXAlignment = Enum.TextXAlignment.Left }, title)
local bMin = btn(title, "—", UDim2.fromOffset(30, 22), UDim2.new(1, -68, 0, 3))
local bClose = btn(title, "✕", UDim2.fromOffset(30, 22), UDim2.new(1, -34, 0, 3), nil, C.bad)

local toolbar = mk("ScrollingFrame", { Position = UDim2.fromOffset(4, 30), Size = UDim2.new(1, -8, 0, 28), BackgroundTransparency = 1, ScrollBarThickness = 0, AutomaticCanvasSize = Enum.AutomaticSize.X, CanvasSize = UDim2.new(), ScrollingDirection = Enum.ScrollingDirection.X, BorderSizePixel = 0 }, win)
mk("UIListLayout", { FillDirection = Enum.FillDirection.Horizontal, Padding = UDim.new(0, 4), VerticalAlignment = Enum.VerticalAlignment.Center, SortOrder = Enum.SortOrder.LayoutOrder }, toolbar)

local body = mk("Frame", { Position = UDim2.fromOffset(0, 60), Size = UDim2.new(1, 0, 1, -60), BackgroundTransparency = 1 }, win)
local left = mk("Frame", { Position = UDim2.fromOffset(4, 0), Size = UDim2.new(0.4, -6, 1, -6), BackgroundColor3 = C.panel, BorderSizePixel = 0, ClipsDescendants = true }, body)
corner(left, 8)
local right = mk("Frame", { Position = UDim2.new(0.4, 2, 0, 0), Size = UDim2.new(0.6, -6, 1, -6), BackgroundColor3 = C.panel, BorderSizePixel = 0, ClipsDescendants = true }, body)
corner(right, 8)

local mini = btn(gui, "🏗", UDim2.fromOffset(42, 42), UDim2.fromOffset(10, math.floor(vp.Y * 0.4)), nil, C.accent)
mini.TextSize = 22; mini.Visible = false; corner(mini, 21)

local grip = btn(win, "◢", UDim2.fromOffset(22, 22), UDim2.new(1, -22, 1, -22), nil, C.panel)
grip.ZIndex = 5; grip.TextColor3 = C.dim

-- aviso rápido
local toastL = mk("TextLabel", { Size = UDim2.new(0, 0, 0, 22), AutomaticSize = Enum.AutomaticSize.X, Position = UDim2.new(0.5, 0, 1, -30), AnchorPoint = Vector2.new(0.5, 0), BackgroundColor3 = Color3.fromRGB(0, 0, 0), BackgroundTransparency = 0.15, TextColor3 = C.text, Font = Enum.Font.GothamMedium, TextSize = 12, Visible = false, ZIndex = 10, BorderSizePixel = 0 }, win)
corner(toastL, 11); mk("UIPadding", { PaddingLeft = UDim.new(0, 10), PaddingRight = UDim.new(0, 10) }, toastL)
local tk = 0
local function toast(msg)
	tk += 1
	local my = tk
	toastL.Text = msg; toastL.Visible = true
	task.delay(1.8, function() if tk == my then toastL.Visible = false end end)
end

-- arrastar / redimensionar / minimizar
makeDrag(title, function() return { win.Position.X.Offset, win.Position.Y.Offset } end, function(st, dx, dy)
	local v = Cam().ViewportSize
	win.Position = UDim2.fromOffset(math.clamp(st[1] + dx, -win.AbsoluteSize.X + 80, v.X - 60), math.clamp(st[2] + dy, 0, v.Y - 30))
end)
makeDrag(grip, function() return { win.AbsoluteSize.X, win.AbsoluteSize.Y } end, function(st, dx, dy)
	win.Size = UDim2.fromOffset(math.clamp(st[1] + dx, 340, 900), math.clamp(st[2] + dy, 220, 600))
end)
local moved = false
makeDrag(mini, function() moved = false; return { mini.Position.X.Offset, mini.Position.Y.Offset } end, function(st, dx, dy)
	if math.abs(dx) + math.abs(dy) > 8 then moved = true end
	mini.Position = UDim2.fromOffset(st[1] + dx, st[2] + dy)
end)
bMin.MouseButton1Click:Connect(function() win.Visible = false; mini.Visible = true end)
mini.MouseButton1Click:Connect(function() if not moved then win.Visible = true; mini.Visible = false end end)

---------------------------------------------------------------- desfazer / refazer
local refreshProps, build, render
local undoS, redoS = {}, {}
local function push(a)
	undoS[#undoS + 1] = a
	if #undoS > 200 then table.remove(undoS, 1) end
	redoS = {}
end
local function doUndo()
	local a = table.remove(undoS)
	if not a then return toast("Nada para desfazer") end
	a.undo(); redoS[#redoS + 1] = a; toast("↶ Desfeito")
end
local function doRedo()
	local a = table.remove(redoS)
	if not a then return toast("Nada para refazer") end
	a.redo(); undoS[#undoS + 1] = a; toast("↷ Refeito")
end

---------------------------------------------------------------- seleção
local sel, selSet, boxes = {}, {}, {}
local selEvent = Instance.new("BindableEvent")
local function blocked(i)
	return i == nil or i == ws or i == game or i.Parent == nil or i:IsA("Terrain") or i:IsA("Camera")
end
local function mark(i, state)
	if state then
		if boxes[i] or not i:IsA("PVInstance") then return end
		boxes[i] = mk("SelectionBox", { Adornee = i, Color3 = C.accent, LineThickness = 0.04, SurfaceColor3 = C.accent, SurfaceTransparency = 0.85 }, gui)
	elseif boxes[i] then
		boxes[i]:Destroy(); boxes[i] = nil
	end
end
local function clearSel(silent)
	for i in pairs(selSet) do mark(i, false) end
	sel, selSet = {}, {}
	if not silent then selEvent:Fire() end
end
local function addSel(i)
	if blocked(i) or selSet[i] then return end
	selSet[i] = true; sel[#sel + 1] = i; mark(i, true)
end
local function removeSel(i)
	if not selSet[i] then return end
	selSet[i] = nil
	for k, v in ipairs(sel) do if v == i then table.remove(sel, k) break end end
	mark(i, false)
end
local function setSel(list)
	clearSel(true)
	for _, i in ipairs(list) do addSel(i) end
	selEvent:Fire()
end
local function selectInst(i)
	if S.multi then
		if selSet[i] then removeSel(i) else addSel(i) end
		selEvent:Fire()
	else
		setSel({ i })
	end
end
local function prune()
	local changed = false
	for k = #sel, 1, -1 do
		local i = sel[k]
		if not i.Parent then table.remove(sel, k); selSet[i] = nil; mark(i, false); changed = true end
	end
	if changed then selEvent:Fire() end
end

-- alvos (Models/Parts de mais alto nível) e todas as peças
local function collectPV(i, out)
	if i:IsA("PVInstance") then out[#out + 1] = i
	else for _, c in ipairs(i:GetChildren()) do collectPV(c, out) end end
end
local function targets()
	local raw = {}
	for _, i in ipairs(sel) do if i.Parent then collectPV(i, raw) end end
	local set = {}
	for _, i in ipairs(raw) do set[i] = true end
	local out = {}
	for _, i in ipairs(raw) do
		local skip, p = false, i.Parent
		while p do
			if set[p] then skip = true break end
			p = p.Parent
		end
		if not skip then out[#out + 1] = i end
	end
	return out
end
local function partsOf(list)
	local set, out = {}, {}
	local function add(p) if not set[p] and not p:IsA("Terrain") then set[p] = true; out[#out + 1] = p end end
	for _, i in ipairs(list) do
		if i.Parent then
			if i:IsA("BasePart") then add(i) end
			for _, d in ipairs(i:GetDescendants()) do if d:IsA("BasePart") then add(d) end end
		end
	end
	return out
end
local function center(ts)
	local s = Vector3.zero
	for _, t in ipairs(ts) do s += t:GetPivot().Position end
	return s / #ts
end
local function bbox(t)
	if t:IsA("Model") then return t:GetBoundingBox() end
	return t.CFrame, t.Size
end
local function extent(ts, a)
	local mn, mx = math.huge, -math.huge
	for _, t in ipairs(ts) do
		local cf, s = bbox(t)
		local e = (math.abs(cf.RightVector:Dot(a)) * s.X + math.abs(cf.UpVector:Dot(a)) * s.Y + math.abs(cf.LookVector:Dot(a)) * s.Z) / 2
		local c = cf.Position:Dot(a)
		mn = math.min(mn, c - e); mx = math.max(mx, c + e)
	end
	return mn, mx
end
local function withAxis(v, axis, val)
	return Vector3.new(axis == "X" and val or v.X, axis == "Y" and val or v.Y, axis == "Z" and val or v.Z)
end

---------------------------------------------------------------- operações
local function transform(fn, ts)
	ts = ts or targets()
	if #ts == 0 then toast("Selecione algo primeiro") return end
	local before, after = {}, {}
	for _, t in ipairs(ts) do before[t] = t:GetPivot() end
	for _, t in ipairs(ts) do after[t] = fn(t, before[t]) or before[t] end
	local function put(m)
		for t, cf in pairs(m) do if t.Parent then t:PivotTo(cf) end end
		refreshProps()
	end
	put(after)
	push({ undo = function() put(before) end, redo = function() put(after) end })
end

local function setProp(prop, value)
	local ps = partsOf(sel)
	if #ps == 0 then toast("Selecione peças primeiro") return end
	local old, new = {}, {}
	for _, p in ipairs(ps) do
		old[p] = p[prop]
		if type(value) == "function" then new[p] = value(p) else new[p] = value end
	end
	local function apply(m) for p, v in pairs(m) do if p.Parent then pcall(function() p[prop] = v end) end end end
	apply(new)
	push({ undo = function() apply(old) end, redo = function() apply(new) end })
end

local DIRS = {
	Esq = Vector3.new(-1, 0, 0), Dir = Vector3.new(1, 0, 0), Baixo = Vector3.new(0, -1, 0),
	Cima = Vector3.new(0, 1, 0), Tras = Vector3.new(0, 0, 1), Frente = Vector3.new(0, 0, -1),
}
local function camAxes()
	local cf = Cam().CFrame
	local look = cf.LookVector
	if math.abs(look.X) + math.abs(look.Z) < 0.2 then look = cf.UpVector end
	local f
	if math.abs(look.X) > math.abs(look.Z) then f = Vector3.new(math.sign(look.X), 0, 0) else f = Vector3.new(0, 0, math.sign(look.Z)) end
	if f.Magnitude == 0 then f = Vector3.new(0, 0, -1) end
	return f:Cross(Vector3.yAxis), f
end
local function worldDir(v)
	if S.camRel then
		local r, f = camAxes()
		return r * v.X + Vector3.yAxis * v.Y + f * (-v.Z)
	end
	return v
end

local function doMove(name)
	local d = worldDir(DIRS[name]) * N("step", 1)
	transform(function(_, cf) return cf + d end)
end
local function doRot(axis, sign)
	local rot = CFrame.fromAxisAngle(axis, math.rad(N("angle", 15)) * sign)
	local ts = targets()
	local c = (S.group and #ts > 1) and center(ts) or nil
	transform(function(_, cf)
		if c then return CFrame.new(c) * rot * CFrame.new(-c) * cf end
		return CFrame.new(cf.Position) * rot * cf.Rotation
	end, ts)
end
local function snapGrid()
	local g = math.max(N("grid", 1), 0.01)
	transform(function(_, cf)
		local p = cf.Position
		return CFrame.new(math.round(p.X / g) * g, math.round(p.Y / g) * g, math.round(p.Z / g) * g) * cf.Rotation
	end)
end
local function snapRot()
	local q = math.rad(90)
	transform(function(_, cf)
		local rx, ry, rz = cf:ToEulerAnglesYXZ()
		return CFrame.new(cf.Position) * CFrame.fromEulerAnglesYXZ(math.round(rx / q) * q, math.round(ry / q) * q, math.round(rz / q) * q)
	end)
end
local function resetRot() transform(function(_, cf) return CFrame.new(cf.Position) end) end
local function dropGround()
	local ts = targets()
	local rp = RaycastParams.new()
	rp.FilterType = Enum.RaycastFilterType.Exclude
	local ex = { lp.Character }
	for _, t in ipairs(ts) do ex[#ex + 1] = t end
	rp.FilterDescendantsInstances = ex
	transform(function(t, cf)
		local bcf, s = bbox(t)
		local half = (math.abs(bcf.RightVector.Y) * s.X + math.abs(bcf.UpVector.Y) * s.Y + math.abs(bcf.LookVector.Y) * s.Z) / 2
		local hit = ws:Raycast(bcf.Position, Vector3.new(0, -3000, 0), rp)
		if not hit then return cf end
		return cf + Vector3.new(0, hit.Position.Y - (bcf.Position.Y - half), 0)
	end, ts)
end

-- tamanho
local function sizeAxis(ax, sign)
	local list = {}
	for _, i in ipairs(sel) do if i.Parent and i:IsA("BasePart") and not i:IsA("Terrain") then list[#list + 1] = i end end
	if #list == 0 then toast("Selecione peças (não modelos)") return end
	local d = N("sstep", 1) * sign
	local old, new = {}, {}
	for _, p in ipairs(list) do
		local s, cf = p.Size, p.CFrame
		local n = Vector3.new(
			math.clamp(s.X + (ax == "X" and d or 0), 0.05, 2048),
			math.clamp(s.Y + (ax == "Y" and d or 0), 0.05, 2048),
			math.clamp(s.Z + (ax == "Z" and d or 0), 0.05, 2048))
		local ncf = cf
		if S.oneSide then
			local ch = (n - s)[ax]
			local axisV = Vector3.new(ax == "X" and 1 or 0, ax == "Y" and 1 or 0, ax == "Z" and 1 or 0)
			ncf = cf * CFrame.new(axisV * (ch / 2))
		end
		old[p] = { s, cf }; new[p] = { n, ncf }
	end
	local function apply(m) for p, v in pairs(m) do if p.Parent then pcall(function() p.Size = v[1]; p.CFrame = v[2] end) end end refreshProps() end
	apply(new)
	push({ undo = function() apply(old) end, redo = function() apply(new) end })
end
local function scaleBy(f)
	local old, new = {}, {}
	for _, i in ipairs(sel) do
		if i.Parent then
			if i:IsA("Model") then
				old[i] = i:GetScale(); new[i] = math.clamp(old[i] * f, 0.01, 200)
			elseif i:IsA("BasePart") and not i:IsA("Terrain") then
				local s = i.Size
				old[i] = s
				new[i] = Vector3.new(math.clamp(s.X * f, 0.05, 2048), math.clamp(s.Y * f, 0.05, 2048), math.clamp(s.Z * f, 0.05, 2048))
			end
		end
	end
	if next(new) == nil then toast("Selecione peças ou modelos") return end
	local function apply(m)
		for i, v in pairs(m) do
			if i.Parent then pcall(function() if i:IsA("Model") then i:ScaleTo(v) else i.Size = v end end) end
		end
		refreshProps()
	end
	apply(new)
	push({ undo = function() apply(old) end, redo = function() apply(new) end })
end

-- duplicar / array
local function dupWith(n, off)
	local ts = targets()
	if #ts == 0 then toast("Selecione algo primeiro") return end
	n = math.clamp(math.floor(n), 1, 200)
	if n * #ts > 1500 then toast("Muitas cópias (máx. 1500)") return end
	local created, par, last = {}, {}, {}
	for k = 1, n do
		for _, t in ipairs(ts) do
			local c = t:Clone()
			if c then
				c:PivotTo(t:GetPivot() + off * k)
				c.Parent = t.Parent
				par[c] = t.Parent
				created[#created + 1] = c
				if k == n then last[#last + 1] = c end
			end
		end
	end
	push({
		undo = function() for _, c in ipairs(created) do c.Parent = nil end end,
		redo = function() for _, c in ipairs(created) do c.Parent = par[c] end end,
	})
	setSel(last)
	toast("⧉ " .. #created .. " cópia(s)")
end
local function dupOffset() dupWith(N("arrN", 1), Vector3.new(N("arrX", 4), N("arrY", 0), N("arrZ", 0))) end
local function dupAdjacent(name)
	local ts = targets()
	if #ts == 0 then toast("Selecione algo primeiro") return end
	local a = worldDir(DIRS[name])
	local mn, mx = extent(ts, a)
	dupWith(N("arrN", 1), a * (mx - mn))
end

-- espelhar
local function mirCF(cf, axis, c)
	local x, y, z, r00, r01, r02, r10, r11, r12, r20, r21, r22 = cf:GetComponents()
	local p = { x, y, z }
	local idx = ({ X = 1, Y = 2, Z = 3 })[axis]
	p[idx] = 2 * c - p[idx]
	local R = { { r00, r01, r02 }, { r10, r11, r12 }, { r20, r21, r22 } }
	local sg = { 1, 1, 1 }; sg[idx] = -1
	for i = 1, 3 do for j = 1, 3 do R[i][j] = R[i][j] * sg[i] * sg[j] end end
	return CFrame.new(p[1], p[2], p[3], R[1][1], R[1][2], R[1][3], R[2][1], R[2][2], R[2][3], R[3][1], R[3][2], R[3][3])
end
local function mirror(axis)
	local ts = targets()
	if #ts == 0 then toast("Selecione algo primeiro") return end
	local c = center(ts)[axis]
	if S.mirClone then
		local created, par = {}, {}
		for _, t in ipairs(ts) do
			local cl = t:Clone()
			if cl then
				cl.Parent = t.Parent
				par[cl] = t.Parent
				created[#created + 1] = cl
				for _, p in ipairs(partsOf({ cl })) do p.CFrame = mirCF(p.CFrame, axis, c) end
			end
		end
		push({
			undo = function() for _, x in ipairs(created) do x.Parent = nil end end,
			redo = function() for _, x in ipairs(created) do x.Parent = par[x] end end,
		})
		setSel(created)
		toast("🪞 Espelhado (cópia)")
	else
		local old, new = {}, {}
		for _, p in ipairs(partsOf(ts)) do old[p] = p.CFrame; new[p] = mirCF(p.CFrame, axis, c) end
		local function apply(m) for p, cf in pairs(m) do if p.Parent then p.CFrame = cf end end refreshProps() end
		apply(new)
		push({ undo = function() apply(old) end, redo = function() apply(new) end })
		toast("🪞 Espelhado")
	end
end

-- alinhar / distribuir
local function align(axis)
	local ts = targets()
	if #ts < 2 then toast("Selecione 2 ou mais (alinha pelo 1º)") return end
	local ref = ts[1]:GetPivot().Position[axis]
	transform(function(_, cf) local p = cf.Position; return cf + (withAxis(p, axis, ref) - p) end, ts)
end
local function distribute(axis)
	local ts = targets()
	if #ts < 3 then toast("Selecione 3 ou mais") return end
	table.sort(ts, function(a, b) return a:GetPivot().Position[axis] < b:GetPivot().Position[axis] end)
	local a, b = ts[1]:GetPivot().Position[axis], ts[#ts]:GetPivot().Position[axis]
	local idx = {}
	for i, t in ipairs(ts) do idx[t] = i end
	transform(function(t, cf)
		local val = a + (b - a) * (idx[t] - 1) / (#ts - 1)
		local p = cf.Position
		return cf + (withAxis(p, axis, val) - p)
	end, ts)
end

-- agrupar / desagrupar / deletar / copiar / colar
local function groupSel()
	local ts = targets()
	if #ts == 0 then toast("Selecione algo primeiro") return end
	local m = Instance.new("Model"); m.Name = "Grupo"
	local parents = {}
	for _, t in ipairs(ts) do parents[t] = t.Parent end
	local mp = ts[1].Parent
	m.Parent = mp
	for _, t in ipairs(ts) do t.Parent = m end
	push({
		undo = function() for _, t in ipairs(ts) do t.Parent = parents[t] end m.Parent = nil end,
		redo = function() m.Parent = mp; for _, t in ipairs(ts) do t.Parent = m end end,
	})
	setSel({ m })
	toast("📦 Agrupado")
end
local function ungroup()
	local ms = {}
	for _, i in ipairs(sel) do if i.Parent and i:IsA("Model") then ms[#ms + 1] = i end end
	if #ms == 0 then toast("Selecione um Model") return end
	local par, moved, kids = {}, {}, {}
	for _, m in ipairs(ms) do
		par[m] = m.Parent
		for _, c in ipairs(m:GetChildren()) do moved[#moved + 1] = { c, m }; kids[#kids + 1] = c end
	end
	local function go() for _, mv in ipairs(moved) do mv[1].Parent = par[mv[2]] end for _, m in ipairs(ms) do m.Parent = nil end end
	local function back() for _, m in ipairs(ms) do m.Parent = par[m] end for _, mv in ipairs(moved) do mv[1].Parent = mv[2] end end
	go()
	push({ undo = back, redo = go })
	setSel(kids)
	toast("Desagrupado")
end
local function deleteSel()
	local list, par = {}, {}
	for _, i in ipairs(sel) do if i.Parent then list[#list + 1] = i; par[i] = i.Parent end end
	if #list == 0 then toast("Nada selecionado") return end
	for _, i in ipairs(list) do i.Parent = nil end
	push({
		undo = function() for _, i in ipairs(list) do i.Parent = par[i] end end,
		redo = function() for _, i in ipairs(list) do i.Parent = nil end end,
	})
	clearSel()
	toast("🗑 " .. #list .. " deletado(s)")
end
local clip = {}
local function copySel()
	clip = {}
	for _, t in ipairs(targets()) do
		local c = t:Clone()
		if c then clip[#clip + 1] = { c, t:GetPivot(), t.Parent } end
	end
	toast("📋 " .. #clip .. " copiado(s)")
end
local function paste()
	if #clip == 0 then toast("Nada copiado") return end
	local cam = Cam()
	local v = cam.ViewportSize
	local ray = cam:ViewportPointToRay(v.X / 2, v.Y / 2)
	local rp = RaycastParams.new()
	rp.FilterType = Enum.RaycastFilterType.Exclude
	rp.FilterDescendantsInstances = { lp.Character }
	local hit = ws:Raycast(ray.Origin, ray.Direction * 500, rp)
	local pos = hit and hit.Position or (ray.Origin + ray.Direction * 20)
	local s = Vector3.zero
	for _, e in ipairs(clip) do s += e[2].Position end
	local c = s / #clip
	local created, par = {}, {}
	for _, e in ipairs(clip) do
		local n = e[1]:Clone()
		n:PivotTo(e[2] + (pos - c))
		local p = (e[3] and e[3].Parent) and e[3] or ws
		n.Parent = p
		par[n] = p
		created[#created + 1] = n
	end
	push({
		undo = function() for _, n in ipairs(created) do n.Parent = nil end end,
		redo = function() for _, n in ipairs(created) do n.Parent = par[n] end end,
	})
	setSel(created)
	toast("📌 Colado")
end

local function selectParent()
	local out = {}
	for _, i in ipairs(sel) do
		local p = i.Parent
		if p and p ~= ws and not blocked(p) then out[#out + 1] = p end
	end
	if #out == 0 then toast("Sem pai para selecionar") return end
	setSel(out)
end
local function teleportTo()
	local ts = targets()
	if #ts == 0 or not lp.Character then toast("Selecione algo primeiro") return end
	lp.Character:PivotTo(CFrame.new(center(ts) + Vector3.new(0, 12, 0)))
end

---------------------------------------------------------------- tocar no mapa para selecionar
local expanded, revealTarget = { [ws] = true }, nil
local tapStart
on(UIS.InputBegan, function(i, gp)
	if gp or not S.pick or not isPress(i) then return end
	tapStart = { pos = Vector2.new(i.Position.X, i.Position.Y), t = os.clock() }
end)
on(UIS.InputEnded, function(i)
	if not tapStart or not isPress(i) then return end
	local ts = tapStart
	tapStart = nil
	if not S.pick then return end
	local p = Vector2.new(i.Position.X, i.Position.Y)
	if (p - ts.pos).Magnitude > 14 or os.clock() - ts.t > 0.5 then return end
	local cam = Cam()
	local ray = cam:ScreenPointToRay(p.X, p.Y)
	local rp = RaycastParams.new()
	rp.FilterType = Enum.RaycastFilterType.Exclude
	rp.FilterDescendantsInstances = { lp.Character }
	local hit = ws:Raycast(ray.Origin, ray.Direction * 2000, rp)
	if not hit or not hit.Instance then return end
	local inst = hit.Instance
	if S.model then
		local top = nil
		local a = inst.Parent
		while a and a ~= ws do
			if a:IsA("Model") then top = a end
			if a:IsA("Folder") then break end
			a = a.Parent
		end
		inst = top or inst
	end
	if blocked(inst) then return end
	selectInst(inst)
	-- revela na árvore
	local a = inst.Parent
	while a and a ~= ws do expanded[a] = true; a = a.Parent end
	revealTarget = inst
	build()
end)

---------------------------------------------------------------- explorer (Dex)
local ROWH = 22
local flat, pool = {}, {}
local search = mk("TextBox", { Position = UDim2.fromOffset(4, 4), Size = UDim2.new(1, -8, 0, 24), BackgroundColor3 = C.item, PlaceholderText = "🔍 buscar no Workspace...", Text = "", TextColor3 = C.text, PlaceholderColor3 = C.dim, Font = Enum.Font.Gotham, TextSize = 12, ClearTextOnFocus = false, BorderSizePixel = 0, TextXAlignment = Enum.TextXAlignment.Left }, left)
corner(search, 5); mk("UIPadding", { PaddingLeft = UDim.new(0, 6) }, search)
local scroll = mk("ScrollingFrame", { Position = UDim2.fromOffset(0, 32), Size = UDim2.new(1, 0, 1, -32), BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 5, CanvasSize = UDim2.new(), ScrollingDirection = Enum.ScrollingDirection.XY, AutomaticCanvasSize = Enum.AutomaticSize.None }, left)
scroll.ScrollingDirection = Enum.ScrollingDirection.Y

local function icon(i)
	if i:IsA("Model") then return "📦" end
	if i:IsA("Folder") then return "📁" end
	if i:IsA("MeshPart") then return "🔷" end
	if i:IsA("BasePart") then return "🧱" end
	if i:IsA("LuaSourceContainer") then return "📜" end
	if i:IsA("Decal") then return "🖼" end
	if i:IsA("Light") then return "💡" end
	if i:IsA("Sound") then return "🔊" end
	return "▫"
end

local function newRow()
	local r = mk("Frame", { Size = UDim2.new(1, 0, 0, ROWH), BackgroundColor3 = C.sel, BackgroundTransparency = 1, BorderSizePixel = 0, Visible = false }, scroll)
	local arrow = mk("TextButton", { Size = UDim2.fromOffset(ROWH, ROWH), BackgroundTransparency = 1, TextColor3 = C.dim, Font = Enum.Font.GothamBold, TextSize = 11, Text = "" }, r)
	local name = mk("TextButton", { BackgroundTransparency = 1, TextColor3 = C.text, Font = Enum.Font.Gotham, TextSize = 12, Text = "", TextXAlignment = Enum.TextXAlignment.Left, TextTruncate = Enum.TextTruncate.AtEnd, AutoButtonColor = false }, r)
	local o = { frame = r, arrow = arrow, name = name, inst = nil }
	arrow.MouseButton1Click:Connect(function()
		local i = o.inst
		if i then expanded[i] = (not expanded[i]) or nil; build() end
	end)
	name.MouseButton1Click:Connect(function()
		local i = o.inst
		if i and i.Parent then selectInst(i) end
	end)
	return o
end

function render()
	local top = math.floor(scroll.CanvasPosition.Y / ROWH)
	local vis = math.ceil(math.max(scroll.AbsoluteSize.Y, 60) / ROWH) + 2
	while #pool < vis do pool[#pool + 1] = newRow() end
	local searching = search.Text ~= ""
	for k = 1, #pool do
		local o = pool[k]
		local e = flat[top + k]
		if k <= vis and e then
			local inst, depth = e[1], e[2]
			o.inst = inst
			o.frame.Visible = true
			o.frame.Position = UDim2.fromOffset(0, (top + k - 1) * ROWH)
			local ind = depth * 12
			o.arrow.Position = UDim2.fromOffset(ind, 0)
			o.name.Position = UDim2.fromOffset(ind + ROWH, 0)
			o.name.Size = UDim2.new(1, -(ind + ROWH), 1, 0)
			o.name.Text = icon(inst) .. " " .. inst.Name
			if not searching and #inst:GetChildren() > 0 then
				o.arrow.Text = expanded[inst] and "▼" or "▶"
			else
				o.arrow.Text = ""
			end
			o.frame.BackgroundTransparency = selSet[inst] and 0.1 or 1
		else
			o.frame.Visible = false
			o.inst = nil
		end
	end
end

function build()
	flat = {}
	local q = search.Text:lower()
	if q ~= "" then
		local n = 0
		for _, d in ipairs(ws:GetDescendants()) do
			if d.Name:lower():find(q, 1, true) then
				flat[#flat + 1] = { d, 0 }
				n += 1
				if n >= 400 then break end
			end
		end
	else
		local function walk(inst, depth)
			for _, c in ipairs(inst:GetChildren()) do
				flat[#flat + 1] = { c, depth }
				if expanded[c] then walk(c, depth + 1) end
			end
		end
		walk(ws, 0)
	end
	scroll.CanvasSize = UDim2.fromOffset(0, #flat * ROWH)
	if revealTarget then
		for idx, e in ipairs(flat) do
			if e[1] == revealTarget then
				scroll.CanvasPosition = Vector2.new(0, math.max(0, (idx - 3) * ROWH))
				break
			end
		end
		revealTarget = nil
	end
	render()
end

on(scroll:GetPropertyChangedSignal("CanvasPosition"), render)
on(scroll:GetPropertyChangedSignal("AbsoluteSize"), render)
local sTok = 0
on(search:GetPropertyChangedSignal("Text"), function()
	sTok += 1
	local my = sTok
	task.delay(0.35, function() if my == sTok then build() end end)
end)

---------------------------------------------------------------- abas (lado direito)
local tabBar = mk("ScrollingFrame", { Position = UDim2.fromOffset(4, 4), Size = UDim2.new(1, -8, 0, 26), BackgroundTransparency = 1, ScrollBarThickness = 0, AutomaticCanvasSize = Enum.AutomaticSize.X, CanvasSize = UDim2.new(), ScrollingDirection = Enum.ScrollingDirection.X, BorderSizePixel = 0 }, right)
mk("UIListLayout", { FillDirection = Enum.FillDirection.Horizontal, Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.LayoutOrder }, tabBar)
local content = mk("Frame", { Position = UDim2.fromOffset(4, 34), Size = UDim2.new(1, -8, 1, -38), BackgroundTransparency = 1 }, right)
local pages, tabBtns = {}, {}
local function showTab(name)
	for n, p in pairs(pages) do p.Visible = (n == name) end
	for n, b in pairs(tabBtns) do b.BackgroundColor3 = (n == name) and C.accent or C.item end
end
local order = 0
local function newTab(name, label)
	order += 1
	local b = btn(tabBar, label, UDim2.fromOffset(72, 24), nil, function() showTab(name) end)
	b.LayoutOrder = order
	tabBtns[name] = b
	local p = mk("ScrollingFrame", { Size = UDim2.new(1, 0, 1, 0), BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 4, AutomaticCanvasSize = Enum.AutomaticSize.Y, CanvasSize = UDim2.new(), ScrollingDirection = Enum.ScrollingDirection.Y, Visible = false }, content)
	mk("UIListLayout", { Padding = UDim.new(0, 6), SortOrder = Enum.SortOrder.LayoutOrder }, p)
	pages[name] = p
	return p
end
local function section(page, text)
	return mk("TextLabel", { Size = UDim2.new(1, -6, 0, 16), BackgroundTransparency = 1, Text = text, TextColor3 = C.accent, Font = Enum.Font.GothamBold, TextSize = 12, TextXAlignment = Enum.TextXAlignment.Left }, page)
end
local function grid(parent, cols, h)
	local g = mk("Frame", { Size = UDim2.new(1, -6, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1 }, parent)
	mk("UIGridLayout", { CellSize = UDim2.new(1 / cols, -4, 0, h or 30), CellPadding = UDim2.fromOffset(4, 4), SortOrder = Enum.SortOrder.LayoutOrder }, g)
	return g
end
local function add(g, text, fn, color, hold)
	local b
	if hold then b = holdBtn(g, text, fn, color) else b = btn(g, text, nil, nil, fn, color) end
	b.LayoutOrder = #g:GetChildren()
	return b
end
local function fields(page, cols, defs)
	local g = mk("Frame", { Size = UDim2.new(1, -6, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1 }, page)
	mk("UIGridLayout", { CellSize = UDim2.new(1 / cols, -4, 0, 42), CellPadding = UDim2.fromOffset(4, 4), SortOrder = Enum.SortOrder.LayoutOrder }, g)
	for i, d in ipairs(defs) do
		local cell = mk("Frame", { BackgroundTransparency = 1, LayoutOrder = i }, g)
		mk("TextLabel", { Text = d[2], Size = UDim2.new(1, 0, 0, 14), BackgroundTransparency = 1, TextColor3 = C.dim, Font = Enum.Font.Gotham, TextSize = 11, TextXAlignment = Enum.TextXAlignment.Left }, cell)
		local tb = mk("TextBox", { Text = tostring(d[3]), Size = UDim2.new(1, 0, 0, 24), Position = UDim2.fromOffset(0, 16), BackgroundColor3 = C.item, TextColor3 = C.text, Font = Enum.Font.Gotham, TextSize = 13, ClearTextOnFocus = false, BorderSizePixel = 0 }, cell)
		corner(tb, 5)
		B[d[1]] = tb
		if d[4] then tb.FocusLost:Connect(function() d[4](tb) end) end
	end
end
local function toggle(parent, text, key, size, cb)
	local b = btn(parent, text, size, nil, nil, S[key] and C.accent or C.item)
	b.MouseButton1Click:Connect(function()
		S[key] = not S[key]
		b.BackgroundColor3 = S[key] and C.accent or C.item
		if cb then cb(S[key]) end
	end)
	return b
end
local function info(page)
	return mk("TextLabel", { Size = UDim2.new(1, -6, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, Text = "", TextColor3 = C.text, Font = Enum.Font.Gotham, TextSize = 12, TextWrapped = true, TextXAlignment = Enum.TextXAlignment.Left, TextYAlignment = Enum.TextYAlignment.Top, RichText = true }, page)
end

-- ===== MOVER
local pMove = newTab("mover", "↔ Mover")
fields(pMove, 3, { { "step", "Passo (studs)", 1 }, { "angle", "Ângulo (°)", 15 }, { "grid", "Grade", 1 } })
do
	local g = grid(pMove, 1, 28)
	local t1 = toggle(g, "📷 Direções relativas à câmera", "camRel", nil)
	t1.LayoutOrder = 1
	local t2 = toggle(g, "👥 Girar em grupo (centro comum)", "group", nil)
	t2.LayoutOrder = 2
end
section(pMove, "MOVER  (segure para repetir)")
do
	local g = grid(pMove, 3, 32)
	add(g, "◀ Esq", function() doMove("Esq") end, nil, true)
	add(g, "▲ Frente", function() doMove("Frente") end, nil, true)
	add(g, "Dir ▶", function() doMove("Dir") end, nil, true)
	add(g, "▼ Baixo", function() doMove("Baixo") end, nil, true)
	add(g, "▼ Trás", function() doMove("Tras") end, nil, true)
	add(g, "▲ Cima", function() doMove("Cima") end, nil, true)
end
section(pMove, "GIRAR")
do
	local g = grid(pMove, 3, 30)
	add(g, "↺ X", function() doRot(Vector3.xAxis, -1) end, nil, true)
	add(g, "↺ Y", function() doRot(Vector3.yAxis, -1) end, nil, true)
	add(g, "↺ Z", function() doRot(Vector3.zAxis, -1) end, nil, true)
	add(g, "↻ X", function() doRot(Vector3.xAxis, 1) end, nil, true)
	add(g, "↻ Y", function() doRot(Vector3.yAxis, 1) end, nil, true)
	add(g, "↻ Z", function() doRot(Vector3.zAxis, 1) end, nil, true)
end
section(pMove, "AJUSTES")
do
	local g = grid(pMove, 2, 30)
	add(g, "🧲 Encaixar na grade", snapGrid)
	add(g, "📐 Girar p/ 90°", snapRot)
	add(g, "⬇ Colar no chão", dropGround)
	add(g, "🔄 Zerar rotação", resetRot)
end

-- ===== TAMANHO
local pSize = newTab("tam", "📏 Tamanho")
fields(pSize, 2, { { "sstep", "Passo (studs)", 1 }, { "pct", "Escala (%)", 10 } })
do
	local g = grid(pSize, 1, 28)
	local t = toggle(g, "↔ Esticar só de um lado (estilo F3X)", "oneSide", nil)
	t.LayoutOrder = 1
end
section(pSize, "TAMANHO DA PEÇA  (segure para repetir)")
do
	local g = grid(pSize, 3, 30)
	add(g, "X −", function() sizeAxis("X", -1) end, nil, true)
	add(g, "Y −", function() sizeAxis("Y", -1) end, nil, true)
	add(g, "Z −", function() sizeAxis("Z", -1) end, nil, true)
	add(g, "X +", function() sizeAxis("X", 1) end, nil, true)
	add(g, "Y +", function() sizeAxis("Y", 1) end, nil, true)
	add(g, "Z +", function() sizeAxis("Z", 1) end, nil, true)
end
section(pSize, "ESCALA (peças e modelos)")
do
	local g = grid(pSize, 2, 30)
	add(g, "➖ Menor", function() scaleBy(1 - N("pct", 10) / 100) end, nil, true)
	add(g, "➕ Maior", function() scaleBy(1 + N("pct", 10) / 100) end, nil, true)
end

-- ===== EDITAR
local pEdit = newTab("editar", "✂ Editar")
section(pEdit, "DUPLICAR / ARRAY")
fields(pEdit, 4, { { "arrN", "Qtd", 1 }, { "arrX", "Desl. X", 4 }, { "arrY", "Desl. Y", 0 }, { "arrZ", "Desl. Z", 0 } })
do
	local g = grid(pEdit, 1, 30)
	add(g, "⧉ Duplicar com deslocamento", dupOffset, C.good)
end
section(pEdit, "DUPLICAR COLADO (do tamanho do objeto)")
do
	local g = grid(pEdit, 3, 28)
	add(g, "◀ Esq", function() dupAdjacent("Esq") end)
	add(g, "▲ Frente", function() dupAdjacent("Frente") end)
	add(g, "Dir ▶", function() dupAdjacent("Dir") end)
	add(g, "▼ Baixo", function() dupAdjacent("Baixo") end)
	add(g, "▼ Trás", function() dupAdjacent("Tras") end)
	add(g, "▲ Cima", function() dupAdjacent("Cima") end)
end
section(pEdit, "ESPELHAR")
do
	local g = grid(pEdit, 1, 28)
	local t = toggle(g, "🪞 Criar cópia espelhada (desligado = move)", "mirClone", nil)
	t.LayoutOrder = 1
	local g2 = grid(pEdit, 3, 28)
	add(g2, "Espelhar X", function() mirror("X") end)
	add(g2, "Espelhar Y", function() mirror("Y") end)
	add(g2, "Espelhar Z", function() mirror("Z") end)
end
section(pEdit, "ALINHAR (pelo 1º selecionado) / DISTRIBUIR")
do
	local g = grid(pEdit, 3, 28)
	add(g, "Alinhar X", function() align("X") end)
	add(g, "Alinhar Y", function() align("Y") end)
	add(g, "Alinhar Z", function() align("Z") end)
	add(g, "Distrib. X", function() distribute("X") end)
	add(g, "Distrib. Y", function() distribute("Y") end)
	add(g, "Distrib. Z", function() distribute("Z") end)
end
section(pEdit, "ORGANIZAR")
do
	local g = grid(pEdit, 2, 30)
	add(g, "📦 Agrupar", groupSel)
	add(g, "📤 Desagrupar", ungroup)
	add(g, "📋 Copiar", copySel)
	add(g, "📌 Colar na mira", paste)
	add(g, "🗑 Deletar", deleteSel, C.bad)
end

-- ===== COR
local pColor = newTab("cor", "🎨 Cor")
section(pColor, "CORES")
do
	local pal = { "FFFFFF", "D9D9D9", "8C8C8C", "404040", "000000", "E53935", "FB8C00", "FDD835", "7CB342", "00897B", "039BE5", "1E40AF", "8E24AA", "D81B60", "8D6E63", "BCAAA4", "F5E6CC", "A3B18A", "556B2F", "B22222", "FFD1DC", "87CEEB", "C2B280", "3E2723" }
	local function hex(h) return Color3.fromRGB(tonumber(h:sub(1, 2), 16), tonumber(h:sub(3, 4), 16), tonumber(h:sub(5, 6), 16)) end
	local g = grid(pColor, 6, 24)
	for _, h in ipairs(pal) do
		local col = hex(h)
		add(g, "", function() setProp("Color", col) end, col)
	end
	fields(pColor, 1, { { "hex", "Cor personalizada (HEX, ex: 6B8E23)", "6B8E23" } })
	local g2 = grid(pColor, 1, 28)
	add(g2, "✔ Aplicar HEX", function()
		local h = (B.hex.Text or ""):gsub("#", "")
		if #h == 6 and tonumber(h, 16) then setProp("Color", hex(h)) else toast("HEX inválido") end
	end, C.good)
end
section(pColor, "MATERIAL")
do
	local g = grid(pColor, 3, 26)
	for _, m in ipairs({ "Plastic", "SmoothPlastic", "Wood", "WoodPlanks", "Brick", "Concrete", "Slate", "Metal", "DiamondPlate", "Glass", "Grass", "Sand", "Neon", "Fabric", "Marble", "Granite", "Cobblestone", "Ice", "Pavement", "Asphalt" }) do
		local ok, en = pcall(function() return Enum.Material[m] end)
		if ok and en then add(g, m, function() setProp("Material", en) end) end
	end
end
section(pColor, "TRANSPARÊNCIA")
do
	local g = grid(pColor, 5, 26)
	for _, v in ipairs({ 0, 25, 50, 75, 100 }) do
		add(g, v .. "%", function() setProp("Transparency", v / 100) end)
	end
end
section(pColor, "ESTADO")
do
	local g = grid(pColor, 2, 28)
	add(g, "⚓ Ancorar", function() setProp("Anchored", true) end)
	add(g, "🪂 Desancorar", function() setProp("Anchored", false) end)
	add(g, "🧱 Colisão ON", function() setProp("CanCollide", true) end)
	add(g, "👻 Colisão OFF", function() setProp("CanCollide", false) end)
	add(g, "🔒 Travar", function() setProp("Locked", true) end)
	add(g, "🔓 Destravar", function() setProp("Locked", false) end)
end

-- ===== PROPRIEDADES
local pProps = newTab("props", "📋 Props")
local infoP = info(pProps)
local function r2(n) return tostring(math.round(n * 100) / 100) end
local function applyPos()
	local i = sel[1]
	if not (i and i.Parent and i:IsA("PVInstance")) then return end
	local x, y, z = N("px", 0), N("py", 0), N("pz", 0)
	transform(function(_, cf) return CFrame.new(x, y, z) * cf.Rotation end, { i })
end
local function applyRot()
	local i = sel[1]
	if not (i and i.Parent and i:IsA("PVInstance")) then return end
	local rx, ry, rz = math.rad(N("rx", 0)), math.rad(N("ry", 0)), math.rad(N("rz", 0))
	transform(function(_, cf) return CFrame.new(cf.Position) * CFrame.fromOrientation(rx, ry, rz) end, { i })
end
local function applySize()
	local i = sel[1]
	if not (i and i.Parent and i:IsA("BasePart")) or i:IsA("Terrain") then return end
	local old = i.Size
	local new = Vector3.new(math.clamp(N("sx", old.X), 0.05, 2048), math.clamp(N("sy", old.Y), 0.05, 2048), math.clamp(N("sz", old.Z), 0.05, 2048))
	pcall(function() i.Size = new end)
	push({ undo = function() if i.Parent then i.Size = old end refreshProps() end, redo = function() if i.Parent then i.Size = new end refreshProps() end })
	refreshProps()
end
fields(pProps, 1, { { "pname", "Nome", "", function(tb) local i = sel[1]; if i and i.Parent then i.Name = tb.Text; build() end end } })
fields(pProps, 3, { { "px", "Pos X", 0, applyPos }, { "py", "Pos Y", 0, applyPos }, { "pz", "Pos Z", 0, applyPos } })
fields(pProps, 3, { { "rx", "Rot X°", 0, applyRot }, { "ry", "Rot Y°", 0, applyRot }, { "rz", "Rot Z°", 0, applyRot } })
fields(pProps, 3, { { "sx", "Tam X", 0, applySize }, { "sy", "Tam Y", 0, applySize }, { "sz", "Tam Z", 0, applySize } })

function refreshProps()
	local i = sel[1]
	local function set(k, v) if B[k] then B[k].Text = v end end
	if not i or not i.Parent then
		infoP.Text = "Nada selecionado.\nToque em 🎯 e depois numa peça do mapa, ou use a árvore à esquerda."
		for _, k in ipairs({ "pname", "px", "py", "pz", "rx", "ry", "rz", "sx", "sy", "sz" }) do set(k, "") end
		return
	end
	local ps = partsOf(sel)
	infoP.Text = ("<b>%s</b> (%s)\n%d selecionado(s) • %d peça(s)"):format(i.Name, i.ClassName, #sel, #ps)
	set("pname", i.Name)
	if i:IsA("PVInstance") then
		local cf = i:GetPivot()
		local p = cf.Position
		local rx, ry, rz = cf:ToOrientation()
		set("px", r2(p.X)); set("py", r2(p.Y)); set("pz", r2(p.Z))
		set("rx", r2(math.deg(rx))); set("ry", r2(math.deg(ry))); set("rz", r2(math.deg(rz)))
	end
	if i:IsA("BasePart") then
		set("sx", r2(i.Size.X)); set("sy", r2(i.Size.Y)); set("sz", r2(i.Size.Z))
	elseif i:IsA("Model") then
		local s = i:GetExtentsSize()
		set("sx", r2(s.X)); set("sy", r2(s.Y)); set("sz", r2(s.Z))
	else
		set("sx", ""); set("sy", ""); set("sz", "")
	end
end

-- ===== MAPA
local pMap = newTab("mapa", "🗺 Mapa")
local mapLbl = info(pMap)
mapLbl.Text = "Toque em <b>Contar</b> para ver os números do mapa."
local function chars()
	local t = {}
	for _, p in ipairs(Players:GetPlayers()) do if p.Character then t[#t + 1] = p.Character end end
	return t
end
local function inChar(d, cs)
	for _, c in ipairs(cs) do if d:IsDescendantOf(c) then return true end end
	return false
end
local function countMap()
	mapLbl.Text = "Contando..."
	local c = { parts = 0, mesh = 0, unanch = 0, scripts = 0, decals = 0, tex = 0, anim = 0, models = 0 }
	local cs, n = chars(), 0
	for _, d in ipairs(ws:GetDescendants()) do
		n += 1
		if n % 4000 == 0 then task.wait() end
		if d:IsA("BasePart") then
			if not d:IsA("Terrain") and not inChar(d, cs) then
				c.parts += 1
				if d:IsA("MeshPart") then c.mesh += 1 end
				if not d.Anchored then c.unanch += 1 end
			end
		elseif d:IsA("Texture") then c.tex += 1
		elseif d:IsA("Decal") then c.decals += 1
		elseif d:IsA("LuaSourceContainer") then c.scripts += 1
		elseif d:IsA("Animation") then c.anim += 1
		elseif d:IsA("Model") then c.models += 1 end
	end
	mapLbl.Text = ("🧱 Partes: <b>%d</b>   🔷 MeshPart: <b>%d</b>\n⚠ Desancoradas: <b>%d</b>\n📦 Models: <b>%d</b>   📜 Scripts: <b>%d</b>\n🖼 Adesivos: <b>%d</b>   🎞 Texturas: <b>%d</b>   🎬 Animações: <b>%d</b>"):format(c.parts, c.mesh, c.unanch, c.models, c.scripts, c.decals, c.tex, c.anim)
end
local armed
local function bulk(prop, value, label)
	if armed ~= label then
		armed = label
		toast("Toque de novo para confirmar: " .. label)
		task.delay(4, function() if armed == label then armed = nil end end)
		return
	end
	armed = nil
	task.spawn(function()
		local cs, n, ch = chars(), 0, 0
		for _, d in ipairs(ws:GetDescendants()) do
			if d:IsA("BasePart") and not d:IsA("Terrain") and not inChar(d, cs) then
				if d[prop] ~= value then
					local ok = pcall(function() d[prop] = value end)
					if ok then ch += 1 end
				end
				n += 1
				if n % 800 == 0 then task.wait() end
			end
		end
		toast(label .. ": " .. ch .. " peça(s)")
		countMap()
	end)
end
do
	local g = grid(pMap, 1, 30)
	add(g, "🔢 Contar", function() task.spawn(countMap) end, C.accent)
	add(g, "⚓ Ancorar TUDO (não mexe nos jogadores)", function() bulk("Anchored", true, "Ancorar tudo") end, C.good)
	add(g, "🪂 Desancorar TUDO", function() bulk("Anchored", false, "Desancorar tudo") end, C.bad)
	add(g, "🧱 Colisão ON em tudo", function() bulk("CanCollide", true, "Colisão ON") end)
	add(g, "👻 Colisão OFF em tudo", function() bulk("CanCollide", false, "Colisão OFF") end)
end
local note = info(pMap)
note.Text = "<font color='rgb(150,158,178)'>Ações em massa pedem 2 toques para confirmar e não dá para desfazer.</font>"

---------------------------------------------------------------- barra de ferramentas
local function tbtn(text, w, cb, color)
	local b = btn(toolbar, text, UDim2.fromOffset(w, 24), nil, cb, color)
	b.LayoutOrder = #toolbar:GetChildren()
	return b
end
tbtn("↶", 32, doUndo)
tbtn("↷", 32, doRedo)
do
	local b = toggle(toolbar, "🎯 Tocar", "pick", UDim2.fromOffset(66, 24), function(v) toast(v and "Toque numa peça do mapa para selecionar" or "Seleção por toque desligada") end)
	b.LayoutOrder = #toolbar:GetChildren()
	local b2 = toggle(toolbar, "☑ Multi", "multi", UDim2.fromOffset(60, 24))
	b2.LayoutOrder = #toolbar:GetChildren()
	local b3 = toggle(toolbar, "📦 Modelo", "model", UDim2.fromOffset(70, 24), function(v) toast(v and "Toque seleciona o MODELO inteiro" or "Toque seleciona a PEÇA") end)
	b3.LayoutOrder = #toolbar:GetChildren()
end
tbtn("⬆ Pai", 48, selectParent)
tbtn("✖ Limpar", 58, function() clearSel() end)
tbtn("✈ Ir", 40, teleportTo)
local countLbl = mk("TextLabel", { Size = UDim2.fromOffset(70, 24), BackgroundTransparency = 1, Text = "0 sel.", TextColor3 = C.dim, Font = Enum.Font.GothamMedium, TextSize = 12, LayoutOrder = 99 }, toolbar)

---------------------------------------------------------------- eventos finais
on(selEvent.Event, function()
	countLbl.Text = #sel .. " sel."
	render()
	refreshProps()
end)

local dirty = false
on(ws.DescendantAdded, function() dirty = true end)
on(ws.DescendantRemoving, function() dirty = true end)
task.spawn(function()
	while gui.Parent do
		task.wait(0.6)
		if win.Visible then
			prune()
			if dirty then dirty = false; build() end
		end
	end
end)

bClose.MouseButton1Click:Connect(function()
	for _, c in ipairs(conns) do pcall(function() c:Disconnect() end) end
	for i in pairs(boxes) do mark(i, false) end
	gui:Destroy()
end)

showTab("mover")
refreshProps()
build()
pcall(function()
	StarterGui:SetCore("SendNotification", { Title = "🏗 Builder SL", Text = "by Luiz • pronto para construir!", Duration = 4 })
end)
toast("Ative 🎯 Tocar e toque numa peça para começar")
# PluginCentralStudio
N/A
