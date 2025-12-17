-- Painel de AutoFarm Melhorado | Para StarterGui (LocalScript)
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local player = Players.LocalPlayer

-- Criar painel com fundo filtro
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "PainelAutoFarm"
screenGui.Parent = player:WaitForChild("PlayerGui")

-- Fundo escurecido
local darken = Instance.new("Frame")
darken.Size = UDim2.new(1,0,1,0)
darken.Position = UDim2.new(0,0,0,0)
darken.BackgroundColor3 = Color3.fromRGB(5,5,5)
darken.BackgroundTransparency = 0.45
darken.Parent = screenGui

-- Painel principal arredondado
local panel = Instance.new("Frame")
panel.Size = UDim2.new(0,340,0,400)
panel.Position = UDim2.new(0,40,0.5, -200)
panel.BackgroundColor3 = Color3.fromRGB(245,225,242)
panel.BorderSizePixel = 0
panel.Parent = screenGui
panel.AnchorPoint = Vector2.new(0, 0.5)

-- sombra
local shadow = Instance.new("Frame")
shadow.Size = UDim2.new(1, 20, 1, 20)
shadow.Position = UDim2.new(0, -10, 0, -10)
shadow.BackgroundColor3 = Color3.fromRGB(60,60,70)
shadow.BackgroundTransparency = 0.70
shadow.BorderSizePixel = 0
shadow.ZIndex = 0
shadow.Parent = panel
shadow.Name = "Shadow"
panel.ZIndex = 2

-- Arredondamento do painel
local round = Instance.new("UICorner")
round.CornerRadius = UDim.new(0,26)
round.Parent = panel

-- Título estilizado
local titulo = Instance.new("TextLabel")
titulo.Size = UDim2.new(1,0,0,46)
titulo.Position = UDim2.new(0,0,0,0)
titulo.BackgroundTransparency = 1
titulo.Text = "Painel AutoFarm"
titulo.Font = Enum.Font.GothamBold
titulo.TextSize = 34
titulo.TextColor3 = Color3.fromRGB(90,17,133)
titulo.Parent = panel

-- Subtítulo
local subtitulo = Instance.new("TextLabel")
subtitulo.Size = UDim2.new(1, -24, 0, 28)
subtitulo.Position = UDim2.new(0,12,0,40)
subtitulo.BackgroundTransparency = 1
subtitulo.Text = "Configure seus poderes automáticos!"
subtitulo.Font = Enum.Font.Gotham
subtitulo.TextSize = 16
subtitulo.TextColor3 = Color3.fromRGB(110,60,120)
subtitulo.Parent = panel

-- Layout do painel de botões
local bFrame = Instance.new("Frame")
bFrame.Size = UDim2.new(1,-50,1,-110)
bFrame.Position = UDim2.new(0,25,0,78)
bFrame.BackgroundTransparency = 1
bFrame.Parent = panel

local btnLayout = Instance.new("UIListLayout")
btnLayout.Parent = bFrame
btnLayout.FillDirection = Enum.FillDirection.Vertical
btnLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
btnLayout.VerticalAlignment = Enum.VerticalAlignment.Top
btnLayout.Padding = UDim.new(0,20)

-- Função botão estiloso
local function createButton(text, cor, corHover)
    local btn = Instance.new("TextButton")
    btn.Text = text
    btn.Size = UDim2.new(1,0,0,48)
    btn.BackgroundColor3 = cor or Color3.fromRGB(189, 153, 255)
    btn.Font = Enum.Font.GothamSemibold
    btn.TextSize = 20
    btn.TextColor3 = Color3.fromRGB(39,20,44)
    btn.AutoButtonColor = false

    local arred = Instance.new("UICorner")
    arred.CornerRadius = UDim.new(0,16)
    arred.Parent = btn

    btn.MouseEnter:Connect(function() btn.BackgroundColor3 = corHover or Color3.fromRGB(170,115,220) end)
    btn.MouseLeave:Connect(function() btn.BackgroundColor3 = cor or Color3.fromRGB(189, 153, 255) end)

    btn.Parent = bFrame
    return btn
end

local autoCoins = false
local autoGrass = false
local immortal = false
local immortalConnection = nil

-- Botão Auto Coins
local autoCoinsBtn = createButton("Auto Coins: OFF", Color3.fromRGB(153,197,255), Color3.fromRGB(136,179,228))
autoCoinsBtn.MouseButton1Click:Connect(function()
    autoCoins = not autoCoins
    autoCoinsBtn.Text = "Auto Coins: " .. (autoCoins and "ON" or "OFF")
    autoCoinsBtn.BackgroundColor3 = autoCoins and Color3.fromRGB(97,202,130) or Color3.fromRGB(153,197,255)
end)

-- Botão Auto Grass
local autoGrassBtn = createButton("Auto Grass Cut: OFF", Color3.fromRGB(255,208,125), Color3.fromRGB(237,175,82))
autoGrassBtn.MouseButton1Click:Connect(function()
    autoGrass = not autoGrass
    autoGrassBtn.Text = "Auto Grass Cut: " .. (autoGrass and "ON" or "OFF")
    autoGrassBtn.BackgroundColor3 = autoGrass and Color3.fromRGB(180,240,120) or Color3.fromRGB(255,208,125)
end)

-- Botão Imortalidade
local immortalBtn = createButton("Imortal: OFF", Color3.fromRGB(241,156,157), Color3.fromRGB(250,101,111))
immortalBtn.MouseButton1Click:Connect(function()
    immortal = not immortal
    immortalBtn.Text = "Imortal: " .. (immortal and "ON" or "OFF")
    immortalBtn.BackgroundColor3 = immortal and Color3.fromRGB(255,60,96) or Color3.fromRGB(241,156,157)

    local function connectImmortal()
        if immortalConnection then immortalConnection:Disconnect() end
        if player.Character and player.Character:FindFirstChild("Humanoid") then
            immortalConnection = player.Character.Humanoid:GetPropertyChangedSignal("Health"):Connect(function()
                if immortal and player.Character.Humanoid.Health < player.Character.Humanoid.MaxHealth then
                    player.Character.Humanoid.Health = player.Character.Humanoid.MaxHealth
                end
            end)
        end
    end
    if immortal then
        connectImmortal()
        player.CharacterAdded:Connect(function()
            if immortal then wait(1) connectImmortal() end
        end)
    else
        if immortalConnection then immortalConnection:Disconnect() end
    end
end)

-- Botão Espada Lendária
local swordBtn = createButton("Pegar Espada Lendária", Color3.fromRGB(180,158,255), Color3.fromRGB(156,120,255))
swordBtn.MouseButton1Click:Connect(function()
    if ReplicatedStorage:FindFirstChild("LegendarySword") then
        local sword = ReplicatedStorage.LegendarySword:Clone()
        local bp = player:FindFirstChild("Backpack") or player:WaitForChild("Backpack", 2)
        if bp then
            sword.Parent = bp
        else
            warn("Backpack não encontrado!")
        end
    else
        warn("LegendarySword não existe no ReplicatedStorage!")
    end
end)

-- Loop automações
RunService.RenderStepped:Connect(function()
    if player:FindFirstChild("leaderstats") then
        local stats = player.leaderstats
        if autoCoins and stats:FindFirstChild("Coins") then
            stats.Coins.Value = stats.Coins.Value + 1
        end
        if autoGrass and stats:FindFirstChild("GrassCut") then
            stats.GrassCut.Value = stats.GrassCut.Value + 1
        end
    end
end)

-- Botão de fechar painel
local btnFechar = Instance.new("TextButton")
btnFechar.Size = UDim2.new(0,34,0,34)
btnFechar.Position = UDim2.new(1,-40,0,6)
btnFechar.BackgroundTransparency = 0
btnFechar.BackgroundColor3 = Color3.fromRGB(236,65,89)
btnFechar.Text = "✕"
btnFechar.Font = Enum.Font.GothamBold
btnFechar.TextSize = 19
btnFechar.TextColor3 = Color3.fromRGB(255,255,255)
btnFechar.Parent = panel
local closeCorner = Instance.new("UICorner")
closeCorner.CornerRadius = UDim.new(0,14)
closeCorner.Parent = btnFechar
btnFechar.MouseButton1Click:Connect(function()
    screenGui:Destroy()
end)

-- Arrastar o painel (opcional!)
local UIS = game:GetService("UserInputService")
local dragging, dragStart, startPos

panel.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        dragStart = input.Position
        startPos = panel.Position
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then dragging = false end
        end)
    end
end)
panel.InputChanged:Connect(function(input)
    if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
        local delta = input.Position - dragStart
        panel.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X,
                                   startPos.Y.Scale, startPos.Y.Offset + delta.Y)
        shadow.Position = UDim2.new(0, -10, 0, -10)
    end
end)
