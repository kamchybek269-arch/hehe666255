-- by: hehe666255
-- Скрипт в стиле C00lkidd с поиском по части ника

-- === GUI ===
local ScreenGui = Instance.new("ScreenGui")
local Frame = Instance.new("Frame")
local Title = Instance.new("TextLabel")
local ByText = Instance.new("TextLabel")
local NameBox = Instance.new("TextBox")
local ExecuteButton = Instance.new("TextButton")
local ToggleButton = Instance.new("TextButton")

ScreenGui.Parent = game.CoreGui

Frame.Parent = ScreenGui
Frame.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
Frame.BorderSizePixel = 4
Frame.BorderColor3 = Color3.fromRGB(255, 0, 0)
Frame.Position = UDim2.new(0.3, 0, 0.3, 0)
Frame.Size = UDim2.new(0, 250, 0, 150)
Frame.Visible = true

Title.Parent = Frame
Title.BackgroundTransparency = 1
Title.Size = UDim2.new(1, 0, 0, 30)
Title.Font = Enum.Font.Arcade
Title.TextColor3 = Color3.fromRGB(255, 0, 0)
Title.Text = "C00lkidd Panel"
Title.TextScaled = true

ByText.Parent = Frame
ByText.BackgroundTransparency = 1
ByText.Position = UDim2.new(0, 0, 1, -20)
ByText.Size = UDim2.new(1, 0, 0, 20)
ByText.Font = Enum.Font.Arcade
ByText.TextColor3 = Color3.fromRGB(255, 0, 0)
ByText.Text = "by: hehe666255"
ByText.TextScaled = true

NameBox.Parent = Frame
NameBox.Position = UDim2.new(0.1, 0, 0.3, 0)
NameBox.Size = UDim2.new(0.8, 0, 0, 30)
NameBox.PlaceholderText = "Введите часть ника"
NameBox.Font = Enum.Font.Arcade
NameBox.TextColor3 = Color3.fromRGB(255, 255, 255)
NameBox.BackgroundColor3 = Color3.fromRGB(50, 0, 0)
NameBox.TextScaled = true

ExecuteButton.Parent = Frame
ExecuteButton.Position = UDim2.new(0.1, 0, 0.6, 0)
ExecuteButton.Size = UDim2.new(0.8, 0, 0, 30)
ExecuteButton.Text = "Запустить"
ExecuteButton.Font = Enum.Font.Arcade
ExecuteButton.TextColor3 = Color3.fromRGB(255, 255, 255)
ExecuteButton.BackgroundColor3 = Color3.fromRGB(80, 0, 0)
ExecuteButton.TextScaled = true

ToggleButton.Parent = ScreenGui
ToggleButton.Size = UDim2.new(0, 100, 0, 40)
ToggleButton.Position = UDim2.new(0, 0, 0.5, 0)
ToggleButton.Text = "☰"
ToggleButton.Font = Enum.Font.Arcade
ToggleButton.TextColor3 = Color3.fromRGB(255, 0, 0)
ToggleButton.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
ToggleButton.TextScaled = true

-- === Логика ===
ToggleButton.MouseButton1Click:Connect(function()
    Frame.Visible = not Frame.Visible
end)

ExecuteButton.MouseButton1Click:Connect(function()
    local targetName = string.lower(NameBox.Text)
    if targetName == "" then return end
    
    for _, player in ipairs(game.Players:GetPlayers()) do
        if string.find(string.lower(player.Name), targetName) then
            -- тут твой эффект
            game:GetService("StarterGui"):SetCore("SendNotification", {
                Title = "C00lkidd";
                Text = "Найден: " .. player.Name;
                Duration = 3;
            })
        end
    end
end)
