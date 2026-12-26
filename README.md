-- Fly: C on/off, WASD move, Space up, LeftControl down
local SPEED = 40
local flying = false
local Players = game:GetService("Players")

input.on_key_press("C", function()
    if input.is_typing() then return end
    flying = not flying
    print("Fly:", flying)
end)

client.set_event_callback("paint", function(dt)
    if not flying then return end

    local char = Players.LocalPlayer.Character
    local root = char and char:FindFirstChild("HumanoidRootPart")
    if not root then return end

    local cam = workspace.CurrentCamera.CFrame
    local move = Vector3.new(0, 0, 0)
    if not input.is_typing() then
        if input.is_key_down("W") then move += cam.LookVector end
        if input.is_key_down("S") then move -= cam.LookVector end
        if input.is_key_down("D") then move += cam.RightVector end
        if input.is_key_down("A") then move -= cam.RightVector end
        if input.is_key_down("Space") then move += Vector3.new(0, 1, 0) end
        if input.is_key_down("LeftControl") then move -= Vector3.new(0, 1, 0) end
    end
    if move.Magnitude > 0 then move = move.Unit end

    root.AssemblyLinearVelocity = Vector3.new(0, 0, 0)
    root.CFrame = root.CFrame + move * SPEED * (dt or 1 / 60)
end)

print("Fly loaded, press C")
