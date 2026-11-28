-- Anti Lag v2.1: надпись + кнопка OFF / ON
-- Все настройки в CONFIG. Повторный запуск скрипта сам закрывает предыдущую копию.

local Players          = game:GetService("Players")
local Lighting         = game:GetService("Lighting")
local RunService       = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

if not game:IsLoaded() then game.Loaded:Wait() end

local env = (getgenv and getgenv()) or _G
if env.__AntiLagCleanup then pcall(env.__AntiLagCleanup) end

local CONFIG = {
    RemoveTextures   = true,   -- Decal, Texture, SurfaceAppearance, MeshPart.TextureID, SpecialMesh.TextureId
    RemoveStuds      = true,   -- шипы на полу: грани Studs/Inlet/Universal -> Smooth
    FlatMaterials    = true,   -- SmoothPlastic, без отражений (в том числе на вашем персонаже)
    LowMeshDetail    = true,   -- MeshPart.RenderFidelity = Performance
    StopAnimations   = true,   -- стоп анимации у не-игроков
    DestroyAnimators = false,  -- true = удалять Animator навсегда (быстрее, но может сломать логику)
    KillEffects      = true,   -- ParticleEmitter, Trail, Beam, Fire, Smoke, Sparkles, Explosion
    DisableLights    = true,   -- PointLight, SpotLight, SurfaceLight
    HideWorldGuis    = false,  -- BillboardGui/SurfaceGui в мире (подписи и цены над брейнротами тоже пропадут!)
    DisableShadows   = true,
    StripPostFx      = true,   -- Blur, Bloom, SunRays, DepthOfField, ColorCorrection, Atmosphere
    LowQuality       = true,   -- QualityLevel 1
    Reversible       = true,   -- true = OFF возвращает изменения; false = всё удаляется навсегда (меньше памяти)
    FpsCap           = 0,      -- 0 = не менять; иначе нужен setfpscap (не откатывается при OFF)
    FrameBudgetMs    = 4,      -- сколько миллисекунд на кадр тратить на проход
    SCOPE            = workspace, -- можно заменить на workspace:WaitForChild("ИмяПапки")
}

----------------------------------------------------------------
-- Состояние
----------------------------------------------------------------
local engineConns = {}
local guiConns = {}
local queue, qHead, qTail = {}, 1, 0
local running, busy = false, false
local scanning, scanTotal = false, 0

local weakK = { __mode = "k" }
local savedParts   = setmetatable({}, weakK)  -- BasePart -> оригинальные свойства
local savedSpecial = setmetatable({}, weakK)  -- SpecialMesh -> TextureId
local savedEnabled = setmetatable({}, weakK)  -- Instance -> исходный Enabled
local detached, detachedCount = {}, 0         -- снятые с родителя объекты
local MAX_DETACHED = 20000                    -- больше этого просто удаляем

local SURFACES = {
    "TopSurface", "BottomSurface", "LeftSurface",
    "RightSurface", "FrontSurface", "BackSurface",
}
local studTypes = {
    [Enum.SurfaceType.Studs] = true,
    [Enum.SurfaceType.Inlet] = true,
    [Enum.SurfaceType.Universal] = true,
}

local original = {
    shadows = Lighting.GlobalShadows,
    fogEnd = Lighting.FogEnd,
    quality = nil,
}
pcall(function() original.quality = settings().Rendering.QualityLevel end)

local terrain = workspace:FindFirstChildOfClass("Terrain")
local terrainWater, terrainDecoration
pcall(function()
    if terrain then
        terrainWater = {
            terrain.WaterWaveSize, terrain.WaterWaveSpeed,
            terrain.WaterReflectance, terrain.WaterTransparency,
        }
    end
end)
pcall(function()
    if terrain then terrainDecoration = terrain.Decoration end
end)

----------------------------------------------------------------
-- Обработка объектов
----------------------------------------------------------------
local function isPlayerCharacter(inst)
    local p = inst
    while p and p ~= workspace do
        if p:IsA("Model") and Players:GetPlayerFromCharacter(p) then
            return true
        end
        p = p.Parent
    end
    return false
end

local function isPostFx(v)
    return v:IsA("BlurEffect") or v:IsA("BloomEffect") or v:IsA("SunRaysEffect")
        or v:IsA("DepthOfFieldEffect") or v:IsA("ColorCorrectionEffect")
        or v:IsA("Atmosphere")
end

local function detach(inst)
    if CONFIG.Reversible and detachedCount < MAX_DETACHED then
        detachedCount += 1
        detached[detachedCount] = { inst = inst, parent = inst.Parent }
        inst.Parent = nil
    else
        inst:Destroy()
    end
end

local function disable(inst)
    if CONFIG.Reversible and savedEnabled[inst] == nil then
        savedEnabled[inst] = inst.Enabled
    end
    inst.Enabled = false
end

local function hookAnimator(animator)
    if CONFIG.DestroyAnimators then
        animator:Destroy()
        return
    end
    for _, track in ipairs(animator:GetPlayingAnimationTracks()) do
        pcall(function() track:Stop(0) end)
    end
    table.insert(engineConns, animator.AnimationPlayed:Connect(function(track)
        if running and CONFIG.StopAnimations then
            pcall(function() track:Stop(0) end)
        end
    end))
end

local function process(inst)
    if not inst.Parent then return end

    if CONFIG.KillEffects then
        if inst:IsA("ParticleEmitter") or inst:IsA("Trail") or inst:IsA("Beam")
            or inst:IsA("Fire") or inst:IsA("Smoke") or inst:IsA("Sparkles") then
            disable(inst)
            return
        end
        if inst:IsA("Explosion") then
            detach(inst)
            return
        end
    end

    if CONFIG.DisableLights and inst:IsA("Light") then
        disable(inst)
        return
    end

    if CONFIG.HideWorldGuis and (inst:IsA("BillboardGui") or inst:IsA("SurfaceGui")) then
        disable(inst)
        return
    end

    if CONFIG.RemoveTextures then
        if inst:IsA("Decal") or inst:IsA("Texture") or inst:IsA("SurfaceAppearance") then
            detach(inst)
            return
        end
        if inst:IsA("SpecialMesh") then
            if CONFIG.Reversible and savedSpecial[inst] == nil then
                savedSpecial[inst] = inst.TextureId
            end
            inst.TextureId = ""
            return
        end
    end

    if inst:IsA("BasePart") then
        local mesh = inst:IsA("MeshPart")
        if CONFIG.Reversible and not savedParts[inst] then
            savedParts[inst] = {
                mat = inst.Material,
                refl = inst.Reflectance,
                shadow = inst.CastShadow,
                fid = mesh and inst.RenderFidelity or nil,
                tex = mesh and inst.TextureID or nil,
                surf = nil,
            }
        end
        if CONFIG.FlatMaterials then
            inst.Material = Enum.Material.SmoothPlastic
            inst.Reflectance = 0
        end
        if CONFIG.DisableShadows then
            inst.CastShadow = false
        end
        if CONFIG.RemoveStuds and not mesh then
            local saved = savedParts[inst]
            for _, name in ipairs(SURFACES) do
                local ok, cur = pcall(function() return inst[name] end)
                if ok and studTypes[cur] then
                    if saved then
                        saved.surf = saved.surf or {}
                        if saved.surf[name] == nil then saved.surf[name] = cur end
                    end
                    pcall(function() inst[name] = Enum.SurfaceType.Smooth end)
                end
            end
        end
        if mesh then
            if CONFIG.LowMeshDetail then
                pcall(function() inst.RenderFidelity = Enum.RenderFidelity.Performance end)
            end
            if CONFIG.RemoveTextures then
                pcall(function() inst.TextureID = "" end)
            end
        end
        return
    end

    if CONFIG.StopAnimations and inst:IsA("Animator") then
        if not isPlayerCharacter(inst) then
            hookAnimator(inst)
        end
    end
end

local function enqueue(inst)
    qTail += 1
    queue[qTail] = inst
end

local function pump()
    local deadline = os.clock() + CONFIG.FrameBudgetMs / 1000
    local n = 0
    while qHead <= qTail do
        local inst = queue[qHead]
        queue[qHead] = nil
        qHead += 1
        n += 1
        pcall(process, inst)
        if n % 16 == 0 and os.clock() >= deadline then break end
    end
    if qHead > qTail then
        qHead, qTail = 1, 0
        scanning = false
    end
end

----------------------------------------------------------------
-- Глобальные настройки и откат
----------------------------------------------------------------
local function applyGlobal()
    pcall(function()
        if CONFIG.DisableShadows then
            Lighting.GlobalShadows = false
        end
        Lighting.FogEnd = 9e9
    end)

    if CONFIG.StripPostFx then
        for _, v in ipairs(Lighting:GetChildren()) do
            if isPostFx(v) then pcall(detach, v) end
        end
    end

    if terrain then
        pcall(function()
            terrain.WaterWaveSize, terrain.WaterWaveSpeed = 0, 0
            terrain.WaterReflectance, terrain.WaterTransparency = 0, 0
        end)
        pcall(function() terrain.Decoration = false end)
    end

    if CONFIG.LowQuality then
        pcall(function() settings().Rendering.QualityLevel = Enum.QualityLevel.Level01 end)
    end

    if CONFIG.FpsCap > 0 and typeof(setfpscap) == "function" then
        pcall(setfpscap, CONFIG.FpsCap)
    end
end

local function restoreAll(async)
    local counter = 0
    local function tick()
        counter += 1
        if async and counter % 400 == 0 then
            RunService.Heartbeat:Wait()
        end
    end

    for part, s in pairs(savedParts) do
        pcall(function()
            part.Material = s.mat
            part.Reflectance = s.refl
            part.CastShadow = s.shadow
            if s.fid then part.RenderFidelity = s.fid end
            if s.tex ~= nil then part.TextureID = s.tex end
        end)
        if s.surf then
            for name, value in pairs(s.surf) do
                pcall(function() part[name] = value end)
            end
        end
        tick()
    end
    table.clear(savedParts)

    for sm, tex in pairs(savedSpecial) do
        pcall(function() sm.TextureId = tex end)
        tick()
    end
    table.clear(savedSpecial)

    for inst, was in pairs(savedEnabled) do
        pcall(function() inst.Enabled = was end)
        tick()
    end
    table.clear(savedEnabled)

    for i = detachedCount, 1, -1 do
        local d = detached[i]
        pcall(function()
            if d.parent and d.parent:IsDescendantOf(game) then
                d.inst.Parent = d.parent
            end
        end)
        tick()
    end
    table.clear(detached)
    detachedCount = 0

    pcall(function() Lighting.GlobalShadows = original.shadows end)
    pcall(function() Lighting.FogEnd = original.fogEnd end)
    if original.quality then
        pcall(function() settings().Rendering.QualityLevel = original.quality end)
    end
    if terrain then
        if terrainWater then
            pcall(function()
                terrain.WaterWaveSize = terrainWater[1]
                terrain.WaterWaveSpeed = terrainWater[2]
                terrain.WaterReflectance = terrainWater[3]
                terrain.WaterTransparency = terrainWater[4]
            end)
        end
        if terrainDecoration ~= nil then
            pcall(function() terrain.Decoration = terrainDecoration end)
        end
    end
end

local function startEngine()
    if running then return end
    running = true
    applyGlobal()

    table.insert(engineConns, CONFIG.SCOPE.DescendantAdded:Connect(enqueue))
    table.insert(engineConns, Lighting.ChildAdded:Connect(function(c)
        if CONFIG.StripPostFx and isPostFx(c) then pcall(detach, c) end
    end))

    local list = CONFIG.SCOPE:GetDescendants()
    queue, qHead, qTail = list, 1, #list
    scanTotal, scanning = #list, #list > 0

    table.insert(engineConns, RunService.Heartbeat:Connect(pump))
end

local function stopEngine(async)
    running = false
    scanning = false
    for _, c in ipairs(engineConns) do pcall(function() c:Disconnect() end) end
    table.clear(engineConns)
    queue, qHead, qTail = {}, 1, 0
    restoreAll(async)
end

----------------------------------------------------------------
-- GUI: надпись + OFF/ON
----------------------------------------------------------------
local ACCENT = Color3.fromRGB(46, 204, 113)
local OFFCOL = Color3.fromRGB(62, 74, 65)

local gui = Instance.new("ScreenGui")
gui.Name = "AntiLagGui"
gui.ResetOnSpawn = false
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
gui.DisplayOrder = 999

local parented = false
if typeof(gethui) == "function" then
    pcall(function()
        gui.Parent = gethui()
        parented = gui.Parent ~= nil
    end)
end
if not parented then
    pcall(function()
        gui.Parent = game:GetService("CoreGui")
        parented = gui.Parent ~= nil
    end)
end
if not parented then
    gui.Parent = Players.LocalPlayer:WaitForChild("PlayerGui")
end

local window = Instance.new("Frame")
window.Size = UDim2.fromOffset(150, 74)
window.Position = UDim2.new(0.5, -75, 0, 60)
window.BackgroundColor3 = Color3.fromRGB(14, 22, 16)
window.BorderSizePixel = 0
window.Parent = gui
Instance.new("UICorner", window).CornerRadius = UDim.new(0, 10)

local handle = Instance.new("Frame")
handle.Size = UDim2.new(1, 0, 0, 28)
handle.BackgroundColor3 = Color3.fromRGB(18, 48, 28)
handle.BorderSizePixel = 0
handle.Parent = window
Instance.new("UICorner", handle).CornerRadius = UDim.new(0, 10)

local title = Instance.new("TextLabel")
title.Size = UDim2.fromScale(1, 1)
title.BackgroundTransparency = 1
title.Text = "ANTI LAG"
title.Font = Enum.Font.SourceSansBold
title.TextSize = 20
title.TextColor3 = ACCENT
title.Parent = handle

local toggle = Instance.new("TextButton")
toggle.AnchorPoint = Vector2.new(0.5, 1)
toggle.Position = UDim2.new(0.5, 0, 1, -8)
toggle.Size = UDim2.new(1, -16, 0, 30)
toggle.BorderSizePixel = 0
toggle.Font = Enum.Font.SourceSansBold
toggle.TextSize = 20
toggle.Parent = window
Instance.new("UICorner", toggle).CornerRadius = UDim.new(0, 8)

local function refresh()
    if busy then
        toggle.Text = "..."
        toggle.BackgroundColor3 = OFFCOL
        toggle.TextColor3 = Color3.fromRGB(230, 242, 233)
    elseif running then
        local text = "ON"
        if scanning and scanTotal > 0 then
            local pending = math.max(0, qTail - qHead + 1)
            local pct = math.clamp(math.floor((1 - pending / scanTotal) * 100), 0, 99)
            text = "ON " .. pct .. "%"
        end
        toggle.Text = text
        toggle.BackgroundColor3 = ACCENT
        toggle.TextColor3 = Color3.fromRGB(8, 20, 12)
    else
        toggle.Text = "OFF"
        toggle.BackgroundColor3 = OFFCOL
        toggle.TextColor3 = Color3.fromRGB(230, 242, 233)
    end
end
refresh()

table.insert(guiConns, toggle.Activated:Connect(function()
    if busy then return end
    if running then
        busy = true
        task.spawn(function()
            stopEngine(true)
            busy = false
            refresh()
        end)
    else
        startEngine()
    end
    refresh()
end))

do
    local acc = 0
    table.insert(guiConns, RunService.Heartbeat:Connect(function(dt)
        acc += dt
        if acc >= 0.25 then
            acc = 0
            refresh()
        end
    end))
end

-- Перетаскивание за надпись (мышь и тач)
do
    local dragging, dragStart, startPos
    table.insert(guiConns, handle.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPos = window.Position
            local c
            c = input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End then
                    dragging = false
                    c:Disconnect()
                end
            end)
        end
    end))
    table.insert(guiConns, UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch) then
            local d = input.Position - dragStart
            window.Position = UDim2.new(
                startPos.X.Scale, startPos.X.Offset + d.X,
                startPos.Y.Scale, startPos.Y.Offset + d.Y)
        end
    end))
end

env.__AntiLagCleanup = function()
    stopEngine(false)
    for _, c in ipairs(guiConns) do pcall(function() c:Disconnect() end) end
    table.clear(guiConns)
    pcall(function() gui:Destroy() end)
    env.__AntiLagCleanup = nil
end

print("[AntiLag v2.1] загружен, кнопка OFF/ON")
