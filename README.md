
-- Criando a Interface Principal
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "FrestXZ_Hub"
ScreenGui.ResetOnSpawn = false
ScreenGui.Parent = game.Players.LocalPlayer:WaitForChild("PlayerGui")

-- Fundo Escuro Principal (Background)
local MainFrame = Instance.new("Frame")
MainFrame.Name = "MainFrame"
MainFrame.Size = UDim2.new(0, 800, 0, 450)
MainFrame.Position = UDim2.new(0.5, -400, 0.5, -225)
MainFrame.BackgroundColor3 = Color3.fromRGB(10, 15, 25)
MainFrame.BorderSizePixel = 0
MainFrame.Parent = ScreenGui

-- Borda Azul Neon
local UICorner = Instance.new("UICorner")
UICorner.CornerRadius = UDim.new(0, 10)
UICorner.Parent = MainFrame

local UIStroke = Instance.new("UIStroke")
UIStroke.Color = Color3.fromRGB(0, 150, 255)
UIStroke.Thickness = 2
UIStroke.Parent = MainFrame

-- Cabeçalho (Header)
local Header = Instance.new("Frame")
Header.Name = "Header"
Header.Size = UDim2.new(1, 0, 0, 60)
Header.BackgroundColor3 = Color3.fromRGB(5, 10, 20)
Header.Parent = MainFrame

local HeaderCorner = Instance.new("UICorner")
HeaderCorner.CornerRadius = UDim.new(0, 10)
HeaderCorner.Parent = Header

-- Título (FRESTXZ)
local Title = Instance.new("TextLabel")
Title.Name = "Title"
Title.Size = UDim2.new(0, 300, 1, 0)
Title.Position = UDim2.new(0, 20, 0, 0)
Title.BackgroundTransparency = 1
Title.Text = "FRESTXZ"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.Font = Enum.Font.FredokaOne
Title.TextSize = 36
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.Parent = Header

-- Subtítulo (SCRIPT HUB)
local Subtitle = Instance.new("TextLabel")
Subtitle.Size = UDim2.new(0, 300, 0, 20)
Subtitle.Position = UDim2.new(0, 135, 0, 45)
Subtitle.BackgroundTransparency = 1
Subtitle.Text = "- S C R I P T  H U B -"
Subtitle.TextColor3 = Color3.fromRGB(150, 150, 150)
Subtitle.Font = Enum.Font.GothamBold
Subtitle.TextSize = 14
Subtitle.Parent = Header

-- Menu Lateral (Sidebar)
local Sidebar = Instance.new("Frame")
Sidebar.Name = "Sidebar"
Sidebar.Size = UDim2.new(0, 180, 1, -60)
Sidebar.Position = UDim2.new(0, 0, 0, 60)
Sidebar.BackgroundColor3 = Color3.fromRGB(8, 12, 20)
Sidebar.Parent = MainFrame

local SidebarCorner = Instance.new("UICorner")
SidebarCorner.CornerRadius = UDim.new(0, 10)
SidebarCorner.Parent = Sidebar

-- Botões do Menu Lateral (Exemplo: Home)
local HomeBtn = Instance.new("TextButton")
HomeBtn.Size = UDim2.new(0.9, 0, 0, 40)
HomeBtn.Position = UDim2.new(0.05, 0, 0, 20)
HomeBtn.BackgroundColor3 = Color3.fromRGB(0, 100, 255)
HomeBtn.Text = "  Home"
HomeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
HomeBtn.Font = Enum.Font.GothamBold
HomeBtn.TextSize = 14
HomeBtn.TextXAlignment = Enum.TextXAlignment.Left
HomeBtn.Parent = Sidebar

local HomeBtnCorner = Instance.new("UICorner")
HomeBtnCorner.CornerRadius = UDim.new(0, 5)
HomeBtnCorner.Parent = HomeBtn

-- Área Central (Bem-vindo)
local CenterFrame = Instance.new("Frame")
CenterFrame.Name = "CenterFrame"
CenterFrame.Size = UDim2.new(0, 400, 0, 100)
CenterFrame.Position = UDim2.new(0, 200, 0, 80)
CenterFrame.BackgroundColor3 = Color3.fromRGB(12, 18, 30)
CenterFrame.Parent = MainFrame

local CenterCorner = Instance.new("UICorner")
CenterCorner.CornerRadius = UDim.new(0, 8)
CenterCorner.Parent = CenterFrame

local WelcomeText = Instance.new("TextLabel")
WelcomeText.Size = UDim2.new(1, -20, 0, 30)
WelcomeText.Position = UDim2.new(0, 10, 0, 15)
WelcomeText.BackgroundTransparency = 1
WelcomeText.Text = "Bem-vindo ao FRESTXZ!"
WelcomeText.TextColor3 = Color3.fromRGB(255, 255, 255)
WelcomeText.Font = Enum.Font.GothamBold
WelcomeText.TextSize = 20
WelcomeText.TextXAlignment = Enum.TextXAlignment.Left
WelcomeText.Parent = CenterFrame

local DescText = Instance.new("TextLabel")
DescText.Size = UDim2.new(1, -20, 0, 20)
DescText.Position = UDim2.new(0, 10, 0, 50)
DescText.BackgroundTransparency = 1
DescText.Text = "Seu script hub mais completo e poderoso."
DescText.TextColor3 = Color3.fromRGB(150, 150, 150)
DescText.Font = Enum.Font.Gotham
DescText.TextSize = 14
DescText.TextXAlignment = Enum.TextXAlignment.Left
DescText.Parent = CenterFrame

-- Painel Direito (Configurações Rápidas)
local RightPanel = Instance.new("Frame")
RightPanel.Name = "RightPanel"
RightPanel.Size = UDim2.new(0, 180, 0, 250)
RightPanel.Position = UDim2.new(1, -200, 0, 80)
RightPanel.BackgroundColor3 = Color3.fromRGB(12, 18, 30)
RightPanel.Parent = MainFrame

local RightCorner = Instance.new("UICorner")
RightCorner.CornerRadius = UDim.new(0, 8)
RightCorner.Parent = RightPanel

local RightTitle = Instance.new("TextLabel")
RightTitle.Size = UDim2.new(1, -20, 0, 30)
RightTitle.Position = UDim2.new(0, 10, 0, 10)
RightTitle.BackgroundTransparency = 1
RightTitle.Text = "⚙ Configurações Rápidas"
RightTitle.TextColor3 = Color3.fromRGB(255, 255, 255)
RightTitle.Font = Enum.Font.GothamBold
RightTitle.TextSize = 14
RightTitle.TextXAlignment = Enum.TextXAlignment.Left
RightTitle.Parent = RightPanel

-- Exemplo de Toggle (Modo UNC)
local ToggleFrame = Instance.new("Frame")
ToggleFrame.Size = UDim2.new(1, -20, 0, 30)
ToggleFrame.Position = UDim2.new(0, 10, 0, 50)
ToggleFrame.BackgroundTransparency = 1
ToggleFrame.Parent = RightPanel

local ToggleLabel = Instance.new("TextLabel")
ToggleLabel.Size = UDim2.new(0, 120, 1, 0)
ToggleLabel.BackgroundTransparency = 1
ToggleLabel.Text = "⚡ Modo UNC"
ToggleLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
ToggleLabel.Font = Enum.Font.Gotham
ToggleLabel.TextSize = 13
ToggleLabel.TextXAlignment = Enum.TextXAlignment.Left
ToggleLabel.Parent = ToggleFrame

local ToggleBg = Instance.new("Frame")
ToggleBg.Size = UDim2.new(0, 40, 0, 20)
ToggleBg.Position = UDim2.new(1, -40, 0, 5)
ToggleBg.BackgroundColor3 = Color3.fromRGB(0, 100, 255)
ToggleBg.Parent = ToggleFrame

local ToggleCorner = Instance.new("UICorner")
ToggleCorner.CornerRadius = UDim.new(1, 0)
ToggleCorner.Parent = ToggleBg

local ToggleCircle = Instance.new("Frame")
ToggleCircle.Size = UDim2.new(0, 16, 0, 16)
ToggleCircle.Position = UDim2.new(1, -18, 0, 2)
ToggleCircle.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
ToggleCircle.Parent = ToggleBg

local CircleCorner = Instance.new("UICorner")
CircleCorner.CornerRadius = UDim.new(1, 0)
CircleCorner.Parent = ToggleCircle

-- Botão de Fechar (X)
local CloseBtn = Instance.new("TextButton")
CloseBtn.Size = UDim2.new(0, 30, 0, 30)
CloseBtn.Position = UDim2.new(1, -40, 0, 15)
CloseBtn.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
CloseBtn.Text = "X"
CloseBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.TextSize = 14
CloseBtn.Parent = Header

local CloseCorner = Instance.new("UICorner")
CloseCorner.CornerRadius = UDim.new(0, 5)
CloseCorner.Parent = CloseBtn

CloseBtn.MouseButton1Click:Connect(function()
    ScreenGui:Destroy()
end)

-- Arrastar a Interface (Drag)
local dragging = false
local dragInput, mousePos, framePos

Header.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        mousePos = input.Position
        framePos = MainFrame.Position
        
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                dragging = false
            end
        end)
    end
end)

Header.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement then
        dragInput = input
    end
end)

game:GetService("UserInputService").InputChanged:Connect(function(input)
    if input == dragInput and dragging then
        local delta = input.Position - mousePos
        MainFrame.Position = UDim2.new(framePos.X.Scale, framePos.X.Offset + delta.X, framePos.Y.Scale, framePos.Y.Offset + delta.Y)
    end
end)
