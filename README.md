-- Ring Teleport for penablox
-- 8 static rings around you. Bright = free, dark = wall. Press T to teleport.

local KEY = "T"

local tab = menu.new_tab("Teleport", "rbxassetid://10734975692")
local sec = tab:new_section("Ring Teleport", "Left")

local enabled  = sec:new_toggle("Enable", true)
local distance = sec:new_slider("Distance", 4, 25, 10, 0, " studs")
local size     = sec:new_slider("Ring Size", 0.5, 3, 1.2, 1, " studs")
local mode     = sec:new_combobox("Pick Ring", { "Where I look", "Random" }, "Where I look")
local openCol  = sec:new_colorpicker("Free Color", Color3.fromRGB(0, 255, 255))
local wallCol  = sec:new_colorpicker("Blocked Color", Color3.fromRGB(70, 70, 70))

local Players = game:GetService("Players")

local BODY_RADIUS = 1.5              -- space your body needs from a wall
local HEIGHTS = { -1.8, 0, 1.5 }     -- legs, torso, head (from root)
local SIDES = { -1, 0, 1 }           -- left edge, middle, right edge

local spots = {}

local function getRoot()
    local lp = Players.LocalPlayer
    local char = lp and lp.Character
    return char and char:FindFirstChild("HumanoidRootPart")
end

-- True if nothing is between you and the spot (checks your whole body width)
local function isFree(origin, dir, dist)
    local right = Vector3.new(-dir.Z, 0, dir.X)
    for _, h in ipairs(HEIGHTS) do
        for _, s in ipairs(SIDES) do
            local from = origin + Vector3.new(0, h, 0) + right * (s * BODY_RADIUS * 0.8)
            local to = from + dir * (dist + BODY_RADIUS)
            if trace.line(from, to) < 1 then
                return false
            end
        end
    end
    return true
end

local function updateSpots()
    table.clear(spots)
    local root = getRoot()
    if not root then return end

    local origin = root.Position
    local dist = distance:get()

    for i = 0, 7 do
        local a = math.rad(i * 45)   -- world angles, so rings don't spin with you
        local dir = Vector3.new(math.cos(a), 0, math.sin(a))
        local pos = origin + dir * dist

        -- put the ring on the floor
        local fraction, _, hit = trace.line(pos, pos - Vector3.new(0, 10, 0))
        local ringPos = if fraction < 1 then hit + Vector3.new(0, 0.1, 0)
            else pos - Vector3.new(0, 3, 0)

        spots[#spots + 1] = {
            dir = dir,
            pos = pos,
            ringPos = ringPos,
            free = isFree(origin, dir, dist),
        }
    end
end

local function pickSpot()
    local free = {}
    for _, spot in ipairs(spots) do
        if spot.free then free[#free + 1] = spot end
    end
    if #free == 0 then return nil end

    if mode:get() == "Random" then
        return free[math.random(1, #free)]
    end

    local look = workspace.CurrentCamera.CFrame.LookVector
    local flat = Vector3.new(look.X, 0, look.Z)
    local best, bestDot = nil, -math.huge
    for _, spot in ipairs(free) do
        local dot = flat:Dot(spot.dir)
        if dot > bestDot then
            best, bestDot = spot, dot
        end
    end
    return best
end

local function teleport()
    if not enabled:get() or input.is_typing() then return end

    updateSpots()                    -- fresh wall check right before moving
    local root = getRoot()
    local spot = pickSpot()
    if not root or not spot then
        notify("Teleport", "No free spot", 2)
        return
    end

    root.CFrame = root.CFrame + (spot.pos - root.Position)
end

input.on_key_press(KEY, teleport)

client.set_event_callback("paint", function()
    if not enabled:get() then
        render3d.clear()
        return
    end

    updateSpots()
    if #spots == 0 then
        render3d.clear()
        return
    end

    for _, spot in ipairs(spots) do
        render3d.ring(
            spot.ringPos,
            size:get(),
            0.15,
            if spot.free then openCol:get() else wallCol:get(),
            if spot.free then 0 else 0.5,
            true
        )
    end
end)

client.set_event_callback("shutdown", function()
    render3d.clear()
end)
