
--==================================================
--                 FREESTXZ HUB
--                 NORLA EDITION
--                    V3.0
--==================================================

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")

local Player = Players.LocalPlayer
local PlayerGui = Player:WaitForChild("PlayerGui")

-- CONFIGURATION

local C = {
    Background = Color3.fromRGB(5, 8, 13),
    Sidebar = Color3.fromRGB(8, 12, 18),
    Card = Color3.fromRGB(16, 19, 25),
    Accent = Color3.fromRGB(0, 205, 245),
    White = Color3.fromRGB(240, 245, 250),
    Gray = Color3.fromRGB(135, 145, 160),
    Green = Color3.fromRGB(45, 220, 140),
    Red = Color3.fromRGB(230, 75, 85)
}

-- CLEAN OLD GUI

local old = PlayerGui:FindFirstChild("FREESTXZ")
if old then old:Destroy() end

local Gui = Instance.new("ScreenGui")
Gui.Name = "FREESTXZ"
Gui.ResetOnSpawn = false
Gui.IgnoreGuiInset = true
Gui.DisplayOrder = 100
Gui.Parent = PlayerGui

local function New(class, properties, parent)
    local obj = Instance.new(class)
    for k, v in pairs(properties) do
        obj[k] = v
    end
    obj.Parent = parent
    return obj
end

local function Corner(obj, radius)
    New("UICorner", {
        CornerRadius = UDim.new(0, radius)
    }, obj)
end

local function Stroke(obj, color, thickness)
    New("UIStroke", {
        Color = color,
        Thickness = thickness or 1,
        Transparency = 0.35
    }, obj)
end

local function Animate(obj, props)
    TweenService:Create(
        obj,
        TweenInfo.new(0.18, Enum.EasingStyle.Quart),
        props
    ):Play()
end

-- MAIN WINDOW

local Main = New("Frame", {
    Name = "Main",
    Size = UDim2.fromOffset(850, 500),
    Position = UDim2.new(0.5, -425, 0.5, -250),
    BackgroundColor3 = C.Background,
    BorderSizePixel = 0,
    ClipsDescendants = true
}, Gui)

Corner(Main, 15)
Stroke(Main, Color3.fromRGB(0, 120, 155), 1)

local Scale = New("UIScale", {
    Scale = 1
}, Main)

local function UpdateScale()
    local camera = workspace.CurrentCamera
    if not camera then return end

    local viewport = camera.ViewportSize

    Scale.Scale = math.min(
        1,
        viewport.X / 890,
        viewport.Y / 540
    )
end

UpdateScale()

if workspace.CurrentCamera then
    workspace.CurrentCamera:GetPropertyChangedSignal(
        "ViewportSize"
    ):Connect(UpdateScale)
end

-- HEADER

local Header = New("Frame", {
    Size = UDim2.new(1, 0, 0, 85),
    BackgroundColor3 = C.Background,
    BorderSizePixel = 0
}, Main)

local LogoIcon = New("TextLabel", {
    Position = UDim2.fromOffset(24, 25),
    Size = UDim2.fromOffset(40, 40),
    BackgroundColor3 = Color3.fromRGB(0, 45, 60),
    Text = "ϟ",
    TextColor3 = C.Accent,
    TextSize = 30,
    Font = Enum.Font.GothamBold
}, Header)

Corner(LogoIcon, 12)
Stroke(LogoIcon, C.Accent)

New("TextLabel", {
    Position = UDim2.fromOffset(75, 24),
    Size = UDim2.fromOffset(190, 27),
    BackgroundTransparency = 1,
    Text = "FREESTXZ",
    TextColor3 = C.White,
    TextSize = 23,
    Font = Enum.Font.GothamBold,
    TextXAlignment = Enum.TextXAlignment.Left
}, Header)

New("TextLabel", {
    Position = UDim2.fromOffset(76, 49),
    Size = UDim2.fromOffset(180, 17),
    BackgroundTransparency = 1,
    Text = "● ACTIVE  /  BLUE EDITION",
    TextColor3 = C.Green,
    TextSize = 10,
    Font = Enum.Font.GothamBold,
    TextXAlignment = Enum.TextXAlignment.Left
}, Header)

local FPS = New("TextLabel", {
    Position = UDim2.new(1, -160, 0, 24),
    Size = UDim2.fromOffset(65, 38),
    BackgroundTransparency = 1,
    Text = "FPS\n--",
    TextColor3 = C.Accent,
    TextSize = 12,
    Font = Enum.Font.GothamBold
}, Header)

local Minimize = New("TextButton", {
    Position = UDim2.new(1, -76, 0, 27),
    Size = UDim2.fromOffset(30, 30),
    BackgroundColor3 = C.Card,
    Text = "—",
    TextColor3 = C.White,
    TextSize = 17,
    Font = Enum.Font.GothamBold
}, Header)
Corner(Minimize, 7)

local Close = New("TextButton", {
    Position = UDim2.new(1, -38, 0, 27),
    Size = UDim2.fromOffset(30, 30),
    BackgroundColor3 = Color3.fromRGB(100, 35, 45),
    Text = "×",
    TextColor3 = C.Red,
    TextSize = 20,
    Font = Enum.Font.GothamBold
}, Header)
Corner(Close, 7)

-- SIDEBAR

local Sidebar = New("Frame", {
    Position = UDim2.fromOffset(0, 85),
    Size = UDim2.new(0, 190, 1, -85),
    BackgroundColor3 = C.Sidebar,
    BorderSizePixel = 0
}, Main)

New("UIListLayout", {
    Padding = UDim.new(0, 9),
    SortOrder = Enum.SortOrder.LayoutOrder
}, Sidebar)

New("UIPadding", {
    PaddingTop = UDim.new(0, 22),
    PaddingLeft = UDim.new(0, 12),
    PaddingRight = UDim.new(0, 12)
}, Sidebar)

local Content = New("Frame", {
    Position = UDim2.fromOffset(190, 85),
    Size = UDim2.new(1, -190, 1, -85),
    BackgroundColor3 = C.Background,
    BorderSizePixel = 0
}, Main)

-- PAGE HEADER

local PageTitle = New("TextLabel", {
    Position = UDim2.fromOffset(28, 17),
    Size = UDim2.new(0.7, 0, 0, 25),
    BackgroundTransparency = 1,
    Text = "CURRENT TAB: COMBAT",
    TextColor3 = C.White,
    TextSize = 14,
    Font = Enum.Font.GothamBold,
    TextXAlignment = Enum.TextXAlignment.Left
}, Content)

local PageDescription = New("TextLabel", {
    Position = UDim2.fromOffset(28, 43),
    Size = UDim2.new(0.8, 0, 0, 18),
    BackgroundTransparency = 1,
    Text = "FREESTXZ CONTROL PANEL",
    TextColor3 = C.Gray,
    TextSize = 10,
    Font = Enum.Font.Gotham,
    TextXAlignment = Enum.TextXAlignment.Left
}, Content)

local Scroll = New("ScrollingFrame", {
    Position = UDim2.fromOffset(24, 75),
    Size = UDim2.new(1, -48, 1, -95),
    BackgroundTransparency = 1,
    BorderSizePixel = 0,
    ScrollBarThickness = 3,
    ScrollBarImageColor3 = C.Accent,
    AutomaticCanvasSize = Enum.AutomaticSize.Y,
    CanvasSize = UDim2.new()
}, Content)

local Grid = New("UIGridLayout", {
    CellSize = UDim2.new(0.5, -9, 0, 105),
    CellPadding = UDim2.fromOffset(12, 12),
    SortOrder = Enum.SortOrder.LayoutOrder
}, Scroll)

-- NOTIFICATIONS

local function Notify(message)
    local notification = New("TextLabel", {
        Position = UDim2.new(1, -270, 1, -65),
        Size = UDim2.fromOffset(250, 42),
        BackgroundColor3 = C.Card,
        Text = message,
        TextColor3 = C.White,
        TextSize = 12,
        Font = Enum.Font.GothamBold,
        ZIndex = 10
    }, Gui)

    Corner(notification, 8)
    Stroke(notification, C.Accent)

    task.delay(2.5, function()
        if notification.Parent then
            notification:Destroy()
        end
    end)
end

-- STATE STORAGE

local States = {}

-- CARD CREATION

local function CreateCard(title, description)
    local Card = New("Frame", {
        BackgroundColor3 = C.Card,
        BorderSizePixel = 0
    }, Scroll)

    Corner(Card, 14)
    Stroke(Card, Color3.fromRGB(45, 55, 65))

    New("TextLabel", {
        Position = UDim2.fromOffset(16, 15),
        Size = UDim2.new(1, -30, 0, 22),
        BackgroundTransparency = 1,
        Text = "◈  " .. title,
        TextColor3 = C.White,
        TextSize = 13,
        Font = Enum.Font.GothamBold,
        TextXAlignment = Enum.TextXAlignment.Left
    }, Card)

    New("TextLabel", {
        Position = UDim2.fromOffset(16, 42),
        Size = UDim2.new(1, -30, 0, 34),
        BackgroundTransparency = 1,
        Text = description,
        TextColor3 = C.Gray,
        TextSize = 10,
        Font = Enum.Font.Gotham,
        TextWrapped = true,
        TextXAlignment = Enum.TextXAlignment.Left,
        TextYAlignment = Enum.TextYAlignment.Top
    }, Card)

    return Card
end

-- TOGGLE

local function AddToggle(title, description)
    local Card = CreateCard(title, description)

    local Switch = New("TextButton", {
        Position = UDim2.new(1, -57, 0, 16),
        Size = UDim2.fromOffset(40, 22),
        BackgroundColor3 = Color3.fromRGB(45, 50, 60),
        Text = "",
        AutoButtonColor = false
    }, Card)

    Corner(Switch, 20)

    local Dot = New("Frame", {
        Position = UDim2.fromOffset(3, 3),
        Size = UDim2.fromOffset(16, 16),
        BackgroundColor3 = C.White,
        BorderSizePixel = 0
    }, Switch)

    Corner(Dot, 20)

    States[title] = false

    Switch.MouseButton1Click:Connect(function()
        States[title] = not States[title]

        if States[title] then
            Animate(Switch, {
                BackgroundColor3 = C.Accent
            })
            Animate(Dot, {
                Position = UDim2.new(1, -19, 0, 3)
            })
        else
            Animate(Switch, {
                BackgroundColor3 = Color3.fromRGB(45, 50, 60)
            })
            Animate(Dot, {
                Position = UDim2.fromOffset(3, 3)
            })
        end

        Notify(title .. ": " ..
            (States[title] and "ON" or "OFF"))
    end)
end

-- SLIDER

local function AddSlider(title, min, max, default)
    local Card = CreateCard(title, "Adjust your preferred value")

    local Value = default

    local Number = New("TextLabel", {
        Position = UDim2.new(1, -55, 0, 16),
        Size = UDim2.fromOffset(40, 20),
        BackgroundTransparency = 1,
        Text = tostring(Value),
        TextColor3 = C.Accent,
        TextSize = 12,
        Font = Enum.Font.GothamBold
    }, Card)

    local Bar = New("TextButton", {
        Position = UDim2.fromOffset(16, 78),
        Size = UDim2.new(1, -32, 0, 6),
        BackgroundColor3 = Color3.fromRGB(45, 50, 60),
        Text = "",
        AutoButtonColor = false
    }, Card)

    Corner(Bar, 10)

    local Fill = New("Frame", {
        Size = UDim2.new(
            (default - min) / (max - min), 0, 1, 0
        ),
        BackgroundColor3 = C.Accent,
        BorderSizePixel = 0
    }, Bar)

    Corner(Fill, 10)

    local function Update(input)
        local percent = math.clamp(
            (input.Position.X - Bar.AbsolutePosition.X)
            / Bar.AbsoluteSize.X, 0, 1
        )

        Value = math.floor(min + (max - min) * percent)

        Number.Text = tostring(Value)

        Animate(Fill, {
            Size = UDim2.new(percent, 0, 1, 0)
        })
    end

    Bar.MouseButton1Down:Connect(function()
        local mouse = UIS:GetMouseLocation()
        Update({Position = mouse})
    end)

    UIS.InputChanged:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch then
            if UIS:IsMouseButtonPressed(Enum.UserInputType.MouseButton1)
            then
                local mouse = UIS:GetMouseLocation()
                if Bar.Parent then
                    local x = math.clamp(
                        mouse.X,
                        Bar.AbsolutePosition.X,
                        Bar.AbsolutePosition.X + Bar.AbsoluteSize.X
                    )
                    Update({Position = Vector2.new(x, mouse.Y)})
                end
            end
        end
    end)
end

-- PAGES

local Pages = {
    Combat = {
        {"Fast Punch", "Combat configuration preview"},
        {"Combat Info", "Display combat information"},
        {"Target Filters", "Configure display preferences"}
    },

    Visuals = {
        {"Show FPS", "Display performance counter"},
        {"Interface Glow", "Blue interface accent"},
        {"Notifications", "Enable interface notifications"}
    },

    Movement = {
        {"Movement Settings", "Movement preferences"},
        {"Speed Display", "Movement information"},
        {"Jump Display", "Jump information"}
    },

    Misc = {
        {"Performance Mode", "Reduce interface effects"},
        {"Compact Mode", "Compact interface preferences"},
        {"Sound Effects", "Interface sound preferences"}
    },

    Settings = {
        {"UI Scale", "Interface scale", 50, 100, 100},
        {"Transparency", "Interface transparency", 0, 50, 0},
        {"Accent Brightness", "Accent intensity", 1, 10, 7}
    }
}

local Tabs = {}

local function OpenPage(name)
    PageTitle.Text = "CURRENT TAB: " .. string.upper(name)
    PageDescription.Text = "FREESTXZ / " .. string.upper(name)

    for _, child in ipairs(Scroll:GetChildren()) do
        if child:IsA("Frame") then
            child:Destroy()
        end
    end

    for _, feature in ipairs(Pages[name]) do
        if feature[3] then
            AddSlider(
                feature[1],
                feature[3],
                feature[4],
                feature[5]
            )
        else
            AddToggle(feature[1], feature[2])
        end
    end

    for tabName, button in pairs(Tabs) do
        Animate(button, {
            BackgroundColor3 =
                tabName == name
                and Color3.fromRGB(0, 65, 85)
                or C.Sidebar,

            TextColor3 =
                tabName == name and C.Accent or C.Gray
        })
    end
end

-- NAVIGATION

local TabData = {
    {"Combat", "◎"},
    {"Visuals", "◉"},
    {"Movement", "✥"},
    {"Misc", "ϟ"},
    {"Settings", "⚙"}
}

for i, data in ipairs(TabData) do
    local name = data[1]

    local Button = New("TextButton", {
        Size = UDim2.new(1, 0, 0, 43),
        BackgroundColor3 = C.Sidebar,
        Text = data[2] .. "   " .. string.upper(name),
        TextColor3 = C.Gray,
        TextSize = 12,
        Font = Enum.Font.GothamBold,
        TextXAlignment = Enum.TextXAlignment.Left,
        LayoutOrder = i,
        AutoButtonColor = false
    }, Sidebar)

    Corner(Button, 7)

    New("UIPadding", {
        PaddingLeft = UDim.new(0, 12)
    }, Button)

    Tabs[name] = Button

    Button.MouseButton1Click:Connect(function()
        OpenPage(name)
    end)
end

-- PLAYER PANEL

local PlayerPanel = New("Frame", {
    Position = UDim2.new(0, 10, 1, -90),
    Size = UDim2.new(1, -20, 0, 65),
    BackgroundColor3 = C.Card
}, Sidebar)

Corner(PlayerPanel, 10)

New("TextLabel", {
    Position = UDim2.fromOffset(10, 8),
    Size = UDim2.new(1, -20, 0, 20),
    BackgroundTransparency = 1,
    Text = Player.DisplayName,
    TextColor3 = C.White,
    TextSize = 12,
    Font = Enum.Font.GothamBold,
    TextXAlignment = Enum.TextXAlignment.Left
}, PlayerPanel)

New("TextLabel", {
    Position = UDim2.fromOffset(10, 32),
    Size = UDim2.new(1, -20, 0, 18),
    BackgroundTransparency = 1,
    Text = "PLAYER / FREESTXZ",
    TextColor3 = C.Accent,
    TextSize = 9,
    Font = Enum.Font.GothamBold,
    TextXAlignment = Enum.TextXAlignment.Left
}, PlayerPanel)

-- DRAG SUPPORT

local dragging = false
local dragStart
local startPosition

Header.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then

        dragging = true
        dragStart = input.Position
        startPosition = Main.Position
    end
end)

UIS.InputChanged:Connect(function(input)
    if dragging and (
        input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch
    ) then

        local delta = input.Position - dragStart

        Main.Position = UDim2.new(
            startPosition.X.Scale,
            startPosition.X.Offset + delta.X,
            startPosition.Y.Scale,
            startPosition.Y.Offset + delta.Y
        )
    end
end)

UIS.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        dragging = false
    end
end)

-- FPS COUNTER

local frames = 0
local elapsed = 0

local fpsConnection = RunService.RenderStepped:Connect(function(dt)
    frames += 1
    elapsed += dt

    if elapsed >= 1 then
        FPS.Text = "FPS\n" .. frames
        frames = 0
        elapsed = 0
    end
end)

-- MINIMIZE

local minimized = false

Minimize.MouseButton1Click:Connect(function()
    minimized = not minimized

    if minimized then
        Main.Size = UDim2.fromOffset(850, 85)
        Minimize.Text = "+"
    else
        Main.Size = UDim2.fromOffset(850, 500)
        Minimize.Text = "—"
    end
end)

-- UNLOAD

Close.MouseButton1Click:Connect(function()
    fpsConnection:Disconnect()
    Gui:Destroy()
end)

-- START

OpenPage("Combat")
Notify("FREESTXZ HUB V3 LOADED")

print("FREESTXZ HUB V3 - NORLA EDITION")
