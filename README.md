
-- NOVA HUB | EXP TRACKER
-- LocalScript

local Players = game:GetService("Players")
local player = Players.LocalPlayer

local gui = Instance.new("ScreenGui")
gui.Name = "NOVA_HUB"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local main = Instance.new("Frame")
main.Size = UDim2.fromOffset(290,260)
main.Position = UDim2.new(0.5,-145,0.5,-130)
main.BackgroundColor3 = Color3.fromRGB(7,17,35)
main.Active = true
main.Draggable = true
main.Parent = gui

Instance.new("UICorner",main).CornerRadius = UDim.new(0,12)

local outline = Instance.new("UIStroke",main)
outline.Color = Color3.fromRGB(30,130,255)
outline.Thickness = 2

local function label(text,y)
    local l = Instance.new("TextLabel")
    l.Size = UDim2.new(1,-20,0,35)
    l.Position = UDim2.fromOffset(10,y)
    l.BackgroundColor3 = Color3.fromRGB(15,35,65)
    l.TextColor3 = Color3.fromRGB(150,205,255)
    l.Font = Enum.Font.GothamBold
    l.TextSize = 13
    l.Text = text
    l.Parent = main
    Instance.new("UICorner",l).CornerRadius = UDim.new(0,7)
    return l
end

local title = label("NOVA HUB | EXP FARM",8)
title.TextColor3 = Color3.fromRGB(60,165,255)

local level = label("LEVEL: Loading...",52)
local exp = label("EXP: Loading...",94)
local position = label("POSITION: Loading...",136)
local timer = label("TIME: 00:00",178)

local running = true
local seconds = 0

local toggle = Instance.new("TextButton")
toggle.Size = UDim2.fromOffset(80,28)
toggle.Position = UDim2.new(1,-90,1,-38)
toggle.Text = "PAUSE"
toggle.Parent = main

toggle.MouseButton1Click:Connect(function()
    running = not running
    toggle.Text = running and "PAUSE" or "RESUME"
end)

task.spawn(function()
    while gui.Parent do
        task.wait(1)

        if running then
            seconds += 1
            timer.Text = string.format(
                "TIME: %02d:%02d",
                math.floor(seconds/60),
                seconds%60
            )
        end

        local leaderstats = player:FindFirstChild("leaderstats")

        if leaderstats then
            local lv = leaderstats:FindFirstChild("Level")
            local xp = leaderstats:FindFirstChild("EXP")
                or leaderstats:FindFirstChild("XP")

            if lv then
                level.Text = "LEVEL: "..lv.Value
            end

            if xp then
                exp.Text = "EXP: "..xp.Value
            end
        end

        local character = player.Character
        local root = character and character:FindFirstChild("HumanoidRootPart")

        if root then
            local p = root.Position
            position.Text = string.format(
                "POS: %.0f, %.0f, %.0f",
                p.X,p.Y,p.Z
            )
        end
    end
end)

print("NOVA HUB Loaded!")
