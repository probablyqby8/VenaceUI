-- ====================================================================
-- VENANCE UI LIBRARY  (Luau & Lua 5.1 Compatible)
-- Black interior · White text · Green/White side gradients
-- Includes Asset Resolver, Smooth Animations, Watermark, Key System
-- Default Discord: https://discord.gg/9SnDGxH9wD
-- ====================================================================

local VenanceUI = {
    Version = "1.0.0",
}

local _env = (type(getgenv) == "function" and getgenv()) or _G

local function safeClone(svc)
    if type(cloneref) == "function" then
        local ok, r = pcall(cloneref, svc)
        if ok and r then return r end
    end
    return svc
end

local Svc = {
    Http    = safeClone(game:GetService("HttpService")),
    Players = safeClone(game:GetService("Players")),
    Run     = safeClone(game:GetService("RunService")),
    Tween   = safeClone(game:GetService("TweenService")),
    UIS     = safeClone(game:GetService("UserInputService")),
    Sound   = safeClone(game:GetService("SoundService")),
    Stats   = safeClone(game:GetService("Stats")),
    Content = safeClone(game:GetService("ContentProvider")),
    Insert  = safeClone(game:GetService("InsertService")),
}

local Caps = {
    GetHui    = type(gethui) == "function",
    Protect   = type(protect_gui) == "function",
    Clipboard = type(setclipboard) == "function",
    SynProt   = type(syn) == "table" and type(syn.protect_gui) == "function",
    IsFile    = type(isfile) == "function" and type(readfile) == "function" and type(writefile) == "function",
}

local DefaultTheme = {
    Bg        = Color3.fromRGB(9,   9,   11),
    Sidebar   = Color3.fromRGB(12,  12,  15),
    Card      = Color3.fromRGB(16,  16,  20),
    CardHover = Color3.fromRGB(22,  24,  28),
    Input     = Color3.fromRGB(13,  13,  17),
    Border    = Color3.fromRGB(32,  34,  38),
    Green     = Color3.fromRGB(0,   225, 110),
    White     = Color3.fromRGB(255, 255, 255),
    Text      = Color3.fromRGB(245, 247, 246),
    TextSub   = Color3.fromRGB(145, 152, 149),
    TextDim   = Color3.fromRGB(92,  98,  96),
    Danger    = Color3.fromRGB(235, 68,  78),
    Warn      = Color3.fromRGB(235, 182, 58),
    Discord   = Color3.fromRGB(88,  101, 242),
    F         = Enum.Font.GothamMedium,
    FBold     = Enum.Font.GothamBold,
    FSemi     = Enum.Font.GothamSemibold,
}

local function rngName(prefix)
    local ok, id = pcall(function() return Svc.Http:GenerateGUID(false) end)
    if ok and id then return (prefix or "") .. id:sub(1, 12) end
    local chars = "abcdefghijklmnopqrstuvwxyz0123456789"
    local out = prefix or ""
    for _ = 1, 12 do
        local i = math.random(1, #chars)
        out = out .. chars:sub(i, i)
    end
    return out
end

local function trimStr(s)
    return tostring(s or ""):gsub("^%s+", ""):gsub("%s+$", "")
end

local function keyName(k)
    return tostring(k):gsub("Enum%.UserInputType%.", ""):gsub("Enum%.KeyCode%.", "")
end

local function cloneTheme(custom, accentOverride)
    local t = {}
    for k, v in pairs(DefaultTheme) do t[k] = v end
    if type(custom) == "table" then
        for k, v in pairs(custom) do t[k] = v end
    end
    if accentOverride then t.Green = accentOverride end
    return t
end

local function getGuiParent()
    if Caps.GetHui then
        local ok, h = pcall(gethui)
        if ok and h then return h end
    end
    local ok, cg = pcall(game.GetService, game, "CoreGui")
    if ok and cg then return cg end
    local lp = Svc.Players.LocalPlayer
    if lp then return lp:WaitForChild("PlayerGui") end
    return workspace
end

local function roundStep(val, step)
    if not step or step <= 0 or step >= 1 then
        return math.floor(val + 0.5)
    end
    local inv = math.floor(1 / step + 0.5)
    return math.floor(val * inv + 0.5) / inv
end

-- Public key hash utility so authors can pre-hash license keys safely
function VenanceUI:HashKey(str, saltA, saltB)
    local s = trimStr(str)
    local mask = 0xFFFFFFFF
    local h1 = 5381
    local s1 = s .. (saltA or "::VN_HB")
    for i = 1, #s1 do
        h1 = bit32.band(h1 * 33 + string.byte(s1, i), mask)
    end
    local h2 = 2166136261
    local s2 = (saltB or "HB::") .. s
    for i = 1, #s2 do
        h2 = bit32.bxor(h2, string.byte(s2, i))
        local rot = bit32.lrotate(h2, 5)
        h2 = bit32.band(rot + h2 * 13 + 2654435769, mask)
    end
    return string.format("%08x%08x", h1, h2)
end

-- Low-level UI element builders
local UI = {}

function UI.new(kind, props)
    local inst = Instance.new(kind)
    if kind == "Frame" or kind == "TextButton" or kind == "ImageLabel" then
        inst.BorderSizePixel = 0
    end
    if kind == "TextLabel" or kind == "TextButton" or kind == "ImageLabel" then
        inst.BackgroundTransparency = 1
    end
    if kind == "TextButton" then
        inst.AutoButtonColor = false
    end
    if kind == "ImageLabel" then
        inst.ScaleType = Enum.ScaleType.Fit
    end
    if props then
        for k, v in pairs(props) do inst[k] = v end
    end
    return inst
end

function UI.corner(parent, r)
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, r or 8)
    c.Parent = parent
    return c
end

function UI.stroke(parent, col, thick, trans)
    local s = Instance.new("UIStroke")
    s.Color = col
    s.Thickness = thick or 1
    if trans then s.Transparency = trans end
    s.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    s.Parent = parent
    return s
end

function UI.scale(parent, initial)
    local sc = Instance.new("UIScale")
    sc.Scale = initial or 1
    sc.Parent = parent
    return sc
end

function UI.sideGrad(parent, T, rot, fadeEnds)
    local g = Instance.new("UIGradient")
    g.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, T.Green),
        ColorSequenceKeypoint.new(0.5, T.White),
        ColorSequenceKeypoint.new(1, T.Green),
    })
    if fadeEnds then
        g.Transparency = NumberSequence.new({
            NumberSequenceKeypoint.new(0, 0.9),
            NumberSequenceKeypoint.new(0.25, 0.15),
            NumberSequenceKeypoint.new(0.5, 0),
            NumberSequenceKeypoint.new(0.75, 0.15),
            NumberSequenceKeypoint.new(1, 0.9),
        })
    end
    g.Rotation = rot or 90
    g.Parent = parent
    return g
end

function UI.sideBorder(win, T, z)
    local zi = z or 5
    local st = UI.stroke(win, T.White, 1.2, 0.35)
    UI.sideGrad(st, T, 0, false)

    local leftEdge = UI.new("Frame", {
        Size = UDim2.new(0, 2, 1, -24),
        Position = UDim2.new(0, 0, 0, 12),
        BackgroundColor3 = T.White,
        ZIndex = zi,
        Parent = win,
    })
    UI.corner(leftEdge, 1)
    UI.sideGrad(leftEdge, T, 90, true)

    local rightEdge = UI.new("Frame", {
        Size = UDim2.new(0, 2, 1, -24),
        Position = UDim2.new(1, -2, 0, 12),
        BackgroundColor3 = T.White,
        ZIndex = zi,
        Parent = win,
    })
    UI.corner(rightEdge, 1)
    UI.sideGrad(rightEdge, T, 90, true)
end

function UI.popIn(frame, sc, targetPos)
    sc.Scale = 0.92
    frame.Position = UDim2.new(targetPos.X.Scale, targetPos.X.Offset, targetPos.Y.Scale, targetPos.Y.Offset + 10)
    frame.Visible = true
    Svc.Tween:Create(sc, TweenInfo.new(0.28, Enum.EasingStyle.Exponential, Enum.EasingDirection.Out), { Scale = 1 }):Play()
    Svc.Tween:Create(frame, TweenInfo.new(0.28, Enum.EasingStyle.Exponential, Enum.EasingDirection.Out), { Position = targetPos }):Play()
end

function UI.popOut(frame, sc, basePos, onDone)
    local finished = false
    local function finish()
        if finished then return end
        finished = true
        frame.Visible = false
        frame.Position = basePos
        sc.Scale = 1
        if onDone then onDone() end
    end
    local tw1 = Svc.Tween:Create(sc, TweenInfo.new(0.18, Enum.EasingStyle.Quint, Enum.EasingDirection.In), { Scale = 0.93 })
    local tw2 = Svc.Tween:Create(frame, TweenInfo.new(0.18, Enum.EasingStyle.Quint, Enum.EasingDirection.In), {
        Position = UDim2.new(basePos.X.Scale, basePos.X.Offset, basePos.Y.Scale, basePos.Y.Offset + 8),
    })
    tw1.Completed:Connect(finish)
    tw1:Play()
    tw2:Play()
    task.delay(0.22, finish)
end

function UI.shake(frame, basePos)
    task.spawn(function()
        for _, dx in ipairs({ 7, -7, 5, -4, 0 }) do
            Svc.Tween:Create(frame, TweenInfo.new(0.045, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {
                Position = UDim2.new(basePos.X.Scale, basePos.X.Offset + dx, basePos.Y.Scale, basePos.Y.Offset),
            }):Play()
            task.wait(0.05)
        end
    end)
end

function UI.hoverProp(obj, prop, normalVal, hoverVal, dur)
    local tInfo = TweenInfo.new(dur or 0.12)
    local onEnter, onLeave = {}, {}
    onEnter[prop] = hoverVal
    onLeave[prop] = normalVal
    obj.MouseEnter:Connect(function() Svc.Tween:Create(obj, tInfo, onEnter):Play() end)
    obj.MouseLeave:Connect(function() Svc.Tween:Create(obj, tInfo, onLeave):Play() end)
end

function VenanceUI:CreateWindow(opts)
    opts = opts or {}

    local cleanupKey = "__VN_CLEANUP_" .. tostring(opts.Id or "DEFAULT")
    if type(_env[cleanupKey]) == "function" then
        pcall(_env[cleanupKey])
        _env[cleanupKey] = nil
    end

    local T = cloneTheme(opts.Theme, opts.AccentColor)
    local winW = (type(opts.Size) == "table" and opts.Size[1]) or 660
    local winH = (type(opts.Size) == "table" and opts.Size[2]) or 456
    local title = tostring(opts.Title or "Venance")
    local subtitle = tostring(opts.Subtitle or "Universal")
    local logoId = tostring(opts.LogoId or "131886625536476")
    local discordId = tostring(opts.DiscordLogoId or "137441869704533")
    local discordUrl = tostring(opts.DiscordInvite or "https://discord.gg/9SnDGxH9wD")
    local discordText = tostring(opts.DiscordText or (title .. " Discord"))
    local tagName = "__VN_TAG_" .. tostring(opts.Id or "DEFAULT")
    local watermarkName = tostring(opts.WatermarkTitle or title)
    local soundId = opts.ClickSoundId
    if soundId == nil then soundId = "140207837688369" end

    local ksCfg = type(opts.KeySystem) == "table" and opts.KeySystem or {}
    local ksEnabled = (ksCfg.Enabled ~= false)
    local ksFreeMode = (ksCfg.FreeMode ~= false)

    local S = {
        Destroyed    = false,
        Unlocked     = not ksEnabled,
        Started      = false,
        MenuOpen     = false,
        BindCapture  = false,
        Watermark    = (opts.Watermark == true),
        MenuKey      = opts.MenuKey or Enum.KeyCode.Insert,
        MenuKeyUIT   = (opts.MenuKeyIsMouse == true),
        MenuKeyStr   = keyName(opts.MenuKey or Enum.KeyCode.Insert),
        ActiveDrop   = nil,
        ActiveTab    = nil,
        Connections  = {},
        UnloadHooks  = {},
        Tabs         = {},
        TabOrder     = {},
        Pages        = {},
        TabBtns      = {},
        TabBars      = {},
        TabLockTags  = {},
        LockBanners  = {},
        LayoutOrders = {},
        Flags        = {},
        LogoRefs     = {},
        ResolvedImgs = {},
        LastClick    = 0,
        LastPingUpd  = 0,
        Ping         = 0,
        FPS          = 60,
        WmAccum      = 0,
        ClickSound   = nil,
    }

    local function conn(c)
        table.insert(S.Connections, c)
        return c
    end

    -- Click sound setup
    if type(soundId) == "string" and soundId ~= "" then
        local ok, snd = pcall(function()
            local s = Instance.new("Sound")
            s.Name = rngName("s_")
            s.SoundId = "rbxassetid://" .. soundId
            s.Volume = tonumber(opts.ClickVolume) or 0.22
            s.Looped = false
            s.Parent = Svc.Sound
            return s
        end)
        if ok and snd then
            S.ClickSound = snd
            task.spawn(function() pcall(Svc.Content.PreloadAsync, Svc.Content, { snd }) end)
        end
    end

    local function doClick()
        if not S.ClickSound then return end
        local now = tick()
        if now - S.LastClick < 0.04 then return end
        S.LastClick = now
        pcall(function()
            local c = S.ClickSound:Clone()
            c.TimePosition = 0
            c.Parent = Svc.Sound
            c:Play()
            c.Ended:Connect(function() pcall(c.Destroy, c) end)
            task.delay(2.5, function() if c and c.Parent then pcall(c.Destroy, c) end end)
        end)
    end

    -- Asset resolver for decal/image IDs (plus rbxthumb fallback)
    local function thumbUrl(id)
        return "rbxthumb://type=Asset&id=" .. id .. "&w=420&h=420"
    end

    local function bindAssetImage(imgLabel, assetId)
        if not assetId or assetId == "" then return end
        local thumb = thumbUrl(assetId)
        imgLabel.Image = S.ResolvedImgs[assetId] or thumb
        table.insert(S.LogoRefs, { id = assetId, thumb = thumb, label = imgLabel })
    end

    task.spawn(function()
        local ids = {}
        if logoId ~= "" then table.insert(ids, logoId) end
        if discordId ~= "" and discordId ~= logoId then table.insert(ids, discordId) end
        for _, assetId in ipairs(ids) do
            if S.Destroyed then return end
            local resolved = nil
            local okObj, objs = pcall(function() return game:GetObjects("rbxassetid://" .. assetId) end)
            if okObj and type(objs) == "table" and objs[1] then
                local obj = objs[1]
                if obj:IsA("Decal") or obj:IsA("Texture") then
                    if obj.Texture ~= "" then resolved = obj.Texture end
                elseif obj:IsA("ShirtGraphic") then
                    if obj.Graphic ~= "" then resolved = obj.Graphic end
                end
                pcall(obj.Destroy, obj)
            end
            if not resolved and tonumber(assetId) then
                local okIns, loaded = pcall(function() return Svc.Insert:LoadAsset(tonumber(assetId)) end)
                if okIns and loaded then
                    local dec = loaded:FindFirstChildWhichIsA("Decal", true)
                    if dec and dec.Texture ~= "" then resolved = dec.Texture end
                    pcall(loaded.Destroy, loaded)
                end
            end
            if resolved then
                S.ResolvedImgs[assetId] = resolved
                for _, entry in ipairs(S.LogoRefs) do
                    if entry.id == assetId and entry.label and entry.label.Parent then
                        entry.label.Image = resolved
                    end
                end
            end
        end
        pcall(function()
            local batch = {}
            for _, entry in ipairs(S.LogoRefs) do
                if entry.label and entry.label.Parent then table.insert(batch, entry.label) end
            end
            if #batch > 0 then Svc.Content:PreloadAsync(batch) end
        end)
    end)

    -- ScreenGuis bootstrap (Sibling ZIndex)
    local GP = getGuiParent()
    for _, child in ipairs(GP:GetChildren()) do
        if child:IsA("ScreenGui") and child:FindFirstChild(tagName) then
            pcall(child.Destroy, child)
        end
    end

    local dispOrd = math.random(900000, 2100000000)
    local function mkScreenGui(name, order)
        local sg = Instance.new("ScreenGui")
        sg.Name = name
        sg.ResetOnSpawn = false
        sg.IgnoreGuiInset = true
        sg.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
        sg.DisplayOrder = order
        local tg = Instance.new("BoolValue")
        tg.Name = tagName
        tg.Parent = sg
        if Caps.Protect then pcall(protect_gui, sg) end
        if Caps.SynProt then pcall(syn.protect_gui, sg) end
        sg.Parent = GP
        return sg
    end

    local gui = mkScreenGui(rngName("G_"), dispOrd)
    local dropGui = mkScreenGui(rngName("D_"), dispOrd + 1)

    local function closeActiveDrop()
        if S.ActiveDrop then
            pcall(S.ActiveDrop.Destroy, S.ActiveDrop)
            S.ActiveDrop = nil
        end
    end

    local function mkDrag(handle, window)
        local drag, ds, sp = false, Vector3.zero, window.Position
        handle.InputBegan:Connect(function(i)
            if i.UserInputType ~= Enum.UserInputType.MouseButton1 then return end
            closeActiveDrop()
            drag = true; ds = i.Position; sp = window.Position
            i.Changed:Connect(function()
                if i.UserInputState == Enum.UserInputState.End then drag = false end
            end)
        end)
        conn(Svc.UIS.InputChanged:Connect(function(i)
            if not drag or i.UserInputType ~= Enum.UserInputType.MouseMovement then return end
            local d = i.Position - ds
            window.Position = UDim2.new(sp.X.Scale, sp.X.Offset + d.X, sp.Y.Scale, sp.Y.Offset + d.Y)
        end))
    end

    -- Toast Notifications
    local nh = UI.new("Frame", {
        Name = "NH",
        Size = UDim2.new(0, 270, 1, -24),
        Position = UDim2.new(1, -282, 0, 12),
        BackgroundTransparency = 1,
        ZIndex = 40,
        Parent = gui,
    })
    local nl = Instance.new("UIListLayout")
    nl.SortOrder = Enum.SortOrder.LayoutOrder
    nl.Padding = UDim.new(0, 8)
    nl.Parent = nh

    local Win = { Flags = S.Flags, Theme = T, Gui = gui }

    function Win:Notify(a1, a2, a3, a4)
        if S.Destroyed then return end
        local nTitle, nText, dur, col
        if type(a1) == "table" then
            nTitle = tostring(a1.Title or title)
            nText = tostring(a1.Text or a1.Message or "")
            dur = a1.Duration or 3
            col = a1.Color or T.Green
        else
            nTitle = tostring(a1 or title)
            nText = tostring(a2 or "")
            dur = a3 or 3
            col = a4 or T.Green
        end
        local holder = UI.new("Frame", { Size = UDim2.new(1, 0, 0, 46), BackgroundTransparency = 1, Parent = nh })
        local f = UI.new("Frame", {
            Size = UDim2.new(1, 0, 1, 0),
            BackgroundColor3 = T.Sidebar,
            Position = UDim2.new(1, 24, 0, 0),
            Parent = holder,
        })
        UI.corner(f, 8); UI.stroke(f, T.Border, 1)
        local bar = UI.new("Frame", {
            Size = UDim2.new(0, 2, 1, -14),
            Position = UDim2.new(0, 6, 0, 7),
            BackgroundColor3 = col,
            Parent = f,
        })
        UI.corner(bar, 1)
        UI.new("TextLabel", {
            Size = UDim2.new(1, -24, 0, 14),
            Position = UDim2.new(0, 16, 0, 7),
            Text = nTitle, TextColor3 = col, Font = T.FSemi, TextSize = 11,
            TextXAlignment = Enum.TextXAlignment.Left, Parent = f,
        })
        UI.new("TextLabel", {
            Size = UDim2.new(1, -24, 0, 16),
            Position = UDim2.new(0, 16, 0, 23),
            Text = nText, TextColor3 = T.Text, Font = T.F, TextSize = 11,
            TextXAlignment = Enum.TextXAlignment.Left, Parent = f,
        })
        Svc.Tween:Create(f, TweenInfo.new(0.28, Enum.EasingStyle.Exponential, Enum.EasingDirection.Out), {
            Position = UDim2.new(0, 0, 0, 0),
        }):Play()
        task.delay(dur, function()
            if not holder or not holder.Parent then return end
            local tw = Svc.Tween:Create(f, TweenInfo.new(0.22, Enum.EasingStyle.Quint, Enum.EasingDirection.In), {
                Position = UDim2.new(1, 24, 0, 0),
            })
            tw:Play()
            tw.Completed:Connect(function() pcall(holder.Destroy, holder) end)
        end)
    end

    local function copyDiscord()
        if Caps.Clipboard and pcall(setclipboard, discordUrl) then
            Win:Notify("Discord", "Copied invite to clipboard", 3, T.Green)
        else
            Win:Notify("Discord", discordUrl, 4, T.Green)
        end
    end

    -- Minimal Watermark HUD
    local wm = UI.new("Frame", {
        Name = "Watermark",
        Size = UDim2.new(0, 380, 0, 28),
        Position = UDim2.new(0, 14, 0, 14),
        BackgroundColor3 = T.Bg,
        Visible = false,
        ZIndex = 10,
        Parent = gui,
    })
    UI.corner(wm, 8); UI.stroke(wm, T.Border, 1)
    local wmLogo = UI.new("ImageLabel", { Size = UDim2.new(0, 16, 0, 16), Position = UDim2.new(0, 10, 0.5, -8), Parent = wm })
    bindAssetImage(wmLogo, logoId)
    local wmTx = UI.new("TextLabel", {
        Size = UDim2.new(1, -38, 1, 0),
        Position = UDim2.new(0, 32, 0, 0),
        TextColor3 = T.Text, Font = T.F, TextSize = 11,
        TextXAlignment = Enum.TextXAlignment.Left, Parent = wm,
    })

    -- Main Window
    local MAIN_POS = UDim2.new(0.5, -winW / 2, 0.5, -winH / 2)
    local main = UI.new("Frame", {
        Name = "Main",
        Size = UDim2.new(0, winW, 0, winH),
        Position = MAIN_POS,
        BackgroundColor3 = T.Bg,
        Visible = false,
        ClipsDescendants = true,
        ZIndex = 2,
        Parent = gui,
    })
    UI.corner(main, 12)
    UI.sideBorder(main, T, 5)
    local mainScale = UI.scale(main, 1)

    -- Left Sidebar
    local sidebar = UI.new("Frame", {
        Size = UDim2.new(0, 168, 1, 0),
        Position = UDim2.new(0, 0, 0, 0),
        BackgroundColor3 = T.Sidebar,
        Parent = main,
    })
    UI.new("Frame", { Size = UDim2.new(0, 1, 1, 0), Position = UDim2.new(1, -1, 0, 0), BackgroundColor3 = T.Border, Parent = sidebar })
    mkDrag(sidebar, main)

    local brandLogo = UI.new("ImageLabel", { Size = UDim2.new(0, 30, 0, 30), Position = UDim2.new(0, 16, 0, 16), Parent = sidebar })
    bindAssetImage(brandLogo, logoId)
    UI.corner(brandLogo, 6)
    UI.new("TextLabel", {
        Size = UDim2.new(1, -56, 0, 18), Position = UDim2.new(0, 54, 0, 15),
        Text = title, TextColor3 = T.White, Font = T.FBold, TextSize = 15,
        TextXAlignment = Enum.TextXAlignment.Left, Parent = sidebar,
    })
    UI.new("TextLabel", {
        Size = UDim2.new(1, -56, 0, 13), Position = UDim2.new(0, 54, 0, 33),
        Text = subtitle, TextColor3 = T.TextSub, Font = T.F, TextSize = 11,
        TextXAlignment = Enum.TextXAlignment.Left, Parent = sidebar,
    })

    -- Scrollable Tab List Container (prevents overlap even with 10+ tabs)
    local tabListFrame = Instance.new("ScrollingFrame")
    tabListFrame.Size = UDim2.new(1, 0, 1, -132)
    tabListFrame.Position = UDim2.new(0, 0, 0, 66)
    tabListFrame.BackgroundTransparency = 1
    tabListFrame.BorderSizePixel = 0
    tabListFrame.ScrollBarThickness = 0
    tabListFrame.AutomaticCanvasSize = Enum.AutomaticSize.Y
    tabListFrame.CanvasSize = UDim2.new(0, 0, 0, 0)
    tabListFrame.Parent = sidebar
    local tabListLayout = Instance.new("UIListLayout")
    tabListLayout.Padding = UDim.new(0, 6)
    tabListLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
    tabListLayout.SortOrder = Enum.SortOrder.LayoutOrder
    tabListLayout.Parent = tabListFrame
    local tabListPad = Instance.new("UIPadding")
    tabListPad.PaddingTop = UDim.new(0, 2)
    tabListPad.PaddingBottom = UDim.new(0, 2)
    tabListPad.Parent = tabListFrame

    -- Sidebar Bottom Status Pill
    local statusCard = UI.new("TextButton", {
        Size = UDim2.new(1, -24, 0, 46),
        Position = UDim2.new(0, 12, 1, -58),
        BackgroundColor3 = T.Card, BackgroundTransparency = 0, Text = "", Parent = sidebar,
    })
    UI.corner(statusCard, 8); UI.stroke(statusCard, T.Border, 1)
    local statusDot = UI.new("Frame", {
        Size = UDim2.new(0, 7, 0, 7),
        Position = UDim2.new(0, 12, 0.5, -3),
        BackgroundColor3 = T.Warn, Parent = statusCard,
    })
    UI.corner(statusDot, 4)
    UI.new("TextLabel", {
        Size = UDim2.new(1, -30, 0, 13), Position = UDim2.new(0, 26, 0, 8),
        Text = "Status:", TextColor3 = T.TextSub, Font = T.F, TextSize = 10,
        TextXAlignment = Enum.TextXAlignment.Left, Parent = statusCard,
    })
    local statusValueLbl = UI.new("TextLabel", {
        Size = UDim2.new(1, -30, 0, 15), Position = UDim2.new(0, 26, 0, 22),
        Text = "", TextColor3 = T.Warn, Font = T.FSemi, TextSize = 11,
        TextXAlignment = Enum.TextXAlignment.Left, Parent = statusCard,
    })

    -- Top Header Bar
    local topBar = UI.new("Frame", {
        Size = UDim2.new(1, -168, 0, 52),
        Position = UDim2.new(0, 168, 0, 0),
        BackgroundTransparency = 1, Parent = main,
    })
    mkDrag(topBar, main)
    UI.new("Frame", { Size = UDim2.new(1, -28, 0, 1), Position = UDim2.new(0, 14, 1, -1), BackgroundColor3 = T.Border, Parent = topBar })

    local pageTitleLbl = UI.new("TextLabel", {
        Size = UDim2.new(0, 240, 1, 0), Position = UDim2.new(0, 20, 0, 0),
        Text = "", TextColor3 = T.White, Font = T.FBold, TextSize = 15,
        TextXAlignment = Enum.TextXAlignment.Left, Parent = topBar,
    })

    local dcHeaderBtn = UI.new("TextButton", {
        Size = UDim2.new(0, 28, 0, 28), Position = UDim2.new(1, -104, 0.5, -14),
        BackgroundColor3 = T.Card, BackgroundTransparency = 0, Text = "", Parent = topBar,
    })
    UI.corner(dcHeaderBtn, 6); UI.stroke(dcHeaderBtn, T.Border, 1)
    local dcHeaderImg = UI.new("ImageLabel", { Size = UDim2.new(0, 18, 0, 18), Position = UDim2.new(0.5, -9, 0.5, -9), Parent = dcHeaderBtn })
    bindAssetImage(dcHeaderImg, discordId)
    UI.hoverProp(dcHeaderBtn, "BackgroundColor3", T.Card, T.Discord, 0.14)
    dcHeaderBtn.MouseButton1Click:Connect(function() doClick(); copyDiscord() end)

    local minBtn = UI.new("TextButton", {
        Size = UDim2.new(0, 28, 0, 28), Position = UDim2.new(1, -70, 0.5, -14),
        Text = "\226\128\148", TextColor3 = T.TextSub, Font = T.FBold, TextSize = 13, Parent = topBar,
    })
    local minimized = false
    UI.hoverProp(minBtn, "TextColor3", T.TextSub, T.White, 0.12)
    minBtn.MouseButton1Click:Connect(function()
        closeActiveDrop()
        minimized = not minimized
        Svc.Tween:Create(main, TweenInfo.new(0.28, Enum.EasingStyle.Exponential, Enum.EasingDirection.Out), {
            Size = minimized and UDim2.new(0, winW, 0, 52) or UDim2.new(0, winW, 0, winH),
        }):Play()
    end)

    local closeBtn = UI.new("TextButton", {
        Size = UDim2.new(0, 28, 0, 28), Position = UDim2.new(1, -38, 0.5, -14),
        Text = "\195\151", TextColor3 = T.TextSub, Font = T.FBold, TextSize = 18, Parent = topBar,
    })
    UI.hoverProp(closeBtn, "TextColor3", T.TextSub, T.Danger, 0.12)
    closeBtn.MouseButton1Click:Connect(function()
        closeActiveDrop()
        S.MenuOpen = false
        UI.popOut(main, mainScale, main.Position)
    end)

    local content = UI.new("Frame", {
        Size = UDim2.new(1, -196, 1, -66),
        Position = UDim2.new(0, 184, 0, 58),
        BackgroundTransparency = 1, ClipsDescendants = true, Parent = main,
    })

    -- Key Verification Engine
    local plainKeySet = {}
    local hashKeySet = {}
    if type(ksCfg.Keys) == "table" then
        for _, k in ipairs(ksCfg.Keys) do plainKeySet[trimStr(k)] = true end
    end
    if type(ksCfg.KeyHashes) == "table" then
        for k, v in pairs(ksCfg.KeyHashes) do
            if type(k) == "number" and type(v) == "string" then
                hashKeySet[v] = true
            elseif type(k) == "string" and v then
                hashKeySet[k] = true
            end
        end
    end

    local ksSaveFile = ksCfg.SaveKey and tostring(ksCfg.SaveFile or (title:gsub("%W+", "_") .. "_key.txt")) or nil

    local function verifyKeyInput(rawInput)
        local clean = trimStr(rawInput)
        if clean == "" then return false end
        if type(ksCfg.VerifyCallback) == "function" then
            local ok, res = pcall(ksCfg.VerifyCallback, clean)
            if ok and res == true then return true end
        end
        if plainKeySet[clean] then return true end
        if next(hashKeySet) ~= nil and hashKeySet[VenanceUI:HashKey(clean, ksCfg.SaltA, ksCfg.SaltB)] then
            return true
        end
        local remoteUrl = tostring(ksCfg.RemoteKeyUrl or "")
        if remoteUrl ~= "" then
            local ok, body = pcall(function() return game:HttpGet(remoteUrl) end)
            if ok and type(body) == "string" then
                for line in body:gmatch("[^\r\n]+") do
                    local tLine = trimStr(line)
                    if tLine ~= "" and tLine == clean then return true end
                end
            end
        end
        return false
    end

    -- Key System Modal
    local keyWinH = ksFreeMode and 276 or 246
    local KEY_POS = UDim2.new(0.5, -180, 0.5, -keyWinH / 2)
    local keyWin = UI.new("Frame", {
        Name = "KeySystem",
        Size = UDim2.new(0, 360, 0, keyWinH),
        Position = KEY_POS,
        BackgroundColor3 = T.Bg, Visible = false, ZIndex = 15, Parent = gui,
    })
    UI.corner(keyWin, 12)
    UI.sideBorder(keyWin, T, 5)
    local keyScale = UI.scale(keyWin, 1)
    mkDrag(keyWin, keyWin)

    local keyCloseBtn = UI.new("TextButton", {
        Size = UDim2.new(0, 28, 0, 28), Position = UDim2.new(1, -36, 0, 10),
        Text = "\195\151", TextColor3 = T.TextSub, Font = T.FBold, TextSize = 18, Parent = keyWin,
    })
    UI.hoverProp(keyCloseBtn, "TextColor3", T.TextSub, T.White, 0.12)

    local keyLogo = UI.new("ImageLabel", { Size = UDim2.new(0, 34, 0, 34), Position = UDim2.new(0.5, -82, 0, 22), Parent = keyWin })
    bindAssetImage(keyLogo, logoId)
    UI.corner(keyLogo, 6)
    UI.new("TextLabel", {
        Size = UDim2.new(0, 150, 0, 30), Position = UDim2.new(0.5, -40, 0, 24),
        Text = tostring(ksCfg.Title or "Key System"), TextColor3 = T.White, Font = T.FBold, TextSize = 19,
        TextXAlignment = Enum.TextXAlignment.Left, Parent = keyWin,
    })
    local keySubLbl = UI.new("TextLabel", {
        Size = UDim2.new(1, -48, 0, 16), Position = UDim2.new(0, 24, 0, 66),
        Text = tostring(ksCfg.Subtitle or "Enter your key to unlock all features."),
        TextColor3 = T.TextSub, Font = T.F, TextSize = 11, TextXAlignment = Enum.TextXAlignment.Center, Parent = keyWin,
    })

    local keyBoxWrap = UI.new("Frame", {
        Size = UDim2.new(1, -48, 0, 38), Position = UDim2.new(0, 24, 0, 96),
        BackgroundColor3 = T.Card, Parent = keyWin,
    })
    UI.corner(keyBoxWrap, 8)
    local keyBoxStroke = UI.stroke(keyBoxWrap, T.Border, 1)
    UI.new("TextLabel", {
        Size = UDim2.new(0, 34, 1, 0), Position = UDim2.new(0, 10, 0, 0),
        Text = "KEY", TextColor3 = T.TextDim, Font = T.FBold, TextSize = 10,
        TextXAlignment = Enum.TextXAlignment.Center, Parent = keyBoxWrap,
    })
    UI.new("Frame", { Size = UDim2.new(0, 1, 0, 18), Position = UDim2.new(0, 48, 0.5, -9), BackgroundColor3 = T.Border, Parent = keyBoxWrap })

    local keyTB = Instance.new("TextBox")
    keyTB.Size = UDim2.new(1, -64, 1, 0)
    keyTB.Position = UDim2.new(0, 56, 0, 0)
    keyTB.BackgroundTransparency = 1
    keyTB.Font = T.F
    keyTB.TextSize = 12
    keyTB.TextColor3 = T.White
    keyTB.PlaceholderColor3 = T.TextDim
    keyTB.PlaceholderText = tostring(ksCfg.Placeholder or "Enter license key...")
    keyTB.Text = ""
    keyTB.ClearTextOnFocus = false
    keyTB.TextXAlignment = Enum.TextXAlignment.Left
    keyTB.Parent = keyBoxWrap
    keyTB.Focused:Connect(function() S.BindCapture = true; keyBoxStroke.Color = T.Green end)
    keyTB.FocusLost:Connect(function() S.BindCapture = false; keyBoxStroke.Color = T.Border end)

    local verifyBtn = UI.new("TextButton", {
        Size = UDim2.new(1, -48, 0, 36), Position = UDim2.new(0, 24, 0, 146),
        BackgroundColor3 = T.White, BackgroundTransparency = 0,
        Text = "Verify", TextColor3 = T.Bg, Font = T.FBold, TextSize = 13, Parent = keyWin,
    })
    UI.corner(verifyBtn, 8); UI.sideGrad(verifyBtn, T, 0, false)

    local freeBtn = nil
    if ksFreeMode then
        freeBtn = UI.new("TextButton", {
            Size = UDim2.new(1, -48, 0, 26), Position = UDim2.new(0, 24, 0, 190),
            BackgroundTransparency = 1,
            Text = tostring(ksCfg.FreeButtonText or "Continue Free"),
            TextColor3 = T.TextSub, Font = T.F, TextSize = 11, Parent = keyWin,
        })
        UI.hoverProp(freeBtn, "TextColor3", T.TextSub, T.White, 0.12)
    end

    local dcKeyRow = UI.new("TextButton", {
        Size = UDim2.new(1, -48, 0, 28), Position = UDim2.new(0, 24, 1, -38),
        BackgroundTransparency = 1, Text = "", Parent = keyWin,
    })
    local dcKeyImg = UI.new("ImageLabel", { Size = UDim2.new(0, 18, 0, 18), Position = UDim2.new(0, 24, 0.5, -9), Parent = dcKeyRow })
    bindAssetImage(dcKeyImg, discordId)
    UI.new("TextLabel", {
        Size = UDim2.new(1, -54, 1, 0), Position = UDim2.new(0, 48, 0, 0),
        Text = tostring(ksCfg.DiscordPrompt or "Don't have a key? Get one from our Discord"),
        TextColor3 = T.TextSub, Font = T.F, TextSize = 11,
        TextXAlignment = Enum.TextXAlignment.Left, Parent = dcKeyRow,
    })
    dcKeyRow.MouseButton1Click:Connect(function() doClick(); copyDiscord() end)

    local unlockedStatusTxt = tostring(ksCfg.UnlockedStatusText or "Unlocked")
    local freeStatusTxt = tostring(ksCfg.FreeStatusText or "Free Mode")
    local customStatusTxt, customStatusCol = nil, nil

    local function refreshLockState()
        if S.Unlocked then
            statusDot.BackgroundColor3 = customStatusCol or T.Green
            statusValueLbl.Text = customStatusTxt or (ksEnabled and unlockedStatusTxt or "Active")
            statusValueLbl.TextColor3 = customStatusCol or T.Green
            for _, lb in pairs(S.TabLockTags) do lb.Visible = false end
            for _, ov in pairs(S.LockBanners) do ov.Visible = false end
        else
            statusDot.BackgroundColor3 = customStatusCol or T.Warn
            statusValueLbl.Text = customStatusTxt or freeStatusTxt
            statusValueLbl.TextColor3 = customStatusCol or T.Warn
            for _, lb in pairs(S.TabLockTags) do lb.Visible = true end
            for _, ov in pairs(S.LockBanners) do ov.Visible = true end
        end
    end
    refreshLockState()

    local function openMainUI()
        refreshLockState()
        local function showMain()
            S.MenuOpen = true
            wm.Visible = S.Watermark
            UI.popIn(main, mainScale, MAIN_POS)
        end
        if keyWin.Visible then
            UI.popOut(keyWin, keyScale, KEY_POS, showMain)
        else
            showMain()
        end
    end

    function Win:ShowKeySystem()
        if not ksEnabled then return end
        S.MenuOpen = false
        if main.Visible then
            UI.popOut(main, mainScale, main.Position, function()
                UI.popIn(keyWin, keyScale, KEY_POS)
            end)
        else
            UI.popIn(keyWin, keyScale, KEY_POS)
        end
    end

    function Win:Unlock()
        S.Unlocked = true
        refreshLockState()
        if type(ksCfg.OnUnlock) == "function" then pcall(ksCfg.OnUnlock) end
    end

    function Win:IsUnlocked()
        return S.Unlocked
    end

    function Win:SetStatus(text, col)
        customStatusTxt = text
        customStatusCol = col
        refreshLockState()
    end

    local function runVerify()
        doClick()
        verifyBtn.Text = "Verifying..."
        local ok = verifyKeyInput(keyTB.Text)
        if ok then
            if ksSaveFile and Caps.IsFile then
                pcall(writefile, ksSaveFile, trimStr(keyTB.Text))
            end
            S.Unlocked = true
            verifyBtn.Text = "Verified"
            keySubLbl.Text = "Access granted."
            keySubLbl.TextColor3 = T.Green
            keyBoxStroke.Color = T.Green
            if type(ksCfg.OnUnlock) == "function" then pcall(ksCfg.OnUnlock) end
            task.wait(0.25)
            openMainUI()
            Win:Notify(title, "All features unlocked.", 3, T.Green)
        else
            verifyBtn.Text = "Verify"
            keySubLbl.Text = "Invalid key. Check our Discord for a key."
            keySubLbl.TextColor3 = T.Danger
            keyBoxStroke.Color = T.Danger
            UI.shake(keyWin, KEY_POS)
        end
    end

    verifyBtn.MouseButton1Click:Connect(runVerify)
    keyTB.FocusLost:Connect(function(enterPressed)
        if enterPressed then runVerify() end
    end)

    if freeBtn then
        freeBtn.MouseButton1Click:Connect(function()
            doClick()
            S.Unlocked = false
            if type(ksCfg.OnFreeContinue) == "function" then pcall(ksCfg.OnFreeContinue) end
            openMainUI()
            Win:Notify(title, freeStatusTxt .. " active.", 3, T.Warn)
        end)
    end

    keyCloseBtn.MouseButton1Click:Connect(function()
        doClick()
        if ksFreeMode or S.Unlocked then
            openMainUI()
        else
            UI.popOut(keyWin, keyScale, KEY_POS)
            Win:Notify(title, "Press " .. S.MenuKeyStr .. " to open Key System.", 3, T.Warn)
        end
    end)

    statusCard.MouseButton1Click:Connect(function()
        doClick()
        if ksEnabled and not S.Unlocked then Win:ShowKeySystem() end
    end)

    -- Tab Switching & Layout Ordering
    local function nextOrder(tabName)
        S.LayoutOrders[tabName] = (S.LayoutOrders[tabName] or 0) + 1
        return S.LayoutOrders[tabName]
    end

    function Win:SelectTab(name)
        if not S.Pages[name] or S.ActiveTab == name then return end
        if S.ActiveTab ~= nil then doClick() end
        closeActiveDrop()
        S.ActiveTab = name
        for _, td in ipairs(S.TabOrder) do
            if td.name == name then pageTitleLbl.Text = td.title break end
        end
        for tName, b in pairs(S.TabBtns) do
            local sel = (tName == name)
            Svc.Tween:Create(b, TweenInfo.new(0.18, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), {
                BackgroundTransparency = sel and 0 or 1,
                TextColor3 = sel and T.White or T.TextSub,
            }):Play()
            local st = b:FindFirstChildOfClass("UIStroke")
            if st then Svc.Tween:Create(st, TweenInfo.new(0.18), { Transparency = sel and 0 or 1 }):Play() end
            if S.TabBars[tName] then
                Svc.Tween:Create(S.TabBars[tName], TweenInfo.new(0.18), { BackgroundTransparency = sel and 0 or 1 }):Play()
            end
        end
        for pName, pFrame in pairs(S.Pages) do
            if pName == name then
                pFrame.Position = UDim2.new(0, 12, 0, 0)
                pFrame.Visible = true
                Svc.Tween:Create(pFrame, TweenInfo.new(0.22, Enum.EasingStyle.Exponential, Enum.EasingDirection.Out), {
                    Position = UDim2.new(0, 0, 0, 0),
                }):Play()
            else
                pFrame.Visible = false
            end
        end
    end

    local function attachTabMethods(Tab, tabName)
        function Tab:AddLockedBanner(customMsg)
            if not ksEnabled then return nil end
            local banner = UI.new("Frame", {
                Size = UDim2.new(1, -6, 0, 56), BackgroundColor3 = T.Card,
                LayoutOrder = nextOrder(tabName), Parent = S.Pages[tabName],
            })
            UI.corner(banner, 8); UI.stroke(banner, T.Warn, 1, 0.35)
            UI.new("TextLabel", {
                Size = UDim2.new(1, -124, 0, 16), Position = UDim2.new(0, 14, 0, 10),
                Text = "Key Required", TextColor3 = T.Warn, Font = T.FBold, TextSize = 12,
                TextXAlignment = Enum.TextXAlignment.Left, Parent = banner,
            })
            UI.new("TextLabel", {
                Size = UDim2.new(1, -124, 0, 15), Position = UDim2.new(0, 14, 0, 29),
                Text = tostring(customMsg or ("Verify a key from Discord to use " .. tabName .. ".")),
                TextColor3 = T.TextSub, Font = T.F, TextSize = 11,
                TextXAlignment = Enum.TextXAlignment.Left, Parent = banner,
            })
            local unlBtn = UI.new("TextButton", {
                Size = UDim2.new(0, 96, 0, 28), Position = UDim2.new(1, -108, 0.5, -14),
                BackgroundColor3 = T.White, BackgroundTransparency = 0,
                Text = "Enter Key", TextColor3 = T.Bg, Font = T.FBold, TextSize = 11, Parent = banner,
            })
            UI.corner(unlBtn, 6); UI.sideGrad(unlBtn, T, 0, false)
            unlBtn.MouseButton1Click:Connect(function() doClick(); Win:ShowKeySystem() end)
            banner.Visible = not S.Unlocked
            S.LockBanners[tabName] = banner
            return banner
        end

        function Tab:AddSection(text)
            local row = UI.new("Frame", { Size = UDim2.new(1, -6, 0, 20), BackgroundTransparency = 1, LayoutOrder = nextOrder(tabName), Parent = S.Pages[tabName] })
            UI.new("TextLabel", {
                Size = UDim2.new(1, 0, 1, 0), Position = UDim2.new(0, 2, 0, 0),
                Text = tostring(text or ""):upper(), TextColor3 = T.TextSub, Font = T.FBold, TextSize = 10,
                TextXAlignment = Enum.TextXAlignment.Left, Parent = row,
            })
            return row
        end

        function Tab:AddLabel(a1, a2)
            local lText, lCol
            if type(a1) == "table" then lText = tostring(a1.Text or ""); lCol = a1.Color
            else lText = tostring(a1 or ""); lCol = a2 end
            local lbl = UI.new("TextLabel", {
                Size = UDim2.new(1, -6, 0, 18), Text = "  " .. lText,
                TextColor3 = lCol or T.TextSub, Font = T.F, TextSize = 11,
                TextXAlignment = Enum.TextXAlignment.Left,
                LayoutOrder = nextOrder(tabName), Parent = S.Pages[tabName],
            })
            return {
                Instance = lbl,
                SetText = function(_, newTxt, newCol)
                    lbl.Text = "  " .. tostring(newTxt or "")
                    if newCol then lbl.TextColor3 = newCol end
                end,
            }
        end

        function Tab:AddToggle(a1, a2, a3, a4)
            local c = type(a1) == "table" and a1 or { Name = a1, Default = a2, Callback = a3, RequiresKey = a4 }
            local state = (c.Default == true)
            local reqKey = (c.RequiresKey == true) and ksEnabled
            local flag = c.Flag
            local cb = c.Callback
            if flag then S.Flags[flag] = state end

            local row = UI.new("Frame", {
                Size = UDim2.new(1, -6, 0, 36), BackgroundColor3 = T.Card,
                LayoutOrder = nextOrder(tabName), Parent = S.Pages[tabName],
            })
            UI.corner(row, 8); UI.stroke(row, T.Border, 1)
            UI.new("TextLabel", {
                Size = UDim2.new(1, -66, 1, 0), Position = UDim2.new(0, 14, 0, 0),
                Text = tostring(c.Name or c.Text or "Toggle"), TextColor3 = T.Text, Font = T.F, TextSize = 12,
                TextXAlignment = Enum.TextXAlignment.Left, Parent = row,
            })
            local btn = UI.new("TextButton", {
                Size = UDim2.new(0, 36, 0, 18), Position = UDim2.new(1, -48, 0.5, -9),
                BackgroundColor3 = state and T.Green or T.Input, BackgroundTransparency = 0, Parent = row,
            })
            UI.corner(btn, 9); UI.stroke(btn, T.Border, 1)
            local knob = UI.new("Frame", {
                Size = UDim2.new(0, 12, 0, 12),
                Position = state and UDim2.new(1, -15, 0.5, -6) or UDim2.new(0, 3, 0.5, -6),
                BackgroundColor3 = T.White, Parent = btn,
            })
            UI.corner(knob, 6)

            local function setVal(v)
                if reqKey and not S.Unlocked and v then
                    Win:Notify("Locked", "Verify a key to unlock this feature.", 2.5, T.Warn)
                    return
                end
                state = (v == true)
                if flag then S.Flags[flag] = state end
                Svc.Tween:Create(btn, TweenInfo.new(0.18, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), {
                    BackgroundColor3 = state and T.Green or T.Input,
                }):Play()
                Svc.Tween:Create(knob, TweenInfo.new(0.18, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), {
                    Position = state and UDim2.new(1, -15, 0.5, -6) or UDim2.new(0, 3, 0.5, -6),
                }):Play()
                if cb then cb(state) end
            end
            btn.MouseButton1Click:Connect(function() doClick(); setVal(not state) end)
            return { Set = function(_, v) setVal(v) end, Get = function() return state end }
        end

        function Tab:AddSlider(a1, a2, a3, a4, a5)
            local c = type(a1) == "table" and a1 or { Name = a1, Min = a2, Max = a3, Default = a4, Callback = a5 }
            local minV = tonumber(c.Min) or 0
            local maxV = tonumber(c.Max) or 100
            local step = tonumber(c.Step) or 1
            local suffix = tostring(c.Suffix or "")
            local val = tonumber(c.Default) or minV
            local flag = c.Flag
            local cb = c.Callback
            if flag then S.Flags[flag] = val end

            local row = UI.new("Frame", {
                Size = UDim2.new(1, -6, 0, 44), BackgroundColor3 = T.Card,
                LayoutOrder = nextOrder(tabName), Parent = S.Pages[tabName],
            })
            UI.corner(row, 8); UI.stroke(row, T.Border, 1)
            UI.new("TextLabel", {
                Size = UDim2.new(1, -74, 0, 18), Position = UDim2.new(0, 14, 0, 4),
                Text = tostring(c.Name or c.Text or "Slider"), TextColor3 = T.Text, Font = T.F, TextSize = 12,
                TextXAlignment = Enum.TextXAlignment.Left, Parent = row,
            })
            local vLbl = UI.new("TextLabel", {
                Size = UDim2.new(0, 60, 0, 18), Position = UDim2.new(1, -72, 0, 4),
                Text = tostring(val) .. suffix, TextColor3 = T.Green, Font = T.FSemi, TextSize = 11,
                TextXAlignment = Enum.TextXAlignment.Right, Parent = row,
            })
            local track = UI.new("Frame", {
                Size = UDim2.new(1, -28, 0, 4), Position = UDim2.new(0, 14, 0, 30),
                BackgroundColor3 = T.Input, Parent = row,
            })
            UI.corner(track, 2)
            local initPct = math.clamp((val - minV) / math.max(maxV - minV, 1e-6), 0, 1)
            local fill = UI.new("Frame", { Size = UDim2.new(initPct, 0, 1, 0), BackgroundColor3 = T.White, Parent = track })
            UI.corner(fill, 2); UI.sideGrad(fill, T, 0, false)
            local thumb = UI.new("Frame", {
                Size = UDim2.new(0, 10, 0, 10), Position = UDim2.new(initPct, -5, 0.5, -5),
                BackgroundColor3 = T.White, ZIndex = 5, Parent = track,
            })
            UI.corner(thumb, 5); UI.stroke(thumb, T.Green, 1)
            local hit = UI.new("TextButton", { Size = UDim2.new(1, 0, 1, 0), Parent = row })
            local dragging = false

            local function applyVal(v, pct)
                val = math.clamp(roundStep(v, step), minV, maxV)
                local p = pct or math.clamp((val - minV) / math.max(maxV - minV, 1e-6), 0, 1)
                fill.Size = UDim2.new(p, 0, 1, 0)
                thumb.Position = UDim2.new(p, -5, 0.5, -5)
                vLbl.Text = tostring(val) .. suffix
                if flag then S.Flags[flag] = val end
                if cb then cb(val) end
            end

            local function updX(x)
                local pct = math.clamp((x - track.AbsolutePosition.X) / math.max(track.AbsoluteSize.X, 1), 0, 1)
                applyVal(minV + (maxV - minV) * pct, pct)
            end

            hit.InputBegan:Connect(function(i)
                if i.UserInputType == Enum.UserInputType.MouseButton1 then dragging = true; updX(i.Position.X) end
            end)
            conn(Svc.UIS.InputChanged:Connect(function(i)
                if dragging and i.UserInputType == Enum.UserInputType.MouseMovement then updX(i.Position.X) end
            end))
            conn(Svc.UIS.InputEnded:Connect(function(i)
                if i.UserInputType == Enum.UserInputType.MouseButton1 then dragging = false end
            end))
            return { Set = function(_, v) applyVal(v) end, Get = function() return val end }
        end

        function Tab:AddDropdown(a1, a2, a3, a4)
            local c = type(a1) == "table" and a1 or { Name = a1, Options = a2, Default = a3, Callback = a4 }
            local dName = tostring(c.Name or c.Text or "Dropdown")
            local optsList = c.Options or {}
            local sel = c.Default or optsList[1] or ""
            local flag = c.Flag
            local cb = c.Callback
            if flag then S.Flags[flag] = sel end

            local row = UI.new("Frame", {
                Size = UDim2.new(1, -6, 0, 36), BackgroundColor3 = T.Card,
                LayoutOrder = nextOrder(tabName), Parent = S.Pages[tabName],
            })
            UI.corner(row, 8); UI.stroke(row, T.Border, 1)
            UI.new("TextLabel", {
                Size = UDim2.new(0.5, -10, 1, 0), Position = UDim2.new(0, 14, 0, 0),
                Text = dName, TextColor3 = T.Text, Font = T.F, TextSize = 12,
                TextXAlignment = Enum.TextXAlignment.Left, Parent = row,
            })
            local ddBtn = UI.new("TextButton", {
                Size = UDim2.new(0.44, -12, 0, 24), Position = UDim2.new(0.56, 0, 0.5, -12),
                BackgroundColor3 = T.Input, BackgroundTransparency = 0,
                Text = tostring(sel) .. "  \226\150\190", TextColor3 = T.Text, Font = T.FSemi, TextSize = 11, Parent = row,
            })
            UI.corner(ddBtn, 6); UI.stroke(ddBtn, T.Border, 1)

            local function setOpt(opt)
                sel = opt
                ddBtn.Text = tostring(opt) .. "  \226\150\190"
                if flag then S.Flags[flag] = sel end
                if cb then cb(sel) end
            end

            ddBtn.MouseButton1Click:Connect(function()
                doClick()
                local wasSame = (S.ActiveDrop ~= nil and S.ActiveDrop.Name == ("DD_" .. dName))
                closeActiveDrop()
                if wasSame or #optsList == 0 then return end

                local pos = ddBtn.AbsolutePosition
                local sz = ddBtn.AbsoluteSize
                local visibleRows = math.min(#optsList, 6)
                local h = visibleRows * 26 + 4
                local holder = UI.new("Frame", {
                    Name = "DD_" .. dName,
                    Size = UDim2.new(0, sz.X, 0, h),
                    Position = UDim2.new(0, pos.X, 0, pos.Y + sz.Y + 4),
                    BackgroundColor3 = T.Sidebar, ZIndex = 10, ClipsDescendants = true, Parent = dropGui,
                })
                UI.corner(holder, 6); UI.stroke(holder, T.Border, 1)
                local scroll = Instance.new("ScrollingFrame")
                scroll.Size = UDim2.new(1, 0, 1, 0)
                scroll.BackgroundTransparency = 1
                scroll.BorderSizePixel = 0
                scroll.ScrollBarThickness = (#optsList > 6) and 2 or 0
                scroll.ScrollBarImageColor3 = T.Border
                scroll.AutomaticCanvasSize = Enum.AutomaticSize.Y
                scroll.CanvasSize = UDim2.new(0, 0, 0, 0)
                scroll.ZIndex = 10
                scroll.Parent = holder
                local lay = Instance.new("UIListLayout"); lay.Padding = UDim.new(0, 2); lay.Parent = scroll
                S.ActiveDrop = holder

                for idx, opt in ipairs(optsList) do
                    local ob = UI.new("TextButton", {
                        Size = UDim2.new(1, 0, 0, 24), Text = tostring(opt), Font = T.F, TextSize = 11,
                        LayoutOrder = idx, BackgroundColor3 = T.Card, BackgroundTransparency = 1,
                        TextColor3 = (opt == sel) and T.Green or T.Text, ZIndex = 10, Parent = scroll,
                    })
                    UI.hoverProp(ob, "BackgroundTransparency", 1, 0, 0.08)
                    ob.MouseButton1Click:Connect(function()
                        doClick()
                        closeActiveDrop()
                        setOpt(opt)
                    end)
                end
            end)

            return {
                Set = function(_, v) setOpt(v) end,
                Get = function() return sel end,
                Refresh = function(_, newOpts, newDef)
                    optsList = newOpts or {}
                    setOpt(newDef or optsList[1] or "")
                end,
            }
        end

        function Tab:AddButton(a1, a2, a3)
            local c = type(a1) == "table" and a1 or { Name = a1, Callback = a2, Color = a3 }
            local col = c.Color
            local reqKey = (c.RequiresKey == true) and ksEnabled
            local cb = c.Callback
            local btn = UI.new("TextButton", {
                Size = UDim2.new(1, -6, 0, 34), BackgroundColor3 = col or T.Card, BackgroundTransparency = 0,
                Text = tostring(c.Name or c.Text or "Button"), TextColor3 = T.White, Font = T.FSemi, TextSize = 12,
                LayoutOrder = nextOrder(tabName), Parent = S.Pages[tabName],
            })
            UI.corner(btn, 8); UI.stroke(btn, col or T.Border, 1)
            UI.hoverProp(btn, "BackgroundColor3", col or T.Card, col or T.CardHover, 0.12)
            btn.MouseButton1Click:Connect(function()
                doClick()
                if reqKey and not S.Unlocked then
                    Win:Notify("Locked", "Verify a key to use this button.", 2.5, T.Warn)
                    return
                end
                if cb then cb() end
            end)
            return btn
        end

        function Tab:AddTextbox(a1, a2, a3)
            local c = type(a1) == "table" and a1 or { Name = a1, Placeholder = a2, Callback = a3 }
            local flag = c.Flag
            local cb = c.Callback
            local defText = tostring(c.Default or "")
            if flag then S.Flags[flag] = defText end

            local row = UI.new("Frame", {
                Size = UDim2.new(1, -6, 0, 36), BackgroundColor3 = T.Card,
                LayoutOrder = nextOrder(tabName), Parent = S.Pages[tabName],
            })
            UI.corner(row, 8); UI.stroke(row, T.Border, 1)
            UI.new("TextLabel", {
                Size = UDim2.new(0.46, -10, 1, 0), Position = UDim2.new(0, 14, 0, 0),
                Text = tostring(c.Name or "Input"), TextColor3 = T.Text, Font = T.F, TextSize = 12,
                TextXAlignment = Enum.TextXAlignment.Left, Parent = row,
            })
            local boxWrap = UI.new("Frame", {
                Size = UDim2.new(0.50, -12, 0, 24), Position = UDim2.new(0.50, 0, 0.5, -12),
                BackgroundColor3 = T.Input, Parent = row,
            })
            UI.corner(boxWrap, 6)
            local bs = UI.stroke(boxWrap, T.Border, 1)
            local tb = Instance.new("TextBox")
            tb.Size = UDim2.new(1, -12, 1, 0)
            tb.Position = UDim2.new(0, 6, 0, 0)
            tb.BackgroundTransparency = 1
            tb.Font = T.F
            tb.TextSize = 11
            tb.TextColor3 = T.White
            tb.PlaceholderColor3 = T.TextDim
            tb.PlaceholderText = tostring(c.Placeholder or "Enter text...")
            tb.Text = defText
            tb.ClearTextOnFocus = (c.ClearOnFocus == true)
            tb.TextXAlignment = Enum.TextXAlignment.Left
            tb.Parent = boxWrap
            tb.Focused:Connect(function() S.BindCapture = true; bs.Color = T.Green end)
            tb.FocusLost:Connect(function(enterPressed)
                S.BindCapture = false; bs.Color = T.Border
                if flag then S.Flags[flag] = tb.Text end
                if cb then cb(tb.Text, enterPressed) end
            end)
            return {
                Set = function(_, txt) tb.Text = tostring(txt or ""); if flag then S.Flags[flag] = tb.Text end end,
                Get = function() return tb.Text end,
            }
        end

        function Tab:AddColorPicker(a1, a2, a3)
            local c = type(a1) == "table" and a1 or { Name = a1, Default = a2, Callback = a3 }
            local defCol = c.Default or T.Green
            local flag = c.Flag
            local cb = c.Callback
            if flag then S.Flags[flag] = defCol end

            local R, G, B = math.floor(defCol.R * 255), math.floor(defCol.G * 255), math.floor(defCol.B * 255)
            local row = UI.new("Frame", {
                Size = UDim2.new(1, -6, 0, 36), BackgroundColor3 = T.Card,
                LayoutOrder = nextOrder(tabName), Parent = S.Pages[tabName],
            })
            UI.corner(row, 8); UI.stroke(row, T.Border, 1)
            UI.new("TextLabel", {
                Size = UDim2.new(1, -56, 1, 0), Position = UDim2.new(0, 14, 0, 0),
                Text = tostring(c.Name or "Color"), TextColor3 = T.Text, Font = T.F, TextSize = 12,
                TextXAlignment = Enum.TextXAlignment.Left, Parent = row,
            })
            local prev = UI.new("Frame", {
                Size = UDim2.new(0, 26, 0, 14), Position = UDim2.new(1, -40, 0.5, -7),
                BackgroundColor3 = defCol, Parent = row,
            })
            UI.corner(prev, 4); UI.stroke(prev, T.Border, 1)
            local exp = UI.new("Frame", {
                Size = UDim2.new(1, -6, 0, 0), BackgroundColor3 = T.Sidebar,
                ClipsDescendants = true, LayoutOrder = nextOrder(tabName), Parent = S.Pages[tabName],
            })
            UI.corner(exp, 6)
            local open = false
            local function updCol()
                local colOut = Color3.fromRGB(R, G, B)
                prev.BackgroundColor3 = colOut
                if flag then S.Flags[flag] = colOut end
                if cb then cb(colOut) end
            end
            local function mkMini(yPos, lbl, init, cback)
                local sW = UI.new("Frame", { Size = UDim2.new(1, -20, 0, 14), Position = UDim2.new(0, 10, 0, yPos), BackgroundTransparency = 1, Parent = exp })
                UI.new("TextLabel", { Size = UDim2.new(0, 14, 1, 0), Text = lbl, TextColor3 = T.TextDim, Font = T.F, TextSize = 10, Parent = sW })
                local cTrack = UI.new("Frame", { Size = UDim2.new(1, -22, 0, 4), Position = UDim2.new(0, 18, 0.5, -2), BackgroundColor3 = T.Input, Parent = sW })
                UI.corner(cTrack, 2)
                local cFill = UI.new("Frame", { Size = UDim2.new(init / 255, 0, 1, 0), BackgroundColor3 = T.Green, Parent = cTrack })
                UI.corner(cFill, 2)
                local sliding = false
                cTrack.InputBegan:Connect(function(i) if i.UserInputType == Enum.UserInputType.MouseButton1 then sliding = true end end)
                conn(Svc.UIS.InputEnded:Connect(function(i) if i.UserInputType == Enum.UserInputType.MouseButton1 then sliding = false end end))
                conn(Svc.UIS.InputChanged:Connect(function(i)
                    if sliding and i.UserInputType == Enum.UserInputType.MouseMovement then
                        local pct = math.clamp((i.Position.X - cTrack.AbsolutePosition.X) / math.max(cTrack.AbsoluteSize.X, 1), 0, 1)
                        cFill.Size = UDim2.new(pct, 0, 1, 0)
                        cback(math.floor(pct * 255))
                    end
                end))
                return cFill
            end
            local fR = mkMini(6,  "R", R, function(v) R = v; updCol() end)
            local fG = mkMini(22, "G", G, function(v) G = v; updCol() end)
            local fB = mkMini(38, "B", B, function(v) B = v; updCol() end)
            local hit = UI.new("TextButton", { Size = UDim2.new(1, 0, 1, 0), Parent = row })
            hit.MouseButton1Click:Connect(function()
                doClick(); open = not open
                Svc.Tween:Create(exp, TweenInfo.new(0.22, Enum.EasingStyle.Exponential, Enum.EasingDirection.Out), {
                    Size = open and UDim2.new(1, -6, 0, 58) or UDim2.new(1, -6, 0, 0),
                }):Play()
            end)
            return {
                Set = function(_, newCol)
                    R = math.floor(newCol.R * 255); G = math.floor(newCol.G * 255); B = math.floor(newCol.B * 255)
                    fR.Size = UDim2.new(R / 255, 0, 1, 0)
                    fG.Size = UDim2.new(G / 255, 0, 1, 0)
                    fB.Size = UDim2.new(B / 255, 0, 1, 0)
                    updCol()
                end,
                Get = function() return Color3.fromRGB(R, G, B) end,
            }
        end

        function Tab:AddKeybind(a1, a2, a3, a4)
            local c = type(a1) == "table" and a1 or { Name = a1, Default = a2, IsMouse = a3, Callback = a4 }
            local ck = c.Default or Enum.KeyCode.E
            local cu = (c.IsMouse == true)
            local flag = c.Flag
            local cb = c.Callback
            if flag then S.Flags[flag] = ck end

            local lst = false
            local cap = nil
            local row = UI.new("Frame", {
                Size = UDim2.new(1, -6, 0, 36), BackgroundColor3 = T.Card,
                LayoutOrder = nextOrder(tabName), Parent = S.Pages[tabName],
            })
            UI.corner(row, 8); UI.stroke(row, T.Border, 1)
            UI.new("TextLabel", {
                Size = UDim2.new(0.58, -10, 1, 0), Position = UDim2.new(0, 14, 0, 0),
                Text = tostring(c.Name or "Keybind"), TextColor3 = T.Text, Font = T.F, TextSize = 12,
                TextXAlignment = Enum.TextXAlignment.Left, Parent = row,
            })
            local kbBtn = UI.new("TextButton", {
                Size = UDim2.new(0.36, -8, 0, 24), Position = UDim2.new(0.64, 0, 0.5, -12),
                BackgroundColor3 = T.Input, BackgroundTransparency = 0,
                Text = keyName(ck), TextColor3 = T.Green, Font = T.FSemi, TextSize = 11, Parent = row,
            })
            UI.corner(kbBtn, 6); UI.stroke(kbBtn, T.Border, 1)

            local function stopCap()
                lst = false; kbBtn.Text = keyName(ck); kbBtn.TextColor3 = T.Green; S.BindCapture = false
                if cap then pcall(cap.Disconnect, cap); cap = nil end
            end

            kbBtn.MouseButton1Click:Connect(function()
                doClick()
                if lst then stopCap(); return end
                lst = true; kbBtn.Text = "Press key..."; kbBtn.TextColor3 = T.Warn; S.BindCapture = true
                cap = Svc.UIS.InputBegan:Connect(function(i, g)
                    if not lst or g then return end
                    if i.UserInputType == Enum.UserInputType.Keyboard then
                        if i.KeyCode == Enum.KeyCode.Escape then stopCap(); return end
                        ck = i.KeyCode; cu = false
                    elseif i.UserInputType == Enum.UserInputType.MouseButton2 or i.UserInputType == Enum.UserInputType.MouseButton3 then
                        ck = i.UserInputType; cu = true
                    else
                        return
                    end
                    if flag then S.Flags[flag] = ck end
                    stopCap()
                    if cb then cb(ck, cu) end
                end)
            end)
            return {
                Set = function(_, k, u)
                    ck = k; cu = (u == true)
                    if flag then S.Flags[flag] = ck end
                    kbBtn.Text = keyName(ck)
                end,
                Get = function() return ck, cu end,
            }
        end
    end

    function Win:AddTab(a1, a2, a3)
        local cfg = type(a1) == "table" and a1 or { Name = a1, Title = a2, Locked = a3 }
        local tName = tostring(cfg.Name or ("Tab" .. (#S.TabOrder + 1)))
        if S.Tabs[tName] then return S.Tabs[tName] end
        local tTitle = tostring(cfg.Title or tName)
        local tLocked = (cfg.Locked == true) and ksEnabled
        local isFirst = (#S.TabOrder == 0)

        local idx = #S.TabOrder + 1
        table.insert(S.TabOrder, { name = tName, title = tTitle, locked = tLocked })
        S.LayoutOrders[tName] = 0

        local page = Instance.new("ScrollingFrame")
        page.Size = UDim2.new(1, 0, 1, 0)
        page.Position = UDim2.new(0, 0, 0, 0)
        page.BackgroundTransparency = 1
        page.BorderSizePixel = 0
        page.ScrollBarThickness = 2
        page.ScrollBarImageColor3 = T.Border
        page.AutomaticCanvasSize = Enum.AutomaticSize.Y
        page.CanvasSize = UDim2.new(0, 0, 0, 0)
        page.Visible = isFirst
        page.Parent = content
        local lay = Instance.new("UIListLayout")
        lay.Padding = UDim.new(0, 7)
        lay.SortOrder = Enum.SortOrder.LayoutOrder
        lay.Parent = page
        local pPad = Instance.new("UIPadding")
        pPad.PaddingTop = UDim.new(0, 2)
        pPad.PaddingBottom = UDim.new(0, 6)
        pPad.Parent = page
        S.Pages[tName] = page

        local btn = UI.new("TextButton", {
            Size = UDim2.new(1, -24, 0, 32), LayoutOrder = idx,
            BackgroundColor3 = T.Card, BackgroundTransparency = isFirst and 0 or 1,
            Text = "    " .. tName, Font = T.FSemi, TextSize = 12,
            TextXAlignment = Enum.TextXAlignment.Left,
            TextColor3 = isFirst and T.White or T.TextSub, Parent = tabListFrame,
        })
        UI.corner(btn, 7)
        local btnStroke = UI.stroke(btn, T.Border, 1, isFirst and 0 or 1)

        local indicator = UI.new("Frame", {
            Size = UDim2.new(0, 3, 0, 14), Position = UDim2.new(0, 6, 0.5, -7),
            BackgroundColor3 = T.Green, BackgroundTransparency = isFirst and 0 or 1, Parent = btn,
        })
        UI.corner(indicator, 2)
        S.TabBars[tName] = indicator

        if tLocked then
            local lb = UI.new("TextLabel", {
                Size = UDim2.new(0, 44, 1, 0), Position = UDim2.new(1, -50, 0, 0),
                Text = "KEY", TextColor3 = T.Warn, Font = T.FBold, TextSize = 9,
                TextXAlignment = Enum.TextXAlignment.Right, Parent = btn,
            })
            lb.Visible = not S.Unlocked
            S.TabLockTags[tName] = lb
        end

        btn.MouseEnter:Connect(function()
            if S.ActiveTab ~= tName then
                Svc.Tween:Create(btn, TweenInfo.new(0.12), { BackgroundTransparency = 0.55, TextColor3 = T.White }):Play()
            end
        end)
        btn.MouseLeave:Connect(function()
            if S.ActiveTab ~= tName then
                Svc.Tween:Create(btn, TweenInfo.new(0.12), { BackgroundTransparency = 1, TextColor3 = T.TextSub }):Play()
            end
        end)
        btn.MouseButton1Click:Connect(function() Win:SelectTab(tName) end)
        S.TabBtns[tName] = btn

        if isFirst then
            S.ActiveTab = tName
            pageTitleLbl.Text = tTitle
            btnStroke.Transparency = 0
        end

        local Tab = {}
        attachTabMethods(Tab, tName)
        if tLocked and cfg.AutoBanner ~= false then
            Tab:AddLockedBanner(cfg.BannerText)
        end
        S.Tabs[tName] = Tab
        return Tab
    end

    function Win:AddSettingsTab(sOpts)
        sOpts = sOpts or {}
        local tabName = tostring(sOpts.Name or "Settings")
        local Tab = Win:AddTab({ Name = tabName, Title = tostring(sOpts.Title or tabName), Locked = false })
        Tab:AddSection(tostring(sOpts.SectionTitle or "Interface & Access"))
        Tab:AddToggle({
            Name = "Watermark HUD", Flag = "__VN_Watermark", Default = S.Watermark,
            Callback = function(v) S.Watermark = v; wm.Visible = v and S.Started end,
        })
        Tab:AddKeybind({
            Name = "Menu Toggle Key", Flag = "__VN_MenuKey",
            Default = S.MenuKey, IsMouse = S.MenuKeyUIT,
            Callback = function(k, u)
                S.MenuKey = k; S.MenuKeyUIT = u; S.MenuKeyStr = keyName(k)
            end,
        })
        if ksEnabled then
            Tab:AddButton({ Name = "Open Key System", Callback = function() Win:ShowKeySystem() end })
        end
        if sOpts.ShowDiscordCard ~= false then
            local dcCard = UI.new("Frame", {
                Size = UDim2.new(1, -6, 0, 52), BackgroundColor3 = T.Card,
                LayoutOrder = nextOrder(tabName), Parent = S.Pages[tabName],
            })
            UI.corner(dcCard, 8); UI.stroke(dcCard, T.Border, 1)
            local dcImg = UI.new("ImageLabel", { Size = UDim2.new(0, 28, 0, 28), Position = UDim2.new(0, 12, 0.5, -14), Parent = dcCard })
            bindAssetImage(dcImg, discordId)
            UI.new("TextLabel", {
                Size = UDim2.new(1, -152, 0, 16), Position = UDim2.new(0, 48, 0, 9),
                Text = discordText, TextColor3 = T.White, Font = T.FBold, TextSize = 12,
                TextXAlignment = Enum.TextXAlignment.Left, Parent = dcCard,
            })
            UI.new("TextLabel", {
                Size = UDim2.new(1, -152, 0, 14), Position = UDim2.new(0, 48, 0, 27),
                Text = discordUrl, TextColor3 = T.TextSub, Font = T.F, TextSize = 10,
                TextXAlignment = Enum.TextXAlignment.Left, Parent = dcCard,
            })
            local cpBtn = UI.new("TextButton", {
                Size = UDim2.new(0, 88, 0, 26), Position = UDim2.new(1, -98, 0.5, -13),
                BackgroundColor3 = T.Discord, BackgroundTransparency = 0,
                Text = "Copy Link", TextColor3 = T.White, Font = T.FSemi, TextSize = 11, Parent = dcCard,
            })
            UI.corner(cpBtn, 6)
            cpBtn.MouseButton1Click:Connect(function() doClick(); copyDiscord() end)
        end
        if sOpts.ShowUnload ~= false then
            Tab:AddButton({ Name = "Unload Script [End]", Color = T.Danger, Callback = function() Win:Destroy() end })
        end
        return Tab
    end

    function Win:BindConnection(c)
        return conn(c)
    end

    function Win:OnUnload(fn)
        if type(fn) == "function" then table.insert(S.UnloadHooks, fn) end
    end

    function Win:SetWatermark(v)
        S.Watermark = (v == true)
        wm.Visible = S.Watermark and S.Started
    end

    function Win:Toggle()
        if S.Destroyed then return end
        if ksEnabled and not ksFreeMode and not S.Unlocked then
            if keyWin.Visible then
                UI.popOut(keyWin, keyScale, KEY_POS)
            else
                UI.popIn(keyWin, keyScale, KEY_POS)
            end
            return
        end
        closeActiveDrop()
        if S.MenuOpen then
            S.MenuOpen = false
            UI.popOut(main, mainScale, main.Position)
        else
            S.MenuOpen = true
            UI.popIn(main, mainScale, main.Position)
        end
    end

    function Win:Destroy()
        if S.Destroyed then return end
        S.Destroyed = true
        S.Unlocked = false
        _env[cleanupKey] = nil
        closeActiveDrop()
        for _, fn in ipairs(S.UnloadHooks) do pcall(fn) end
        for _, c in ipairs(S.Connections) do pcall(c.Disconnect, c) end
        if S.ClickSound then pcall(S.ClickSound.Destroy, S.ClickSound) end
        if gui and gui.Parent then pcall(gui.Destroy, gui) end
        if dropGui and dropGui.Parent then pcall(dropGui.Destroy, dropGui) end
    end

    _env[cleanupKey] = function() Win:Destroy() end

    -- Menu toggle, Unload [End], & Lightweight Watermark Loop
    conn(Svc.UIS.InputBegan:Connect(function(i, g)
        if S.Destroyed or g or S.BindCapture then return end
        if i.KeyCode == Enum.KeyCode.End then Win:Destroy(); return end
        local matched = (S.MenuKeyUIT and i.UserInputType == S.MenuKey) or (not S.MenuKeyUIT and i.KeyCode == S.MenuKey)
        if matched then Win:Toggle() end
    end))

    conn(Svc.Run.RenderStepped:Connect(function(dt)
        if S.Destroyed or not S.Watermark or not wm.Visible then return end
        S.FPS = S.FPS * 0.9 + (1 / math.max(dt, 1e-6)) * 0.1
        S.WmAccum = S.WmAccum + dt
        if S.WmAccum < 0.25 then return end
        S.WmAccum = 0

        local now = tick()
        if now - S.LastPingUpd >= 0.5 then
            S.LastPingUpd = now
            local okP, pVal = pcall(function() return Svc.Stats.Network.ServerStatsItem["Data Ping"]:GetValue() end)
            if okP and type(pVal) == "number" and pVal > 0 and pVal < 2000 then S.Ping = pVal end
        end

        local statusStr = S.Unlocked and (ksEnabled and unlockedStatusTxt or "Active") or freeStatusTxt
        wmTx.Text = string.format("%s  |  %s  |  %d fps  |  %d ms  |  %s",
            watermarkName, statusStr, math.floor(S.FPS + 0.5), math.floor(S.Ping), S.MenuKeyStr)
    end))

    function Win:Start()
        if S.Started or S.Destroyed then return end
        S.Started = true

        -- Check saved key if enabled
        if ksEnabled and ksSaveFile and Caps.IsFile and isfile(ksSaveFile) then
            local okR, saved = pcall(readfile, ksSaveFile)
            if okR and type(saved) == "string" and verifyKeyInput(saved) then
                S.Unlocked = true
                if type(ksCfg.OnUnlock) == "function" then pcall(ksCfg.OnUnlock) end
            end
        end

        if opts.ShowSplash == false then
            if ksEnabled and not S.Unlocked then
                Win:ShowKeySystem()
            else
                openMainUI()
            end
            return
        end

        task.spawn(function()
            local SPLASH_POS = UDim2.new(0.5, -150, 0.5, -63)
            local splash = UI.new("Frame", {
                Name = "Splash", Size = UDim2.new(0, 300, 0, 126), Position = SPLASH_POS,
                BackgroundColor3 = T.Bg, Visible = false, ZIndex = 20, Parent = gui,
            })
            UI.corner(splash, 12); UI.sideBorder(splash, T, 5)
            local splashScale = UI.scale(splash, 0.92)

            local sLogo = UI.new("ImageLabel", { Size = UDim2.new(0, 38, 0, 38), Position = UDim2.new(0.5, -19, 0, 18), Parent = splash })
            bindAssetImage(sLogo, logoId)
            UI.corner(sLogo, 6)
            UI.new("TextLabel", {
                Size = UDim2.new(1, -20, 0, 20), Position = UDim2.new(0, 10, 0, 62),
                Text = title, TextColor3 = T.White, Font = T.FBold, TextSize = 15,
                TextXAlignment = Enum.TextXAlignment.Center, Parent = splash,
            })
            local sStat = UI.new("TextLabel", {
                Size = UDim2.new(1, -20, 0, 14), Position = UDim2.new(0, 10, 0, 82),
                Text = "Initializing...", TextColor3 = T.TextSub, Font = T.F, TextSize = 10,
                TextXAlignment = Enum.TextXAlignment.Center, Parent = splash,
            })
            local barBg = UI.new("Frame", {
                Size = UDim2.new(1, -48, 0, 3), Position = UDim2.new(0, 24, 0, 106),
                BackgroundColor3 = T.Input, Parent = splash,
            })
            UI.corner(barBg, 2)
            local barFill = UI.new("Frame", { Size = UDim2.new(0, 0, 1, 0), BackgroundColor3 = T.White, Parent = barBg })
            UI.corner(barFill, 2); UI.sideGrad(barFill, T, 0, false)

            UI.popIn(splash, splashScale, SPLASH_POS)
            Svc.Tween:Create(barFill, TweenInfo.new(0.95, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), {
                Size = UDim2.new(1, 0, 1, 0),
            }):Play()

            task.wait(0.30); if S.Destroyed then return end
            sStat.Text = tostring(opts.SplashSubtext or ("Loading " .. subtitle .. "..."))
            task.wait(0.45); if S.Destroyed then return end
            sStat.Text = "Ready"
            task.wait(0.30)

            UI.popOut(splash, splashScale, SPLASH_POS, function()
                pcall(splash.Destroy, splash)
                if S.Destroyed then return end
                if ksEnabled and not S.Unlocked then
                    Win:ShowKeySystem()
                else
                    openMainUI()
                end
            end)
        end)
    end

    return Win
end

return VenanceUI
