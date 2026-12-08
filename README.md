
-- NOVA HUB | Project Remastered
-- Mobile UI Utility

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local player = Players.LocalPlayer

local gui = Instance.new("ScreenGui")
gui.Name = "NOVA_HUB"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local main = Instance.new("Frame")
main.Size = UDim2.fromOffset(300, 340)
main.Position = UDim2.new(0.5, -150, 0.5, -170)
main.BackgroundColor3 = Color3.fromRGB(8, 18, 38)
main.Active = true
main.Draggable = true
main.Parent = gui

Instance.new("UICorner",main).CornerRadius = UDim.new(0,12)

local stroke = Instance.new("UIStroke",main)
stroke.Color = Color3.fromRGB(25,130,255)
stroke.Thickness = 2

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1,-90,0,45)
title.Position = UDim2.fromOffset(12,0)
title.BackgroundTransparency = 1
title.Text = "NOVA HUB"
title.TextColor3 = Color3.fromRGB(70,165,255)
title.Font = Enum.Font.GothamBold
title.TextSize = 22
title.TextXAlignment = Enum.TextXAlignment.Left
title.Parent = main

local function makeButton(name,y)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(1,-24,0,42)
    b.Position = UDim2.fromOffset(12,y)
    b.BackgroundColor3 = Color3.fromRGB(16,42,75)
    b.TextColor3 = Color3.fromRGB(220,235,255)
    b.Font = Enum.Font.GothamBold
    b.TextSize = 13
    b.Text = name
    b.Parent = main
    Instance.new("UICorner",b).CornerRadius = UDim.new(0,8)
    return b
end

local minimize = Instance.new("TextButton")
minimize.Size = UDim2.fromOffset(32,32)
minimize.Position = UDim2.new(1,-78,0,7)
minimize.Text = "—"
minimize.Parent = main

local close = Instance.new("TextButton")
close.Size = UDim2.fromOffset(32,32)
close.Position = UDim2.new(1,-40,0,7)
close.Text = "X"
close.Parent = main

local status = Instance.new("TextLabel")
status.Size = UDim2.new(1,-24,0,25)
status.Position = UDim2.fromOffset(12,50)
status.BackgroundTransparency = 1
status.TextColor3 = Color3.fromRGB(70,220,160)
status.Text = "STATUS: READY"
status.Font = Enum.Font.GothamBold
status.TextSize = 12
status.Parent = main

local timerButton = makeButton("START TIMER",85)
local speedButton = makeButton("WALK SPEED: DEFAULT",135)
local positionButton = makeButton("SHOW POSITION",185)
local resetButton = makeButton("RESET CHARACTER",235)

local running = false
local seconds = 0
local speedOn = false
local positionOn = false
local minimized = false

timerButton.MouseButton1Click:Connect(function()
    running = not running
    timerButton.Text = running and "STOP TIMER" or "START TIMER"
end)

task.spawn(function()
    while gui.Parent do
        task.wait(1)
        if running then
            seconds += 1
            status.Text = string.format(
                "PLAY TIME: %02d:%02d",
                math.floor(seconds/60),
                seconds%60
            )
        end
    end
end)

speedButton.MouseButton1Click:Connect(function()
    local character = player.Character
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")
    if not humanoid then return end

    speedOn = not speedOn
    humanoid.WalkSpeed = speedOn and 20 or 16
    speedButton.Text = speedOn and "WALK SPEED: 20" or "WALK SPEED: DEFAULT"
end)

positionButton.MouseButton1Click:Connect(function()
    positionOn = not positionOn

    if positionOn then
        local root = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
        if root then
            local p = root.Position
            positionButton.Text = string.format(
                "X %.0f Y %.0f Z %.0f",p.X,p.Y,p.Z
            )
        end
    else
        positionButton.Text = "SHOW POSITION"
    end
end)

resetButton.MouseButton1Click:Connect(function()
    local character = player.Character
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")
    if humanoid then
        humanoid.Health = 0
    end
end)

minimize.MouseButton1Click:Connect(function()
    minimized = not minimized
    for _,v in ipairs(main:GetChildren()) do
        if v:IsA("TextButton") and v ~= minimize and v ~= close then
            v.Visible = not minimized
        end
    end
    status.Visible = not minimized
    main.Size = minimized and UDim2.fromOffset(300,45)
        or UDim2.fromOffset(300,340)
end)

close.MouseButton1Click:Connect(function()
    gui:Destroy()
end)

print("NOVA HUB Loaded!")
