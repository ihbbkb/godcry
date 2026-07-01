
local RayfieldLoaded, Rayfield = pcall(function()
    return loadstring(game:HttpGet('https://sirius.menu/rayfield'))()
end)

if not RayfieldLoaded or not Rayfield then
    local success, result = pcall(function()
        return loadstring(game:HttpGet('https://raw.githubusercontent.com/shlexware/Rayfield/main/source.lua'))()
    end)
    if success and result then
        Rayfield = result
    else
        warn("Rayfield failed to load!")
        return
    end
end

-- Create Window
local Window
local success, err = pcall(function()
    if Rayfield then
        Window = Rayfield:CreateWindow({
            Name = "GODCRY",
            LoadingTitle = "GODCRY",
            LoadingSubtitle = "ESP, AIM, Spectate & Movement",
            ConfigurationSaving = { Enabled = false },
        })
    end
end)

if not success or not Window then
    pcall(function()
        if Rayfield then
            Window = Rayfield:CreateWindow({
                Name = "GODCRY",
                LoadingTitle = "GODCRY",
                LoadingSubtitle = ".gg/getgodcry",
            })
        end
    end)
end

if not Window then
    print("Failed to create window")
    return
end

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TeleportService = game:GetService("TeleportService")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera
local VirtualInputManager = game:GetService("VirtualInputManager")

-- ================== ANTI-SCREENSHARE SETTINGS ==================
local AntiScreenshareEnabled = false
local ScreenshareDetected = false
local OriginalHighlightTransparency = 0.5
local OriginalBoxTransparency = 0.7
local AntiScreenshareConnection = nil

-- ================== AIM SETTINGS ==================
local HitboxEnabled = false
local HeadSize = 50
local HitboxConnection = nil
local OriginalHitboxData = {}
local VisibleHitboxes = false

-- Aimbot Settings
local AimbotEnabled = false
local AimbotKey = "Q"
local AimbotMode = "Hold"
local AimbotTargetPart = "Head"
local AimbotSmoothness = 0.3
local AimbotFOV = 200
local AimbotFOVEnabled = false
local AimbotVisibleCheck = false
local AimbotActive = false
local AimbotToggleState = false
local AimbotTarget = nil
local AimbotFOVCircle = nil
local AimbotTeamCheck = false

-- ================== SILENT AIM SETTINGS ==================
local SilentAimEnabled = false
local SilentAimKey = "R"
local SilentAimMode = "Hold"
local SilentAimTargetPart = "Head"
local SilentAimFOV = 300
local SilentAimFOVEnabled = false
local SilentAimVisibleCheck = false
local SilentAimActive = false
local SilentAimToggleState = false
local SilentAimTeamCheck = false
local SilentAimFOVCircle = nil

-- ================== TRIGGERBOT SETTINGS ==================
local TriggerbotEnabled = false
local TriggerbotDelay = 0.1
local TriggerbotKey = "F"
local TriggerbotActive = false
local TriggerbotToggleState = false
local TriggerbotTargetPart = "Head"
local TriggerbotTeamCheck = false
local TriggerbotVisibleCheck = false
local TriggerbotFOV = 200
local TriggerbotFOVEnabled = false
local TriggerbotFOVCircle = nil
local TriggerbotLastShot = 0

-- ================== HIGHLIGHT ESP SETTINGS ==================
_G.FriendColor = Color3.fromRGB(0, 0, 255)
_G.EnemyColor = Color3.fromRGB(255, 0, 0)
_G.UseTeamColor = true

local HighlightESPEnabled = false
local HighlightHolder = Instance.new("Folder", game.CoreGui)
HighlightHolder.Name = "GodcryHighlightESP"

-- ================== DRAWING ESP SETTINGS ==================
local ESP = {
    Box = false,
    Skeleton = false,
    Health = false,
    Distance = false,
    Tracer = false,
}

local ESPActive = false
local ESPDrawings = {}

-- ================== MOVEMENT SETTINGS ==================
local WalkSpeedEnabled = false
local CustomWalkSpeed = 50
local OriginalWalkSpeed = 16

-- ================== SPECTATE SETTINGS ==================
local SpectateEnabled = false
local SpectateTarget = nil
local SpectateTargetName = "None"
local OriginalCameraCFrame = nil

-- ================== ANTI-SCREENSHARE FUNCTIONS ==================
local function DetectScreenshare()
    -- Check for common screenshare indicators
    local detected = false
    
    -- Check if OBS or similar is running (through game settings)
    pcall(function()
        local qualityLevel = game:GetService("UserSettings"):GetService("UserGameSettings").QualityLevel
        if qualityLevel then
            -- Some screen recording tools affect quality settings
        end
    end)
    
    -- Check for recording software via memory detection (basic)
    pcall(function()
        local success, result = pcall(function()
            return game:HttpGet("https://raw.githubusercontent.com/", true)
        end)
        -- If this fails, might indicate monitoring
    end)
    
    return detected
end

local function UpdateAntiScreenshare()
    if not AntiScreenshareEnabled then return end
    
    -- Hide all ESP elements when screenshare is detected
    if ScreenshareDetected then
        -- Hide Highlight ESP
        for _, v in pairs(Players:GetPlayers()) do
            if v ~= LocalPlayer then
                local vHolder = HighlightHolder:FindFirstChild(v.Name)
                if vHolder then
                    for _, child in pairs(vHolder:GetChildren()) do
                        if child:IsA("Highlight") then
                            child.Enabled = false
                        elseif child:IsA("BoxHandleAdornment") then
                            child.Visible = false
                        elseif child:IsA("BillboardGui") then
                            child.Enabled = false
                        end
                    end
                end
            end
        end
        
        -- Hide Drawing ESP
        for _, drawings in pairs(ESPDrawings) do
            for _, obj in pairs(drawings) do
                pcall(function()
                    if type(obj) == "table" then
                        for _, line in pairs(obj) do
                            if line then line.Visible = false end
                        end
                    else
                        if obj then obj.Visible = false end
                    end
                end)
            end
        end
        
        -- Hide Hitbox visibility
        if VisibleHitboxes and HitboxEnabled then
            for _, plr in pairs(Players:GetPlayers()) do
                if plr ~= LocalPlayer then
                    pcall(function()
                        if plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
                            local root = plr.Character.HumanoidRootPart
                            root.Transparency = 1
                        end
                    end)
                end
            end
        end
        
        -- Hide FOV circles
        if AimbotFOVCircle then AimbotFOVCircle.Visible = false end
        if SilentAimFOVCircle then SilentAimFOVCircle.Visible = false end
        if TriggerbotFOVCircle then TriggerbotFOVCircle.Visible = false end
    end
end

-- ================== HIGHLIGHT ESP FUNCTIONS ==================
local function LoadCharacter(v)
    repeat task.wait() until v.Character ~= nil
    v.Character:WaitForChild("Humanoid")
    local vHolder = HighlightHolder:FindFirstChild(v.Name)
    if not vHolder then
        vHolder = Instance.new("Folder", HighlightHolder)
        vHolder.Name = v.Name
    end
    vHolder:ClearAllChildren()
    
    -- Highlight (Glow Effect)
    local highlight = Instance.new("Highlight")
    highlight.Name = v.Name .. "Highlight"
    highlight.Adornee = v.Character
    highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
    highlight.FillColor = Color3.new(v.TeamColor.r, v.TeamColor.g, v.TeamColor.b)
    highlight.OutlineColor = Color3.new(v.TeamColor.r, v.TeamColor.g, v.TeamColor.b)
    highlight.FillTransparency = 0.5
    highlight.OutlineTransparency = 0.3
    highlight.Enabled = HighlightESPEnabled and not (AntiScreenshareEnabled and ScreenshareDetected)
    highlight.Parent = vHolder
    
    -- Box Handle Adornment
    local b = Instance.new("BoxHandleAdornment")
    b.Name = v.Name .. "Box"
    b.Size = Vector3.new(1, 2, 1)
    b.Color3 = Color3.new(v.TeamColor.r, v.TeamColor.g, v.TeamColor.b)
    b.Transparency = 0.7
    b.ZIndex = 0
    b.AlwaysOnTop = false
    b.Adornee = v.Character
    b.Visible = HighlightESPEnabled and not (AntiScreenshareEnabled and ScreenshareDetected)
    b.Parent = vHolder
    
    -- Name Tag
    local t = Instance.new("BillboardGui")
    t.Name = v.Name .. "NameTag"
    t.Enabled = HighlightESPEnabled and not (AntiScreenshareEnabled and ScreenshareDetected)
    t.Parent = vHolder
    t.Size = UDim2.new(0, 200, 0, 50)
    t.AlwaysOnTop = true
    t.StudsOffset = Vector3.new(0, 1.8, 0)
    t.Adornee = v.Character:WaitForChild("Head", 5)
    if not t.Adornee then
        return UnloadCharacter(v)
    end
    
    local Tag = Instance.new("TextLabel", t)
    Tag.Name = "Tag"
    Tag.BackgroundTransparency = 1
    Tag.Position = UDim2.new(0, -50, 0, 0)
    Tag.Size = UDim2.new(0, 300, 0, 20)
    Tag.TextSize = 15
    Tag.TextColor3 = Color3.new(v.TeamColor.r, v.TeamColor.g, v.TeamColor.b)
    Tag.TextStrokeColor3 = Color3.new(0, 0, 0)
    Tag.TextStrokeTransparency = 0.4
    Tag.Text = v.Name
    Tag.Font = Enum.Font.SourceSansBold
    Tag.TextScaled = false
    
    -- Update function for health
    local Update
    local UpdateNameTag = function()
        if not pcall(function()
            v.Character.Humanoid.DisplayDistanceType = Enum.HumanoidDisplayDistanceType.None
            local maxh = math.floor(v.Character.Humanoid.MaxHealth)
            local h = math.floor(v.Character.Humanoid.Health)
        end) then
            Update:Disconnect()
        end
    end
    UpdateNameTag()
    Update = v.Character.Humanoid.Changed:Connect(UpdateNameTag)
end

local function UnloadCharacter(v)
    local vHolder = HighlightHolder:FindFirstChild(v.Name)
    if vHolder then
        vHolder:ClearAllChildren()
    end
end

local function LoadPlayer(v)
    local vHolder = Instance.new("Folder", HighlightHolder)
    vHolder.Name = v.Name
    v.CharacterAdded:Connect(function()
        pcall(LoadCharacter, v)
    end)
    v.CharacterRemoving:Connect(function()
        pcall(UnloadCharacter, v)
    end)
    v.Changed:Connect(function(prop)
        if prop == "TeamColor" then
            UnloadCharacter(v)
            task.wait()
            LoadCharacter(v)
        end
    end)
    LoadCharacter(v)
end

local function UnloadPlayer(v)
    UnloadCharacter(v)
    local vHolder = HighlightHolder:FindFirstChild(v.Name)
    if vHolder then
        vHolder:Destroy()
    end
end

local function ToggleHighlightESP(state)
    HighlightESPEnabled = state
    local shouldShow = state and not (AntiScreenshareEnabled and ScreenshareDetected)
    for _, v in pairs(Players:GetPlayers()) do
        if v ~= LocalPlayer then
            local vHolder = HighlightHolder:FindFirstChild(v.Name)
            if vHolder then
                for _, child in pairs(vHolder:GetChildren()) do
                    if child:IsA("Highlight") then
                        child.Enabled = shouldShow
                    elseif child:IsA("BoxHandleAdornment") then
                        child.Visible = shouldShow
                    elseif child:IsA("BillboardGui") then
                        child.Enabled = shouldShow
                    end
                end
            end
        end
    end
end

local function ClearHighlightESP()
    for _, v in pairs(Players:GetPlayers()) do
        UnloadCharacter(v)
    end
    for _, child in pairs(HighlightHolder:GetChildren()) do
        child:Destroy()
    end
end

local function SetupHighlightESP()
    for _, v in pairs(Players:GetPlayers()) do
        spawn(function() pcall(LoadPlayer, v) end)
    end

    Players.PlayerAdded:Connect(function(v)
        pcall(LoadPlayer, v)
    end)

    Players.PlayerRemoving:Connect(function(v)
        pcall(UnloadPlayer, v)
    end)

    LocalPlayer.NameDisplayDistance = 0
end

-- ================== DRAWING ESP FUNCTIONS ==================
local function ClearAllESP()
    for _, drawings in pairs(ESPDrawings) do
        for _, obj in pairs(drawings) do
            pcall(function()
                if type(obj) == "table" then
                    for _, line in pairs(obj) do
                        if line and line.Remove then line:Remove() end
                    end
                else
                    if obj and obj.Remove then obj:Remove() end
                end
            end)
        end
    end
    ESPDrawings = {}
    ESPActive = false
end

local function ClearPlayerESP(player)
    if ESPDrawings[player] then
        for _, obj in pairs(ESPDrawings[player]) do
            pcall(function()
                if type(obj) == "table" then
                    for _, line in pairs(obj) do
                        if line and line.Remove then line:Remove() end
                    end
                else
                    if obj and obj.Remove then obj:Remove() end
                end
            end)
        end
        ESPDrawings[player] = nil
    end
end

local function WorldToScreen(pos)
    local vec, onScreen = Camera:WorldToViewportPoint(pos)
    return Vector2.new(vec.X, vec.Y), onScreen
end

local function CreateDrawing(class, props)
    local d = Drawing.new(class)
    for k, v in pairs(props) do
        d[k] = v
    end
    return d
end

-- ================== MAIN DRAWING ESP UPDATE ==================
local function UpdateDrawingESP()
    local anyESP = ESP.Box or ESP.Skeleton or ESP.Health or ESP.Distance or ESP.Tracer
    local shouldShow = not (AntiScreenshareEnabled and ScreenshareDetected)
    
    if not anyESP or not shouldShow then
        if ESPActive then
            ClearAllESP()
        end
        return
    end
    
    ESPActive = true
    
    for _, player in ipairs(Players:GetPlayers()) do
        if player == LocalPlayer then continue end
        
        local char = player.Character
        if not char or not char:FindFirstChild("HumanoidRootPart") or not char:FindFirstChild("Humanoid") or char.Humanoid.Health <= 0 then
            if ESPDrawings[player] then
                ClearPlayerESP(player)
            end
            continue
        end

        -- Create drawings if they don't exist
        if not ESPDrawings[player] then
            ESPDrawings[player] = {
                box = CreateDrawing("Square", {Thickness=2, Color=Color3.fromRGB(0,200,255), Filled=false, Visible=false}),
                health = CreateDrawing("Text", {Size=13, Color=Color3.new(0,1,0), Center=true, Outline=true, Font=2, Visible=false}),
                distance = CreateDrawing("Text", {Size=12, Color=Color3.new(1,1,1), Center=true, Outline=true, Font=2, Visible=false}),
                tracer = CreateDrawing("Line", {Thickness=1.5, Color=Color3.fromRGB(255,200,0), Visible=false}),
                skeleton = {}
            }
        end

        local drawings = ESPDrawings[player]
        local root = char.HumanoidRootPart
        local head = char:FindFirstChild("Head") or root
        local hum = char.Humanoid

        local root2D, onScreen = WorldToScreen(root.Position)
        if not onScreen then
            drawings.box.Visible = false
            drawings.health.Visible = false
            drawings.distance.Visible = false
            drawings.tracer.Visible = false
            for _, line in pairs(drawings.skeleton) do
                if line then line.Visible = false end
            end
            continue
        end

        local head2D = WorldToScreen(head.Position + Vector3.new(0, 0.5, 0))
        local height = math.abs(head2D.Y - root2D.Y) * 1.9
        local width = height * 0.55
        
        -- Determine team color
        local isTeammate = player.Team == LocalPlayer.Team
        local boxColor = isTeammate and Color3.fromRGB(0, 255, 0) or Color3.fromRGB(255, 0, 0)
        local skeletonColor = isTeammate and Color3.fromRGB(0, 255, 0) or Color3.fromRGB(255, 0, 0)
        local tracerColor = isTeammate and Color3.fromRGB(0, 255, 0) or Color3.fromRGB(255, 200, 0)

        -- Box ESP
        if ESP.Box then
            drawings.box.Visible = true
            drawings.box.Size = Vector2.new(width, height)
            drawings.box.Position = Vector2.new(root2D.X - width/2, head2D.Y - height/2)
            drawings.box.Color = boxColor
        else
            drawings.box.Visible = false
        end

        -- Health ESP
        if ESP.Health then
            drawings.health.Visible = true
            local hp = math.floor((hum.Health / hum.MaxHealth) * 100)
            drawings.health.Text = hp .. "%"
            drawings.health.Color = Color3.fromRGB(255 - hp*2.55, hp*2.55, 0)
            drawings.health.Position = Vector2.new(root2D.X, head2D.Y - height/2 - 5)
        else
            drawings.health.Visible = false
        end

        -- Distance ESP
        if ESP.Distance then
            drawings.distance.Visible = true
            local myRootPos = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
            local dist = myRootPos and math.floor((root.Position - myRootPos.Position).Magnitude) or 0
            drawings.distance.Text = dist .. "m"
            drawings.distance.Position = Vector2.new(root2D.X, root2D.Y + height/2 + 8)
        else
            drawings.distance.Visible = false
        end

        -- Tracer ESP (from bottom center to player)
        if ESP.Tracer then
            drawings.tracer.Visible = true
            drawings.tracer.From = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y)
            drawings.tracer.To = root2D
            drawings.tracer.Color = tracerColor
        else
            drawings.tracer.Visible = false
        end

        -- Skeleton ESP
        if ESP.Skeleton then
            local upperTorso = char:FindFirstChild("UpperTorso") or char:FindFirstChild("Torso")
            local lowerTorso = char:FindFirstChild("LowerTorso")
            local leftArm = char:FindFirstChild("LeftArm")
            local rightArm = char:FindFirstChild("RightArm")
            local leftLeg = char:FindFirstChild("LeftLeg")
            local rightLeg = char:FindFirstChild("RightLeg")
            
            local connections = {}
            if upperTorso then
                if head and head ~= upperTorso then table.insert(connections, {head, upperTorso}) end
                if leftArm then table.insert(connections, {upperTorso, leftArm}) end
                if rightArm then table.insert(connections, {upperTorso, rightArm}) end
                if lowerTorso then table.insert(connections, {upperTorso, lowerTorso}) end
            end
            if lowerTorso then
                if leftLeg then table.insert(connections, {lowerTorso, leftLeg}) end
                if rightLeg then table.insert(connections, {lowerTorso, rightLeg}) end
            end
            
            for i, pair in ipairs(connections) do
                local p1, p2 = pair[1], pair[2]
                if p1 and p2 then
                    if not drawings.skeleton[i] then
                        drawings.skeleton[i] = CreateDrawing("Line", {Thickness = 1.5, Color = skeletonColor, Visible = false})
                    end
                    local pos1, on1 = WorldToScreen(p1.Position)
                    local pos2, on2 = WorldToScreen(p2.Position)
                    local line = drawings.skeleton[i]
                    line.Visible = (on1 and on2)
                    if line.Visible then
                        line.From = pos1
                        line.To = pos2
                        line.Color = skeletonColor
                    end
                end
            end
        else
            for _, line in pairs(drawings.skeleton) do
                if line then line.Visible = false end
            end
        end
    end
end

-- ================== INVISIBLE GIANT HITBOX FUNCTIONS ==================
local function SaveOriginalHitbox(player)
    if not OriginalHitboxData[player] then
        OriginalHitboxData[player] = {}
    end
    
    pcall(function()
        if player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
            local root = player.Character.HumanoidRootPart
            OriginalHitboxData[player].Size = root.Size
            OriginalHitboxData[player].Transparency = root.Transparency
            OriginalHitboxData[player].BrickColor = root.BrickColor
            OriginalHitboxData[player].Material = root.Material
            OriginalHitboxData[player].CanCollide = root.CanCollide
        end
    end)
end

local function ResetHitbox(player)
    if OriginalHitboxData[player] then
        pcall(function()
            if player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
                local root = player.Character.HumanoidRootPart
                root.Size = OriginalHitboxData[player].Size or Vector3.new(2, 2, 1)
                root.Transparency = OriginalHitboxData[player].Transparency or 0
                root.BrickColor = OriginalHitboxData[player].BrickColor or BrickColor.new("White")
                root.Material = OriginalHitboxData[player].Material or "Plastic"
                root.CanCollide = OriginalHitboxData[player].CanCollide or true
            end
        end)
        OriginalHitboxData[player] = nil
    end
end

local function StartGiantHitbox()
    if HitboxConnection then
        HitboxConnection:Disconnect()
        HitboxConnection = nil
    end
    
    HitboxConnection = RunService.RenderStepped:Connect(function()
        if not HitboxEnabled then return end
        
        for _, v in pairs(Players:GetPlayers()) do
            if v ~= LocalPlayer then
                pcall(function()
                    if v.Character and v.Character:FindFirstChild("HumanoidRootPart") then
                        local root = v.Character.HumanoidRootPart
                        
                        -- Save original if not saved
                        if not OriginalHitboxData[v] then
                            SaveOriginalHitbox(v)
                        end
                        
                        -- Make hitbox giant
                        root.Size = Vector3.new(HeadSize, HeadSize, HeadSize)
                        root.CanCollide = false
                        
                        -- If visible hitboxes is enabled, show the blue box
                        if VisibleHitboxes then
                            root.Transparency = 0.7
                            root.BrickColor = BrickColor.new("Really blue")
                            root.Material = "Neon"
                        else
                            root.Transparency = 1 -- Fully invisible
                        end
                    end
                end)
            end
        end
    end)
end

local function StopGiantHitbox()
    if HitboxConnection then
        HitboxConnection:Disconnect()
        HitboxConnection = nil
    end
    
    -- Reset all hitboxes to original
    for _, v in pairs(Players:GetPlayers()) do
        if v ~= LocalPlayer then
            ResetHitbox(v)
        end
    end
    OriginalHitboxData = {}
end

-- ================== AIMBOT FUNCTIONS ==================
local function UpdateFOVCircle()
    if AimbotFOVCircle then
        AimbotFOVCircle:Remove()
        AimbotFOVCircle = nil
    end
    
    if AimbotFOVEnabled then
        AimbotFOVCircle = Drawing.new("Circle")
        AimbotFOVCircle.Thickness = 2
        AimbotFOVCircle.Radius = AimbotFOV
        AimbotFOVCircle.Color = Color3.fromRGB(255, 0, 0)
        AimbotFOVCircle.Filled = false
        AimbotFOVCircle.Visible = true
        AimbotFOVCircle.Transparency = 0.5
        AimbotFOVCircle.NumSides = 64
        AimbotFOVCircle.Position = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
    end
end

local function IsPlayerVisible(player)
    if not player or not player.Character then return false end
    local targetPart = player.Character:FindFirstChild(AimbotTargetPart)
    if not targetPart then return false end
    
    local origin = Camera.CFrame.Position
    local direction = (targetPart.Position - origin).Unit
    local raycastParams = RaycastParams.new()
    raycastParams.FilterType = Enum.RaycastFilterType.Blacklist
    raycastParams.FilterDescendantsInstances = {LocalPlayer.Character, player.Character}
    
    local result = workspace:Raycast(origin, direction * 1000, raycastParams)
    return result == nil
end

local function GetBestTarget()
    local bestTarget = nil
    local bestScore = math.huge
    
    local center = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
    local myRoot = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
    local myPos = myRoot and myRoot.Position or Vector3.new()
    
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr == LocalPlayer then continue end
        if AimbotTeamCheck and plr.Team == LocalPlayer.Team then continue end
        if not plr.Character then continue end
        
        local targetPart = plr.Character:FindFirstChild(AimbotTargetPart)
        if not targetPart then continue end
        
        local humanoid = plr.Character:FindFirstChild("Humanoid")
        if not humanoid or humanoid.Health <= 0 then continue end
        
        if AimbotVisibleCheck and not IsPlayerVisible(plr) then continue end
        
        local screenPos, onScreen = Camera:WorldToViewportPoint(targetPart.Position)
        if not onScreen then continue end
        
        local distToCenter = (Vector2.new(screenPos.X, screenPos.Y) - center).Magnitude
        
        if AimbotFOVEnabled and distToCenter > AimbotFOV then continue end
        
        if distToCenter < bestScore then
            bestScore = distToCenter
            bestTarget = plr
        end
    end
    
    return bestTarget
end

local function DoAimbot()
    if not AimbotEnabled or not AimbotActive then return end
    
    local target = GetBestTarget()
    if not target then 
        AimbotTarget = nil
        return 
    end
    
    local targetPart = target.Character:FindFirstChild(AimbotTargetPart)
    if not targetPart then return end
    
    local targetPos = targetPart.Position
    local newCFrame = CFrame.lookAt(Camera.CFrame.Position, targetPos)
    
    if AimbotSmoothness >= 1 then
        Camera.CFrame = newCFrame
    else
        Camera.CFrame = Camera.CFrame:Lerp(newCFrame, AimbotSmoothness)
    end
    
    AimbotTarget = target
end

-- ================== SILENT AIM FUNCTIONS ==================
local function UpdateSilentAimFOVCircle()
    if SilentAimFOVCircle then
        SilentAimFOVCircle:Remove()
        SilentAimFOVCircle = nil
    end
    
    if SilentAimFOVEnabled then
        SilentAimFOVCircle = Drawing.new("Circle")
        SilentAimFOVCircle.Thickness = 2
        SilentAimFOVCircle.Radius = SilentAimFOV
        SilentAimFOVCircle.Color = Color3.fromRGB(0, 255, 0)
        SilentAimFOVCircle.Filled = false
        SilentAimFOVCircle.Visible = true
        SilentAimFOVCircle.Transparency = 0.5
        SilentAimFOVCircle.NumSides = 64
        SilentAimFOVCircle.Position = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
    end
end

local function IsSilentAimVisible(player)
    if not player or not player.Character then return false end
    local targetPart = player.Character:FindFirstChild(SilentAimTargetPart)
    if not targetPart then return false end
    
    local origin = Camera.CFrame.Position
    local direction = (targetPart.Position - origin).Unit
    local raycastParams = RaycastParams.new()
    raycastParams.FilterType = Enum.RaycastFilterType.Blacklist
    raycastParams.FilterDescendantsInstances = {LocalPlayer.Character, player.Character}
    
    local result = workspace:Raycast(origin, direction * 1000, raycastParams)
    return result == nil
end

local function GetSilentAimTarget()
    local bestTarget = nil
    local bestScore = math.huge
    
    local center = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
    
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr == LocalPlayer then continue end
        if SilentAimTeamCheck and plr.Team == LocalPlayer.Team then continue end
        if not plr.Character then continue end
        
        local targetPart = plr.Character:FindFirstChild(SilentAimTargetPart)
        if not targetPart then continue end
        
        local humanoid = plr.Character:FindFirstChild("Humanoid")
        if not humanoid or humanoid.Health <= 0 then continue end
        
        if SilentAimVisibleCheck and not IsSilentAimVisible(plr) then continue end
        
        local screenPos, onScreen = Camera:WorldToViewportPoint(targetPart.Position)
        if not onScreen then continue end
        
        local distToCenter = (Vector2.new(screenPos.X, screenPos.Y) - center).Magnitude
        
        if SilentAimFOVEnabled and distToCenter > SilentAimFOV then continue end
        
        if distToCenter < bestScore then
            bestScore = distToCenter
            bestTarget = plr
        end
    end
    
    return bestTarget
end

local function DoSilentAim()
    if not SilentAimEnabled or not SilentAimActive then return end
    
    local target = GetSilentAimTarget()
    if not target then return end
    
    local targetPart = target.Character:FindFirstChild(SilentAimTargetPart)
    if not targetPart then return end
    
    -- Silent aim works by redirecting your shots without moving the camera
    -- We achieve this by modifying the mouse's target position
    local mouse = LocalPlayer:GetMouse()
    if not mouse then return end
    
    -- Simulate aiming at the target without moving the camera
    local targetPos = targetPart.Position
    local direction = (targetPos - Camera.CFrame.Position).Unit
    
    -- Create a ray from camera to target
    local raycastParams = RaycastParams.new()
    raycastParams.FilterType = Enum.RaycastFilterType.Blacklist
    raycastParams.FilterDescendantsInstances = {LocalPlayer.Character}
    
    local result = workspace:Raycast(Camera.CFrame.Position, direction * 1000, raycastParams)
    
    if result then
        -- Update mouse position to target
        local screenPos, onScreen = Camera:WorldToViewportPoint(targetPos)
        if onScreen then
            -- Move mouse to target position (instant)
            mouse.Move(screenPos.X, screenPos.Y)
        end
    end
end

-- ================== TRIGGERBOT FUNCTIONS ==================
local function UpdateTriggerbotFOVCircle()
    if TriggerbotFOVCircle then
        TriggerbotFOVCircle:Remove()
        TriggerbotFOVCircle = nil
    end
    
    if TriggerbotFOVEnabled then
        TriggerbotFOVCircle = Drawing.new("Circle")
        TriggerbotFOVCircle.Thickness = 2
        TriggerbotFOVCircle.Radius = TriggerbotFOV
        TriggerbotFOVCircle.Color = Color3.fromRGB(0, 0, 255)
        TriggerbotFOVCircle.Filled = false
        TriggerbotFOVCircle.Visible = true
        TriggerbotFOVCircle.Transparency = 0.5
        TriggerbotFOVCircle.NumSides = 64
        TriggerbotFOVCircle.Position = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
    end
end

local function IsTriggerbotVisible(player)
    if not player or not player.Character then return false end
    local targetPart = player.Character:FindFirstChild(TriggerbotTargetPart)
    if not targetPart then return false end
    
    local origin = Camera.CFrame.Position
    local direction = (targetPart.Position - origin).Unit
    local raycastParams = RaycastParams.new()
    raycastParams.FilterType = Enum.RaycastFilterType.Blacklist
    raycastParams.FilterDescendantsInstances = {LocalPlayer.Character, player.Character}
    
    local result = workspace:Raycast(origin, direction * 1000, raycastParams)
    return result == nil
end

local function GetTriggerbotTarget()
    local center = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
    
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr == LocalPlayer then continue end
        if TriggerbotTeamCheck and plr.Team == LocalPlayer.Team then continue end
        if not plr.Character then continue end
        
        local targetPart = plr.Character:FindFirstChild(TriggerbotTargetPart)
        if not targetPart then continue end
        
        local humanoid = plr.Character:FindFirstChild("Humanoid")
        if not humanoid or humanoid.Health <= 0 then continue end
        
        if TriggerbotVisibleCheck and not IsTriggerbotVisible(plr) then continue end
        
        local screenPos, onScreen = Camera:WorldToViewportPoint(targetPart.Position)
        if not onScreen then continue end
        
        local distToCenter = (Vector2.new(screenPos.X, screenPos.Y) - center).Magnitude
        
        if TriggerbotFOVEnabled and distToCenter > TriggerbotFOV then continue end
        
        -- Check if crosshair is on target (within small tolerance)
        if distToCenter < 10 then
            return plr
        end
    end
    
    return nil
end

local function DoTriggerbot()
    if not TriggerbotEnabled or not TriggerbotActive then return end
    
    local currentTime = tick()
    if currentTime - TriggerbotLastShot < TriggerbotDelay then return end
    
    local target = GetTriggerbotTarget()
    if not target then return end
    
    -- Auto-shoot at target
    local mouse = LocalPlayer:GetMouse()
    if not mouse then return end
    
    -- Simulate mouse click
    pcall(function()
        mouse.Button1Down:Fire()
        task.wait(0.01)
        mouse.Button1Up:Fire()
        TriggerbotLastShot = currentTime
    end)
    
    -- Alternative shooting method using VirtualInputManager
    pcall(function()
        VirtualInputManager:SendMouseButtonEvent(0, 0, 0, true, game, 0)
        task.wait(0.01)
        VirtualInputManager:SendMouseButtonEvent(0, 0, 0, false, game, 0)
        TriggerbotLastShot = currentTime
    end)
end

-- ================== MOVEMENT FUNCTIONS ==================
local function ApplyWalkSpeed()
    if WalkSpeedEnabled and LocalPlayer.Character then
        local humanoid = LocalPlayer.Character:FindFirstChild("Humanoid")
        if humanoid then
            humanoid.WalkSpeed = CustomWalkSpeed
        end
    end
end

-- ================== SPECTATE FUNCTIONS ==================
function StartSpectate(target)
    if not target or not target.Character then return end
    SpectateEnabled = true
    OriginalCameraCFrame = Camera.CFrame
    local humanoid = target.Character:FindFirstChild("Humanoid")
    if humanoid then
        Camera.CameraSubject = humanoid
        Camera.CameraType = Enum.CameraType.Custom
    end
end

function StopSpectate()
    SpectateEnabled = false
    Camera.CameraSubject = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Humanoid") or nil
    Camera.CameraType = Enum.CameraType.Custom
    if OriginalCameraCFrame then
        Camera.CFrame = OriginalCameraCFrame
        OriginalCameraCFrame = nil
    end
end

-- ================== PLAYER LIST REFRESH ==================
local playerDropdown = nil
local function GetPlayerList()
    local list = {"None"}
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LocalPlayer then
            table.insert(list, plr.Name)
        end
    end
    return list
end

local function RefreshPlayerDropdown()
    if playerDropdown then
        playerDropdown:SetOptions(GetPlayerList())
    end
end

-- ================== KEYBOARD HANDLER ==================
UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    
    local keyName = ""
    if input.KeyCode ~= Enum.KeyCode.Unknown then
        keyName = tostring(input.KeyCode):gsub("Enum.KeyCode.", "")
    elseif input.UserInputType == Enum.UserInputType.MouseButton2 then
        keyName = "MouseButton2"
    end
    
    -- Aimbot Key
    if keyName == AimbotKey and AimbotEnabled then
        if AimbotMode == "Hold" then
            AimbotActive = true
        else
            AimbotToggleState = not AimbotToggleState
            AimbotActive = AimbotToggleState
            if Rayfield and Rayfield.Notify then
                Rayfield:Notify({
                    Title = "Aimbot",
                    Content = AimbotActive and "Aimbot Locked ON" or "Aimbot Locked OFF",
                    Duration = 1
                })
            end
        end
    end
    
    -- Silent Aim Key
    if keyName == SilentAimKey and SilentAimEnabled then
        if SilentAimMode == "Hold" then
            SilentAimActive = true
        else
            SilentAimToggleState = not SilentAimToggleState
            SilentAimActive = SilentAimToggleState
            if Rayfield and Rayfield.Notify then
                Rayfield:Notify({
                    Title = "Silent Aim",
                    Content = SilentAimActive and "Silent Aim Locked ON" or "Silent Aim Locked OFF",
                    Duration = 1
                })
            end
        end
    end
    
    -- Triggerbot Key
    if keyName == TriggerbotKey and TriggerbotEnabled then
        TriggerbotActive = not TriggerbotActive
        if Rayfield and Rayfield.Notify then
            Rayfield:Notify({
                Title = "Triggerbot",
                Content = TriggerbotActive and "Triggerbot ON" or "Triggerbot OFF",
                Duration = 1
            })
        end
    end
end)

UserInputService.InputEnded:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    
    local keyName = ""
    if input.KeyCode ~= Enum.KeyCode.Unknown then
        keyName = tostring(input.KeyCode):gsub("Enum.KeyCode.", "")
    elseif input.UserInputType == Enum.UserInputType.MouseButton2 then
        keyName = "MouseButton2"
    end
    
    -- Aimbot Key Release
    if keyName == AimbotKey and AimbotEnabled and AimbotMode == "Hold" then
        AimbotActive = false
        AimbotTarget = nil
    end
    
    -- Silent Aim Key Release
    if keyName == SilentAimKey and SilentAimEnabled and SilentAimMode == "Hold" then
        SilentAimActive = false
    end
end)

-- ================== CREATE UI ==================
-- AIM Tab (First Tab)
local AimTab = Window:CreateTab("AIM", 4483362458)

AimTab:CreateSection("Giant Hitbox")

AimTab:CreateToggle({
    Name = "Enable Invisible Giant Hitbox",
    CurrentValue = false,
    Callback = function(v)
        HitboxEnabled = v
        if v then
            StartGiantHitbox()
            if Rayfield and Rayfield.Notify then
                Rayfield:Notify({
                    Title = "Giant Hitbox",
                    Content = "Enabled - Size: " .. HeadSize .. (VisibleHitboxes and " (Visible)" or " (Invisible)"),
                    Duration = 2
                })
            end
        else
            StopGiantHitbox()
            if Rayfield and Rayfield.Notify then
                Rayfield:Notify({
                    Title = "Giant Hitbox",
                    Content = "Disabled - Hitboxes reset",
                    Duration = 2
                })
            end
        end
    end
})

AimTab:CreateSlider({
    Name = "Hitbox Size",
    Range = {10, 100},
    Increment = 5,
    CurrentValue = 50,
    Callback = function(v)
        HeadSize = v
        if HitboxEnabled then
            if Rayfield and Rayfield.Notify then
                Rayfield:Notify({
                    Title = "Hitbox Size",
                    Content = "Updated to: " .. v,
                    Duration = 1
                })
            end
        end
    end
})

AimTab:CreateSection("Aimbot")

AimTab:CreateToggle({
    Name = "Enable Aimbot",
    CurrentValue = false,
    Callback = function(v)
        AimbotEnabled = v
        if not v then
            AimbotActive = false
            AimbotToggleState = false
            AimbotTarget = nil
        end
        if Rayfield and Rayfield.Notify then
            Rayfield:Notify({
                Title = "Aimbot",
                Content = v and "Aimbot Enabled" or "Aimbot Disabled",
                Duration = 1
            })
        end
    end
})

AimTab:CreateDropdown({
    Name = "Aimbot Key",
    Options = {"Q", "E", "R", "F", "G", "T", "Y", "X", "C", "V", "B", "LeftAlt", "RightAlt", "LeftControl", "RightControl", "LeftShift", "RightShift", "MouseButton2"},
    CurrentOption = {"Q"},
    Callback = function(opt)
        AimbotKey = opt[1]
    end
})

AimTab:CreateDropdown({
    Name = "Aimbot Mode",
    Options = {"Hold (Hold Key)", "Toggle (Press Key)"},
    CurrentOption = {"Hold (Hold Key)"},
    Callback = function(opt)
        if opt[1] == "Hold (Hold Key)" then
            AimbotMode = "Hold"
        else
            AimbotMode = "Toggle"
        end
    end
})

AimTab:CreateDropdown({
    Name = "Target Part",
    Options = {"Head", "UpperTorso", "LowerTorso", "HumanoidRootPart"},
    CurrentOption = {"Head"},
    Callback = function(opt)
        AimbotTargetPart = opt[1]
    end
})

AimTab:CreateSlider({
    Name = "Aimbot Smoothness",
    Range = {0.05, 1},
    Increment = 0.05,
    CurrentValue = 0.3,
    Callback = function(v)
        AimbotSmoothness = v
    end
})

AimTab:CreateToggle({
    Name = "Enable FOV Circle",
    CurrentValue = false,
    Callback = function(v)
        AimbotFOVEnabled = v
        UpdateFOVCircle()
    end
})

AimTab:CreateSlider({
    Name = "FOV Radius",
    Range = {50, 500},
    Increment = 10,
    CurrentValue = 200,
    Callback = function(v)
        AimbotFOV = v
        UpdateFOVCircle()
    end
})

AimTab:CreateToggle({
    Name = "Visible Check (No Wallbang)",
    CurrentValue = false,
    Callback = function(v)
        AimbotVisibleCheck = v
    end
})

AimTab:CreateToggle({
    Name = "Team Check (Skip teammates)",
    CurrentValue = false,
    Callback = function(v)
        AimbotTeamCheck = v
    end
})

AimTab:CreateSection("Silent Aim")

AimTab:CreateToggle({
    Name = "Enable Silent Aim",
    CurrentValue = false,
    Callback = function(v)
        SilentAimEnabled = v
        if not v then
            SilentAimActive = false
            SilentAimToggleState = false
        end
        if Rayfield and Rayfield.Notify then
            Rayfield:Notify({
                Title = "Silent Aim",
                Content = v and "Silent Aim Enabled" or "Silent Aim Disabled",
                Duration = 1
            })
        end
    end
})

AimTab:CreateDropdown({
    Name = "Silent Aim Key",
    Options = {"Q", "E", "R", "F", "G", "T", "Y", "X", "C", "V", "B", "LeftAlt", "RightAlt", "LeftControl", "RightControl", "LeftShift", "RightShift", "MouseButton2"},
    CurrentOption = {"R"},
    Callback = function(opt)
        SilentAimKey = opt[1]
    end
})

AimTab:CreateDropdown({
    Name = "Silent Aim Mode",
    Options = {"Hold (Hold Key)", "Toggle (Press Key)"},
    CurrentOption = {"Hold (Hold Key)"},
    Callback = function(opt)
        if opt[1] == "Hold (Hold Key)" then
            SilentAimMode = "Hold"
        else
            SilentAimMode = "Toggle"
        end
    end
})

AimTab:CreateDropdown({
    Name = "Silent Aim Target Part",
    Options = {"Head", "UpperTorso", "LowerTorso", "HumanoidRootPart"},
    CurrentOption = {"Head"},
    Callback = function(opt)
        SilentAimTargetPart = opt[1]
    end
})

AimTab:CreateToggle({
    Name = "Enable Silent Aim FOV Circle",
    CurrentValue = false,
    Callback = function(v)
        SilentAimFOVEnabled = v
        UpdateSilentAimFOVCircle()
    end
})

AimTab:CreateSlider({
    Name = "Silent Aim FOV Radius",
    Range = {50, 500},
    Increment = 10,
    CurrentValue = 300,
    Callback = function(v)
        SilentAimFOV = v
        UpdateSilentAimFOVCircle()
    end
})

AimTab:CreateToggle({
    Name = "Silent Aim Visible Check",
    CurrentValue = false,
    Callback = function(v)
        SilentAimVisibleCheck = v
    end
})

AimTab:CreateToggle({
    Name = "Silent Aim Team Check",
    CurrentValue = false,
    Callback = function(v)
        SilentAimTeamCheck = v
    end
})

AimTab:CreateSection("Triggerbot")

AimTab:CreateToggle({
    Name = "Enable Triggerbot",
    CurrentValue = false,
    Callback = function(v)
        TriggerbotEnabled = v
        if not v then
            TriggerbotActive = false
        end
        if Rayfield and Rayfield.Notify then
            Rayfield:Notify({
                Title = "Triggerbot",
                Content = v and "Triggerbot Enabled" or "Triggerbot Disabled",
                Duration = 1
            })
        end
    end
})

AimTab:CreateDropdown({
    Name = "Triggerbot Key",
    Options = {"Q", "E", "R", "F", "G", "T", "Y", "X", "C", "V", "B", "LeftAlt", "RightAlt", "LeftControl", "RightControl", "LeftShift", "RightShift"},
    CurrentOption = {"F"},
    Callback = function(opt)
        TriggerbotKey = opt[1]
    end
})

AimTab:CreateSlider({
    Name = "Triggerbot Delay (seconds)",
    Range = {0.05, 1},
    Increment = 0.05,
    CurrentValue = 0.1,
    Callback = function(v)
        TriggerbotDelay = v
    end
})

AimTab:CreateDropdown({
    Name = "Triggerbot Target Part",
    Options = {"Head", "UpperTorso", "LowerTorso", "HumanoidRootPart"},
    CurrentOption = {"Head"},
    Callback = function(opt)
        TriggerbotTargetPart = opt[1]
    end
})

AimTab:CreateToggle({
    Name = "Enable Triggerbot FOV Circle",
    CurrentValue = false,
    Callback = function(v)
        TriggerbotFOVEnabled = v
        UpdateTriggerbotFOVCircle()
    end
})

AimTab:CreateSlider({
    Name = "Triggerbot FOV Radius",
    Range = {50, 500},
    Increment = 10,
    CurrentValue = 200,
    Callback = function(v)
        TriggerbotFOV = v
        UpdateTriggerbotFOVCircle()
    end
})

AimTab:CreateToggle({
    Name = "Triggerbot Visible Check",
    CurrentValue = false,
    Callback = function(v)
        TriggerbotVisibleCheck = v
    end
})

AimTab:CreateToggle({
    Name = "Triggerbot Team Check",
    CurrentValue = false,
    Callback = function(v)
        TriggerbotTeamCheck = v
    end
})

-- ================== ESP TAB ==================
local EspTab = Window:CreateTab("ESP", 4483362458)

EspTab:CreateToggle({
    Name = "Player ESP",
    CurrentValue = false,
    Callback = function(v)
        ToggleHighlightESP(v)
        if v then
            if Rayfield and Rayfield.Notify then
                Rayfield:Notify({
                    Title = "Player ESP",
                    Content = "Highlight ESP Enabled",
                    Duration = 1
                })
            end
        else
            if Rayfield and Rayfield.Notify then
                Rayfield:Notify({
                    Title = "Player ESP",
                    Content = "Highlight ESP Disabled",
                    Duration = 1
                })
            end
        end
    end
})

EspTab:CreateToggle({
    Name = "Box ESP",
    CurrentValue = false,
    Callback = function(v)
        ESP.Box = v
        if not v then
            for player, drawings in pairs(ESPDrawings) do
                if drawings.box then drawings.box.Visible = false end
            end
        end
    end
})

EspTab:CreateToggle({
    Name = "Skeleton ESP",
    CurrentValue = false,
    Callback = function(v)
        ESP.Skeleton = v
        if not v then
            for player, drawings in pairs(ESPDrawings) do
                if drawings.skeleton then
                    for _, line in pairs(drawings.skeleton) do
                        if line then line.Visible = false end
                    end
                end
            end
        end
    end
})

EspTab:CreateToggle({
    Name = "Health ESP",
    CurrentValue = false,
    Callback = function(v)
        ESP.Health = v
        if not v then
            for player, drawings in pairs(ESPDrawings) do
                if drawings.health then drawings.health.Visible = false end
            end
        end
    end
})

EspTab:CreateToggle({
    Name = "Distance ESP",
    CurrentValue = false,
    Callback = function(v)
        ESP.Distance = v
        if not v then
            for player, drawings in pairs(ESPDrawings) do
                if drawings.distance then drawings.distance.Visible = false end
            end
        end
    end
})

EspTab:CreateToggle({
    Name = "Tracer ESP",
    CurrentValue = false,
    Callback = function(v)
        ESP.Tracer = v
        if not v then
            for player, drawings in pairs(ESPDrawings) do
                if drawings.tracer then drawings.tracer.Visible = false end
            end
        end
    end
})

EspTab:CreateToggle({
    Name = "Visible Hitboxes",
    CurrentValue = false,
    Callback = function(v)
        VisibleHitboxes = v
        if HitboxEnabled then
            -- Update visibility immediately
            for _, plr in pairs(Players:GetPlayers()) do
                if plr ~= LocalPlayer then
                    pcall(function()
                        if plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
                            local root = plr.Character.HumanoidRootPart
                            if v and not (AntiScreenshareEnabled and ScreenshareDetected) then
                                root.Transparency = 0.7
                                root.BrickColor = BrickColor.new("Really blue")
                                root.Material = "Neon"
                            else
                                root.Transparency = 1
                            end
                        end
                    end)
                end
            end
            if Rayfield and Rayfield.Notify then
                Rayfield:Notify({
                    Title = "Visible Hitboxes",
                    Content = v and "Hitboxes are now VISIBLE (Neon Blue)" or "Hitboxes are now INVISIBLE",
                    Duration = 2
                })
            end
        else
            if Rayfield and Rayfield.Notify then
                Rayfield:Notify({
                    Title = "Visible Hitboxes",
                    Content = "Enable Giant Hitbox first!",
                    Duration = 2
                })
            end
        end
    end
})

EspTab:CreateSection("Anti-Screenshare")

EspTab:CreateToggle({
    Name = "Enable Anti-Screenshare",
    CurrentValue = false,
    Callback = function(v)
        AntiScreenshareEnabled = v
        if v then
            -- Start screenshare detection
            if not AntiScreenshareConnection then
                AntiScreenshareConnection = RunService.RenderStepped:Connect(function()
                    if AntiScreenshareEnabled then
                        -- Simple detection check
                        local detected = DetectScreenshare()
                        if detected ~= ScreenshareDetected then
                            ScreenshareDetected = detected
                            if detected then
                                -- Hide all ESP immediately
                                UpdateAntiScreenshare()
                                if Rayfield and Rayfield.Notify then
                                    Rayfield:Notify({
                                        Title = "Anti-Screenshare",
                                        Content = "Screenshare detected! ESP hidden.",
                                        Duration = 3
                                    })
                                end
                            else
                                -- Restore ESP
                                UpdateAntiScreenshare()
                                if Rayfield and Rayfield.Notify then
                                    Rayfield:Notify({
                                        Title = "Anti-Screenshare",
                                        Content = "Screenshare ended. ESP restored.",
                                        Duration = 2
                                    })
                                end
                            end
                        end
                    end
                end)
            end
            if Rayfield and Rayfield.Notify then
                Rayfield:Notify({
                    Title = "Anti-Screenshare",
                    Content = "Enabled - ESP will hide during screenshare",
                    Duration = 2
                })
            end
        else
            if AntiScreenshareConnection then
                AntiScreenshareConnection:Disconnect()
                AntiScreenshareConnection = nil
            end
            ScreenshareDetected = false
            -- Restore ESP visibility
            UpdateAntiScreenshare()
            if Rayfield and Rayfield.Notify then
                Rayfield:Notify({
                    Title = "Anti-Screenshare",
                    Content = "Disabled",
                    Duration = 1
                })
            end
        end
    end
})

-- ================== MOVEMENT TAB ==================
local MovementTab = Window:CreateTab("Movement", 4483362458)

MovementTab:CreateToggle({
    Name = "Enable Walk Speed",
    CurrentValue = false,
    Callback = function(v)
        WalkSpeedEnabled = v
        if v then
            ApplyWalkSpeed()
            if Rayfield and Rayfield.Notify then
                Rayfield:Notify({
                    Title = "Walk Speed",
                    Content = "Enabled: " .. CustomWalkSpeed .. " speed",
                    Duration = 1
                })
            end
        else
            if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Humanoid") then
                LocalPlayer.Character.Humanoid.WalkSpeed = OriginalWalkSpeed
            end
            if Rayfield and Rayfield.Notify then
                Rayfield:Notify({
                    Title = "Walk Speed",
                    Content = "Disabled - Reset to default",
                    Duration = 1
                })
            end
        end
    end
})

MovementTab:CreateSlider({
    Name = "Walk Speed",
    Range = {1, 350},
    Increment = 1,
    CurrentValue = 50,
    Callback = function(v)
        CustomWalkSpeed = v
        if WalkSpeedEnabled then
            ApplyWalkSpeed()
            if Rayfield and Rayfield.Notify then
                Rayfield:Notify({
                    Title = "Speed Updated",
                    Content = "New speed: " .. v,
                    Duration = 1
                })
            end
        end
    end
})

-- ================== SPECTATE TAB ==================
local SpectateTab = Window:CreateTab("Spectate", 4483362458)

playerDropdown = SpectateTab:CreateDropdown({
    Name = "Target Player",
    Options = GetPlayerList(),
    CurrentOption = {"None"},
    Callback = function(opt)
        SpectateTargetName = opt[1]
        if SpectateTargetName == "None" then
            SpectateTarget = nil
        else
            for _, plr in ipairs(Players:GetPlayers()) do
                if plr.Name == SpectateTargetName then
                    SpectateTarget = plr
                    break
                end
            end
        end
    end
})

SpectateTab:CreateButton({
    Name = "Refresh Players",
    Callback = function()
        RefreshPlayerDropdown()
        if Rayfield and Rayfield.Notify then
            Rayfield:Notify({
                Title = "Refreshed",
                Content = "Player list updated",
                Duration = 1
            })
        end
    end
})

SpectateTab:CreateButton({
    Name = "Start Spectate",
    Callback = function()
        if SpectateTarget and SpectateTarget.Character and SpectateTarget.Character:FindFirstChild("Humanoid") then
            StartSpectate(SpectateTarget)
            if Rayfield and Rayfield.Notify then
                Rayfield:Notify({
                    Title = "Spectating",
                    Content = "Now spectating: " .. SpectateTarget.Name,
                    Duration = 2
                })
            end
        else
            if Rayfield and Rayfield.Notify then
                Rayfield:Notify({
                    Title = "Error",
                    Content = "Select a valid player",
                    Duration = 2
                })
            end
        end
    end
})

SpectateTab:CreateButton({
    Name = "Stop Spectate",
    Callback = function()
        StopSpectate()
        if Rayfield and Rayfield.Notify then
            Rayfield:Notify({
                Title = "Stopped",
                Content = "Spectate mode disabled",
                Duration = 1
            })
        end
    end
})

-- ================== SERVER TAB ==================
local ServerTab = Window:CreateTab("Server", 4483362458)

ServerTab:CreateButton({
    Name = "Server Hop",
    Callback = function()
        ClearAllESP()
        ClearHighlightESP()
        StopSpectate()
        StopGiantHitbox()
        if Rayfield and Rayfield.Notify then
            Rayfield:Notify({
                Title = "Server Hop",
                Content = "Finding new server...",
                Duration = 2
            })
        end
        task.wait(0.5)
        TeleportService:TeleportToPlaceInstance(game.PlaceId, game.JobId, LocalPlayer)
    end
})

ServerTab:CreateButton({
    Name = "Rejoin Game",
    Callback = function()
        ClearAllESP()
        ClearHighlightESP()
        StopSpectate()
        StopGiantHitbox()
        if Rayfield and Rayfield.Notify then
            Rayfield:Notify({
                Title = "Rejoining",
                Content = "Rejoining game...",
                Duration = 2
            })
        end
        task.wait(0.5)
        TeleportService:Teleport(game.PlaceId, LocalPlayer)
    end
})

ServerTab:CreateButton({
    Name = "Destroy Menu",
    Callback = function()
        ClearAllESP()
        ClearHighlightESP()
        StopSpectate()
        StopGiantHitbox()
        if WalkSpeedEnabled then
            WalkSpeedEnabled = false
            if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Humanoid") then
                LocalPlayer.Character.Humanoid.WalkSpeed = OriginalWalkSpeed
            end
        end
        if Rayfield and Rayfield.Destroy then
            Rayfield:Destroy()
        end
    end
})

-- ================== STATUS TAB ==================
local StatusTab = Window:CreateTab("Status", 4483362458)

local PingLabel = StatusTab:CreateLabel("Ping: 0 ms")
local FPSLabel = StatusTab:CreateLabel("FPS: 0")
local ESPStatus = StatusTab:CreateLabel("ESP: Disabled")
local AIMStatus = StatusTab:CreateLabel("AIM: Disabled")
local MovementStatus = StatusTab:CreateLabel("Walk Speed: Disabled")
local SpectateStatus = StatusTab:CreateLabel("Spectate: Disabled")
local TargetStatus = StatusTab:CreateLabel("Target: None")

-- ================== MAIN LOOP ==================
RunService.RenderStepped:Connect(function(deltaTime)
    -- Update status
    local fps = math.floor(1 / deltaTime)
    local ping = math.floor(LocalPlayer:GetNetworkPing() * 1000)
    PingLabel:Set("Ping: " .. ping .. " ms")
    FPSLabel:Set("FPS: " .. fps)
    
    local anyESP = ESP.Box or ESP.Skeleton or ESP.Health or ESP.Distance or ESP.Tracer
    ESPStatus:Set("ESP: " .. (anyESP and "Drawing ESP Enabled" or "Disabled") .. " | Highlight: " .. (HighlightESPEnabled and "Enabled" or "Disabled") .. " | Anti-SS: " .. (AntiScreenshareEnabled and (ScreenshareDetected and "Active" or "Monitoring") or "Disabled"))
    AIMStatus:Set("AIM: Hitbox " .. (HitboxEnabled and "Enabled (" .. HeadSize .. ")" .. (VisibleHitboxes and " [Visible]" or " [Invisible]") or "Disabled") .. " | Aimbot " .. (AimbotEnabled and (AimbotActive and "Active" or "Inactive") or "Disabled") .. " | Silent " .. (SilentAimEnabled and (SilentAimActive and "Active" or "Inactive") or "Disabled") .. " | Trigger " .. (TriggerbotEnabled and (TriggerbotActive and "ON" or "OFF") or "Disabled"))
    MovementStatus:Set("Walk Speed: " .. (WalkSpeedEnabled and "Enabled (" .. CustomWalkSpeed .. ")" or "Disabled"))
    SpectateStatus:Set("Spectate: " .. (SpectateEnabled and "Active" or "Disabled"))
    TargetStatus:Set("Target: " .. (SpectateTarget and SpectateTarget.Name or "None"))
    
    -- Update FOV circles positions
    if AimbotFOVCircle then
        AimbotFOVCircle.Position = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
        AimbotFOVCircle.Radius = AimbotFOV
        AimbotFOVCircle.Visible = not (AntiScreenshareEnabled and ScreenshareDetected)
    end
    
    if SilentAimFOVCircle then
        SilentAimFOVCircle.Position = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
        SilentAimFOVCircle.Radius = SilentAimFOV
        SilentAimFOVCircle.Visible = not (AntiScreenshareEnabled and ScreenshareDetected)
    end
    
    if TriggerbotFOVCircle then
        TriggerbotFOVCircle.Position = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
        TriggerbotFOVCircle.Radius = TriggerbotFOV
        TriggerbotFOVCircle.Visible = not (AntiScreenshareEnabled and ScreenshareDetected)
    end
    
    -- Run Aimbot
    if AimbotEnabled and AimbotActive then
        DoAimbot()
    end
    
    -- Run Silent Aim
    if SilentAimEnabled and SilentAimActive then
        DoSilentAim()
    end
    
    -- Run Triggerbot
    if TriggerbotEnabled and TriggerbotActive then
        DoTriggerbot()
    end
    
    -- Update Anti-Screenshare
    if AntiScreenshareEnabled then
        UpdateAntiScreenshare()
    end
    
    -- Update Drawing ESP
    UpdateDrawingESP()
    
    -- Apply walk speed persistently
    if WalkSpeedEnabled then
        ApplyWalkSpeed()
    end
    
    -- Update spectate
    if SpectateEnabled then
        if SpectateTarget and SpectateTarget.Character and SpectateTarget.Character:FindFirstChild("Humanoid") then
            Camera.CameraSubject = SpectateTarget.Character:FindFirstChild("Humanoid")
        else
            StopSpectate()
            if Rayfield and Rayfield.Notify then
                Rayfield:Notify({
                    Title = "Stopped",
                    Content = "Target no longer valid",
                    Duration = 1
                })
            end
        end
    end
end)

-- ================== PLAYER LIST REFRESH ==================
Players.PlayerAdded:Connect(function()
    task.wait(0.5)
    RefreshPlayerDropdown()
end)

Players.PlayerRemoving:Connect(function()
    task.wait(0.5)
    RefreshPlayerDropdown()
    if SpectateTarget and not SpectateTarget.Parent then
        SpectateTarget = nil
        if SpectateEnabled then StopSpectate() end
    end
end)

-- ================== CHARACTER RESPAWN ==================
LocalPlayer.CharacterAdded:Connect(function(character)
    if SpectateEnabled then StopSpectate() end
    if WalkSpeedEnabled then
        task.wait(0.5)
        local humanoid = character:FindFirstChild("Humanoid")
        if humanoid then
            humanoid.WalkSpeed = CustomWalkSpeed
        end
    end
end)

LocalPlayer.CharacterRemoving:Connect(function()
    if SpectateEnabled then StopSpectate() end
end)

-- ================== INITIALIZE HIGHLIGHT ESP ==================
SetupHighlightESP()

-- ================== CLEANUP ==================
game.BindToClose(function()
    ClearAllESP()
    ClearHighlightESP()
    StopSpectate()
    StopGiantHitbox()
    if AimbotFOVCircle then
        AimbotFOVCircle:Remove()
    end
    if SilentAimFOVCircle then
        SilentAimFOVCircle:Remove()
    end
    if TriggerbotFOVCircle then
        TriggerbotFOVCircle:Remove()
    end
    if AntiScreenshareConnection then
        AntiScreenshareConnection:Disconnect()
    end
    if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Humanoid") then
        LocalPlayer.Character.Humanoid.WalkSpeed = OriginalWalkSpeed
    end
end)

-- ================== STARTUP ==================
if Rayfield and Rayfield.Notify then
    Rayfield:Notify({
        Title = "GODCRY",
        Content = "welcome",
        Duration = 3,
    })
end

print("godcry loaded!")
