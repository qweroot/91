local WindUI = loadstring(game:HttpGet("https://github.com/Footagesus/WindUI/releases/latest/download/main.lua"))()
local function gradient(text, startColor, endColor)
    local result = ""
    local chars = {}
    for uchar in text:gmatch("[%z\1-\127\194-\244][\128-\191]*") do
        table.insert(chars, uchar)
    end
    local length = #chars
    for i = 1, length do
        local t = (i - 1) / math.max(length - 1, 1)
        local r = startColor.R + (endColor.R - startColor.R) * t
        local g = startColor.G + (endColor.G - startColor.G) * t
        local b = startColor.B + (endColor.B - startColor.B) * t
        result = result .. string.format('<font color="rgb(%d,%d,%d)">%s</font>',
            math.floor(r * 255),
            math.floor(g * 255),
            math.floor(b * 255),
            chars[i])
    end
    return result
end
function redWhiteGradient(text)
    return gradient(text, Color3.fromRGB(255, 0, 0), Color3.fromRGB(255, 255, 255))
end
local gamename = game:GetService("MarketplaceService"):GetProductInfo(game.PlaceId).Name or "Unknown Game"
getgenv = getgenv or function() return _G end
if getgenv().TransparencyEnabled == nil then
    getgenv().TransparencyEnabled = false
end
local themes = { "Dark", "Light", "Blue", "Purple" }
local currentThemeIndex = 1
local transparencyEnabled = getgenv().TransparencyEnabled
local Window = WindUI:CreateWindow({
    Title = redWhiteGradient("NH HUB｜" .. gamename),
    IconThemed = true,
    Folder = "NH",
    Size = UDim2.fromOffset(150, 100),
    Transparent = transparencyEnabled,
    Theme = "Dark",
    Resizable = true,
    SideBarWidth = 150,
    BackgroundImageTransparency = 0.8,
    HideSearchBar = true,
    ScrollBarEnabled = true,
    User = {
        Enabled = true,
        Anonymous = false,
        Callback = function()
            currentThemeIndex = currentThemeIndex + 1
            if currentThemeIndex > #themes then
                currentThemeIndex = 1
            end
            local newTheme = themes[currentThemeIndex]
            WindUI:SetTheme(newTheme)
            WindUI:Notify({
                Title = "Theme Changed",
                Content = "Switched to " .. newTheme .. " theme!",
                Duration = 2,
                Icon = "palette"
            })
        end,
    },
})
Window:EditOpenButton({
    Title = redWhiteGradient("NH HUB｜" .. gamename),
    CornerRadius = UDim.new(4, 16),
    StrokeThickness = 1.25,
    Draggable = true,
})
task.spawn(function()
    local function enableRichTextForTitle()
        local main = Window.UIElements and Window.UIElements.Main
        if main then
            local openBtn = main:FindFirstChild("OpenButton")
            if openBtn then
                local textLabel = openBtn:FindFirstChildWhichIsA("TextLabel")
                if textLabel then
                    textLabel.RichText = true
                end
            end
        end
    end
    enableRichTextForTitle()
end)
local function createRainbowBorder(window) end
local function startBorderAnimation(window)
    task.spawn(function()
        local colorA = Color3.fromRGB(255, 0, 0)
        local colorB = Color3.fromRGB(255, 255, 255)
        local runService = game:GetService("RunService")
        runService.Heartbeat:Connect(function()
            local t = tick() * 0.8
            local keypoints = {}
            for i = 0, 10 do
                local x = i / 10
                local wave = (math.sin((x - t) * math.pi * 2) + 1) / 2
                local currentColor = colorA:Lerp(colorB, wave)
                table.insert(keypoints, ColorSequenceKeypoint.new(x, currentColor))
            end
            window:EditOpenButton({
                Title = redWhiteGradient("NH HUB｜" .. gamename),
                CornerRadius = UDim.new(4, 16),
                StrokeThickness = 1.25,
                Color = ColorSequence.new(keypoints)
            })
        end)
    end)
end
task.spawn(function()
    wait(0.5)
    createRainbowBorder(Window)
    startBorderAnimation(Window)
end)
Window:Tag({
    Title = "免费",
    Radius = 5,
    Color = Color3.fromHex("#FFB347"),
})
Window:SetToggleKey(Enum.KeyCode.F, true)

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Workspace = game:GetService("Workspace")
local RunService = game:GetService("RunService")
local Lighting = game:GetService("Lighting")
local LocalPlayer = Players.LocalPlayer

local noclipEnabled = false
local noclipConnection = nil
local fullbrightEnabled = false
local autoDoorEnabled = false
local autoDoorConnection = nil
local infiniteStaminaEnabled = false
local infiniteStaminaConnection = nil
local runSpeedEnabled = false
local walkSpeedEnabled = false
local runSpeedValue = 24
local walkSpeedValue = 15
local autoRepairEnabled = false
local autoRepairDelay = 0.5
local autoRepairThread = nil
local hitboxEnabled = false
local hitboxSize = 15
local hitboxConnection = nil
local killAllEnabled = false
local killAllThread = nil
local autoBlockEnabled = false
local autoBlockThread = nil
local emotePlaying = false
local emoteConnection = nil
local selectedEmote = ""
local emoteList = {}

local MainTab = Window:Tab({ Title = "主要", Icon = "shield" })
MainTab:Toggle({
    Title = "绕过反作弊",
    Value = false,
    Callback = function(state)
        if state then
            for _, obj in pairs(getgc(true)) do
                if type(obj) == "function" then
                    local info = debug.getinfo(obj)
                    if info and info.name == "IsInBypass" then
                        hookfunction(obj, function() return true end)
                    end
                end
            end
            WindUI:Notify({ Title = "绕过反作弊", Content = "已开启", Duration = 2, Icon = "check" })
        end
    end
})
MainTab:Toggle({
    Title = "自动挡门",
    Value = false,
    Callback = function(state)
        autoDoorEnabled = state
        if autoDoorEnabled then
            if autoDoorConnection then autoDoorConnection:Disconnect() end
            autoDoorConnection = RunService.RenderStepped:Connect(function()
                local playerGui = LocalPlayer:WaitForChild('PlayerGui')
                local dot = playerGui:FindFirstChild('Dot')
                if dot and dot:IsA('ScreenGui') then
                    local container = dot:FindFirstChild('Container')
                    if container then
                        local frame = container:FindFirstChild('Frame')
                        if frame and frame:IsA('GuiObject') then
                            frame.AnchorPoint = Vector2.new(0.5, 0.5)
                            frame.Position = UDim2.new(0.5, 0, 0.5, 0)
                        end
                    end
                end
            end)
        else
            if autoDoorConnection then autoDoorConnection:Disconnect() end
        end
    end
})
MainTab:Toggle({
    Title = "穿墙",
    Value = false,
    Callback = function(state)
        noclipEnabled = state
        if noclipEnabled then
            if noclipConnection then noclipConnection:Disconnect() end
            noclipConnection = RunService.Stepped:Connect(function()
                if LocalPlayer.Character then
                    for _, part in ipairs(LocalPlayer.Character:GetDescendants()) do
                        if part:IsA('BasePart') then
                            part.CanCollide = false
                        end
                    end
                end
            end)
        else
            if noclipConnection then noclipConnection:Disconnect() end
            if LocalPlayer.Character then
                for _, part in ipairs(LocalPlayer.Character:GetDescendants()) do
                    if part:IsA('BasePart') then
                        part.CanCollide = true
                    end
                end
            end
        end
    end
})
MainTab:Toggle({
    Title = "全亮",
    Value = false,
    Callback = function(state)
        fullbrightEnabled = state
        if fullbrightEnabled then
            Lighting.Brightness = 5
            Lighting.ClockTime = 14
            Lighting.FogEnd = 100000
            Lighting.GlobalShadows = false
            Lighting.Ambient = Color3.fromRGB(255, 255, 255)
        else
            Lighting.Brightness = 1
            Lighting.ClockTime = 0
            Lighting.FogEnd = 500
            Lighting.GlobalShadows = true
            Lighting.Ambient = Color3.fromRGB(0, 0, 0)
        end
    end
})
MainTab:Button({
    Title = "删除所有门",
    Callback = function()
        local gameMap = workspace.MAPS:FindFirstChild('GAME MAP')
        if gameMap then
            local doors = gameMap:FindFirstChild('Doors')
            if doors then
                doors:Destroy()
                WindUI:Notify({ Title = "成功", Content = "已删除所有门", Duration = 3, Icon = "trash" })
            end
        end
    end
})

local StaminaTab = Window:Tab({ Title = "体力", Icon = "heart" })
StaminaTab:Toggle({
    Title = "无限体力 + 始终冲刺",
    Value = false,
    Callback = function(state)
        infiniteStaminaEnabled = state
        if infiniteStaminaEnabled then
            if infiniteStaminaConnection then infiniteStaminaConnection:Disconnect() end
            infiniteStaminaConnection = RunService.Heartbeat:Connect(function()
                if LocalPlayer.Character then
                    LocalPlayer.Character:SetAttribute('WalkSpeed', 25)
                end
            end)
        else
            if infiniteStaminaConnection then infiniteStaminaConnection:Disconnect() end
            if LocalPlayer.Character then
                LocalPlayer.Character:SetAttribute('WalkSpeed', 16)
            end
        end
    end
})

local SpeedTab = Window:Tab({ Title = "速度", Icon = "gauge" })
SpeedTab:Slider({
    Title = "跑步速度",
    Value = { Min = 0, Max = 50, Default = 24 },
    Callback = function(value)
        runSpeedValue = value
        if runSpeedEnabled and LocalPlayer.Character then
            LocalPlayer.Character:SetAttribute('RunSpeed', runSpeedValue)
        end
    end
})
SpeedTab:Toggle({
    Title = "启用跑步速度修改",
    Value = false,
    Callback = function(state)
        runSpeedEnabled = state
        if runSpeedEnabled and LocalPlayer.Character then
            LocalPlayer.Character:SetAttribute('RunSpeed', runSpeedValue)
        end
    end
})
SpeedTab:Slider({
    Title = "行走速度",
    Value = { Min = 0, Max = 50, Default = 15 },
    Callback = function(value)
        walkSpeedValue = value
        if walkSpeedEnabled and LocalPlayer.Character then
            LocalPlayer.Character:SetAttribute('WalkSpeed', walkSpeedValue)
        end
    end
})
SpeedTab:Toggle({
    Title = "启用行走速度修改",
    Value = false,
    Callback = function(state)
        walkSpeedEnabled = state
        if walkSpeedEnabled and LocalPlayer.Character then
            LocalPlayer.Character:SetAttribute('WalkSpeed', walkSpeedValue)
        end
    end
})

local GeneratorTab = Window:Tab({ Title = "发电机", Icon = "bolt" })
GeneratorTab:Toggle({
    Title = "自动修机",
    Value = false,
    Callback = function(state)
        autoRepairEnabled = state
        if autoRepairEnabled then
            if autoRepairThread then task.cancel(autoRepairThread) end
            autoRepairThread = task.spawn(function()
                while autoRepairEnabled do
                    local generators = workspace:FindFirstChild('Generators')
                    if generators then
                        for _, generator in pairs(generators:GetChildren()) do
                            if generator:IsA('Model') and generator:GetAttribute('broken') == true then
                                local repairPrompt = generator:FindFirstChild('ProximityPrompt')
                                if repairPrompt then
                                    fireproximityprompt(repairPrompt)
                                end
                            end
                        end
                    end
                    task.wait(autoRepairDelay)
                end
            end)
        else
            if autoRepairThread then task.cancel(autoRepairThread) end
        end
    end
})
GeneratorTab:Slider({
    Title = "自动修机延迟",
    Value = { Min = 0.1, Max = 15, Default = 0.5 },
    Callback = function(value)
        autoRepairDelay = value
    end
})

local SurvivorTab = Window:Tab({ Title = "幸存者", Icon = "user" })
SurvivorTab:Toggle({
    Title = "自动格挡",
    Value = false,
    Callback = function(state)
        autoBlockEnabled = state
        if autoBlockEnabled then
            if autoBlockThread then task.cancel(autoBlockThread) end
            autoBlockThread = task.spawn(function()
                while autoBlockEnabled do
                    local character = LocalPlayer.Character
                    if character then
                        local humanoid = character:FindFirstChild('Humanoid')
                        if humanoid then
                            local tool = character:FindFirstChildOfClass('Tool')
                            if tool then
                                tool:Activate()
                            end
                        end
                    end
                    task.wait(0.1)
                end
            end)
        else
            if autoBlockThread then task.cancel(autoBlockThread) end
        end
    end
})

local ToyBearTab = Window:Tab({ Title = "玩具熊", Icon = "paw" })
ToyBearTab:Toggle({
    Title = "杀死所有人",
    Value = false,
    Callback = function(state)
        killAllEnabled = state
        if killAllEnabled then
            if killAllThread then task.cancel(killAllThread) end
            killAllThread = task.spawn(function()
                while killAllEnabled do
                    for _, player in pairs(Players:GetPlayers()) do
                        if player ~= LocalPlayer and player.Character then
                            local humanoid = player.Character:FindFirstChild('Humanoid')
                            if humanoid and humanoid.Health > 0 then
                                humanoid.Health = 0
                            end
                        end
                    end
                    task.wait(1)
                end
            end)
        else
            if killAllThread then task.cancel(killAllThread) end
        end
    end
})
ToyBearTab:Slider({
    Title = "碰撞箱判定大小",
    Value = { Min = 0, Max = 30, Default = 15 },
    Callback = function(value)
        hitboxSize = value
    end
})
ToyBearTab:Toggle({
    Title = "启用碰撞箱扩大判定",
    Value = false,
    Callback = function(state)
        hitboxEnabled = state
        if hitboxEnabled then
            if hitboxConnection then hitboxConnection:Disconnect() end
            hitboxConnection = RunService.Heartbeat:Connect(function()
                if LocalPlayer.Character then
                    local rootPart = LocalPlayer.Character:FindFirstChild('HumanoidRootPart')
                    if rootPart then
                        rootPart.Size = Vector3.new(hitboxSize, hitboxSize, hitboxSize)
                    end
                end
            end)
        else
            if hitboxConnection then hitboxConnection:Disconnect() end
            if LocalPlayer.Character then
                local rootPart = LocalPlayer.Character:FindFirstChild('HumanoidRootPart')
                if rootPart then
                    rootPart.Size = Vector3.new(2, 2, 1)
                end
            end
        end
    end
})

local EmoteTab = Window:Tab({ Title = "表情", Icon = "music" })
local function refreshEmoteList()
    local newList = {}
    local emotesFolder = ReplicatedStorage:FindFirstChild('Modules')
    if emotesFolder then
        local emotes = emotesFolder:FindFirstChild('Emotes')
        if emotes then
            for _, emote in ipairs(emotes:GetChildren()) do
                if emote:IsA('ModuleScript') then
                    table.insert(newList, emote.Name)
                end
            end
        end
    end
    if #newList == 0 then
        table.insert(newList, '未找到表情')
    end
    return newList
end
emoteList = refreshEmoteList()
selectedEmote = emoteList[1]
local emoteDropdown = EmoteTab:Dropdown({
    Title = "选择表情",
    Values = emoteList,
    Callback = function(value)
        selectedEmote = value
    end
})
EmoteTab:Button({
    Title = "扫描表情文件夹",
    Callback = function()
        local newList = refreshEmoteList()
        emoteDropdown:Refresh(newList)
        WindUI:Notify({ Title = "扫描完成", Content = "找到 " .. #newList .. " 个表情", Duration = 3, Icon = "search" })
    end
})
EmoteTab:Toggle({
    Title = "播放表情",
    Value = false,
    Callback = function(state)
        emotePlaying = state
        if emotePlaying then
            if emoteConnection then emoteConnection:Disconnect() end
            emoteConnection = RunService.Heartbeat:Connect(function()
                if selectedEmote and selectedEmote ~= '未找到表情' then
                    local emoteModule = ReplicatedStorage:FindFirstChild('Modules'):FindFirstChild('Emotes'):FindFirstChild(selectedEmote)
                    if emoteModule then
                        local emoteId = require(emoteModule)
                        if emoteId and LocalPlayer.Character then
                            local humanoid = LocalPlayer.Character:FindFirstChild('Humanoid')
                            if humanoid then
                                local animTrack = humanoid:LoadAnimation(Instance.new('Animation'))
                                animTrack.AnimationId = emoteId
                                animTrack:Play()
                            end
                        end
                    end
                end
            end)
        else
            if emoteConnection then emoteConnection:Disconnect() end
            if LocalPlayer.Character then
                local humanoid = LocalPlayer.Character:FindFirstChild('Humanoid')
                if humanoid then
                    local animTracks = humanoid:GetPlayingAnimationTracks()
                    for _, track in pairs(animTracks) do
                        track:Stop()
                    end
                end
            end
        end
    end
})

local HighlightTab = Window:Tab({ Title = "高亮", Icon = "eye" })
local highlightColors = {
    Color3.fromRGB(255, 0, 0),
    Color3.fromRGB(0, 255, 0),
    Color3.fromRGB(0, 0, 255),
    Color3.fromRGB(255, 255, 0),
    Color3.fromRGB(255, 0, 255),
    Color3.fromRGB(0, 255, 255),
}
local function createHighlight(color)
    local hl = Instance.new('Highlight')
    hl.Enabled = true
    hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
    hl.OutlineTransparency = 0
    hl.FillTransparency = 0.5
    hl.FillColor = color
    hl.OutlineColor = color
    return hl
end
local highlights = {}
for i = 1, 20 do
    local color = highlightColors[(i % #highlightColors) + 1]
    local hl = createHighlight(color)
    hl.Parent = game:GetService('CoreGui')
    table.insert(highlights, hl)
end
HighlightTab:Button({
    Title = "启用全部高亮",
    Callback = function()
        for _, hl in pairs(highlights) do
            hl.Enabled = true
        end
        WindUI:Notify({ Title = "高亮", Content = "已启用全部高亮", Duration = 2, Icon = "eye" })
    end
})
HighlightTab:Button({
    Title = "禁用全部高亮",
    Callback = function()
        for _, hl in pairs(highlights) do
            hl.Enabled = false
        end
        WindUI:Notify({ Title = "高亮", Content = "已禁用全部高亮", Duration = 2, Icon = "eye-slash" })
    end
})

WindUI:Notify({ Title = "加载完成", Content = "撕咬之夜脚本已加载", Duration = 4, Icon = "check" })
