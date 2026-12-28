
--[[
    COISAX HUB
    Build A Boat For Treasure
    Auto Farm + Player
]]

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")

local Player = Players.LocalPlayer
local PlayerGui = Player:WaitForChild("PlayerGui")

local Settings = {
    Running = false,
    Closed = false,
    Stage = 1,
    Delay = 2,
    PlatformEnabled = true,
    ChestDelay = 5,
    InfiniteJump = false
}

local Platform: Part? = nil
local Connections: {RBXScriptConnection} = {}

local NormalStages = workspace:WaitForChild("BoatStages"):WaitForChild("NormalStages")

-- VALORES ORIGINAIS DO PLAYER

local OriginalGravity = workspace.Gravity
local OriginalWalkSpeed = 16
local OriginalJumpPower = 50
local OriginalJumpHeight = 7.2

local function GetHumanoid(): Humanoid?
    local character = Player.Character
    if not character then
        return nil
    end

    return character:FindFirstChildOfClass("Humanoid")
end

local function SaveOriginalStats()
    local humanoid = GetHumanoid()

    if humanoid then
        OriginalWalkSpeed = humanoid.WalkSpeed
        OriginalJumpPower = humanoid.JumpPower
        OriginalJumpHeight = humanoid.JumpHeight
    end
end

SaveOriginalStats()

local Colors = {
    Background = Color3.fromRGB(15, 17, 25),
    Sidebar = Color3.fromRGB(20, 23, 34),
    Panel = Color3.fromRGB(27, 31, 45),
    Button = Color3.fromRGB(37, 43, 61),
    Accent = Color3.fromRGB(0, 190, 255),
    Text = Color3.fromRGB(245, 247, 255),
    SubText = Color3.fromRGB(145, 155, 175),
    Red = Color3.fromRGB(235, 65, 80),
    Green = Color3.fromRGB(50, 210, 130)
}

-- CRIAÇÃO DE OBJETOS

local function Create(className: string, properties: {[string]: any}, parent: Instance): Instance
    local object = Instance.new(className)

    for property, value in pairs(properties) do
        (object :: any)[property] = value
    end

    object.Parent = parent
    return object
end

local function Corner(parent: Instance, radius: number?)
    Create("UICorner", {
        CornerRadius = UDim.new(0, radius or 8)
    }, parent)
end

local function Stroke(parent: Instance, color: Color3?, transparency: number?)
    Create("UIStroke", {
        Color = color or Colors.Accent,
        Thickness = 1,
        Transparency = transparency or 0.5
    }, parent)
end

local function AddConnection(connection: RBXScriptConnection)
    table.insert(Connections, connection)
end

-- GUI PRINCIPAL

local Screen = Create("ScreenGui", {
    Name = "COISAX_HUB",
    ResetOnSpawn = false,
    ZIndexBehavior = Enum.ZIndexBehavior.Sibling
}, PlayerGui) :: ScreenGui

local Main = Create("Frame", {
    Name = "Main",
    Size = UDim2.fromOffset(590, 430),
    Position = UDim2.new(0.5, -295, 0.5, -215),
    BackgroundColor3 = Colors.Background,
    BorderSizePixel = 0
}, Screen) :: Frame

Corner(Main, 14)
Stroke(Main, Colors.Accent, 0.25)

-- CABEÇALHO

local Header = Create("Frame", {
    Size = UDim2.new(1, 0, 0, 55),
    BackgroundColor3 = Colors.Panel,
    BorderSizePixel = 0
}, Main) :: Frame

Corner(Header, 14)

Create("Frame", {
    Size = UDim2.new(1, 0, 0, 15),
    Position = UDim2.new(0, 0, 1, -15),
    BackgroundColor3 = Colors.Panel,
    BorderSizePixel = 0
}, Header)

Create("TextLabel", {
    Size = UDim2.new(0, 250, 1, 0),
    Position = UDim2.fromOffset(18, 0),
    BackgroundTransparency = 1,
    Text = "COISAX HUB",
    TextColor3 = Colors.Accent,
    TextSize = 23,
    Font = Enum.Font.GothamBold,
    TextXAlignment = Enum.TextXAlignment.Left
}, Header)

Create("TextLabel", {
    Size = UDim2.new(0, 180, 1, 0),
    Position = UDim2.fromOffset(175, 0),
    BackgroundTransparency = 1,
    Text = "BUILD A BOAT",
    TextColor3 = Colors.SubText,
    TextSize = 10,
    Font = Enum.Font.GothamBold,
    TextXAlignment = Enum.TextXAlignment.Left
}, Header)

local CloseButton = Create("TextButton", {
    Size = UDim2.fromOffset(34, 34),
    Position = UDim2.new(1, -45, 0, 10),
    BackgroundColor3 = Colors.Red,
    Text = "X",
    TextColor3 = Colors.Text,
    TextSize = 17,
    Font = Enum.Font.GothamBold
}, Header) :: TextButton

Corner(CloseButton, 9)

-- ARRASTAR JANELA

local dragging = false
local dragStart: Vector3? = nil
local startPosition: UDim2? = nil

AddConnection(Header.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        dragStart = input.Position
        startPosition = Main.Position
    end
end))

AddConnection(UserInputService.InputChanged:Connect(function(input)
    if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
        if dragStart and startPosition then
            local delta = input.Position - dragStart

            Main.Position = UDim2.new(
                startPosition.X.Scale,
                startPosition.X.Offset + delta.X,
                startPosition.Y.Scale,
                startPosition.Y.Offset + delta.Y
            )
        end
    end
end))

AddConnection(UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = false
    end
end))

-- MENU LATERAL

local Sidebar = Create("Frame", {
    Size = UDim2.new(0, 145, 1, -65),
    Position = UDim2.fromOffset(0, 60),
    BackgroundColor3 = Colors.Sidebar,
    BorderSizePixel = 0
}, Main) :: Frame

Create("UIPadding", {
    PaddingTop = UDim.new(0, 15),
    PaddingLeft = UDim.new(0, 10),
    PaddingRight = UDim.new(0, 10)
}, Sidebar)

Create("UIListLayout", {
    Padding = UDim.new(0, 9),
    SortOrder = Enum.SortOrder.LayoutOrder
}, Sidebar)

-- ÁREA DAS ABAS

local Content = Create("Frame", {
    Size = UDim2.new(1, -160, 1, -70),
    Position = UDim2.fromOffset(155, 65),
    BackgroundTransparency = 1
}, Main) :: Frame

local Pages: {[string]: ScrollingFrame} = {}
local TabButtons: {[string]: TextButton} = {}

local function CreatePage(name: string): ScrollingFrame
    local page = Create("ScrollingFrame", {
        Name = name,
        Size = UDim2.fromScale(1, 1),
        BackgroundTransparency = 1,
        BorderSizePixel = 0,
        ScrollBarThickness = 3,
        ScrollBarImageColor3 = Colors.Accent,
        CanvasSize = UDim2.new(0, 0, 0, 0),
        Visible = false
    }, Content) :: ScrollingFrame

    local layout = Create("UIListLayout", {
        Padding = UDim.new(0, 10),
        SortOrder = Enum.SortOrder.LayoutOrder
    }, page) :: UIListLayout

    Create("UIPadding", {
        PaddingTop = UDim.new(0, 5),
        PaddingLeft = UDim.new(0, 5),
        PaddingRight = UDim.new(0, 10),
        PaddingBottom = UDim.new(0, 10)
    }, page)

    AddConnection(layout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
        page.CanvasSize = UDim2.new(0, 0, 0, layout.AbsoluteContentSize.Y + 20)
    end))

    Pages[name] = page
    return page
end

local function CreateTab(name: string, icon: string): ScrollingFrame
    local button = Create("TextButton", {
        Size = UDim2.new(1, 0, 0, 39),
        BackgroundColor3 = Colors.Button,
        Text = icon .. "  " .. name,
        TextColor3 = Colors.SubText,
        TextSize = 12,
        Font = Enum.Font.GothamBold,
        AutoButtonColor = true
    }, Sidebar) :: TextButton

    Corner(button, 8)

    local page = CreatePage(name)

    AddConnection(button.MouseButton1Click:Connect(function()
        for pageName, otherPage in pairs(Pages) do
            otherPage.Visible = pageName == name
        end

        for tabName, otherButton in pairs(TabButtons) do
            otherButton.BackgroundColor3 =
                tabName == name and Colors.Accent or Colors.Button

            otherButton.TextColor3 =
                tabName == name and Colors.Text or Colors.SubText
        end
    end))

    TabButtons[name] = button
    return page
end

-- ELEMENTOS DAS ABAS

local function Section(parent: Instance, title: string)
    return Create("TextLabel", {
        Size = UDim2.new(1, 0, 0, 27),
        BackgroundTransparency = 1,
        Text = title,
        TextColor3 = Colors.Accent,
        TextSize = 13,
        Font = Enum.Font.GothamBold,
        TextXAlignment = Enum.TextXAlignment.Left
    }, parent) :: TextLabel
end

local function Button(parent: Instance, title: string, callback: () -> (), color: Color3?): TextButton
    local button = Create("TextButton", {
        Size = UDim2.new(1, 0, 0, 38),
        BackgroundColor3 = color or Colors.Button,
        Text = title,
        TextColor3 = Colors.Text,
        TextSize = 12,
        Font = Enum.Font.GothamBold,
        AutoButtonColor = true
    }, parent) :: TextButton

    Corner(button, 8)
    AddConnection(button.MouseButton1Click:Connect(callback))

    return button
end

local function Info(parent: Instance, title: string): TextLabel
    return Create("TextLabel", {
        Size = UDim2.new(1, 0, 0, 28),
        BackgroundColor3 = Colors.Panel,
        Text = "  " .. title,
        TextColor3 = Colors.SubText,
        TextSize = 11,
        Font = Enum.Font.Gotham,
        TextXAlignment = Enum.TextXAlignment.Left
    }, parent) :: TextLabel
end

local function TextBox(parent: Instance, placeholder: string, defaultValue: any): TextBox
    local box = Create("TextBox", {
        Size = UDim2.new(1, 0, 0, 36),
        BackgroundColor3 = Colors.Panel,
        Text = tostring(defaultValue),
        PlaceholderText = placeholder,
        TextColor3 = Colors.Text,
        PlaceholderColor3 = Colors.SubText,
        TextSize = 12,
        Font = Enum.Font.Gotham,
        ClearTextOnFocus = false
    }, parent) :: TextBox

    Corner(box, 8)
    return box
end

-- CRIAR ABAS

local HomePage = CreateTab("Início", "⌂")
local FarmPage = CreateTab("Farm", "⚡")
local PlayerPage = CreateTab("Player", "♟")
local ConfigPage = CreateTab("Config", "⚙")
local VisualPage = CreateTab("Visual", "◈")

-- STATUS

local StatusLabel = Info(HomePage, "Status: Parado")
local StageLabel = Info(HomePage, "Fase selecionada: 1")
local DelayLabel = Info(HomePage, "Intervalo: 2 segundos")

Section(HomePage, "CONTROLE DO AUTO FARM")

local StartButton: TextButton

-- PERSONAGEM E PLATAFORMA

local function GetCharacter(): (Model?, BasePart?)
    local character = Player.Character

    if not character then
        return nil, nil
    end

    local humanoid = character:FindFirstChildOfClass("Humanoid")
    local root = character:FindFirstChild("HumanoidRootPart")

    if not humanoid or not root or not root:IsA("BasePart") then
        return nil, nil
    end

    if humanoid.Health <= 0 then
        return nil, nil
    end

    return character, root
end

local function RemovePlatform()
    if Platform then
        Platform:Destroy()
        Platform = nil
    end
end

local function CreatePlatform(position: Vector3)
    if not Settings.PlatformEnabled then
        RemovePlatform()
        return
    end

    if not Platform then
        local newPlatform = Instance.new("Part")
        newPlatform.Name = "COISAX_Support"
        newPlatform.Size = Vector3.new(16, 1, 16)
        newPlatform.Anchored = true
        newPlatform.CanCollide = true
        newPlatform.CanTouch = false
        newPlatform.CanQuery = false
        newPlatform.Transparency = 0.2
        newPlatform.Material = Enum.Material.Neon
        newPlatform.Color = Colors.Accent
        newPlatform.Parent = workspace

        Platform = newPlatform
    end

    local currentPlatform = Platform
    if currentPlatform then
        currentPlatform.Position = position - Vector3.new(0, 6, 0)
    end
end

local function GetStagePart(number: number): BasePart?
    local stage = NormalStages:FindFirstChild("CaveStage" .. number)

    if not stage then
        return nil
    end

    local darkness = stage:FindFirstChild("DarknessPart", true)

    if darkness and darkness:IsA("BasePart") then
        return darkness
    end

    return nil
end

local function TeleportTo(part: BasePart): boolean
    local character, root = GetCharacter()

    if not character or not root then
        return false
    end

    local target = part.CFrame + Vector3.new(0, 2, 0)

    CreatePlatform(target.Position)
    character:PivotTo(target)

    task.wait(0.35)
    return true
end

local function TeleportToStage(number: number): boolean
    local part = GetStagePart(number)

    if not part then
        StatusLabel.Text = "Status: Fase " .. number .. " não encontrada"
        return false
    end

    if TeleportTo(part) then
        Settings.Stage = number
        StageLabel.Text = "Fase selecionada: " .. number
        StatusLabel.Text = "Status: Na fase " .. number
        return true
    end

    StatusLabel.Text = "Status: Personagem indisponível"
    return false
end

local function TeleportToChest(): boolean
    local chest = NormalStages:FindFirstChild("TheEnd")

    if not chest then
        StatusLabel.Text = "Status: Baú não encontrado"
        return false
    end

    local goldenChest = chest:FindFirstChild("GoldenChest", true)
    local trigger = goldenChest and goldenChest:FindFirstChild("Trigger", true)

    if not trigger or not trigger:IsA("BasePart") then
        StatusLabel.Text = "Status: Baú não encontrado"
        return false
    end

    local character, root = GetCharacter()

    if not character or not root then
        return false
    end

    local target = trigger.CFrame
        * CFrame.new(-5, -1.7, 0)
        * CFrame.Angles(0, math.rad(-90), 0)

    CreatePlatform(target.Position)
    character:PivotTo(target)

    StatusLabel.Text = "Status: Chegou ao baú"
    return true
end

-- AUTO FARM

local function StopFarm()
    Settings.Running = false

    if StartButton then
        StartButton.Text = "▶  INICIAR AUTO FARM"
        StartButton.BackgroundColor3 = Colors.Green
    end

    StatusLabel.Text = "Status: Parado"
end

local function StartFarm()
    if Settings.Running or Settings.Closed then
        return
    end

    Settings.Running = true
    StartButton.Text = "■  PARAR AUTO FARM"
    StartButton.BackgroundColor3 = Colors.Red
    StatusLabel.Text = "Status: Farmando..."

    task.spawn(function()
        while Settings.Running and not Settings.Closed do
            local completed = true

            for i = 1, 10 do
                if not Settings.Running or Settings.Closed then
                    completed = false
                    break
                end

                local part = GetStagePart(i)

                if not part then
                    StatusLabel.Text = "Status: Fase " .. i .. " não encontrada"
                    completed = false
                    break
                end

                Settings.Stage = i
                StageLabel.Text = "Fase atual: " .. i
                StatusLabel.Text = "Status: Indo para fase " .. i

                if not TeleportTo(part) then
                    completed = false
                    break
                end

                task.wait(Settings.Delay)
            end

            if not Settings.Running or Settings.Closed then
                break
            end

            if completed then
                StatusLabel.Text = "Status: Indo para o baú"

                if TeleportToChest() then
                    task.wait(Settings.ChestDelay)

                    local oldCharacter = Player.Character
                    StatusLabel.Text = "Status: Aguardando renascimento"

                    local newCharacter = nil
                    local startTime = os.clock()

                    repeat
                        task.wait(0.2)

                        if Player.Character and Player.Character ~= oldCharacter then
                            newCharacter = Player.Character
                        end
                    until newCharacter
                        or os.clock() - startTime >= 25
                        or not Settings.Running
                        or Settings.Closed

                    if newCharacter then
                        task.wait(3)
                    elseif Settings.Running and not Settings.Closed then
                        StatusLabel.Text = "Status: Renascimento não detectado"
                        StopFarm()
                        break
                    end
                else
                    StopFarm()
                    break
                end
            else
                StopFarm()
                break
            end
        end

        if Settings.Running and not Settings.Closed then
            StopFarm()
        end
    end)
end

-- ABA INÍCIO

Section(HomePage, "BEM-VINDO AO COISAX HUB")

Create("TextLabel", {
    Size = UDim2.new(1, 0, 0, 45),
    BackgroundTransparency = 1,
    Text = "Auto Farm para Build A Boat For Treasure",
    TextColor3 = Colors.Text,
    TextSize = 13,
    Font = Enum.Font.Gotham,
    TextWrapped = true
}, HomePage)

StartButton = Button(HomePage, "▶  INICIAR AUTO FARM", function()
    if Settings.Running then
        StopFarm()
    else
        StartFarm()
    end
end, Colors.Green)

Button(HomePage, "♻  REINICIAR FARM", function()
    StopFarm()
    task.wait(0.2)
    StartFarm()
end)

Section(HomePage, "INFORMAÇÕES")
Info(HomePage, "Hub: COISAX HUB")
Info(HomePage, "Jogo: Build A Boat For Treasure")
Info(HomePage, "Fases automáticas: 1 até 10")

-- ABA FARM

Section(FarmPage, "TELEPORTE")

local StageBox = TextBox(FarmPage, "Número da fase (1-10)", "1")

Button(FarmPage, "TELEPORTAR PARA FASE", function()
    local number = tonumber(StageBox.Text)

    if not number or number < 1 or number > 10 then
        StatusLabel.Text = "Status: Escolha uma fase de 1 a 10"
        return
    end

    TeleportToStage(math.floor(number))
end)

Button(FarmPage, "FASE ANTERIOR", function()
    Settings.Stage = math.clamp(Settings.Stage - 1, 1, 10)
    StageBox.Text = tostring(Settings.Stage)
    TeleportToStage(Settings.Stage)
end)

Button(FarmPage, "PRÓXIMA FASE", function()
    Settings.Stage = math.clamp(Settings.Stage + 1, 1, 10)
    StageBox.Text = tostring(Settings.Stage)
    TeleportToStage(Settings.Stage)
end)

Button(FarmPage, "TELEPORTAR PARA O BAÚ", function()
    TeleportToChest()
end)

Section(FarmPage, "CONTROLE")

Button(FarmPage, "PARAR AUTO FARM", function()
    StopFarm()
end, Colors.Red)

-- ABA PLAYER

Section(PlayerPage, "MOVIMENTAÇÃO")

Info(PlayerPage, "Ajuste os atributos do seu personagem.")

local SpeedBox = TextBox(PlayerPage, "Velocidade (1-200)", "16")

Button(PlayerPage, "APLICAR VELOCIDADE", function()
    local value = tonumber(SpeedBox.Text)
    local humanoid = GetHumanoid()

    if not value or value < 1 or value > 200 then
        StatusLabel.Text = "Status: Velocidade deve ser de 1 a 200"
        return
    end

    if humanoid then
        humanoid.WalkSpeed = value
        StatusLabel.Text = "Status: Velocidade alterada"
    end
end)

local JumpBox = TextBox(PlayerPage, "Força do pulo (1-200)", "50")

Button(PlayerPage, "APLICAR PULO", function()
    local value = tonumber(JumpBox.Text)
    local humanoid = GetHumanoid()

    if not value or value < 1 or value > 200 then
        StatusLabel.Text = "Status: Pulo deve ser de 1 a 200"
        return
    end

    if humanoid then
        humanoid.UseJumpPower = true
        humanoid.JumpPower = value
        StatusLabel.Text = "Status: Pulo alterado"
    end
end)

Section(PlayerPage, "FUNÇÕES EXTRAS")

local InfiniteJumpButton: TextButton

local function UpdateInfiniteJumpButton()
    if Settings.InfiniteJump then
        InfiniteJumpButton.Text = "PULO INFINITO: ATIVADO"
        InfiniteJumpButton.BackgroundColor3 = Colors.Green
    else
        InfiniteJumpButton.Text = "PULO INFINITO: DESATIVADO"
        InfiniteJumpButton.BackgroundColor3 = Colors.Red
    end
end

InfiniteJumpButton = Button(PlayerPage, "PULO INFINITO: DESATIVADO", function()
    Settings.InfiniteJump = not Settings.InfiniteJump
    UpdateInfiniteJumpButton()

    StatusLabel.Text = Settings.InfiniteJump
        and "Status: Pulo infinito ativado"
        or "Status: Pulo infinito desativado"
end, Colors.Red)

AddConnection(UserInputService.JumpRequest:Connect(function()
    if not Settings.InfiniteJump or Settings.Closed then
        return
    end

    local humanoid = GetHumanoid()

    if humanoid then
        humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
    end
end))

local GravityBox = TextBox(PlayerPage, "Gravidade (1-300)", tostring(OriginalGravity))

Button(PlayerPage, "APLICAR GRAVIDADE", function()
    local value = tonumber(GravityBox.Text)

    if not value or value < 1 or value > 300 then
        StatusLabel.Text = "Status: Gravidade deve ser de 1 a 300"
        return
    end

    workspace.Gravity = value
    StatusLabel.Text = "Status: Gravidade alterada"
end)

Button(PlayerPage, "RESTAURAR PLAYER", function()
    local humanoid = GetHumanoid()

    if humanoid then
        humanoid.WalkSpeed = OriginalWalkSpeed
        humanoid.UseJumpPower = true
        humanoid.JumpPower = OriginalJumpPower
        humanoid.JumpHeight = OriginalJumpHeight
    end

    workspace.Gravity = OriginalGravity

    SpeedBox.Text = tostring(OriginalWalkSpeed)
    JumpBox.Text = tostring(OriginalJumpPower)
    GravityBox.Text = tostring(OriginalGravity)

    Settings.InfiniteJump = false
    UpdateInfiniteJumpButton()

    StatusLabel.Text = "Status: Atributos restaurados"
end, Colors.Accent)

-- ABA CONFIG

Section(ConfigPage, "VELOCIDADE DO FARM")
Info(ConfigPage, "Tempo de espera entre cada fase")

local DelayBox = TextBox(ConfigPage, "Tempo em segundos", Settings.Delay)

Button(ConfigPage, "APLICAR VELOCIDADE", function()
    local value = tonumber(DelayBox.Text)

    if value and value >= 0.5 and value <= 15 then
        Settings.Delay = value
        DelayLabel.Text = "Intervalo: " .. value .. " segundos"
        StatusLabel.Text = "Status: Velocidade atualizada"
    else
        StatusLabel.Text = "Status: Use um valor entre 0.5 e 15"
    end
end)

Info(ConfigPage, "Tempo de espera depois de chegar ao baú")

local ChestBox = TextBox(ConfigPage, "Tempo em segundos", Settings.ChestDelay)

Button(ConfigPage, "APLICAR TEMPO DO BAÚ", function()
    local value = tonumber(ChestBox.Text)

    if value and value >= 0 and value <= 30 then
        Settings.ChestDelay = value
        StatusLabel.Text = "Status: Tempo do baú atualizado"
    else
        StatusLabel.Text = "Status: Valor inválido"
    end
end)

-- ABA VISUAL

Section(VisualPage, "PLATAFORMA DE PROTEÇÃO")

local PlatformButton: TextButton

local function UpdatePlatformButton()
    if Settings.PlatformEnabled then
        PlatformButton.Text = "PLATAFORMA: ATIVADA"
        PlatformButton.BackgroundColor3 = Colors.Green
    else
        PlatformButton.Text = "PLATAFORMA: DESATIVADA"
        PlatformButton.BackgroundColor3 = Colors.Red
        RemovePlatform()
    end
end

PlatformButton = Button(VisualPage, "PLATAFORMA: ATIVADA", function()
    Settings.PlatformEnabled = not Settings.PlatformEnabled
    UpdatePlatformButton()

    StatusLabel.Text = Settings.PlatformEnabled
        and "Status: Plataforma ativada"
        or "Status: Plataforma desativada"
end, Colors.Green)

Info(VisualPage, "A plataforma aparece embaixo do personagem")
Info(VisualPage, "Material: Neon")
Info(VisualPage, "Colisão: Ativada")

-- ABRIR PRIMEIRA ABA

HomePage.Visible = true

for name, button in pairs(TabButtons) do
    if name == "Início" then
        button.BackgroundColor3 = Colors.Accent
        button.TextColor3 = Colors.Text
    end
end

-- RESTAURAR ATRIBUTOS AO FECHAR

local function RestorePlayer()
    local humanoid = GetHumanoid()

    if humanoid then
        humanoid.WalkSpeed = OriginalWalkSpeed
        humanoid.UseJumpPower = true
        humanoid.JumpPower = OriginalJumpPower
        humanoid.JumpHeight = OriginalJumpHeight
    end

    workspace.Gravity = OriginalGravity
end

-- FECHAR HUB

AddConnection(CloseButton.MouseButton1Click:Connect(function()
    if Settings.Closed then
        return
    end

    Settings.Closed = true
    Settings.Running = false
    Settings.InfiniteJump = false

    RemovePlatform()
    RestorePlayer()

    for _, connection in ipairs(Connections) do
        pcall(function()
            connection:Disconnect()
        end)
    end

    Screen:Destroy()
end))

print("COISAX HUB carregado com sucesso!")
