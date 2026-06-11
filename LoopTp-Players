local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

local teleportando = false
local connection = nil

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "TeleportSeqGUI"
ScreenGui.ResetOnSpawn = false
ScreenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")

local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0, 220, 0, 140)  -- Bem menor
MainFrame.Position = UDim2.new(0.5, -110, 0.5, -70)
MainFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
MainFrame.BorderSizePixel = 0
MainFrame.Visible = true
MainFrame.Parent = ScreenGui

local UICorner = Instance.new("UICorner")
UICorner.CornerRadius = UDim.new(0, 12)
UICorner.Parent = MainFrame

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, 0, 0, 30)
Title.BackgroundTransparency = 1
Title.Text = "Teleporte Seq."
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.TextScaled = true
Title.Font = Enum.Font.GothamBold
Title.Parent = MainFrame

local HideButton = Instance.new("TextButton")
HideButton.Size = UDim2.new(0, 25, 0, 25)
HideButton.Position = UDim2.new(1, -30, 0, 5)
HideButton.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
HideButton.Text = "−"
HideButton.TextColor3 = Color3.fromRGB(255, 255, 255)
HideButton.TextScaled = true
HideButton.Font = Enum.Font.GothamBold
HideButton.Parent = MainFrame

local HideCorner = Instance.new("UICorner")
HideCorner.CornerRadius = UDim.new(0, 8)
HideCorner.Parent = HideButton

local ToggleButton = Instance.new("TextButton")
ToggleButton.Size = UDim2.new(0.85, 0, 0, 45)
ToggleButton.Position = UDim2.new(0.075, 0, 0.35, 0)
ToggleButton.BackgroundColor3 = Color3.fromRGB(0, 170, 0)
ToggleButton.Text = "LIGAR TELEPORTE"
ToggleButton.TextColor3 = Color3.fromRGB(255, 255, 255)
ToggleButton.TextScaled = true
ToggleButton.Font = Enum.Font.GothamBold
ToggleButton.Parent = MainFrame

local ToggleCorner = Instance.new("UICorner")
ToggleCorner.CornerRadius = UDim.new(0, 10)
ToggleCorner.Parent = ToggleButton

local Status = Instance.new("TextLabel")
Status.Size = UDim2.new(1, 0, 0, 25)
Status.Position = UDim2.new(0, 0, 0.78, 0)
Status.BackgroundTransparency = 1
Status.Text = "Desligado"
Status.TextColor3 = Color3.fromRGB(255, 80, 80)
Status.TextScaled = true
Status.Font = Enum.Font.Gotham
Status.Parent = MainFrame

local FloatButton = Instance.new("TextButton")
FloatButton.Size = UDim2.new(0, 50, 0, 50)
FloatButton.Position = UDim2.new(0, 20, 0.5, -25)
FloatButton.BackgroundColor3 = Color3.fromRGB(0, 120, 255)
FloatButton.Text = "T"
FloatButton.TextColor3 = Color3.fromRGB(255, 255, 255)
FloatButton.TextScaled = true
FloatButton.Font = Enum.Font.GothamBold
FloatButton.Parent = ScreenGui

local FloatCorner = Instance.new("UICorner")
FloatCorner.CornerRadius = UDim.new(0, 50) -- Circular
FloatCorner.Parent = FloatButton

local function makeDraggable(frame)
    local dragging = false
    local dragStart, startPos

    frame.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPos = frame.Position
        end
    end)

    frame.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)

    UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            local delta = input.Position - dragStart
            frame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
        end
    end)
end

makeDraggable(MainFrame)
makeDraggable(FloatButton)

local function teleportToPlayer(targetPlayer)
    if not targetPlayer or not targetPlayer.Character then return end
    local targetRoot = targetPlayer.Character:FindFirstChild("HumanoidRootPart")
    local myRoot = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
    
    if targetRoot and myRoot then
        pcall(function()
            myRoot.CFrame = targetRoot.CFrame
        end)
    end
end

local function startTeleportLoop()
    if connection then return end
    local index = 1
    connection = RunService.Heartbeat:Connect(function()
        if not teleportando then return end
        local allPlayers = Players:GetPlayers()
        if #allPlayers <= 1 then return end

        local target = allPlayers[index]
        while target == LocalPlayer do
            index = (index % #allPlayers) + 1
            target = allPlayers[index]
        end

        teleportToPlayer(target)
        index = (index % #allPlayers) + 1
    end)
end

ToggleButton.MouseButton1Click:Connect(function()
    teleportando = not teleportando
    if teleportando then
        ToggleButton.Text = "DESLIGAR"
        ToggleButton.BackgroundColor3 = Color3.fromRGB(170, 0, 0)
        Status.Text = "✅ ATIVO"
        Status.TextColor3 = Color3.fromRGB(0, 255, 100)
        startTeleportLoop()
    else
        ToggleButton.Text = "LIGAR TELEPORTE"
        ToggleButton.BackgroundColor3 = Color3.fromRGB(0, 170, 0)
        Status.Text = "❌ DESLIGADO"
        Status.TextColor3 = Color3.fromRGB(255, 80, 80)
        if connection then
            connection:Disconnect()
            connection = nil
        end
    end
end)

local function toggleVisibility()
    MainFrame.Visible = not MainFrame.Visible
    FloatButton.Visible = not MainFrame.Visible
end

HideButton.MouseButton1Click:Connect(toggleVisibility)
FloatButton.MouseButton1Click:Connect(toggleVisibility)

print("✅ Script loaded successfully!")
