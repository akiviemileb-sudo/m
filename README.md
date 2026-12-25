-- Ring Teleport (custom GUI) for penablox
-- RightShift = open/close menu

local MENU_KEY = "RightShift"
local KEYS = { "T", "G", "X", "V", "C", "F" }
local COLORS = {
    { "Cyan",   Color3.fromRGB(0, 255, 255) },
    { "Green",  Color3.fromRGB(0, 255, 120) },
    { "Red",    Color3.fromRGB(255, 60, 70) },
    { "Purple", Color3.fromRGB(170, 90, 255) },
    { "Yellow", Color3.fromRGB(255, 220, 40) },
    { "White",  Color3.fromRGB(255, 255, 255) },
    { "Gray",   Color3.fromRGB(70, 70, 70) },
}

local cfg = {
    on = true, key = 1, count = 8, dist = 10, size = 1.2,
    random = false, free = 1, blocked = 7, showBlocked = true,
}
local saved = database.read("ring_tp_cfg")
if type(saved) == "table" then
    for k, v in pairs(saved) do cfg[k] = v end
end

local Players = game:GetService("Players")

------------------------------------------------------------ teleport logic
local spots = {}
local status          -- text object, made below

local function say(msg)
    status.Text = msg
    print(msg)
end

local function getRoot()
    local char = Players.LocalPlayer.Character
    return char and char:FindFirstChild("HumanoidRootPart")
end

local function getOrigin()
    local root = getRoot()
    if root then return root.Position end
    return entity.get_player_position(entity.get_local_player())
end

local function isFree(origin, dir, dist)
    local right = Vector3.new(-dir.Z, 0, dir.X)
    for _, h in ipairs({ -1.8, 0, 1.5 }) do
        for _, s in ipairs({ -1.2, 0, 1.2 }) do
            local from = origin + Vector3.new(0, h, 0) + right * s
            if trace.line(from, from + dir * (dist + 1.5)) < 1 then
                return false
            end
        end
    end
    return true
end

local function updateSpots()
    spots = {}
    local origin = getOrigin()
    if not origin then return end

    for i = 0, cfg.count - 1 do
        local a = math.rad(i * 360 / cfg.count)
        local dir = Vector3.new(math.cos(a), 0, math.sin(a))
        local pos = origin + dir * cfg.dist
        local fraction, _, hit = trace.line(pos, pos - Vector3.new(0, 10, 0))
        local ring = pos - Vector3.new(0, 3, 0)
        if fraction < 1 then ring = hit + Vector3.new(0, 0.1, 0) end
        table.insert(spots, { dir = dir, pos = pos, ring = ring, free = isFree(origin, dir, cfg.dist) })
    end
end

local function teleport()
    if not cfg.on or input.is_typing() then return end
    local root = getRoot()
    if not root then return say("No HumanoidRootPart found") end

    updateSpots()
    local free = {}
    for _, s in ipairs(spots) do
        if s.free then table.insert(free, s) end
    end
    if #free == 0 then return say("No free ring") end

    local pick = free[math.random(1, #free)]
    if not cfg.random then
        local look = workspace.CurrentCamera.CFrame.LookVector
        local flat = Vector3.new(look.X, 0, look.Z)
        local best = -math.huge
        for _, s in ipairs(free) do
            if flat:Dot(s.dir) > best then
                best, pick = flat:Dot(s.dir), s
            end
        end
    end

    local target = pick.pos
    root.CFrame = root.CFrame + (target - root.Position)
    say("Teleporting...")

    task.delay(0.4, function()
        local r = getRoot()
        if not r then return end
        local off = Vector3.new(r.Position.X - target.X, 0, r.Position.Z - target.Z).Magnitude
        if off > cfg.dist * 0.6 then
            say("Moved back (or you walked off)")
        else
            say("Teleported")
        end
    end)
end

------------------------------------------------------------ GUI
local function square(parent, x, y, w, h, col, z)
    local s = Drawing.new("Square")
    s.Size, s.Position, s.Color = vector(w, h), vector(x, y), col
    s.Filled, s.Rounding, s.ZIndex = true, 6, z
    if parent then s.Parent = parent end
    return s
end

local function text(parent, x, y, str, z)
    local t = Drawing.new("Text")
    t.Text, t.Position, t.Size = str, vector(x, y), 13
    t.Color, t.ZIndex, t.Parent = color(230, 230, 235), z, parent
    return t
end

local function onOff(v) return v and "On" or "Off" end
local function wrap(v, step, lo, hi)
    v = v + step
    if v > hi then return lo elseif v < lo then return hi end
    return v
end

local rows = {
    { "Enabled", function() return onOff(cfg.on) end, function() cfg.on = not cfg.on end },
    { "Teleport key", function() return KEYS[cfg.key] end, function(d) cfg.key = wrap(cfg.key, d, 1, #KEYS) end },
    { "Rings", function() return tostring(cfg.count) end, function(d) cfg.count = wrap(cfg.count, d, 4, 16) end },
    { "Distance", function() return tostring(cfg.dist) end, function(d) cfg.dist = wrap(cfg.dist, d, 4, 25) end },
    { "Ring size", function() return string.format("%.1f", cfg.size) end,
        function(d) cfg.size = wrap(cfg.size, d * 0.2, 0.4, 3) end },
    { "Pick ring", function() return cfg.random and "Random" or "Camera" end,
        function() cfg.random = not cfg.random end },
    { "Free color", function() return COLORS[cfg.free][1] end,
        function(d) cfg.free = wrap(cfg.free, d, 1, #COLORS) end },
    { "Blocked color", function() return COLORS[cfg.blocked][1] end,
        function(d) cfg.blocked = wrap(cfg.blocked, d, 1, #COLORS) end },
    { "Show blocked", function() return onOff(cfg.showBlocked) end,
        function() cfg.showBlocked = not cfg.showBlocked end },
}

local height = 40 + #rows * 28 + 30
local window = square(nil, 80, 160, 300, height, color(20, 22, 28), 10)
local header = square(window, 0, 0, 300, 32, color(35, 40, 55), 11)
text(header, 12, 9, "Ring Teleport  (RightShift)", 12)

for i, row in ipairs(rows) do
    local y = 40 + (i - 1) * 28
    text(window, 12, y + 4, row[1], 12)
    row.minus = square(window, 150, y, 24, 22, color(50, 55, 75), 11)
    text(row.minus, 9, 4, "<", 12)
    row.value = text(window, 184, y + 4, row[2](), 12)
    row.plus = square(window, 264, y, 24, 22, color(50, 55, 75), 11)
    text(row.plus, 9, 4, ">", 12)
end
status = text(window, 12, height - 22, "Ready", 12)

local drag = window:MakeDraggable(header)
local open = true
input.set_cursor_unlocked(true)

input.on_key_press(MENU_KEY, function()
    open = not open
    window.Visible = open
    input.set_cursor_unlocked(open)
end)

for i, key in ipairs(KEYS) do
    input.on_key_press(key, function()
        if cfg.key == i then teleport() end
    end)
end

client.set_event_callback("paint", function()
    if open then
        for _, row in ipairs(rows) do
            local d = 0
            if row.minus:IsClicked() then d = -1 end
            if row.plus:IsClicked() then d = 1 end
            if d ~= 0 then
                row[3](d)
                row.value.Text = row[2]()
                database.write("ring_tp_cfg", cfg)
            end
        end
    end

    render3d.clear()
    if not cfg.on then return end
    updateSpots()
    for _, s in ipairs(spots) do
        if s.free or cfg.showBlocked then
            local col = COLORS[if s.free then cfg.free else cfg.blocked][2]
            render3d.ring(s.ring, cfg.size, 0.15, col, if s.free then 0 else 0.5, true)
        end
    end
end)

client.set_event_callback("shutdown", function()
    input.lock_cursor()
    drag:Destroy()
    window:Destroy()
    render3d.clear()
end)
