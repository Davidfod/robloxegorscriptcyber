local player = game.Players.LocalPlayer
local pGui = player:WaitForChild("PlayerGui")
local runService = game:GetService("RunService")

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "CyberNoDryEgor"
screenGui.ResetOnSpawn = false
screenGui.Parent = pGui

local mainFrame = Instance.new("Frame")
mainFrame.Size = UDim2.new(0, 260, 0, 220)
mainFrame.Position = UDim2.new(0.5, -130, 0.5, -110)
mainFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
mainFrame.Active = true
mainFrame.Draggable = true 
mainFrame.Parent = screenGui

Instance.new("UICorner", mainFrame)
local stroke = Instance.new("UIStroke", mainFrame)
stroke.Color = Color3.fromRGB(200, 170, 80)
stroke.Thickness = 2

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 45)
title.Text = "CyberNoDry - Roblox Egor Script"
title.TextColor3 = Color3.fromRGB(220, 190, 110)
title.Font = Enum.Font.GothamBold
title.TextSize = 14
title.BackgroundTransparency = 1
title.Parent = mainFrame

local toggleBtn = Instance.new("TextButton")
toggleBtn.Size = UDim2.new(0, 200, 0, 45)
toggleBtn.Position = UDim2.new(0.5, -100, 0.25, 0)
toggleBtn.Text = "Ir para o lado e o outro"
toggleBtn.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
toggleBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
toggleBtn.Font = Enum.Font.GothamBold
toggleBtn.Parent = mainFrame
Instance.new("UICorner", toggleBtn)

local lagBtn = Instance.new("TextButton")
lagBtn.Size = UDim2.new(0, 200, 0, 45)
lagBtn.Position = UDim2.new(0.5, -100, 0.55, 0)
lagBtn.Text = "MICRO LAG: OFF"
lagBtn.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
lagBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
lagBtn.Font = Enum.Font.GothamBold
lagBtn.Parent = mainFrame
Instance.new("UICorner", lagBtn)

local minBtn = Instance.new("TextButton")
minBtn.Size = UDim2.new(0, 25, 0, 25)
minBtn.Position = UDim2.new(1, -60, 0, 5)
minBtn.Text = "-"
minBtn.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
minBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
minBtn.Parent = mainFrame
Instance.new("UICorner", minBtn)

local openBtn = Instance.new("TextButton")
openBtn.Size = UDim2.new(0, 120, 0, 35)
openBtn.Position = UDim2.new(0, 15, 0.9, 0)
openBtn.Text = "Abrir Hub CF"
openBtn.Visible = false
openBtn.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
openBtn.BackgroundTransparency = 0.2
openBtn.TextColor3 = Color3.fromRGB(210, 180, 100)
openBtn.Font = Enum.Font.GothamBold
openBtn.TextSize = 13
openBtn.Parent = screenGui
Instance.new("UICorner", openBtn)
local openStroke = Instance.new("UIStroke", openBtn)
openStroke.Color = Color3.fromRGB(150, 130, 70)
openStroke.Thickness = 1.5

local close = Instance.new("TextButton")
close.Size = UDim2.new(0, 25, 0, 25)
close.Position = UDim2.new(1, -30, 0, 5)
close.Text = "X"
close.BackgroundColor3 = Color3.fromRGB(180, 40, 40)
close.TextColor3 = Color3.fromRGB(255, 255, 255)
close.Parent = mainFrame
Instance.new("UICorner", close)

local ativo = false
local conexao = nil
local lagAtivo = false

minBtn.MouseButton1Click:Connect(function()
    mainFrame.Visible = false
    openBtn.Visible = true
end)

openBtn.MouseButton1Click:Connect(function()
    mainFrame.Visible = true
    openBtn.Visible = false
end)

toggleBtn.MouseButton1Click:Connect(function()
    local char = player.Character
    local root = char and char:FindFirstChild("HumanoidRootPart")
    ativo = not ativo
    if ativo then
        toggleBtn.Text = "LATERAL: ON"
        toggleBtn.BackgroundColor3 = Color3.fromRGB(180, 150, 70)
        toggleBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
        conexao = runService.Heartbeat:Connect(function()
            if root then
                local osc = math.sin(tick() * 50) * 180
                root.AssemblyLinearVelocity = Vector3.new(root.CFrame.RightVector.X * osc, 0, root.CFrame.RightVector.Z * osc)
            end
        end)
    else
        toggleBtn.Text = "Ir para o lado e o outro"
        toggleBtn.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
        toggleBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
        if conexao then conexao:Disconnect() conexao = nil end
    end
end)

runService.Heartbeat:Connect(function()
    if lagAtivo then
        local char = player.Character
        local root = char and char:FindFirstChild("HumanoidRootPart")
        local hum = char and char:FindFirstChild("Humanoid")
        
        if root and hum and hum.MoveDirection.Magnitude > 0 then
            hum.WalkSpeed = 6
            local microSide = math.sin(tick() * 120) * 1.2
            local newCF = root.CFrame * CFrame.new(microSide, 0, 0)
            root.CFrame = CFrame.new(newCF.Position.X, root.Position.Y, newCF.Position.Z) * CFrame.Angles(0, math.rad(root.Orientation.Y), 0)
            
            root.AssemblyLinearVelocity = Vector3.new(
                (hum.MoveDirection.X * 15) + (root.CFrame.RightVector.X * (microSide * 100)),
                0, 
                (hum.MoveDirection.Z * 15) + (root.CFrame.RightVector.Z * (microSide * 100))
            )
        end
    end
end)

lagBtn.MouseButton1Click:Connect(function()
    lagAtivo = not lagAtivo
    local char = player.Character
    local hum = char and char:FindFirstChild("Humanoid")
    if lagAtivo then
        lagBtn.Text = "MICRO LAG: ON"
        lagBtn.BackgroundColor3 = Color3.fromRGB(150, 130, 70)
        lagBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    else
        lagBtn.Text = "MICRO LAG: OFF"
        lagBtn.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
        lagBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
        if hum then hum.WalkSpeed = 16 end
    end
end)

close.MouseButton1Click:Connect(function()
    lagAtivo = false
    if conexao then conexao:Disconnect() end
    if player.Character and player.Character:FindFirstChild("Humanoid") then 
        player.Character.Humanoid.WalkSpeed = 16 
    end
    screenGui:Destroy()
end)
