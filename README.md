--!strict
-- 알 헌터 엔진 v4.2.0 — 단일 페이지

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local PathfindingService = game:GetService("PathfindingService")
local TeleportService = game:GetService("TeleportService")
local HttpService = game:GetService("HttpService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Lighting = game:GetService("Lighting")
local StarterGui = game:GetService("StarterGui")
local VirtualUser = game:GetService("VirtualUser")
local VirtualInputManager = game:GetService("VirtualInputManager")
local SoundService = game:GetService("SoundService")
local Workspace = game:GetService("Workspace")
local CoreGui = game:GetService("CoreGui")

local localPlayer = Players.LocalPlayer or Players.PlayerAdded:Wait()
local playerGui = localPlayer:WaitForChild("PlayerGui") :: PlayerGui

local previous = (_G :: any).__EggHunter
if previous and typeof(previous) == "table" and typeof(previous.Destroy) == "function" then
	pcall(previous.Destroy)
end

local Connections: { RBXScriptConnection } = {}
local function track<T>(conn: T & RBXScriptConnection): T
	table.insert(Connections, conn)
	return conn
end

-- ============================================================================
-- 1. 테마 / 기본값
-- ============================================================================

export type ThemeName = "Blue" | "Purple" | "Green" | "Red" | "Gold"
export type TargetMode = "HighestScore" | "Nearest" | "RarityFilter"
export type MovementMode = "Pathfind" | "MoveTo" | "SmoothTween" | "Instant"

local THEMES: { [ThemeName]: { Accent: Color3, Dim: Color3, Text: Color3 } } = {
	Blue = { Accent = Color3.fromRGB(88, 148, 235), Dim = Color3.fromRGB(52, 90, 168), Text = Color3.fromRGB(170, 205, 255) },
	Purple = { Accent = Color3.fromRGB(158, 118, 240), Dim = Color3.fromRGB(96, 70, 168), Text = Color3.fromRGB(210, 190, 255) },
	Green = { Accent = Color3.fromRGB(76, 200, 130), Dim = Color3.fromRGB(40, 128, 86), Text = Color3.fromRGB(170, 245, 200) },
	Red = { Accent = Color3.fromRGB(232, 92, 100), Dim = Color3.fromRGB(150, 52, 60), Text = Color3.fromRGB(255, 185, 190) },
	Gold = { Accent = Color3.fromRGB(232, 186, 74), Dim = Color3.fromRGB(154, 118, 36), Text = Color3.fromRGB(255, 228, 160) },
}

local RARITY_WEIGHTS: { [string]: number } = {
	Common = 10, Rare = 25, Epic = 60, Mythic = 150, Secret = 400, Cosmic = 900,
}
local MUTATION_MULTIPLIERS: { [string]: number } = {
	Normal = 1.0, Gold = 1.8, Rainbow = 3.0, Silver = 1.4, Rift = 2.75, Chaos = 2.5, Cosmic = 4.0,
}
local RARITY_COLORS: { [string]: Color3 } = {
	Common = Color3.fromRGB(198, 201, 208), Rare = Color3.fromRGB(104, 176, 255),
	Epic = Color3.fromRGB(184, 118, 255), Mythic = Color3.fromRGB(255, 96, 96),
	Secret = Color3.fromRGB(255, 128, 236), Cosmic = Color3.fromRGB(120, 255, 244),
}
local RARE_TIER: { [string]: boolean } = { Mythic = true, Secret = true, Cosmic = true }

local LABELS: { [string]: string } = {
	HighestScore = "최고가치 우선", Nearest = "최단거리 우선", RarityFilter = "희귀도 필터 우선",
	Pathfind = "경로탐색", MoveTo = "직선이동", SmoothTween = "부드러운 이동", Instant = "즉시이동",
	All = "전체", Common = "일반", Rare = "레어", Epic = "에픽", Mythic = "미식",
	Secret = "시크릿", Cosmic = "코스믹", Normal = "노멀", Gold = "골드", Rainbow = "레인보우",
	Silver = "실버", Rift = "균열", Chaos = "혼란",
	Idle = "대기", Stealing = "탈취 중", Returning = "기지 복귀 중", Farming = "파밍 중",
	Fleeing = "도주 중", Paused = "일시정지",
}
local function L(key: string): string
	return LABELS[key] or key
end

export type Config = {
	Theme: ThemeName,
	AutoSteal: boolean, AutoCarryReturn: boolean, AutoHatch: boolean, AutoUpgrade: boolean,
	AutoSell: boolean, AutoPlace: boolean, AutoRebirth: boolean, TurboPrompt: boolean,
	AutoEvade: boolean, AutoLookTarget: boolean, AutoJump: boolean, AntiCatch: boolean,
	AntiCatchSpeed: number, InstantSteal: boolean, TeleportSteps: number, StealRange: number,
	NightPause: boolean, HealthPause: boolean, HealthThreshold: number, RareStop: boolean,
	GodMode: boolean, FallGuard: boolean, FallThreshold: number, ReturnRadius: number,
	TargetMode: TargetMode, RarityFilter: string, MutationFilter: string, Blacklist: { string },
	MovementMode: MovementMode, TweenSpeed: number, Noclip: boolean, InfiniteJump: boolean,
	FlyEnabled: boolean, FlySpeed: number, CustomStatsEnabled: boolean, WalkSpeed: number,
	JumpPower: number, HipHeightEnabled: boolean, HipHeight: number,
	BaseCenter: Vector3, Waypoints: { { Name: string, Pos: Vector3 } },
	ThreatHud: boolean, EggEsp: boolean, PlayerEsp: boolean, TracerEsp: boolean,
	TracerLimit: number, Minimap: boolean, NotifyRare: boolean, AlertSound: boolean,
	OverheadTag: boolean, AdminTag: boolean, DisplayAmount: number,
	RobloxPlus: boolean, PlusPromo: boolean,
	ProximityGuard: boolean, ProximityRadius: number, AutoServerHop: boolean, HopAfter: number,
	ZoneCycle: boolean, ZoneCycleAfter: number,
	GuiScale: number, GuiOpacity: number, DragLocked: boolean, Keybind: string, SaveSlot: number,
	LoopInterval: number, EspRefreshInterval: number, EggContainerName: string,
	HatchKeywords: { string }, UpgradeKeywords: { string }, SellKeywords: { string },
	PlaceKeywords: { string }, RebirthKeywords: { string },
	AutoStealAll: boolean, AutoFarm: boolean, AutoFuse: boolean, AutoEquipBest: boolean,
	AutoCollect: boolean, AutoClaim: boolean, EggPredictor: boolean, FarmCycleAfter: number,
	FuseKeywords: { string }, EquipKeywords: { string }, CollectKeywords: { string }, ClaimKeywords: { string },
}

local DEFAULT: Config = {
	Theme = "Blue",
	AutoSteal = false, AutoCarryReturn = false, AutoHatch = false, AutoUpgrade = false,
	AutoSell = false, AutoPlace = false, AutoRebirth = false, TurboPrompt = true,
	AutoEvade = true, AutoLookTarget = true, AutoJump = false, AntiCatch = true,
	AntiCatchSpeed = 68, InstantSteal = false, TeleportSteps = 3, StealRange = 22,
	NightPause = true, HealthPause = true, HealthThreshold = 35, RareStop = false,
	GodMode = false, FallGuard = true, FallThreshold = -40, ReturnRadius = 10,
	TargetMode = "HighestScore", RarityFilter = "All", MutationFilter = "All", Blacklist = {},
	MovementMode = "Pathfind", TweenSpeed = 58, Noclip = false, InfiniteJump = false,
	FlyEnabled = false, FlySpeed = 64, CustomStatsEnabled = false, WalkSpeed = 30,
	JumpPower = 75, HipHeightEnabled = false, HipHeight = 3,
	BaseCenter = Vector3.new(0, 5, 0), Waypoints = {},
	ThreatHud = true, EggEsp = false, PlayerEsp = false, TracerEsp = false,
	TracerLimit = 12, Minimap = false, NotifyRare = true, AlertSound = true,
	OverheadTag = false, AdminTag = false, DisplayAmount = 0,
	RobloxPlus = false, PlusPromo = false,
	ProximityGuard = true, ProximityRadius = 30, AutoServerHop = false, HopAfter = 25,
	ZoneCycle = false, ZoneCycleAfter = 12,
	GuiScale = 1, GuiOpacity = 0.06, DragLocked = false, Keybind = "RightShift", SaveSlot = 1,
	LoopInterval = 0.14, EspRefreshInterval = 1.1, EggContainerName = "Eggs",
	HatchKeywords = { "hatch", "nở", "incubate", "부화" },
	UpgradeKeywords = { "upgrade", "treadmill", "train", "speed", "base", "업그레이드", "강화", "훈련" },
	SellKeywords = { "sell", "collect", "claim", "판매", "수령" },
	PlaceKeywords = { "place", "deposit", "put", "넣기", "보관", "놓기" },
	RebirthKeywords = { "rebirth", "prestige", "리버스", "환생", "재탄생" },
	AutoStealAll = false, AutoFarm = false, AutoFuse = false, AutoEquipBest = false,
	AutoCollect = false, AutoClaim = false, EggPredictor = false, FarmCycleAfter = 6,
	FuseKeywords = { "fuse", "combine", "merge", "합성", "조합" },
	EquipKeywords = { "equip", "best", "장착", "최고" },
	CollectKeywords = { "collect", "gather", "수집", "모으" },
	ClaimKeywords = { "claim", "reward", "수령", "보상" },
}

export type ScannedEgg = {
	Instance: Instance, Part: BasePart, Name: string, Rarity: string,
	Mutation: string, Score: number, Distance: number,
}

-- ============================================================================
-- 2. 설정 관리자
-- ============================================================================

local ConfigManager = {}
do
	local state: Config = table.clone(DEFAULT)
	for _, k in ipairs({
		"HatchKeywords", "UpgradeKeywords", "SellKeywords", "PlaceKeywords", "RebirthKeywords",
		"Blacklist", "Waypoints", "FuseKeywords", "EquipKeywords", "CollectKeywords", "ClaimKeywords",
	}) do
		;(state :: any)[k] = table.clone((DEFAULT :: any)[k])
	end

	local listeners: { (string) -> () } = {}

	function ConfigManager.Get(): Config
		return state
	end

	function ConfigManager.Set(key: string, value: any)
		if (state :: any)[key] == value then
			return
		end
		;(state :: any)[key] = value
		for _, cb in ipairs(listeners) do
			task.spawn(cb, key)
		end
	end

	function ConfigManager.Subscribe(cb: (string) -> ()): () -> ()
		table.insert(listeners, cb)
		return function()
			local idx = table.find(listeners, cb)
			if idx then
				table.remove(listeners, idx)
			end
		end
	end

	function ConfigManager.ResetAll()
		for key, value in pairs(DEFAULT) do
			if typeof(value) == "table" then
				ConfigManager.Set(key, table.clone(value))
			else
				ConfigManager.Set(key, value)
			end
		end
	end
end

-- ============================================================================
-- 3. 테마 관리자
-- ============================================================================

local ThemeManager = {}
do
	local targets: { { Obj: any, Prop: string, Kind: string } } = {}

	function ThemeManager.Current(): { Accent: Color3, Dim: Color3, Text: Color3 }
		return THEMES[ConfigManager.Get().Theme] or THEMES.Blue
	end

	function ThemeManager.Paint(obj: any, prop: string, kind: string)
		local theme = ThemeManager.Current()
		local color = if kind == "Dim" then theme.Dim elseif kind == "Text" then theme.Text else theme.Accent
		pcall(function()
			(obj :: any)[prop] = color
		end)
	end

	function ThemeManager.Register(obj: any, prop: string, kind: string)
		table.insert(targets, { Obj = obj, Prop = prop, Kind = kind })
		ThemeManager.Paint(obj, prop, kind)
	end

	function ThemeManager.Repaint()
		for _, entry in ipairs(targets) do
			if entry.Obj.Parent then
				ThemeManager.Paint(entry.Obj, entry.Prop, entry.Kind)
			end
		end
	end

	function ThemeManager.Apply(name: ThemeName)
		ConfigManager.Set("Theme", name)
		ThemeManager.Repaint()
	end
end

-- ============================================================================
-- 4. 통계 / 희귀 로그
-- ============================================================================

local Stats = { Stolen = 0, Failed = 0, RareSeen = 0, StartedAt = os.clock() }

local RareLog = {}
do
	local entries: { { Name: string, Rarity: string, At: string } } = {}
	local MAX = 30
	local listener: (() -> ())? = nil

	function RareLog.SetListener(cb: () -> ())
		listener = cb
	end

	function RareLog.Push(name: string, rarity: string)
		table.insert(entries, 1, { Name = name, Rarity = rarity, At = os.date("%H:%M:%S") })
		while #entries > MAX do
			table.remove(entries)
		end
		if listener then
			listener()
		end
	end

	function RareLog.All(): { { Name: string, Rarity: string, At: string } }
		return entries
	end

	function RareLog.Clear()
		table.clear(entries)
		if listener then
			listener()
		end
	end
end

-- ============================================================================
-- 5. 유틸
-- ============================================================================

local Util = {}
do
	local toastHolder: Frame? = nil
	local lastClickAt = 0

	function Util.BindToast(parent: Instance)
		local holder = Instance.new("Frame")
		holder.Name = "ToastHolder"
		holder.Size = UDim2.fromOffset(250, 320)
		holder.Position = UDim2.new(1, -258, 0, 92)
		holder.BackgroundTransparency = 1
		holder.ZIndex = 60
		holder.Parent = parent
		local layout = Instance.new("UIListLayout")
		layout.Padding = UDim.new(0, 4)
		layout.Parent = holder
		toastHolder = holder
	end

	function Util.Toast(text: string, color: Color3?)
		if not toastHolder then
			return
		end
		local box = Instance.new("TextLabel")
		box.Size = UDim2.new(1, 0, 0, 26)
		box.BackgroundColor3 = Color3.fromRGB(22, 25, 33)
		box.BackgroundTransparency = 0.08
		box.TextColor3 = color or Color3.fromRGB(232, 238, 248)
		box.Font = Enum.Font.GothamMedium
		box.TextSize = 11
		box.TextXAlignment = Enum.TextXAlignment.Left
		box.Text = "  " .. text
		box.ZIndex = 60
		box.Parent = toastHolder
		Instance.new("UICorner", box).CornerRadius = UDim.new(0, 5)
		task.delay(2.4, function()
			if box.Parent then
				TweenService:Create(box, TweenInfo.new(0.3), { BackgroundTransparency = 1, TextTransparency = 1 }):Play()
				task.wait(0.32)
				if box.Parent then
					box:Destroy()
				end
			end
		end)
	end

	function Util.Notify(title: string, text: string, dur: number?)
		pcall(function()
			StarterGui:SetCore("SendNotification", { Title = title, Text = text, Duration = dur or 3 })
		end)
	end

	local SOUNDS = {
		rare = "rbxassetid://9114023918",
		ok = "rbxassetid://6042053626",
		bad = "rbxassetid://6042053264",
	}

	function Util.Sound(kind: string)
		if not ConfigManager.Get().AlertSound then
			return
		end
		local id = SOUNDS[kind]
		if not id then
			return
		end
		local s = Instance.new("Sound")
		s.SoundId = id
		s.Volume = 0.4
		s.Parent = SoundService
		s:Play()
		task.delay(3, function()
			s:Destroy()
		end)
	end

	function Util.IsCarrying(): boolean
		local char = localPlayer.Character
		if not char then
			return false
		end
		for _, desc in ipairs(char:GetDescendants()) do
			local lower = string.lower(desc.Name)
			if string.find(lower, "egg", 1, true) or string.find(lower, "알", 1, true) then
				return true
			end
			if desc:GetAttribute("IsEgg") == true or desc:GetAttribute("EggName") ~= nil then
				return true
			end
		end
		return false
	end

	function Util.IsNight(): boolean
		local attr = Workspace:GetAttribute("Time") or Workspace:GetAttribute("ClockTime")
		if typeof(attr) == "number" then
			return (attr :: number) >= 18 or (attr :: number) <= 6
		end
		local clock = Lighting.ClockTime
		return clock >= 18 or clock <= 6
	end

	function Util.ClickButton(btn: GuiButton): boolean
		if typeof((firesignal :: any)) == "function" then
			if pcall(firesignal, btn.MouseButton1Click) then
				return true
			end
		end
		if typeof((getconnections :: any)) == "function" then
			local fired = false
			pcall(function()
				for _, conn in ipairs((getconnections :: any)(btn.MouseButton1Click)) do
					if typeof(conn) == "table" and conn.Fire then
						pcall(conn.Fire, conn)
						fired = true
					end
				end
			end)
			if fired then
				return true
			end
		end
		return pcall(function()
			local center = btn.AbsolutePosition + btn.AbsoluteSize * 0.5
			local cam = Workspace.CurrentCamera
			local vp = if cam then cam.ViewportSize else Vector2.new(1280, 720)
			if center.X < 0 or center.Y < 0 or center.X > vp.X or center.Y > vp.Y then
				return
			end
			VirtualInputManager:SendMouseButtonEvent(center.X, center.Y, 0, true, game, 0)
			task.wait(0.03)
			VirtualInputManager:SendMouseButtonEvent(center.X, center.Y, 0, false, game, 0)
		end)
	end

	function Util.ClickByKeywords(keywords: { string }): boolean
		if os.clock() - lastClickAt < 0.3 then
			return false
		end
		for _, desc in ipairs(playerGui:GetDescendants()) do
			if (desc:IsA("TextButton") or desc:IsA("ImageButton")) and desc.Visible then
				local hay = string.lower(desc.Name)
				if desc:IsA("TextButton") then
					hay ..= " " .. string.lower(desc.Text)
				end
				for _, kw in ipairs(keywords) do
					if string.find(hay, string.lower(kw), 1, true) then
						lastClickAt = os.clock()
						return Util.ClickButton(desc)
					end
				end
			end
		end
		return false
	end

	function Util.NearestPlayerInfo(): (number, string)
		local root = localPlayer.Character and localPlayer.Character:FindFirstChild("HumanoidRootPart")
		if not root or not root:IsA("BasePart") then
			return math.huge, "-"
		end
		local best, bestName = math.huge, "-"
		for _, plr in ipairs(Players:GetPlayers()) do
			if plr ~= localPlayer and plr.Character then
				local hrp = plr.Character:FindFirstChild("HumanoidRootPart")
				if hrp and hrp:IsA("BasePart") then
					local d = (hrp.Position - root.Position).Magnitude
					if d < best then
						best, bestName = d, plr.DisplayName
					end
				end
			end
		end
		return best, bestName
	end

	function Util.DebugId(inst: Instance): string
		local ok, id = pcall(function()
			return (inst :: any):GetDebugId()
		end)
		if ok and type(id) == "string" then
			return id
		end
		return tostring(inst)
	end
end

-- ============================================================================
-- 6. 이동
-- ============================================================================

local MovementController = {}
do
	local activeTween: Tween? = nil
	local waypoints: { PathWaypoint } = {}
	local waypointIdx = 1
	local lastPathTarget: Vector3? = nil
	local lastPathTime = 0
	local lastSamplePos: Vector3? = nil
	local lastSampleTime = 0
	local stuck = 0
	local lastSafe: Vector3? = nil
	local history: { Vector3 } = {}

	function MovementController.Root(): BasePart?
		local char = localPlayer.Character
		if not char then
			return nil
		end
		local hrp = char:FindFirstChild("HumanoidRootPart")
		return if hrp and hrp:IsA("BasePart") then hrp else nil
	end

	function MovementController.Humanoid(): Humanoid?
		local char = localPlayer.Character
		return if char then char:FindFirstChildOfClass("Humanoid") else nil
	end

	function MovementController.Alive(): boolean
		local hum = MovementController.Humanoid()
		return hum ~= nil and hum.Health > 0 and MovementController.Root() ~= nil
	end

	function MovementController.CancelTween()
		if activeTween then
			activeTween:Cancel()
			activeTween:Destroy()
			activeTween = nil
		end
	end

	function MovementController.LookAt(pos: Vector3)
		if not ConfigManager.Get().AutoLookTarget then
			return
		end
		local cam = Workspace.CurrentCamera
		local root = MovementController.Root()
		if not cam or not root then
			return
		end
		cam.CFrame = cam.CFrame:Lerp(CFrame.lookAt(cam.CFrame.Position, pos + Vector3.new(0, 1.5, 0)), 0.28)
	end

	function MovementController.ApplyStats()
		local cfg = ConfigManager.Get()
		if not cfg.CustomStatsEnabled then
			return
		end
		local hum = MovementController.Humanoid()
		if hum then
			hum.UseJumpPower = true
			hum.WalkSpeed = cfg.WalkSpeed
			hum.JumpPower = cfg.JumpPower
		end
	end

	function MovementController.SmoothMove(pos: Vector3)
		local root = MovementController.Root()
		if not root then
			return
		end
		local dest = pos + Vector3.new(0, 3, 0)
		local dist = (root.Position - dest).Magnitude
		if dist < 0.5 then
			return
		end
		MovementController.CancelTween()
		local duration = math.clamp(dist / math.max(10, ConfigManager.Get().TweenSpeed), 0.04, 1.4)
		activeTween = TweenService:Create(root, TweenInfo.new(duration, Enum.EasingStyle.Linear), { CFrame = CFrame.new(dest) })
		activeTween:Play()
	end

	function MovementController.Teleport(pos: Vector3, steps: number?, remember: boolean?)
		local root = MovementController.Root()
		if not root then
			return
		end
		if remember ~= false then
			table.insert(history, root.Position)
			while #history > 25 do
				table.remove(history, 1)
			end
		end
		MovementController.CancelTween()
		local hum = MovementController.Humanoid()
		if hum then
			hum:MoveTo(pos)
		end
		local count = math.max(1, math.floor(steps or 1))
		local dest = pos + Vector3.new(0, 3, 0)
		if count <= 1 then
			root.CFrame = CFrame.new(dest)
			return
		end
		local origin = root.Position
		for step = 1, count do
			local current = MovementController.Root()
			if not current then
				return
			end
			current.CFrame = CFrame.new(origin:Lerp(dest, step / count))
			task.wait(0.02)
		end
	end

	function MovementController.TeleportBack()
		local pos = table.remove(history)
		if pos then
			MovementController.Teleport(pos, 1, false)
			Util.Toast("이전 위치로 복귀")
		else
			Util.Toast("이동 기록 없음")
		end
	end

	function MovementController.LastSafe(): Vector3?
		return lastSafe
	end

	function MovementController.TickSafe()
		local root = MovementController.Root()
		if not root then
			return
		end
		local hum = MovementController.Humanoid()
		if hum and hum.Health > 0 and root.Position.Y > ConfigManager.Get().FallThreshold then
			lastSafe = root.Position
		end
	end

	function MovementController.FollowPath(target: Vector3)
		local root = MovementController.Root()
		local hum = MovementController.Humanoid()
		if not root or not hum then
			return
		end
		local now = os.clock()
		if now - lastSampleTime >= 0.75 then
			if lastSamplePos and (root.Position - lastSamplePos).Magnitude < 1.5 then
				stuck += 1
				hum.Jump = true
				if stuck >= 2 then
					waypoints = {}
					lastPathTime = 0
					stuck = 0
				end
			else
				stuck = 0
			end
			lastSamplePos = root.Position
			lastSampleTime = now
		end

		local recompute = #waypoints == 0 or now - lastPathTime > 0.5
			or lastPathTarget == nil or ((lastPathTarget :: Vector3) - target).Magnitude > 6

		if recompute then
			lastPathTime = now
			lastPathTarget = target
			local path = PathfindingService:CreatePath({
				AgentRadius = 2.4, AgentHeight = 5, AgentCanJump = true,
				AgentJumpHeight = math.max(7, ConfigManager.Get().JumpPower * 0.14), AgentMaxSlope = 45,
			})
			local ok = pcall(function()
				path:ComputeAsync(root.Position, target)
			end)
			if ok and path.Status == Enum.PathStatus.Success then
				waypoints = path:GetWaypoints()
				waypointIdx = 2
			else
				waypoints = {}
				hum:MoveTo(target)
				return
			end
		end

		while waypointIdx <= #waypoints do
			local wp = waypoints[waypointIdx]
			if wp.Action == Enum.PathWaypointAction.Jump then
				hum.Jump = true
			end
			hum:MoveTo(wp.Position)
			if (root.Position - wp.Position).Magnitude < 4.5 then
				waypointIdx += 1
			else
				break
			end
		end
	end

	function MovementController.NavigateTo(pos: Vector3, instant: boolean?)
		MovementController.ApplyStats()
		MovementController.LookAt(pos)
		local cfg = ConfigManager.Get()
		if instant or cfg.MovementMode == "Instant" then
			MovementController.Teleport(pos, cfg.TeleportSteps)
			return
		end
		if cfg.MovementMode == "SmoothTween" then
			MovementController.SmoothMove(pos)
		elseif cfg.MovementMode == "Pathfind" then
			MovementController.FollowPath(pos)
		else
			MovementController.CancelTween()
			local hum = MovementController.Humanoid()
			if hum then
				hum:MoveTo(pos)
			end
		end
	end

	function MovementController.ResetPath()
		waypoints = {}
		lastPathTime = 0
		lastPathTarget = nil
		MovementController.CancelTween()
	end
end

-- ============================================================================
-- 7. 비행
-- ============================================================================

local FlyController = {}
do
	local bv: BodyVelocity? = nil
	local bg: BodyGyro? = nil
	local conn: RBXScriptConnection? = nil
	local forward = false

	function FlyController.SetForward(held: boolean)
		forward = held
	end

	local function detach()
		if conn then
			conn:Disconnect()
			conn = nil
		end
		if bv then
			bv:Destroy()
			bv = nil
		end
		if bg then
			bg:Destroy()
			bg = nil
		end
		forward = false
	end

	function FlyController.Disable()
		detach()
	end

	function FlyController.Enable()
		detach()
		local root = MovementController.Root()
		if not root then
			return
		end
		local v = Instance.new("BodyVelocity")
		v.MaxForce = Vector3.new(1e5, 1e5, 1e5)
		v.Velocity = Vector3.zero
		v.Parent = root
		bv = v
		local g = Instance.new("BodyGyro")
		g.MaxTorque = Vector3.new(1e5, 1e5, 1e5)
		g.P = 2200
		g.Parent = root
		bg = g
		conn = RunService.RenderStepped:Connect(function()
			local current = MovementController.Root()
			local cam = Workspace.CurrentCamera
			if not current or not bv or not bg or not cam then
				return
			end
			local dir = Vector3.zero
			if UserInputService:IsKeyDown(Enum.KeyCode.W) then dir += cam.CFrame.LookVector end
			if UserInputService:IsKeyDown(Enum.KeyCode.S) then dir -= cam.CFrame.LookVector end
			if UserInputService:IsKeyDown(Enum.KeyCode.A) then dir -= cam.CFrame.RightVector end
			if UserInputService:IsKeyDown(Enum.KeyCode.D) then dir += cam.CFrame.RightVector end
			if UserInputService:IsKeyDown(Enum.KeyCode.Space) then dir += Vector3.yAxis end
			if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then dir -= Vector3.yAxis end
			if forward then dir += cam.CFrame.LookVector end
			bv.Velocity = if dir.Magnitude > 0 then dir.Unit * ConfigManager.Get().FlySpeed else Vector3.zero
			bg.CFrame = cam.CFrame
		end)
	end
end

-- ============================================================================
-- 8. 안전
-- ============================================================================

local SafetyController = {}
do
	local godThread: thread? = nil
	local godSaved: { MaxHealth: number }? = nil
	local savedHip: number? = nil

	function SafetyController.ApplyMovement(carrying: boolean, fleeing: boolean)
		local cfg = ConfigManager.Get()
		local hum = MovementController.Humanoid()
		if not hum then
			return
		end
		if fleeing then
			hum.WalkSpeed = math.max(hum.WalkSpeed, cfg.AntiCatchSpeed + 18)
			hum.JumpPower = math.max(hum.JumpPower, 135)
			hum.UseJumpPower = true
			return
		end
		if carrying and cfg.AntiCatch then
			hum.WalkSpeed = math.max(hum.WalkSpeed, cfg.AntiCatchSpeed)
			hum.JumpPower = math.max(hum.JumpPower, 115)
			hum.UseJumpPower = true
			return
		end
		if cfg.CustomStatsEnabled then
			hum.WalkSpeed = cfg.WalkSpeed
			hum.JumpPower = cfg.JumpPower
		else
			hum.WalkSpeed = 16
			hum.JumpPower = 50
		end
		hum.UseJumpPower = true
	end

	function SafetyController.StartGod()
		if godThread then
			return
		end
		local hum = MovementController.Humanoid()
		if hum then
			godSaved = { MaxHealth = hum.MaxHealth }
		end
		godThread = task.spawn(function()
			while ConfigManager.Get().GodMode do
				local current = MovementController.Humanoid()
				if current then
					current.MaxHealth = math.huge
					current.Health = math.huge
				end
				task.wait(0.35)
			end
			godThread = nil
		end)
	end

	function SafetyController.StopGod()
		if godThread then
			task.cancel(godThread)
			godThread = nil
		end
		local hum = MovementController.Humanoid()
		if hum then
			local maxHealth = if godSaved then godSaved.MaxHealth else 100
			hum.MaxHealth = maxHealth
			hum.Health = maxHealth
		end
		godSaved = nil
	end

	function SafetyController.ApplyHip()
		local cfg = ConfigManager.Get()
		local hum = MovementController.Humanoid()
		if not hum then
			return
		end
		if cfg.HipHeightEnabled then
			if savedHip == nil then
				savedHip = hum.HipHeight
			end
			hum.HipHeight = cfg.HipHeight
		elseif savedHip then
			hum.HipHeight = savedHip
			savedHip = nil
		end
	end
end

-- ============================================================================
-- 9. 스캐너
-- ============================================================================

local Scanner = {}
do
	local promptCache: { ProximityPrompt } = {}
	local promptTime = 0
	local seenRare: { [Instance]: boolean } = setmetatable({}, { __mode = "k" }) :: any
	local eggCache: { ScannedEgg } = {}
	local eggTime = -math.huge
	local lastFire = 0

	local function partOf(inst: Instance): BasePart?
		if inst:IsA("BasePart") then
			return inst
		end
		if inst:IsA("Model") then
			return inst.PrimaryPart or inst:FindFirstChildWhichIsA("BasePart", true)
		end
		return nil
	end

	local function isEggName(name: string): boolean
		local lower = string.lower(name)
		return string.find(lower, "egg", 1, true) ~= nil or string.find(lower, "알", 1, true) ~= nil
	end

	local function blacklisted(cfg: Config, name: string): boolean
		local lower = string.lower(name)
		for _, kw in ipairs(cfg.Blacklist) do
			if kw ~= "" and string.find(lower, string.lower(kw), 1, true) then
				return true
			end
		end
		return false
	end

	local function meta(inst: Instance): (string, string, number)
		local lower = string.lower(inst.Name)
		local rarity = "Common"
		for r in pairs(RARITY_WEIGHTS) do
			if string.find(lower, string.lower(r), 1, true) then
				rarity = r
				break
			end
		end
		local mutation = "Normal"
		for m in pairs(MUTATION_MULTIPLIERS) do
			if string.find(lower, string.lower(m), 1, true) then
				mutation = m
				break
			end
		end
		local aR = inst:GetAttribute("Rarity")
		if typeof(aR) == "string" and RARITY_WEIGHTS[aR :: string] then
			rarity = aR :: string
		end
		local aM = inst:GetAttribute("Mutation")
		if typeof(aM) == "string" and MUTATION_MULTIPLIERS[aM :: string] then
			mutation = aM :: string
		end
		local aV = inst:GetAttribute("IncomePerSec") or inst:GetAttribute("Value")
		local base = if typeof(aV) == "number" then aV :: number else (RARITY_WEIGHTS[rarity] or 10)
		return rarity, mutation, base * (MUTATION_MULTIPLIERS[mutation] or 1)
	end

	local function filtered(cfg: Config, rarity: string, mutation: string, name: string): boolean
		if blacklisted(cfg, name) then
			return false
		end
		if cfg.RarityFilter ~= "All" and rarity ~= cfg.RarityFilter then
			return false
		end
		if cfg.MutationFilter ~= "All" and mutation ~= cfg.MutationFilter then
			return false
		end
		return true
	end

	function Scanner.RefreshPrompts(force: boolean?)
		local now = os.clock()
		if not force and now - promptTime < 1.4 then
			return
		end
		promptTime = now
		table.clear(promptCache)
		for _, desc in ipairs(Workspace:GetDescendants()) do
			if desc:IsA("ProximityPrompt") and desc.Enabled then
				table.insert(promptCache, desc)
			end
		end
	end

	function Scanner.Invalidate()
		eggTime = -math.huge
	end

	function Scanner.Eggs(): { ScannedEgg }
		local now = os.clock()
		if now - eggTime < 0.2 then
			return eggCache
		end
		eggTime = now
		local root = MovementController.Root()
		if not root then
			eggCache = {}
			return eggCache
		end
		local cfg = ConfigManager.Get()
		local list: { ScannedEgg } = {}
		local pool: { Instance } = {}

		local container = Workspace:FindFirstChild(cfg.EggContainerName)
		if container then
			for _, child in ipairs(container:GetDescendants()) do
				if (child:IsA("Model") or child:IsA("BasePart"))
					and (isEggName(child.Name) or child:FindFirstChildWhichIsA("ProximityPrompt", true)) then
					table.insert(pool, child)
				end
			end
		else
			Scanner.RefreshPrompts(false)
			for _, child in ipairs(Workspace:GetChildren()) do
				if (child:IsA("Model") or child:IsA("BasePart"))
					and (isEggName(child.Name) or child:FindFirstChildWhichIsA("ProximityPrompt", true)) then
					table.insert(pool, child)
				end
			end
			for _, prompt in ipairs(promptCache) do
				local parent = prompt.Parent
				if parent then
					local holder = parent:FindFirstAncestorOfClass("Model") or parent
					if isEggName(holder.Name) or isEggName(parent.Name) then
						table.insert(pool, holder)
					end
				end
			end
		end

		local seen: { [Instance]: boolean } = {}
		for _, item in ipairs(pool) do
			if not seen[item] then
				seen[item] = true
				local part = partOf(item)
				if part and part.Parent then
					local rarity, mutation, score = meta(item)
					if filtered(cfg, rarity, mutation, item.Name) then
						table.insert(list, {
							Instance = item, Part = part, Name = item.Name, Rarity = rarity,
							Mutation = mutation, Score = score, Distance = (part.Position - root.Position).Magnitude,
						})
						if cfg.NotifyRare and RARE_TIER[rarity] and not seenRare[item] then
							seenRare[item] = true
							Stats.RareSeen += 1
							RareLog.Push(item.Name, rarity)
							Util.Toast(string.format("희귀 알: %s (%s)", item.Name, L(rarity)), RARITY_COLORS[rarity])
							Util.Sound("rare")
						end
					end
				end
			end
		end
		eggCache = list
		return list
	end

	function Scanner.Best(): ScannedEgg?
		local list = Scanner.Eggs()
		if #list == 0 then
			return nil
		end
		local mode = ConfigManager.Get().TargetMode
		local best: ScannedEgg? = nil
		local bestMetric = -math.huge
		for _, egg in ipairs(list) do
			local metric = if mode == "Nearest" then -egg.Distance
				elseif mode == "RarityFilter" then egg.Score * 1000 - egg.Distance * 0.1
				else egg.Score * 25 / math.max(2, egg.Distance)
			if metric > bestMetric then
				bestMetric = metric
				best = egg
			end
		end
		return best
	end

	function Scanner.Nearest(): ScannedEgg?
		local best: ScannedEgg? = nil
		local bestD = math.huge
		for _, egg in ipairs(Scanner.Eggs()) do
			if egg.Distance < bestD then
				bestD, best = egg.Distance, egg
			end
		end
		return best
	end

	local function matches(text: string, keywords: { string }): boolean
		local lower = string.lower(text)
		for _, kw in ipairs(keywords) do
			if string.find(lower, string.lower(kw), 1, true) then
				return true
			end
		end
		return false
	end

	function Scanner.FirePrompts(keywords: { string }?, range: number)
		local now = os.clock()
		if now - lastFire < 0.05 then
			return
		end
		lastFire = now
		local root = MovementController.Root()
		if not root then
			return
		end
		Scanner.RefreshPrompts(false)
		for _, desc in ipairs(promptCache) do
			if desc.Parent and desc.Enabled then
				local text = desc.ActionText .. " " .. desc.ObjectText .. " " .. desc.Name
				if keywords == nil or matches(text, keywords) then
					local holder = desc.Parent
					local part = if holder then partOf(holder) else nil
					if part and (part.Position - root.Position).Magnitude <= range then
						if typeof((fireproximityprompt :: any)) == "function" then
							pcall((fireproximityprompt :: any), desc)
						else
							pcall(function()
								desc:InputHoldBegin()
								task.wait(0.02)
								desc:InputHoldEnd()
							end)
						end
					end
				end
			end
		end
	end

	function Scanner.PromptOf(inst: Instance): ProximityPrompt?
		return inst:FindFirstChildWhichIsA("ProximityPrompt", true)
	end

	function Scanner.Zones(): { { Name: string, Center: Vector3, Count: number } }
		local buckets: { [string]: { Count: number, Sum: Vector3 } } = {}
		for _, egg in ipairs(Scanner.Eggs()) do
			local top = egg.Instance
			while top.Parent and top.Parent ~= Workspace do
				top = top.Parent
			end
			if top.Parent == Workspace then
				local entry = buckets[top.Name]
				if not entry then
					entry = { Count = 0, Sum = Vector3.zero }
					buckets[top.Name] = entry
				end
				entry.Count += 1
				entry.Sum += egg.Part.Position
			end
		end
		local zones: { { Name: string, Center: Vector3, Count: number } } = {}
		for name, entry in pairs(buckets) do
			table.insert(zones, { Name = name, Center = entry.Sum / entry.Count, Count = entry.Count })
		end
		table.sort(zones, function(a, b)
			return a.Count > b.Count
		end)
		return zones
	end
end

-- ============================================================================
-- 9.5 획득기 / 예측기
-- ============================================================================

local Grabber = {}
do
	local busy = false

	function Grabber.Busy(): boolean
		return busy
	end

	function Grabber.Grab(egg: ScannedEgg, attempts: number?)
		if busy then
			return false
		end
		busy = true
		task.spawn(function()
			local tries = attempts or 4
			for i = 1, tries do
				if not egg.Part.Parent then
					break
				end
				MovementController.Teleport(egg.Part.Position, 1)
				task.wait(0.12)
				local prompt = Scanner.PromptOf(egg.Instance)
				if prompt and typeof((fireproximityprompt :: any)) == "function" then
					pcall((fireproximityprompt :: any), prompt)
				end
				Scanner.FirePrompts(nil, 30)
				task.wait(0.18)
				if Util.IsCarrying() then
					Stats.Stolen += 1
					Util.Toast("획득: " .. egg.Name, RARITY_COLORS[egg.Rarity])
					Util.Sound("ok")
					break
				end
				if i == tries then
					Stats.Failed += 1
					Util.Toast("실패: " .. egg.Name, Color3.fromRGB(255, 140, 140))
				end
			end
			busy = false
		end)
		return true
	end
end

local Predictor = {}
do
	local tracked: { [Instance]: { First: number, Score: number } } = setmetatable({}, { __mode = "k" }) :: any

	function Predictor.Update()
		local now = os.clock()
		for _, egg in ipairs(Scanner.Eggs()) do
			if not tracked[egg.Instance] then
				tracked[egg.Instance] = { First = now, Score = egg.Score }
			else
				tracked[egg.Instance].Score = egg.Score
			end
		end
	end

	function Predictor.Top(n: number): { { Egg: ScannedEgg, Value: number, Age: number } }
		Predictor.Update()
		local now = os.clock()
		local rows: { { Egg: ScannedEgg, Value: number, Age: number } } = {}
		for _, egg in ipairs(Scanner.Eggs()) do
			local rec = tracked[egg.Instance]
			local age = if rec then now - rec.First else 0
			local recency = math.clamp(1 - age / 10, 0, 1)
			table.insert(rows, { Egg = egg, Value = egg.Score * (1 + 2 * recency), Age = age })
		end
		table.sort(rows, function(a, b)
			return a.Value > b.Value
		end)
		local out = {}
		for i = 1, math.min(n, #rows) do
			out[i] = rows[i]
		end
		return out
	end
end

-- ============================================================================
-- 10. ESP / 트레이서 / 미니맵
-- ============================================================================

local EspRenderer = {}
do
	local folder = Instance.new("Folder")
	folder.Name = "EggHunterEsp"
	folder.Parent = playerGui
	local eggPool: { BillboardGui } = {}
	local playerPool: { BillboardGui } = {}

	local function eggBoard(): BillboardGui
		local bb = Instance.new("BillboardGui")
		bb.Size = UDim2.fromOffset(146, 36)
		bb.StudsOffset = Vector3.new(0, 3.6, 0)
		bb.AlwaysOnTop = true
		bb.MaxDistance = 1200
		bb.Enabled = false
		bb.Parent = folder
		local lbl = Instance.new("TextLabel")
		lbl.Name = "Label"
		lbl.Size = UDim2.fromScale(1, 1)
		lbl.BackgroundColor3 = Color3.fromRGB(16, 19, 26)
		lbl.BackgroundTransparency = 0.2
		lbl.TextColor3 = Color3.fromRGB(255, 224, 102)
		lbl.Font = Enum.Font.GothamBold
		lbl.TextSize = 11
		lbl.Parent = bb
		Instance.new("UICorner", lbl).CornerRadius = UDim.new(0, 4)
		return bb
	end

	local function playerBoard(): BillboardGui
		local bb = Instance.new("BillboardGui")
		bb.Size = UDim2.fromOffset(126, 28)
		bb.StudsOffset = Vector3.new(0, 3.3, 0)
		bb.AlwaysOnTop = true
		bb.Enabled = false
		bb.Parent = folder
		local lbl = Instance.new("TextLabel")
		lbl.Name = "Label"
		lbl.Size = UDim2.fromScale(1, 1)
		lbl.BackgroundColor3 = Color3.fromRGB(28, 16, 22)
		lbl.BackgroundTransparency = 0.2
		lbl.TextColor3 = Color3.fromRGB(255, 115, 130)
		lbl.Font = Enum.Font.GothamBold
		lbl.TextSize = 11
		lbl.Parent = bb
		Instance.new("UICorner", lbl).CornerRadius = UDim.new(0, 4)
		return bb
	end

	function EspRenderer.Sync()
		local cfg = ConfigManager.Get()
		local eggs = if cfg.EggEsp then Scanner.Eggs() else {}
		for i, egg in ipairs(eggs) do
			local bb = eggPool[i]
			if not bb then
				bb = eggBoard()
				eggPool[i] = bb
			end
			bb.Adornee = egg.Part
			bb.Enabled = true
			local lbl = bb:FindFirstChild("Label")
			if lbl and lbl:IsA("TextLabel") then
				lbl.TextColor3 = RARITY_COLORS[egg.Rarity] or Color3.fromRGB(255, 224, 102)
				lbl.Text = string.format("%s [%s/%s]\n%.0fm", egg.Name, L(egg.Rarity), L(egg.Mutation), egg.Distance)
			end
		end
		for i = #eggs + 1, #eggPool do
			eggPool[i].Enabled = false
			eggPool[i].Adornee = nil
		end

		local myRoot = MovementController.Root()
		local players: { { Part: BasePart, Text: string } } = {}
		if cfg.PlayerEsp then
			for _, plr in ipairs(Players:GetPlayers()) do
				if plr ~= localPlayer and plr.Character then
					local hrp = plr.Character:FindFirstChild("HumanoidRootPart")
					if hrp and hrp:IsA("BasePart") then
						local dist = if myRoot then (hrp.Position - myRoot.Position).Magnitude else 0
						table.insert(players, { Part = hrp, Text = string.format("%s (%.0fm)", plr.DisplayName, dist) })
					end
				end
			end
		end
		for i, entry in ipairs(players) do
			local bb = playerPool[i]
			if not bb then
				bb = playerBoard()
				playerPool[i] = bb
			end
			bb.Adornee = entry.Part
			bb.Enabled = true
			local lbl = bb:FindFirstChild("Label")
			if lbl and lbl:IsA("TextLabel") then
				lbl.Text = entry.Text
			end
		end
		for i = #players + 1, #playerPool do
			playerPool[i].Enabled = false
			playerPool[i].Adornee = nil
		end
	end

	function EspRenderer.Destroy()
		folder:Destroy()
		table.clear(eggPool)
		table.clear(playerPool)
	end
end

local TracerRenderer = {}
do
	local layer = Instance.new("Frame")
	layer.Size = UDim2.fromScale(1, 1)
	layer.BackgroundTransparency = 1
	layer.Parent = playerGui
	local pool: { Frame } = {}
	local conn: RBXScriptConnection? = nil

	local function ensure(i: number): Frame
		local f = pool[i]
		if not f then
			f = Instance.new("Frame")
			f.AnchorPoint = Vector2.new(0.5, 0.5)
			f.BorderSizePixel = 0
			f.Visible = false
			f.Parent = layer
			pool[i] = f
		end
		return f
	end

	local function render()
		local cfg = ConfigManager.Get()
		local cam = Workspace.CurrentCamera
		if not cfg.TracerEsp or not cam then
			for _, f in ipairs(pool) do
				f.Visible = false
			end
			return
		end
		local center = Vector2.new(cam.ViewportSize.X / 2, cam.ViewportSize.Y / 2)
		local shown = 0
		for _, egg in ipairs(Scanner.Eggs()) do
			if shown >= cfg.TracerLimit then
				break
			end
			local pos, onScreen = cam:WorldToViewportPoint(egg.Part.Position)
			if onScreen then
				shown += 1
				local delta = Vector2.new(pos.X, pos.Y) - center
				local f = ensure(shown)
				f.Visible = true
				f.Size = UDim2.fromOffset(delta.Magnitude, 1)
				f.Position = UDim2.fromOffset(center.X + delta.X / 2, center.Y + delta.Y / 2)
				f.Rotation = math.deg(math.atan2(delta.Y, delta.X))
				f.BackgroundColor3 = RARITY_COLORS[egg.Rarity] or Color3.fromRGB(255, 220, 120)
			end
		end
		for i = shown + 1, #pool do
			pool[i].Visible = false
		end
	end

	function TracerRenderer.Start()
		if conn then
			return
		end
		conn = RunService.RenderStepped:Connect(render)
	end

	function TracerRenderer.Stop()
		if conn then
			conn:Disconnect()
			conn = nil
		end
		for _, f in ipairs(pool) do
			f.Visible = false
		end
	end

	function TracerRenderer.Destroy()
		TracerRenderer.Stop()
		layer:Destroy()
	end
end

local MinimapRenderer = {}
do
	local frame = Instance.new("Frame")
	frame.Size = UDim2.fromOffset(132, 132)
	frame.Position = UDim2.new(0, 8, 1, -186)
	frame.BackgroundColor3 = Color3.fromRGB(12, 14, 19)
	frame.BackgroundTransparency = 0.25
	frame.BorderSizePixel = 0
	frame.Visible = false
	frame.ZIndex = 18
	frame.Parent = playerGui
	Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 8)
	local stroke = Instance.new("UIStroke")
	stroke.Thickness = 1
	stroke.Transparency = 0.4
	stroke.Parent = frame
	ThemeManager.Register(stroke, "Color", "Accent")

	local selfDot = Instance.new("Frame")
	selfDot.Size = UDim2.fromOffset(5, 5)
	selfDot.AnchorPoint = Vector2.new(0.5, 0.5)
	selfDot.Position = UDim2.fromScale(0.5, 0.5)
	selfDot.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
	selfDot.BorderSizePixel = 0
	selfDot.ZIndex = 20
	selfDot.Parent = frame

	local dotPool: { Frame } = {}
	local RANGE = 220
	local conn: RBXScriptConnection? = nil

	local function dot(i: number): Frame
		local d = dotPool[i]
		if not d then
			d = Instance.new("Frame")
			d.Size = UDim2.fromOffset(4, 4)
			d.AnchorPoint = Vector2.new(0.5, 0.5)
			d.BorderSizePixel = 0
			d.ZIndex = 19
			d.Visible = false
			d.Parent = frame
			dotPool[i] = d
		end
		return d
	end

	local function render()
		if not ConfigManager.Get().Minimap then
			for _, d in ipairs(dotPool) do
				d.Visible = false
			end
			return
		end
		local root = MovementController.Root()
		if not root then
			return
		end
		local origin = root.Position
		local half = frame.AbsoluteSize.X / 2
		local used = 0
		local function place(worldPos: Vector3, color: Color3)
			local rel = worldPos - origin
			if math.abs(rel.X) > RANGE or math.abs(rel.Z) > RANGE then
				return
			end
			used += 1
			local d = dot(used)
			d.Visible = true
			d.BackgroundColor3 = color
			d.Position = UDim2.fromOffset(half + rel.X / RANGE * half, half + rel.Z / RANGE * half)
		end
		for _, egg in ipairs(Scanner.Eggs()) do
			if used >= 60 then
				break
			end
			place(egg.Part.Position, RARITY_COLORS[egg.Rarity] or Color3.fromRGB(255, 220, 120))
		end
		for _, plr in ipairs(Players:GetPlayers()) do
			if plr ~= localPlayer and plr.Character then
				local hrp = plr.Character:FindFirstChild("HumanoidRootPart")
				if hrp and hrp:IsA("BasePart") then
					place(hrp.Position, Color3.fromRGB(255, 96, 110))
				end
			end
		end
		for i = used + 1, #dotPool do
			dotPool[i].Visible = false
		end
	end

	function MinimapRenderer.SetVisible(on: boolean)
		frame.Visible = on
		if on and not conn then
			conn = RunService.RenderStepped:Connect(render)
		elseif not on and conn then
			conn:Disconnect()
			conn = nil
		end
	end

	function MinimapRenderer.Destroy()
		if conn then
			conn:Disconnect()
			conn = nil
		end
		frame:Destroy()
	end
end

-- ============================================================================
-- 11. 서버 / 저장
-- ============================================================================

local ServerUtil = {}
do
	function ServerUtil.Hop()
		Util.Toast("새 서버 탐색 중...", Color3.fromRGB(120, 200, 255))
		local ok = pcall(function()
			local url = string.format("https://games.roblox.com/v1/games/%d/servers/Public?sortOrder=Asc&limit=100", game.PlaceId)
			local data = HttpService:JSONDecode(game:HttpGet(url))
			for _, server in ipairs(data.data or {}) do
				if server.playing < server.maxPlayers and server.id ~= game.JobId then
					TeleportService:TeleportToPlaceInstance(game.PlaceId, server.id, localPlayer)
					return
				end
			end
			TeleportService:Teleport(game.PlaceId, localPlayer)
		end)
		if not ok then
			TeleportService:Teleport(game.PlaceId, localPlayer)
		end
	end

	function ServerUtil.Rejoin()
		TeleportService:Teleport(game.PlaceId, localPlayer)
	end

	function ServerUtil.Count(): string
		return string.format("%d/%d", #Players:GetPlayers(), Players.MaxPlayers)
	end
end

local SaveManager = {}
do
	local DIR = "EggHunter"
	local function hasFs(): boolean
		return typeof((writefile :: any)) == "function" and typeof((readfile :: any)) == "function"
	end

	local function ensureDir()
		if not hasFs() then
			return
		end
		pcall(function()
			if typeof((isfolder :: any)) == "function" and typeof((makefolder :: any)) == "function" then
				if not (isfolder :: any)(DIR) then
					(makefolder :: any)(DIR)
				end
			end
		end)
	end

	local function path(slot: number): string
		return string.format("%s/slot%d.json", DIR, slot)
	end

	function SaveManager.Save(slot: number): boolean
		if not hasFs() then
			return false
		end
		ensureDir()
		local out: { [string]: any } = {}
		for k, v in pairs(ConfigManager.Get()) do
			if (DEFAULT :: any)[k] ~= nil and k ~= "Waypoints" then
				if typeof(v) == "Vector3" then
					out[k] = { v.X, v.Y, v.Z }
				elseif typeof(v) ~= "table" then
					out[k] = v
				elseif k == "Blacklist" or k == "FuseKeywords" or k == "EquipKeywords"
					or k == "CollectKeywords" or k == "ClaimKeywords" then
					out[k] = v
				end
			end
		end
		local wps = {}
		for _, wp in ipairs(ConfigManager.Get().Waypoints) do
			table.insert(wps, { wp.Name, wp.Pos.X, wp.Pos.Y, wp.Pos.Z })
		end
		out.__waypoints = wps
		return pcall(function()
			(writefile :: any)(path(slot), HttpService:JSONEncode(out))
		end)
	end

	function SaveManager.Load(slot: number): boolean
		if not hasFs() then
			return false
		end
		local ok, raw = pcall(function()
			if typeof((isfile :: any)) == "function" and (isfile :: any)(path(slot)) then
				return (readfile :: any)(path(slot))
			end
		end)
		if not ok or not raw then
			return false
		end
		local ok2, data = pcall(function()
			return HttpService:JSONDecode(raw)
		end)
		if not ok2 or type(data) ~= "table" then
			return false
		end
		for k, v in pairs(data) do
			local def = (DEFAULT :: any)[k]
			if def ~= nil then
				if typeof(def) == "Vector3" and type(v) == "table" and #v == 3 then
					ConfigManager.Set(k, Vector3.new(v[1], v[2], v[3]))
				elseif typeof(def) == type(v) then
					ConfigManager.Set(k, v)
				end
			end
		end
		local wps: { { Name: string, Pos: Vector3 } } = {}
		if type(data.__waypoints) == "table" then
			for _, raw2 in ipairs(data.__waypoints) do
				if type(raw2) == "table" and #raw2 == 4 then
					table.insert(wps, { Name = tostring(raw2[1]), Pos = Vector3.new(raw2[2], raw2[3], raw2[4]) })
				end
			end
		end
		ConfigManager.Set("Waypoints", wps)
		return true
	end

	function SaveManager.Available(): boolean
		return hasFs()
	end
end

-- ============================================================================
-- 12. UI 뼈대
-- ============================================================================

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "EggHunterGui"
screenGui.ResetOnSpawn = false
screenGui.IgnoreGuiInset = false
screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
screenGui.DisplayOrder = 5000

local function attach(gui: ScreenGui)
	if typeof((gethui :: any)) == "function" then
		local ok, parent = pcall(function()
			return (gethui :: any)()
		end)
		if ok and typeof(parent) == "Instance" and pcall(function()
			gui.Parent = parent
		end) then
			return
		end
	end
	if pcall(function()
		gui.Parent = CoreGui
	end) and gui.Parent then
		return
	end
	gui.Parent = playerGui
end

attach(screenGui)
Util.BindToast(screenGui)

local launcher = Instance.new("TextButton")
launcher.Size = UDim2.fromOffset(96, 34)
launcher.Position = UDim2.new(0, 8, 1, -46)
launcher.BackgroundColor3 = Color3.fromRGB(30, 34, 44)
launcher.TextColor3 = Color3.new(1, 1, 1)
launcher.Font = Enum.Font.GothamBold
launcher.TextSize = 12
launcher.Text = "알 헌터"
launcher.BorderSizePixel = 0
launcher.ZIndex = 30
launcher.Parent = screenGui
Instance.new("UICorner", launcher).CornerRadius = UDim.new(0, 8)
ThemeManager.Register(launcher, "BackgroundColor3", "Dim")

local hud = Instance.new("Frame")
hud.Size = UDim2.fromOffset(212, 40)
hud.Position = UDim2.new(0.5, -106, 0, 6)
hud.BackgroundColor3 = Color3.fromRGB(16, 19, 26)
hud.BackgroundTransparency = 0.12
hud.BorderSizePixel = 0
hud.ZIndex = 32
hud.Parent = screenGui
Instance.new("UICorner", hud).CornerRadius = UDim.new(0, 8)
local hudStroke = Instance.new("UIStroke")
hudStroke.Parent = hud
ThemeManager.Register(hudStroke, "Color", "Accent")

local hudLabel = Instance.new("TextLabel")
hudLabel.Size = UDim2.new(1, -10, 1, 0)
hudLabel.Position = UDim2.fromOffset(5, 0)
hudLabel.BackgroundTransparency = 1
hudLabel.Font = Enum.Font.GothamBold
hudLabel.TextSize = 10
hudLabel.TextWrapped = true
hudLabel.TextColor3 = Color3.fromRGB(235, 240, 250)
hudLabel.Text = "타겟: - | 근접: -"
hudLabel.Parent = hud

local PANEL_W, PANEL_H, MIN_H = 352, 480, 34

local panel = Instance.new("Frame")
panel.Size = UDim2.fromOffset(PANEL_W, PANEL_H)
panel.Position = UDim2.fromOffset(8, 52)
panel.BackgroundColor3 = Color3.fromRGB(17, 19, 25)
panel.BackgroundTransparency = DEFAULT.GuiOpacity
panel.BorderSizePixel = 0
panel.Active = true
panel.ZIndex = 25
panel.Parent = screenGui
Instance.new("UICorner", panel).CornerRadius = UDim.new(0, 9)
local panelStroke = Instance.new("UIStroke")
panelStroke.Parent = panel
ThemeManager.Register(panelStroke, "Color", "Accent")

local uiScale = Instance.new("UIScale")
uiScale.Parent = panel

local function viewport(): Vector2
	local cam = Workspace.CurrentCamera
	return if cam then cam.ViewportSize else Vector2.new(1280, 720)
end

local function fitPanel()
	local vp = viewport()
	local auto = math.min(1, (vp.X - 16) / PANEL_W, (vp.Y - 110) / PANEL_H)
	uiScale.Scale = math.clamp(auto * ConfigManager.Get().GuiScale, 0.55, 1.8)
end

local function clampOnScreen()
	local vp = viewport()
	if vp.X <= 0 or vp.Y <= 0 then
		return
	end
	local size = panel.AbsoluteSize
	if size.X <= 0 or size.Y <= 0 then
		return
	end
	local pos = panel.AbsolutePosition
	panel.Position = UDim2.fromOffset(
		math.clamp(pos.X, 0, math.max(0, vp.X - size.X)),
		math.clamp(pos.Y, 0, math.max(0, vp.Y - size.Y))
	)
end

local topBar = Instance.new("Frame")
topBar.Size = UDim2.new(1, 0, 0, 34)
topBar.BackgroundColor3 = Color3.fromRGB(26, 30, 40)
topBar.BorderSizePixel = 0
topBar.Active = true
topBar.Parent = panel
Instance.new("UICorner", topBar).CornerRadius = UDim.new(0, 9)

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -76, 1, 0)
title.Position = UDim2.fromOffset(10, 0)
title.BackgroundTransparency = 1
title.Text = "알 헌터 v4.2 | 대기"
title.TextColor3 = Color3.fromRGB(238, 243, 250)
title.TextXAlignment = Enum.TextXAlignment.Left
title.Font = Enum.Font.GothamBold
title.TextSize = 12
title.Parent = topBar

local function topButton(text: string, x: number, bg: Color3)
	local b = Instance.new("TextButton")
	b.Size = UDim2.fromOffset(30, 24)
	b.Position = UDim2.new(1, x, 0, 5)
	b.BackgroundColor3 = bg
	b.Text = text
	b.TextColor3 = Color3.new(1, 1, 1)
	b.Font = Enum.Font.GothamBold
	b.TextSize = 13
	b.Parent = topBar
	Instance.new("UICorner", b).CornerRadius = UDim.new(0, 5)
	return b
end

local minBtn = topButton("-", -68, Color3.fromRGB(46, 52, 66))
local closeBtn = topButton("X", -34, Color3.fromRGB(158, 44, 54))

local page = Instance.new("ScrollingFrame")
page.Size = UDim2.new(1, -12, 1, -42)
page.Position = UDim2.fromOffset(6, 38)
page.BackgroundTransparency = 1
page.ScrollBarThickness = 4
page.CanvasSize = UDim2.fromOffset(0, 0)
page.AutomaticCanvasSize = Enum.AutomaticSize.Y
page.Parent = panel
local pageLayout = Instance.new("UIListLayout")
pageLayout.Padding = UDim.new(0, 5)
pageLayout.Parent = page

local repainters: { () -> () } = {}
local function repaintAll()
	for _, fn in ipairs(repainters) do
		pcall(fn)
	end
end

-- 위젯
local function section(text: string)
	local lbl = Instance.new("TextLabel")
	lbl.Size = UDim2.new(1, -6, 0, 22)
	lbl.BackgroundColor3 = Color3.fromRGB(24, 28, 37)
	lbl.BackgroundTransparency = 0.25
	lbl.Text = "  " .. text
	lbl.TextXAlignment = Enum.TextXAlignment.Left
	lbl.Font = Enum.Font.GothamBold
	lbl.TextSize = 11
	lbl.Parent = page
	Instance.new("UICorner", lbl).CornerRadius = UDim.new(0, 5)
	ThemeManager.Register(lbl, "TextColor3", "Text")
end

local function toggleRow(text: string, key: string, onChange: ((boolean) -> ())?)
	local btn = Instance.new("TextButton")
	btn.Size = UDim2.new(1, -6, 0, 30)
	btn.Font = Enum.Font.GothamSemibold
	btn.TextSize = 11
	btn.TextColor3 = Color3.fromRGB(235, 240, 248)
	btn.Parent = page
	Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 6)
	local function paint()
		local on = (ConfigManager.Get() :: any)[key] == true
		btn.Text = string.format("%s: %s", text, if on then "켜짐" else "꺼짐")
		btn.BackgroundColor3 = if on then Color3.fromRGB(35, 132, 84) else Color3.fromRGB(33, 37, 47)
	end
	paint()
	table.insert(repainters, paint)
	btn.MouseButton1Click:Connect(function()
		local cur = (ConfigManager.Get() :: any)[key] == true
		ConfigManager.Set(key, not cur)
		paint()
		if onChange then
			onChange(not cur)
		end
	end)
end

local function cycleRow(prefix: string, options: { string }, getter: () -> string, setter: (string) -> ())
	local btn = Instance.new("TextButton")
	btn.Size = UDim2.new(1, -6, 0, 30)
	btn.BackgroundColor3 = Color3.fromRGB(41, 47, 61)
	btn.TextColor3 = Color3.fromRGB(236, 241, 250)
	btn.Font = Enum.Font.GothamSemibold
	btn.TextSize = 11
	btn.Parent = page
	Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 6)
	local function paint()
		btn.Text = string.format("%s: %s", prefix, L(getter()))
	end
	paint()
	table.insert(repainters, paint)
	btn.MouseButton1Click:Connect(function()
		local cur = getter()
		local nextIndex = 1
		for i, opt in ipairs(options) do
			if opt == cur then
				nextIndex = (i % #options) + 1
				break
			end
		end
		setter(options[nextIndex])
		paint()
	end)
end

local sliderApply: ((number) -> ())? = nil
local function sliderRow(text: string, min: number, max: number, getter: () -> number, setter: (number) -> ())
	local holder = Instance.new("Frame")
	holder.Size = UDim2.new(1, -6, 0, 42)
	holder.BackgroundColor3 = Color3.fromRGB(33, 37, 47)
	holder.Parent = page
	Instance.new("UICorner", holder).CornerRadius = UDim.new(0, 6)

	local lbl = Instance.new("TextLabel")
	lbl.Size = UDim2.new(1, -16, 0, 18)
	lbl.Position = UDim2.fromOffset(8, 2)
	lbl.BackgroundTransparency = 1
	lbl.Font = Enum.Font.GothamMedium
	lbl.TextSize = 11
	lbl.TextColor3 = Color3.fromRGB(222, 230, 242)
	lbl.TextXAlignment = Enum.TextXAlignment.Left
	lbl.Parent = holder

	local track = Instance.new("Frame")
	track.Size = UDim2.new(1, -20, 0, 6)
	track.Position = UDim2.new(0, 10, 1, -13)
	track.BackgroundColor3 = Color3.fromRGB(58, 64, 80)
	track.Parent = holder
	Instance.new("UICorner", track).CornerRadius = UDim.new(0, 3)

	local fill = Instance.new("Frame")
	fill.Size = UDim2.new(0, 0, 1, 0)
	fill.Parent = track
	Instance.new("UICorner", fill).CornerRadius = UDim.new(0, 3)
	ThemeManager.Register(fill, "BackgroundColor3", "Accent")

	local function paint()
		local v = getter()
		lbl.Text = string.format("%s  [%s]", text, tostring(math.floor(v)))
		fill.Size = UDim2.new(math.clamp((v - min) / math.max(1, max - min), 0, 1), 0, 1, 0)
	end
	paint()
	table.insert(repainters, paint)

	local function apply(absX: number)
		local rel = math.clamp((absX - track.AbsolutePosition.X) / math.max(1, track.AbsoluteSize.X), 0, 1)
		setter(math.floor(min + (max - min) * rel + 0.5))
		paint()
	end

	track.InputBegan:Connect(function(input)
		if input.UserInputType ~= Enum.UserInputType.MouseButton1
			and input.UserInputType ~= Enum.UserInputType.Touch then
			return
		end
		sliderApply = apply
		apply(if input.UserInputType == Enum.UserInputType.Touch
			then input.Position.X + track.AbsolutePosition.X
			else input.Position.X)
	end)
end

local function actionRow(text: string, cb: () -> (), color: Color3?)
	local btn = Instance.new("TextButton")
	btn.Size = UDim2.new(1, -6, 0, 30)
	btn.BackgroundColor3 = color or Color3.fromRGB(52, 90, 168)
	btn.TextColor3 = Color3.new(1, 1, 1)
	btn.Font = Enum.Font.GothamBold
	btn.TextSize = 11
	btn.Text = text
	btn.Parent = page
	Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 6)
	if not color then
		ThemeManager.Register(btn, "BackgroundColor3", "Dim")
	end
	btn.MouseButton1Click:Connect(function()
		local ok, err = pcall(cb)
		if not ok then
			Util.Toast("오류: " .. tostring(err), Color3.fromRGB(255, 130, 130))
		end
	end)
	return btn
end

local function textRow(placeholder: string, initial: string, onApply: ((string) -> ())?)
	local box = Instance.new("TextBox")
	box.Size = UDim2.new(1, -6, 0, 30)
	box.BackgroundColor3 = Color3.fromRGB(31, 35, 45)
	box.TextColor3 = Color3.fromRGB(232, 238, 248)
	box.PlaceholderText = placeholder
	box.PlaceholderColor3 = Color3.fromRGB(118, 126, 143)
	box.Text = initial
	box.Font = Enum.Font.GothamMedium
	box.TextSize = 11
	box.ClearTextOnFocus = false
	box.Parent = page
	Instance.new("UICorner", box).CornerRadius = UDim.new(0, 6)
	if onApply then
		box.FocusLost:Connect(function()
			onApply(box.Text)
		end)
	end
	return box
end

local function panelRow(height: number): TextBox
	local box = Instance.new("TextBox")
	box.Size = UDim2.new(1, -6, 0, height)
	box.BackgroundColor3 = Color3.fromRGB(18, 21, 28)
	box.TextColor3 = Color3.fromRGB(180, 215, 195)
	box.Font = Enum.Font.Code
	box.TextSize = 10
	box.TextXAlignment = Enum.TextXAlignment.Left
	box.TextYAlignment = Enum.TextYAlignment.Top
	box.Multiline = true
	box.TextEditable = false
	box.Selectable = false
	box.Text = ""
	box.Parent = page
	Instance.new("UICorner", box).CornerRadius = UDim.new(0, 6)
	return box
end

-- ============================================================================
-- 13. 마스터 / 확장 자동화
-- ============================================================================

local FULL_AUTO = { "AutoSteal", "AutoCarryReturn", "AutoPlace", "AutoHatch", "AutoUpgrade", "AutoSell" }

section("마스터")
actionRow("풀 파밍 일괄 켜기 / 끄기", function()
	local anyOff = false
	for _, key in ipairs(FULL_AUTO) do
		if (ConfigManager.Get() :: any)[key] ~= true then
			anyOff = true
			break
		end
	end
	for _, key in ipairs(FULL_AUTO) do
		ConfigManager.Set(key, anyOff)
	end
	repaintAll()
	Util.Toast(if anyOff then "풀 파밍 활성화" else "풀 파밍 해제", Color3.fromRGB(120, 255, 175))
end, Color3.fromRGB(38, 128, 92))
toggleRow("알 자동 훔치기", "AutoSteal")
toggleRow("기지 자동 복귀", "AutoCarryReturn")
toggleRow("자동 보관", "AutoPlace")
toggleRow("자동 부화", "AutoHatch")
toggleRow("자동 업그레이드 / 훈련", "AutoUpgrade")
toggleRow("자동 판매 / 수령", "AutoSell")
toggleRow("자동 리버스", "AutoRebirth")

section("확장 자동화")
toggleRow("여러 알 동시 탈취", "AutoStealAll")
toggleRow("자동 파밍 순환", "AutoFarm")
sliderRow("파밍 정비 주기(초)", 2, 30, function()
	return ConfigManager.Get().FarmCycleAfter
end, function(v)
	ConfigManager.Set("FarmCycleAfter", v)
end)
toggleRow("자동 합성", "AutoFuse")
toggleRow("최고 펫 자동 장착", "AutoEquipBest")
toggleRow("자동 수집", "AutoCollect")
toggleRow("자동 수령", "AutoClaim")
toggleRow("알 예측 표시", "EggPredictor")

-- ============================================================================
-- 14. 알 검색 / 획득
-- ============================================================================

section("알 예측")
local predictPanel = panelRow(96)

section("알 검색 / 획득")
local search = textRow("알 이름 검색", "", nil)
local rareOnly = false

local listHolder = Instance.new("Frame")
listHolder.Size = UDim2.new(1, -6, 0, 0)
listHolder.AutomaticSize = Enum.AutomaticSize.Y
listHolder.BackgroundTransparency = 1
listHolder.Parent = page
local listLayout = Instance.new("UIListLayout")
listLayout.Padding = UDim.new(0, 3)
listLayout.Parent = listHolder

local function rebuild()
	for _, child in ipairs(listHolder:GetChildren()) do
		if child:IsA("TextButton") or child:IsA("TextLabel") then
			child:Destroy()
		end
	end
	local query = string.lower(search.Text)
	local sorted = table.clone(Scanner.Eggs())
	table.sort(sorted, function(a, b)
		return a.Distance < b.Distance
	end)
	local shown = 0
	for _, egg in ipairs(sorted) do
		if shown >= 25 then
			break
		end
		if query == "" or string.find(string.lower(egg.Name), query, 1, true) then
			if not rareOnly or RARE_TIER[egg.Rarity] then
				shown += 1
				local b = Instance.new("TextButton")
				b.Size = UDim2.new(1, 0, 0, 30)
				b.BackgroundColor3 = Color3.fromRGB(30, 34, 44)
				b.TextColor3 = RARITY_COLORS[egg.Rarity] or Color3.fromRGB(220, 230, 240)
				b.Font = Enum.Font.GothamSemibold
				b.TextSize = 11
				b.TextXAlignment = Enum.TextXAlignment.Left
				b.Text = string.format("  %.0fm  %s [%s]", egg.Distance, egg.Name, L(egg.Rarity))
				b.Parent = listHolder
				Instance.new("UICorner", b).CornerRadius = UDim.new(0, 5)
				b.MouseButton1Click:Connect(function()
					if Grabber.Busy() then
						Util.Toast("이미 진행 중")
						return
					end
					Grabber.Grab(egg)
				end)
			end
		end
	end
	if shown == 0 then
		local lbl = Instance.new("TextLabel")
		lbl.Size = UDim2.new(1, 0, 0, 24)
		lbl.BackgroundTransparency = 1
		lbl.Text = "조건에 맞는 알 없음"
		lbl.TextColor3 = Color3.fromRGB(130, 138, 152)
		lbl.Font = Enum.Font.Gotham
		lbl.TextSize = 11
		lbl.Parent = listHolder
	end
end

local rareBtn = Instance.new("TextButton")
rareBtn.Size = UDim2.new(1, -6, 0, 30)
rareBtn.Font = Enum.Font.GothamSemibold
rareBtn.TextSize = 11
rareBtn.TextColor3 = Color3.fromRGB(235, 240, 248)
rareBtn.Parent = page
Instance.new("UICorner", rareBtn).CornerRadius = UDim.new(0, 6)
local function paintRare()
	rareBtn.Text = "희귀 등급만 표시: " .. (if rareOnly then "켜짐" else "꺼짐")
	rareBtn.BackgroundColor3 = if rareOnly then Color3.fromRGB(35, 132, 84) else Color3.fromRGB(33, 37, 47)
end
paintRare()
rareBtn.MouseButton1Click:Connect(function()
	rareOnly = not rareOnly
	paintRare()
	rebuild()
end)

actionRow("검색 결과 첫 알 획득", function()
	local query = string.lower(search.Text)
	for _, egg in ipairs(Scanner.Eggs()) do
		if query ~= "" and string.find(string.lower(egg.Name), query, 1, true) then
			Grabber.Grab(egg)
			return
		end
	end
	Util.Toast("일치하는 알 없음")
end, Color3.fromRGB(38, 128, 92))

-- ============================================================================
-- 15. 탈취 속도 / 안전 / 타겟팅
-- ============================================================================

section("탈취 속도 / 시선")
toggleRow("초고속 프롬프트 연타", "TurboPrompt")
toggleRow("즉시 탈취 (텔레포트)", "InstantSteal")
toggleRow("스마트 카메라 시선 고정", "AutoLookTarget")
toggleRow("자동 점프", "AutoJump")
sliderRow("탈취 사거리", 6, 65, function()
	return ConfigManager.Get().StealRange
end, function(v)
	ConfigManager.Set("StealRange", v)
end)
sliderRow("텔레포트 스텝", 1, 10, function()
	return ConfigManager.Get().TeleportSteps
end, function(v)
	ConfigManager.Set("TeleportSteps", v)
end)

section("안전 / 자동 회피")
toggleRow("근접 위협 자동 회피", "AutoEvade")
toggleRow("안 잡히기 (운반 중 가속)", "AntiCatch")
sliderRow("안 잡히기 속도", 20, 180, function()
	return ConfigManager.Get().AntiCatchSpeed
end, function(v)
	ConfigManager.Set("AntiCatchSpeed", v)
end)
toggleRow("밤에는 자동 정지", "NightPause")
toggleRow("체력 낮으면 정지", "HealthPause")
sliderRow("체력 정지 기준(%)", 5, 90, function()
	return ConfigManager.Get().HealthThreshold
end, function(v)
	ConfigManager.Set("HealthThreshold", v)
end)
toggleRow("희귀 알 만나면 정지", "RareStop")
toggleRow("신 모드", "GodMode", function(on)
	if on then
		SafetyController.StartGod()
	else
		SafetyController.StopGod()
	end
end)
toggleRow("낙사 방지", "FallGuard")
sliderRow("낙사 기준 Y", -300, 50, function()
	return ConfigManager.Get().FallThreshold
end, function(v)
	ConfigManager.Set("FallThreshold", v)
end)

section("타겟팅")
cycleRow("타겟 우선순위", { "HighestScore", "Nearest", "RarityFilter" }, function()
	return ConfigManager.Get().TargetMode
end, function(v)
	ConfigManager.Set("TargetMode", v :: TargetMode)
	Scanner.Invalidate()
end)
cycleRow("희귀도 필터", { "All", "Common", "Rare", "Epic", "Mythic", "Secret", "Cosmic" }, function()
	return ConfigManager.Get().RarityFilter
end, function(v)
	ConfigManager.Set("RarityFilter", v)
	Scanner.Invalidate()
end)
cycleRow("변이 필터", { "All", "Normal", "Gold", "Rainbow", "Silver", "Rift", "Chaos", "Cosmic" }, function()
	return ConfigManager.Get().MutationFilter
end, function(v)
	ConfigManager.Set("MutationFilter", v)
	Scanner.Invalidate()
end)

-- ============================================================================
-- 16. 이동
-- ============================================================================

section("이동 방식")
cycleRow("이동 모드", { "Pathfind", "MoveTo", "SmoothTween", "Instant" }, function()
	return ConfigManager.Get().MovementMode
end, function(v)
	ConfigManager.Set("MovementMode", v :: MovementMode)
end)
sliderRow("Tween 속도", 10, 220, function()
	return ConfigManager.Get().TweenSpeed
end, function(v)
	ConfigManager.Set("TweenSpeed", v)
end)

section("물리")
toggleRow("노클립 (벽 통과)", "Noclip")
toggleRow("무한 점프", "InfiniteJump")
toggleRow("비행", "FlyEnabled", function(on)
	if on then
		FlyController.Enable()
	else
		FlyController.Disable()
	end
	flyPad.Visible = on
end)
sliderRow("비행 속도", 20, 320, function()
	return ConfigManager.Get().FlySpeed
end, function(v)
	ConfigManager.Set("FlySpeed", v)
end)
toggleRow("로컬 이속 / 점프력 적용", "CustomStatsEnabled", function(on)
	if on then
		MovementController.ApplyStats()
	end
end)
sliderRow("이속", 16, 320, function()
	return ConfigManager.Get().WalkSpeed
end, function(v)
	ConfigManager.Set("WalkSpeed", v)
end)
sliderRow("점프력", 50, 420, function()
	return ConfigManager.Get().JumpPower
end, function(v)
	ConfigManager.Set("JumpPower", v)
end)
toggleRow("힙하이트 조정", "HipHeightEnabled", function()
	SafetyController.ApplyHip()
end)
sliderRow("힙하이트 값", 0, 120, function()
	return math.floor(ConfigManager.Get().HipHeight * 10)
end, function(v)
	ConfigManager.Set("HipHeight", v / 10)
	SafetyController.ApplyHip()
end)

section("기지 / 텔레포트")
actionRow("현재 위치를 기지로 지정", function()
	local root = MovementController.Root()
	if root then
		ConfigManager.Set("BaseCenter", root.Position)
		Util.Toast("기지 위치 저장", Color3.fromRGB(120, 255, 160))
	end
end)
actionRow("기지로 텔레포트", function()
	MovementController.NavigateTo(ConfigManager.Get().BaseCenter, true)
end)
actionRow("가장 좋은 알로 텔레포트", function()
	local best = Scanner.Best()
	if best then
		MovementController.Teleport(best.Part.Position, ConfigManager.Get().TeleportSteps)
	else
		Util.Toast("대상 없음")
	end
end)
actionRow("이전 위치로 복귀", function()
	MovementController.TeleportBack()
end)

section("웨이포인트")
local nameBox = textRow("웨이포인트 이름", "", nil)
local waypointList = panelRow(120)

local function rebuildWaypoints()
	local lines = {}
	for i, wp in ipairs(ConfigManager.Get().Waypoints) do
		table.insert(lines, string.format("%d. %s  (%.0f, %.0f, %.0f)", i, wp.Name, wp.Pos.X, wp.Pos.Y, wp.Pos.Z))
	end
	waypointList.Text = if #lines > 0 then table.concat(lines, "\n") else "저장된 지점 없음"
end
rebuildWaypoints()

actionRow("현재 위치를 웨이포인트로 저장", function()
	local root = MovementController.Root()
	if not root then
		return
	end
	local name = nameBox.Text
	if name == "" then
		name = string.format("지점 %d", #ConfigManager.Get().Waypoints + 1)
	end
	local list = table.clone(ConfigManager.Get().Waypoints)
	table.insert(list, { Name = name, Pos = root.Position })
	ConfigManager.Set("Waypoints", list)
	rebuildWaypoints()
	Util.Toast("저장: " .. name, Color3.fromRGB(140, 210, 255))
end)
actionRow("이름으로 웨이포인트 이동", function()
	local query = string.lower(nameBox.Text)
	for _, wp in ipairs(ConfigManager.Get().Waypoints) do
		if string.find(string.lower(wp.Name), query, 1, true) then
			MovementController.Teleport(wp.Pos, ConfigManager.Get().TeleportSteps)
			return
		end
	end
	Util.Toast("일치하는 지점 없음")
end)
actionRow("마지막 웨이포인트 삭제", function()
	local list = table.clone(ConfigManager.Get().Waypoints)
	if #list == 0 then
		return
	end
	table.remove(list)
	ConfigManager.Set("Waypoints", list)
	rebuildWaypoints()
end, Color3.fromRGB(120, 60, 66))

-- ============================================================================
-- 17. 정보 / 통계
-- ============================================================================

section("세션 통계")
local statsPanel = panelRow(108)

section("수량 / 표시 제어")
local amountBox = textRow("수량 입력", "", nil)
actionRow("적용 (APPLY)", function()
	local parsed = tonumber(amountBox.Text)
	if not parsed then
		Util.Toast("숫자를 입력하세요")
		return
	end
	local amt = math.floor(parsed)
	ConfigManager.Set("DisplayAmount", amt)
	local cfg = ConfigManager.Get()
	local remote = ReplicatedStorage:FindFirstChild("ApplyAmountRequest")
	if remote and remote:IsA("RemoteEvent") then
		remote:FireServer(amt, cfg.RobloxPlus, cfg.PlusPromo, cfg.OverheadTag, cfg.AdminTag)
	end
	Util.Toast(string.format("수량 %d 적용", amt), Color3.fromRGB(140, 210, 255))
end, Color3.fromRGB(52, 112, 215))
toggleRow("로블록스 플러스", "RobloxPlus")
toggleRow("플러스 프로모션", "PlusPromo")
toggleRow("머리 위 표시", "OverheadTag", function()
	OverheadTagController.Sync(nil)
end)
toggleRow("관리자 표시", "AdminTag", function()
	OverheadTagController.Sync(nil)
end)

section("구역")
local zoneList = panelRow(110)
actionRow("가장 붐비는 구역으로 이동", function()
	local zones = Scanner.Zones()
	if #zones == 0 then
		return
	end
	MovementController.Teleport(zones[1].Center, ConfigManager.Get().TeleportSteps)
end)

section("희귀 알 로그")
local rareList = panelRow(110)
actionRow("로그 비우기", function()
	RareLog.Clear()
end)

section("표시 옵션")
toggleRow("위협 / 타겟 HUD", "ThreatHud", function(on)
	hud.Visible = on
end)
toggleRow("알 ESP", "EggEsp", EspRenderer.Sync)
toggleRow("플레이어 ESP", "PlayerEsp", EspRenderer.Sync)
toggleRow("화면 중앙선 트레이서", "TracerEsp", function(on)
	if on then
		TracerRenderer.Start()
	else
		TracerRenderer.Stop()
	end
end)
sliderRow("트레이서 최대 개수", 1, 30, function()
	return ConfigManager.Get().TracerLimit
end, function(v)
	ConfigManager.Set("TracerLimit", v)
end)
toggleRow("미니맵", "Minimap", function(on)
	MinimapRenderer.SetVisible(on)
end)
toggleRow("희귀 알 알림", "NotifyRare")
toggleRow("알림음", "AlertSound")

local function refreshRare()
	local lines = {}
	for _, entry in ipairs(RareLog.All()) do
		table.insert(lines, string.format("%s  %s [%s]", entry.At, entry.Name, L(entry.Rarity)))
	end
	rareList.Text = if #lines > 0 then table.concat(lines, "\n") else "기록 없음"
end
RareLog.SetListener(refreshRare)
refreshRare()

-- ============================================================================
-- 18. 경고 / 필터 / 화면 / 세이브
-- ============================================================================

section("경고 / 감시")
toggleRow("근처 플레이어 경고", "ProximityGuard")
sliderRow("경고 반경", 8, 120, function()
	return ConfigManager.Get().ProximityRadius
end, function(v)
	ConfigManager.Set("ProximityRadius", v)
end)
toggleRow("알 없으면 자동 서버이동", "AutoServerHop")
sliderRow("서버이동 대기(초)", 5, 120, function()
	return ConfigManager.Get().HopAfter
end, function(v)
	ConfigManager.Set("HopAfter", v)
end)
toggleRow("구역 자동 순회", "ZoneCycle")
sliderRow("순회 전환(초)", 3, 60, function()
	return ConfigManager.Get().ZoneCycleAfter
end, function(v)
	ConfigManager.Set("ZoneCycleAfter", v)
end)

section("필터")
textRow("블랙리스트 (쉼표 구분)", table.concat(ConfigManager.Get().Blacklist, ", "), function(text)
	local parts: { string } = {}
	for piece in string.gmatch(text, "[^,]+") do
		local trimmed = (string.gsub(piece, "^%s*(.-)%s*$", "%1"))
		if trimmed ~= "" then
			table.insert(parts, trimmed)
		end
	end
	ConfigManager.Set("Blacklist", parts)
	Scanner.Invalidate()
	Util.Toast(string.format("블랙리스트 %d개", #parts))
end)

section("화면")
cycleRow("테마 색", { "Blue", "Purple", "Green", "Red", "Gold" }, function()
	return ConfigManager.Get().Theme
end, function(v)
	ThemeManager.Apply(v :: ThemeName)
end)
sliderRow("GUI 크기 (%)", 60, 160, function()
	return math.floor(ConfigManager.Get().GuiScale * 100)
end, function(v)
	ConfigManager.Set("GuiScale", v / 100)
	fitPanel()
	clampOnScreen()
end)
sliderRow("GUI 투명도 (%)", 0, 90, function()
	return math.floor(ConfigManager.Get().GuiOpacity * 100)
end, function(v)
	ConfigManager.Set("GuiOpacity", v / 100)
	panel.BackgroundTransparency = v / 100
end)
toggleRow("패널 위치 고정 (드래그 잠금)", "DragLocked")
actionRow("패널 화면 안으로", function()
	panel.Visible = true
	setMinimized(false)
	fitPanel()
	clampOnScreen()
end)

section("단축키 / 세이브 슬롯")
local keyBtn = Instance.new("TextButton")
keyBtn.Size = UDim2.new(1, -6, 0, 30)
keyBtn.BackgroundColor3 = Color3.fromRGB(41, 47, 61)
keyBtn.TextColor3 = Color3.fromRGB(236, 241, 250)
keyBtn.Font = Enum.Font.GothamSemibold
keyBtn.TextSize = 11
keyBtn.Parent = page
Instance.new("UICorner", keyBtn).CornerRadius = UDim.new(0, 6)
local function paintKey()
	keyBtn.Text = "패널 단축키: " .. ConfigManager.Get().Keybind
end
paintKey()
table.insert(repainters, paintKey)

local capturing = false
local token = 0
keyBtn.MouseButton1Click:Connect(function()
	capturing = true
	token += 1
	local my = token
	keyBtn.Text = "키를 누르세요... (6초)"
	task.delay(6, function()
		if capturing and my == token then
			capturing = false
			paintKey()
		end
	end)
end)
track(UserInputService.InputBegan:Connect(function(input, processed)
	if not capturing or processed then
		return
	end
	if input.UserInputType ~= Enum.UserInputType.Keyboard then
		return
	end
	capturing = false
	ConfigManager.Set("Keybind", input.KeyCode.Name)
	paintKey()
end))

cycleRow("세이브 슬롯", { "1", "2", "3" }, function()
	return tostring(ConfigManager.Get().SaveSlot)
end, function(v)
	ConfigManager.Set("SaveSlot", tonumber(v) or 1)
end)
actionRow("현재 설정 저장", function()
	local ok = SaveManager.Save(ConfigManager.Get().SaveSlot)
	Util.Toast(if ok then "저장 완료" else "저장 실패 (파일 지원 없음)", Color3.fromRGB(140, 210, 255))
end, Color3.fromRGB(46, 88, 132))
actionRow("슬롯 불러오기", function()
	local ok = SaveManager.Load(ConfigManager.Get().SaveSlot)
	if ok then
		ThemeManager.Repaint()
		repaintAll()
		fitPanel()
		Util.Toast("불러오기 완료", Color3.fromRGB(140, 210, 255))
	else
		Util.Toast("불러오기 실패", Color3.fromRGB(255, 140, 140))
	end
end, Color3.fromRGB(46, 88, 132))
actionRow("전체 초기화", function()
	ConfigManager.ResetAll()
	ThemeManager.Repaint()
	repaintAll()
	Util.Toast("초기화됨")
end, Color3.fromRGB(120, 60, 66))

-- ============================================================================
-- 19. 디버그
-- ============================================================================

section("진단")
local out = panelRow(160)
local function log(text: string)
	out.Text = text
end

actionRow("스캔 개수 확인", function()
	log(string.format("스캔 알: %d개\n운반: %s | 밤: %s | 최근접: %.0fm",
		#Scanner.Eggs(), tostring(Util.IsCarrying()), tostring(Util.IsNight()),
		(select(1, Util.NearestPlayerInfo()))))
end)
actionRow("프롬프트 / 리모트 전체 출력 (F9)", function()
	local prompts, remotes = 0, 0
	for _, desc in ipairs(Workspace:GetDescendants()) do
		if desc:IsA("ProximityPrompt") then
			print("[프롬프트] " .. desc:GetFullName())
			prompts += 1
		end
	end
	for _, desc in ipairs(ReplicatedStorage:GetDescendants()) do
		if desc:IsA("RemoteEvent") or desc:IsA("RemoteFunction") then
			print("[리모트] " .. desc.ClassName .. " " .. desc:GetFullName())
			remotes += 1
		end
	end
	log(string.format("프롬프트 %d / 리모트 %d 출력", prompts, remotes))
end)
actionRow("스캔 결과 JSON 출력", function()
	local rows = {}
	for _, egg in ipairs(Scanner.Eggs()) do
		table.insert(rows, { Name = egg.Name, Rarity = egg.Rarity, Mutation = egg.Mutation, Distance = math.floor(egg.Distance) })
	end
	print(HttpService:JSONEncode(rows))
	log(string.format("%d개 JSON 출력", #rows))
end)
actionRow("1회 즉시 탈취 테스트", function()
	local best = Scanner.Best()
	if not best then
		log("대상 없음")
		return
	end
	MovementController.Teleport(best.Part.Position, 1)
	task.wait(0.15)
	local prompt = Scanner.PromptOf(best.Instance)
	if prompt and typeof((fireproximityprompt :: any)) == "function" then
		pcall((fireproximityprompt :: any), prompt)
	end
	Scanner.FirePrompts(nil, 30)
	log("테스트: " .. best.Name)
end, Color3.fromRGB(38, 128, 92))

section("서버")
actionRow("서버 이동 (Hop)", ServerUtil.Hop, Color3.fromRGB(46, 88, 132))
actionRow("재접속 (Rejoin)", ServerUtil.Rejoin, Color3.fromRGB(46, 88, 132))

section("페이지")
actionRow("맨 위로", function()
	page.CanvasPosition = Vector2.zero
end)

-- ============================================================================
-- 20. 비행 패드 / 최소화 / 드래그
-- ============================================================================

local flyPad = Instance.new("Frame")
flyPad.Size = UDim2.fromOffset(58, 150)
flyPad.Position = UDim2.new(1, -66, 0.5, -75)
flyPad.BackgroundTransparency = 1
flyPad.Visible = false
flyPad.ZIndex = 31
flyPad.Parent = screenGui
local flyLayout = Instance.new("UIListLayout")
flyLayout.Padding = UDim.new(0, 5)
flyLayout.Parent = flyPad

local function flyButton(text: string, hold: ((boolean) -> ())?)
	local b = Instance.new("TextButton")
	b.Size = UDim2.fromOffset(54, 44)
	b.BackgroundColor3 = Color3.fromRGB(32, 52, 78)
	b.BackgroundTransparency = 0.15
	b.Text = text
	b.TextColor3 = Color3.new(1, 1, 1)
	b.Font = Enum.Font.GothamBold
	b.TextSize = 11
	b.Parent = flyPad
	Instance.new("UICorner", b).CornerRadius = UDim.new(0, 8)
	if hold then
		b.MouseButton1Down:Connect(function()
			hold(true)
		end)
		b.MouseButton1Up:Connect(function()
			hold(false)
		end)
		b.MouseLeave:Connect(function()
			hold(false)
		end)
	end
	return b
end

flyButton("전진", function(held)
	FlyController.SetForward(held)
end)
flyButton("상승", function(held)
	if held then
		local root = MovementController.Root()
		if root then
			root.CFrame += Vector3.yAxis * 6
		end
	end
end)
flyButton("하강", function(held)
	if held then
		local root = MovementController.Root()
		if root then
			root.CFrame -= Vector3.yAxis * 6
		end
	end
end)

local minimized = false
function setMinimized(state: boolean)
	minimized = state
	page.Visible = not state
	panel.Size = UDim2.fromOffset(PANEL_W, if state then MIN_H else PANEL_H)
	minBtn.Text = if state then "+" else "-"
	clampOnScreen()
end

minBtn.MouseButton1Click:Connect(function()
	setMinimized(not minimized)
end)

launcher.MouseButton1Click:Connect(function()
	panel.Visible = not panel.Visible
	if panel.Visible then
		setMinimized(false)
		fitPanel()
		clampOnScreen()
	end
end)

local dragging = false
local dragStart = UDim2.fromOffset(0, 0)
local dragAccum = Vector2.zero

local function beginDrag(input: InputObject)
	if ConfigManager.Get().DragLocked then
		return
	end
	if input.UserInputType == Enum.UserInputType.MouseButton1
		or input.UserInputType == Enum.UserInputType.Touch then
		dragging = true
		dragAccum = Vector2.zero
		dragStart = panel.Position
	end
end

topBar.InputBegan:Connect(beginDrag)
panel.InputBegan:Connect(function(input)
	if minimized then
		beginDrag(input)
	end
end)

track(UserInputService.InputChanged:Connect(function(input)
	if input.UserInputType ~= Enum.UserInputType.MouseMovement
		and input.UserInputType ~= Enum.UserInputType.Touch then
		return
	end
	if dragging then
		dragAccum += Vector2.new(input.Delta.X, input.Delta.Y)
		panel.Position = UDim2.new(
			dragStart.X.Scale, dragStart.X.Offset + dragAccum.X,
			dragStart.Y.Scale, dragStart.Y.Offset + dragAccum.Y
		)
	end
	if sliderApply then
		sliderApply(input.Position.X)
	end
end))

track(UserInputService.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1
		or input.UserInputType == Enum.UserInputType.Touch then
		if dragging then
			dragging = false
			clampOnScreen()
		end
		sliderApply = nil
	end
end))

track(UserInputService.InputBegan:Connect(function(input, processed)
	if processed then
		return
	end
	local ok, key = pcall(function()
		return Enum.KeyCode[ConfigManager.Get().Keybind]
	end)
	if ok and key and input.KeyCode == key then
		panel.Visible = not panel.Visible
		if panel.Visible then
			setMinimized(false)
			fitPanel()
			clampOnScreen()
		end
	end
end))

if Workspace.CurrentCamera then
	track(Workspace.CurrentCamera:GetPropertyChangedSignal("ViewportSize"):Connect(function()
		fitPanel()
		clampOnScreen()
	end))
end

-- ============================================================================
-- 21. 머리 위 태그
-- ============================================================================

local OverheadTagController = {}
function OverheadTagController.Sync(character: Model?)
	local cfg = ConfigManager.Get()
	local char = character or localPlayer.Character
	local head = char and char:FindFirstChild("Head")
	if not head or not head:IsA("BasePart") then
		return
	end
	local old = head:FindFirstChild("EggHunterTag")
	if old then
		old:Destroy()
	end
	if not cfg.OverheadTag and not cfg.AdminTag then
		return
	end
	local bb = Instance.new("BillboardGui")
	bb.Name = "EggHunterTag"
	bb.Size = UDim2.fromOffset(186, 34)
	bb.StudsOffset = Vector3.new(0, 2.6, 0)
	bb.AlwaysOnTop = true
	bb.Parent = head
	local lbl = Instance.new("TextLabel")
	lbl.Size = UDim2.fromScale(1, 1)
	lbl.BackgroundTransparency = 1
	lbl.Font = Enum.Font.GothamBold
	lbl.TextScaled = true
	lbl.TextColor3 = if cfg.AdminTag then Color3.fromRGB(255, 115, 115) else Color3.fromRGB(255, 220, 105)
	lbl.Text = if cfg.AdminTag and cfg.OverheadTag then "[관리자] " .. localPlayer.DisplayName
		elseif cfg.AdminTag then "[관리자]"
		else localPlayer.DisplayName
	lbl.Parent = bb
end

-- ============================================================================
-- 22. 런타임
-- ============================================================================

local currentState: string = "Idle"
local activeTarget = "-"
local lastEsp = 0
local lastEvade = 0
local lastWarn = 0
local emptySince = os.clock()
local zoneAt = os.clock()
local zoneIndex = 1
local farmAt = os.clock()

track(UserInputService.JumpRequest:Connect(function()
	if not ConfigManager.Get().InfiniteJump then
		return
	end
	local hum = MovementController.Humanoid()
	if hum then
		hum:ChangeState(Enum.HumanoidStateType.Jumping)
	end
end))

track(localPlayer.Idled:Connect(function()
	if not ConfigManager.Get().AntiAfk then
		return
	end
	local root = MovementController.Root()
	if root then
		root.CFrame = root.CFrame * CFrame.Angles(0, math.rad(1), 0)
	end
	pcall(function()
		VirtualUser:CaptureController()
		VirtualUser:ClickButton2(Vector2.new())
	end)
end))

track(RunService.Stepped:Connect(function()
	local cfg = ConfigManager.Get()
	if cfg.Noclip then
		local char = localPlayer.Character
		if char then
			for _, desc in ipairs(char:GetDescendants()) do
				if desc:IsA("BasePart") then
					desc.CanCollide = false
				end
			end
		end
	end
	if cfg.AutoJump then
		local hum = MovementController.Humanoid()
		local root = MovementController.Root()
		if hum and root and root.AssemblyLinearVelocity.Magnitude > 4
			and hum:GetState() ~= Enum.HumanoidStateType.Jumping then
			hum.Jump = true
		end
	end
	if cfg.TurboPrompt then
		Scanner.FirePrompts(nil, cfg.StealRange)
	end
end))

track(localPlayer.CharacterAdded:Connect(function(char)
	task.wait(1.1)
	MovementController.ResetPath()
	if ConfigManager.Get().FlyEnabled then
		FlyController.Disable()
		FlyController.Enable()
	end
	if ConfigManager.Get().CustomStatsEnabled then
		MovementController.ApplyStats()
	end
	SafetyController.ApplyHip()
	OverheadTagController.Sync(char)
	Scanner.Invalidate()
end))

task.spawn(function()
	while screenGui.Parent do
		task.wait(0.5)
		if ConfigManager.Get().FallGuard then
			local root = MovementController.Root()
			if root and root.Position.Y < ConfigManager.Get().FallThreshold then
				MovementController.Teleport(MovementController.LastSafe() or ConfigManager.Get().BaseCenter, 1, false)
				Util.Toast("낙사 감지 → 복귀", Color3.fromRGB(255, 190, 120))
			end
		end
	end
end)

task.spawn(function()
	while screenGui.Parent do
		task.wait(0.45)
		local cfg = ConfigManager.Get()
		local dist, name = Util.NearestPlayerInfo()
		hud.Visible = cfg.ThreatHud
		if cfg.ThreatHud then
			local extra = ""
			if cfg.EggPredictor then
				local top = Predictor.Top(1)[1]
				if top then
					extra = string.format(" | 예측: %s", top.Egg.Name)
				end
			end
			hudLabel.Text = string.format("타겟: %s | 근접: %s %.0fm%s", activeTarget, name, dist, extra)
		end
		if cfg.ProximityGuard and dist <= cfg.ProximityRadius then
			if os.clock() - lastWarn > 2.2 then
				lastWarn = os.clock()
				Util.Toast(string.format("근접: %s %.0fm", name, dist), Color3.fromRGB(255, 160, 120))
				Util.Sound("bad")
			end
			if cfg.AutoEvade and Util.IsCarrying() and os.clock() - lastEvade > 1.8 then
				lastEvade = os.clock()
				MovementController.Teleport(cfg.BaseCenter, math.max(1, cfg.TeleportSteps - 1), false)
			end
		end
	end
end)

task.spawn(function()
	while screenGui.Parent do
		task.wait(1)
		if page.Visible then
			local lines = {}
			for i, row in ipairs(Predictor.Top(5)) do
				local tag = if row.Age < 3 then "신규" else string.format("%.0fs", row.Age)
				table.insert(lines, string.format("%d. %s [%s] %s", i, row.Egg.Name, L(row.Egg.Rarity), tag))
			end
			predictPanel.Text = if #lines > 0 then table.concat(lines, "\n") else "예측 데이터 없음"

			local zoneLines = {}
			for _, zone in ipairs(Scanner.Zones()) do
				if #zoneLines >= 10 then
					break
				end
				table.insert(zoneLines, string.format("%d개  %s", zone.Count, zone.Name))
			end
			zoneList.Text = if #zoneLines > 0 then table.concat(zoneLines, "\n") else "구역 없음"

			local elapsed = math.max(1, os.clock() - Stats.StartedAt)
			local rate = Stats.Stolen / (elapsed / 60)
			statsPanel.Text = string.format(
				"탈취 %d | 실패 %d | 희귀 %d\n경과 %d분 | 분당 %.1f | 서버 %s\n수량 %d | 상태 %s",
				Stats.Stolen, Stats.Failed, Stats.RareSeen, math.floor(elapsed / 60), rate,
				ServerUtil.Count(), ConfigManager.Get().DisplayAmount, L(currentState)
			)
			rebuild()
		end
	end
end)

task.spawn(function()
	while screenGui.Parent do
		local cfg = ConfigManager.Get()
		local root = MovementController.Root()
		local carrying = Util.IsCarrying()
		local hum = MovementController.Humanoid()
		local fleeing = carrying and cfg.ProximityGuard
			and (select(1, Util.NearestPlayerInfo())) <= cfg.ProximityRadius

		if root and MovementController.Alive() then
			MovementController.TickSafe()
			SafetyController.ApplyMovement(carrying, fleeing)

			local ratio = 100
			if hum and hum.MaxHealth > 0 and hum.MaxHealth < 1e6 then
				ratio = hum.Health / hum.MaxHealth * 100
			end
			local paused = cfg.HealthPause and hum ~= nil and ratio < cfg.HealthThreshold

			if cfg.AutoFarm then
				currentState = "Farming"
				if carrying then
					MovementController.NavigateTo(cfg.BaseCenter, cfg.InstantSteal)
					if (root.Position - cfg.BaseCenter).Magnitude <= cfg.ReturnRadius then
						Scanner.FirePrompts(cfg.PlaceKeywords, cfg.ReturnRadius + 8)
						Util.ClickByKeywords(cfg.PlaceKeywords)
						task.wait(0.2)
					end
					title.Text = "알 헌터 v4.2 | 기지 복귀"
				else
					local swept = 0
					for _, egg in ipairs(Scanner.Eggs()) do
						if egg.Distance <= cfg.StealRange then
							local p = Scanner.PromptOf(egg.Instance)
							if p and typeof((fireproximityprompt :: any)) == "function" then
								pcall((fireproximityprompt :: any), p)
							end
							swept += 1
						end
					end
					if swept > 0 then
						currentState = "Stealing"
						title.Text = string.format("알 헌터 v4.2 | 파밍 %d", swept)
						task.wait(0.15)
						if Util.IsCarrying() then
							Stats.Stolen += 1
						end
					else
						local near = Scanner.Nearest()
						if near then
							MovementController.NavigateTo(near.Part.Position, cfg.InstantSteal)
							title.Text = string.format("알 헌터 v4.2 | 접근 %.0fm", near.Distance)
						else
							title.Text = "알 헌터 v4.2 | 정비 중"
							if os.clock() - farmAt >= cfg.FarmCycleAfter then
								farmAt = os.clock()
								for _, kws in ipairs({
									cfg.HatchKeywords, cfg.SellKeywords, cfg.FuseKeywords,
									cfg.EquipKeywords, cfg.CollectKeywords, cfg.ClaimKeywords,
								}) do
									Scanner.FirePrompts(kws, 40)
								end
							end
						end
					end
				end
			elseif cfg.AutoSteal and cfg.AutoStealAll then
				local swept = 0
				for _, egg in ipairs(Scanner.Eggs()) do
					if egg.Distance <= cfg.StealRange then
						local p = Scanner.PromptOf(egg.Instance)
						if p and typeof((fireproximityprompt :: any)) == "function" then
							pcall((fireproximityprompt :: any), p)
						end
						swept += 1
					end
				end
				if swept > 0 then
					currentState = "Stealing"
					title.Text = string.format("알 헌터 v4.2 | 전체 탈취 %d", swept)
					task.wait(0.15)
					if Util.IsCarrying() then
						Stats.Stolen += 1
					end
				else
					local near = Scanner.Nearest()
					if near then
						MovementController.NavigateTo(near.Part.Position, cfg.InstantSteal)
						title.Text = string.format("알 헌터 v4.2 | 접근 %.0fm", near.Distance)
					else
						title.Text = "알 헌터 v4.2 | 대상 없음"
					end
				end
			elseif carrying and cfg.AutoCarryReturn then
				currentState = if fleeing then "Fleeing" else "Returning"
				title.Text = string.format("알 헌터 v4.2 | 기지 %.0fm", (root.Position - cfg.BaseCenter).Magnitude)
				MovementController.NavigateTo(cfg.BaseCenter, cfg.InstantSteal)
				if (root.Position - cfg.BaseCenter).Magnitude <= cfg.ReturnRadius then
					Scanner.FirePrompts(cfg.PlaceKeywords, cfg.ReturnRadius + 8)
					Util.ClickByKeywords(cfg.PlaceKeywords)
					task.wait(0.25)
				end
			elseif cfg.AutoSteal and paused then
				currentState = "Paused"
				title.Text = string.format("알 헌터 v4.2 | 정지 (체력 %d)", math.floor((hum :: Humanoid).Health))
			elseif cfg.AutoSteal and cfg.NightPause and Util.IsNight() then
				currentState = "Idle"
				title.Text = "알 헌터 v4.2 | 대기 (밤)"
			elseif cfg.AutoSteal then
				local target = Scanner.Best()
				if target then
					activeTarget = string.format("%s [%s]", target.Name, L(target.Rarity))
					emptySince = os.clock()
					if target.Distance <= cfg.StealRange then
						currentState = "Stealing"
						MovementController.LookAt(target.Part.Position)
						local prompt = Scanner.PromptOf(target.Instance)
						if prompt and typeof((fireproximityprompt :: any)) == "function" then
							pcall((fireproximityprompt :: any), prompt)
						end
						Scanner.FirePrompts(nil, cfg.StealRange)
						task.wait(0.18)
						if Util.IsCarrying() then
							Stats.Stolen += 1
							Util.Sound("ok")
							if cfg.RareStop and RARE_TIER[target.Rarity] then
								ConfigManager.Set("AutoSteal", false)
								repaintAll()
								Util.Toast("희귀 확보 → 자동 정지", RARITY_COLORS[target.Rarity])
							end
						else
							Stats.Failed += 1
						end
					else
						currentState = "Stealing"
						MovementController.NavigateTo(target.Part.Position, cfg.InstantSteal)
					end
					title.Text = string.format("알 헌터 v4.2 | %s %.0fm", target.Name, target.Distance)
				else
					activeTarget = "-"
					currentState = "Idle"
					title.Text = "알 헌터 v4.2 | 대상 없음"
					if cfg.AutoServerHop and os.clock() - emptySince >= cfg.HopAfter then
						emptySince = os.clock()
						ServerUtil.Hop()
					end
					if cfg.ZoneCycle and os.clock() - zoneAt >= cfg.ZoneCycleAfter then
						zoneAt = os.clock()
						local zones = Scanner.Zones()
						if #zones > 0 then
							zoneIndex = zoneIndex % #zones + 1
							MovementController.Teleport(zones[zoneIndex].Center, cfg.TeleportSteps)
						end
					end
				end
			else
				activeTarget = "-"
				currentState = "Idle"
				title.Text = "알 헌터 v4.2 | 대기"
			end

			if cfg.AutoHatch then
				Scanner.FirePrompts(cfg.HatchKeywords, cfg.StealRange)
			end
			if cfg.AutoUpgrade then
				Scanner.FirePrompts(cfg.UpgradeKeywords, cfg.StealRange)
			end
			if cfg.AutoSell then
				Scanner.FirePrompts(cfg.SellKeywords, cfg.StealRange)
			end
			if cfg.AutoPlace and carrying and not cfg.AutoCarryReturn then
				Scanner.FirePrompts(cfg.PlaceKeywords, cfg.StealRange)
				Util.ClickByKeywords(cfg.PlaceKeywords)
			end
			if cfg.AutoRebirth then
				Scanner.FirePrompts(cfg.RebirthKeywords, cfg.StealRange)
				Util.ClickByKeywords(cfg.RebirthKeywords)
			end
			if cfg.AutoFuse then
				Scanner.FirePrompts(cfg.FuseKeywords, cfg.StealRange)
			end
			if cfg.AutoEquipBest then
				Scanner.FirePrompts(cfg.EquipKeywords, cfg.StealRange)
				Util.ClickByKeywords(cfg.EquipKeywords)
			end
			if cfg.AutoCollect then
				Scanner.FirePrompts(cfg.CollectKeywords, cfg.StealRange)
				Util.ClickByKeywords(cfg.CollectKeywords)
			end
			if cfg.AutoClaim then
				Scanner.FirePrompts(cfg.ClaimKeywords, cfg.StealRange)
				Util.ClickByKeywords(cfg.ClaimKeywords)
			end
			if (cfg.EggEsp or cfg.PlayerEsp) and os.clock() - lastEsp >= cfg.EspRefreshInterval then
				lastEsp = os.clock()
				EspRenderer.Sync()
			end
		else
			activeTarget = "-"
			title.Text = "알 헌터 v4.2 | 캐릭터 없음"
		end

		task.wait(cfg.LoopInterval)
	end
end)

-- ============================================================================
-- 23. 정리 / 시작
-- ============================================================================

local destroyed = false
local function cleanup()
	if destroyed then
		return
	end
	destroyed = true
	for _, conn in ipairs(Connections) do
		pcall(function()
			conn:Disconnect()
		end)
	end
	table.clear(Connections)
	pcall(ConfigManager.ResetAll)
	pcall(MovementController.CancelTween)
	pcall(FlyController.Disable)
	pcall(SafetyController.StopGod)
	pcall(SafetyController.ApplyHip)
	pcall(OverheadTagController.Sync, nil)
	pcall(EspRenderer.Destroy)
	pcall(TracerRenderer.Destroy)
	pcall(MinimapRenderer.Destroy)
	pcall(function()
		screenGui:Destroy()
	end)
end

closeBtn.MouseButton1Click:Connect(cleanup)

setMinimized(false)
fitPanel()
task.defer(clampOnScreen)
task.delay(0.4, clampOnScreen)
Scanner.RefreshPrompts(true)
ThemeManager.Repaint()

if not SaveManager.Available() then
	Util.Toast("이 실행기는 파일 저장 미지원", Color3.fromRGB(255, 190, 120))
end
Util.Notify("알 헌터 v4.2", "로드 완료. 좌하단 '알 헌터' 버튼으로 토글", 4)
print("[알 헌터 v4.2] 로드됨")

(_G :: any).__EggHunter = { Destroy = cleanup }
