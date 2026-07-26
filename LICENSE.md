-- Delta Anti-Lag V4 (Chống treo script)
task.spawn(function()
    local Players = game:GetService("Players")
    local Workspace = game:GetService("Workspace")
    local Lighting = game:GetService("Lighting")
    local UserInputService = game:GetService("UserInputService")

    -- Đợi cho đến khi LocalPlayer load xong hẳn (tránh lỗi đứng script)
    while not Players.LocalPlayer do
        task.wait(0.1)
    end
    local player = Players.LocalPlayer
    local playerGui = player:WaitForChild("PlayerGui", 10)
    
    if not playerGui then return end

    -- Dọn dẹp bản cũ
    if playerGui:FindFirstChild("AntiLagV4") then
        playerGui.AntiLagV4:Destroy()
    end

    -- Tạo GUI
    local ScreenGui = Instance.new("ScreenGui")
    ScreenGui.Name = "AntiLagV4"
    ScreenGui.ResetOnSpawn = false
    ScreenGui.Parent = playerGui

    local Button = Instance.new("TextButton")
    Button.Size = UDim2.new(0, 130, 0, 40)
    Button.Position = UDim2.new(0.5, -65, 0.25, 0) -- Nằm giữa màn hình để dễ thấy
    Button.BackgroundColor3 = Color3.fromRGB(20, 20, 25)
    Button.TextColor3 = Color3.fromRGB(255, 60, 60)
    Button.Text = "LAG: OFF"
    Button.TextSize = 15
    Button.Font = Enum.Font.GothamBold
    Button.Active = true
    Button.Parent = ScreenGui

    local Corner = Instance.new("UICorner")
    Corner.CornerRadius = UDim.new(0, 8)
    Corner.Parent = Button

    -- Tính năng kéo thả nút bấm
    local dragging, dragStart, startPos
    Button.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPos = Button.Position
        end
    end)

    UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            local delta = input.Position - dragStart
            Button.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
        end
    end)

    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)

    -- Logic giảm đồ họa khi bật ON
    local active = false
    Button.MouseButton1Click:Connect(function()
        active = not active
        if active then
            Button.Text = "LAG: ON"
            Button.TextColor3 = Color3.fromRGB(0, 255, 100)
            
            -- Tắt toàn bộ bóng và ánh sáng nặng
            Lighting.GlobalShadows = false
            Lighting.FogEnd = 9e9
            
            for _, v in pairs(Workspace:GetDescendants()) do
                if v:IsA("BasePart") then
                    v.Material = Enum.Material.SmoothPlastic
                    v.CastShadow = false
                elseif v:IsA("Decal") or v:IsA("Texture") then
                    v.Transparency = 1
                elseif v:IsA("ParticleEmitter") or v:IsA("Trail") then
                    v.Enabled = false
                end
            end
        else
            Button.Text = "LAG: OFF"
            Button.TextColor3 = Color3.fromRGB(255, 60, 60)
        end
    end)
end)
