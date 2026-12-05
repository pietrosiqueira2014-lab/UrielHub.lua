# UrielHub.lua
Script universal de Roblox
--[[
    UrielHub v2 — Universal Executor Hub (RED/BLACK/WHITE)
    Features: ESP, Aimbot, Fly, Gravity + Noclip/Speed/Jump/InfJump/Fullbright/NoFog/AntiAFK/CameraFOV/ClickTP/Freeze/Hitbox/Rejoin
    Key system: XJ-<0..9999> (aceita 1 a 4 dígitos, sem geração)
    Sliders 0-1000 em toda feature numérica.
]]

-- ============================================================
-- PALETA
-- ============================================================
local Palette = {
    Black       = Color3.fromRGB(10, 10, 10),
    Panel       = Color3.fromRGB(18, 18, 18),
    PanelAlt    = Color3.fromRGB(26, 26, 26),
    PanelDeep   = Color3.fromRGB(0, 0, 0),
    Red         = Color3.fromRGB(224, 20, 20),
    RedDark     = Color3.fromRGB(140, 10, 10),
    RedBright   = Color3.fromRGB(255, 40, 40),
    White       = Color3.fromRGB(240, 240, 240),
    WhiteDim    = Color3.fromRGB(180, 180, 180),
    Border      = Color3.fromRGB(70, 70, 70),
    ToggleOff   = Color3.fromRGB(40, 40, 40),
    SliderTrack = Color3.fromRGB(50, 50, 50),
}

-- ============================================================
-- KEY SYSTEM (validação pura, sem geração)
-- ============================================================
local Players          = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService       = game:GetService("RunService")
local TeleportService  = game:GetService("TeleportService")
local VirtualUser      = game:GetService("VirtualUser")
local LocalPlayer      = Players.LocalPlayer
local Camera           = workspace.CurrentCamera
local Mouse            = LocalPlayer:GetMouse()

local function isValidKey(s)
    if type(s) ~= "string" then return false end
    local clean = s:gsub("%s", ""):upper()
    local num = clean:match("^XJ%-(%d%d?%d?%d?)$")
    if not num then return false end
    local n = tonumber(num)
    return n ~= nil and n >= 0 and n <= 9999
end

local verified = false

local function buildKeyGate()
    local parent = (gethui and gethui()) or LocalPlayer:WaitForChild("PlayerGui")
    local gui = Instance.new("ScreenGui")
    gui.Name = "UrielHub_KeyGate"
    gui.ResetOnSpawn = false
    gui.IgnoreGuiInset = true
    gui.DisplayOrder = 10000
    gui.Parent = parent

    local overlay = Instance.new("Frame")
    overlay.Size = UDim2.new(1, 0, 1, 0)
    overlay.BackgroundColor3 = Palette.Black
    overlay.BackgroundTransparency = 0.4
    overlay.BorderSizePixel = 0
    overlay.Parent = gui

    local box = Instance.new("Frame")
    box.Size = UDim2.new(0, 380, 0, 230)
    box.Position = UDim2.new(0.5, -190, 0.5, -115)
    box.BackgroundColor3 = Palette.Panel
    box.BorderSizePixel = 0
    box.Parent = gui
    Instance.new("UICorner", box).CornerRadius = UDim.new(0, 10)
    local stroke = Instance.new("UIStroke", box)
    stroke.Color = Palette.Red
    stroke.Thickness = 1.5

    local bar = Instance.new("Frame")
    bar.Size = UDim2.new(1, 0, 0, 4)
    bar.BackgroundColor3 = Palette.Red
    bar.BorderSizePixel = 0
    bar.Parent = box
    Instance.new("UICorner", bar).CornerRadius = UDim.new(0, 10)

    local title = Instance.new("TextLabel")
    title.Size = UDim2.new(1, -24, 0, 34)
    title.Position = UDim2.new(0, 12, 0, 16)
    title.BackgroundTransparency = 1
    title.Text = "URIELHUB — KEY REQUIRED"
    title.TextColor3 = Palette.White
    title.Font = Enum.Font.GothamBold
    title.TextSize = 16
    title.TextXAlignment = Enum.TextXAlignment.Left
    title.Parent = box

    local hint = Instance.new("TextLabel")
    hint.Size = UDim2.new(1, -24, 0, 44)
    hint.Position = UDim2.new(0, 12, 0, 54)
    hint.BackgroundTransparency = 1
    hint.Text = "Formato: XJ-0 até XJ-9999\nExemplos válidos: XJ-0, XJ-42, XJ-1337, XJ-9999"
    hint.TextColor3 = Palette.WhiteDim
    hint.Font = Enum.Font.Gotham
    hint.TextSize = 12
    hint.TextXAlignment = Enum.TextXAlignment.Left
    hint.TextYAlignment = Enum.TextYAlignment.Top
    hint.TextWrapped = true
    hint.Parent = box

    local input = Instance.new("TextBox")
    input.Size = UDim2.new(1, -24, 0, 38)
    input.Position = UDim2.new(0, 12, 0, 108)
    input.BackgroundColor3 = Palette.PanelDeep
    input.BorderSizePixel = 0
    input.PlaceholderText = "XJ-0000"
    input.Text = ""
    input.TextColor3 = Palette.White
    input.PlaceholderColor3 = Palette.WhiteDim
    input.Font = Enum.Font.Code
    input.TextSize = 16
    input.ClearTextOnFocus = false
    input.Parent = box
    Instance.new("UICorner", input).CornerRadius = UDim.new(0, 6)
    local inStroke = Instance.new("UIStroke", input)
    inStroke.Color = Palette.RedDark
    inStroke.Thickness = 1

    local submit = Instance.new("TextButton")
    submit.Size = UDim2.new(1, -24, 0, 40)
    submit.Position = UDim2.new(0, 12, 0, 158)
    submit.BackgroundColor3 = Palette.Red
    submit.BorderSizePixel = 0
    submit.Text = "VERIFICAR"
    submit.TextColor3 = Palette.White
    submit.Font = Enum.Font.GothamBold
    submit.TextSize = 14
    submit.AutoButtonColor = false
    submit.Parent = box
    Instance.new("UICorner", submit).CornerRadius = UDim.new(0, 6)

    local fail = 0
    submit.MouseButton1Click:Connect(function()
        if isValidKey(input.Text) then
            verified = true
            gui:Destroy()
        else
            fail += 1
            input.Text = ""
            input.PlaceholderText = fail >= 3 and "BLOQUEADO" or "Chave inválida"
            if fail >= 3 then
                task.wait(1)
                gui:Destroy()
            end
        end
    end)
    input.FocusLost:Connect(function(enter)
        if enter then submit:Fire() end
    end)
end

buildKeyGate()
while not verified do task.wait(0.2) end
if not verified then return end

-- ============================================================
-- CONFIG
-- ============================================================
local Config = {
    ESP        = { Enabled=false, Power=500, Range=1000, Color=Palette.Red,
                   Box=true, Name=true, Distance=true, TeamCheck=true },
    Aimbot     = { Enabled=false, Power=500, FOV=200, TeamCheck=true,
                   Key=Enum.UserInputType.MouseButton2 },
    Fly        = { Enabled=false, Power=500 },
    Gravity    = { Enabled=false, Power=500 },
    Noclip     = { Enabled=false },
    Speed      = { Enabled=false, Power=100 },
    Jump       = { Enabled=false, Power=100 },
    InfJump    = { Enabled=false },
    Fullbright = { Enabled=false, Power=1000 },
    NoFog      = { Enabled=false },
    AntiAFK    = { Enabled=false },
    CameraFOV  = { Enabled=false, Power=500 },
    ClickTP    = { Enabled=false },
    Freeze     = { Enabled=false },
    Hitbox     = { Enabled=false, Power=500 },
}

local DEFAULT_GRAVITY = workspace.Gravity

-- ============================================================
-- UTIL
-- ============================================================
local function new(c, p, par)
    local i = Instance.new(c)
    for k, v in pairs(p or {}) do if k ~= "Parent" then i[k] = v end end
    if par then i.Parent = par end
    return i
end
local function safe(fn, ...) local ok, e = pcall(fn, ...); if not ok then warn("[UrielHub]", e) end; return ok end
local function norm(p) return math.clamp(p / 1000, 0, 1) end
local function getHRP() local c = LocalPlayer.Character; return c and c:FindFirstChild("HumanoidRootPart") end
local function getHum() local c = LocalPlayer.Character; return c and c:FindFirstChildOfClass("Humanoid") end

-- ============================================================
-- MÓDULOS
-- ============================================================
local ESP = {}
ESP.__index = ESP
function ESP.new()
    local s = setmetatable({hl={}}, ESP)
    RunService.RenderStepped:Connect(function() s:render() end)
    return s
end
function ESP:setPower(p) Config.ESP.Power = p end
function ESP:setRange(p) Config.ESP.Range = p end
function ESP:enable(on)
    Config.ESP.Enabled = on
    if not on then
        for _, h in pairs(self.hl) do
            if h.box then h.box:Destroy() end
            if h.gui then h.gui:Destroy() end
        end
        self.hl = {}
    end
end
function ESP:render()
    if not Config.ESP.Enabled then return end
    local fill = 0.9 - norm(Config.ESP.Power) * 0.85
    local outline = 0.8 - norm(Config.ESP.Power) * 0.8
    local hrp0 = getHRP(); if not hrp0 then return end
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr == LocalPlayer then continue end
        local ch = plr.Character
        local hrp = ch and ch:FindFirstChild("HumanoidRootPart")
        local hum = ch and ch:FindFirstChildOfClass("Humanoid")
        local skip = not (hrp and hum and hum.Health > 0)
        if not skip and Config.ESP.TeamCheck and plr.Team and plr.Team == LocalPlayer.Team then skip = true end
        if not skip then
            local d = (hrp.Position - hrp0.Position).Magnitude
            if d > Config.ESP.Range then skip = true end
        end
        if skip then
            local h = self.hl[plr]
            if h then
                if h.box then h.box:Destroy() end
                if h.gui then h.gui:Destroy() end
                self.hl[plr] = nil
            end
            continue
        end
        if not self.hl[plr] then
            local hl = new("Highlight", {
                Name="UrielESP", Adornee=ch, FillColor=Config.ESP.Color,
                OutlineColor=Config.ESP.Color, DepthMode=Enum.HighlightDepthMode.AlwaysOnTop, Parent=ch,
            })
            local gui = new("BillboardGui", {
                Name="UrielESPName", Adornee=hrp, Size=UDim2.new(0,140,0,32),
                StudsOffset=Vector3.new(0,3.4,0), AlwaysOnTop=true, Parent=ch,
            })
            local label = new("TextLabel", {
                Size=UDim2.new(1,0,1,0), BackgroundTransparency=1,
                TextColor3=Palette.White, TextStrokeTransparency=0.5,
                TextScaled=true, Font=Enum.Font.GothamBold, Text="", Parent=gui,
            })
            self.hl[plr] = { box=hl, gui=gui, label=label }
        end
        local h = self.hl[plr]
        h.box.FillTransparency = fill
        h.box.OutlineTransparency = outline
        local parts = {}
        if Config.ESP.Name then table.insert(parts, plr.Name) end
        if Config.ESP.Distance then
            local d = math.floor((hrp.Position - hrp0.Position).Magnitude)
            table.insert(parts, string.format("[%d]", d))
        end
        h.label.Text = table.concat(parts, " ")
    end
end

-- ---------------------------------------------------------
local Aimbot = {}
Aimbot.__index = Aimbot
function Aimbot.new()
    local s = setmetatable({aiming=false}, Aimbot)
    RunService.RenderStepped:Connect(function() s:step() end)
    UserInputService.InputBegan:Connect(function(inp)
        if inp.UserInputType == Config.Aimbot.Key then s.aiming = true end
    end)
    UserInputService.InputEnded:Connect(function(inp)
        if inp.UserInputType == Config.Aimbot.Key then s.aiming = false end
    end)
    return s
end
function Aimbot:setPower(p) Config.Aimbot.Power = p end
function Aimbot:setFOV(v) Config.Aimbot.FOV = v end
function Aimbot:enable(on) Config.Aimbot.Enabled = on end
function Aimbot:pick()
    local center = Vector2.new(Camera.ViewportSize.X/2, Camera.ViewportSize.Y/2)
    local fovR = 40 + norm(Config.Aimbot.FOV) * 360
    local best, bd = nil, fovR
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr == LocalPlayer then continue end
        if Config.Aimbot.TeamCheck and plr.Team and plr.Team == LocalPlayer.Team then continue end
        local ch = plr.Character
        local head = ch and ch:FindFirstChild("Head")
        local hum = ch and ch:FindFirstChildOfClass("Humanoid")
        if not (head and hum and hum.Health > 0) then continue end
        local sp, on = Camera:WorldToViewportPoint(head.Position)
        if not on then continue end
        local d = (Vector2.new(sp.X, sp.Y) - center).Magnitude
        if d < bd then best, bd = head, d end
    end
    return best
end
function Aimbot:step()
    if not Config.Aimbot.Enabled or not self.aiming then return end
    local t = self:pick(); if not t then return end
    local speed = 0.05 + norm(Config.Aimbot.Power) * 0.95
    Camera.CFrame = Camera.CFrame:Lerp(CFrame.new(Camera.CFrame.Position, t.Position), speed)
end

-- ---------------------------------------------------------
local Fly = {}
Fly.__index = Fly
function Fly.new()
    local s = setmetatable({vel=nil, gyro=nil}, Fly)
    RunService.RenderStepped:Connect(function() s:step() end)
    UserInputService.InputBegan:Connect(function(inp, gp)
        if gp then return end
        if inp.KeyCode == Enum.KeyCode.F then s:enable(not Config.Fly.Enabled) end
    end)
    LocalPlayer.CharacterAdded:Connect(function()
        task.wait(0.5)
        if Config.Fly.Enabled then s:enable(true) end
    end)
    return s
end
function Fly:setPower(p) Config.Fly.Power = p end
function Fly:enable(on)
    Config.Fly.Enabled = on
    local hrp = getHRP(); if not hrp then return end
    if on then
        self.vel = new("BodyVelocity", { Name="UrielFlyVel", MaxForce=Vector3.new(1e5,1e5,1e5), Velocity=Vector3.zero, Parent=hrp })
        self.gyro = new("BodyGyro", { Name="UrielFlyGyro", MaxTorque=Vector3.new(1e5,1e5,1e5), P=3000, Parent=hrp })
    else
        if self.vel then self.vel:Destroy() self.vel = nil end
        if self.gyro then self.gyro:Destroy() self.gyro = nil end
    end
end
function Fly:step()
    if not Config.Fly.Enabled or not self.vel then return end
    if not getHRP() then return end
    local speed = 20 + norm(Config.Fly.Power) * 480
    local d = Vector3.zero
    if UserInputService:IsKeyDown(Enum.KeyCode.W) then d += Camera.CFrame.LookVector end
    if UserInputService:IsKeyDown(Enum.KeyCode.S) then d -= Camera.CFrame.LookVector end
    if UserInputService:IsKeyDown(Enum.KeyCode.A) then d -= Camera.CFrame.RightVector end
    if UserInputService:IsKeyDown(Enum.KeyCode.D) then d += Camera.CFrame.RightVector end
    if UserInputService:IsKeyDown(Enum.KeyCode.Space) then d += Vector3.yAxis end
    if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then d -= Vector3.yAxis end
    self.vel.Velocity = d.Magnitude > 0 and d.Unit * speed or Vector3.zero
    self.gyro.CFrame = Camera.CFrame
end

-- ---------------------------------------------------------
local Gravity = {}
Gravity.__index = Gravity
function Gravity.new()
    local s = setmetatable({}, Gravity)
    RunService.Stepped:Connect(function() s:step() end)
    return s
end
function Gravity:setPower(p) Config.Gravity.Power = p end
function Gravity:enable(on)
    Config.Gravity.Enabled = on
    if not on then safe(function() workspace.Gravity = DEFAULT_GRAVITY end) end
end
function Gravity:step()
    if not Config.Gravity.Enabled then return end
    safe(function() workspace.Gravity = DEFAULT_GRAVITY * (norm(Config.Gravity.Power) * 10) end)
end

-- ---------------------------------------------------------
local Noclip = {}
Noclip.__index = Noclip
function Noclip.new()
    RunService.Stepped:Connect(function()
        if not Config.Noclip.Enabled then return end
        local ch = LocalPlayer.Character; if not ch then return end
        for _, p in ipairs(ch:GetDescendants()) do
            if p:IsA("BasePart") and p.CanCollide then p.CanCollide = false end
        end
    end)
    return setmetatable({}, Noclip)
end
function Noclip:enable(on) Config.Noclip.Enabled = on end

-- ---------------------------------------------------------
local Speed = {}
Speed.__index = Speed
function Speed.new()
    RunService.Heartbeat:Connect(function()
        if not Config.Speed.Enabled then return end
        local hum = getHum(); if not hum then return end
        hum.WalkSpeed = 16 + norm(Config.Speed.Power) * 184
    end)
    return setmetatable({}, Speed)
end
function Speed:setPower(p) Config.Speed.Power = p end
function Speed:enable(on) Config.Speed.Enabled = on end

-- ---------------------------------------------------------
local Jump = {}
Jump.__index = Jump
function Jump.new()
    RunService.Heartbeat:Connect(function()
        if not Config.Jump.Enabled then return end
        local hum = getHum(); if not hum then return end
        hum.UseJumpPower = true
        hum.JumpPower = 50 + norm(Config.Jump.Power) * 250
    end)
    return setmetatable({}, Jump)
end
function Jump:setPower(p) Config.Jump.Power = p end
function Jump:enable(on) Config.Jump.Enabled = on end

-- ---------------------------------------------------------
local InfJump = {}
InfJump.__index = InfJump
function InfJump.new()
    UserInputService.JumpRequest:Connect(function()
        if not Config.InfJump.Enabled then return end
        local hum = getHum(); if hum then hum:ChangeState(Enum.HumanoidStateType.Jumping) end
    end)
    return setmetatable({}, InfJump)
end
function InfJump:enable(on) Config.InfJump.Enabled = on end

-- ---------------------------------------------------------
local Fullbright = {}
Fullbright.__index = Fullbright
function Fullbright.new() return setmetatable({old={}}, Fullbright) end
function Fullbright:setPower(p) Config.Fullbright.Power = p end
function Fullbright:enable(on)
    Config.Fullbright.Enabled = on
    local L = workspace.Lighting
    if on then
        self.old = { Brightness=L.Brightness, Ambient=L.Ambient, OutdoorAmbient=L.OutdoorAmbient,
                     GlobalShadows=L.GlobalShadows, ClockTime=L.ClockTime }
        local n = norm(Config.Fullbright.Power)
        L.Brightness = 1 + n * 4
        L.Ambient = Color3.fromRGB(120,120,120):Lerp(Color3.fromRGB(200,200,200), n)
        L.OutdoorAmbient = L.Ambient
        L.GlobalShadows = n < 0.5
        L.ClockTime = 12
    else
        for k, v in pairs(self.old) do safe(function() L[k] = v end) end
    end
end

-- ---------------------------------------------------------
local NoFog = {}
NoFog.__index = NoFog
function NoFog.new() return setmetatable({old={}}, NoFog) end
function NoFog:enable(on)
    Config.NoFog.Enabled = on
    local L = workspace.Lighting
    if on then
        self.old.FogEnd = L.FogEnd; self.old.FogStart = L.FogStart
        L.FogEnd = 1e6; L.FogStart = 1e6
    else
        if self.old.FogEnd then L.FogEnd = self.old.FogEnd end
        if self.old.FogStart then L.FogStart = self.old.FogStart end
    end
end

-- ---------------------------------------------------------
local AntiAFK = {}
AntiAFK.__index = AntiAFK
function AntiAFK.new() return setmetatable({conn=nil}, AntiAFK) end
function AntiAFK:enable(on)
    Config.AntiAFK.Enabled = on
    if on and not self.conn then
        self.conn = LocalPlayer.Idled:Connect(function()
            VirtualUser:CaptureController()
            VirtualUser:ClickButton2(Vector2.new())
        end)
    elseif not on and self.conn then
        self.conn:Disconnect(); self.conn = nil
    end
end

-- ---------------------------------------------------------
local CameraFOV = {}
CameraFOV.__index = CameraFOV
function CameraFOV.new() return setmetatable({orig=Camera.FieldOfView}, CameraFOV) end
function CameraFOV:setPower(p) Config.CameraFOV.Power = p end
function CameraFOV:enable(on)
    Config.CameraFOV.Enabled = on
    if on then
        Camera.FieldOfView = 70 + norm(Config.CameraFOV.Power) * 50
    else
        Camera.FieldOfView = self.orig
    end
end

-- ---------------------------------------------------------
local ClickTP = {}
ClickTP.__index = ClickTP
function ClickTP.new()
    Mouse.Button1Down:Connect(function()
        if not Config.ClickTP.Enabled then return end
        local hrp = getHRP(); if not hrp then return end
        local target = Mouse.Hit
        if target then hrp.CFrame = CFrame.new(target.Position + Vector3.new(0, 3, 0)) end
    end)
    return setmetatable({}, ClickTP)
end
function ClickTP:enable(on) Config.ClickTP.Enabled = on end

-- ---------------------------------------------------------
local Freeze = {}
Freeze.__index = Freeze
function Freeze.new() return setmetatable({}, Freeze) end
functio
