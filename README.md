--========================================
-- NOVA HUB | DARK BLUE GAMING
-- Roblox Studio | LocalScript
--========================================

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

local gui = Instance.new("ScreenGui")
gui.Name = "NOVA_HUB"
gui.ResetOnSpawn = false
gui.Parent = playerGui

local main = Instance.new("Frame")
main.Name = "Main"
main.Size = UDim2.fromOffset(330, 410)
main.Position = UDim2.new(0.5, -165, 0.5, -205)
main.BackgroundColor3 = Color3.fromRGB(7, 16, 32)
main.BorderSizePixel = 0
main.Active = true
main.Draggable = true
main.Parent = gui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 12)
corner.Parent = main

local stroke = Instance.new("UIStroke")
stroke.Color = Color3.fromRGB(30, 130, 255)
stroke.Thickness = 1.5
stroke.Parent = main

-- HEADER
local header = Instance.new("Frame")
header.Size = UDim2.new(1, 0, 0, 55)
header.BackgroundColor3 = Color3.fromRGB(12, 35, 65)
header.BorderSizePixel = 0
header.Parent = main

local headerCorner = Instance.new("UICorner")
headerCorner.CornerRadius = UDim.new(0, 12)
headerCorner.Parent = header

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -100, 1, 0)
title.Position = UDim2.fromOffset(15, 0)
title.BackgroundTransparency = 1
title.Text = "NOVA HUB"
title.TextColor3 = Color3.fromRGB(75, 170, 255)
title.TextSize = 23
title.Font = Enum.Font.GothamBold
title.TextXAlignment = Enum.TextXAlignment.Left
title.Parent = header

-- MINIMIZE
local minimize = Instance.new("TextButton")
minimize.Size = UDim2.fromOffset(35, 35)
minimize.Position = UDim2.new(1, -45, 0, 10)
minimize.BackgroundColor3 = Color3.fromRGB(25, 80, 140)
minimize.Text = "—"
minimize.TextColor3 = Color3.new(1,1,1)
minimize.TextSize = 22
minimize.Font = Enum.Font.GothamBold
minimize.Parent = header

Instance.new("UICorner", minimize).CornerRadius = UDim.new(0, 8)

-- CONTENT
local content = Instance.new("Frame")
content.Size = UDim2.new(1, -24, 1, -120)
content.Position = UDim2.fromOffset(12, 65)
content.BackgroundTransparency = 1
content.Parent = main

local layout = Instance.new("UIListLayout")
layout.Padding = UDim.new(0, 8)
layout.Parent = content

-- STATUS
local status = Instance.new("TextLabel")
status.Size = UDim2.new(1, -24, 0, 30)
status.Position = UDim2.new(0, 12, 1, -42)
status.BackgroundColor3 = Color3.fromRGB(12, 35, 65)
status.Text = "STATUS: READY"
status.TextColor3 = Color3.fromRGB(70, 220, 160)
status.Font = Enum.Font.GothamBold
status.TextSize = 12
status.Parent = main

Instance.new("UICorner", status).CornerRadius = UDim.new(0, 7)

-- SYSTEMS
local systems = {
    "AUTO FARM",
    "AUTO BOSS",
    "AUTO FRUIT",
    "AUTO CHEST",
    "AUTO PVP"
}

local enabled = {}

local function createButton(name)
    enabled[name] = false

    local button = Instance.new("TextButton")
    button.Name = name
    button.Size = UDim2.new(1, 0, 0, 48)
    button.BackgroundColor3 = Color3.fromRGB(15, 35, 60)
    button.Text = name .. "     [ OFF ]"
    button.TextColor3 = Color3.fromRGB(180, 205, 230)
    button.TextSize = 14
    button.Font = Enum.Font.GothamBold
    button.Parent = content

    Instance.new("UICorner", button).CornerRadius = UDim.new(0, 8)

    local outline = Instance.new("UIStroke")
    outline.Color = Color3.fromRGB(30, 90, 150)
    outline.Parent = button

    button.MouseButton1Click:Connect(function()
        enabled[name] = not enabled[name]

        if enabled[name] then
            button.Text = name .. "     [ ON ]"
            button.BackgroundColor3 = Color3.fromRGB(15, 75, 125)
            button.TextColor3 = Color3.new(1,1,1)
        else
            button.Text = name .. "     [ OFF ]"
            button.BackgroundColor3 = Color3.fromRGB(15, 35, 60)
            button.TextColor3 = Color3.fromRGB(180, 205, 230)
        end

        status.Text = "STATUS: " .. name ..
            (enabled[name] and " ENABLED" or " DISABLED")
    end)
end

for _, name in ipairs(systems) do
    createButton(name)
end

-- MINIMIZE / RESTORE
local minimized = false

minimize.MouseButton1Click:Connect(function()
    minimized = not minimized

    content.Visible = not minimized
    status.Visible = not minimized

    main:TweenSize(
        minimized and UDim2.fromOffset(330, 55)
        or UDim2.fromOffset(330, 410),
        Enum.EasingDirection.Out,
        Enum.EasingStyle.Quad,
        0.2,
        true
    )
end)

print("NOVA HUB Loaded!")
