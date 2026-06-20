-- =============================================================================
-- SECTION 1: CONSTANTS, SERVICES & PALETTES
-- =============================================================================
local Players       = game:GetService("Players")
local CoreGui       = game:GetService("CoreGui")
local UIS           = game:GetService("UserInputService")
local TweenService  = game:GetService("TweenService")
local RunService    = game:GetService("RunService")
local player        = Players.LocalPlayer

local FOLDER_NAME   = "absolutex"
local CONFIG_EXT    = ".json"

local Library = {}

-- Paleta de Cores Padrão
Library.C = {
    BG       = Color3.fromRGB(15, 15, 20),      -- Fundo geral
    PANEL    = Color3.fromRGB(22, 22, 28),      -- Fundo de painéis e sidebar
    PANEL2   = Color3.fromRGB(28, 28, 36),      -- Elementos em hover e cabeçalhos
    PANEL3   = Color3.fromRGB(18, 18, 24),      -- Fundo escuro de inputs
    CARD     = Color3.fromRGB(24, 24, 32),      -- Cartões/Colunas de conteúdo
    BORDER   = Color3.fromRGB(36, 36, 48),      -- Borda discreta padrão
    BORDER_H = Color3.fromRGB(52, 52, 72),      -- Borda ativa ou em hover
    ACCENT   = Color3.fromRGB(0, 90, 255),      -- Destaque Azul elétrico
    ACCENT_D = Color3.fromRGB(0, 15, 110),      -- Destaque Azul escuro profundo
    TEXT     = Color3.fromRGB(235, 235, 245),    -- Texto principal
    TEXT_DIM = Color3.fromRGB(140, 140, 160),    -- Texto secundário
    TEXT_XS  = Color3.fromRGB(80, 80, 100),      -- Texto extra pequeno
    ON       = Color3.fromRGB(0, 90, 255),      -- Toggle ligado
    OFF      = Color3.fromRGB(38, 38, 50),      -- Toggle desligado
    GREEN    = Color3.fromRGB(46, 204, 113),    -- Indicador ativo
    RED      = Color3.fromRGB(231, 76, 60),      -- Indicador de perigo
}

-- Paletas de Temas
Library.Themes = {
    ["Neon Lime"] = {
        ACCENT   = Color3.fromRGB(190, 255, 0),
        ACCENT_D = Color3.fromRGB(130, 180, 0),
    },
    ["Modern Blue"] = {
        ACCENT   = Color3.fromRGB(0, 90, 255),
        ACCENT_D = Color3.fromRGB(0, 15, 110),
    },
    ["Fury Red"] = {
        ACCENT   = Color3.fromRGB(255, 50, 50),
        ACCENT_D = Color3.fromRGB(180, 30, 30),
    },
    ["Sakura Pink"] = {
        ACCENT   = Color3.fromRGB(255, 105, 180),
        ACCENT_D = Color3.fromRGB(200, 70, 130),
    }
}

Library.ThemeGradients = {}
Library.Flags = {}
Library.Elements = {}
Library.DefaultValues = {}

-- =============================================================================
-- SECTION 2: CORE UI HELPERS & THEME ENGINE
-- =============================================================================
local function tw(obj, props, t)
    TweenService:Create(obj, TweenInfo.new(t or 0.12, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), props):Play()
end

local function Corner(obj, r)
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, r or 6)
    c.Parent = obj
    return c
end

local function Stroke(obj, col, thick)
    pcall(function() obj.BorderSizePixel = 0 end)
    local s = Instance.new("UIStroke")
    s.Color = col or Library.C.BORDER
    s.Thickness = thick or 1
    s.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    s.LineJoinMode = Enum.LineJoinMode.Round
    s.Parent = obj
    return s
end

local function Frame(parent, size, pos, color, zindex)
    local f = Instance.new("Frame")
    f.Size = size or UDim2.new(1,0,1,0)
    f.Position = pos or UDim2.new(0,0,0,0)
    f.BackgroundColor3 = color or Library.C.PANEL
    f.BorderSizePixel = 0
    f.ZIndex = zindex or 2
    f.Parent = parent
    return f
end

local function Label(parent, text, size, pos, textcolor, fontsize, bold, zindex)
    local l = Instance.new("TextLabel")
    l.Size = size or UDim2.new(1,0,1,0)
    l.Position = pos or UDim2.new(0,0,0,0)
    l.BackgroundTransparency = 1
    l.Text = text or ""
    l.TextColor3 = textcolor or Library.C.TEXT
    l.FontFace = Font.new("rbxasset://fonts/families/Roboto.json", bold and Enum.FontWeight.Bold or Enum.FontWeight.Medium, Enum.FontStyle.Normal)
    l.TextSize = fontsize or 12
    l.RichText = true
    l.ZIndex = zindex or 3
    l.Parent = parent
    return l
end

local function Button(parent, text, size, pos, bgcolor, textcolor, fontsize, zindex)
    local b = Instance.new("TextButton")
    b.Size = size or UDim2.new(1,0,1,0)
    b.Position = pos or UDim2.new(0,0,0,0)
    b.BackgroundColor3 = bgcolor or Library.C.PANEL2
    b.BorderSizePixel = 0
    b.Text = text or ""
    b.TextColor3 = textcolor or Library.C.TEXT
    b.FontFace = Font.new("rbxasset://fonts/families/Roboto.json", Enum.FontWeight.Medium, Enum.FontStyle.Normal)
    b.TextSize = fontsize or 12
    b.RichText = true
    b.AutoButtonColor = false
    b.Active = true
    b.Selectable = true
    b.ZIndex = zindex or 3
    b.Parent = parent
    return b
end

local function CreateIcon(parent, assetId, size, pos, color, zindex)
    local img = Instance.new("ImageLabel")
    img.Size = size or UDim2.new(0, 16, 0, 16)
    img.Position = pos or UDim2.new(0, 0, 0, 0)
    img.BackgroundTransparency = 1
    img.Image = assetId or ""
    img.ImageColor3 = color or Library.C.TEXT_DIM
    img.ScaleType = Enum.ScaleType.Fit
    img.ZIndex = zindex or 5
    img.Parent = parent
    return img
end

local function addThemeGradient(parent)
    local grad = Instance.new("UIGradient")
    grad.Rotation = 90
    grad.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, Library.C.ACCENT),
        ColorSequenceKeypoint.new(1, Library.C.ACCENT_D)
    })
    grad.Parent = parent
    table.insert(Library.ThemeGradients, grad)
    return grad
end

local function isCloseColor(c1, c2)
    return math.abs(c1.R - c2.R) < 0.01 and math.abs(c1.G - c2.G) < 0.01 and math.abs(c1.B - c2.B) < 0.01
end

-- Atualizador de tema dinâmico
local function updateUITheme(guiRoot, newAccent, newAccentD)
    local oldAccent = Library.C.ACCENT
    local oldAccentD = Library.C.ACCENT_D
    Library.C.ACCENT = newAccent
    Library.C.ACCENT_D = newAccentD
    Library.C.ON = newAccent
    
    local activeGradients = {}
    for _, grad in ipairs(Library.ThemeGradients) do
        if grad and grad.Parent then
            grad.Color = ColorSequence.new({
                ColorSequenceKeypoint.new(0, newAccent),
                ColorSequenceKeypoint.new(1, newAccentD)
            })
            table.insert(activeGradients, grad)
        end
    end
    Library.ThemeGradients = activeGradients
    
    local function recurse(obj)
        if obj:IsA("TextLabel") or obj:IsA("TextButton") then
            if isCloseColor(obj.TextColor3, oldAccent) then
                obj.TextColor3 = newAccent
            elseif isCloseColor(obj.TextColor3, oldAccentD) then
                obj.TextColor3 = newAccentD
            end
        end
        if obj:IsA("ImageLabel") or obj:IsA("ImageButton") then
            if isCloseColor(obj.ImageColor3, oldAccent) then
                obj.ImageColor3 = newAccent
            elseif isCloseColor(obj.ImageColor3, oldAccentD) then
                obj.ImageColor3 = newAccentD
            end
        end
        if obj:IsA("Frame") or obj:IsA("TextButton") or obj:IsA("ScrollingFrame") then
            if isCloseColor(obj.BackgroundColor3, oldAccent) then
                obj.BackgroundColor3 = newAccent
            elseif isCloseColor(obj.BackgroundColor3, oldAccentD) then
                obj.BackgroundColor3 = newAccentD
            end
        end
        if obj:IsA("UIStroke") then
            if isCloseColor(obj.Color, oldAccent) then
                obj.Color = newAccent
            elseif isCloseColor(obj.Color, oldAccentD) then
                obj.Color = newAccentD
            end
        end
        if obj:IsA("ScrollingFrame") then
            if isCloseColor(obj.ScrollBarImageColor3, oldAccent) then
                obj.ScrollBarImageColor3 = newAccent
            elseif isCloseColor(obj.ScrollBarImageColor3, oldAccentD) then
                obj.ScrollBarImageColor3 = newAccentD
            end
        end
        for _, child in ipairs(obj:GetChildren()) do
            recurse(child)
        end
    end
    recurse(guiRoot)
end

-- =============================================================================
-- SECTION 3: WINDOW CREATION & LAYOUT INITIALIZATION
-- =============================================================================
function Library:CreateWindow(config)
    config = config or {}
    local Title = config.Title or "ABSOLUTE"
    local LogoId = config.LogoId or "rbxassetid://137960728755094"
    local LoadingLogoId = config.LoadingLogoId or "rbxassetid://128613758180208"
    local KeyType = config.KeyType or "Free"
    local KeyExpiration = config.KeyExpiration or (os.time() + 12 * 3600)
    
    local keyUnlimited = (KeyType:lower() == "vip")
    
    local function formatTimeRemaining(expiryTime)
        if keyUnlimited then return "Unlimited (VIP)" end
        local remaining = expiryTime - os.time()
        if remaining <= 0 then return "Expired" end
        local h = math.floor(remaining / 3600)
        local m = math.floor((remaining % 3600) / 60)
        local s = remaining % 60
        return string.format("%02dh %02dm %02ds", h, m, s)
    end

    if CoreGui:FindFirstChild("AbsoluteGUI") then
        CoreGui.AbsoluteGUI:Destroy()
    end

    local ScreenGui = Instance.new("ScreenGui")
    ScreenGui.Name = "AbsoluteGUI"
    ScreenGui.ResetOnSpawn = false
    ScreenGui.DisplayOrder = 9999
    ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    ScreenGui.Parent = CoreGui

    -- Criar Tooltip global premium
    local Tooltip = Instance.new("Frame")
    Tooltip.Name = "Tooltip"
    Tooltip.BackgroundColor3 = Color3.fromRGB(12, 12, 18)
    Tooltip.BorderSizePixel = 0
    Tooltip.ZIndex = 10000
    Tooltip.Visible = false
    Tooltip.AutomaticSize = Enum.AutomaticSize.XY
    Tooltip.Parent = ScreenGui
    Corner(Tooltip, 4)
    Stroke(Tooltip, Color3.fromRGB(48, 48, 64), 1)

    local TooltipPadding = Instance.new("UIPadding")
    TooltipPadding.PaddingLeft = UDim.new(0, 8)
    TooltipPadding.PaddingRight = UDim.new(0, 8)
    TooltipPadding.PaddingTop = UDim.new(0, 4)
    TooltipPadding.PaddingBottom = UDim.new(0, 4)
    TooltipPadding.Parent = Tooltip

    local TooltipLabel = Label(Tooltip, "", UDim2.new(0, 0, 0, 0), UDim2.new(0, 0, 0, 0), Library.C.TEXT, 10, false, 10001)
    TooltipLabel.AutomaticSize = Enum.AutomaticSize.XY
    TooltipLabel.FontFace = Font.new("rbxasset://fonts/families/Roboto.json", Enum.FontWeight.Medium, Enum.FontStyle.Normal)

    local function AddTooltip(obj, text)
        obj.MouseEnter:Connect(function()
            TooltipLabel.Text = text
            Tooltip.Visible = true
            local mousePos = UIS:GetMouseLocation()
            local inset = game:GetService("GuiService"):GetGuiInset()
            Tooltip.Position = UDim2.new(0, mousePos.X + 12, 0, mousePos.Y - inset.Y - 12)
        end)
        obj.MouseMoved:Connect(function()
            local mousePos = UIS:GetMouseLocation()
            local inset = game:GetService("GuiService"):GetGuiInset()
            Tooltip.Position = UDim2.new(0, mousePos.X + 12, 0, mousePos.Y - inset.Y - 12)
        end)
        obj.MouseLeave:Connect(function()
            Tooltip.Visible = false
        end)
        obj.Destroying:Connect(function()
            if Tooltip.Visible and TooltipLabel.Text == text then
                Tooltip.Visible = false
            end
        end)
    end

    local MenuContainer = Instance.new("Frame")
    MenuContainer.Size = UDim2.new(0, 795, 0, 480)
    MenuContainer.Position = UDim2.new(0.5, 0, 0.5, 0)
    MenuContainer.AnchorPoint = Vector2.new(0.5, 0.5)
    MenuContainer.BackgroundTransparency = 1
    MenuContainer.ZIndex = 2
    MenuContainer.Parent = ScreenGui

    local uiScale = Instance.new("UIScale")
    uiScale.Parent = MenuContainer

    local blurEnabled = true
    local Lighting = game:GetService("Lighting")
    local blurEffect = Lighting:FindFirstChild("AbsoluteBlur")
    if not blurEffect then
        blurEffect = Instance.new("BlurEffect")
        blurEffect.Name = "AbsoluteBlur"
        blurEffect.Size = 14
        blurEffect.Enabled = true
        blurEffect.Parent = Lighting
    end

    local menuVisible = true
    local isAnimating = false
    local openDropdown = nil

    local function updateBlur()
        blurEffect.Enabled = menuVisible and blurEnabled
    end

    local finalScale = 1
    local menuScaleFactor = 1.0
    local activeConfigName = "default"

    local function toggleMenu(visible)
        if isAnimating then return end
        menuVisible = visible
        
        if menuVisible then
            MenuContainer.Visible = true
            uiScale.Scale = 0.85 * finalScale * menuScaleFactor
            isAnimating = true
            local tween = TweenService:Create(uiScale, TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {Scale = finalScale * menuScaleFactor})
            tween:Play()
            tween.Completed:Connect(function() isAnimating = false end)
            updateBlur()
        else
            isAnimating = true
            local tween = TweenService:Create(uiScale, TweenInfo.new(0.15, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {Scale = 0.85 * finalScale * menuScaleFactor})
            tween:Play()
            tween.Completed:Connect(function()
                MenuContainer.Visible = false
                isAnimating = false
            end)
            if openDropdown then openDropdown() end
            updateBlur()
        end
    end

    local function adjustScale()
        local camera = workspace.CurrentCamera
        if not camera then return end
        local viewportSize = camera.ViewportSize
        local scaleX = viewportSize.X / (795 + 40)
        local scaleY = viewportSize.Y / (480 + 40)
        finalScale = math.clamp(math.min(scaleX, scaleY), 0.45, 1.2)
        if not isAnimating then
            uiScale.Scale = (menuVisible and finalScale or (0.85 * finalScale)) * menuScaleFactor
        end
    end

    adjustScale()
    local camConnection = workspace.CurrentCamera:GetPropertyChangedSignal("ViewportSize"):Connect(adjustScale)

    -- Sombra
    local Shadow = Instance.new("ImageLabel")
    Shadow.AnchorPoint = Vector2.new(0.5, 0.5)
    Shadow.BackgroundTransparency = 1
    Shadow.Position = UDim2.new(0.5, 0, 0.5, 2)
    Shadow.Size = UDim2.new(1, 47, 1, 47)
    Shadow.Image = "rbxassetid://6015897843"
    Shadow.ImageColor3 = Color3.fromRGB(0, 0, 0)
    Shadow.ImageTransparency = 0.55
    Shadow.ScaleType = Enum.ScaleType.Slice
    Shadow.SliceCenter = Rect.new(49, 49, 450, 450)
    Shadow.ZIndex = 1
    Shadow.Parent = MenuContainer

    -- Janela Principal
    local Main = Frame(MenuContainer, UDim2.new(1, 0, 1, 0), UDim2.new(0.5, 0, 0.5, 0), Library.C.BG, 2)
    Main.AnchorPoint = Vector2.new(0.5, 0.5)
    Main.Active = true
    Corner(Main, 10)
    local MainStroke = Stroke(Main, Library.C.BORDER, 1.2)

    -- TopNav
    local TopNav = Frame(Main, UDim2.new(1, 0, 0, 50), UDim2.new(0, 0, 0, 0), Library.C.PANEL, 3)
    Corner(TopNav, 10)
    Frame(TopNav, UDim2.new(1, 0, 0, 10), UDim2.new(0, 0, 1, -10), Library.C.PANEL, 3) -- Flat bottom

    local Logo = Instance.new("ImageLabel")
    Logo.Size = UDim2.new(0, 32, 0, 32)
    Logo.Position = UDim2.new(0, 12, 0.5, -16)
    Logo.BackgroundTransparency = 1
    Logo.Image = LogoId
    Logo.ZIndex = 4
    Logo.Parent = TopNav
    addThemeGradient(Logo)

    local BrandName = Label(TopNav, Title, UDim2.new(0, 92, 0, 20), UDim2.new(0, 52, 0.5, -10), Library.C.TEXT, 16, true, 4)
    BrandName.TextXAlignment = Enum.TextXAlignment.Left
    BrandName.FontFace = Font.new("rbxasset://fonts/families/Montserrat.json", Enum.FontWeight.ExtraBold, Enum.FontStyle.Normal)

    local TopNavDiv = Frame(TopNav, UDim2.new(0, 1, 0, 24), UDim2.new(0, 148, 0.5, -12), Library.C.BORDER, 4)

    -- Abas superiores container
    local tabsContainer = Frame(TopNav, UDim2.new(0, 440, 1, 0), UDim2.new(0.5, -220, 0, 0), Color3.fromRGB(0,0,0), 20)
    tabsContainer.BackgroundTransparency = 1
    tabsContainer.Active = false

    local tabsLayout = Instance.new("UIListLayout")
    tabsLayout.FillDirection = Enum.FillDirection.Horizontal
    tabsLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
    tabsLayout.VerticalAlignment = Enum.VerticalAlignment.Center
    tabsLayout.SortOrder = Enum.SortOrder.LayoutOrder
    tabsLayout.Padding = UDim.new(0, 6)
    tabsLayout.Parent = tabsContainer

    Frame(TopNav, UDim2.new(1, 0, 0, 1), UDim2.new(0, 0, 1, -1), Library.C.BORDER, 4)

    -- Dragging
    local dragging, dragInput, dragStart, startPos
    local targetPosition = MenuContainer.Position

    local function updateDrag(input)
        local delta = input.Position - dragStart
        targetPosition = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
    end

    TopNav.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPos = MenuContainer.Position
            targetPosition = MenuContainer.Position
            input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End then
                    dragging = false
                end
            end)
        end
    end)

    TopNav.InputChanged:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
            dragInput = input
        end
    end)

    local dragInputConn = UIS.InputChanged:Connect(function(input)
        if input == dragInput and dragging then
            updateDrag(input)
        end
    end)

    local lerpConn = RunService.RenderStepped:Connect(function(dt)
        local current = MenuContainer.Position
        local target = targetPosition
        if current ~= target then
            local t = math.clamp(dt * 24, 0, 1)
            local nextX = current.X.Offset + (target.X.Offset - current.X.Offset) * t
            local nextY = current.Y.Offset + (target.Y.Offset - current.Y.Offset) * t
            if math.abs(current.X.Offset - target.X.Offset) < 0.1 and math.abs(current.Y.Offset - target.Y.Offset) < 0.1 then
                MenuContainer.Position = target
            else
                MenuContainer.Position = UDim2.new(target.X.Scale, nextX, target.Y.Scale, nextY)
            end
        end
    end)

    -- Corpo
    local Body = Frame(Main, UDim2.new(1, 0, 1, -50), UDim2.new(0, 0, 0, 50), Color3.fromRGB(0,0,0), 2)
    Body.BackgroundTransparency = 1

    -- Sidebar
    local Sidebar = Frame(Body, UDim2.new(0, 145, 1, 0), UDim2.new(0, 0, 0, 0), Library.C.PANEL, 3)
    Corner(Sidebar, 10)
    Frame(Sidebar, UDim2.new(0, 10, 1, 0), UDim2.new(1, -10, 0, 0), Library.C.PANEL, 3) -- Flat right
    Frame(Sidebar, UDim2.new(0, 1, 1, 0), UDim2.new(1, -1, 0, 0), Library.C.BORDER, 4)

    local SidebarList = Frame(Sidebar, UDim2.new(1, 0, 1, -80), UDim2.new(0, 0, 0, 10), Color3.fromRGB(0,0,0), 4)
    SidebarList.BackgroundTransparency = 1

    local sideLayout = Instance.new("UIListLayout")
    sideLayout.FillDirection = Enum.FillDirection.Vertical
    sideLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
    sideLayout.SortOrder = Enum.SortOrder.LayoutOrder
    sideLayout.Padding = UDim.new(0, 4)
    sideLayout.Parent = SidebarList

    -- Profile Footer
    local ProfileCard = Frame(Sidebar, UDim2.new(1, -16, 0, 46), UDim2.new(0, 8, 1, -54), Library.C.PANEL3, 4)
    Corner(ProfileCard, 6)
    local ProfileStroke = Stroke(ProfileCard, Library.C.BORDER, 1)

    local ProfileAvatar = Instance.new("ImageLabel")
    ProfileAvatar.Size = UDim2.new(0, 32, 0, 32)
    ProfileAvatar.Position = UDim2.new(0, 6, 0.5, -16)
    ProfileAvatar.BackgroundTransparency = 1
    ProfileAvatar.Image = "rbxassetid://10747373176"
    ProfileAvatar.ZIndex = 5
    ProfileAvatar.Parent = ProfileCard
    Corner(ProfileAvatar, 99)

    task.spawn(function()
        pcall(function()
            local url, ready = Players:GetUserThumbnailAsync(player.UserId, Enum.ThumbnailType.HeadShot, Enum.ThumbnailSize.Size48x48)
            if ready and url then
                ProfileAvatar.Image = url
            end
        end)
    end)

    local ProfileName = Label(ProfileCard, player.DisplayName or player.Name or "phantom", UDim2.new(1, -48, 0, 16), UDim2.new(0, 44, 0, 8), Library.C.TEXT, 11, true, 5)
    ProfileName.TextXAlignment = Enum.TextXAlignment.Left

    local ProfileKey = Label(ProfileCard, "Key: Loading...", UDim2.new(1, -48, 0, 14), UDim2.new(0, 44, 0, 23), Color3.fromRGB(160, 165, 180), 10, false, 5)
    ProfileKey.TextXAlignment = Enum.TextXAlignment.Left

    ProfileCard.MouseEnter:Connect(function() tw(ProfileStroke, {Color = Library.C.BORDER_H}, 0.15) end)
    ProfileCard.MouseLeave:Connect(function() tw(ProfileStroke, {Color = Library.C.BORDER}, 0.15) end)

    -- ContentArea
    local ContentArea = Frame(Body, UDim2.new(1, -145, 1, 0), UDim2.new(0, 145, 0, 0), Library.C.BG, 3)
    Corner(ContentArea, 10)
    Frame(ContentArea, UDim2.new(0, 10, 1, 0), UDim2.new(0, 0, 0, 0), Library.C.BG, 3) -- Flat left

    -- Bottom Bar
    local BottomBar = Frame(ContentArea, UDim2.new(1, 0, 0, 44), UDim2.new(0, 0, 1, -44), Library.C.BG, 10)
    Corner(BottomBar, 10)
    Frame(BottomBar, UDim2.new(1, 0, 0, 10), UDim2.new(0, 0, 0, 0), Library.C.BG, 10)
    Frame(BottomBar, UDim2.new(1, 0, 0, 1), UDim2.new(0, 0, 0, 0), Library.C.BORDER, 11)

    -- Instancia da janela
    local Window = {
        ScreenGui = ScreenGui,
        MenuContainer = MenuContainer,
        Main = Main,
        TopNav = TopNav,
        tabsContainer = tabsContainer,
        Sidebar = Sidebar,
        SidebarList = SidebarList,
        ProfileKey = ProfileKey,
        ContentArea = ContentArea,
        Tabs = {},
        ActiveTabIdx = 0,
        ActiveSubpageIdx = 0,
        NavTabBtns = {},
        MenuToggleKey = Enum.KeyCode.Insert,
        CurrentThemeName = "Modern Blue",
        OpenDropdown = nil,
    }
    
    Window.CloseDropdown = function()
        if Window.OpenDropdown then
            Window.OpenDropdown()
            Window.OpenDropdown = nil
        end
    end

    local toggleSettings
    local rebuildTopTabsForSettings

    -- =============================================================================
    -- SECTION 4: TRANSLATION & LANGUAGE ENGINE
    -- =============================================================================
    local Translations = {
        ["English"] = {
            settings_title = "Settings & Personalization",
            settings_tab = "Settings",
            appearance_col = "Appearance & Keybind",
            system_col = "System & Client Information",
            blur_effect = "Blur Effect",
            menu_theme = "Menu Theme",
            menu_key = "Menu Key",
            language = "Language",
            version = "Version",
            build = "Build",
            user = "User",
            expires = "Expires in",
            unload = "Unload Menu",
            save_cfg = "Save Config",
            load_cfg = "Load Config",
            reset = "Reset",
            unlimited = "Unlimited",
            expired = "Expired",
            menu_scale = "Menu Scale",
            auto_save = "Auto-Save",
        },
        ["Português"] = {
            settings_title = "Ajustes & Personalização",
            settings_tab = "Ajustes",
            appearance_col = "Aparência & Atalho",
            system_col = "Informações do Sistema & Cliente",
            blur_effect = "Efeito de Blur",
            menu_theme = "Tema do Menu",
            menu_key = "Tecla do Menu",
            language = "Idioma",
            version = "Versão",
            build = "Build",
            user = "Usuário",
            expires = "Expira em",
            unload = "Descarregar Menu",
            save_cfg = "Salvar Config",
            load_cfg = "Carregar Config",
            reset = "Resetar",
            unlimited = "Ilimitado",
            expired = "Expirado",
            menu_scale = "Escala do Menu",
            auto_save = "Auto-Salvar",
        },
        ["Español"] = {
            settings_title = "Ajustes y Personalización",
            settings_tab = "Ajustes",
            appearance_col = "Apariencia y Tecla",
            system_col = "Información del Sistema y Cliente",
            blur_effect = "Efecto de Blur",
            menu_theme = "Tema del Menú",
            menu_key = "Tecla del Menú",
            language = "Idioma",
            version = "Versión",
            build = "Build",
            user = "Usuario",
            expires = "Expira en",
            unload = "Descargar Menú",
            save_cfg = "Guardar Config",
            load_cfg = "Cargar Config",
            reset = "Restablecer",
            unlimited = "Ilimitado",
            expired = "Expirado",
            menu_scale = "Escala del Menú",
            auto_save = "Auto-Guardar",
        }
    }

    local currentLanguage = "English"
    local translationLabels = {}

    local function registerTranslation(element, translationKey, propName)
        table.insert(translationLabels, {element = element, key = translationKey, prop = propName or "Text"})
        local trans = Translations[currentLanguage][translationKey]
        if trans then
            element[propName or "Text"] = trans
        end
    end

    local function changeLanguage(langName)
        if not Translations[langName] then return end
        currentLanguage = langName
        for _, item in ipairs(translationLabels) do
            local trans = Translations[langName][item.key]
            if trans then
                item.element[item.prop] = trans
            end
        end
        Library.Flags["menu_language"] = langName
    end

    local function saveConfigSilent()
        if not Library.Flags["auto_save"] then return end
        local rawName = activeConfigName or "default"
        local flagVals = {}
        for flagName, _ in pairs(Library.DefaultValues) do
            flagVals[flagName] = Library.Flags[flagName]
        end

        local data = { 
            version = "2.7.4", 
            savedAt = os.date("%d/%m/%Y %H:%M:%S"), 
            name = rawName,
            menuToggleKey = Window.MenuToggleKey.Name,
            theme = Window.CurrentThemeName,
            values = flagVals
        }
        pcall(writefile, FOLDER_NAME .. "/" .. rawName .. CONFIG_EXT,
            game:GetService("HttpService"):JSONEncode(data))
    end

    -- =============================================================================
    -- SECTION 5: TABS & SUBPAGES NAVIGATION
    -- =============================================================================
    local function selectSubpage(tabIdx, subpageIdx)
        Window.CloseDropdown()
        Window.ActiveSubpageIdx = subpageIdx
        
        local tabObj = Window.Tabs[tabIdx]
        if not tabObj then return end
        
        -- Atualizar underlines dos TopTabs
        for i, btnData in pairs(Window.NavTabBtns) do
            local active = (i == subpageIdx)
            if btnData.btn and btnData.btn:IsA("TextButton") then
                tw(btnData.btn, {TextColor3 = active and Library.C.ACCENT or Library.C.TEXT_DIM}, 0.15)
            end
            if btnData.uline then
                tw(btnData.uline, {BackgroundTransparency = active and 0 or 1}, 0.15)
            end
        end
        
        -- Ocultar todas as subpáginas deste Tab e mostrar a ativa
        for j, spFrame in ipairs(tabObj.SubpageFrames) do
            if j == subpageIdx then
                spFrame.Visible = true
                spFrame.Position = UDim2.new(0, 0, 0, 8)
                tw(spFrame, {Position = UDim2.new(0, 0, 0, 0)}, 0.15)
            else
                spFrame.Visible = false
            end
        end
    end

    local function rebuildTopTabs(tabIdx)
        for _, btnData in ipairs(Window.NavTabBtns) do
            if btnData.btn then btnData.btn:Destroy() end
        end
        table.clear(Window.NavTabBtns)

        local tabObj = Window.Tabs[tabIdx]
        if not tabObj then return end

        for idx, subpageName in ipairs(tabObj.SubpageNames) do
            local btn = Button(tabsContainer, subpageName, UDim2.new(0, 96, 0, 36), UDim2.new(0, 0, 0, 0),
                Color3.fromRGB(0,0,0), Library.C.TEXT_DIM, 11, 20)
            btn.BackgroundTransparency = 1
            btn.FontFace = Font.new("rbxasset://fonts/families/Montserrat.json", Enum.FontWeight.Bold, Enum.FontStyle.Normal)
            btn.LayoutOrder = idx

            local uline = Frame(btn, UDim2.new(0.5, 0, 0, 2), UDim2.new(0.25, 0, 1, -2), Color3.fromRGB(255,255,255), 21)
            uline.BackgroundTransparency = 1
            Corner(uline, 99)
            addThemeGradient(uline)

            Window.NavTabBtns[idx] = {btn = btn, uline = uline}

            btn.MouseButton1Click:Connect(function()
                selectSubpage(tabIdx, idx)
            end)

            btn.MouseEnter:Connect(function()
                if Window.ActiveSubpageIdx ~= idx then tw(btn, {TextColor3 = Library.C.TEXT}, 0.15) end
            end)
            btn.MouseLeave:Connect(function()
                if Window.ActiveSubpageIdx ~= idx then tw(btn, {TextColor3 = Library.C.TEXT_DIM}, 0.15) end
            end)
        end
    end

    rebuildTopTabsForSettings = function()
        for _, btnData in ipairs(Window.NavTabBtns) do
            if btnData.btn then btnData.btn:Destroy() end
        end
        table.clear(Window.NavTabBtns)

        local titleLabel = Label(tabsContainer, "Settings & Personalization", UDim2.new(0, 260, 0, 36), UDim2.new(0, 0, 0, 0), Library.C.TEXT, 12, true, 20)
        titleLabel.FontFace = Font.new("rbxasset://fonts/families/Montserrat.json", Enum.FontWeight.Bold, Enum.FontStyle.Normal)

        Window.NavTabBtns[1] = {btn = titleLabel}
        
        registerTranslation(titleLabel, "settings_title")
    end

    function Window:SelectTab(idx)
        Window.CloseDropdown()
        
        if toggleSettings then
            toggleSettings(false)
        end
        
        -- Resetar estilos do Tab antigo
        local prevTab = Window.Tabs[Window.ActiveTabIdx]
        if prevTab then
            tw(prevTab.Btn, {BackgroundTransparency = 1}, 0.15)
            tw(prevTab.Indicator, {BackgroundTransparency = 1}, 0.15)
            tw(prevTab.Lbl, {TextColor3 = Library.C.TEXT_DIM}, 0.15)
            tw(prevTab.Icon, {ImageColor3 = Library.C.TEXT_DIM}, 0.15)
            prevTab.Panel.Visible = false
        end

        Window.ActiveTabIdx = idx
        
        -- Aplicar estilos no novo Tab
        local curTab = Window.Tabs[idx]
        if curTab then
            tw(curTab.Btn, {BackgroundColor3 = Library.C.PANEL2, BackgroundTransparency = 0.9}, 0.15)
            tw(curTab.Indicator, {BackgroundTransparency = 0}, 0.15)
            tw(curTab.Lbl, {TextColor3 = Library.C.ACCENT}, 0.15)
            tw(curTab.Icon, {ImageColor3 = Library.C.ACCENT}, 0.15)
            curTab.Panel.Visible = true
        end

        rebuildTopTabs(idx)
        selectSubpage(idx, 1)
    end

    -- =============================================================================
    -- SECTION 6: COLUMN & ELEMENT ENGINE (AddToggle, AddSlider, AddDropdown, etc)
    -- =============================================================================
    local function createColumnRaw(parentFrame, colTitle, colIconId, width, height, posX, posY)
        local colW = width or 203
        local maxCardHeight = height or 372
        local headerHeight = 34

        local colFrame = Frame(parentFrame, UDim2.new(0, colW, 0, maxCardHeight), UDim2.new(0, posX or 10, 0, posY or 4), Library.C.CARD, 5)
        colFrame.ClipsDescendants = false
        Corner(colFrame, 8)
        local cardStroke = Stroke(colFrame, Library.C.BORDER, 1)

        -- Cabeçalho da coluna
        local hdr = Frame(colFrame, UDim2.new(1, 0, 0, 34), UDim2.new(0, 0, 0, 0), Library.C.PANEL, 6)
        CreateIcon(hdr, colIconId, UDim2.new(0, 14, 0, 14), UDim2.new(0, 10, 0.5, -7), Library.C.ACCENT, 7)
        local titLbl = Label(hdr, colTitle, UDim2.new(1, -38, 1, 0), UDim2.new(0, 30, 0, 0), Library.C.TEXT, 11, true, 7)
        titLbl.TextXAlignment = Enum.TextXAlignment.Left
        Frame(hdr, UDim2.new(1, 0, 0, 1), UDim2.new(0, 0, 1, -1), Library.C.BORDER, 7)

        -- Scroll interno
        local scroll = Instance.new("ScrollingFrame")
        scroll.Size = UDim2.new(1, 0, 1, -headerHeight)
        scroll.Position = UDim2.new(0, 0, 0, headerHeight)
        scroll.BackgroundTransparency = 1
        scroll.ScrollBarThickness = 2
        scroll.ScrollBarImageColor3 = Library.C.ACCENT
        scroll.ScrollBarImageTransparency = 0.5
        scroll.BorderSizePixel = 0
        scroll.ZIndex = 6
        scroll.Parent = colFrame

        local scrollLayout = Instance.new("UIListLayout")
        scrollLayout.Padding = UDim.new(0, 0)
        scrollLayout.SortOrder = Enum.SortOrder.LayoutOrder
        scrollLayout.Parent = scroll

        local scrollPadding = Instance.new("UIPadding")
        scrollPadding.PaddingTop = UDim.new(0, 4)
        scrollPadding.PaddingBottom = UDim.new(0, 4)
        scrollPadding.PaddingLeft = UDim.new(0, 4)
        scrollPadding.PaddingRight = UDim.new(0, 6)
        scrollPadding.Parent = scroll

        scrollLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
            local contentHeight = scrollLayout.AbsoluteContentSize.Y
            local neededHeight = contentHeight + headerHeight + 8
            
            if neededHeight < maxCardHeight then
                colFrame.Size = UDim2.new(0, colW, 0, neededHeight)
                scroll.CanvasSize = UDim2.new(0, 0, 0, 0)
                scroll.ScrollingEnabled = false
            else
                colFrame.Size = UDim2.new(0, colW, 0, maxCardHeight)
                scroll.CanvasSize = UDim2.new(0, 0, 0, contentHeight + 8)
                scroll.ScrollingEnabled = true
            end
        end)

        local colObj = {
            Scroll = scroll,
            Frame = colFrame,
            HeaderLabel = titLbl
        }

        -- ── ELEMENTOS INTERATIVOS ──
        
        -- TOGGLE
        function colObj:AddToggle(toggleLabel, defaultOn, callback, flag)
            local state = defaultOn or false
            
            if flag then
                Library.DefaultValues[flag] = state
                Library.Flags[flag] = state
            end

            local row = Frame(scroll, UDim2.new(1, 0, 0, 32), UDim2.new(0, 0, 0, 0), Library.C.CARD, 7)
            Corner(row, 6)

            local hoverBg = Frame(row, UDim2.new(1, 0, 1, 0), UDim2.new(0, 0, 0, 0), Library.C.PANEL, 7)
            hoverBg.BackgroundTransparency = 1
            Corner(hoverBg, 6)
            local hoverGrad = Instance.new("UIGradient")
            hoverGrad.Transparency = NumberSequence.new({
                NumberSequenceKeypoint.new(0, 1),
                NumberSequenceKeypoint.new(0.1, 0),
                NumberSequenceKeypoint.new(0.9, 0),
                NumberSequenceKeypoint.new(1, 1)
            })
            hoverGrad.Parent = hoverBg

            local sep = Frame(row, UDim2.new(1, -24, 0, 1), UDim2.new(0, 12, 1, -1), Library.C.BORDER, 8)
            sep.BackgroundTransparency = 0.7

            local lbl = Label(row, toggleLabel, UDim2.new(1, -55, 1, 0), UDim2.new(0, 12, 0, 0), Library.C.TEXT_DIM, 11, false, 8)
            lbl.TextXAlignment = Enum.TextXAlignment.Left

            local track = Frame(row, UDim2.new(0, 32, 0, 16), UDim2.new(1, -44, 0.5, -8), state and Library.C.ON or Library.C.OFF, 8)
            Corner(track, 99)
            
            local trackGrad = addThemeGradient(track)
            trackGrad.Enabled = state

            local knob = Frame(track, UDim2.new(0, 12, 0, 12), UDim2.new(0, state and 18 or 2, 0.5, -6), Color3.fromRGB(255, 255, 255), 9)
            Corner(knob, 99)

            local toggleBtn = Button(row, "", UDim2.new(1, 0, 1, 0), UDim2.new(0, 0, 0, 0), Color3.fromRGB(0,0,0), Library.C.TEXT, 0, 10)
            toggleBtn.BackgroundTransparency = 1

            local function updateState(newState, skipCallback)
                state = newState
                if flag then Library.Flags[flag] = state end
                trackGrad.Enabled = state
                tw(track, {BackgroundColor3 = state and Library.C.ON or Library.C.OFF}, 0.15)
                tw(knob, {Position = UDim2.new(0, state and 18 or 2, 0.5, -6)}, 0.15)
                if callback and not skipCallback then callback(state) end
                if not skipCallback then saveConfigSilent() end
            end

            toggleBtn.MouseButton1Click:Connect(function()
                updateState(not state)
            end)

            row.MouseEnter:Connect(function() tw(hoverBg, {BackgroundTransparency = 0}, 0.15) end)
            row.MouseLeave:Connect(function() tw(hoverBg, {BackgroundTransparency = 1}, 0.15) end)

            local elem = {
                Type = "Toggle",
                Label = lbl,
                Get = function() return state end,
                Set = function(self, val, skipCallback) updateState(val, skipCallback) end
            }

            if flag then Library.Elements[flag] = elem end
            return elem
        end

        -- SLIDER
        function colObj:AddSlider(sliderLabel, minV, maxV, defaultV, suffix, decimals, callback, flag)
            local value = defaultV or minV
            local dec = decimals or 0
            local suf = suffix or ""
            local draggingSlider = false

            if flag then
                Library.DefaultValues[flag] = value
                Library.Flags[flag] = value
            end

            local row = Frame(scroll, UDim2.new(1, 0, 0, 48), UDim2.new(0, 0, 0, 0), Library.C.CARD, 7)
            Corner(row, 6)

            local hoverBg = Frame(row, UDim2.new(1, 0, 1, 0), UDim2.new(0, 0, 0, 0), Library.C.PANEL, 7)
            hoverBg.BackgroundTransparency = 1
            Corner(hoverBg, 6)
            local hoverGrad = Instance.new("UIGradient")
            hoverGrad.Transparency = NumberSequence.new({
                NumberSequenceKeypoint.new(0, 1),
                NumberSequenceKeypoint.new(0.1, 0),
                NumberSequenceKeypoint.new(0.9, 0),
                NumberSequenceKeypoint.new(1, 1)
            })
            hoverGrad.Parent = hoverBg

            local sep = Frame(row, UDim2.new(1, -24, 0, 1), UDim2.new(0, 12, 1, -1), Library.C.BORDER, 8)
            sep.BackgroundTransparency = 0.7

            local lbl = Label(row, sliderLabel, UDim2.new(0.6, 0, 0, 16), UDim2.new(0, 12, 0, 6), Library.C.TEXT_DIM, 11, false, 8)
            lbl.TextXAlignment = Enum.TextXAlignment.Left

            local valLbl = Label(row, tostring(value) .. suf, UDim2.new(0.4, -12, 0, 16), UDim2.new(0.6, 0, 0, 6), Library.C.ACCENT, 11, true, 8)
            valLbl.TextXAlignment = Enum.TextXAlignment.Right

            local trackBg = Frame(row, UDim2.new(1, -24, 0, 3), UDim2.new(0, 12, 0, 28), Library.C.PANEL3, 8)
            Corner(trackBg, 99)

            local frac = (value - minV) / (maxV - minV)
            local fill = Frame(trackBg, UDim2.new(frac, 0, 1, 0), UDim2.new(0, 0, 0, 0), Library.C.ACCENT, 9)
            Corner(fill, 99)
            addThemeGradient(fill)

            local thumb = Frame(trackBg, UDim2.new(0, 8, 0, 8), UDim2.new(frac, 0, 0.5, 0), Library.C.ACCENT, 10)
            thumb.AnchorPoint = Vector2.new(0.5, 0.5)
            Corner(thumb, 99)

            local hit = Button(row, "", UDim2.new(1, -24, 0, 20), UDim2.new(0, 12, 0, 20), Color3.fromRGB(0,0,0), Library.C.TEXT, 0, 11)
            hit.BackgroundTransparency = 1

            local function setVal(mouseX)
                local abs = trackBg.AbsolutePosition.X
                local sz  = trackBg.AbsoluteSize.X
                local rel = math.clamp((mouseX - abs) / sz, 0, 1)
                value = minV + (maxV - minV) * rel
                value = math.floor(value * 10^dec + 0.5) / 10^dec
                
                if flag then Library.Flags[flag] = value end
                local f2 = (value - minV)/(maxV - minV)
                fill.Size = UDim2.new(f2, 0, 1, 0)
                thumb.Position = UDim2.new(f2, 0, 0.5, 0)
                valLbl.Text = tostring(value) .. suf
                if callback then callback(value) end
                saveConfigSilent()
            end

            local function setValDirect(newVal, skipCallback)
                value = math.clamp(newVal, minV, maxV)
                value = math.floor(value * 10^dec + 0.5) / 10^dec
                if flag then Library.Flags[flag] = value end
                local f2 = (value - minV)/(maxV - minV)
                fill.Size = UDim2.new(f2, 0, 1, 0)
                thumb.Position = UDim2.new(f2, 0, 0.5, 0)
                valLbl.Text = tostring(value) .. suf
                if callback and not skipCallback then callback(value) end
                if not skipCallback then saveConfigSilent() end
            end

            hit.MouseButton1Down:Connect(function()
                draggingSlider = true
                setVal(UIS:GetMouseLocation().X)
            end)

            local sliderDragConn = UIS.InputChanged:Connect(function(inp)
                if draggingSlider and inp.UserInputType == Enum.UserInputType.MouseMovement then
                    setVal(UIS:GetMouseLocation().X)
                end
            end)

            local sliderEndConn = UIS.InputEnded:Connect(function(inp)
                if inp.UserInputType == Enum.UserInputType.MouseButton1 then
                    draggingSlider = false
                end
            end)

            row.MouseEnter:Connect(function() tw(hoverBg, {BackgroundTransparency = 0}, 0.15) end)
            row.MouseLeave:Connect(function() tw(hoverBg, {BackgroundTransparency = 1}, 0.15) end)

            local elem = {
                Type = "Slider",
                Label = lbl,
                Get = function() return value end,
                Set = function(self, val, skipCallback) setValDirect(val, skipCallback) end,
                Connections = {sliderDragConn, sliderEndConn}
            }

            if flag then Library.Elements[flag] = elem end
            return elem
        end

        -- DROPDOWN
        function colObj:AddDropdown(dropdownLabel, options, defaultIdx, callback, flag)
            local selectedIdx = defaultIdx or 1
            local opened = false
            local dropFrame = nil
            local dropOverlay = nil
            local scrollConn = nil

            if flag then
                Library.DefaultValues[flag] = selectedIdx
                Library.Flags[flag] = selectedIdx
            end

            local row = Frame(scroll, UDim2.new(1, 0, 0, 48), UDim2.new(0, 0, 0, 0), Library.C.CARD, 7)
            Corner(row, 6)

            local hoverBg = Frame(row, UDim2.new(1, 0, 1, 0), UDim2.new(0, 0, 0, 0), Library.C.PANEL, 7)
            hoverBg.BackgroundTransparency = 1
            Corner(hoverBg, 6)
            local hoverGrad = Instance.new("UIGradient")
            hoverGrad.Transparency = NumberSequence.new({
                NumberSequenceKeypoint.new(0, 1),
                NumberSequenceKeypoint.new(0.1, 0),
                NumberSequenceKeypoint.new(0.9, 0),
                NumberSequenceKeypoint.new(1, 1)
            })
            hoverGrad.Parent = hoverBg

            local sep = Frame(row, UDim2.new(1, -24, 0, 1), UDim2.new(0, 12, 1, -1), Library.C.BORDER, 8)
            sep.BackgroundTransparency = 0.7

            local lbl = Label(row, dropdownLabel, UDim2.new(1, -24, 0, 12), UDim2.new(0, 12, 0, 4), Library.C.TEXT_DIM, 10, false, 8)
            lbl.TextXAlignment = Enum.TextXAlignment.Left

            local dropBtn = Button(row, "  " .. (options[selectedIdx] or "None"), UDim2.new(1, -24, 0, 24), UDim2.new(0, 12, 0, 18),
                Library.C.PANEL3, Library.C.TEXT, 11, 8)
            Corner(dropBtn, 5)
            local dStroke = Stroke(dropBtn, Library.C.BORDER, 1)
            dropBtn.TextXAlignment = Enum.TextXAlignment.Left

            local arrow = CreateIcon(dropBtn, "rbxassetid://10709790948", UDim2.new(0, 12, 0, 12), UDim2.new(1, -20, 0.5, -6), Library.C.TEXT_DIM, 9)

            dropBtn.MouseEnter:Connect(function() tw(dStroke, {Color = Library.C.BORDER_H}, 0.15) end)
            dropBtn.MouseLeave:Connect(function() if not opened then tw(dStroke, {Color = Library.C.BORDER}, 0.15) end end)

            local function close()
                opened = false
                if scrollConn then scrollConn:Disconnect(); scrollConn = nil end
                if dropOverlay then dropOverlay:Destroy(); dropOverlay = nil end
                if dropFrame then
                    local fToDestroy = dropFrame
                    dropFrame = nil
                    local dropWidth = dropBtn.AbsoluteSize.X / finalScale
                    tw(fToDestroy, {Size = UDim2.new(0, dropWidth, 0, 0)}, 0.12)
                    task.delay(0.12, function() fToDestroy:Destroy() end)
                end
                row.ZIndex = 7
                tw(dStroke, {Color = Library.C.BORDER}, 0.15)
                if Window.OpenDropdown == close then Window.OpenDropdown = nil end
            end

            local function setValDirect(newIdx, skipCallback)
                if not options[newIdx] then return end
                selectedIdx = newIdx
                if flag then Library.Flags[flag] = selectedIdx end
                dropBtn.Text = "  " .. options[selectedIdx]
                if callback and not skipCallback then callback(selectedIdx, options[selectedIdx]) end
                if not skipCallback then saveConfigSilent() end
            end

            dropBtn.MouseButton1Click:Connect(function()
                if opened then close(); return end
                Window.CloseDropdown()

                opened = true
                Window.OpenDropdown = close
                row.ZIndex = 50
                tw(dStroke, {Color = Library.C.ACCENT}, 0.15)

                dropOverlay = Instance.new("TextButton")
                dropOverlay.Size = UDim2.new(1, 0, 1, 0)
                dropOverlay.Position = UDim2.new(0, 0, 0, 0)
                dropOverlay.BackgroundTransparency = 1
                dropOverlay.Text = ""
                dropOverlay.ZIndex = 99
                dropOverlay.Parent = Main
                dropOverlay.MouseButton1Click:Connect(close)

                local relativeX = (dropBtn.AbsolutePosition.X - Main.AbsolutePosition.X) / finalScale
                local relativeY = (dropBtn.AbsolutePosition.Y - Main.AbsolutePosition.Y) / finalScale
                local dropWidth = dropBtn.AbsoluteSize.X / finalScale
                local frameHeight = #options * 26 + 6

                dropFrame = Frame(Main, UDim2.new(0, dropWidth, 0, 0), UDim2.new(0, relativeX, 0, relativeY + 24), Library.C.PANEL3, 100)
                dropFrame.ClipsDescendants = true
                Corner(dropFrame, 5)
                Stroke(dropFrame, Library.C.BORDER_H, 1)

                local dl = Instance.new("UIListLayout")
                dl.Padding = UDim.new(0, 0)
                dl.Parent = dropFrame

                local dp = Instance.new("UIPadding")
                dp.PaddingTop = UDim.new(0, 3)
                dp.Parent = dropFrame

                for i, opt in ipairs(options) do
                    local optBtn = Button(dropFrame, "  " .. opt, UDim2.new(1, 0, 0, 26), UDim2.new(0, 0, 0, 0),
                        Library.C.PANEL3, i == selectedIdx and Library.C.ACCENT or Library.C.TEXT_DIM, 11, 101)
                    optBtn.TextXAlignment = Enum.TextXAlignment.Left
                    if i == selectedIdx then optBtn.BackgroundColor3 = Library.C.PANEL2 end

                    optBtn.MouseEnter:Connect(function() tw(optBtn, {BackgroundColor3 = Library.C.PANEL2}, 0.15) end)
                    optBtn.MouseLeave:Connect(function()
                        tw(optBtn, {BackgroundColor3 = i == selectedIdx and Library.C.PANEL2 or Library.C.PANEL3}, 0.15)
                    end)

                    optBtn.MouseButton1Click:Connect(function()
                        setValDirect(i)
                        close()
                    end)
                end

                tw(dropFrame, {Size = UDim2.new(0, dropWidth, 0, frameHeight)}, 0.15)
                scrollConn = scroll:GetPropertyChangedSignal("CanvasPosition"):Connect(close)
            end)

            row.MouseEnter:Connect(function() tw(hoverBg, {BackgroundTransparency = 0}, 0.15) end)
            row.MouseLeave:Connect(function() tw(hoverBg, {BackgroundTransparency = 1}, 0.15) end)

            local elem = {
                Type = "Dropdown",
                Label = lbl,
                Btn = dropBtn,
                Get = function() return selectedIdx end,
                Set = function(self, val, skipCallback) setValDirect(val, skipCallback) end,
                SetOptions = function(self, newOptions)
                    options = newOptions
                    selectedIdx = math.clamp(selectedIdx, 1, #options)
                    dropBtn.Text = "  " .. (options[selectedIdx] or "None")
                end
            }

            if flag then Library.Elements[flag] = elem end
            return elem
        end

        -- KEYBIND
        function colObj:AddKeybind(keybindLabel, defaultKey, callback, flag)
            local currentKey = defaultKey or "None"
            local listening = false

            if flag then
                local defaultName = (typeof(defaultKey) == "EnumItem") and defaultKey.Name or tostring(defaultKey)
                Library.DefaultValues[flag] = defaultName
                Library.Flags[flag] = defaultName
            end

            local row = Frame(scroll, UDim2.new(1, 0, 0, 32), UDim2.new(0, 0, 0, 0), Library.C.CARD, 7)
            Corner(row, 6)

            local hoverBg = Frame(row, UDim2.new(1, 0, 1, 0), UDim2.new(0, 0, 0, 0), Library.C.PANEL, 7)
            hoverBg.BackgroundTransparency = 1
            Corner(hoverBg, 6)
            local hoverGrad = Instance.new("UIGradient")
            hoverGrad.Transparency = NumberSequence.new({
                NumberSequenceKeypoint.new(0, 1),
                NumberSequenceKeypoint.new(0.1, 0),
                NumberSequenceKeypoint.new(0.9, 0),
                NumberSequenceKeypoint.new(1, 1)
            })
            hoverGrad.Parent = hoverBg

            local sep = Frame(row, UDim2.new(1, -24, 0, 1), UDim2.new(0, 12, 1, -1), Library.C.BORDER, 8)
            sep.BackgroundTransparency = 0.7

            local lbl = Label(row, keybindLabel, UDim2.new(0.6, 0, 1, 0), UDim2.new(0, 12, 0, 0), Library.C.TEXT_DIM, 11, false, 8)
            lbl.TextXAlignment = Enum.TextXAlignment.Left

            local displayKey = (typeof(currentKey) == "EnumItem") and currentKey.Name or tostring(currentKey)
            local keyBtn = Button(row, displayKey, UDim2.new(0, 48, 0, 20), UDim2.new(1, -60, 0.5, -10),
                Library.C.PANEL3, Library.C.TEXT, 11, 8)
            Corner(keyBtn, 4)
            local kStroke = Stroke(keyBtn, Library.C.BORDER, 1)

            local function updateKey(newKey, skipCallback)
                local keyName = (typeof(newKey) == "EnumItem") and newKey.Name or tostring(newKey)
                currentKey = newKey
                if flag then Library.Flags[flag] = keyName end
                
                -- Encurtar nome se necessário
                local displayName = keyName:sub(1, 4):upper()
                if keyName == "Insert" then displayName = "INS" end
                keyBtn.Text = displayName
                
                tw(keyBtn, {TextColor3 = Library.C.TEXT}, 0.15)
                tw(kStroke, {Color = Library.C.BORDER}, 0.15)
                if callback and not skipCallback then callback(newKey) end
                if not skipCallback then saveConfigSilent() end
            end

            keyBtn.MouseButton1Click:Connect(function()
                listening = true
                keyBtn.Text = "..."
                tw(keyBtn, {TextColor3 = Library.C.ACCENT}, 0.15)
                tw(kStroke, {Color = Library.C.ACCENT}, 0.15)
            end)

            local keyBindInputConn = UIS.InputBegan:Connect(function(inp, gp)
                if not listening then return end
                if inp.UserInputType == Enum.UserInputType.Keyboard then
                    listening = false
                    updateKey(inp.KeyCode)
                end
            end)

            row.MouseEnter:Connect(function() tw(hoverBg, {BackgroundTransparency = 0}, 0.15) end)
            row.MouseLeave:Connect(function() tw(hoverBg, {BackgroundTransparency = 1}, 0.15) end)

            local elem = {
                Type = "Keybind",
                Label = lbl,
                Get = function()
                    if typeof(currentKey) == "EnumItem" then
                        return currentKey.Name
                    end
                    return tostring(currentKey)
                end,
                Set = function(self, val, skipCallback)
                    local newKey = Enum.KeyCode[val] or val
                    updateKey(newKey, skipCallback)
                end,
                Connections = {keyBindInputConn}
            }

            if flag then Library.Elements[flag] = elem end
            return elem
        end

        -- BUTTON
        function colObj:AddButton(btnLabel, callback, color)
            local row = Frame(scroll, UDim2.new(1, 0, 0, 32), UDim2.new(0, 0, 0, 0), Library.C.CARD, 6)
            Corner(row, 6)
            local btnStroke = Stroke(row, Library.C.BORDER, 1)

            local textColor = color or Library.C.TEXT
            local btn = Button(row, btnLabel, UDim2.new(1, 0, 1, 0), UDim2.new(0, 0, 0, 0), Color3.fromRGB(0,0,0), textColor, 11, 7)
            btn.BackgroundTransparency = 1

            local function updateButtonText(newText)
                btn.Text = newText
            end

            btn.MouseEnter:Connect(function()
                if color == Library.C.RED then
                    tw(row, {BackgroundColor3 = Library.C.RED}, 0.15)
                    tw(btn, {TextColor3 = Color3.fromRGB(255, 255, 255)}, 0.15)
                    tw(btnStroke, {Transparency = 1}, 0.15)
                else
                    tw(row, {BackgroundColor3 = Library.C.PANEL}, 0.15)
                    tw(btn, {TextColor3 = Library.C.TEXT}, 0.15)
                end
            end)
            btn.MouseLeave:Connect(function()
                if color == Library.C.RED then
                    tw(row, {BackgroundColor3 = Library.C.CARD}, 0.15)
                    tw(btn, {TextColor3 = Library.C.RED}, 0.15)
                    tw(btnStroke, {Transparency = 0}, 0.15)
                else
                    tw(row, {BackgroundColor3 = Library.C.CARD}, 0.15)
                    tw(btn, {TextColor3 = textColor}, 0.15)
                end
            end)

            btn.MouseButton1Click:Connect(function()
                if callback then callback() end
            end)

            return {
                Frame = row,
                Btn = btn,
                SetText = updateButtonText
            }
        end

        -- LABEL VALUE (Informações tipo chave-valor)
        function colObj:AddLabelValue(keyText, initialValue)
            local row = Frame(scroll, UDim2.new(1, 0, 0, 24), UDim2.new(0, 0, 0, 0), Library.C.CARD, 6)
            Corner(row, 6)
            local sep = Frame(row, UDim2.new(1, -24, 0, 1), UDim2.new(0, 12, 1, -1), Library.C.BORDER, 8)
            sep.BackgroundTransparency = 0.7

            local ikey = Label(row, keyText, UDim2.new(0.5, 0, 1, 0), UDim2.new(0, 12, 0, 0), Library.C.TEXT_DIM, 11, false, 7)
            ikey.TextXAlignment = Enum.TextXAlignment.Left

            local ival = Label(row, initialValue, UDim2.new(0.5, -12, 1, 0), UDim2.new(0.5, 0, 0, 0), Library.C.TEXT, 11, true, 7)
            ival.TextXAlignment = Enum.TextXAlignment.Right

            row.MouseEnter:Connect(function() tw(row, {BackgroundColor3 = Library.C.PANEL}, 0.15) end)
            row.MouseLeave:Connect(function() tw(row, {BackgroundColor3 = Library.C.CARD}, 0.15) end)

            return {
                Frame = row,
                KeyLabel = ikey,
                ValLabel = ival,
                Set = function(self, newValue)
                    ival.Text = newValue
                end,
                SetColor = function(self, color)
                    ival.TextColor3 = color
                end,
                SetKey = function(self, newKey)
                    ikey.Text = newKey
                end
            }
        end

        -- RADIO LIST (Presets / Rádio do Quick Settings)
        function colObj:AddRadioList(radioOptions, defaultIdx, callback, flag)
            local selectedIdx = defaultIdx or 1
            local itemObjects = {}

            if flag then
                Library.DefaultValues[flag] = selectedIdx
                Library.Flags[flag] = selectedIdx
            end

            local function updateSelection(newIdx, skipCallback)
                selectedIdx = newIdx
                if flag then Library.Flags[flag] = selectedIdx end
                for i, itemData in ipairs(itemObjects) do
                    local active = (i == newIdx)
                    itemData.img.Image = active and "rbxassetid://10709797837" or "rbxassetid://10709798174"
                    tw(itemData.img, {ImageColor3 = active and Library.C.ACCENT or Library.C.TEXT_DIM}, 0.15)
                    tw(itemData.lbl, {TextColor3 = active and Library.C.TEXT or Library.C.TEXT_DIM}, 0.15)
                end
                if callback and not skipCallback then callback(selectedIdx, radioOptions[selectedIdx]) end
                if not skipCallback then saveConfigSilent() end
            end

            for i, name in ipairs(radioOptions) do
                local row = Frame(scroll, UDim2.new(1, 0, 0, 26), UDim2.new(0, 0, 0, 0), Library.C.CARD, 7)
                Corner(row, 6)

                local hoverBg = Frame(row, UDim2.new(1, 0, 1, 0), UDim2.new(0, 0, 0, 0), Library.C.PANEL, 7)
                hoverBg.BackgroundTransparency = 1
                Corner(hoverBg, 6)
                local hoverGrad = Instance.new("UIGradient")
                hoverGrad.Transparency = NumberSequence.new({
                    NumberSequenceKeypoint.new(0, 1),
                    NumberSequenceKeypoint.new(0.1, 0),
                    NumberSequenceKeypoint.new(0.9, 0),
                    NumberSequenceKeypoint.new(1, 1)
                })
                hoverGrad.Parent = hoverBg

                local sep = Frame(row, UDim2.new(1, -20, 0, 1), UDim2.new(0, 10, 1, -1), Library.C.BORDER, 8)
                sep.BackgroundTransparency = 0.7

                local plbl = Label(row, name, UDim2.new(1, -40, 1, 0), UDim2.new(0, 12, 0, 0), Library.C.TEXT_DIM, 11, false, 8)
                plbl.TextXAlignment = Enum.TextXAlignment.Left

                local radioImg = CreateIcon(row, "rbxassetid://10709798174", UDim2.new(0, 14, 0, 14), UDim2.new(1, -26, 0.5, -7), Library.C.TEXT_DIM, 8)
                
                table.insert(itemObjects, {lbl = plbl, img = radioImg})

                local clickBtn = Button(row, "", UDim2.new(1, 0, 1, 0), UDim2.new(0, 0, 0, 0), Color3.fromRGB(0,0,0), Library.C.TEXT, 0, 10)
                clickBtn.BackgroundTransparency = 1
                
                clickBtn.MouseButton1Click:Connect(function()
                    updateSelection(i)
                end)

                row.MouseEnter:Connect(function() tw(hoverBg, {BackgroundTransparency = 0}, 0.15) end)
                row.MouseLeave:Connect(function() tw(hoverBg, {BackgroundTransparency = 1}, 0.15) end)
            end

            updateSelection(selectedIdx, true)

            local elem = {
                Type = "RadioList",
                Get = function() return selectedIdx end,
                Set = function(self, val, skipCallback) updateSelection(val, skipCallback) end
            }

            if flag then Library.Elements[flag] = elem end
            return elem
        end

        -- ADD CUSTOM ROW
        function colObj:AddCustomRow(height)
            local row = Frame(scroll, UDim2.new(1, 0, 0, height or 32), UDim2.new(0, 0, 0, 0), Library.C.CARD, 7)
            Corner(row, 6)
            local sep = Frame(row, UDim2.new(1, -24, 0, 1), UDim2.new(0, 12, 1, -1), Library.C.BORDER, 8)
            sep.BackgroundTransparency = 0.7

            row.MouseEnter:Connect(function() tw(row, {BackgroundColor3 = Library.C.PANEL}, 0.15) end)
            row.MouseLeave:Connect(function() tw(row, {BackgroundColor3 = Library.C.CARD}, 0.15) end)
            
            return row
        end

        return colObj
    end

    function Window:CreateTab(name, iconId)
        local tabIdx = #Window.Tabs + 1
        
        local btn = Button(SidebarList, "", UDim2.new(1, -16, 0, 36), UDim2.new(0, 0, 0, 0),
            Color3.fromRGB(0,0,0), Library.C.TEXT_DIM, 12, 4)
        btn.BackgroundTransparency = 1
        btn.LayoutOrder = tabIdx
        Corner(btn, 6)

        local indicator = Frame(btn, UDim2.new(0, 3, 0.55, 0), UDim2.new(0, -8, 0.225, 0), Color3.fromRGB(255,255,255), 5)
        indicator.BackgroundTransparency = 1
        Corner(indicator, 99)
        addThemeGradient(indicator)

        local icon = CreateIcon(btn, iconId, UDim2.new(0, 16, 0, 16), UDim2.new(0, 12, 0.5, -8), Library.C.TEXT_DIM, 5)
        local lbl = Label(btn, name, UDim2.new(1, -40, 1, 0), UDim2.new(0, 36, 0, 0), Library.C.TEXT_DIM, 11, false, 5)
        lbl.TextXAlignment = Enum.TextXAlignment.Left

        btn.MouseEnter:Connect(function()
            if Window.ActiveTabIdx ~= tabIdx then
                tw(btn, {BackgroundColor3 = Color3.fromRGB(255, 255, 255), BackgroundTransparency = 0.95}, 0.15)
                tw(lbl, {TextColor3 = Library.C.TEXT}, 0.15)
                tw(icon, {ImageColor3 = Library.C.TEXT}, 0.15)
            end
        end)
        btn.MouseLeave:Connect(function()
            if Window.ActiveTabIdx ~= tabIdx then
                tw(btn, {BackgroundTransparency = 1}, 0.15)
                tw(lbl, {TextColor3 = Library.C.TEXT_DIM}, 0.15)
                tw(icon, {ImageColor3 = Library.C.TEXT_DIM}, 0.15)
            end
        end)
        btn.MouseButton1Click:Connect(function()
            Window:SelectTab(tabIdx)
        end)

        local TabPanel = Frame(ContentArea, UDim2.new(1, 0, 1, -44), UDim2.new(0, 0, 0, 0), Library.C.BG, 4)
        TabPanel.Visible = false

        local tabObj = {
            Btn = btn,
            Indicator = indicator,
            Icon = icon,
            Lbl = lbl,
            Panel = TabPanel,
            SubpageNames = {},
            SubpageFrames = {},
        }
        
        Window.Tabs[tabIdx] = tabObj

        -- Definir função de criar subpágina
        function tabObj:CreateSubpage(subName)
            local spFrame = Instance.new("Frame")
            spFrame.Size = UDim2.new(1, 0, 1, 0)
            spFrame.Position = UDim2.new(0, 0, 0, 0)
            spFrame.BackgroundTransparency = 1
            spFrame.BorderSizePixel = 0
            spFrame.ZIndex = 4
            spFrame.Visible = false
            spFrame.Parent = TabPanel

            table.insert(tabObj.SubpageNames, subName)
            table.insert(tabObj.SubpageFrames, spFrame)

            local subpageObj = {}
            
            function subpageObj:CreateColumn(colTitle, colIconId, width, height)
                local colW = width or 203
                local colCount = #spFrame:GetChildren()
                local defaultX = 10 + colCount * (colW + 10)
                return createColumnRaw(spFrame, colTitle, colIconId, colW, height or 372, defaultX, 4)
            end

            return subpageObj
        end

        return tabObj
    end


    ContentArea.ClipsDescendants = true

    -- =============================================================================
    -- SECTION 7: SETTINGS & PERSONALIZATION CARD
    -- =============================================================================
    local settingsPanel = Frame(ContentArea, UDim2.new(1, 0, 1, -44), UDim2.new(1, 0, 0, 0), Library.C.BG, 12)
    settingsPanel.Visible = false
    settingsPanel.ClipsDescendants = true
    Corner(settingsPanel, 10)

    -- ────────────────────────────────────────────────────────
    -- COLUNA ESQUERDA: PERSONALIZAÇÃO (Aparência & Atalhos)
    -- ────────────────────────────────────────────────────────
    local personalCard = Frame(settingsPanel, UDim2.new(0, 310, 0, 356), UDim2.new(0, 10, 0, 10), Library.C.CARD, 13)
    Corner(personalCard, 8)
    local personalStroke = Stroke(personalCard, Library.C.BORDER, 1)

    local personalHdr = Frame(personalCard, UDim2.new(1, 0, 0, 38), UDim2.new(0, 0, 0, 0), Color3.fromRGB(0,0,0), 14)
    personalHdr.BackgroundTransparency = 1
    local personalIcon = CreateIcon(personalHdr, "rbxassetid://10747383470", UDim2.new(0, 14, 0, 14), UDim2.new(0, 12, 0.5, -7), Library.C.ACCENT, 15)
    addThemeGradient(personalIcon)
    local personalTitle = Label(personalHdr, "Appearance & Keybind", UDim2.new(1, -38, 1, 0), UDim2.new(0, 30, 0, 0), Library.C.TEXT, 11, true, 15)
    personalTitle.TextXAlignment = Enum.TextXAlignment.Left
    registerTranslation(personalTitle, "appearance_col")
    
    local personalDiv = Frame(personalCard, UDim2.new(1, -24, 0, 1), UDim2.new(0, 12, 0, 38), Library.C.BORDER, 14)
    personalDiv.BackgroundTransparency = 0.5

    local personalScroll = Instance.new("ScrollingFrame")
    personalScroll.Size = UDim2.new(1, 0, 1, -40)
    personalScroll.Position = UDim2.new(0, 0, 0, 40)
    personalScroll.BackgroundTransparency = 1
    personalScroll.BorderSizePixel = 0
    personalScroll.ScrollBarThickness = 0
    personalScroll.CanvasSize = UDim2.new(0, 0, 0, 0)
    personalScroll.ScrollingEnabled = false
    personalScroll.ZIndex = 14
    personalScroll.Parent = personalCard

    local personalLayout = Instance.new("UIListLayout")
    personalLayout.Padding = UDim.new(0, 0)
    personalLayout.SortOrder = Enum.SortOrder.LayoutOrder
    personalLayout.Parent = personalScroll

    local personalPadding = Instance.new("UIPadding")
    personalPadding.PaddingTop = UDim.new(0, 4)
    personalPadding.PaddingBottom = UDim.new(0, 4)
    personalPadding.PaddingLeft = UDim.new(0, 0)
    personalPadding.PaddingRight = UDim.new(0, 0)
    personalPadding.Parent = personalScroll

    -- 1. Toggle: Blur Effect
    local blurRow = Frame(personalScroll, UDim2.new(1, 0, 0, 44), UDim2.new(0, 0, 0, 0), Library.C.CARD, 15)
    blurRow.BackgroundTransparency = 1

    local blurHoverBg = Frame(blurRow, UDim2.new(1, 0, 1, 0), UDim2.new(0, 0, 0, 0), Library.C.PANEL, 15)
    blurHoverBg.BackgroundTransparency = 1
    Corner(blurHoverBg, 6)
    local blurHoverGrad = Instance.new("UIGradient")
    blurHoverGrad.Transparency = NumberSequence.new({
        NumberSequenceKeypoint.new(0, 1),
        NumberSequenceKeypoint.new(0.1, 0),
        NumberSequenceKeypoint.new(0.9, 0),
        NumberSequenceKeypoint.new(1, 1)
    })
    blurHoverGrad.Parent = blurHoverBg

    local blurIcon = CreateIcon(blurRow, "rbxassetid://10723346959", UDim2.new(0, 14, 0, 14), UDim2.new(0, 12, 0.5, -7), Library.C.ACCENT, 16)
    addThemeGradient(blurIcon)

    local blurLabel = Label(blurRow, "Blur Effect", UDim2.new(1, -80, 1, 0), UDim2.new(0, 36, 0, 0), Library.C.TEXT_DIM, 11, false, 16)
    blurLabel.TextXAlignment = Enum.TextXAlignment.Left
    registerTranslation(blurLabel, "blur_effect")

    local blurTrack = Frame(blurRow, UDim2.new(0, 36, 0, 18), UDim2.new(1, -48, 0.5, -9), blurEnabled and Library.C.ON or Library.C.OFF, 16)
    Corner(blurTrack, 99)
    local blurTrackGrad = addThemeGradient(blurTrack)
    blurTrackGrad.Enabled = blurEnabled
    local blurKnob = Frame(blurTrack, UDim2.new(0, 14, 0, 14), UDim2.new(0, blurEnabled and 20 or 2, 0.5, -7), Color3.fromRGB(255, 255, 255), 17)
    Corner(blurKnob, 99)

    local blurBtn = Button(blurRow, "", UDim2.new(1, 0, 1, 0), UDim2.new(0, 0, 0, 0), Color3.fromRGB(0,0,0), Library.C.TEXT, 0, 18)
    blurBtn.BackgroundTransparency = 1

    local function updateBlurState(state, skipCallback)
        blurEnabled = state
        Library.Flags["blur_effect"] = state
        blurTrackGrad.Enabled = state
        tw(blurTrack, {BackgroundColor3 = state and Library.C.ON or Library.C.OFF}, 0.15)
        tw(blurKnob, {Position = UDim2.new(0, state and 20 or 2, 0.5, -7)}, 0.15)
        updateBlur()
        if not skipCallback then saveConfigSilent() end
    end

    blurBtn.MouseButton1Click:Connect(function()
        updateBlurState(not blurEnabled)
    end)
    blurRow.MouseEnter:Connect(function() tw(blurHoverBg, {BackgroundTransparency = 0}, 0.15) end)
    blurRow.MouseLeave:Connect(function() tw(blurHoverBg, {BackgroundTransparency = 1}, 0.15) end)

    local blurSep = Frame(blurRow, UDim2.new(1, -24, 0, 1), UDim2.new(0, 12, 1, -1), Library.C.BORDER, 15)
    blurSep.BackgroundTransparency = 0.7

    local blurElem = {
        Type = "Toggle",
        Get = function() return blurEnabled end,
        Set = function(self, val, skipCallback) updateBlurState(val, skipCallback) end
    }
    Library.Elements["blur_effect"] = blurElem
    Library.DefaultValues["blur_effect"] = true
    Library.Flags["blur_effect"] = true

    -- 2. Dropdown: Menu Theme
    local themeRow = Frame(personalScroll, UDim2.new(1, 0, 0, 44), UDim2.new(0, 0, 0, 0), Library.C.CARD, 15)
    themeRow.BackgroundTransparency = 1

    local themeHoverBg = Frame(themeRow, UDim2.new(1, 0, 1, 0), UDim2.new(0, 0, 0, 0), Library.C.PANEL, 15)
    themeHoverBg.BackgroundTransparency = 1
    Corner(themeHoverBg, 6)
    local themeHoverGrad = Instance.new("UIGradient")
    themeHoverGrad.Transparency = NumberSequence.new({
        NumberSequenceKeypoint.new(0, 1),
        NumberSequenceKeypoint.new(0.1, 0),
        NumberSequenceKeypoint.new(0.9, 0),
        NumberSequenceKeypoint.new(1, 1)
    })
    themeHoverGrad.Parent = themeHoverBg

    local themeIcon = CreateIcon(themeRow, "rbxassetid://10709810948", UDim2.new(0, 14, 0, 14), UDim2.new(0, 12, 0.5, -7), Library.C.ACCENT, 16)
    addThemeGradient(themeIcon)

    local themeLabel = Label(themeRow, "Menu Theme", UDim2.new(1, -150, 1, 0), UDim2.new(0, 36, 0, 0), Library.C.TEXT_DIM, 11, false, 16)
    themeLabel.TextXAlignment = Enum.TextXAlignment.Left
    registerTranslation(themeLabel, "menu_theme")

    local themeBtn = Button(themeRow, "  " .. Window.CurrentThemeName, UDim2.new(0, 100, 0, 24), UDim2.new(1, -112, 0.5, -12), Library.C.PANEL3, Library.C.TEXT, 10, 16)
    Corner(themeBtn, 5)
    local themeBtnStroke = Stroke(themeBtn, Library.C.BORDER, 1)
    themeBtn.TextXAlignment = Enum.TextXAlignment.Left
    local themeArrow = CreateIcon(themeBtn, "rbxassetid://10709790948", UDim2.new(0, 12, 0, 12), UDim2.new(1, -18, 0.5, -6), Library.C.TEXT_DIM, 17)

    local themeOpened = false
    local themeDropFrame, themeDropOverlay, themeScrollConn

    local function closeThemeDrop()
        themeOpened = false
        if themeScrollConn then themeScrollConn:Disconnect(); themeScrollConn = nil end
        if themeDropOverlay then themeDropOverlay:Destroy(); themeDropOverlay = nil end
        if themeDropFrame then
            local fToDestroy = themeDropFrame
            themeDropFrame = nil
            local dropWidth = themeBtn.AbsoluteSize.X / finalScale
            tw(fToDestroy, {Size = UDim2.new(0, dropWidth, 0, 0)}, 0.12)
            task.delay(0.12, function() fToDestroy:Destroy() end)
        end
        tw(themeBtnStroke, {Color = Library.C.BORDER}, 0.15)
    end

    themeBtn.MouseButton1Click:Connect(function()
        if themeOpened then closeThemeDrop(); return end
        Window.CloseDropdown()
        themeOpened = true
        Window.OpenDropdown = closeThemeDrop
        tw(themeBtnStroke, {Color = Library.C.ACCENT}, 0.15)

        themeDropOverlay = Instance.new("TextButton")
        themeDropOverlay.Size = UDim2.new(1, 0, 1, 0)
        themeDropOverlay.Position = UDim2.new(0, 0, 0, 0)
        themeDropOverlay.BackgroundTransparency = 1
        themeDropOverlay.Text = ""
        themeDropOverlay.ZIndex = 99
        themeDropOverlay.Parent = Main
        themeDropOverlay.MouseButton1Click:Connect(closeThemeDrop)

        local relativeX = (themeBtn.AbsolutePosition.X - Main.AbsolutePosition.X) / finalScale
        local relativeY = (themeBtn.AbsolutePosition.Y - Main.AbsolutePosition.Y) / finalScale
        local dropWidth = themeBtn.AbsoluteSize.X / finalScale
        local themesList = {"Neon Lime", "Modern Blue", "Fury Red", "Sakura Pink"}
        local frameHeight = #themesList * 26 + 6

        themeDropFrame = Frame(Main, UDim2.new(0, dropWidth, 0, 0), UDim2.new(0, relativeX, 0, relativeY + 24), Library.C.PANEL3, 100)
        themeDropFrame.ClipsDescendants = true
        Corner(themeDropFrame, 5)
        Stroke(themeDropFrame, Library.C.BORDER_H, 1)

        local dl = Instance.new("UIListLayout")
        dl.Padding = UDim.new(0, 0)
        dl.Parent = themeDropFrame

        local dp = Instance.new("UIPadding")
        dp.PaddingTop = UDim.new(0, 3)
        dp.Parent = themeDropFrame

        for i, opt in ipairs(themesList) do
            local optBtn = Button(themeDropFrame, "  " .. opt, UDim2.new(1, 0, 0, 26), UDim2.new(0, 0, 0, 0),
                Library.C.PANEL3, opt == Window.CurrentThemeName and Library.C.ACCENT or Library.C.TEXT_DIM, 10, 101)
            optBtn.TextXAlignment = Enum.TextXAlignment.Left
            if opt == Window.CurrentThemeName then optBtn.BackgroundColor3 = Library.C.PANEL2 end

            optBtn.MouseEnter:Connect(function() tw(optBtn, {BackgroundColor3 = Library.C.PANEL2}, 0.15) end)
            optBtn.MouseLeave:Connect(function()
                tw(optBtn, {BackgroundColor3 = opt == Window.CurrentThemeName and Library.C.PANEL2 or Library.C.PANEL3}, 0.15)
            end)

            optBtn.MouseButton1Click:Connect(function()
                Window:SetTheme(opt)
                themeBtn.Text = "  " .. opt
                closeThemeDrop()
                saveConfigSilent()
            end)
        end

        tw(themeDropFrame, {Size = UDim2.new(0, dropWidth, 0, frameHeight)}, 0.15)
        themeScrollConn = personalScroll:GetPropertyChangedSignal("CanvasPosition"):Connect(closeThemeDrop)
    end)
    themeBtn.MouseEnter:Connect(function() tw(themeBtnStroke, {Color = Library.C.BORDER_H}, 0.15) end)
    themeBtn.MouseLeave:Connect(function() if not themeOpened then tw(themeBtnStroke, {Color = Library.C.BORDER}, 0.15) end end)
    themeRow.MouseEnter:Connect(function() tw(themeHoverBg, {BackgroundTransparency = 0}, 0.15) end)
    themeRow.MouseLeave:Connect(function() tw(themeHoverBg, {BackgroundTransparency = 1}, 0.15) end)

    local themeSep = Frame(themeRow, UDim2.new(1, -24, 0, 1), UDim2.new(0, 12, 1, -1), Library.C.BORDER, 15)
    themeSep.BackgroundTransparency = 0.7

    local themeElem = {
        Type = "Dropdown",
        Get = function() return Window.CurrentThemeName end,
        Set = function(self, val, skipCallback)
            if Library.Themes[val] then
                Window:SetTheme(val)
                themeBtn.Text = "  " .. val
                if not skipCallback then saveConfigSilent() end
            end
        end
    }
    Library.Elements["menu_theme"] = themeElem
    Library.DefaultValues["menu_theme"] = "Modern Blue"
    Library.Flags["menu_theme"] = "Modern Blue"

    -- 3. Slider: Menu Scale
    local scaleRow = Frame(personalScroll, UDim2.new(1, 0, 0, 44), UDim2.new(0, 0, 0, 0), Library.C.CARD, 15)
    scaleRow.BackgroundTransparency = 1
    
    local scaleHoverBg = Frame(scaleRow, UDim2.new(1, 0, 1, 0), UDim2.new(0, 0, 0, 0), Library.C.PANEL, 15)
    scaleHoverBg.BackgroundTransparency = 1
    Corner(scaleHoverBg, 6)
    local scaleHoverGrad = Instance.new("UIGradient")
    scaleHoverGrad.Transparency = NumberSequence.new({
        NumberSequenceKeypoint.new(0, 1),
        NumberSequenceKeypoint.new(0.1, 0),
        NumberSequenceKeypoint.new(0.9, 0),
        NumberSequenceKeypoint.new(1, 1)
    })
    scaleHoverGrad.Parent = scaleHoverBg

    local scaleIcon = CreateIcon(scaleRow, "rbxassetid://10723345749", UDim2.new(0, 14, 0, 14), UDim2.new(0, 12, 0.5, -7), Library.C.ACCENT, 16)
    addThemeGradient(scaleIcon)

    local scaleLabel = Label(scaleRow, "Menu Scale", UDim2.new(1, -170, 1, 0), UDim2.new(0, 36, 0, 0), Library.C.TEXT_DIM, 11, false, 16)
    scaleLabel.TextXAlignment = Enum.TextXAlignment.Left
    registerTranslation(scaleLabel, "menu_scale")

    local sliderContainer = Frame(scaleRow, UDim2.new(0, 90, 0, 20), UDim2.new(1, -114, 0.5, -10), Color3.fromRGB(0,0,0), 16)
    sliderContainer.BackgroundTransparency = 1

    local scaleTrackBg = Frame(sliderContainer, UDim2.new(1, 0, 0, 3), UDim2.new(0, 0, 0.5, -1), Library.C.PANEL3, 17)
    Corner(scaleTrackBg, 99)

    local scaleMin, scaleMax = 0.8, 1.2
    local currentScaleVal = menuScaleFactor or 1.0

    local scaleFrac = (currentScaleVal - scaleMin) / (scaleMax - scaleMin)
    local scaleFill = Frame(scaleTrackBg, UDim2.new(scaleFrac, 0, 1, 0), UDim2.new(0, 0, 0, 0), Library.C.ACCENT, 18)
    Corner(scaleFill, 99)
    addThemeGradient(scaleFill)

    local scaleThumb = Frame(scaleTrackBg, UDim2.new(0, 8, 0, 8), UDim2.new(scaleFrac, 0, 0.5, 0), Library.C.ACCENT, 19)
    scaleThumb.AnchorPoint = Vector2.new(0.5, 0.5)
    Corner(scaleThumb, 99)

    local scaleValLbl = Label(scaleRow, string.format("%d%%", math.round(currentScaleVal * 100)), UDim2.new(0, 32, 1, 0), UDim2.new(1, -44, 0, 0), Library.C.TEXT_DIM, 10, true, 16)
    scaleValLbl.TextXAlignment = Enum.TextXAlignment.Right

    local scaleDragging = false

    local function updateScaleSlider(mouseX)
        local abs = scaleTrackBg.AbsolutePosition.X
        local sz  = scaleTrackBg.AbsoluteSize.X
        if sz <= 0 then return end
        local rel = math.clamp((mouseX - abs) / sz, 0, 1)
        local val = scaleMin + (scaleMax - scaleMin) * rel
        val = math.round(val * 100) / 100
        
        currentScaleVal = val
        menuScaleFactor = val
        Library.Flags["menu_scale"] = val
        
        local f = (val - scaleMin) / (scaleMax - scaleMin)
        scaleFill.Size = UDim2.new(f, 0, 1, 0)
        scaleThumb.Position = UDim2.new(f, 0, 0.5, 0)
        scaleValLbl.Text = string.format("%d%%", math.round(val * 100))
        
        adjustScale()
        saveConfigSilent()
    end

    local scaleHit = Button(sliderContainer, "", UDim2.new(1, 0, 1, 0), UDim2.new(0, 0, 0, 0), Color3.fromRGB(0,0,0), Library.C.TEXT, 0, 20)
    scaleHit.BackgroundTransparency = 1

    scaleHit.MouseButton1Down:Connect(function()
        scaleDragging = true
        updateScaleSlider(UIS:GetMouseLocation().X)
    end)

    local scaleDragConn = UIS.InputChanged:Connect(function(inp)
        if scaleDragging and inp.UserInputType == Enum.UserInputType.MouseMovement then
            updateScaleSlider(UIS:GetMouseLocation().X)
        end
    end)

    local scaleEndConn = UIS.InputEnded:Connect(function(inp)
        if inp.UserInputType == Enum.UserInputType.MouseButton1 then
            scaleDragging = false
        end
    end)

    scaleRow.MouseEnter:Connect(function() tw(scaleHoverBg, {BackgroundTransparency = 0}, 0.15) end)
    scaleRow.MouseLeave:Connect(function() tw(scaleHoverBg, {BackgroundTransparency = 1}, 0.15) end)

    local scaleSep = Frame(scaleRow, UDim2.new(1, -24, 0, 1), UDim2.new(0, 12, 1, -1), Library.C.BORDER, 15)
    scaleSep.BackgroundTransparency = 0.7

    local scaleElem = {
        Type = "Slider",
        Get = function() return currentScaleVal end,
        Set = function(self, val, skipCallback)
            val = math.clamp(val, scaleMin, scaleMax)
            currentScaleVal = val
            menuScaleFactor = val
            Library.Flags["menu_scale"] = val
            
            local f = (val - scaleMin) / (scaleMax - scaleMin)
            scaleFill.Size = UDim2.new(f, 0, 1, 0)
            scaleThumb.Position = UDim2.new(f, 0, 0.5, 0)
            scaleValLbl.Text = string.format("%d%%", math.round(val * 100))
            
            adjustScale()
            if not skipCallback then saveConfigSilent() end
        end
    }
    Library.Elements["menu_scale"] = scaleElem
    Library.DefaultValues["menu_scale"] = 1.0
    Library.Flags["menu_scale"] = 1.0

    -- 4. Keybind: Menu Key
    local keyRow = Frame(personalScroll, UDim2.new(1, 0, 0, 44), UDim2.new(0, 0, 0, 0), Library.C.CARD, 15)
    keyRow.BackgroundTransparency = 1

    local keyHoverBg = Frame(keyRow, UDim2.new(1, 0, 1, 0), UDim2.new(0, 0, 0, 0), Library.C.PANEL, 15)
    keyHoverBg.BackgroundTransparency = 1
    Corner(keyHoverBg, 6)
    local keyHoverGrad = Instance.new("UIGradient")
    keyHoverGrad.Transparency = NumberSequence.new({
        NumberSequenceKeypoint.new(0, 1),
        NumberSequenceKeypoint.new(0.1, 0),
        NumberSequenceKeypoint.new(0.9, 0),
        NumberSequenceKeypoint.new(1, 1)
    })
    keyHoverGrad.Parent = keyHoverBg

    local keyIcon = CreateIcon(keyRow, "rbxassetid://10734950309", UDim2.new(0, 14, 0, 14), UDim2.new(0, 12, 0.5, -7), Library.C.ACCENT, 16)
    addThemeGradient(keyIcon)

    local keyLabel = Label(keyRow, "Menu Key", UDim2.new(1, -100, 1, 0), UDim2.new(0, 36, 0, 0), Library.C.TEXT_DIM, 11, false, 16)
    keyLabel.TextXAlignment = Enum.TextXAlignment.Left
    registerTranslation(keyLabel, "menu_key")

    local keyDisplay = Window.MenuToggleKey.Name
    if keyDisplay == "Insert" then keyDisplay = "INS" end
    local keybindBtn = Button(keyRow, keyDisplay, UDim2.new(0, 52, 0, 24), UDim2.new(1, -64, 0.5, -12), Library.C.PANEL3, Library.C.TEXT, 11, 16)
    Corner(keybindBtn, 4)
    local keybindStroke = Stroke(keybindBtn, Library.C.BORDER, 1)

    local keyListening = false
    keybindBtn.MouseButton1Click:Connect(function()
        keyListening = true
        keybindBtn.Text = "..."
        tw(keybindBtn, {TextColor3 = Library.C.ACCENT}, 0.15)
        tw(keybindStroke, {Color = Library.C.ACCENT}, 0.15)
    end)

    local menuKeyBindInputConn = UIS.InputBegan:Connect(function(inp, gp)
        if not keyListening then return end
        if inp.UserInputType == Enum.UserInputType.Keyboard then
            keyListening = false
            Window.MenuToggleKey = inp.KeyCode
            local newName = inp.KeyCode.Name
            local displayN = newName:sub(1, 4):upper()
            if newName == "Insert" then displayN = "INS" end
            keybindBtn.Text = displayN
            tw(keybindBtn, {TextColor3 = Library.C.TEXT}, 0.15)
            tw(keybindStroke, {Color = Library.C.BORDER}, 0.15)
            saveConfigSilent()
        end
    end)
    keyRow.MouseEnter:Connect(function() tw(keyHoverBg, {BackgroundTransparency = 0}, 0.15) end)
    keyRow.MouseLeave:Connect(function() tw(keyHoverBg, {BackgroundTransparency = 1}, 0.15) end)

    local keySep = Frame(keyRow, UDim2.new(1, -24, 0, 1), UDim2.new(0, 12, 1, -1), Library.C.BORDER, 15)
    keySep.BackgroundTransparency = 0.7

    local keybindElem = {
        Type = "Keybind",
        Get = function() return Window.MenuToggleKey.Name end,
        Set = function(self, val, skipCallback)
            pcall(function()
                local kc = Enum.KeyCode[val]
                if kc then
                    Window.MenuToggleKey = kc
                    local newName = kc.Name
                    local displayN = newName:sub(1, 4):upper()
                    if newName == "Insert" then displayN = "INS" end
                    keybindBtn.Text = displayN
                    if not skipCallback then saveConfigSilent() end
                end
            end)
        end
    }
    Library.Elements["menu_key"] = keybindElem
    Library.DefaultValues["menu_key"] = "Insert"
    Library.Flags["menu_key"] = "Insert"

    -- 5. Dropdown: Language
    local langRow = Frame(personalScroll, UDim2.new(1, 0, 0, 44), UDim2.new(0, 0, 0, 0), Library.C.CARD, 15)
    langRow.BackgroundTransparency = 1

    local langHoverBg = Frame(langRow, UDim2.new(1, 0, 1, 0), UDim2.new(0, 0, 0, 0), Library.C.PANEL, 15)
    langHoverBg.BackgroundTransparency = 1
    Corner(langHoverBg, 6)
    local langHoverGrad = Instance.new("UIGradient")
    langHoverGrad.Transparency = NumberSequence.new({
        NumberSequenceKeypoint.new(0, 1),
        NumberSequenceKeypoint.new(0.1, 0),
        NumberSequenceKeypoint.new(0.9, 0),
        NumberSequenceKeypoint.new(1, 1)
    })
    langHoverGrad.Parent = langHoverBg

    local langIcon = CreateIcon(langRow, "rbxassetid://10723417703", UDim2.new(0, 14, 0, 14), UDim2.new(0, 12, 0.5, -7), Library.C.ACCENT, 16)
    addThemeGradient(langIcon)

    local langLabel = Label(langRow, "Language", UDim2.new(1, -150, 1, 0), UDim2.new(0, 36, 0, 0), Library.C.TEXT_DIM, 11, false, 16)
    langLabel.TextXAlignment = Enum.TextXAlignment.Left
    registerTranslation(langLabel, "language")

    local langBtn = Button(langRow, "  " .. currentLanguage, UDim2.new(0, 100, 0, 24), UDim2.new(1, -112, 0.5, -12), Library.C.PANEL3, Library.C.TEXT, 10, 16)
    Corner(langBtn, 5)
    local langBtnStroke = Stroke(langBtn, Library.C.BORDER, 1)
    langBtn.TextXAlignment = Enum.TextXAlignment.Left
    local langArrow = CreateIcon(langBtn, "rbxassetid://10709790948", UDim2.new(0, 12, 0, 12), UDim2.new(1, -18, 0.5, -6), Library.C.TEXT_DIM, 17)

    local langOpened = false
    local langDropFrame, langDropOverlay, langScrollConn

    local function closeLangDrop()
        langOpened = false
        if langScrollConn then langScrollConn:Disconnect(); langScrollConn = nil end
        if langDropOverlay then langDropOverlay:Destroy(); langDropOverlay = nil end
        if langDropFrame then
            local fToDestroy = langDropFrame
            langDropFrame = nil
            local dropWidth = langBtn.AbsoluteSize.X / finalScale
            tw(fToDestroy, {Size = UDim2.new(0, dropWidth, 0, 0)}, 0.12)
            task.delay(0.12, function() fToDestroy:Destroy() end)
        end
        tw(langBtnStroke, {Color = Library.C.BORDER}, 0.15)
    end

    langBtn.MouseButton1Click:Connect(function()
        if langOpened then closeLangDrop(); return end
        Window.CloseDropdown()
        langOpened = true
        Window.OpenDropdown = closeLangDrop
        tw(langBtnStroke, {Color = Library.C.ACCENT}, 0.15)

        langDropOverlay = Instance.new("TextButton")
        langDropOverlay.Size = UDim2.new(1, 0, 1, 0)
        langDropOverlay.Position = UDim2.new(0, 0, 0, 0)
        langDropOverlay.BackgroundTransparency = 1
        langDropOverlay.Text = ""
        langDropOverlay.ZIndex = 99
        langDropOverlay.Parent = Main
        langDropOverlay.MouseButton1Click:Connect(closeLangDrop)

        local relativeX = (langBtn.AbsolutePosition.X - Main.AbsolutePosition.X) / finalScale
        local relativeY = (langBtn.AbsolutePosition.Y - Main.AbsolutePosition.Y) / finalScale
        local dropWidth = langBtn.AbsoluteSize.X / finalScale
        local langList = {"English", "Português", "Español"}
        local frameHeight = #langList * 26 + 6

        langDropFrame = Frame(Main, UDim2.new(0, dropWidth, 0, 0), UDim2.new(0, relativeX, 0, relativeY + 24), Library.C.PANEL3, 100)
        langDropFrame.ClipsDescendants = true
        Corner(langDropFrame, 5)
        Stroke(langDropFrame, Library.C.BORDER_H, 1)

        local dl = Instance.new("UIListLayout")
        dl.Padding = UDim.new(0, 0)
        dl.Parent = langDropFrame

        local dp = Instance.new("UIPadding")
        dp.PaddingTop = UDim.new(0, 3)
        dp.Parent = langDropFrame

        for i, opt in ipairs(langList) do
            local optBtn = Button(langDropFrame, "  " .. opt, UDim2.new(1, 0, 0, 26), UDim2.new(0, 0, 0, 0),
                Library.C.PANEL3, opt == currentLanguage and Library.C.ACCENT or Library.C.TEXT_DIM, 10, 101)
            optBtn.TextXAlignment = Enum.TextXAlignment.Left
            if opt == currentLanguage then optBtn.BackgroundColor3 = Library.C.PANEL2 end

            optBtn.MouseEnter:Connect(function() tw(optBtn, {BackgroundColor3 = Library.C.PANEL2}, 0.15) end)
            optBtn.MouseLeave:Connect(function()
                tw(optBtn, {BackgroundColor3 = opt == currentLanguage and Library.C.PANEL2 or Library.C.PANEL3}, 0.15)
            end)

            optBtn.MouseButton1Click:Connect(function()
                changeLanguage(opt)
                langBtn.Text = "  " .. opt
                closeLangDrop()
                saveConfigSilent()
            end)
        end

        tw(langDropFrame, {Size = UDim2.new(0, dropWidth, 0, frameHeight)}, 0.15)
        langScrollConn = personalScroll:GetPropertyChangedSignal("CanvasPosition"):Connect(closeLangDrop)
    end)
    langBtn.MouseEnter:Connect(function() tw(langBtnStroke, {Color = Library.C.BORDER_H}, 0.15) end)
    langBtn.MouseLeave:Connect(function() if not langOpened then tw(langBtnStroke, {Color = Library.C.BORDER}, 0.15) end end)
    langRow.MouseEnter:Connect(function() tw(langHoverBg, {BackgroundTransparency = 0}, 0.15) end)
    langRow.MouseLeave:Connect(function() tw(langHoverBg, {BackgroundTransparency = 1}, 0.15) end)

    local langSep = Frame(langRow, UDim2.new(1, -24, 0, 1), UDim2.new(0, 12, 1, -1), Library.C.BORDER, 15)
    langSep.BackgroundTransparency = 0.7

    local langElem = {
        Type = "Dropdown",
        Get = function() return currentLanguage end,
        Set = function(self, val, skipCallback)
            changeLanguage(val)
            langBtn.Text = "  " .. val
            if not skipCallback then saveConfigSilent() end
        end
    }
    Library.Elements["menu_language"] = langElem
    Library.DefaultValues["menu_language"] = "English"
    Library.Flags["menu_language"] = "English"

    -- 6. Auto-Save: Toggle
    local autoSaveRow = Frame(personalScroll, UDim2.new(1, 0, 0, 44), UDim2.new(0, 0, 0, 0), Library.C.CARD, 15)
    autoSaveRow.BackgroundTransparency = 1

    local autoSaveHoverBg = Frame(autoSaveRow, UDim2.new(1, 0, 1, 0), UDim2.new(0, 0, 0, 0), Library.C.PANEL, 15)
    autoSaveHoverBg.BackgroundTransparency = 1
    Corner(autoSaveHoverBg, 6)
    local autoSaveHoverGrad = Instance.new("UIGradient")
    autoSaveHoverGrad.Transparency = NumberSequence.new({
        NumberSequenceKeypoint.new(0, 1),
        NumberSequenceKeypoint.new(0.1, 0),
        NumberSequenceKeypoint.new(0.9, 0),
        NumberSequenceKeypoint.new(1, 1)
    })
    autoSaveHoverGrad.Parent = autoSaveHoverBg

    local autoSaveIcon = CreateIcon(autoSaveRow, "rbxassetid://10723387563", UDim2.new(0, 14, 0, 14), UDim2.new(0, 12, 0.5, -7), Library.C.ACCENT, 16)
    addThemeGradient(autoSaveIcon)

    local autoSaveLabel = Label(autoSaveRow, "Auto-Save", UDim2.new(1, -80, 1, 0), UDim2.new(0, 36, 0, 0), Library.C.TEXT_DIM, 11, false, 16)
    autoSaveLabel.TextXAlignment = Enum.TextXAlignment.Left
    registerTranslation(autoSaveLabel, "auto_save")

    local autoSaveVal = Library.Flags["auto_save"] or false
    local autoSaveTrack = Frame(autoSaveRow, UDim2.new(0, 36, 0, 18), UDim2.new(1, -48, 0.5, -9), autoSaveVal and Library.C.ON or Library.C.OFF, 16)
    Corner(autoSaveTrack, 99)
    local autoSaveTrackGrad = addThemeGradient(autoSaveTrack)
    autoSaveTrackGrad.Enabled = autoSaveVal
    local autoSaveKnob = Frame(autoSaveTrack, UDim2.new(0, 14, 0, 14), UDim2.new(0, autoSaveVal and 20 or 2, 0.5, -7), Color3.fromRGB(255, 255, 255), 17)
    Corner(autoSaveKnob, 99)

    local autoSaveBtn = Button(autoSaveRow, "", UDim2.new(1, 0, 1, 0), UDim2.new(0, 0, 0, 0), Color3.fromRGB(0,0,0), Library.C.TEXT, 0, 18)
    autoSaveBtn.BackgroundTransparency = 1

    local function updateAutoSaveState(state, skipCallback)
        Library.Flags["auto_save"] = state
        autoSaveTrackGrad.Enabled = state
        tw(autoSaveTrack, {BackgroundColor3 = state and Library.C.ON or Library.C.OFF}, 0.15)
        tw(autoSaveKnob, {Position = UDim2.new(0, state and 20 or 2, 0.5, -7)}, 0.15)
        if not skipCallback then saveConfigSilent() end
    end

    autoSaveBtn.MouseButton1Click:Connect(function()
        updateAutoSaveState(not (Library.Flags["auto_save"] or false))
    end)
    autoSaveRow.MouseEnter:Connect(function() tw(autoSaveHoverBg, {BackgroundTransparency = 0}, 0.15) end)
    autoSaveRow.MouseLeave:Connect(function() tw(autoSaveHoverBg, {BackgroundTransparency = 1}, 0.15) end)

    local autoSaveSep = Frame(autoSaveRow, UDim2.new(1, -24, 0, 1), UDim2.new(0, 12, 1, -1), Library.C.BORDER, 15)
    autoSaveSep.BackgroundTransparency = 1 -- Sem divisor na última opção

    local autoSaveElem = {
        Type = "Toggle",
        Get = function() return Library.Flags["auto_save"] or false end,
        Set = function(self, val, skipCallback) updateAutoSaveState(val, skipCallback) end
    }
    Library.Elements["auto_save"] = autoSaveElem
    Library.DefaultValues["auto_save"] = false
    Library.Flags["auto_save"] = false


    -- ────────────────────────────────────────────────────────
    -- COLUNA DIREITA: DASHBOARD DO USUÁRIO & BADGES DE SISTEMA
    -- ────────────────────────────────────────────────────────
    local dashboardCard = Frame(settingsPanel, UDim2.new(0, 310, 0, 356), UDim2.new(0, 330, 0, 10), Library.C.CARD, 13)
    Corner(dashboardCard, 8)
    local dashboardStroke = Stroke(dashboardCard, Library.C.BORDER, 1)

    -- 1. Card de Perfil Premium
    local profileFrame = Frame(dashboardCard, UDim2.new(1, -20, 0, 72), UDim2.new(0, 10, 0, 10), Library.C.PANEL3, 14)
    Corner(profileFrame, 8)
    local profileStroke = Stroke(profileFrame, Library.C.BORDER, 1)

    -- Avatar Circular com Contorno do Tema
    local avatarContainer = Frame(profileFrame, UDim2.new(0, 50, 0, 50), UDim2.new(0, 10, 0.5, -25), Color3.fromRGB(0,0,0), 15)
    avatarContainer.BackgroundTransparency = 1
    
    local avatarGlow = Frame(avatarContainer, UDim2.new(1, 2, 1, 2), UDim2.new(0, -1, 0, -1), Library.C.ACCENT, 15)
    Corner(avatarGlow, 99)
    addThemeGradient(avatarGlow)

    local avatarImg = Instance.new("ImageLabel")
    avatarImg.Size = UDim2.new(1, 0, 1, 0)
    avatarImg.BackgroundTransparency = 1
    avatarImg.Image = "rbxassetid://10747373176"
    avatarImg.ZIndex = 16
    avatarImg.Parent = avatarContainer
    Corner(avatarImg, 99)

    task.spawn(function()
        pcall(function()
            local url, ready = Players:GetUserThumbnailAsync(player.UserId, Enum.ThumbnailType.HeadShot, Enum.ThumbnailSize.Size48x48)
            if ready and url then
                avatarImg.Image = url
            end
        end)
    end)

    -- Nome do jogador
    local userDisplayName = player.DisplayName or player.Name or "phantom"
    local userNameLabel = Label(profileFrame, userDisplayName, UDim2.new(1, -85, 0, 18), UDim2.new(0, 72, 0.5, -16), Library.C.TEXT, 12, true, 16)
    userNameLabel.TextXAlignment = Enum.TextXAlignment.Left

    -- Badge de Licença VIP/FREE
    local licenseBadge = Frame(profileFrame, UDim2.new(0, 42, 0, 16), UDim2.new(0, 72, 0.5, 4), keyUnlimited and Color3.fromRGB(255, 215, 0) or Library.C.PANEL2, 16)
    Corner(licenseBadge, 4)
    if keyUnlimited then
        addThemeGradient(licenseBadge)
    else
        Stroke(licenseBadge, Library.C.BORDER, 1)
    end
    local licenseText = Label(licenseBadge, keyUnlimited and "VIP" or "FREE", UDim2.new(1, 0, 1, 0), UDim2.new(0, 0, 0, 0), keyUnlimited and Color3.fromRGB(15, 15, 20) or Library.C.TEXT_DIM, 9, true, 17)

    profileFrame.MouseEnter:Connect(function() tw(profileStroke, {Color = Library.C.BORDER_H}, 0.15) end)
    profileFrame.MouseLeave:Connect(function() tw(profileStroke, {Color = Library.C.BORDER}, 0.15) end)

    -- 2. Grade de Chips de Estatísticas (Version, Build, Expires)
    local statsFrame = Frame(dashboardCard, UDim2.new(1, -20, 0, 120), UDim2.new(0, 10, 0, 92), Color3.fromRGB(0,0,0), 14)
    statsFrame.BackgroundTransparency = 1
    
    local statsLayout = Instance.new("UIListLayout")
    statsLayout.Padding = UDim.new(0, 6)
    statsLayout.SortOrder = Enum.SortOrder.LayoutOrder
    statsLayout.Parent = statsFrame

    local function createStatChip(parent, iconId, keyText, defaultVal, transKey)
        local chip = Frame(parent, UDim2.new(1, 0, 0, 32), UDim2.new(0, 0, 0, 0), Library.C.PANEL3, 15)
        Corner(chip, 6)
        local chipStroke = Stroke(chip, Library.C.BORDER, 1)

        local statIcon = CreateIcon(chip, iconId, UDim2.new(0, 12, 0, 12), UDim2.new(0, 10, 0.5, -6), Library.C.TEXT_DIM, 16)
        local statKey = Label(chip, keyText, UDim2.new(0.4, 0, 1, 0), UDim2.new(0, 28, 0, 0), Library.C.TEXT_DIM, 10, false, 16)
        statKey.TextXAlignment = Enum.TextXAlignment.Left
        registerTranslation(statKey, transKey)

        local statVal = Label(chip, defaultVal, UDim2.new(0.5, -10, 1, 0), UDim2.new(0.5, 0, 0, 0), Library.C.TEXT, 11, true, 16)
        statVal.TextXAlignment = Enum.TextXAlignment.Right

        chip.MouseEnter:Connect(function() tw(chipStroke, {Color = Library.C.BORDER_H}, 0.12) end)
        chip.MouseLeave:Connect(function() tw(chipStroke, {Color = Library.C.BORDER}, 0.12) end)

        return {
            Frame = chip,
            ValLabel = statVal,
            KeyLabel = statKey
        }
    end

    local versionChip = createStatChip(statsFrame, "rbxassetid://10747366434", "Version", "2.7.4", "version")
    local buildChip = createStatChip(statsFrame, "rbxassetid://10723415903", "Build", "Stable", "build")
    local expiresChip = createStatChip(statsFrame, "rbxassetid://10734951847", "Expires in", "Unlimited", "expires")

    -- 3. Botão de Descarregamento (Unload Menu) Premium
    local unloadBtn = Button(dashboardCard, "Unload Menu", UDim2.new(1, -20, 0, 36), UDim2.new(0, 10, 1, -48), Library.C.ACCENT_D, Library.C.ACCENT, 11, 14)
    Corner(unloadBtn, 6)
    local unloadBtnStroke = Stroke(unloadBtn, Library.C.ACCENT, 1)
    registerTranslation(unloadBtn, "unload")

    unloadBtn.MouseEnter:Connect(function()
        tw(unloadBtn, {BackgroundColor3 = Library.C.ACCENT, TextColor3 = Color3.fromRGB(255, 255, 255)}, 0.18)
    end)
    unloadBtn.MouseLeave:Connect(function()
        tw(unloadBtn, {BackgroundColor3 = Library.C.ACCENT_D, TextColor3 = Library.C.ACCENT}, 0.18)
    end)
    unloadBtn.MouseButton1Click:Connect(function()
        Window:Unload()
    end)

    -- Thread de Expiração Interna
    task.spawn(function()
        while ScreenGui and ScreenGui.Parent do
            local remainingText = formatTimeRemaining(KeyExpiration)
            expiresChip.ValLabel.Text = remainingText
            if keyUnlimited then
                expiresChip.ValLabel.TextColor3 = Color3.fromRGB(255, 215, 0)
                expiresChip.ValLabel.Text = (currentLanguage == "English" and "Unlimited (VIP)" or currentLanguage == "Español" and "Ilimitado (VIP)" or "Ilimitado (VIP)")
                break
            end
            task.wait(1)
        end
    end)

    -- Botão no Rodapé (Engrenagem)
    local settingsBtn = Button(BottomBar, "", UDim2.new(0, 24, 0, 24), UDim2.new(1, -38, 0.5, -12), Color3.fromRGB(0,0,0), Library.C.TEXT_DIM, 11, 11)
    AddTooltip(settingsBtn, "Settings")
    settingsBtn.BackgroundTransparency = 1
    Corner(settingsBtn, 4)

    local settingsIcon = CreateIcon(settingsBtn, "rbxassetid://10734950309", UDim2.new(0, 14, 0, 14), UDim2.new(0.5, -7, 0.5, -7), Library.C.TEXT_DIM, 12)

    local settingsPanelVisible = false
    toggleSettings = function(visible)
        if visible == settingsPanelVisible then return end
        settingsPanelVisible = visible
        
        if visible then
            Window.CloseDropdown()
            settingsPanel.Visible = true
            tw(settingsIcon, {Rotation = 180, ImageColor3 = Library.C.ACCENT}, 0.25)
            tw(settingsBtn, {BackgroundColor3 = Library.C.PANEL2, BackgroundTransparency = 0.9}, 0.25)
            tw(settingsPanel, {Position = UDim2.new(0, 0, 0, 0)}, 0.25)

            if rebuildTopTabsForSettings then
                rebuildTopTabsForSettings()
            end
        else
            tw(settingsIcon, {Rotation = 0, ImageColor3 = Library.C.TEXT_DIM}, 0.2)
            tw(settingsBtn, {BackgroundTransparency = 1}, 0.2)
            tw(settingsPanel, {Position = UDim2.new(1, 0, 0, 0)}, 0.2)
            task.delay(0.2, function()
                if not settingsPanelVisible then
                    settingsPanel.Visible = false
                end
            end)

            if rebuildTopTabs then
                rebuildTopTabs(Window.ActiveTabIdx)
                for i, btnData in pairs(Window.NavTabBtns) do
                    local active = (i == Window.ActiveSubpageIdx)
                    if btnData.btn and btnData.btn:IsA("TextButton") then
                        tw(btnData.btn, {TextColor3 = active and Library.C.ACCENT or Library.C.TEXT_DIM}, 0.15)
                    end
                    if btnData.uline then
                        tw(btnData.uline, {BackgroundTransparency = active and 0 or 1}, 0.15)
                    end
                end
            end
        end
    end

    settingsBtn.MouseEnter:Connect(function()
        if not settingsPanelVisible then
            tw(settingsBtn, {BackgroundColor3 = Library.C.PANEL2, BackgroundTransparency = 0.95}, 0.15)
            tw(settingsIcon, {ImageColor3 = Library.C.TEXT}, 0.15)
        end
    end)
    settingsBtn.MouseLeave:Connect(function()
        if not settingsPanelVisible then
            tw(settingsBtn, {BackgroundTransparency = 1}, 0.15)
            tw(settingsIcon, {ImageColor3 = Library.C.TEXT_DIM}, 0.15)
        end
    end)
    settingsBtn.MouseButton1Click:Connect(function()
        toggleSettings(not settingsPanelVisible)
    end)

    -- =============================================================================
    -- SECTION 8: CONFIGURATION & SAVE/LOAD SYSTEM
    -- =============================================================================
    if not isfolder(FOLDER_NAME) then
        makefolder(FOLDER_NAME)
    end

    local activeOverlay = nil
    local loadPanel = nil
    local loadPanelVisible = false
    local savePopup = nil
    local savePopupVisible = false

    local function destroyOverlay()
        if activeOverlay then
            local ov = activeOverlay
            activeOverlay = nil
            tw(ov, {BackgroundTransparency = 1}, 0.15)
            task.delay(0.15, function() ov:Destroy() end)
        end
    end

    local function createOverlay(closeCallback)
        destroyOverlay()
        
        local overlay = Instance.new("TextButton")
        overlay.Name = "ModalOverlay"
        overlay.Size = UDim2.new(1, 0, 1, 0)
        overlay.Position = UDim2.new(0, 0, 0, 0)
        overlay.BackgroundColor3 = Color3.fromRGB(8, 8, 12)
        overlay.BackgroundTransparency = 1
        overlay.Text = ""
        overlay.AutoButtonColor = false
        overlay.ZIndex = 145
        overlay.Parent = Main
        Corner(overlay, 10)
        
        overlay.MouseButton1Click:Connect(function()
            if closeCallback then closeCallback() end
        end)
        
        activeOverlay = overlay
        tw(overlay, {BackgroundTransparency = 0.55}, 0.2)
        return overlay
    end

    local function closeLoadPanel()
        if loadPanel then
            local p = loadPanel
            loadPanel = nil
            loadPanelVisible = false
            destroyOverlay()
            
            tw(p, {Position = UDim2.new(0.5, 0, 0.54, 0)}, 0.18)
            task.delay(0.18, function() p:Destroy() end)
        end
    end

    local function openLoadPanel(anchorBtn)
        if loadPanelVisible then
            closeLoadPanel()
            return
        end
        Window.CloseDropdown()
        if savePopupVisible then closeSavePopup() end
        
        loadPanelVisible = true

        local files = {}
        local ok, list = pcall(listfiles, FOLDER_NAME)
        if ok and list then
            for _, path in ipairs(list) do
                local name = path:match("([^/\\]+)$") or path
                name = name:gsub(CONFIG_EXT .. "$", "")
                if name ~= "" then
                    table.insert(files, {name = name, path = path})
                end
            end
        end

        local autoloadConfigName = ""
        local function readAutoloadName()
            local autoOk, autoData = pcall(readfile, FOLDER_NAME .. "/autoload.json")
            if autoOk and autoData then
                local ok3, decoded = pcall(function() return game:GetService("HttpService"):JSONDecode(autoData) end)
                if ok3 and decoded and decoded.autoload then
                    autoloadConfigName = decoded.autoload
                else
                    autoloadConfigName = ""
                end
            else
                autoloadConfigName = ""
            end
        end
        readAutoloadName()

        local PANEL_W  = 300
        local PANEL_H  = 260
        local HEADER_H = 38
        local SEARCH_H = 32

        createOverlay(closeLoadPanel)

        local pop = Instance.new("Frame")
        pop.Name = "LoadConfigModal"
        pop.Size = UDim2.new(0, PANEL_W, 0, PANEL_H)
        pop.Position = UDim2.new(0.5, 0, 0.54, 0)
        pop.AnchorPoint = Vector2.new(0.5, 0.5)
        pop.BackgroundColor3 = Library.C.BG
        pop.BorderSizePixel = 0
        pop.ZIndex = 150
        pop.Parent = Main
        Corner(pop, 8)
        Stroke(pop, Library.C.BORDER_H, 1.2)
        
        loadPanel = pop

        local header = Frame(pop, UDim2.new(1, 0, 0, HEADER_H), UDim2.new(0, 0, 0, 0), Library.C.PANEL2, 151)
        Corner(header, 8)
        Frame(header, UDim2.new(1, 0, 0, 8), UDim2.new(0, 0, 1, -8), Library.C.PANEL2, 151)

        local headerAccent = Frame(header, UDim2.new(0, 3, 0, 18), UDim2.new(0, 10, 0.5, -9), Library.C.ACCENT, 152)
        Corner(headerAccent, 99)
        addThemeGradient(headerAccent)

        local titleLbl = Label(header, "Load Configuration", UDim2.new(1, -50, 1, 0), UDim2.new(0, 20, 0, 0), Library.C.TEXT, 12, true, 152)
        titleLbl.TextXAlignment = Enum.TextXAlignment.Left

        local closeBtn = Button(header, "", UDim2.new(0, 24, 0, 24), UDim2.new(1, -30, 0.5, -12), Library.C.PANEL3, Library.C.TEXT_DIM, 11, 152)
        Corner(closeBtn, 4)
        closeBtn.BackgroundTransparency = 1
        
        local closeIcon = CreateIcon(closeBtn, "rbxassetid://10747384394", UDim2.new(0, 14, 0, 14), UDim2.new(0.5, -7, 0.5, -7), Library.C.TEXT_DIM, 153)

        closeBtn.MouseEnter:Connect(function()
            tw(closeBtn, {BackgroundColor3 = Library.C.RED, BackgroundTransparency = 0.8}, 0.12)
            tw(closeIcon, {ImageColor3 = Color3.fromRGB(255, 255, 255)}, 0.12)
        end)
        closeBtn.MouseLeave:Connect(function()
            tw(closeBtn, {BackgroundTransparency = 1}, 0.12)
            tw(closeIcon, {ImageColor3 = Library.C.TEXT_DIM}, 0.12)
        end)
        closeBtn.MouseButton1Click:Connect(closeLoadPanel)
        AddTooltip(closeBtn, "Close")

        Frame(pop, UDim2.new(1, 0, 0, 1), UDim2.new(0, 0, 0, HEADER_H), Library.C.BORDER, 151)

        local searchBg = Frame(pop, UDim2.new(1, -20, 0, 26), UDim2.new(0, 10, 0, HEADER_H + 8), Library.C.PANEL3, 151)
        Corner(searchBg, 5)
        local searchStroke = Stroke(searchBg, Library.C.BORDER, 1)

        CreateIcon(searchBg, "rbxassetid://10723428904", UDim2.new(0, 12, 0, 12), UDim2.new(0, 8, 0.5, -6), Library.C.TEXT_XS, 152)

        local searchBox = Instance.new("TextBox")
        searchBox.Size = UDim2.new(1, -32, 1, 0)
        searchBox.Position = UDim2.new(0, 26, 0, 0)
        searchBox.BackgroundTransparency = 1
        searchBox.BorderSizePixel = 0
        searchBox.PlaceholderText = "Search configuration..."
        searchBox.PlaceholderColor3 = Library.C.TEXT_XS
        searchBox.Text = ""
        searchBox.TextColor3 = Library.C.TEXT
        searchBox.FontFace = Font.new("rbxasset://fonts/families/Roboto.json", Enum.FontWeight.Medium, Enum.FontStyle.Normal)
        searchBox.TextSize = 11
        searchBox.TextXAlignment = Enum.TextXAlignment.Left
        searchBox.ClearTextOnFocus = false
        searchBox.ZIndex = 152
        searchBox.Parent = searchBg

        searchBox.Focused:Connect(function() tw(searchStroke, {Color = Library.C.ACCENT}, 0.12) end)
        searchBox.FocusLost:Connect(function() tw(searchStroke, {Color = Library.C.BORDER}, 0.12) end)

        local listY = HEADER_H + SEARCH_H + 14
        local listFrame = Instance.new("ScrollingFrame")
        listFrame.Size = UDim2.new(1, -20, 1, -listY - 10)
        listFrame.Position = UDim2.new(0, 10, 0, listY)
        listFrame.BackgroundTransparency = 1
        listFrame.BorderSizePixel = 0
        listFrame.ScrollBarThickness = 2
        listFrame.ScrollBarImageColor3 = Library.C.ACCENT
        listFrame.ScrollBarImageTransparency = 0.4
        listFrame.CanvasSize = UDim2.new(0, 0, 0, 0)
        listFrame.ZIndex = 151
        listFrame.Parent = pop

        local listPadding = Instance.new("UIPadding")
        listPadding.PaddingLeft = UDim.new(0, 2)
        listPadding.PaddingRight = UDim.new(0, 6)
        listPadding.PaddingTop = UDim.new(0, 2)
        listPadding.PaddingBottom = UDim.new(0, 2)
        listPadding.Parent = listFrame

        local listLayout = Instance.new("UIListLayout")
        listLayout.Padding = UDim.new(0, 4)
        listLayout.SortOrder = Enum.SortOrder.LayoutOrder
        listLayout.Parent = listFrame

        listLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
            listFrame.CanvasSize = UDim2.new(0, 0, 0, listLayout.AbsoluteContentSize.Y)
        end)

        local itemObjects = {}
        local itemH = 32

        local function buildList(filter)
            for _, obj in ipairs(itemObjects) do obj:Destroy() end
            table.clear(itemObjects)
            
            local query = filter:lower()
            local hasAny = false

            for idx, f in ipairs(files) do
                if query == "" or f.name:lower():find(query, 1, true) then
                    hasAny = true
                    
                    local isAutoload = (f.name == autoloadConfigName)

                    local item = Frame(listFrame, UDim2.new(1, 0, 0, itemH), UDim2.new(0, 0, 0, 0), Library.C.PANEL, 152)
                    item.LayoutOrder = idx
                    Corner(item, 5)
                    local itemStroke = Stroke(item, Library.C.BORDER, 1)
                    table.insert(itemObjects, item)

                    local itemBar = Frame(item, UDim2.new(0, 3, 0.6, 0), UDim2.new(0, 0, 0.2, 0), Library.C.ACCENT, 153)
                    itemBar.BackgroundTransparency = 1
                    Corner(itemBar, 99)
                    addThemeGradient(itemBar)

                    local fIco = CreateIcon(item, "rbxassetid://10747366434", UDim2.new(0, 12, 0, 12), UDim2.new(0, 10, 0.5, -6), Library.C.TEXT_DIM, 153)
                    local fLbl = Label(item, f.name, UDim2.new(1, -78, 1, 0), UDim2.new(0, 28, 0, 0), Library.C.TEXT_DIM, 11, false, 153)
                    fLbl.TextXAlignment = Enum.TextXAlignment.Left

                    -- Botão de Auto-Load (Estrela)
                    local autoBtn = Button(item, "", UDim2.new(0, 20, 0, 20), UDim2.new(1, -48, 0.5, -10), Library.C.PANEL2, Library.C.TEXT_XS, 10, 154)
                    Corner(autoBtn, 4)
                    autoBtn.BackgroundTransparency = 1
                    
                    local autoIcon = CreateIcon(autoBtn, "rbxassetid://10734966248", UDim2.new(0, 10, 0, 10), UDim2.new(0.5, -5, 0.5, -5), isAutoload and Library.C.ACCENT or Library.C.TEXT_XS, 155)
                    if isAutoload then
                        addThemeGradient(autoIcon)
                    end

                    AddTooltip(autoBtn, isAutoload and "Remove Auto-Load" or "Set Auto-Load")

                    autoBtn.MouseEnter:Connect(function()
                        tw(autoBtn, {BackgroundColor3 = Library.C.PANEL3, BackgroundTransparency = 0.5}, 0.1)
                        if autoloadConfigName ~= f.name then
                            tw(autoIcon, {ImageColor3 = Library.C.TEXT}, 0.1)
                        end
                    end)
                    autoBtn.MouseLeave:Connect(function()
                        tw(autoBtn, {BackgroundTransparency = 1}, 0.1)
                        if autoloadConfigName ~= f.name then
                            tw(autoIcon, {ImageColor3 = Library.C.TEXT_XS}, 0.1)
                        end
                    end)
                    autoBtn.MouseButton1Click:Connect(function()
                        if f.name == autoloadConfigName then
                            autoloadConfigName = ""
                            pcall(writefile, FOLDER_NAME .. "/autoload.json", game:GetService("HttpService"):JSONEncode({autoload = ""}))
                        else
                            autoloadConfigName = f.name
                            pcall(writefile, FOLDER_NAME .. "/autoload.json", game:GetService("HttpService"):JSONEncode({autoload = f.name}))
                        end
                        buildList(searchBox.Text)
                    end)

                    -- Botão de Excluir
                    local delBtn = Button(item, "", UDim2.new(0, 20, 0, 20), UDim2.new(1, -26, 0.5, -10), Library.C.PANEL2, Library.C.TEXT_XS, 10, 154)
                    Corner(delBtn, 4)
                    delBtn.BackgroundTransparency = 1
                    
                    local delIcon = CreateIcon(delBtn, "rbxassetid://10747384394", UDim2.new(0, 10, 0, 10), UDim2.new(0.5, -5, 0.5, -5), Library.C.TEXT_XS, 155)

                    AddTooltip(delBtn, "Delete Configuration")

                    delBtn.MouseEnter:Connect(function()
                        tw(delBtn, {BackgroundColor3 = Library.C.RED, BackgroundTransparency = 0.8}, 0.1)
                        tw(delIcon, {ImageColor3 = Color3.fromRGB(255, 255, 255)}, 0.1)
                    end)
                    delBtn.MouseLeave:Connect(function()
                        tw(delBtn, {BackgroundTransparency = 1}, 0.1)
                        tw(delIcon, {ImageColor3 = Library.C.TEXT_XS}, 0.1)
                    end)
                    delBtn.MouseButton1Click:Connect(function()
                        pcall(delfile, f.path)
                        if f.name == autoloadConfigName then
                            autoloadConfigName = ""
                            pcall(writefile, FOLDER_NAME .. "/autoload.json", game:GetService("HttpService"):JSONEncode({autoload = ""}))
                        end
                        table.remove(files, idx)
                        buildList(searchBox.Text)
                    end)

                    local hitBtn = Button(item, "", UDim2.new(1, -54, 1, 0), UDim2.new(0, 0, 0, 0), Color3.new(), Library.C.TEXT, 0, 154)
                    hitBtn.BackgroundTransparency = 1

                    hitBtn.MouseEnter:Connect(function()
                        tw(item, {BackgroundColor3 = Library.C.PANEL2}, 0.1)
                        tw(itemStroke, {Color = Library.C.BORDER_H}, 0.1)
                        tw(itemBar, {BackgroundTransparency = 0}, 0.1)
                        tw(fLbl, {TextColor3 = Library.C.TEXT}, 0.1)
                        tw(fIco, {ImageColor3 = Library.C.ACCENT}, 0.1)
                    end)
                    hitBtn.MouseLeave:Connect(function()
                        tw(item, {BackgroundColor3 = Library.C.PANEL}, 0.1)
                        tw(itemStroke, {Color = Library.C.BORDER}, 0.1)
                        tw(itemBar, {BackgroundTransparency = 1}, 0.1)
                        tw(fLbl, {TextColor3 = Library.C.TEXT_DIM}, 0.1)
                        tw(fIco, {ImageColor3 = Library.C.TEXT_DIM}, 0.1)
                    end)
                    
                    hitBtn.MouseButton1Click:Connect(function()
                        local ok2, dataStr = pcall(readfile, f.path)
                        if ok2 and dataStr then
                            local ok3, decoded = pcall(function() return game:GetService("HttpService"):JSONDecode(dataStr) end)
                            if ok3 and decoded then
                                if decoded.menuToggleKey then
                                    pcall(function()
                                        Window.MenuToggleKey = Enum.KeyCode[decoded.menuToggleKey] or Window.MenuToggleKey
                                    end)
                                end
                                if decoded.theme and Library.Themes[decoded.theme] then
                                    Window.CurrentThemeName = decoded.theme
                                    updateUITheme(ScreenGui, Library.Themes[decoded.theme].ACCENT, Library.Themes[decoded.theme].ACCENT_D)
                                end
                                if decoded.values then
                                    for flagName, val in pairs(decoded.values) do
                                        local elemObj = Library.Elements[flagName]
                                        if elemObj then
                                            elemObj:Set(val, true)
                                        end
                                    end
                                end
                                activeConfigName = f.name
                                print("[Absolute] Config '" .. f.name .. "' carregado com sucesso.")
                            end
                        end
                        closeLoadPanel()
                    end)
                end
            end

            if not hasAny then
                local emptyLbl = Label(listFrame, "No configurations found", UDim2.new(1, 0, 0, 36), UDim2.new(0, 0, 0, 0), Library.C.TEXT_XS, 11, false, 152)
                emptyLbl.TextXAlignment = Enum.TextXAlignment.Center
                table.insert(itemObjects, emptyLbl)
            end
        end

        buildList("")
        searchBox:GetPropertyChangedSignal("Text"):Connect(function()
            buildList(searchBox.Text)
        end)

        tw(pop, {Position = UDim2.new(0.5, 0, 0.5, 0)}, 0.22)
    end

    local function closeSavePopup()
        if savePopup then
            local p = savePopup
            savePopup = nil
            savePopupVisible = false
            destroyOverlay()
            
            tw(p, {Position = UDim2.new(0.5, 0, 0.54, 0)}, 0.18)
            task.delay(0.18, function() p:Destroy() end)
        end
    end

    local function openSavePopup(anchorBtn)
        if savePopupVisible then
            closeSavePopup()
            return
        end
        Window.CloseDropdown()
        if loadPanelVisible then closeLoadPanel() end
        
        savePopupVisible = true

        local popW = 280
        local popH = 140
        local HEADER_H = 38

        createOverlay(closeSavePopup)

        local pop = Instance.new("Frame")
        pop.Name = "SaveConfigModal"
        pop.Size = UDim2.new(0, popW, 0, popH)
        pop.Position = UDim2.new(0.5, 0, 0.54, 0)
        pop.AnchorPoint = Vector2.new(0.5, 0.5)
        pop.BackgroundColor3 = Library.C.BG
        pop.BorderSizePixel = 0
        pop.ZIndex = 150
        pop.Parent = Main
        Corner(pop, 8)
        Stroke(pop, Library.C.BORDER_H, 1.2)
        
        savePopup = pop

        local header = Frame(pop, UDim2.new(1, 0, 0, HEADER_H), UDim2.new(0, 0, 0, 0), Library.C.PANEL2, 151)
        Corner(header, 8)
        Frame(header, UDim2.new(1, 0, 0, 8), UDim2.new(0, 0, 1, -8), Library.C.PANEL2, 151)

        local headerAccent = Frame(header, UDim2.new(0, 3, 0, 18), UDim2.new(0, 10, 0.5, -9), Library.C.ACCENT, 152)
        Corner(headerAccent, 99)
        addThemeGradient(headerAccent)

        local titleLbl = Label(header, "Save Configuration", UDim2.new(1, -50, 1, 0), UDim2.new(0, 20, 0, 0), Library.C.TEXT, 12, true, 152)
        titleLbl.TextXAlignment = Enum.TextXAlignment.Left

        local closeBtn = Button(header, "", UDim2.new(0, 24, 0, 24), UDim2.new(1, -30, 0.5, -12), Library.C.PANEL3, Library.C.TEXT_DIM, 11, 152)
        Corner(closeBtn, 4)
        closeBtn.BackgroundTransparency = 1
        
        local closeIcon = CreateIcon(closeBtn, "rbxassetid://10747384394", UDim2.new(0, 14, 0, 14), UDim2.new(0.5, -7, 0.5, -7), Library.C.TEXT_DIM, 153)

        AddTooltip(closeBtn, "Close")

        closeBtn.MouseEnter:Connect(function()
            tw(closeBtn, {BackgroundColor3 = Library.C.RED, BackgroundTransparency = 0.8}, 0.12)
            tw(closeIcon, {ImageColor3 = Color3.fromRGB(255, 255, 255)}, 0.12)
        end)
        closeBtn.MouseLeave:Connect(function()
            tw(closeBtn, {BackgroundTransparency = 1}, 0.12)
            tw(closeIcon, {ImageColor3 = Library.C.TEXT_DIM}, 0.12)
        end)
        closeBtn.MouseButton1Click:Connect(closeSavePopup)

        Frame(pop, UDim2.new(1, 0, 0, 1), UDim2.new(0, 0, 0, HEADER_H), Library.C.BORDER, 151)

        local infoLbl = Label(pop, "Enter a name for your configuration:", UDim2.new(1, -24, 0, 16), UDim2.new(0, 12, 0, HEADER_H + 8), Library.C.TEXT_DIM, 10, false, 151)
        infoLbl.TextXAlignment = Enum.TextXAlignment.Left

        local inputBg = Frame(pop, UDim2.new(1, -24, 0, 26), UDim2.new(0, 12, 0, HEADER_H + 28), Library.C.PANEL3, 151)
        Corner(inputBg, 4)
        local inputStroke = Stroke(inputBg, Library.C.BORDER, 1)

        local nameInput = Instance.new("TextBox")
        nameInput.Size = UDim2.new(1, -16, 1, 0)
        nameInput.Position = UDim2.new(0, 8, 0, 0)
        nameInput.BackgroundTransparency = 1
        nameInput.BorderSizePixel = 0
        nameInput.PlaceholderText = "ex: default_legit"
        nameInput.PlaceholderColor3 = Library.C.TEXT_XS
        nameInput.Text = ""
        nameInput.TextColor3 = Library.C.TEXT
        nameInput.FontFace = Font.new("rbxasset://fonts/families/Roboto.json", Enum.FontWeight.Medium, Enum.FontStyle.Normal)
        nameInput.TextSize = 11
        nameInput.TextXAlignment = Enum.TextXAlignment.Left
        nameInput.ClearTextOnFocus = false
        nameInput.ZIndex = 152
        nameInput.Parent = inputBg

        nameInput.Focused:Connect(function() tw(inputStroke, {Color = Library.C.ACCENT}, 0.12) end)
        nameInput.FocusLost:Connect(function() tw(inputStroke, {Color = Library.C.BORDER}, 0.12) end)

        local saveBtn = Button(pop, "Save Config", UDim2.new(1, -24, 0, 28), UDim2.new(0, 12, 0, HEADER_H + 62), Library.C.ACCENT_D, Color3.fromRGB(200, 220, 255), 11, 151)
        saveBtn.FontFace = Font.new("rbxasset://fonts/families/Roboto.json", Enum.FontWeight.Bold, Enum.FontStyle.Normal)
        Corner(saveBtn, 5)
        local saveBtnStroke = Stroke(saveBtn, Library.C.ACCENT, 1.2)

        AddTooltip(saveBtn, "Save Current Configuration")

        saveBtn.MouseEnter:Connect(function()
            tw(saveBtn, {BackgroundColor3 = Library.C.ACCENT}, 0.12)
            tw(saveBtnStroke, {Transparency = 0.3}, 0.12)
        end)
        saveBtn.MouseLeave:Connect(function()
            tw(saveBtn, {BackgroundColor3 = Library.C.ACCENT_D}, 0.12)
            tw(saveBtnStroke, {Transparency = 0}, 0.12)
        end)

        local function doSave()
            local rawName = nameInput.Text:gsub("[^%w%s%-_]", ""):gsub("%s+", "_")
            if rawName == "" then
                rawName = "config_" .. os.date("%Y%m%d_%H%M%S")
            end
            
            local flagVals = {}
            for flagName, elem in pairs(Library.Elements) do
                flagVals[flagName] = elem:Get()
            end

            local data = { 
                version = "2.7.4", 
                savedAt = os.date("%d/%m/%Y %H:%M:%S"), 
                name = rawName,
                menuToggleKey = Window.MenuToggleKey.Name,
                theme = Window.CurrentThemeName,
                values = flagVals
            }
            pcall(writefile, FOLDER_NAME .. "/" .. rawName .. CONFIG_EXT,
                game:GetService("HttpService"):JSONEncode(data))
            activeConfigName = rawName
            print("[Absolute] Config salvo: " .. rawName)
            closeSavePopup()
        end

        saveBtn.MouseButton1Click:Connect(doSave)
        nameInput.FocusLost:Connect(function(enter) if enter then doSave() end end)

        tw(pop, {Position = UDim2.new(0.5, 0, 0.5, 0)}, 0.22)
    end

    local function resetConfig()
        -- Resetar todas as flags: Toggles desativados (false), outros valores voltam ao padrão
        for flagName, defaultVal in pairs(Library.DefaultValues) do
            local elem = Library.Elements[flagName]
            if elem then
                if elem.Type == "Toggle" then
                    elem:Set(false)
                else
                    elem:Set(defaultVal)
                end
            end
        end
        Window:SelectTab(Window.ActiveTabIdx)
        print("[Absolute] Configurações resetadas.")
    end

    -- Popular barra inferior
    local botBtnsData = {
        {icon="rbxassetid://10723344270", text="Save Config",  tooltip="Save Current Settings", transKey="save_cfg", action = function(btn) openSavePopup(btn) end},
        {icon="rbxassetid://10747366434", text="Load Config",  tooltip="Load Configuration Panel", transKey="load_cfg", action = function(btn) openLoadPanel(btn) end},
        {icon="rbxassetid://10734933222", text="Reset",        tooltip="Reset All to Defaults", transKey="reset", action = function(_) resetConfig() end},
    }

    local xOff = 16
    local gap = 40
    for i, bd in ipairs(botBtnsData) do
        local bw = 110
        if i == 3 then bw = 80 end

        local bb = Button(BottomBar, "", UDim2.new(0, bw, 0, 24), UDim2.new(0, xOff, 0.5, -12), Color3.fromRGB(0,0,0), Library.C.TEXT_DIM, 11, 11)
        AddTooltip(bb, bd.tooltip)
        bb.BackgroundTransparency = 1
        Corner(bb, 4)

        local bIcon = CreateIcon(bb, bd.icon, UDim2.new(0, 12, 0, 12), UDim2.new(0, 4, 0.5, -6), Library.C.TEXT_DIM, 12)
        local bLbl  = Label(bb, bd.text, UDim2.new(1, -20, 1, 0), UDim2.new(0, 18, 0, 0), Library.C.TEXT_DIM, 11, false, 12)
        bLbl.TextXAlignment = Enum.TextXAlignment.Left
        registerTranslation(bLbl, bd.transKey)

        bb.MouseEnter:Connect(function()
            tw(bb, {BackgroundColor3 = Library.C.PANEL2, BackgroundTransparency = 0.95}, 0.15)
            tw(bLbl, {TextColor3 = Library.C.TEXT}, 0.15)
            tw(bIcon, {ImageColor3 = Library.C.TEXT}, 0.15)
        end)
        bb.MouseLeave:Connect(function()
            tw(bb, {BackgroundTransparency = 1}, 0.15)
            tw(bLbl, {TextColor3 = Library.C.TEXT_DIM}, 0.15)
            tw(bIcon, {ImageColor3 = Library.C.TEXT_DIM}, 0.15)
        end)

        bb.MouseButton1Click:Connect(function()
            bd.action(bb)
        end)

        if i < #botBtnsData then
            local dividerX = xOff + bw + (gap / 2)
            local sepLine = Frame(BottomBar, UDim2.new(0, 1, 0, 16), UDim2.new(0, dividerX, 0.5, -8), Library.C.BORDER, 11)
            sepLine.BackgroundTransparency = 0.5
        end

        xOff = xOff + bw + gap
    end

    changeLanguage("English")

    -- =============================================================================
    -- SECTION 9: PREMIUM LOADING SCREEN
    -- =============================================================================
    function Window:CreateLoadingScreen()
        local ContentProvider = game:GetService("ContentProvider")
        
        local LoadingFrame = Instance.new("CanvasGroup")
        LoadingFrame.Name = "AbsoluteLoading"
        LoadingFrame.Size = UDim2.new(1, 0, 1, 0)
        LoadingFrame.Position = UDim2.new(0, 0, 0, 0)
        LoadingFrame.BackgroundColor3 = Library.C.BG
        LoadingFrame.BorderSizePixel = 0
        LoadingFrame.ZIndex = 15
        LoadingFrame.Parent = MenuContainer
        Corner(LoadingFrame, 10)
        Stroke(LoadingFrame, Library.C.BORDER, 1.2)
        
        local particles = {}
        local rng = Random.new()
        for i = 1, 22 do
            local p = Frame(LoadingFrame, UDim2.new(0, 0, 0, 0), UDim2.new(0,0,0,0), Library.C.ACCENT, 16)
            local size = rng:NextInteger(2, 5)
            p.Size = UDim2.new(0, size, 0, size)
            p.Position = UDim2.new(rng:NextNumber(0.01, 0.99), 0, rng:NextNumber(0.01, 0.99), 0)
            p.BackgroundTransparency = rng:NextNumber(0.45, 0.85)
            Corner(p, size / 2)
            
            table.insert(particles, {
                frame = p,
                speedY = rng:NextNumber(0.02, 0.06),
                speedX = rng:NextNumber(-0.015, 0.015),
                pulseSpeed = rng:NextNumber(1.5, 4.5),
                pulseOffset = rng:NextNumber(0, math.pi * 2),
                baseTransparency = rng:NextNumber(0.55, 0.85)
            })
        end
        
        local heartbeatConnection
        heartbeatConnection = RunService.Heartbeat:Connect(function(dt)
            for _, p in ipairs(particles) do
                if p.frame.Parent then
                    local currentPos = p.frame.Position
                    local newYScale = currentPos.Y.Scale - (p.speedY * dt)
                    local newXScale = currentPos.X.Scale + (p.speedX * dt)
                    
                    local alpha = 0.3 + 0.3 * math.sin(tick() * p.pulseSpeed + p.pulseOffset)
                    p.frame.BackgroundTransparency = math.clamp(p.baseTransparency - alpha, 0.15, 0.95)
                    
                    if newYScale < -0.05 then
                        newYScale = 1.05
                        newXScale = rng:NextNumber(0.01, 0.99)
                    end
                    
                    if newXScale < -0.05 then
                        newXScale = 1.05
                    elseif newXScale > 1.05 then
                        newXScale = -0.05
                    end
                    
                    p.frame.Position = UDim2.new(newXScale, 0, newYScale, 0)
                end
            end
        end)
        
        local LoadingLogo = Instance.new("ImageLabel")
        LoadingLogo.Size = UDim2.new(0, 68, 0, 68)
        LoadingLogo.Position = UDim2.new(0.5, 0, 0.4, 0)
        LoadingLogo.AnchorPoint = Vector2.new(0.5, 0.5)
        LoadingLogo.BackgroundTransparency = 1
        LoadingLogo.Image = LoadingLogoId
        LoadingLogo.ZIndex = 17
        LoadingLogo.Parent = LoadingFrame
        addThemeGradient(LoadingLogo)
        
        local logoTweenInfo = TweenInfo.new(1.8, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut, -1, true)
        local logoTween = TweenService:Create(LoadingLogo, logoTweenInfo, {
            Size = UDim2.new(0, 76, 0, 76)
        })
        logoTween:Play()
        
        local LoadingTitle = Label(LoadingFrame, Title, UDim2.new(0, 200, 0, 24), UDim2.new(0.5, -100, 0.4, 46), Library.C.TEXT, 18, true, 17)
        LoadingTitle.TextXAlignment = Enum.TextXAlignment.Center
        LoadingTitle.FontFace = Font.new("rbxasset://fonts/families/Montserrat.json", Enum.FontWeight.ExtraBold, Enum.FontStyle.Normal)
        
        local LoadingStatus = Label(LoadingFrame, "Starting modules...", UDim2.new(0, 300, 0, 16), UDim2.new(0.5, -150, 0.72, 0), Library.C.TEXT_DIM, 10, false, 17)
        LoadingStatus.TextXAlignment = Enum.TextXAlignment.Center
        
        local ProgressBarBg = Frame(LoadingFrame, UDim2.new(0, 280, 0, 5), UDim2.new(0.5, -140, 0.78, 0), Library.C.PANEL2, 17)
        Corner(ProgressBarBg, 3)
        
        local ProgressBarActive = Frame(ProgressBarBg, UDim2.new(0, 0, 1, 0), UDim2.new(0, 0, 0, 0), Library.C.ACCENT, 17)
        ProgressBarActive.BorderSizePixel = 0
        Corner(ProgressBarActive, 3)
        addThemeGradient(ProgressBarActive)
        
        local LoadingLog = Label(LoadingFrame, "", UDim2.new(0, 320, 0, 14), UDim2.new(0.5, -160, 0.83, 0), Color3.fromRGB(0, 160, 255), 10, false, 17)
        LoadingLog.TextXAlignment = Enum.TextXAlignment.Center
        LoadingLog.TextTransparency = 0.35
        LoadingLog.FontFace = Font.new("rbxasset://fonts/families/Jura.json", Enum.FontWeight.Medium, Enum.FontStyle.Normal)
        
        local assetsToPreload = {
            LoadingLogoId,
            LogoId,
            "rbxassetid://6015897843",
            "rbxassetid://10723344270",
            "rbxassetid://10747366434",
            "rbxassetid://10734933222",
        }
        
        task.spawn(function()
            pcall(function()
                ContentProvider:PreloadAsync(assetsToPreload)
            end)
        end)
        
        local logMessages = {
            "[BYPASS] Initializing Roblox Hyperion bypass...",
            "[BYPASS] Patching crash reporting memory addresses...",
            "[BYPASS] Bypassing security telemetry logs...",
            "[GET] game:GetService('Players').LocalPlayer active.",
            "[GET] game:GetService('Workspace').CurrentCamera active.",
            "[CORE] Registering metatable __index hook...",
            "[CORE] Registering metatable __namecall hook...",
            "[CORE] Hooking getgenv() and getregistry() APIs...",
            "[SECURITY] Spoofing user-agent data structure...",
            "[SECURITY] Disabling local memory integrity checks...",
            "[AIMBOT] Constructing camera offset coefficients...",
            "[AIMBOT] Preparing raycasting character filters...",
            "[AIMBOT] Hooking mouse movements to InputBegan...",
            "[ESP] Creating 2D box cache for PlayerGui...",
            "[ESP] Attaching CharacterAdded connections...",
            "[ESP] Drawing chams layout via CoreGui layer...",
            "[MOVEMENT] Overriding Humanoid.WalkSpeed setter...",
            "[MOVEMENT] Overriding Humanoid.JumpPower setter...",
            "[MOVEMENT] Speedhack & fly vector controllers loaded.",
            "[MOVEMENT] Bypassing Roblox character speed checks...",
            "[CFG] Loading default settings profile...",
            "[CFG] Profile applied successfully.",
            "[UI] Rendering Montserrat & Roboto font files...",
            "[UI] Rendering vector icon libraries...",
            "[SUCCESS] Absolute successfully loaded. Press INSERT!"
        }
        
        task.spawn(function()
            local index = 1
            while LoadingFrame and LoadingFrame.Parent do
                LoadingLog.Text = logMessages[index]
                index = (index % #logMessages) + 1
                task.wait(0.08)
            end
        end)
        
        task.spawn(function()
            local autoloadConfigName = ""
            local autoOk, autoData = pcall(readfile, FOLDER_NAME .. "/autoload.json")
            if autoOk and autoData then
                local ok3, decoded = pcall(function() return game:GetService("HttpService"):JSONDecode(autoData) end)
                if ok3 and decoded and decoded.autoload and decoded.autoload ~= "" then
                    autoloadConfigName = decoded.autoload
                end
            end

            local stages = {
                {time = 1.1, progress = 0.32, status = "Loading security keys..."},
                {time = 2.3, progress = 0.68, status = "Synchronizing database..."},
                {time = 3.2, progress = 0.86, status = "Preloading textures and components..."},
                {time = 4.0, progress = 1.00, status = autoloadConfigName ~= "" and ("Auto-loading config '" .. autoloadConfigName .. "'...") or "Finalizing initialization..."}
            }
            
            local lastTime = 0
            for _, stage in ipairs(stages) do
                local tweenTime = stage.time - lastTime
                LoadingStatus.Text = stage.status
                
                local tween = TweenService:Create(ProgressBarActive, TweenInfo.new(tweenTime, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
                    Size = UDim2.new(stage.progress, 0, 1, 0)
                })
                tween:Play()
                task.wait(tweenTime)
                lastTime = stage.time
            end

            -- Executar o auto-load se houver
            if autoloadConfigName ~= "" then
                local configPath = FOLDER_NAME .. "/" .. autoloadConfigName .. CONFIG_EXT
                local ok2, dataStr = pcall(readfile, configPath)
                if ok2 and dataStr then
                    local ok4, configDecoded = pcall(function() return game:GetService("HttpService"):JSONDecode(dataStr) end)
                    if ok4 and configDecoded then
                        if configDecoded.menuToggleKey then
                            pcall(function()
                                Window.MenuToggleKey = Enum.KeyCode[configDecoded.menuToggleKey] or Window.MenuToggleKey
                            end)
                        end
                        if configDecoded.theme and Library.Themes[configDecoded.theme] then
                            Window.CurrentThemeName = configDecoded.theme
                            updateUITheme(ScreenGui, Library.Themes[configDecoded.theme].ACCENT, Library.Themes[configDecoded.theme].ACCENT_D)
                        end
                        if configDecoded.values then
                            for flagName, val in pairs(configDecoded.values) do
                                local elemObj = Library.Elements[flagName]
                                if elemObj then
                                    elemObj:Set(val, true)
                                end
                            end
                        end
                        activeConfigName = autoloadConfigName
                        print("[Absolute] Autoloaded configuration '" .. autoloadConfigName .. "' successfully.")
                    end
                end
            end
            
            LoadingStatus.Text = "Ready!"
            task.wait(0.2)
            
            local fadeTween = TweenService:Create(LoadingFrame, TweenInfo.new(0.45, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
                GroupTransparency = 1
            })
            fadeTween:Play()
            
            fadeTween.Completed:Connect(function()
                if logoTween then logoTween:Cancel() end
                if heartbeatConnection then heartbeatConnection:Disconnect() end
                LoadingFrame:Destroy()
            end)
        end)
    end

    -- =============================================================================
    -- SECTION 10: LIFECYCLE & INPUT CONNECTIONS
    -- =============================================================================
    local toggleConn = UIS.InputBegan:Connect(function(inp, gp)
        if inp.KeyCode == Window.MenuToggleKey then
            toggleMenu(not menuVisible)
        end
    end)

    function Window:Unload()
        if toggleConn then toggleConn:Disconnect() end
        if camConnection then camConnection:Disconnect() end
        if dragInputConn then dragInputConn:Disconnect() end
        if lerpConn then lerpConn:Disconnect() end
        
        -- Limpar conexões dos sliders
        for _, elem in pairs(Library.Elements) do
            if elem.Connections then
                for _, conn in ipairs(elem.Connections) do
                    conn:Disconnect()
                end
            end
        end
        
        if ScreenGui then ScreenGui:Destroy() end
        if blurEffect then blurEffect:Destroy() end
    end

    -- Atualizador de status da chave
    task.spawn(function()
        while ScreenGui and ScreenGui.Parent do
            local text = formatTimeRemaining(KeyExpiration)
            if ProfileKey then
                ProfileKey.Text = "Key: " .. (keyUnlimited and "VIP" or text)
                if keyUnlimited then
                    ProfileKey.TextColor3 = Color3.fromRGB(255, 215, 0)
                end
            end
            if keyUnlimited then break end
            task.wait(1)
        end
    end)

    -- Atualizador de tema exposto na janela
    function Window:SetTheme(themeName)
        local tData = Library.Themes[themeName]
        if tData then
            Window.CurrentThemeName = themeName
            updateUITheme(ScreenGui, tData.ACCENT, tData.ACCENT_D)
        end
    end

    return Window
end

return Library
