--[[
    Roblox ESP v4 - 性能优化版
]]

-- ==================== 配置 ====================
local ESP = {
    Enabled = true,
    TeamCheck = false,
    ShowBox = true,
    ShowName = true,
    ShowHealth = true,
    ShowDistance = true,
    ShowTracer = true,
    ShowSkeleton = false, -- 默认关闭, 骨骼最卡
    ShowEnergy = true,
    ShowHighlight = true, -- 全身包围发光
    HighlightFill = 0.85, -- 填充透明度 (0=全透, 1=不透)
    HighlightOutline = 0.1, -- 轮廓透明度
    EnemyColor = Color3.fromRGB(255, 60, 60),
    TeammateColor = Color3.fromRGB(60, 255, 60),
    DefaultColor = Color3.fromRGB(255, 255, 255),
    BoxThickness = 1.5,
    OutlineThickness = 3,
    TextSize = 13,
    Transparency = 0.75,
    MaxDistance = 2000,
    UpdateRate = 0.1, -- 10FPS更新
}

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Camera = workspace.CurrentCamera
local UIS = game:GetService("UserInputService")
local LocalPlayer = Players.LocalPlayer

-- ==================== 工具函数 ====================
local function IsAlive(player)
    local char = player.Character
    if char then
        local hum = char:FindFirstChildOfClass("Humanoid")
        return hum and hum.Health > 0
    end
    return false
end

local function GetColor(player)
    if ESP.TeamCheck and LocalPlayer.Team and player.Team then
        return player.Team == LocalPlayer.Team and ESP.TeammateColor or ESP.EnemyColor
    end
    return ESP.DefaultColor
end

-- 能量检测 (缓存路径)
local energyCache = {}
local function GetEnergy(player)
    if energyCache[player] then
        local obj = energyCache[player].obj
        if obj and obj.Parent then
            local num = tonumber(obj.Value)
            if num then return num end
        end
        energyCache[player] = nil
    end
    local names = {"Energy", "Sanity", "energy", "sanity", "Mental", "Stamina"}
    local function try(parent)
        if not parent then return nil end
        for _, n in ipairs(names) do
            local v = parent:FindFirstChild(n)
            if v and (v:IsA("NumberValue") or v:IsA("IntValue")) then
                local num = tonumber(v.Value)
                if num then
                    energyCache[player] = {obj = v}
                    return num
                end
            end
        end
        return nil
    end
    return try(player:FindFirstChild("leaderstats"))
        or try(player.Character)
        or try(player)
end

-- ==================== Drawing ESP ====================
local espCache = {}

-- 共享骨骼配置 (只创建一次)
local BONE_CONFIGS = {
    {{"Head","UpperTorso"},{"UpperTorso","LowerTorso"},{"UpperTorso","LeftUpperArm"},{"LeftUpperArm","LeftLowerArm"},{"LeftLowerArm","LeftHand"},{"UpperTorso","RightUpperArm"},{"RightUpperArm","RightLowerArm"},{"RightLowerArm","RightHand"},{"LowerTorso","LeftUpperLeg"},{"LeftUpperLeg","LeftLowerLeg"},{"LeftLowerLeg","LeftFoot"},{"LowerTorso","RightUpperLeg"},{"RightUpperLeg","RightLowerLeg"},{"RightLowerLeg","RightFoot"}},
    {{"Head","Torso"},{"Torso","Left Arm"},{"Left Arm","Left Leg"},{"Torso","Right Arm"},{"Right Arm","Right Leg"},{"Torso","Left Leg"},{"Torso","Right Leg"}},
    {{"Head","HumanoidRootPart"},{"HumanoidRootPart","Left Arm"},{"Left Arm","Left Leg"},{"HumanoidRootPart","Right Arm"},{"Right Arm","Right Leg"},{"HumanoidRootPart","Left Leg"},{"HumanoidRootPart","Right Leg"}},
}

-- 每个玩家只匹配一次骨骼配置
local matchedBones = {}

local function MatchBones(char)
    for _, config in ipairs(BONE_CONFIGS) do
        local all = true
        for _, conn in ipairs(config) do
            if not char:FindFirstChild(conn[1]) or not char:FindFirstChild(conn[2]) then
                all = false
                break
            end
        end
        if all then return config end
    end
    return nil
end

local function CreateEsp(player)
    if espCache[player] then return espCache[player] end
    local obj = {}

    obj.BoxOutline = Drawing.new("Square")
    obj.BoxOutline.Thickness = ESP.OutlineThickness
    obj.BoxOutline.Color = Color3.fromRGB(0, 0, 0)
    obj.BoxOutline.Filled = false
    obj.BoxOutline.Visible = false
    obj.BoxOutline.Transparency = 1

    obj.Box = Drawing.new("Square")
    obj.Box.Thickness = ESP.BoxThickness
    obj.Box.Filled = false
    obj.Box.Visible = false
    obj.Box.Transparency = ESP.Transparency

    obj.Name = Drawing.new("Text")
    obj.Name.Size = ESP.TextSize
    obj.Name.Center = true
    obj.Name.Outline = true
    obj.Name.OutlineColor = Color3.fromRGB(0, 0, 0)
    obj.Name.Visible = false
    obj.Name.Font = Drawing.Fonts.UI

    obj.HealthOutline = Drawing.new("Square")
    obj.HealthOutline.Thickness = 1
    obj.HealthOutline.Color = Color3.fromRGB(0, 0, 0)
    obj.HealthOutline.Filled = false
    obj.HealthOutline.Visible = false
    obj.HealthOutline.Transparency = 1

    obj.HealthBar = Drawing.new("Square")
    obj.HealthBar.Thickness = 1
    obj.HealthBar.Filled = true
    obj.HealthBar.Visible = false
    obj.HealthBar.Transparency = ESP.Transparency

    obj.HealthText = Drawing.new("Text")
    obj.HealthText.Size = ESP.TextSize - 1
    obj.HealthText.Center = true
    obj.HealthText.Outline = true
    obj.HealthText.OutlineColor = Color3.fromRGB(0, 0, 0)
    obj.HealthText.Visible = false
    obj.HealthText.Font = Drawing.Fonts.UI

    obj.Distance = Drawing.new("Text")
    obj.Distance.Size = ESP.TextSize - 1
    obj.Distance.Center = true
    obj.Distance.Outline = true
    obj.Distance.OutlineColor = Color3.fromRGB(0, 0, 0)
    obj.Distance.Visible = false
    obj.Distance.Font = Drawing.Fonts.UI

    obj.Tracer = Drawing.new("Line")
    obj.Tracer.Thickness = 1
    obj.Tracer.Visible = false
    obj.Tracer.Transparency = ESP.Transparency

    obj.EnergyOutline = Drawing.new("Square")
    obj.EnergyOutline.Thickness = 1
    obj.EnergyOutline.Color = Color3.fromRGB(0, 0, 0)
    obj.EnergyOutline.Filled = false
    obj.EnergyOutline.Visible = false
    obj.EnergyOutline.Transparency = 1

    obj.EnergyBar = Drawing.new("Square")
    obj.EnergyBar.Thickness = 1
    obj.EnergyBar.Filled = true
    obj.EnergyBar.Visible = false
    obj.EnergyBar.Transparency = ESP.Transparency

    obj.EnergyText = Drawing.new("Text")
    obj.EnergyText.Size = ESP.TextSize - 1
    obj.EnergyText.Center = true
    obj.EnergyText.Outline = true
    obj.EnergyText.OutlineColor = Color3.fromRGB(0, 0, 0)
    obj.EnergyText.Visible = false
    obj.EnergyText.Font = Drawing.Fonts.UI

    obj.Bones = {}
    for i = 1, 15 do
        local line = Drawing.new("Line")
        line.Thickness = 1.5
        line.Visible = false
        line.Transparency = ESP.Transparency
        obj.Bones[i] = line
    end

    -- 全身包围 Highlight
    obj.Highlight = Instance.new("Highlight")
    obj.Highlight.FillTransparency = ESP.HighlightFill
    obj.Highlight.OutlineTransparency = ESP.HighlightOutline
    obj.Highlight.FillColor = ESP.DefaultColor
    obj.Highlight.OutlineColor = ESP.DefaultColor
    obj.Highlight.Enabled = false
    obj.Highlight.Parent = char

    espCache[player] = obj
    return obj
end

local function RemoveEsp(player)
    local obj = espCache[player]
    if not obj then return end
    pcall(function() obj.BoxOutline:Remove() end)
    pcall(function() obj.Box:Remove() end)
    pcall(function() obj.Name:Remove() end)
    pcall(function() obj.HealthOutline:Remove() end)
    pcall(function() obj.HealthBar:Remove() end)
    pcall(function() obj.HealthText:Remove() end)
    pcall(function() obj.Distance:Remove() end)
    pcall(function() obj.Tracer:Remove() end)
    pcall(function() obj.EnergyOutline:Remove() end)
    pcall(function() obj.EnergyBar:Remove() end)
    pcall(function() obj.EnergyText:Remove() end)
    for i = 1, #obj.Bones do pcall(function() obj.Bones[i]:Remove() end) end
    pcall(function() obj.Highlight:Destroy() end)
    espCache[player] = nil
    matchedBones[player] = nil
    bonePartsCache[player] = nil
    energyCache[player] = nil
end

local function HideAll(obj)
    obj.BoxOutline.Visible = false
    obj.Box.Visible = false
    obj.Name.Visible = false
    obj.HealthOutline.Visible = false
    obj.HealthBar.Visible = false
    obj.HealthText.Visible = false
    obj.Distance.Visible = false
    obj.Tracer.Visible = false
    obj.EnergyOutline.Visible = false
    obj.EnergyBar.Visible = false
    obj.EnergyText.Visible = false
    for i = 1, #obj.Bones do obj.Bones[i].Visible = false end
    if obj.Highlight then obj.Highlight.Enabled = false end
end

-- ==================== 主更新 ====================
local W2S = Camera.WorldToViewportPoint
local myHrp = nil
local headOffset = Vector3.new(0, 0.5, 0)
local footOffset = Vector3.new(0, 3, 0)
local vec2new = Vector2.new

-- 缓存骨骼部件引用
local bonePartsCache = {}

local function CacheBoneParts(player, char, bones)
    local cached = {}
    for i = 1, #bones do
        cached[i] = {
            from = char:FindFirstChild(bones[i][1]),
            to = char:FindFirstChild(bones[i][2]),
        }
    end
    bonePartsCache[player] = cached
    return cached
end

local function UpdateESP()
    local myChar = LocalPlayer.Character
    myHrp = myChar and myChar:FindFirstChild("HumanoidRootPart") or nil
    if not myHrp then return end

    local vx, vy = Camera.ViewportSize.X, Camera.ViewportSize.Y
    local cx, cy = vx * 0.5, vy * 0.5

    for _, player in ipairs(Players:GetPlayers()) do
        if player == LocalPlayer then continue end

        local obj = espCache[player]

        -- 快速存活检测
        local char = player.Character
        if not char then
            if obj then HideAll(obj) end
            continue
        end
        local hum = char:FindFirstChildOfClass("Humanoid")
        if not hum or hum.Health <= 0 then
            if obj then HideAll(obj) end
            continue
        end

        local hrp = char:FindFirstChild("HumanoidRootPart")
        local head = char:FindFirstChild("Head")
        if not hrp or not head then
            if obj then HideAll(obj) end
            continue
        end

        local dist = (myHrp.Position - hrp.Position).Magnitude
        if dist > ESP.MaxDistance then
            if obj then HideAll(obj) end
            continue
        end

        if not obj then obj = CreateEsp(player) end

        local topPos, topOn = W2S(Camera, head.Position + headOffset)
        local botPos, botOn = W2S(Camera, hrp.Position - footOffset)

        if not topOn or not botOn then
            HideAll(obj)
            continue
        end

        local color = GetColor(player)

        local boxH = botPos.Y - topPos.Y
        if boxH < 0 then boxH = -boxH end
        local boxW = boxH * 0.5
        if boxW < 10 then boxW = 10 elseif boxW > 500 then boxW = 500 end
        if boxH < 20 then boxH = 20 elseif boxH > 600 then boxH = 600 end
        local boxX = topPos.X - boxW * 0.5
        local boxY = topPos.Y

        -- 方框
        if ESP.ShowBox then
            obj.BoxOutline.Size = vec2new(boxW + 4, boxH + 4)
            obj.BoxOutline.Position = vec2new(boxX - 2, boxY - 2)
            obj.BoxOutline.Visible = true
            obj.Box.Size = vec2new(boxW, boxH)
            obj.Box.Position = vec2new(boxX, boxY)
            obj.Box.Color = color
            obj.Box.Visible = true
        else
            obj.BoxOutline.Visible = false
            obj.Box.Visible = false
        end

        -- 名字
        if ESP.ShowName then
            obj.Name.Text = player.DisplayName
            obj.Name.Position = vec2new(topPos.X, boxY - 18)
            obj.Name.Color = color
            obj.Name.Visible = true
        else
            obj.Name.Visible = false
        end

        -- 血量
        if ESP.ShowHealth then
            local hp = hum.Health / hum.MaxHealth
            if hp > 1 then hp = 1 elseif hp < 0 then hp = 0 end
            local bw = boxW + 4
            obj.HealthOutline.Size = vec2new(bw + 2, 6)
            obj.HealthOutline.Position = vec2new(boxX - 1, boxY + boxH + 3)
            obj.HealthOutline.Visible = true
            obj.HealthBar.Size = vec2new(bw * hp, 4)
            obj.HealthBar.Position = vec2new(boxX, boxY + boxH + 4)
            if hp > 0.6 then
                obj.HealthBar.Color = Color3.fromRGB(0,255,0)
            elseif hp > 0.3 then
                obj.HealthBar.Color = Color3.fromRGB(255,200,0)
            else
                obj.HealthBar.Color = Color3.fromRGB(255,50,50)
            end
            obj.HealthBar.Visible = true
            obj.HealthText.Text = math.floor(hum.Health) .. "HP"
            obj.HealthText.Position = vec2new(topPos.X, boxY + boxH + 10)
            obj.HealthText.Color = obj.HealthBar.Color
            obj.HealthText.Visible = true
        else
            obj.HealthOutline.Visible = false
            obj.HealthBar.Visible = false
            obj.HealthText.Visible = false
        end

        -- 距离
        if ESP.ShowDistance then
            obj.Distance.Text = math.floor(dist) .. "m"
            obj.Distance.Position = vec2new(topPos.X, boxY + boxH + 24)
            obj.Distance.Color = color
            obj.Distance.Visible = true
        else
            obj.Distance.Visible = false
        end

        -- 能量
        if ESP.ShowEnergy then
            local energy = GetEnergy(player)
            if energy then
                local ep = energy * 0.01
                if ep > 1 then ep = 1 elseif ep < 0 then ep = 0 end
                local bw = boxW + 4
                local oy = ESP.ShowDistance and 38 or 24
                obj.EnergyOutline.Size = vec2new(bw + 2, 6)
                obj.EnergyOutline.Position = vec2new(boxX - 1, boxY + boxH + oy)
                obj.EnergyOutline.Visible = true
                obj.EnergyBar.Size = vec2new(bw * ep, 4)
                obj.EnergyBar.Position = vec2new(boxX, boxY + boxH + oy + 1)
                if ep > 0.6 then
                    obj.EnergyBar.Color = Color3.fromRGB(0,150,255)
                elseif ep > 0.3 then
                    obj.EnergyBar.Color = Color3.fromRGB(255,200,0)
                else
                    obj.EnergyBar.Color = Color3.fromRGB(255,50,50)
                end
                obj.EnergyBar.Visible = true
                obj.EnergyText.Text = math.floor(energy) .. "能量"
                obj.EnergyText.Position = vec2new(topPos.X, boxY + boxH + oy + 8)
                obj.EnergyText.Color = obj.EnergyBar.Color
                obj.EnergyText.Visible = true
            else
                obj.EnergyOutline.Visible = false
                obj.EnergyBar.Visible = false
                obj.EnergyText.Visible = false
            end
        else
            obj.EnergyOutline.Visible = false
            obj.EnergyBar.Visible = false
            obj.EnergyText.Visible = false
        end

        -- 连线
        if ESP.ShowTracer then
            obj.Tracer.From = vec2new(cx, cy)
            obj.Tracer.To = vec2new(topPos.X, topPos.Y + boxH * 0.5)
            obj.Tracer.Color = color
            obj.Tracer.Visible = true
        else
            obj.Tracer.Visible = false
        end

        -- 骨骼 (使用缓存的部件引用)
        if ESP.ShowSkeleton then
            local bones = matchedBones[player]
            if not bones then
                bones = MatchBones(char)
                matchedBones[player] = bones
                if bones then CacheBoneParts(player, char, bones) end
            end
            if bones then
                local cached = bonePartsCache[player]
                if not cached then cached = CacheBoneParts(player, char, bones) end
                for i = 1, #bones do
                    local bp = cached[i]
                    local fromP = bp.from
                    local toP = bp.to
                    if fromP and toP then
                        local f, fOn = W2S(Camera, fromP.Position)
                        local t, tOn = W2S(Camera, toP.Position)
                        if fOn and tOn then
                            local line = obj.Bones[i]
                            if line then
                                line.From = vec2new(f.X, f.Y)
                                line.To = vec2new(t.X, t.Y)
                                line.Color = color
                                line.Visible = true
                            end
                        else
                            local line = obj.Bones[i]
                            if line then line.Visible = false end
                        end
                    else
                        local line = obj.Bones[i]
                        if line then line.Visible = false end
                    end
                end
                for i = #bones + 1, #obj.Bones do
                    obj.Bones[i].Visible = false
                end
            end
        else
            for i = 1, #obj.Bones do obj.Bones[i].Visible = false end
        end

        -- 全身包围 (只在状态变化时更新)
        if obj.Highlight and ESP.ShowHighlight then
            if not obj.Highlight.Enabled then
                obj.Highlight.Enabled = true
            end
            -- 颜色变化时才更新
            if obj.LastHighlightColor ~= color then
                obj.LastHighlightColor = color
                obj.Highlight.FillColor = color
                obj.Highlight.OutlineColor = color
            end
        elseif obj.Highlight and obj.Highlight.Enabled then
            obj.Highlight.Enabled = false
            obj.LastHighlightColor = nil
        end
    end
end

-- ==================== 玩家管理 ====================
local function OnPlayerAdded(player)
    if player == LocalPlayer then return end
    player.CharacterAdded:Connect(function(char)
        char:WaitForChild("HumanoidRootPart", 10)
        char:WaitForChild("Head", 10)
        matchedBones[player] = nil
        CreateEsp(player)
    end)
    if player.Character then
        task.spawn(function()
            player.Character:WaitForChild("HumanoidRootPart", 10)
            player.Character:WaitForChild("Head", 10)
            CreateEsp(player)
        end)
    end
end

Players.PlayerAdded:Connect(OnPlayerAdded)
Players.PlayerRemoving:Connect(RemoveEsp)
for _, p in ipairs(Players:GetPlayers()) do OnPlayerAdded(p) end

-- ==================== 主循环 (降频) ====================
local lastUpdate = 0
RunService.RenderStepped:Connect(function(dt)
    lastUpdate = lastUpdate + dt
    if lastUpdate >= ESP.UpdateRate then
        lastUpdate = 0
        if ESP.Enabled then
            UpdateESP()
        else
            for _, obj in pairs(espCache) do HideAll(obj) end
        end
    end
end)

-- ==================== Click GUI ====================
local CoreGui = game:GetService("CoreGui")
local s, ScreenGui = pcall(function()
    local sg = Instance.new("ScreenGui")
    sg.Name = "PlayerESP"
    sg.ResetOnSpawn = false
    sg.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    sg.Parent = CoreGui
    return sg
end)

if s then
    local MainFrame = Instance.new("Frame")
    MainFrame.Size = UDim2.new(0, 260, 0, 395)
    MainFrame.Position = UDim2.new(0.5, -130, 0.5, -180)
    MainFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 30)
    MainFrame.BorderSizePixel = 0
    MainFrame.Visible = false
    MainFrame.Parent = ScreenGui

    Instance.new("UICorner", MainFrame).CornerRadius = UDim.new(0, 8)

    local Title = Instance.new("TextLabel")
    Title.Size = UDim2.new(1, 0, 0, 35)
    Title.BackgroundColor3 = Color3.fromRGB(35, 35, 45)
    Title.BorderSizePixel = 0
    Title.Text = "玩家 ESP"
    Title.TextColor3 = Color3.fromRGB(255, 255, 255)
    Title.Font = Enum.Font.SourceSansBold
    Title.TextSize = 16
    Title.Parent = MainFrame
    Instance.new("UICorner", Title).CornerRadius = UDim.new(0, 8)

    local CloseBtn = Instance.new("TextButton")
    CloseBtn.Size = UDim2.new(0, 28, 0, 28)
    CloseBtn.Position = UDim2.new(1, -33, 0, 4)
    CloseBtn.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
    CloseBtn.BorderSizePixel = 0
    CloseBtn.Text = "X"
    CloseBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    CloseBtn.Font = Enum.Font.SourceSansBold
    CloseBtn.TextSize = 14
    CloseBtn.Parent = Title
    Instance.new("UICorner", CloseBtn).CornerRadius = UDim.new(0, 6)
    CloseBtn.MouseButton1Click:Connect(function() MainFrame.Visible = false end)

    local function MakeToggle(name, y, default, cb)
        local btn = Instance.new("TextButton")
        btn.Size = UDim2.new(0.9, 0, 0, 30)
        btn.Position = UDim2.new(0.05, 0, 0, y)
        btn.BackgroundColor3 = Color3.fromRGB(50, 50, 60)
        btn.BorderSizePixel = 0
        btn.Text = name .. ": " .. (default and "开启" or "关闭")
        btn.TextColor3 = default and Color3.fromRGB(0, 255, 100) or Color3.fromRGB(255, 50, 50)
        btn.Font = Enum.Font.SourceSansBold
        btn.TextSize = 14
        btn.Parent = MainFrame
        Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 6)
        local on = default
        btn.MouseButton1Click:Connect(function()
            on = not on
            btn.Text = name .. ": " .. (on and "开启" or "关闭")
            btn.TextColor3 = on and Color3.fromRGB(0, 255, 100) or Color3.fromRGB(255, 50, 50)
            cb(on)
        end)
    end

    MakeToggle("ESP开关", 45, true, function(v)
        ESP.Enabled = v
        if not v then for _, obj in pairs(espCache) do HideAll(obj) end end
    end)
    MakeToggle("方框", 82, true, function(v) ESP.ShowBox = v end)
    MakeToggle("名字", 119, true, function(v) ESP.ShowName = v end)
    MakeToggle("血量", 156, true, function(v) ESP.ShowHealth = v end)
    MakeToggle("距离", 193, true, function(v) ESP.ShowDistance = v end)
    MakeToggle("连线", 230, true, function(v) ESP.ShowTracer = v end)
    MakeToggle("骨骼", 267, false, function(v) ESP.ShowSkeleton = v end)
    MakeToggle("能量", 304, true, function(v) ESP.ShowEnergy = v end)
    MakeToggle("全身包围", 341, true, function(v) ESP.ShowHighlight = v end)

    local Hint = Instance.new("TextLabel")
    Hint.Size = UDim2.new(0.9, 0, 0, 20)
    Hint.Position = UDim2.new(0.05, 0, 0, 375)
    Hint.BackgroundTransparency = 1
    Hint.Text = "Right Shift 打开/关闭"
    Hint.TextColor3 = Color3.fromRGB(150, 150, 150)
    Hint.Font = Enum.Font.SourceSans
    Hint.TextSize = 11
    Hint.Parent = MainFrame

    UIS.InputBegan:Connect(function(input, gp)
        if gp then return end
        if input.KeyCode == Enum.KeyCode.RightShift then
            MainFrame.Visible = not MainFrame.Visible
        end
    end)
end

-- 调试
UIS.InputBegan:Connect(function(input, gp)
    if gp then return end
    if input.KeyCode == Enum.KeyCode.Insert then
        print("===== 调试 =====")
        for _, player in ipairs(Players:GetPlayers()) do
            print("--- " .. player.Name .. " ---")
            local ls = player:FindFirstChild("leaderstats")
            if ls then for _, v in ipairs(ls:GetChildren()) do
                if v:IsA("NumberValue") or v:IsA("IntValue") then print("  ls." .. v.Name .. "=" .. v.Value) end
            end end
            for _, v in ipairs(player:GetChildren()) do
                if v:IsA("NumberValue") or v:IsA("IntValue") then print("  P." .. v.Name .. "=" .. v.Value) end
            end
            local char = player.Character
            if char then for _, v in ipairs(char:GetChildren()) do
                if v:IsA("NumberValue") or v:IsA("IntValue") then print("  C." .. v.Name .. "=" .. v.Value) end
                if v:IsA("BasePart") then print("  [" .. v.Name .. "]") end
            end end
        end
        print("================")
    end
end)

print("[玩家 ESP v4] Right Shift=GUI | Insert=调试")
