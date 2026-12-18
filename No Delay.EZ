local genv = (getgenv and getgenv()) or _G

if genv.__FollowPlayerCleanup then
	pcall(genv.__FollowPlayerCleanup)
	genv.__FollowPlayerCleanup = nil
end

local cloneref = cloneref or function(o) return o end
local function svc(name) return cloneref(game:GetService(name)) end

local Players = svc("Players")
local RunService = svc("RunService")
local TweenService = svc("TweenService")
local UserInputService = svc("UserInputService")
local Debris = svc("Debris")
local SoundService = svc("SoundService")
local TextService = svc("TextService")
local StatsService = svc("Stats")
local HttpService = svc("HttpService")

local localplayer = Players.LocalPlayer

local ENGINE_VOID_Y = -500
pcall(function()
	local h = workspace.FallenPartsDestroyHeight
	if type(h) == "number" and h == h and h > -1e6 then ENGINE_VOID_Y = h end
end)
local voidSafe = {cf = nil, y = nil, nextCheck = 0, ground = true}
local VOID_MIN_HEALTH = 1

local HARD_VOID_Y = ENGINE_VOID_Y + math.min(80, math.abs(ENGINE_VOID_Y) * 0.3)
if ENGINE_VOID_Y > -50 then HARD_VOID_Y = -math.huge end

local floors = {}
local voidParams = RaycastParams.new()
voidParams.FilterType = Enum.RaycastFilterType.Exclude
voidParams.IgnoreWater = true

local function groundBelow(pos, char)
	local exclude = {}
	if char then exclude[1] = char end
	for _, f in ipairs(floors) do exclude[#exclude + 1] = f end
	voidParams.FilterDescendantsInstances = exclude
	return workspace:Raycast(pos, Vector3.new(0, -3000, 0), voidParams) ~= nil
end

local syncSupported = type(sethiddenproperty) == "function"
local syncFailed = false

local DEEP_Y = -4000.2
local DEEP_CFRAME = CFrame.new(0, DEEP_Y, 0)
local TARGET_DANGER_ANIMATIONS = {1234567890}
local SELF_DROP_ANIMATION = "12345678"

local MODE_ORDER = {"behind", "front", "orbit", "up", "down", "mimic"}
local PICK_ORDER = {"random", "weakest"}

local cfg = {
	mode = "behind",
	distance = 4.5,
	height = 0,
	orbitSpeed = 50,
	auto = false,
	pick = "random",
	hidden = false,
	antideath = true,
	guard = true,
	ghost = true,
	sync = true,
	lead = -1,
	antivoid = true,
	voidDepth = 100,
	voidDamage = 10,
	copyChat = true,
	noAnim = true,
	clearNearby = false,
}

local function useSync()
	return syncSupported and not syncFailed and cfg.sync
end

local running = true
local Active = false
local Target = nil
local Primary = nil
local expectedTarget = nil
local selected = {}
local avoiding = false
local dropping = false
local didSit = false
local voidActive = false
local returnToSafe = false
local wasDropping = false
local hiddenRestore = nil
local stopReason = nil
local followStart = 0
local sessionStart = tick()
local uiTime = 0
local IsMinimized = false
local CurrentTab = "Main"
local MasterVolume = 1

local currentStreak = 0
local bestStreak = 0
local deaths = 0
local sessionKills = 0
local killBaseline = nil
local killObject = nil
local currentFps = 0
local currentPing = 0

local CONFIG_FILE = "FollowPlayer_Config.json"
local CONFIG_KEYS = {"distance", "height", "orbitSpeed", "lead", "voidDepth", "voidDamage"}
local DEFAULTS = {
	mode = cfg.mode,
	distance = cfg.distance,
	height = cfg.height,
	orbitSpeed = cfg.orbitSpeed,
	pick = cfg.pick,
	noAnim = cfg.noAnim,
	clearNearby = cfg.clearNearby,
	ghost = cfg.ghost,
	sound = true,
	sync = cfg.sync,
	lead = cfg.lead,
	antivoid = cfg.antivoid,
	voidDepth = cfg.voidDepth,
	voidDamage = cfg.voidDamage,
	copyChat = cfg.copyChat,
	v = 4,
}
local Store = {}
local saveToken = 0

function Store.indexOf(list, value)
	for index, item in ipairs(list) do
		if item == value then return index end
	end
	return nil
end

function Store.snapshot()
	return {
		mode = cfg.mode,
		distance = cfg.distance,
		height = cfg.height,
		orbitSpeed = cfg.orbitSpeed,
		pick = cfg.pick,
		noAnim = cfg.noAnim,
		clearNearby = cfg.clearNearby,
		ghost = cfg.ghost,
		sound = MasterVolume > 0,
		sync = cfg.sync,
		lead = cfg.lead,
		antivoid = cfg.antivoid,
		voidDepth = cfg.voidDepth,
		voidDamage = cfg.voidDamage,
		copyChat = cfg.copyChat,
		v = 4,
	}
end

function Store.apply(data)
	if type(data) ~= "table" then return end
	if Store.indexOf(MODE_ORDER, data.mode) then cfg.mode = data.mode end
	if Store.indexOf(PICK_ORDER, data.pick) then cfg.pick = data.pick end
	for _, key in ipairs(CONFIG_KEYS) do
		local value = tonumber(data[key])
		if value and value == value and math.abs(value) <= 1e30 then cfg[key] = value end
	end
	for _, key in ipairs({"noAnim", "clearNearby", "antivoid", "copyChat"}) do
		if type(data[key]) == "boolean" then cfg[key] = data[key] end
	end
	if data.v == 4 then
		for _, key in ipairs({"ghost", "sync"}) do
			if type(data[key]) == "boolean" then cfg[key] = data[key] end
		end
	end
	if type(data.sound) == "boolean" then MasterVolume = data.sound and 1 or 0 end
end

function Store.write()
	local data = Store.snapshot()
	genv.__FollowPlayerSavedConfig = data
	if type(writefile) ~= "function" then return end
	pcall(function() writefile(CONFIG_FILE, HttpService:JSONEncode(data)) end)
end

function Store.read()
	if type(readfile) == "function" and type(isfile) == "function" then
		local ok, data = pcall(function()
			if not isfile(CONFIG_FILE) then return nil end
			return HttpService:JSONDecode(readfile(CONFIG_FILE))
		end)
		if ok and type(data) == "table" then return data end
	end
	return genv.__FollowPlayerSavedConfig
end

function Store.queue()
	saveToken = saveToken + 1
	local token = saveToken
	task.delay(0.4, function()
		if token == saveToken and running then Store.write() end
	end)
end

Store.apply(Store.read())

local connections = {}
local function track(connection)
	table.insert(connections, connection)
	return connection
end

local function randomName()
	local chars = {}
	for i = 1, 12 do chars[i] = string.char(math.random(97, 122)) end
	return table.concat(chars)
end

local Theme = {
	Slate = Color3.fromRGB(12, 12, 12),
	Ink = Color3.fromRGB(6, 6, 6),
	Steel = Color3.fromRGB(44, 44, 44),
	Silver = Color3.fromRGB(245, 245, 245),
	Mist = Color3.fromRGB(150, 150, 150),
	Aura = Color3.fromRGB(255, 255, 255),
	Deep = Color3.fromRGB(105, 105, 105),
	Ember = Color3.fromRGB(200, 200, 200),
	Alarm = Color3.fromRGB(120, 120, 120),
	Lit = Color3.fromRGB(30, 30, 30),
}

local function pickFont(name, fallback)
	local ok, value = pcall(function() return Enum.Font[name] end)
	return (ok and value) or fallback
end
local FONT_DISPLAY = pickFont("Michroma", Enum.Font.GothamBold)
local FONT_BODY = pickFont("BuilderSans", Enum.Font.Gotham)
local FONT_MEDIUM = pickFont("BuilderSansMedium", Enum.Font.GothamMedium)
local FONT_BOLD = pickFont("BuilderSansBold", Enum.Font.GothamBold)

local WIN_W, HEADER_H, TABS_H, BODY_H, FOOTER_H = 296, 42, 38, 214, 26
local FULL_H = HEADER_H + TABS_H + BODY_H + FOOTER_H

local function new(class, props, parent)
	local inst = Instance.new(class)
	for key, value in pairs(props) do inst[key] = value end
	if parent then inst.Parent = parent end
	return inst
end

local function round(parent, radius)
	return new("UICorner", {CornerRadius = radius}, parent)
end

local function outline(parent, color, thickness, transparency)
	return new("UIStroke", {
		Color = color,
		Thickness = thickness or 1,
		Transparency = transparency or 0,
		ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
	}, parent)
end

local function text(parent, props)
	local base = {
		BackgroundTransparency = 1,
		Font = FONT_BODY,
		TextSize = 13,
		TextColor3 = Theme.Silver,
		TextXAlignment = Enum.TextXAlignment.Left,
		TextTruncate = Enum.TextTruncate.AtEnd,
	}
	for key, value in pairs(props) do base[key] = value end
	return new("TextLabel", base, parent)
end

local function tween(object, duration, goal, style)
	local t = TweenService:Create(object, TweenInfo.new(duration, style or Enum.EasingStyle.Quint, Enum.EasingDirection.Out), goal)
	t:Play()
	return t
end

local function isPress(input)
	local t = input.UserInputType
	return t == Enum.UserInputType.MouseButton1 or t == Enum.UserInputType.Touch
end

local function pressFeedback(button, target, pressed, normal)
	button.InputBegan:Connect(function(input)
		if isPress(input) then tween(target, 0.08, {BackgroundTransparency = pressed}) end
	end)
	button.InputEnded:Connect(function(input)
		if isPress(input) then tween(target, 0.18, {BackgroundTransparency = normal}) end
	end)
end

local Fx = {}

function Fx.ripple(host, position, color, strength)
	if not host or not host.Parent then return end
	local abs, size = host.AbsolutePosition, host.AbsoluteSize
	local x = position and math.clamp(position.X - abs.X, 0, size.X) or size.X / 2
	local maxSize = math.max(size.X, size.Y) * 1.5
	local dot = new("Frame", {
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.fromOffset(x, size.Y / 2),
		Size = UDim2.fromOffset(4, 4),
		BackgroundColor3 = color or Theme.Aura,
		BackgroundTransparency = strength or 0.8,
		BorderSizePixel = 0,
	}, host)
	round(dot, UDim.new(1, 0))
	tween(dot, 0.5, {Size = UDim2.fromOffset(maxSize, maxSize), BackgroundTransparency = 1})
	Debris:AddItem(dot, 0.6)
end

function Fx.hover(button, target, over, out)
	button.MouseEnter:Connect(function() tween(target, 0.15, over) end)
	button.MouseLeave:Connect(function() tween(target, 0.22, out) end)
end

local drag = nil
local function beginDrag(input, move, onEnd)
	drag = {input = input, move = move, onEnd = onEnd}
end

track(UserInputService.InputChanged:Connect(function(input)
	if not drag then return end
	local t = input.UserInputType
	if t == Enum.UserInputType.MouseMovement or (t == Enum.UserInputType.Touch and input == drag.input) then
		drag.move(input.Position)
	end
end))

track(UserInputService.InputEnded:Connect(function(input)
	if not drag then return end
	local t = input.UserInputType
	local sameTouch = (t == Enum.UserInputType.Touch and input == drag.input)
	local mouseUp = (t == Enum.UserInputType.MouseButton1 and drag.input.UserInputType == Enum.UserInputType.MouseButton1)
	if sameTouch or mouseUp then
		local finished = drag
		drag = nil
		if finished.onEnd then finished.onEnd() end
	end
end))

local SFX = {
	Click = "rbxasset://sounds/button.wav",
	Switch = "rbxasset://sounds/switch.wav",
	Ping = "rbxasset://sounds/electronicpingshort.wav",
}

local function playSfx(id, opts)
	if not id or id == "" or MasterVolume <= 0 then return end
	opts = opts or {}
	local sound = new("Sound", {
		SoundId = id,
		Volume = (opts.Volume or 1) * MasterVolume,
		PlaybackSpeed = opts.Speed or 1,
	})
	sound.Parent = SoundService
	sound.Ended:Connect(function() sound:Destroy() end)
	Debris:AddItem(sound, 6)
	sound:Play()
	return sound
end

local function uiToggleSound(on)
	playSfx(SFX.Switch, {Volume = 0.55, Speed = on and 1.25 or 0.95})
end

local function uiTabSound()
	playSfx(SFX.Click, {Volume = 0.45, Speed = 1.1})
end

local setActive, refreshMatch, refreshList, selectTab, updateHero, setTargetBox

local function trim(s)
	return (s:gsub("^%s+", ""):gsub("%s+$", ""))
end

local function getRoot(char)
	return char and char:FindFirstChild("HumanoidRootPart")
end

local function getHumanoid(char)
	return char and char:FindFirstChildOfClass("Humanoid")
end

local function zeroVelocity(root)
	root.AssemblyLinearVelocity = Vector3.zero
	root.AssemblyAngularVelocity = Vector3.zero
end

local function facing(position, lookTarget)
	local flat = Vector3.new(lookTarget.X, position.Y, lookTarget.Z)
	if (flat - position).Magnitude < 0.001 then
		return CFrame.new(position)
	end
	return CFrame.lookAt(position, flat)
end

local function isAlive(p)
	if not p then return false end
	local ok, result = pcall(function()
		if not p.Parent then return false end
		local char = p.Character
		if not char or not char.Parent then return false end
		local hum = char:FindFirstChildOfClass("Humanoid")
		return hum ~= nil and hum.Health > 0 and hum:GetState() ~= Enum.HumanoidStateType.Dead
	end)
	return ok and result == true
end

local function getHealth(p)
	local hum = p and p.Character and p.Character:FindFirstChildOfClass("Humanoid")
	return hum and hum.Health or math.huge
end

local function findPlayer(query)
	query = trim(query or ""):lower()
	if query == "" then return nil end
	local exact, prefix, partial
	for _, p in ipairs(Players:GetPlayers()) do
		if p ~= localplayer then
			local n, d = p.Name:lower(), p.DisplayName:lower()
			if n == query or d == query then
				exact = p
				break
			end
			if not prefix and (n:sub(1, #query) == query or d:sub(1, #query) == query) then
				prefix = p
			end
			if not partial and (n:find(query, 1, true) or d:find(query, 1, true)) then
				partial = p
			end
		end
	end
	return exact or prefix or partial
end

local voidCache = setmetatable({}, {__mode = "k"})
local function inVoid(root)
	if not cfg.antivoid or not root then return false end
	local pos = root.Position
	if pos.Y ~= pos.Y or pos.Y >= HARD_VOID_Y then return false end
	local now = tick()
	local c = voidCache[root]
	if c and now - c.t < 0.25 then return c.v end
	local v = false
	if root.AssemblyLinearVelocity.Y < -25 then
		v = not groundBelow(pos, root.Parent)
	end
	voidCache[root] = {t = now, v = v}
	return v
end

local function getLiving()
	local list = {}
	for _, p in ipairs(Players:GetPlayers()) do
		if p ~= localplayer and isAlive(p) and not inVoid(getRoot(p.Character)) then
			table.insert(list, p)
		end
	end
	return list
end

local function getCandidates()
	if next(selected) then
		local pool = {}
		for p in pairs(selected) do
			if typeof(p) == "Instance" and p:IsA("Player") and p ~= localplayer and isAlive(p) and not inVoid(getRoot(p.Character)) then
				table.insert(pool, p)
			end
		end
		if #pool > 0 then return pool end
	end
	return getLiving()
end

local function pickWeakest(list)
	local best = list[1]
	local bestHealth = getHealth(best)
	for i = 2, #list do
		local health = getHealth(list[i])
		if health < bestHealth then
			bestHealth = health
			best = list[i]
		end
	end
	return best
end

local function pickRandom(list, exclude)
	if #list == 1 then return list[1] end
	local pick
	local tries = 0
	repeat
		pick = list[math.random(1, #list)]
		tries = tries + 1
	until pick ~= exclude or tries > 20
	return pick
end

local function isTargetValid()
	if not Target then return false end
	if not isAlive(Target) then return false end
	local troot = getRoot(Target.Character)
	if not troot then return false end
	return not inVoid(troot)
end

local function acquireTarget(force)
	if not force and isTargetValid() then return Target end
	local candidates = getCandidates()
	if #candidates == 0 then
		Target = nil
		return nil
	end
	if cfg.pick == "weakest" then
		Target = pickWeakest(candidates)
	else
		Target = pickRandom(candidates, Target)
	end
	return Target
end

local function switchTarget()
	local old = Target
	local function without(list)
		local out = {}
		for _, p in ipairs(list) do
			if p ~= old then out[#out + 1] = p end
		end
		return out
	end
	local pool = without(getCandidates())
	if #pool == 0 then pool = without(getLiving()) end
	if #pool == 0 then return nil end
	if cfg.pick == "weakest" then
		Target = pickWeakest(pool)
	else
		Target = pickRandom(pool, old)
	end
	expectedTarget = Target
	return Target
end

local function autoSwitch()
	local nextTarget = switchTarget()
	if not nextTarget then return false end
	if setTargetBox and not cfg.auto then setTargetBox(nextTarget) end
	if updateHero then updateHero() end
	if refreshMatch then refreshMatch() end
	playSfx(SFX.Ping, {Volume = 0.3, Speed = 1.4})
	return true
end

local function returnToPrimary()
	Target = Primary
	expectedTarget = Target
	if setTargetBox and not cfg.auto then setTargetBox(Target) end
	if updateHero then updateHero() end
	if refreshMatch then refreshMatch() end
	playSfx(SFX.Ping, {Volume = 0.3, Speed = 1.1})
end

local function updateTargeting()
	if cfg.auto then
		Primary = nil
		expectedTarget = Target
	elseif Target ~= expectedTarget then
		Primary = Target
		expectedTarget = Target
	end
	if Primary and not Primary.Parent then Primary = nil end

	if Primary and Target ~= Primary and isAlive(Primary) then
		local proot = getRoot(Primary.Character)
		if proot and not inVoid(proot) then
			returnToPrimary()
			return
		end
	end

	if not Target then
		autoSwitch()
	elseif not Target.Parent or inVoid(getRoot(Target.Character)) then
		if not autoSwitch() and not Target.Parent then Target = nil end
	elseif not isAlive(Target) then
		autoSwitch()
	end
end

local function getTargetRoot()
	local t = Target
	if not t or not t.Parent then return nil end
	local char = t.Character
	if not char then return nil end
	local hum = char:FindFirstChildOfClass("Humanoid")
	if not hum or hum.Health <= 0 then return nil end
	return char:FindFirstChild("HumanoidRootPart")
end

local function relativeOffset(troot)
	local mode = cfg.mode
	if mode == "behind" then
		return CFrame.new(0, cfg.height, cfg.distance)
	elseif mode == "up" then
		return CFrame.new(0, cfg.distance, 0) * CFrame.Angles(-math.pi / 2, 0, 0)
	elseif mode == "down" then
		return CFrame.new(0, -cfg.distance, 0) * CFrame.Angles(math.pi / 2, 0, math.pi)
	elseif mode == "mimic" then
		return CFrame.new(cfg.distance, cfg.height, 0)
	end
	local position
	if mode == "front" then
		position = Vector3.new(0, cfg.height, -cfg.distance)
	else
		local angle = (tick() * cfg.orbitSpeed) % (math.pi * 2)
		position = Vector3.new(math.cos(angle) * cfg.distance, cfg.height, math.sin(angle) * cfg.distance)
	end
	local center = Vector3.new(0, position.Y, 0)
	if (center - position).Magnitude < 0.05 then
		return CFrame.new(position)
	end
	return CFrame.lookAt(position, center)
end

local function computeCFrame(troot)
	return troot.CFrame * relativeOffset(troot)
end

local function currentLead()
	local lead = cfg.lead
	if lead < 0 then lead = (currentPing or 0) / 1000 + 0.08 end
	return math.clamp(lead, 0, 5)
end

local function predictedCFrame(troot)
	local lead = currentLead()
	local v = troot.AssemblyLinearVelocity
	local shift = Vector3.new(v.X, 0, v.Z) * lead
	return (troot.CFrame + shift) * relativeOffset(troot)
end

local function standUp()
	local hum = getHumanoid(localplayer.Character)
	if hum then hum.Sit = false end
	didSit = false
end

local repActive = false
local lastWorld = nil
local savedAutoRotate = nil

local function setRepRoot(root, part)
	if not syncSupported then return end
	local ok = pcall(sethiddenproperty, root, "PhysicsRepRootPart", part)
	if not ok and part ~= nil then syncFailed = true end
end

local function unpark(root)
	if not repActive then return end
	repActive = false
	root = root or getRoot(localplayer.Character)
	local hum = getHumanoid(localplayer.Character)
	if root and root.Parent then
		setRepRoot(root, nil)
		if lastWorld then root.CFrame = lastWorld end
		zeroVelocity(root)
	end
	if hum then
		if savedAutoRotate ~= nil then hum.AutoRotate = savedAutoRotate end
		local camera = workspace.CurrentCamera
		if camera then camera.CameraSubject = hum end
	end
	savedAutoRotate = nil
	lastWorld = nil
end

local function parkOnTarget(root, hum, troot)
	local firstAttach = false
	if not repActive then
		savedAutoRotate = hum.AutoRotate
		repActive = true
		firstAttach = true
	end
	hum.AutoRotate = false
	local offset = relativeOffset(troot)
	root.CFrame = offset
	zeroVelocity(root)
	if firstAttach then setRepRoot(root, root) end
	setRepRoot(root, troot)
	lastWorld = troot.CFrame * offset
end

local function setHidden(state)
	cfg.hidden = state
	local root = getRoot(localplayer.Character)
	if state then
		if root then
			unpark(root)
			hiddenRestore = root.CFrame
			root.CFrame = DEEP_CFRAME
			zeroVelocity(root)
		end
		return
	end
	if not root then return end
	local restore = hiddenRestore
	hiddenRestore = nil
	if restore then
		root.CFrame = restore
	else
		local troot = Active and getTargetRoot()
		if troot then
			root.CFrame = computeCFrame(troot)
		elseif root.Position.Y < -100 then
			root.CFrame = CFrame.new(root.Position.X, 5, root.Position.Z)
		end
	end
	zeroVelocity(root)
end

local platformSet = false
local function releasePlatform()
	if platformSet then
		platformSet = false
		local hum = getHumanoid(localplayer.Character)
		if hum then hum.PlatformStand = false end
	end
end

local function applyFollow(fromHeartbeat)
	if not Active and not cfg.hidden and not dropping and not repActive then return end
	local char = localplayer.Character
	local root = getRoot(char)
	local hum = getHumanoid(char)
	if not root or not hum or hum.Health <= 0 then return end

	if dropping then
		unpark(root)
		root.CFrame = DEEP_CFRAME
		zeroVelocity(root)
		return
	end

	if cfg.hidden then
		unpark(root)
		local troot = Active and getTargetRoot()
		if troot then
			local tp = troot.Position
			root.CFrame = CFrame.new(tp.X, DEEP_Y, tp.Z)
		else
			root.CFrame = DEEP_CFRAME
		end
		zeroVelocity(root)
		return
	end

	local troot = Active and getTargetRoot()
	if troot and inVoid(troot) then troot = nil end
	if not troot then
		unpark(root)
		releasePlatform()
		return
	end

	do
		local targetHum = getHumanoid(troot.Parent)
		local camera = workspace.CurrentCamera
		if camera and targetHum and camera.CameraSubject ~= targetHum then
			camera.CameraSubject = targetHum
		end
	end

	if avoiding then
		unpark(root)
		root.CFrame = DEEP_CFRAME
		zeroVelocity(root)
		return
	end

	if cfg.mode == "up" or cfg.mode == "down" then
		platformSet = true
		if not hum.PlatformStand then hum.PlatformStand = true end
	elseif platformSet then
		releasePlatform()
	end

	if useSync() then
		if fromHeartbeat then
			parkOnTarget(root, hum, troot)
		end
		return
	end

	if repActive then unpark(root) end
	root.CFrame = predictedCFrame(troot)
	zeroVelocity(root)
end

local function rescue()
	if cfg.hidden or avoiding or dropping then return end
	local root = getRoot(localplayer.Character)
	if not root or root.Position.Y >= -1000 then return end
	if hiddenRestore then
		root.CFrame = hiddenRestore
		hiddenRestore = nil
	elseif Active then
		local troot = getTargetRoot()
		if troot then root.CFrame = computeCFrame(troot) end
	end
	zeroVelocity(root)
end

local function getAnimator(char)
	if not char then return nil end
	local animator = char:FindFirstChildOfClass("Animator")
	if not animator then
		local hum = char:FindFirstChildOfClass("Humanoid")
		if hum then animator = hum:FindFirstChildOfClass("Animator") end
	end
	return animator
end

local function animationIds(p)
	local ids = {}
	local animator = getAnimator(p and p.Character)
	if not animator then return ids end
	local ok, tracks = pcall(function() return animator:GetPlayingAnimationTracks() end)
	if not ok or not tracks then return ids end
	for _, animTrack in ipairs(tracks) do
		local id = animTrack.Animation and animTrack.Animation.AnimationId
		local num = id and id:match("(%d+)$")
		if num then ids[num] = true end
	end
	return ids
end

local Mimic = {tracks = {}, owned = setmetatable({}, {__mode = "k"}), animator = nil}

function Mimic.clear()
	for _, copy in pairs(Mimic.tracks) do
		pcall(function() copy:Stop(0.1) end)
	end
	table.clear(Mimic.tracks)
	Mimic.animator = nil
end

function Mimic.update()
	local mine = getAnimator(localplayer.Character)
	local on = Active and cfg.mode == "mimic" and Target ~= nil and not dropping and not avoiding and not cfg.hidden
	if not on or not mine then
		if next(Mimic.tracks) then Mimic.clear() end
		return
	end
	if Mimic.animator ~= mine then
		Mimic.clear()
		Mimic.animator = mine
	end
	local theirs = getAnimator(Target.Character)
	if not theirs then
		if next(Mimic.tracks) then Mimic.clear() end
		return
	end
	local ok, playing = pcall(function() return theirs:GetPlayingAnimationTracks() end)
	if not ok or not playing then return end

	local wanted = {}
	for _, source in ipairs(playing) do
		local id = source.Animation and source.Animation.AnimationId
		if id and id ~= "" and source.IsPlaying and not wanted[id] then
			wanted[id] = source
		end
	end

	for id, source in pairs(wanted) do
		local copy = Mimic.tracks[id]
		if not copy then
			local made, created = pcall(function()
				local animation = Instance.new("Animation")
				animation.AnimationId = id
				return mine:LoadAnimation(animation)
			end)
			if made and created then
				copy = created
				Mimic.tracks[id] = copy
				Mimic.owned[copy] = true
				pcall(function()
					copy.Priority = source.Priority
					copy.Looped = source.Looped
					copy:Play(0.1, math.max(source.WeightTarget, 0.01), source.Speed)
					copy.TimePosition = source.TimePosition
				end)
			end
		end
		if copy then
			pcall(function()
				if not copy.IsPlaying and (copy.Looped or source.TimePosition < copy.Length - 0.05) then
					copy:Play(0.1, math.max(source.WeightTarget, 0.01), source.Speed)
				end
				if copy.Speed ~= source.Speed then copy:AdjustSpeed(source.Speed) end
				if math.abs(copy.WeightTarget - source.WeightTarget) > 0.02 then
					copy:AdjustWeight(math.max(source.WeightTarget, 0.01), 0.1)
				end
				if copy.Length > 0 and math.abs(copy.TimePosition - source.TimePosition) > 0.3 then
					copy.TimePosition = source.TimePosition
				end
			end)
		end
	end

	for id, copy in pairs(Mimic.tracks) do
		if not wanted[id] then
			pcall(function() copy:Stop(0.1) end)
			Mimic.tracks[id] = nil
		end
	end
end

local lastGuard = 0
local function updateGuards()
	if not cfg.guard then
		avoiding = false
		dropping = false
		return
	end
	local now = tick()
	lastGuard = now
	dropping = animationIds(localplayer)[SELF_DROP_ANIMATION] == true
	if wasDropping and not dropping and not Active and not cfg.hidden then
		returnToSafe = true
	end
	wasDropping = dropping
	avoiding = false
	if Active and Target then
		local theirs = animationIds(Target)
		for _, blocked in ipairs(TARGET_DANGER_ANIMATIONS) do
			if theirs[tostring(blocked)] then
				avoiding = true
				break
			end
		end
	end
end

local function makeFloor(size, position)
	local part = new("Part", {
		Name = randomName(),
		Size = size,
		Position = position,
		Anchored = true,
		CanCollide = true,
		Transparency = 1,
	}, workspace)
	table.insert(floors, part)
	return part
end

local virtualFloor = makeFloor(Vector3.new(2048, 2, 2048), Vector3.new(0, -10008, 0))
makeFloor(Vector3.new(20000, 2.5, 20000), Vector3.new(0, -4004.4, 0))

local destroyHeightOk, originalDestroyHeight = pcall(function() return workspace.FallenPartsDestroyHeight end)
pcall(function() workspace.FallenPartsDestroyHeight = 0 / 0 end)

local healthCon, floorCon
local savedHealth = 100

local function setupAntiDeath(character)
	local humanoid = character:WaitForChild("Humanoid", 5)
	local root = character:WaitForChild("HumanoidRootPart", 5)
	if not humanoid or not root then return end
	if healthCon then healthCon:Disconnect() end
	if floorCon then floorCon:Disconnect() end
	savedHealth = humanoid.Health
	floorCon = RunService.RenderStepped:Connect(function()
		if root and root.Parent then
			virtualFloor.Position = Vector3.new(root.Position.X, -10008, root.Position.Z)
			if root.Position.Y > 0 then
				savedHealth = humanoid.Health
			end
		end
	end)
	healthCon = humanoid.HealthChanged:Connect(function(newHealth)
		if voidActive then
			if newHealth < VOID_MIN_HEALTH then
				humanoid.Health = VOID_MIN_HEALTH
			end
			return
		end
		if cfg.antideath and root and root.Parent and root.Position.Y <= 0 and newHealth < savedHealth then
			humanoid.Health = savedHealth
		end
	end)
end

local function trackHumanoid(character)
	local humanoid = character:WaitForChild("Humanoid", 5)
	if not humanoid then return end
	track(humanoid.Died:Connect(function()
		deaths = deaths + 1
		bestStreak = math.max(bestStreak, currentStreak)
		currentStreak = 0
	end))
end

local function setupCharacter(character)
	hiddenRestore = nil
	didSit = false
	repActive = false
	lastWorld = nil
	savedAutoRotate = nil
	voidSafe.cf = nil
	voidSafe.y = nil
	voidActive = false
	returnToSafe = false
	wasDropping = false
	Mimic.clear()
	task.spawn(setupAntiDeath, character)
	task.spawn(trackHumanoid, character)
end

if localplayer.Character then
	setupCharacter(localplayer.Character)
end
track(localplayer.CharacterAdded:Connect(function(character)
	task.wait()
	setupCharacter(character)
end))

local function updateKills()
	local stats = localplayer:FindFirstChild("leaderstats")
	local obj = stats and stats:FindFirstChild("Kills")
	if not obj or not obj:IsA("ValueBase") then return end
	local value = tonumber(obj.Value)
	if not value then return end
	if killObject ~= obj then
		killObject = obj
		if killBaseline == nil then
			killBaseline = value
			sessionKills = 0
		end
	end
	if killBaseline ~= nil then
		sessionKills = math.max(0, value - killBaseline)
	end
end

local function getPing()
	local ok, value = pcall(function()
		return StatsService.Network.ServerStatsItem["Data Ping"]:GetValue()
	end)
	if ok and type(value) == "number" then return math.floor(value) end
	return nil
end

local ghostClear, ghostStop
do
	local ghostModel, ghostChar = nil, nil
	local ghostMap = {}
	local ghostCount, lastCheck = 0, 0

	local function countParts(char)
		local n = 0
		for _, d in ipairs(char:GetDescendants()) do
			if d:IsA("BasePart") then n = n + 1 end
		end
		return n
	end

	local function clearGhost()
		if ghostModel then pcall(function() ghostModel:Destroy() end) end
		ghostModel, ghostChar = nil, nil
		table.clear(ghostMap)
	end
	ghostClear = clearGhost

	local function pathKey(root, inst, seen)
		local names = {}
		local cur = inst
		while cur and cur ~= root do
			table.insert(names, 1, cur.Name)
			cur = cur.Parent
		end
		local key = table.concat(names, "/")
		seen[key] = (seen[key] or 0) + 1
		return key .. "#" .. seen[key]
	end

	local function buildGhost(char)
		clearGhost()
		local prev = char.Archivable
		char.Archivable = true
		local flagged = {}
		for _, d in ipairs(char:GetDescendants()) do
			if not d.Archivable then
				flagged[#flagged + 1] = d
				d.Archivable = true
			end
		end
		local ok, copy = pcall(function() return char:Clone() end)
		char.Archivable = prev
		for _, d in ipairs(flagged) do
			pcall(function() d.Archivable = false end)
		end
		if not ok or not copy then return end
		local realMap, seen = {}, {}
		for _, d in ipairs(char:GetDescendants()) do
			if d:IsA("BasePart") then realMap[pathKey(char, d, seen)] = d end
		end
		seen = {}
		local junk = {}
		for _, d in ipairs(copy:GetDescendants()) do
			if d:IsA("BasePart") then
				local real = realMap[pathKey(copy, d, seen)]
				d.Anchored = true
				d.CanCollide = false
				d.CanTouch = false
				d.CanQuery = false
				d.Massless = true
				if real then ghostMap[real] = d end
			elseif d:IsA("BaseScript") or d:IsA("Sound") or d:IsA("ForceField") then
				table.insert(junk, d)
			elseif d:IsA("Humanoid") then
				d.DisplayDistanceType = Enum.HumanoidDisplayDistanceType.None
				d.HealthDisplayType = Enum.HumanoidHealthDisplayType.AlwaysOff
			end
		end
		for _, d in ipairs(junk) do pcall(function() d:Destroy() end) end
		copy.Name = randomName()
		copy.Parent = workspace
		ghostModel, ghostChar = copy, char
		ghostCount = countParts(char)
		lastCheck = tick()
	end

	local function updateGhost()
		local char = localplayer.Character
		local root = getRoot(char)
		local want = Active and root ~= nil and ((cfg.ghost and repActive) or avoiding or dropping or cfg.hidden)
		local troot = want and getTargetRoot()
		if not troot then
			if ghostModel then clearGhost() end
			return
		end
		if not ghostModel or ghostChar ~= char or not ghostModel.Parent then
			buildGhost(char)
			if not ghostModel then return end
		else
			local now = tick()
			if now - lastCheck > 0.5 then
				lastCheck = now
				if countParts(char) ~= ghostCount then
					buildGhost(char)
					if not ghostModel then return end
				end
			end
		end
		local world = computeCFrame(troot)
		local rootCf = root.CFrame
		for real, g in pairs(ghostMap) do
			if real.Parent then g.CFrame = world * rootCf:ToObjectSpace(real.CFrame) end
		end
	end
	local ghostBind = randomName()
	RunService:BindToRenderStep(ghostBind, Enum.RenderPriority.Last.Value + 1, updateGhost)
	ghostStop = function()
		pcall(function() RunService:UnbindFromRenderStep(ghostBind) end)
	end

	local chatService
	pcall(function() chatService = svc("TextChatService") end)
	if chatService then
		track(chatService.MessageReceived:Connect(function(message)
			if not ghostModel then return end
			local source = message.TextSource
			if not source or source.UserId ~= localplayer.UserId then return end
			if message.Status ~= Enum.TextChatMessageStatus.Success then return end
			local channel = message.TextChannel
			if channel and (string.sub(channel.Name, 1, 10) == "RBXWhisper" or string.sub(channel.Name, 1, 7) == "RBXTeam") then return end
			local text = message.Text
			if type(text) ~= "string" or text == "" then return end
			local head = ghostModel:FindFirstChild("Head")
			if not head then return end
			pcall(function() chatService:DisplayBubble(head, text) end)
		end))
	end
end

local noAnimChar = nil

local function restoreAnimate()
	if noAnimChar then
		local char = noAnimChar
		noAnimChar = nil
		local animate = char:FindFirstChild("Animate")
		if animate and animate:IsA("LocalScript") then animate.Disabled = false end
		return char
	end
	return nil
end

local function updateNoAnim()
	local char = localplayer.Character
	local freeze = (cfg.noAnim or cfg.mode == "mimic") and Active and char ~= nil
	if not freeze then
		restoreAnimate()
		return
	end
	if noAnimChar ~= char then
		restoreAnimate()
		local animate = char:FindFirstChild("Animate")
		if animate and animate:IsA("LocalScript") and not animate.Disabled then
			animate.Disabled = true
			noAnimChar = char
		end
	end
	local animator = getAnimator(char)
	if not animator then return end
	local ok, tracks = pcall(function() return animator:GetPlayingAnimationTracks() end)
	if not ok or not tracks then return end
	for _, animTrack in ipairs(tracks) do
		local id = animTrack.Animation and animTrack.Animation.AnimationId
		local num = id and id:match("(%d+)$")
		if num ~= SELF_DROP_ANIMATION and not Mimic.owned[animTrack] then
			pcall(function() animTrack:Stop(0) end)
		end
	end
end
track(RunService.Heartbeat:Connect(updateNoAnim))
track(RunService.RenderStepped:Connect(updateNoAnim))

local CLEAR_RADIUS = 5
local hiddenParts = {}

local function restorePart(part, info)
	hiddenParts[part] = nil
	if not part.Parent then return end
	pcall(function()
		part.Transparency = info.trans
		part.CanCollide = info.collide
		part.CanQuery = info.query
	end)
end

local function restoreAllNearby()
	for part, info in pairs(hiddenParts) do
		restorePart(part, info)
	end
end

local function updateClearNearby()
	local char = localplayer.Character
	local root = getRoot(char)
	if not (cfg.clearNearby and Active and root) then
		if next(hiddenParts) then restoreAllNearby() end
		return
	end

	local exclude = {char}
	for _, p in ipairs(Players:GetPlayers()) do
		if p.Character then table.insert(exclude, p.Character) end
	end
	for _, f in ipairs(floors) do table.insert(exclude, f) end

	local params = OverlapParams.new()
	params.FilterType = Enum.RaycastFilterType.Exclude
	params.FilterDescendantsInstances = exclude
	params.MaxParts = 200

	local center = (repActive and lastWorld) and lastWorld.Position or root.Position
	local ok, found = pcall(function()
		return workspace:GetPartBoundsInRadius(center, CLEAR_RADIUS, params)
	end)
	local nearby = {}
	if ok and found then
		for _, part in ipairs(found) do
			if part:IsA("BasePart") and not part.Locked then
				nearby[part] = true
				if not hiddenParts[part] then
					hiddenParts[part] = {trans = part.Transparency, collide = part.CanCollide, query = part.CanQuery}
					pcall(function()
						part.Transparency = 1
						part.CanCollide = false
						part.CanQuery = false
					end)
				end
			end
		end
	end

	for part, info in pairs(hiddenParts) do
		if not nearby[part] then restorePart(part, info) end
	end
end
track(RunService.Heartbeat:Connect(updateClearNearby))

track(RunService.Stepped:Connect(function() applyFollow(true) end))
track(RunService.Heartbeat:Connect(function() applyFollow(true) end))
local followBind = randomName()
RunService:BindToRenderStep(followBind, Enum.RenderPriority.Last.Value + 2, function() applyFollow(false) end)
track(RunService.Heartbeat:Connect(rescue))
track(RunService.Heartbeat:Connect(updateGuards))
track(RunService.Heartbeat:Connect(Mimic.update))

do
	local tcs
	pcall(function() tcs = svc("TextChatService") end)
	local lastText, lastTime = nil, 0

	local function useNewChat()
		local ok, result = pcall(function()
			return tcs ~= nil and tcs.ChatVersion == Enum.ChatVersion.TextChatService
		end)
		return ok and result == true
	end

	local function sendChat(msg)
		task.spawn(function()
			if useNewChat() then
				local sent = pcall(function()
					tcs.TextChannels.RBXGeneral:SendAsync(msg)
				end)
				if sent then return end
			end
			pcall(function()
				local events = svc("ReplicatedStorage"):FindFirstChild("DefaultChatSystemChatEvents")
				local say = events and events:FindFirstChild("SayMessageRequest")
				if say then say:FireServer(msg, "All") end
			end)
		end)
	end

	local function relay(player, msg)
		if not (Active and cfg.mode == "mimic" and cfg.copyChat) then return end
		if not player or player ~= Target then return end
		if type(msg) ~= "string" then return end
		msg = trim(msg)
		if msg == "" or msg:find("###", 1, true) then return end
		if msg:sub(1, 1) == "/" and msg:sub(1, 3):lower() ~= "/e " then return end
		local now = tick()
		if msg == lastText and now - lastTime < 0.5 then return end
		lastText, lastTime = msg, now
		sendChat(msg)
	end

	if tcs then
		track(tcs.MessageReceived:Connect(function(message)
			if not useNewChat() then return end
			local source = message.TextSource
			local channel = message.TextChannel
			if not source or not channel or channel.Name ~= "RBXGeneral" then return end
			if message.Status ~= Enum.TextChatMessageStatus.Success then return end
			relay(Players:GetPlayerByUserId(source.UserId), message.Text)
		end))
	end

	local function hook(p)
		track(p.Chatted:Connect(function(msg)
			if useNewChat() then return end
			relay(p, msg)
		end))
	end
	for _, p in ipairs(Players:GetPlayers()) do
		if p ~= localplayer then hook(p) end
	end
	track(Players.PlayerAdded:Connect(function(p)
		if p ~= localplayer then hook(p) end
	end))
end

local function setVoidActive(on, hum)
	if voidActive == on then return end
	voidActive = on
	if hum then
		pcall(function() hum:SetStateEnabled(Enum.HumanoidStateType.Dead, not on) end)
	end
end

local function voidWatch(dt)
	local char = localplayer.Character
	local root = getRoot(char)
	local hum = getHumanoid(char)
	if not root or not hum or hum.Health <= 0 or not cfg.antivoid
		or cfg.hidden or avoiding or dropping or repActive then
		setVoidActive(false, hum)
		return
	end

	local pos = root.Position
	local following = Active and getTargetRoot() ~= nil

	if not following and not voidActive then
		if hum.FloorMaterial ~= Enum.Material.Air or (not voidSafe.cf and pos.Y > ENGINE_VOID_Y + 120) then
			voidSafe.cf = root.CFrame
			voidSafe.y = pos.Y
		end
	end

	local hard = pos.Y < HARD_VOID_Y
	local deep = (not following) and voidSafe.y ~= nil and pos.Y < voidSafe.y - math.max(cfg.voidDepth, 5)
	if not hard and not deep then
		returnToSafe = false
		setVoidActive(false, hum)
		return
	end

	local now = tick()
	if now >= voidSafe.nextCheck then
		voidSafe.nextCheck = now + 0.1
		voidSafe.ground = groundBelow(pos, char)
	end
	if voidSafe.ground then
		returnToSafe = false
		setVoidActive(false, hum)
		return
	end

	if returnToSafe then
		returnToSafe = false
		if voidSafe.cf and not Active then
			root.CFrame = voidSafe.cf + Vector3.new(0, 3, 0)
			zeroVelocity(root)
			setVoidActive(false, hum)
			return
		end
	end

	setVoidActive(true, hum)
	local damage = math.max(cfg.voidDamage, 0) * dt
	if damage > 0 and hum.Health > VOID_MIN_HEALTH then
		hum.Health = math.max(VOID_MIN_HEALTH, hum.Health - damage)
	end
end
track(RunService.Heartbeat:Connect(voidWatch))

local watchedTarget, watchedAlive = nil, false
task.spawn(function()
	while running do
		RunService.Heartbeat:Wait()
		if Active then
			if watchedTarget and watchedAlive and not isAlive(watchedTarget) then
				if watchedTarget.Parent then
					currentStreak = currentStreak + 1
					bestStreak = math.max(bestStreak, currentStreak)
				end
				watchedAlive = false
			end
			updateTargeting()
			if cfg.auto and not isTargetValid() then
				acquireTarget(false)
			end
			if Target ~= watchedTarget then
				watchedTarget = Target
				watchedAlive = Target ~= nil and isAlive(Target)
			end
		else
			watchedTarget = nil
			watchedAlive = false
		end
	end
end)

local function buildUI()

local ScreenGui = new("ScreenGui", {
	Name = randomName(),
	ResetOnSpawn = false,
	IgnoreGuiInset = true,
	ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
	DisplayOrder = 50,
})
pcall(function()
	if syn and syn.protect_gui then syn.protect_gui(ScreenGui) end
end)
do
	local ok = pcall(function()
		local hui = gethui and gethui()
		ScreenGui.Parent = hui or svc("CoreGui")
	end)
	if not ok or not ScreenGui.Parent then
		ScreenGui.Parent = localplayer:WaitForChild("PlayerGui")
	end
end

local Window = new("Frame", {
	Name = "Window",
	AnchorPoint = Vector2.new(0.5, 0),
	Position = UDim2.new(0.5, 0, 0, 48),
	Size = UDim2.fromOffset(WIN_W, FULL_H),
	BackgroundColor3 = Color3.new(1, 1, 1),
	BorderSizePixel = 0,
	ClipsDescendants = true,
	Active = true,
	ZIndex = 5,
}, ScreenGui)
round(Window, UDim.new(0, 14))
new("UIGradient", {
	Rotation = 90,
	Color = ColorSequence.new({
		ColorSequenceKeypoint.new(0, Color3.fromRGB(24, 24, 24)),
		ColorSequenceKeypoint.new(0.55, Color3.fromRGB(10, 10, 10)),
		ColorSequenceKeypoint.new(1, Color3.fromRGB(30, 30, 30)),
	}),
}, Window)
local WinStroke = outline(Window, Color3.new(1, 1, 1), 1.5, 0)
local WinStrokeGrad = new("UIGradient", {
	Color = ColorSequence.new({
		ColorSequenceKeypoint.new(0, Color3.fromRGB(50, 50, 50)),
		ColorSequenceKeypoint.new(0.5, Theme.Aura),
		ColorSequenceKeypoint.new(1, Color3.fromRGB(50, 50, 50)),
	}),
}, WinStroke)
local WinScale = new("UIScale", {Scale = 0.86}, Window)

local embers = {}
do
	local EmberLayer = new("Frame", {
		Name = "EmberLayer", Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1,
	}, Window)
	for i = 1, 14 do
		local size = math.random(2, 4)
		local x, y = math.random(0, WIN_W), math.random(0, FULL_H)
		local dot = new("Frame", {
			Size = UDim2.fromOffset(size, size),
			Position = UDim2.fromOffset(x, y),
			BackgroundColor3 = (i % 3 == 0) and Theme.Ember or Theme.Aura,
			BackgroundTransparency = 0.55 + math.random() * 0.35,
			BorderSizePixel = 0,
		}, EmberLayer)
		round(dot, UDim.new(1, 0))
		embers[i] = {frame = dot, x = x, y = y, speed = math.random(10, 28), sway = math.random() * 6.28, amp = math.random(3, 10)}
	end
end

local Header = new("Frame", {
	Name = "Header",
	Size = UDim2.new(1, 0, 0, HEADER_H),
	BackgroundTransparency = 1,
	Active = true,
}, Window)

local DragArea = new("Frame", {
	Name = "DragArea",
	Size = UDim2.new(1, -84, 1, 0),
	BackgroundTransparency = 1,
	Active = true,
}, Header)

local HeaderLineBox = new("Frame", {
	Name = "HeaderLine",
	Position = UDim2.new(0, 14, 1, -1), Size = UDim2.new(1, -28, 0, 1),
	BackgroundTransparency = 1, BorderSizePixel = 0,
}, Header)
new("Frame", {
	Size = UDim2.fromScale(1, 1),
	BackgroundColor3 = Theme.Steel, BorderSizePixel = 0,
}, HeaderLineBox)
local ScanLine = new("Frame", {
	Size = UDim2.fromScale(1, 1),
	BackgroundColor3 = Theme.Aura, BorderSizePixel = 0,
}, HeaderLineBox)
local ScanGrad = new("UIGradient", {
	Transparency = NumberSequence.new({
		NumberSequenceKeypoint.new(0, 1), NumberSequenceKeypoint.new(0.5, 0), NumberSequenceKeypoint.new(1, 1),
	}),
}, ScanLine)

local LogoStroke, LogoFrame
do
	local Logo = new("Frame", {
		Name = "Logo",
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.new(0, 26, 0.5, 0),
		Size = UDim2.fromOffset(18, 18),
		Rotation = 45,
		BackgroundColor3 = Color3.new(1, 1, 1),
		BorderSizePixel = 0,
	}, Header)
	round(Logo, UDim.new(0, 4))
	LogoFrame = Logo
	new("UIGradient", {Rotation = 90, Color = ColorSequence.new(Theme.Aura, Theme.Deep)}, Logo)
	LogoStroke = outline(Logo, Theme.Aura, 2, 0.7)
	local LogoCore = new("Frame", {
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.fromScale(0.5, 0.5),
		Size = UDim2.fromOffset(6, 6),
		BackgroundColor3 = Theme.Ink,
		BorderSizePixel = 0,
	}, Logo)
	round(LogoCore, UDim.new(1, 0))
end

local TitleGrad
local MIN_W = WIN_W
do
	local function measure(str, size, font)
		local ok, bounds = pcall(function()
			return TextService:GetTextSize(str, size, font, Vector2.new(1000, 100))
		end)
		if ok and bounds then return bounds.X end
		return #str * size * 0.7
	end
	local titleText, subText = "FOLLOW PLAYER", "MONOCHROME EDITION  |  V2.0"
	local titleW = measure(titleText, 11, FONT_DISPLAY)
	local subW = measure(subText, 9, FONT_MEDIUM)
	local titleLabel = text(Header, {
		Text = titleText, Font = FONT_DISPLAY, TextSize = 11,
		Position = UDim2.new(0, 46, 0, 7), Size = UDim2.fromOffset(math.ceil(titleW) + 8, 15),
	})
	TitleGrad = new("UIGradient", {
		Color = ColorSequence.new({
			ColorSequenceKeypoint.new(0, Theme.Mist),
			ColorSequenceKeypoint.new(0.5, Theme.Aura),
			ColorSequenceKeypoint.new(1, Theme.Mist),
		}),
	}, titleLabel)
	text(Header, {
		Text = subText, Font = FONT_MEDIUM, TextSize = 9, TextColor3 = Theme.Mist,
		Position = UDim2.new(0, 46, 0, 23), Size = UDim2.fromOffset(math.ceil(subW) + 8, 12),
	})
	MIN_W = math.clamp(math.ceil(46 + math.max(titleW, subW) + 12 + 72), 160, WIN_W)
end

local function headerButton(xOffset, hoverColor)
	local button = new("TextButton", {
		AnchorPoint = Vector2.new(1, 0.5),
		Position = UDim2.new(1, xOffset, 0.5, 0),
		Size = UDim2.fromOffset(28, 28),
		BackgroundColor3 = hoverColor,
		BackgroundTransparency = 1,
		BorderSizePixel = 0,
		AutoButtonColor = false,
		Text = "",
	}, Header)
	round(button, UDim.new(0, 8))
	pressFeedback(button, button, 0.1, 1)
	button.MouseEnter:Connect(function() tween(button, 0.15, {BackgroundTransparency = 0.55}) end)
	button.MouseLeave:Connect(function() tween(button, 0.2, {BackgroundTransparency = 1}) end)
	return button
end

local function bar(parent, w, h, rotation)
	local frame = new("Frame", {
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.fromScale(0.5, 0.5),
		Size = UDim2.fromOffset(w, h),
		Rotation = rotation or 0,
		BackgroundColor3 = Theme.Silver,
		BorderSizePixel = 0,
	}, parent)
	round(frame, UDim.new(1, 0))
	return frame
end

local MinBtn = headerButton(-44, Theme.Steel)
local CloseBtn = headerButton(-12, Theme.Alarm)
bar(MinBtn, 12, 2)
local MinBarV = bar(MinBtn, 2, 12)
MinBarV.BackgroundTransparency = 1
bar(CloseBtn, 13, 2, 45)
bar(CloseBtn, 13, 2, -45)
CloseBtn.MouseEnter:Connect(function() tween(CloseBtn, 0.28, {Rotation = 90}, Enum.EasingStyle.Back) end)
CloseBtn.MouseLeave:Connect(function() tween(CloseBtn, 0.22, {Rotation = 0}) end)

local function makeSegmented(parent, position, size, labels, textSize, onSelect)
	local count = #labels
	local trackFrame = new("Frame", {
		Position = position,
		Size = size,
		BackgroundColor3 = Theme.Ink,
		BorderSizePixel = 0,
		ClipsDescendants = true,
	}, parent)
	round(trackFrame, UDim.new(0, 9))
	outline(trackFrame, Theme.Steel, 1, 0.4)
	local pillShadow = new("Frame", {
		Position = UDim2.new(0, 3, 0, 4),
		Size = UDim2.new(1 / count, -6, 1, -6),
		BackgroundColor3 = Color3.new(0, 0, 0),
		BackgroundTransparency = 0.55,
		BorderSizePixel = 0,
	}, trackFrame)
	round(pillShadow, UDim.new(0, 7))
	local pill = new("Frame", {
		Position = UDim2.new(0, 3, 0, 3),
		Size = UDim2.new(1 / count, -6, 1, -6),
		BackgroundColor3 = Color3.new(1, 1, 1),
		BorderSizePixel = 0,
	}, trackFrame)
	round(pill, UDim.new(0, 7))
	outline(pill, Theme.Aura, 1, 0.6)
	new("UIGradient", {
		Rotation = 90,
		Color = ColorSequence.new(Color3.fromRGB(255, 255, 255), Color3.fromRGB(200, 200, 200)),
	}, pill)
	local buttons = {}
	local current = 1
	local moveToken = 0
	local function select(index, instant)
		current = index
		moveToken = moveToken + 1
		local token = moveToken
		local goalPosition = UDim2.new((index - 1) / count, 3, 0, 3)
		local baseSize = UDim2.new(1 / count, -6, 1, -6)
		local shadowGoal = UDim2.new((index - 1) / count, 3, 0, 4)
		if instant then
			pill.Position = goalPosition
			pill.Size = baseSize
			pillShadow.Position = shadowGoal
			pillShadow.Size = baseSize
		else
			tween(pill, 0.12, {
				Position = UDim2.new((index - 1) / count, -4, 0, 3),
				Size = UDim2.new(1 / count, 8, 1, -6),
			})
			tween(pillShadow, 0.12, {
				Position = UDim2.new((index - 1) / count, -4, 0, 4),
				Size = UDim2.new(1 / count, 8, 1, -6),
			})
			task.delay(0.12, function()
				if token ~= moveToken or not pill.Parent then return end
				tween(pill, 0.26, {Position = goalPosition, Size = baseSize}, Enum.EasingStyle.Back)
				tween(pillShadow, 0.26, {Position = shadowGoal, Size = baseSize}, Enum.EasingStyle.Back)
			end)
		end
		for i, button in ipairs(buttons) do
			local color = (i == index) and Theme.Ink or Theme.Mist
			if instant then
				button.TextColor3 = color
			else
				tween(button, 0.2, {TextColor3 = color})
			end
		end
	end
	for i, label in ipairs(labels) do
		local button = new("TextButton", {
			Position = UDim2.new((i - 1) / count, 0, 0, 0),
			Size = UDim2.new(1 / count, 0, 1, 0),
			BackgroundTransparency = 1,
			Text = label,
			TextColor3 = Theme.Mist,
			Font = FONT_BOLD,
			TextSize = textSize,
			AutoButtonColor = false,
		}, trackFrame)
		buttons[i] = button
		button.MouseEnter:Connect(function()
			if i ~= current then tween(button, 0.15, {TextColor3 = Theme.Silver}) end
		end)
		button.MouseLeave:Connect(function()
			if i ~= current then tween(button, 0.2, {TextColor3 = Theme.Mist}) end
		end)
		button.InputBegan:Connect(function(input)
			if isPress(input) and i ~= current then
				Fx.ripple(trackFrame, input.Position, Theme.Aura, 0.85)
			end
		end)
		button.Activated:Connect(function() onSelect(i) end)
	end
	return select, trackFrame
end

local TabsArea = new("Frame", {
	Name = "TabsArea",
	Position = UDim2.new(0, 0, 0, HEADER_H),
	Size = UDim2.fromOffset(WIN_W, TABS_H),
	BackgroundTransparency = 1,
	Active = true,
}, Window)

local TAB_ORDER = {"Main", "Targets", "Config"}
local setTabVisual = makeSegmented(TabsArea, UDim2.new(0, 12, 0, 4), UDim2.new(1, -24, 0, 28), TAB_ORDER, 11, function(index)
	selectTab(TAB_ORDER[index])
end)

local Body = new("Frame", {
	Name = "Body",
	Position = UDim2.new(0, 0, 0, HEADER_H + TABS_H),
	Size = UDim2.fromOffset(WIN_W, BODY_H),
	BackgroundTransparency = 1,
	ClipsDescendants = true,
	Active = true,
}, Window)

local TabPages = {}
for index, name in ipairs(TAB_ORDER) do
	local page = new("Frame", {
		Name = name .. "Content",
		Size = UDim2.fromScale(1, 1),
		BackgroundTransparency = 1,
		Active = true,
		Visible = index == 1,
	}, Body)
	new("UIPadding", {
		PaddingLeft = UDim.new(0, 12), PaddingRight = UDim.new(0, 12), PaddingTop = UDim.new(0, 4),
	}, page)
	TabPages[name] = page
end
local MainContent = TabPages.Main
local TargetsContent = TabPages.Targets
local ConfigContent = TabPages.Config

local function makeSwitch(parent, w, h, xOffset)
	local pad = 3
	local knobSize = h - pad * 2
	local trackFrame = new("Frame", {
		AnchorPoint = Vector2.new(1, 0.5),
		Position = UDim2.new(1, xOffset, 0.5, 0),
		Size = UDim2.fromOffset(w, h),
		BackgroundColor3 = Theme.Steel,
		BorderSizePixel = 0,
	}, parent)
	round(trackFrame, UDim.new(1, 0))
	local trackGrad = new("UIGradient", {
		Rotation = 90,
		Enabled = false,
		Color = ColorSequence.new(Color3.fromRGB(255, 255, 255), Color3.fromRGB(205, 205, 205)),
	}, trackFrame)
	local glow = outline(trackFrame, Theme.Aura, 2, 1)
	local knob = new("Frame", {
		AnchorPoint = Vector2.new(0, 0.5),
		Position = UDim2.new(0, pad, 0.5, 0),
		Size = UDim2.fromOffset(knobSize, knobSize),
		BackgroundColor3 = Theme.Mist,
		BorderSizePixel = 0,
	}, trackFrame)
	round(knob, UDim.new(1, 0))

	local function set(state, instant)
		local trackGoal = {BackgroundColor3 = state and Theme.Aura or Theme.Steel}
		local knobGoal = {
			Position = UDim2.new(0, state and (w - knobSize - pad) or pad, 0.5, 0),
			BackgroundColor3 = state and Theme.Ink or Theme.Mist,
		}
		local glowGoal = {Transparency = state and 0.55 or 1}
		trackGrad.Enabled = state
		if instant then
			for property, value in pairs(trackGoal) do trackFrame[property] = value end
			for property, value in pairs(knobGoal) do knob[property] = value end
			glow.Transparency = glowGoal.Transparency
		else
			tween(trackFrame, 0.18, trackGoal)
			tween(knob, 0.2, knobGoal, Enum.EasingStyle.Back)
			tween(glow, 0.2, glowGoal)
			tween(knob, 0.1, {Size = UDim2.fromOffset(knobSize + 4, knobSize - 2)})
			task.delay(0.1, function()
				if knob.Parent then
					tween(knob, 0.22, {Size = UDim2.fromOffset(knobSize, knobSize)}, Enum.EasingStyle.Back)
				end
			end)
		end
	end
	return set
end

local function addDivider(row)
	new("Frame", {
		Position = UDim2.new(0, 6, 1, -1),
		Size = UDim2.new(1, -12, 0, 1),
		BackgroundColor3 = Theme.Steel,
		BorderSizePixel = 0,
	}, row)
end

local function makeCard(parent, y, h)
	local card = new("Frame", {
		Position = UDim2.new(0, 0, 0, y),
		Size = UDim2.new(1, 0, 0, h),
		BackgroundColor3 = Theme.Ink,
		BackgroundTransparency = 0.2,
		BorderSizePixel = 0,
		Active = true,
		ClipsDescendants = true,
	}, parent)
	round(card, UDim.new(0, 12))
	outline(card, Theme.Steel, 1, 0.2)
	local sheen = new("Frame", {
		Position = UDim2.new(0, 1, 0, 1),
		Size = UDim2.new(1, -2, 0, 1),
		BackgroundColor3 = Theme.Aura,
		BackgroundTransparency = 0.82,
		BorderSizePixel = 0,
	}, card)
	new("UIGradient", {
		Transparency = NumberSequence.new({
			NumberSequenceKeypoint.new(0, 1), NumberSequenceKeypoint.new(0.5, 0.3), NumberSequenceKeypoint.new(1, 1),
		}),
	}, sheen)
	new("UIPadding", {
		PaddingLeft = UDim.new(0, 4), PaddingRight = UDim.new(0, 4), PaddingTop = UDim.new(0, 2),
	}, card)
	return card
end

local function makeScroller(parent, canvasHeight)
	local scroller = new("ScrollingFrame", {
		Size = UDim2.fromScale(1, 1),
		BackgroundTransparency = 1,
		BorderSizePixel = 0,
		Active = true,
		ScrollBarThickness = 3,
		ScrollBarImageColor3 = Theme.Mist,
		CanvasSize = UDim2.fromOffset(0, canvasHeight or 0),
		AutomaticCanvasSize = canvasHeight and Enum.AutomaticSize.None or Enum.AutomaticSize.Y,
	}, parent)
	return scroller
end

local function makeToggleRow(parent, y, title, desc, divider)
	local row = new("Frame", {
		Position = UDim2.new(0, 0, 0, y),
		Size = UDim2.new(1, 0, 0, 44),
		BackgroundColor3 = Theme.Steel,
		BackgroundTransparency = 1,
		BorderSizePixel = 0,
	}, parent)
	round(row, UDim.new(0, 8))
	text(row, {
		Text = title, Font = FONT_MEDIUM, TextSize = 13,
		Position = UDim2.new(0, 6, 0, 5), Size = UDim2.new(1, -70, 0, 18),
	})
	text(row, {
		Text = desc, TextSize = 11, TextColor3 = Theme.Mist,
		Position = UDim2.new(0, 6, 0, 23), Size = UDim2.new(1, -70, 0, 14),
	})
	local setSwitch = makeSwitch(row, 40, 22, -6)
	if divider then addDivider(row) end
	local hit = new("TextButton", {
		Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, Text = "", AutoButtonColor = false,
	}, row)
	pressFeedback(hit, row, 0.8, 1)
	row.ClipsDescendants = true
	Fx.hover(hit, row, {BackgroundTransparency = 0.92}, {BackgroundTransparency = 1})
	hit.InputBegan:Connect(function(input)
		if isPress(input) then Fx.ripple(row, input.Position, Theme.Aura, 0.86) end
	end)
	return hit, setSwitch
end

local function makeInputRow(parent, y, title, startValue, divider, onChange, hint)
	local row = new("Frame", {
		Position = UDim2.new(0, 0, 0, y),
		Size = UDim2.new(1, 0, 0, 44),
		BackgroundColor3 = Theme.Steel,
		BackgroundTransparency = 1,
		BorderSizePixel = 0,
		ClipsDescendants = true,
	}, parent)
	round(row, UDim.new(0, 8))
	text(row, {
		Text = title, Font = FONT_MEDIUM, TextSize = 13,
		Position = UDim2.new(0, 6, 0, 5), Size = UDim2.new(1, -110, 0, 18),
	})
	text(row, {
		Text = hint or "Type any value", TextSize = 11, TextColor3 = Theme.Mist,
		Position = UDim2.new(0, 6, 0, 23), Size = UDim2.new(1, -110, 0, 14),
	})
	if divider then addDivider(row) end

	local hit = new("TextButton", {
		Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, Text = "", AutoButtonColor = false,
	}, row)
	pressFeedback(hit, row, 0.85, 1)
	Fx.hover(hit, row, {BackgroundTransparency = 0.92}, {BackgroundTransparency = 1})
	hit.InputBegan:Connect(function(input)
		if isPress(input) then Fx.ripple(row, input.Position, Theme.Aura, 0.86) end
	end)

	local box = new("TextBox", {
		AnchorPoint = Vector2.new(1, 0.5),
		Position = UDim2.new(1, -6, 0.5, 0),
		Size = UDim2.fromOffset(88, 28),
		BackgroundColor3 = Theme.Ink,
		BorderSizePixel = 0,
		ClearTextOnFocus = false,
		Text = "",
		PlaceholderText = "0",
		PlaceholderColor3 = Theme.Mist,
		TextColor3 = Theme.Aura,
		Font = FONT_BOLD,
		TextSize = 13,
		ClipsDescendants = true,
		TextTruncate = Enum.TextTruncate.AtEnd,
	}, row)
	round(box, UDim.new(0, 7))
	local boxStroke = outline(box, Theme.Steel, 1, 0)
	hit.Activated:Connect(function() box:CaptureFocus() end)

	local MAX_ABS = 1e30
	local value = startValue
	local function show(v)
		if v == 0 then
			box.Text = "0"
		elseif v == math.floor(v) then
			box.Text = string.format("%.0f", v)
		else
			box.Text = (string.format("%.10f", v):gsub("0+$", ""):gsub("%.$", ""))
		end
	end
	local function commit(v, silent)
		value = v
		show(v)
		if not silent then onChange(v) end
	end

	local sanitizing = false
	box:GetPropertyChangedSignal("Text"):Connect(function()
		if sanitizing then return end
		local clean = box.Text:gsub(",", "."):gsub("[^%d%.%-]", "")
		if clean ~= box.Text then
			sanitizing = true
			box.Text = clean
			sanitizing = false
		end
	end)

	box.Focused:Connect(function()
		tween(boxStroke, 0.15, {Color = Theme.Silver})
	end)
	box.FocusLost:Connect(function()
		local typed = tonumber(box.Text)
		if typed and typed == typed and math.abs(typed) <= MAX_ABS then
			commit(typed)
			tween(boxStroke, 0.08, {Color = Theme.Aura})
			task.delay(0.12, function()
				if boxStroke.Parent then tween(boxStroke, 0.3, {Color = Theme.Steel}) end
			end)
			Fx.ripple(row, nil, Theme.Aura, 0.84)
		else
			show(value)
			tween(boxStroke, 0.2, {Color = Theme.Steel})
			local base = box.Position
			task.spawn(function()
				for _, dx in ipairs({5, -5, 3, -3, 0}) do
					tween(box, 0.04, {Position = UDim2.new(base.X.Scale, base.X.Offset + dx, base.Y.Scale, base.Y.Offset)})
					task.wait(0.04)
				end
			end)
		end
	end)

	commit(startValue, true)
	return function(v) commit(v, true) end
end

local function makeActionButton(parent, y, label, onClick)
	local halo = new("Frame", {
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.new(0.5, 6, 0, y + 16),
		Size = UDim2.new(1, -4, 0, 40),
		BackgroundColor3 = Theme.Aura,
		BackgroundTransparency = 1,
		BorderSizePixel = 0,
	}, parent)
	round(halo, UDim.new(0, 12))
	local button = new("TextButton", {
		Position = UDim2.new(0, 6, 0, y),
		Size = UDim2.new(1, -12, 0, 32),
		BackgroundColor3 = Theme.Steel,
		BackgroundTransparency = 0.45,
		BorderSizePixel = 0,
		AutoButtonColor = false,
		Text = label,
		TextColor3 = Theme.Silver,
		Font = FONT_BOLD,
		TextSize = 11,
		ClipsDescendants = true,
	}, parent)
	round(button, UDim.new(0, 8))
	local stroke = outline(button, Theme.Steel, 1, 0.2)
	new("UIGradient", {
		Rotation = 90,
		Color = ColorSequence.new(Color3.fromRGB(70, 70, 70), Color3.fromRGB(20, 20, 20)),
	}, button)
	local sheen = new("Frame", {
		Position = UDim2.new(0, 1, 0, 1),
		Size = UDim2.new(1, -2, 0, 1),
		BackgroundColor3 = Theme.Aura,
		BackgroundTransparency = 0.75,
		BorderSizePixel = 0,
	}, button)
	pressFeedback(button, button, 0.1, 0.45)
	button.MouseEnter:Connect(function()
		tween(button, 0.15, {BackgroundTransparency = 0.2})
		tween(stroke, 0.15, {Color = Theme.Silver, Thickness = 1.4})
		tween(halo, 0.15, {BackgroundTransparency = 0.82})
	end)
	button.MouseLeave:Connect(function()
		tween(button, 0.2, {BackgroundTransparency = 0.45})
		tween(stroke, 0.2, {Color = Theme.Steel, Thickness = 1})
		tween(halo, 0.2, {BackgroundTransparency = 1})
	end)
	button.InputBegan:Connect(function(input)
		if isPress(input) then Fx.ripple(button, input.Position, Theme.Aura, 0.75) end
	end)
	button.Activated:Connect(onClick)
	return button
end

local HERO_IDLE_DESC = "Follows the target with zero delay"

local Hero = new("Frame", {
	Name = "Hero",
	Size = UDim2.new(1, 0, 0, 68),
	BackgroundColor3 = Theme.Ink,
	BorderSizePixel = 0,
}, MainContent)
round(Hero, UDim.new(0, 12))
local HeroStroke = outline(Hero, Theme.Steel, 1, 0)
local HeroGradient = new("UIGradient", {
	Enabled = false,
	Color = ColorSequence.new({
		ColorSequenceKeypoint.new(0, Theme.Aura),
		ColorSequenceKeypoint.new(0.5, Theme.Deep),
		ColorSequenceKeypoint.new(1, Theme.Aura),
	}),
}, HeroStroke)

local HeroArcStroke, HeroArcGrad, HeroDot
do
	local HeroRing = new("Frame", {
		AnchorPoint = Vector2.new(0, 0.5),
		Position = UDim2.new(0, 16, 0.5, 0),
		Size = UDim2.fromOffset(34, 34),
		BackgroundTransparency = 1,
	}, Hero)
	round(HeroRing, UDim.new(1, 0))
	outline(HeroRing, Theme.Steel, 3, 0)
	local HeroArc = new("Frame", {
		Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1,
	}, HeroRing)
	round(HeroArc, UDim.new(1, 0))
	HeroArcStroke = outline(HeroArc, Theme.Aura, 3, 1)
	HeroArcGrad = new("UIGradient", {
		Enabled = false,
		Transparency = NumberSequence.new({
			NumberSequenceKeypoint.new(0, 0), NumberSequenceKeypoint.new(0.55, 0.85), NumberSequenceKeypoint.new(1, 1),
		}),
	}, HeroArcStroke)
	HeroDot = new("Frame", {
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.fromScale(0.5, 0.5),
		Size = UDim2.fromOffset(10, 10),
		BackgroundColor3 = Theme.Mist,
		BorderSizePixel = 0,
	}, HeroRing)
	round(HeroDot, UDim.new(1, 0))
end

text(Hero, {
	Text = "FOLLOW", Font = FONT_BOLD, TextSize = 14,
	Position = UDim2.new(0, 62, 0, 11), Size = UDim2.new(1, -130, 0, 18),
})
local HeroDesc = text(Hero, {
	Text = HERO_IDLE_DESC,
	TextSize = 11, TextColor3 = Theme.Mist, TextWrapped = true, TextTruncate = Enum.TextTruncate.None,
	TextYAlignment = Enum.TextYAlignment.Top,
	Position = UDim2.new(0, 62, 0, 30), Size = UDim2.new(1, -130, 0, 28),
})
local setHeroSwitch = makeSwitch(Hero, 44, 24, -14)
local HeroHit = new("TextButton", {
	Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, Text = "", AutoButtonColor = false,
}, Hero)
pressFeedback(HeroHit, Hero, 0.4, 0)
Hero.ClipsDescendants = true
local HeroGlow = new("Frame", {
	Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, BorderSizePixel = 0,
}, Hero)
round(HeroGlow, UDim.new(0, 12))
local HeroGlowStroke = outline(HeroGlow, Theme.Aura, 2, 1)
local HeroPulses = {}
for i = 1, 2 do
	local ring = new("Frame", {
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.new(0, 33, 0.5, 0),
		Size = UDim2.fromOffset(34, 34),
		BackgroundTransparency = 1,
		BorderSizePixel = 0,
	}, Hero)
	round(ring, UDim.new(1, 0))
	HeroPulses[i] = {frame = ring, stroke = outline(ring, Theme.Aura, 1.5, 1)}
end
HeroHit.InputBegan:Connect(function(input)
	if isPress(input) then Fx.ripple(Hero, input.Position, Theme.Aura, 0.82) end
end)

local TargetCard = makeCard(MainContent, 74, 90)

local InputRow = new("Frame", {
	Position = UDim2.new(0, 0, 0, 0),
	Size = UDim2.new(1, 0, 0, 46),
	BackgroundTransparency = 1,
	Active = true,
}, TargetCard)
addDivider(InputRow)

local InputWell = new("Frame", {
	Position = UDim2.new(0, 6, 0, 5),
	Size = UDim2.new(1, -12, 0, 36),
	BackgroundColor3 = Theme.Ink,
	BorderSizePixel = 0,
}, InputRow)
round(InputWell, UDim.new(0, 9))
local InputStroke = outline(InputWell, Theme.Steel, 1, 0)

text(InputWell, {
	Text = "@", Font = FONT_BOLD, TextSize = 15, TextColor3 = Theme.Aura,
	Position = UDim2.new(0, 11, 0, 0), Size = UDim2.new(0, 16, 1, 0),
})

local UserBox = new("TextBox", {
	Position = UDim2.new(0, 28, 0, 0),
	Size = UDim2.new(1, -58, 1, 0),
	BackgroundTransparency = 1,
	Text = "",
	PlaceholderText = "username or display name",
	PlaceholderColor3 = Theme.Mist,
	Font = FONT_MEDIUM,
	TextSize = 13,
	TextColor3 = Theme.Silver,
	TextXAlignment = Enum.TextXAlignment.Left,
	ClearTextOnFocus = false,
}, InputWell)

local ClearBtn = new("TextButton", {
	AnchorPoint = Vector2.new(1, 0.5),
	Position = UDim2.new(1, -8, 0.5, 0),
	Size = UDim2.fromOffset(20, 20),
	BackgroundColor3 = Theme.Steel,
	BorderSizePixel = 0,
	AutoButtonColor = false,
	Visible = false,
	Text = "",
}, InputWell)
round(ClearBtn, UDim.new(1, 0))
bar(ClearBtn, 9, 2, 45)
bar(ClearBtn, 9, 2, -45)

local MatchRow = new("Frame", {
	Position = UDim2.new(0, 0, 0, 46),
	Size = UDim2.new(1, 0, 0, 42),
	BackgroundTransparency = 1,
	Active = true,
}, TargetCard)
local MatchTitle = text(MatchRow, {
	Text = "No target", Font = FONT_MEDIUM, TextSize = 13,
	Position = UDim2.new(0, 6, 0, 4), Size = UDim2.new(1, -56, 0, 18),
})
local MatchDesc = text(MatchRow, {
	Text = "Type a username above", TextSize = 11, TextColor3 = Theme.Mist,
	Position = UDim2.new(0, 6, 0, 22), Size = UDim2.new(1, -56, 0, 14),
})
local MatchAvatar = new("Frame", {
	AnchorPoint = Vector2.new(1, 0.5),
	Position = UDim2.new(1, -6, 0.5, 0),
	Size = UDim2.fromOffset(34, 34),
	BackgroundColor3 = Theme.Steel,
	BorderSizePixel = 0,
}, MatchRow)
round(MatchAvatar, UDim.new(1, 0))
local MatchAvatarStroke = outline(MatchAvatar, Theme.Silver, 1.5, 1)
local MatchInitial = text(MatchAvatar, {
	Text = "?", Font = FONT_BOLD, TextSize = 13, TextColor3 = Theme.Mist,
	TextXAlignment = Enum.TextXAlignment.Center, Size = UDim2.fromScale(1, 1),
})
local MatchImage = new("ImageLabel", {
	Size = UDim2.fromScale(1, 1),
	BackgroundTransparency = 1,
	ImageTransparency = 1,
	ScaleType = Enum.ScaleType.Crop,
}, MatchAvatar)
round(MatchImage, UDim.new(1, 0))
local matchShownId = nil

text(MainContent, {
	Text = "POSITION MODE", Font = FONT_BOLD, TextSize = 9, TextColor3 = Theme.Mist,
	Position = UDim2.new(0, 2, 0, 166), Size = UDim2.new(1, -4, 0, 12),
})
local setModeVisual, ModeTrack
local setModeFromUi
setModeVisual, ModeTrack = makeSegmented(MainContent, UDim2.new(0, 0, 0, 180), UDim2.new(1, 0, 0, 32), {"Behind", "Front", "Orbit", "Up", "Down", "Mimic"}, 9, function(index)
	setModeFromUi(MODE_ORDER[index])
end)

local TargetsCardTop = makeCard(TargetsContent, 0, 94)
TargetsCardTop.ClipsDescendants = false
local AutoHit, setAutoSwitch = makeToggleRow(TargetsCardTop, 0, "Auto target", "Picks a target for you automatically", true)
text(TargetsCardTop, {
	Text = "PICK MODE (WHEN AUTO IS ON)", Font = FONT_BOLD, TextSize = 8, TextColor3 = Theme.Mist,
	Position = UDim2.new(0, 8, 0, 48), Size = UDim2.new(1, -16, 0, 10),
})
local setPickVisual
setPickVisual = makeSegmented(TargetsCardTop, UDim2.new(0, 6, 0, 59), UDim2.new(1, -12, 0, 28), {"Random", "Weakest"}, 11, function(index)
	cfg.pick = PICK_ORDER[index]
	setPickVisual(index)
	Store.queue()
	uiTabSound()
	if cfg.auto and Active then acquireTarget(true) end
end)

local ListCard = makeCard(TargetsContent, 100, 106)
local List = makeScroller(ListCard)
new("UIPadding", {
	PaddingTop = UDim.new(0, 4), PaddingBottom = UDim.new(0, 4),
	PaddingLeft = UDim.new(0, 2), PaddingRight = UDim.new(0, 6),
}, List)
new("UIListLayout", {Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.LayoutOrder}, List)

local thumbCache = {}
local thumbWaiting = {}

local function loadThumb(userId, callback)
	local cached = thumbCache[userId]
	if cached then
		callback(cached)
		return
	end
	if thumbWaiting[userId] then
		table.insert(thumbWaiting[userId], callback)
		return
	end
	thumbWaiting[userId] = {callback}
	task.spawn(function()
		local ok, content = pcall(function()
			return Players:GetUserThumbnailAsync(userId, Enum.ThumbnailType.HeadShot, Enum.ThumbnailSize.Size100x100)
		end)
		local waiting = thumbWaiting[userId]
		thumbWaiting[userId] = nil
		if ok and content and running then
			thumbCache[userId] = content
			for _, waitingCallback in ipairs(waiting) do
				pcall(waitingCallback, content)
			end
		end
	end)
end

local rowEntries = {}

local function currentPlayer()
	local current = Target
	if not Active and not cfg.auto then current = findPlayer(UserBox.Text) end
	return current
end

local function styleRow(entry, isCurrent)
	local isChecked = isCurrent
	entry.current = isCurrent
	entry.base = isCurrent and 0.2 or 0.65
	tween(entry.row, 0.15, {BackgroundTransparency = entry.base})
	entry.rowStroke.Transparency = isCurrent and 0.35 or 1
	entry.avatar.BackgroundColor3 = isCurrent and Theme.Silver or Theme.Ink
	entry.initial.TextColor3 = isCurrent and Theme.Ink or Theme.Silver
	entry.check.BackgroundColor3 = isChecked and Theme.Silver or Theme.Ink
	entry.checkStroke.Color = isChecked and Theme.Silver or Theme.Mist
	entry.dot.Visible = isChecked
end

local function makeRow(p)
	local entry = {player = p, base = 0.65}
	local row = new("TextButton", {
		Name = "Row",
		ClipsDescendants = true,
		Size = UDim2.new(1, 0, 0, 38),
		BackgroundColor3 = Theme.Steel,
		BackgroundTransparency = 1,
		BorderSizePixel = 0,
		AutoButtonColor = false,
		Text = "",
	}, List)
	round(row, UDim.new(0, 9))
	entry.row = row
	entry.rowStroke = outline(row, Theme.Silver, 1, 1)

	local avatar = new("Frame", {
		AnchorPoint = Vector2.new(0, 0.5),
		Position = UDim2.new(0, 6, 0.5, 0),
		Size = UDim2.fromOffset(30, 30),
		BackgroundColor3 = Theme.Ink,
		BorderSizePixel = 0,
	}, row)
	round(avatar, UDim.new(1, 0))
	entry.avatar = avatar
	entry.initial = text(avatar, {
		Text = string.upper(string.sub(p.DisplayName, 1, 1)), Font = FONT_BOLD, TextSize = 13,
		TextXAlignment = Enum.TextXAlignment.Center, Size = UDim2.fromScale(1, 1),
	})
	local image = new("ImageLabel", {
		Size = UDim2.fromScale(1, 1),
		BackgroundTransparency = 1,
		ImageTransparency = 1,
		ScaleType = Enum.ScaleType.Crop,
	}, avatar)
	round(image, UDim.new(1, 0))
	loadThumb(p.UserId, function(content)
		image.Image = content
		entry.initial.Visible = false
		tween(image, 0.25, {ImageTransparency = 0})
	end)

	text(row, {
		Text = p.DisplayName, Font = FONT_MEDIUM, TextSize = 12,
		Position = UDim2.new(0, 44, 0, 4), Size = UDim2.new(1, -82, 0, 16),
	})
	text(row, {
		Text = "@" .. p.Name, TextSize = 10, TextColor3 = Theme.Mist,
		Position = UDim2.new(0, 44, 0, 20), Size = UDim2.new(1, -82, 0, 13),
	})

	local check = new("TextButton", {
		AnchorPoint = Vector2.new(1, 0.5),
		Position = UDim2.new(1, -8, 0.5, 0),
		Size = UDim2.fromOffset(22, 22),
		BackgroundColor3 = Theme.Ink,
		BorderSizePixel = 0,
		AutoButtonColor = false,
		Text = "",
	}, row)
	round(check, UDim.new(1, 0))
	entry.check = check
	entry.checkStroke = outline(check, Theme.Mist, 1.5, 0)
	entry.dot = new("Frame", {
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.fromScale(0.5, 0.5),
		Size = UDim2.fromOffset(8, 8),
		BackgroundColor3 = Theme.Ink,
		BorderSizePixel = 0,
		Visible = false,
	}, check)
	round(entry.dot, UDim.new(1, 0))

	check.MouseEnter:Connect(function()
		tween(entry.checkStroke, 0.15, {Color = Theme.Silver})
	end)
	check.MouseLeave:Connect(function()
		tween(entry.checkStroke, 0.2, {Color = entry.current and Theme.Silver or Theme.Mist})
	end)
	check.Activated:Connect(function()
		UserBox.Text = p.Name
		if cfg.auto then
			cfg.auto = false
			setAutoSwitch(false)
		end
		if Active then
			Target = p
			updateHero()
		end
		uiTabSound()
		refreshMatch()
	end)

	for _, child in ipairs(row:GetChildren()) do
		if child:IsA("TextLabel") then
			local goal = child.TextTransparency
			child.TextTransparency = 1
			tween(child, 0.35, {TextTransparency = goal})
		end
	end

	return entry
end

local ConfigCard = makeCard(ConfigContent, 0, 206)
local ConfigScroll = makeScroller(ConfigCard, 684)
new("UIPadding", {PaddingRight = UDim.new(0, 6)}, ConfigScroll)

local setDistanceUi = makeInputRow(ConfigScroll, 0, "Distance (studs)", cfg.distance, true, function(v)
	cfg.distance = v
	Store.queue()
end, "Negative = left in Mimic")
local setHeightUi = makeInputRow(ConfigScroll, 44, "Height (studs)", cfg.height, true, function(v)
	cfg.height = v
	Store.queue()
end)
local setOrbitUi = makeInputRow(ConfigScroll, 88, "Orbit speed", cfg.orbitSpeed, true, function(v)
	cfg.orbitSpeed = v
	Store.queue()
end)
local setLeadUi = makeInputRow(ConfigScroll, 132, "Prediction (sec)", cfg.lead, true, function(v)
	cfg.lead = v
	Store.queue()
end, "Seconds ahead, -1 = auto from ping")
local setVoidDepthUi = makeInputRow(ConfigScroll, 176, "Void depth (studs)", cfg.voidDepth, true, function(v)
	cfg.voidDepth = v
	Store.queue()
end, "Studs fallen before damage")
local setVoidDamageUi = makeInputRow(ConfigScroll, 220, "Void damage (HP/s)", cfg.voidDamage, true, function(v)
	cfg.voidDamage = v
	Store.queue()
end, "HP/sec, 0 = no damage")
local CopyChatHit, setCopyChatSwitch = makeToggleRow(ConfigScroll, 264, "Copy chat", "Mimic mode: repeat their chat", true)
local SoundHit, setSoundSwitch = makeToggleRow(ConfigScroll, 308, "UI sounds", "Click and switch sounds", true)
local AnimHit, setAnimSwitch = makeToggleRow(ConfigScroll, 352, "No animation", "Freeze your pose while following", true)
local ClearHit, setClearSwitch = makeToggleRow(ConfigScroll, 396, "Clear nearby parts", "Hide parts within 5 studs", true)
local GhostHit, setGhostSwitch = makeToggleRow(ConfigScroll, 440, "Show my avatar", "Sync only: copy of you on your screen", true)
local SyncHit, setSyncSwitch = makeToggleRow(ConfigScroll, 484, "Sync mode", "Desync follow (needs executor support)", true)
local VoidHit, setVoidSwitch = makeToggleRow(ConfigScroll, 528, "Anti void", "Void hurts you but never kills", false)
text(ConfigScroll, {
	Text = "Re-picks or re-applies your target right now", TextSize = 10, TextColor3 = Theme.Mist,
	TextWrapped = true, TextXAlignment = Enum.TextXAlignment.Center,
	Position = UDim2.new(0, 6, 0, 572), Size = UDim2.new(1, -12, 0, 13),
})
makeActionButton(ConfigScroll, 586, "RETARGET NOW", function()
	uiTabSound()
	if cfg.auto then
		acquireTarget(true)
	else
		local p = findPlayer(UserBox.Text)
		if p and Active then Target = p end
	end
	updateHero()
	refreshMatch()
end)
text(ConfigScroll, {
	Text = "Restores every setting above to its default", TextSize = 10, TextColor3 = Theme.Mist,
	TextWrapped = true, TextXAlignment = Enum.TextXAlignment.Center,
	Position = UDim2.new(0, 6, 0, 628), Size = UDim2.new(1, -12, 0, 13),
})
local resetConfig
local ResetBtn = makeActionButton(ConfigScroll, 642, "RESET CONFIG", function()
	uiTabSound()
	resetConfig()
end)

local Footer = new("Frame", {
	Name = "Footer",
	Position = UDim2.new(0, 0, 0, HEADER_H + TABS_H + BODY_H),
	Size = UDim2.fromOffset(WIN_W, FOOTER_H),
	BackgroundTransparency = 1,
	Active = true,
}, Window)
new("Frame", {
	Position = UDim2.new(0, 12, 0, 0), Size = UDim2.new(1, -24, 0, 1),
	BackgroundColor3 = Theme.Steel, BorderSizePixel = 0,
}, Footer)
local StatusDot = new("Frame", {
	AnchorPoint = Vector2.new(0, 0.5),
	Position = UDim2.new(0, 16, 0.5, 1),
	Size = UDim2.fromOffset(7, 7),
	BackgroundColor3 = Theme.Mist,
	BorderSizePixel = 0,
}, Footer)
round(StatusDot, UDim.new(1, 0))
local StatusText = text(Footer, {
	Text = "Idle", Font = FONT_MEDIUM, TextSize = 11, TextColor3 = Theme.Mist,
	Position = UDim2.new(0, 30, 0, 1), Size = UDim2.new(0.66, -30, 1, -1),
})
local TimerText = text(Footer, {
	Text = "00:00", Font = FONT_MEDIUM, TextSize = 11, TextColor3 = Theme.Mist,
	TextXAlignment = Enum.TextXAlignment.Right,
	Position = UDim2.new(0.66, 0, 0, 1), Size = UDim2.new(0.34, -16, 1, -1),
})

local BootFlash = new("Frame", {
	Size = UDim2.fromScale(1, 1), BackgroundColor3 = Theme.Aura, BackgroundTransparency = 0.7,
	BorderSizePixel = 0, ZIndex = 20,
}, Window)
round(BootFlash, UDim.new(0, 14))

local Shine = new("Frame", {
	Name = "Shine",
	AnchorPoint = Vector2.new(0.5, 0.5),
	Size = UDim2.fromOffset(54, FULL_H * 1.8),
	Position = UDim2.fromOffset(-120, FULL_H / 2),
	Rotation = 18,
	BackgroundColor3 = Color3.new(1, 1, 1),
	BorderSizePixel = 0,
	Visible = false,
	ZIndex = 12,
}, Window)
new("UIGradient", {
	Transparency = NumberSequence.new({
		NumberSequenceKeypoint.new(0, 1),
		NumberSequenceKeypoint.new(0.5, 0.93),
		NumberSequenceKeypoint.new(1, 1),
	}),
}, Shine)

local CloseVeil = new("Frame", {
	Size = UDim2.fromScale(1, 1), BackgroundColor3 = Theme.Ink, BackgroundTransparency = 1,
	BorderSizePixel = 0, ZIndex = 30, Visible = false,
}, Window)
round(CloseVeil, UDim.new(0, 14))

local denyToken = 0

local function shake(object)
	local base = object.Position
	task.spawn(function()
		for _, dx in ipairs({6, -6, 4, -4, 0}) do
			tween(object, 0.05, {Position = UDim2.new(base.X.Scale, base.X.Offset + dx, base.Y.Scale, base.Y.Offset)})
			task.wait(0.05)
		end
	end)
end

local function deny(message)
	denyToken = denyToken + 1
	local token = denyToken
	StatusText.Text = message
	tween(StatusText, 0.15, {TextColor3 = Theme.Silver})
	tween(InputStroke, 0.1, {Color = Theme.Silver})
	shake(InputWell)
	uiTabSound()
	task.delay(1.4, function()
		if denyToken ~= token or not running then return end
		if not Active then
			StatusText.Text = "Idle"
			tween(StatusText, 0.2, {TextColor3 = Theme.Mist})
		end
		if not UserBox:IsFocused() then
			tween(InputStroke, 0.25, {Color = Theme.Steel})
		end
	end)
end

updateHero = function()
	if Active then
		if Target then
			HeroDesc.Text = (cfg.auto and "Auto: " or (cfg.mode == "mimic" and "Mimicking " or "Following ")) .. Target.DisplayName .. " (@" .. Target.Name .. ")"
		else
			HeroDesc.Text = "Waiting for a player to follow"
		end
	else
		HeroDesc.Text = stopReason or HERO_IDLE_DESC
	end
end

setActive = function(state, p, reason)
	if state then
		Active = true
		Target = p
		if cfg.auto and not Target then acquireTarget(true) end
	else
		Active = false
		Target = nil
		avoiding = false
		unpark(getRoot(localplayer.Character))
		releasePlatform()
		if didSit then standUp() end
	end
	stopReason = (not state) and reason or nil
	followStart = tick()
	TimerText.Text = "00:00"
	setHeroSwitch(state)
	HeroGradient.Enabled = state
	HeroArcGrad.Enabled = state
	tween(HeroStroke, 0.25, {Thickness = state and 1.8 or 1, Color = state and Color3.new(1, 1, 1) or Theme.Steel})
	tween(Hero, 0.25, {BackgroundColor3 = state and Theme.Lit or Theme.Ink})
	tween(HeroArcStroke, 0.25, {Transparency = state and 0 or 1})
	tween(HeroDot, 0.25, {
		BackgroundColor3 = state and Theme.Aura or Theme.Mist,
		Size = state and UDim2.fromOffset(12, 12) or UDim2.fromOffset(10, 10),
	})
	StatusText.Text = state and (useSync() and "Active | Sync" or "Active") or (reason and "Stopped" or "Idle")
	tween(StatusText, 0.2, {TextColor3 = state and Theme.Silver or Theme.Mist})
	tween(StatusDot, 0.2, {BackgroundColor3 = state and Theme.Aura or Theme.Mist})
	updateHero()
	refreshList()
end

refreshList = function()
	if not List.Parent then return end
	local current = currentPlayer()
	local others = {}
	for _, p in ipairs(Players:GetPlayers()) do
		if p ~= localplayer then table.insert(others, p) end
	end
	table.sort(others, function(a, b)
		return a.DisplayName:lower() < b.DisplayName:lower()
	end)
	local present = {}
	for index, p in ipairs(others) do
		present[p] = true
		local entry = rowEntries[p]
		if not entry then
			entry = makeRow(p)
			rowEntries[p] = entry
		end
		entry.row.LayoutOrder = index
		styleRow(entry, p == current)
	end
	for p, entry in pairs(rowEntries) do
		if not present[p] then
			entry.row:Destroy()
			rowEntries[p] = nil
		end
	end
	local empty = List:FindFirstChild("Empty")
	if #others == 0 then
		if not empty then
			text(List, {
				Name = "Empty", Text = "No other players in this server", TextSize = 12, TextColor3 = Theme.Mist,
				TextXAlignment = Enum.TextXAlignment.Center, Size = UDim2.new(1, 0, 0, 30),
			})
		end
	elseif empty then
		empty:Destroy()
	end
end

refreshMatch = function()
	local q = trim(UserBox.Text)
	ClearBtn.Visible = q ~= ""
	local p
	if cfg.auto then
		p = Target
		MatchTitle.Text = p and p.DisplayName or "Auto target"
		MatchDesc.Text = p and ("@" .. p.Name) or ("Picks a " .. cfg.pick .. " player")
	else
		p = findPlayer(q)
		if q == "" then
			MatchTitle.Text = "No target"
			MatchDesc.Text = "Type a username above"
		elseif p then
			MatchTitle.Text = p.DisplayName
			MatchDesc.Text = "@" .. p.Name
		else
			MatchTitle.Text = "No match"
			MatchDesc.Text = "Nobody here matches \"" .. q .. "\""
		end
	end
	MatchInitial.Text = p and string.upper(string.sub(p.DisplayName, 1, 1)) or "?"
	tween(MatchAvatar, 0.2, {BackgroundColor3 = p and Theme.Silver or Theme.Steel})
	tween(MatchInitial, 0.2, {TextColor3 = p and Theme.Ink or Theme.Mist})
	tween(MatchAvatarStroke, 0.2, {Transparency = p and 0.35 or 1})
	if p then
		local id = p.UserId
		matchShownId = id
		local cached = thumbCache[id]
		if cached then
			MatchImage.Image = cached
			MatchImage.ImageTransparency = 0
			MatchInitial.Visible = false
		else
			MatchImage.ImageTransparency = 1
			MatchInitial.Visible = true
			loadThumb(id, function(content)
				if matchShownId == id then
					MatchImage.Image = content
					tween(MatchImage, 0.25, {ImageTransparency = 0})
					MatchInitial.Visible = false
				end
			end)
		end
	else
		matchShownId = nil
		MatchImage.ImageTransparency = 1
		MatchInitial.Visible = true
	end
	tween(MatchTitle, 0.2, {TextColor3 = (p or q == "" or cfg.auto) and Theme.Silver or Theme.Mist})
	refreshList()
end

setTargetBox = function(p)
	if p and UserBox.Text ~= p.Name then UserBox.Text = p.Name end
end

local function setAuto(state)
	cfg.auto = state
	setAutoSwitch(state)
	if Active then
		if state then
			acquireTarget(true)
		else
			local p = findPlayer(UserBox.Text)
			if p then Target = p end
		end
	end
	updateHero()
	refreshMatch()
end

local function setMode(mode)
	cfg.mode = mode
	for index, name in ipairs(MODE_ORDER) do
		if name == mode then setModeVisual(index) end
	end
	if mode ~= "up" and mode ~= "down" then releasePlatform() end
	updateHero()
end

setModeFromUi = function(mode)
	uiTabSound()
	setMode(mode)
	Store.queue()
end

local function toggleFollow()
	if Active then
		setActive(false)
		uiToggleSound(false)
		return
	end
	local p
	if cfg.auto then
		p = acquireTarget(true)
		if not p then
			deny("No players to follow")
			return
		end
	else
		p = findPlayer(UserBox.Text)
		if not p then
			deny("Enter a valid username")
			return
		end
	end
	setActive(true, p)
	uiToggleSound(true)
	playSfx(SFX.Ping, {Volume = 0.35, Speed = 1.2})
end

HeroHit.Activated:Connect(toggleFollow)

UserBox:GetPropertyChangedSignal("Text"):Connect(refreshMatch)
UserBox.Focused:Connect(function()
	tween(InputStroke, 0.2, {Color = Theme.Silver})
end)
UserBox.FocusLost:Connect(function(enterPressed)
	tween(InputStroke, 0.2, {Color = Theme.Steel})
	if not enterPressed then return end
	if cfg.auto then setAuto(false) end
	local p = findPlayer(UserBox.Text)
	if not p then
		deny("Enter a valid username")
		return
	end
	if not Active or Target ~= p then
		setActive(true, p)
		uiToggleSound(true)
	end
end)
ClearBtn.Activated:Connect(function()
	UserBox.Text = ""
	uiTabSound()
end)

AutoHit.Activated:Connect(function()
	setAuto(not cfg.auto)
	uiToggleSound(cfg.auto)
end)

SoundHit.Activated:Connect(function()
	MasterVolume = (MasterVolume > 0) and 0 or 1
	setSoundSwitch(MasterVolume > 0)
	uiToggleSound(MasterVolume > 0)
	Store.queue()
end)
AnimHit.Activated:Connect(function()
	cfg.noAnim = not cfg.noAnim
	setAnimSwitch(cfg.noAnim)
	uiToggleSound(cfg.noAnim)
	Store.queue()
end)
ClearHit.Activated:Connect(function()
	cfg.clearNearby = not cfg.clearNearby
	setClearSwitch(cfg.clearNearby)
	uiToggleSound(cfg.clearNearby)
	Store.queue()
end)
GhostHit.Activated:Connect(function()
	cfg.ghost = not cfg.ghost
	setGhostSwitch(cfg.ghost)
	uiToggleSound(cfg.ghost)
	Store.queue()
end)
SyncHit.Activated:Connect(function()
	syncFailed = false
	cfg.sync = not cfg.sync
	setSyncSwitch(cfg.sync)
	uiToggleSound(cfg.sync)
	Store.queue()
end)
VoidHit.Activated:Connect(function()
	cfg.antivoid = not cfg.antivoid
	setVoidSwitch(cfg.antivoid)
	uiToggleSound(cfg.antivoid)
	Store.queue()
end)

CopyChatHit.Activated:Connect(function()
	cfg.copyChat = not cfg.copyChat
	setCopyChatSwitch(cfg.copyChat)
	uiToggleSound(cfg.copyChat)
	Store.queue()
end)

local function syncConfigUi(instant)
	setDistanceUi(cfg.distance)
	setHeightUi(cfg.height)
	setOrbitUi(cfg.orbitSpeed)
	setLeadUi(cfg.lead)
	setVoidDepthUi(cfg.voidDepth)
	setVoidDamageUi(cfg.voidDamage)
	setCopyChatSwitch(cfg.copyChat, instant)
	setSoundSwitch(MasterVolume > 0, instant)
	setAnimSwitch(cfg.noAnim, instant)
	setClearSwitch(cfg.clearNearby, instant)
	setGhostSwitch(cfg.ghost, instant)
	setSyncSwitch(cfg.sync, instant)
	setVoidSwitch(cfg.antivoid, instant)
	setPickVisual(Store.indexOf(PICK_ORDER, cfg.pick) or 1, instant)
	setModeVisual(Store.indexOf(MODE_ORDER, cfg.mode) or 1, instant)
end

local resetToken = 0
resetConfig = function()
	Store.apply(DEFAULTS)
	setMode(cfg.mode)
	syncConfigUi(false)
	Store.write()
	resetToken = resetToken + 1
	local token = resetToken
	ResetBtn.Text = "CONFIG RESET"
	task.delay(1.2, function()
		if token == resetToken and ResetBtn.Parent then ResetBtn.Text = "RESET CONFIG" end
	end)
end

setHeroSwitch(false, true)
setAutoSwitch(false, true)
syncConfigUi(true)
setTabVisual(1, true)

track(Players.PlayerAdded:Connect(function()
	task.defer(refreshMatch)
end))
track(Players.PlayerRemoving:Connect(function(p)
	selected[p] = nil
	if Primary == p then Primary = nil end
	if Active and Target == p then
		if not autoSwitch() then
			Target = nil
			updateHero()
		end
	end
	task.defer(refreshMatch)
end))

local childBase = {}
local function staggerIn(page, delay0)
	local i = 0
	for _, child in ipairs(page:GetChildren()) do
		if child:IsA("GuiObject") then
			i = i + 1
			local base = childBase[child]
			if not base then
				base = child.Position
				childBase[child] = base
			end
			child.Position = base + UDim2.fromOffset(0, 14)
			task.delay((delay0 or 0) + 0.045 * i, function()
				if child.Parent then
					tween(child, 0.34, {Position = base}, Enum.EasingStyle.Back)
				end
			end)
		end
	end
end

local function tabIndex(name)
	for i, tabName in ipairs(TAB_ORDER) do
		if tabName == name then return i end
	end
	return 1
end

selectTab = function(name)
	if CurrentTab == name or not TabPages[name] then return end
	local fromIndex, toIndex = tabIndex(CurrentTab), tabIndex(name)
	local outgoing, incoming = TabPages[CurrentTab], TabPages[name]
	CurrentTab = name
	uiTabSound()
	outgoing.Visible = false
	incoming.Position = UDim2.new(0, toIndex > fromIndex and 16 or -16, 0, 0)
	incoming.Visible = true
	tween(incoming, 0.22, {Position = UDim2.new(0, 0, 0, 0)})
	staggerIn(incoming)
	setTabVisual(toIndex)
	if name == "Targets" then refreshList() end
end

DragArea.InputBegan:Connect(function(input)
	if not isPress(input) then return end
	local startPos = Window.Position
	local startX, startY = input.Position.X, input.Position.Y
	beginDrag(input, function(position)
		local screen = ScreenGui.AbsoluteSize
		local x = math.clamp(startPos.X.Offset + (position.X - startX), 48 - screen.X / 2, screen.X / 2 - 48)
		local y = math.clamp(startPos.Y.Offset + (position.Y - startY), 0, math.max(screen.Y - HEADER_H, 0))
		Window.Position = UDim2.new(0.5, x, 0, y)
	end, function()
		tween(WinScale, 0.2, {Scale = 1}, Enum.EasingStyle.Back)
		tween(WinStroke, 0.2, {Thickness = 1.5})
	end)
	tween(WinScale, 0.15, {Scale = 1.025})
	tween(WinStroke, 0.15, {Thickness = 2.5})
end)

local minimizeToken = 0
MinBtn.Activated:Connect(function()
	IsMinimized = not IsMinimized
	uiToggleSound(not IsMinimized)
	minimizeToken = minimizeToken + 1
	local token = minimizeToken
	if IsMinimized then
		HeaderLineBox.Visible = false
		tween(Window, 0.28, {Size = UDim2.fromOffset(MIN_W, HEADER_H)})
		tween(MinBarV, 0.2, {BackgroundTransparency = 0})
		task.delay(0.3, function()
			if minimizeToken == token then
				TabsArea.Visible = false
				Body.Visible = false
				Footer.Visible = false
			end
		end)
	else
		HeaderLineBox.Visible = true
		TabsArea.Visible = true
		Body.Visible = true
		Footer.Visible = true
		tween(Window, 0.32, {Size = UDim2.fromOffset(WIN_W, FULL_H)}, Enum.EasingStyle.Back)
		tween(MinBarV, 0.2, {BackgroundTransparency = 1})
	end
end)

local function shutdown()
	running = false
	Active = false
	Target = nil
	avoiding = false
	dropping = false
	if cfg.hidden then pcall(setHidden, false) end
	pcall(unpark)
	pcall(restoreAnimate)
	pcall(Mimic.clear)
	pcall(setVoidActive, false, getHumanoid(localplayer.Character))
	pcall(restoreAllNearby)
	pcall(ghostClear)
	pcall(ghostStop)
	pcall(function() RunService:UnbindFromRenderStep(followBind) end)
	pcall(Store.write)
	pcall(releasePlatform)
	if didSit then pcall(standUp) end
	for _, connection in ipairs(connections) do
		pcall(function() connection:Disconnect() end)
	end
	table.clear(connections)
	if healthCon then pcall(function() healthCon:Disconnect() end) end
	if floorCon then pcall(function() floorCon:Disconnect() end) end
	for _, part in ipairs(floors) do
		pcall(function() part:Destroy() end)
	end
	if destroyHeightOk then
		pcall(function() workspace.FallenPartsDestroyHeight = originalDestroyHeight end)
	end
	pcall(function() ScreenGui:Destroy() end)
	if genv.__FollowPlayerCleanup == shutdown then genv.__FollowPlayerCleanup = nil end
end
genv.__FollowPlayerCleanup = shutdown
local closing = false
CloseBtn.Activated:Connect(function()
	if closing then return end
	closing = true
	playSfx(SFX.Click, {Volume = 0.6, Speed = 0.6})
	CloseVeil.Visible = true
	tween(CloseVeil, 0.25, {BackgroundTransparency = 0})
	tween(WinScale, 0.3, {Scale = 0.8})
	task.delay(0.3, shutdown)
end)

local shownTarget, shownActive = nil, false
local fpsFrames, fpsTime, statClock = 0, 0, 0
local logoSpeed, logoRot = 28, 0

local function formatClock(seconds)
	seconds = math.max(0, math.floor(seconds))
	return string.format("%02d:%02d:%02d", math.floor(seconds / 3600), math.floor(seconds / 60) % 60, seconds % 60)
end

track(RunService.Heartbeat:Connect(function(dt)
	uiTime = uiTime + dt

	fpsFrames = fpsFrames + 1
	fpsTime = fpsTime + dt
	if fpsTime >= 1 then
		currentFps = fpsFrames
		fpsFrames = 0
		fpsTime = 0
		currentPing = getPing() or currentPing
		if Active then
			if useSync() then
				StatusText.Text = string.format("Active | Sync | %dms", currentPing)
			else
				StatusText.Text = string.format("Active | %dms | +%.2fs", currentPing, currentLead())
			end
		end
	end

	WinStrokeGrad.Rotation = (uiTime * (Active and 150 or 45)) % 360
	ScanGrad.Offset = Vector2.new(((uiTime * 0.7) % 2) - 1, 0)
	if Active then
		HeroGradient.Rotation = (uiTime * 120) % 360
		HeroArcGrad.Rotation = (uiTime * 240) % 360
		local elapsed = math.floor(tick() - followStart)
		TimerText.Text = string.format("%02d:%02d", math.floor(elapsed / 60) % 100, elapsed % 60)
	end

	LogoStroke.Transparency = Active and (0.25 + 0.3 * (0.5 + 0.5 * math.sin(uiTime * 6))) or 0.7

	logoSpeed = logoSpeed + ((Active and 240 or 28) - logoSpeed) * math.min(dt * 5, 1)
	logoRot = (logoRot + logoSpeed * dt) % 360
	LogoFrame.Rotation = 45 + logoRot
	if TitleGrad then
		TitleGrad.Offset = Vector2.new(((uiTime * (Active and 0.9 or 0.35)) % 2) - 1, 0)
	end

	if Active then
		local glow = 0.5 + 0.5 * math.sin(uiTime * 4)
		HeroGlowStroke.Transparency = 0.7 - 0.45 * glow
		StatusDot.Size = UDim2.fromOffset(7 + 2 * glow, 7 + 2 * glow)
		for i, pulse in ipairs(HeroPulses) do
			local phase = (uiTime * 0.9 + (i - 1) * 0.5) % 1
			local ringSize = 34 + phase * 28
			pulse.frame.Size = UDim2.fromOffset(ringSize, ringSize)
			pulse.stroke.Transparency = 1 - (1 - phase) * 0.7
		end
	else
		HeroGlowStroke.Transparency = 1
		StatusDot.Size = UDim2.fromOffset(7, 7)
		for _, pulse in ipairs(HeroPulses) do pulse.stroke.Transparency = 1 end
	end

	local shineLen = Active and 2.6 or 5
	local shineT = (uiTime % shineLen) / shineLen
	if shineT < 0.3 and not IsMinimized then
		Shine.Visible = true
		Shine.Position = UDim2.fromOffset(-60 + (shineT / 0.3) * (WIN_W + 120), FULL_H / 2)
	else
		Shine.Visible = false
	end

	if Target ~= shownTarget or Active ~= shownActive then
		shownTarget = Target
		shownActive = Active
		updateHero()
		if cfg.auto then refreshMatch() end
	end

	if IsMinimized then return end

	for _, e in ipairs(embers) do
		e.y = e.y - e.speed * dt * (Active and 2.2 or 1)
		if e.y < -6 then
			e.y = FULL_H + 6
			e.x = math.random(0, WIN_W)
		end
		e.frame.Position = UDim2.fromOffset(e.x + math.sin(uiTime * 1.3 + e.sway) * e.amp, e.y)
	end

end))

refreshMatch()
staggerIn(MainContent, 0.15)
TabsArea.Position = UDim2.new(0, 0, 0, HEADER_H - 12)
tween(TabsArea, 0.5, {Position = UDim2.new(0, 0, 0, HEADER_H)}, Enum.EasingStyle.Back)
Footer.Position = UDim2.new(0, 0, 0, HEADER_H + TABS_H + BODY_H + 14)
tween(Footer, 0.5, {Position = UDim2.new(0, 0, 0, HEADER_H + TABS_H + BODY_H)}, Enum.EasingStyle.Back)
tween(WinScale, 0.5, {Scale = 1}, Enum.EasingStyle.Back)
tween(BootFlash, 0.7, {BackgroundTransparency = 1})
task.delay(0.12, function() playSfx(SFX.Ping, {Volume = 0.4, Speed = 1.2}) end)

end
buildUI()
