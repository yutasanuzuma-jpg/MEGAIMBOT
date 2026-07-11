local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = Rayfield:CreateWindow({
   Name = "Aimbot & ESP Legit Pro (Estável)",
   LoadingTitle = "Carregando...",
   LoadingSubtitle = "by Criador",
   ConfigurationSaving = { Enabled = false },
   Discord = { Enabled = false },
   KeySystem = false
})

local MainTab = Window:CreateTab("Aimbot", 4483362458)
local EspTab = Window:CreateTab("ESP", 4483362458)

-- Variáveis de controle do Aimbot
local ignoredPlayers = {}
local camera = workspace.CurrentCamera
local localPlayer = game.Players.LocalPlayer
local tracking = false
local aimPart = "Head" 
local maxDistance = 500 

-- Variáveis de controle do ESP
local espEnabled = false
local maxEspDistance = 500 

-- Ajuste do limite do FOV: 50 é o máximo (Tela Toda)
local userFovValue = 25 
local fovRadius = (camera.ViewportSize.X / 2) * (userFovValue / 50)

-- Criando o círculo visual do FOV na tela
local FOVCircle = Drawing.new("Circle")
FOVCircle.Position = Vector2.new(camera.ViewportSize.X / 2, camera.ViewportSize.Y / 2)
FOVCircle.Radius = fovRadius
FOVCircle.Color = Color3.fromRGB(255, 255, 255)
FOVCircle.Thickness = 2
FOVCircle.Filled = false
FOVCircle.Visible = false

-- Função para listar os jogadores no servidor
local function getPlayerNamesList()
    local names = {}
    for _, player in pairs(game.Players:GetPlayers()) do
        if player ~= localPlayer then
            table.insert(names, player.Name)
        end
    end
    return names
end

-- Função para encontrar a parte correta do corpo
local function getTargetPart(character)
    if not character then return nil end
    if aimPart == "Head" then
        return character:FindFirstChild("Head")
    elseif aimPart == "Peito" then
        return character:FindFirstChild("UpperTorso") or character:FindFirstChild("Torso") or character:FindFirstChild("HumanoidRootPart")
    end
    return nil
end

-- Função anti-piscado para checar visibilidade (Wall Check Otimizado)
local function isPartVisible(targetCharacter, targetPart)
    if not targetCharacter or not targetPart or not localPlayer.Character or not localPlayer.Character:FindFirstChild("Head") then 
        return false 
    end
    
    local origin = camera.CFrame.Position
    local destination = targetPart.Position
    local direction = destination - origin
    
    local raycastParams = RaycastParams.new()
    raycastParams.FilterType = Enum.RaycastFilterType.Exclude
    
    -- Ignora você, o personagem inteiro do alvo e qualquer acessório/chapéu solto
    local ignoreList = {localPlayer.Character, targetCharacter}
    for _, child in pairs(targetCharacter:GetChildren()) do
        if child:IsA("Accessory") or child:IsA("Tool") then
            table.insert(ignoreList, child)
        end
    end
    
    raycastParams.FilterDescendantsInstances = ignoreList
    raycastParams.IgnoreWater = true
    
    local raycastResult = workspace:Raycast(origin, direction, raycastParams)
    
    -- Se não colidir com paredes/cenário, está visível
    if raycastResult == nil then
        return true
    end
    return false
end

-- Função para encontrar o alvo mais próximo dentro do FOV e alcance
local function getClosestTargetInFOV()
    local closestTarget = nil
    local shortestDistance = fovRadius
    local centerScreen = Vector2.new(camera.ViewportSize.X / 2, camera.ViewportSize.Y / 2)

    local function processModel(model)
        if model == localPlayer.Character then return end
        
        local playerObj = game.Players:GetPlayerFromCharacter(model)
        if playerObj and table.find(ignoredPlayers, playerObj.Name) then return end
        
        local humanoid = model:FindFirstChildOfClass("Humanoid")
        local rootPart = model:FindFirstChild("HumanoidRootPart")
        
        if humanoid and rootPart and humanoid.Health > 0 and localPlayer.Character and localPlayer.Character:FindFirstChild("HumanoidRootPart") then
            local distanceInMap = (rootPart.Position - localPlayer.Character.HumanoidRootPart.Position).Magnitude
            
            if distanceInMap <= maxDistance then
                local targetPart = getTargetPart(model)
                
                if targetPart then
                    local screenPosition, onScreen = camera:WorldToViewportPoint(targetPart.Position)
                    
                    if onScreen then
                        if isPartVisible(model, targetPart) then
                            local playerScreenPos = Vector2.new(screenPosition.X, screenPosition.Y)
                            local distance = (playerScreenPos - centerScreen).Magnitude
                            
                            if distance < shortestDistance then
                                shortestDistance = distance
                                closestTarget = targetPart
                            end
                        end
                    end
                end
            end
        end
    end

    for _, player in pairs(game.Players:GetPlayers()) do
        if player.Character then processModel(player.Character) end
    end

    for _, object in pairs(workspace:GetDescendants()) do
        if object:IsA("Model") and object:FindFirstChildOfClass("Humanoid") then
            if not game.Players:GetPlayerFromCharacter(object) then
                processModel(object)
            end
        end
    end

    return closestTarget
end

-- Função do ESP
local function updateESP()
    local function applyHighlight(model)
        if model == localPlayer.Character then return end
        
        local humanoid = model:FindFirstChildOfClass("Humanoid")
        local rootPart = model:FindFirstChild("HumanoidRootPart")
        
        if espEnabled and humanoid and rootPart and humanoid.Health > 0 and localPlayer.Character and localPlayer.Character:FindFirstChild("HumanoidRootPart") then
            local distance = (rootPart.Position - localPlayer.Character.HumanoidRootPart.Position).Magnitude
            
            if distance <= maxEspDistance then
                local highlight = model:FindFirstChild("ESPHighlight")
                if not highlight then
                    highlight = Instance.new("Highlight")
                    highlight.Name = "ESPHighlight"
                    highlight.FillColor = Color3.fromRGB(255, 0, 0)
                    highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
                    highlight.FillTransparency = 0.5
                    highlight.OutlineTransparency = 0
                    highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
                    highlight.Parent = model
                end
            else
                local highlight = model:FindFirstChild("ESPHighlight")
                if highlight then highlight:Destroy() end
            end
        else
            local highlight = model:FindFirstChild("ESPHighlight")
            if highlight then highlight:Destroy() end
        end
    end

    for _, player in pairs(game.Players:GetPlayers()) do
        if player.Character then applyHighlight(player.Character) end
    end

    for _, object in pairs(workspace:GetDescendants()) do
        if object:IsA("Model") and object:FindFirstChildOfClass("Humanoid") then
            if not game.Players:GetPlayerFromCharacter(object) then
                applyHighlight(object)
            end
        end
    end
end

-- ==================== INTERFACE ELEMENTOS ====================

MainTab:CreateToggle({
   Name = "ATIVAR AIMBOT",
   CurrentValue = false,
   Flag = "ToggleAimbotPrincipal", 
   Callback = function(Value)
       tracking = Value
       FOVCircle.Visible = Value
   end,
})

MainTab:CreateDropdown({
   Name = "Alcance máximo do Aimbot",
   Options = {"Curto (Perto)", "Médio (Normal)", "Longo (Longe)"},
   CurrentOption = {"Médio (Normal)"},
   MultipleOptions = false,
   Callback = function(Option)
       if Option[1] == "Curto (Perto)" then
           maxDistance = 150
       elseif Option[1] == "Médio (Normal)" then
           maxDistance = 500
       elseif Option[1] == "Longo (Longe)" then
           maxDistance = 2000
       end
   end,
})

MainTab:CreateDropdown({
   Name = "Onde focar a mira",
   Options = {"Cabeça", "Peito"},
   CurrentOption = {"Cabeça"},
   MultipleOptions = false,
   Callback = function(Option)
       if Option[1] == "Cabeça" then aimPart = "Head"
       elseif Option[1] == "Peito" then aimPart = "Peito" end
   end,
})

MainTab:CreateInput({
   Name = "Tamanho do Círculo (Limite: 50 para Tela Toda)",
   PlaceholderText = "Digite de 1 a 50...",
   RemoveTextAfterFocusLost = false,
   Callback = function(Text)
       local number = tonumber(Text)
       if number then
           if number > 50 then number = 50 end
           if number < 1 then number = 1 end
           userFovValue = number
           fovRadius = (camera.ViewportSize.X / 2) * (userFovValue / 50)
           FOVCircle.Radius = fovRadius
       end
   end,
})

local Dropdown = MainTab:CreateDropdown({
   Name = "Escolher quem IGNORAR (Apenas Players)",
   Options = getPlayerNamesList(),
   CurrentOption = {},
   MultipleOptions = true,
   Callback = function(Options)
       ignoredPlayers = Options
   end,
})

MainTab:CreateButton({
   Name = "🔄 Atualizar Lista de Jogadores",
   Callback = function()
       Dropdown:Refresh(getPlayerNamesList(), {})
       ignoredPlayers = {}
   end,
 })

EspTab:CreateToggle({
   Name = "ATIVAR ESP (Ver pelas Paredes)",
   CurrentValue = false,
   Flag = "ToggleEspPrincipal",
   Callback = function(Value)
       espEnabled = Value
       updateESP()
   end,
})

EspTab:CreateDropdown({
   Name = "Alcance máximo do ESP",
   Options = {"Curto (Perto)", "Médio (Normal)", "Longo (Longe)"},
   CurrentOption = {"Médio (Normal)"},
   MultipleOptions = false,
   Callback = function(Option)
       if Option[1] == "Curto (Perto)" then maxEspDistance = 200
       elseif Option[1] == "Médio (Normal)" then maxEspDistance = 600
       elseif Option[1] == "Longo (Longe)" then maxEspDistance = 3000 end
   end,
})

-- ==================== EXECUÇÃO E CORREÇÃO DE FRAME TREMULO ====================

-- Vincula a atualização diretamente após o processamento da câmera nativa do jogo
game:GetService("RunService"):BindToRenderStep("AimbotTravamentoPro", Enum.RenderPriority.Camera.Value + 1, function()
    local center = Vector2.new(camera.ViewportSize.X / 2, camera.ViewportSize.Y / 2)
    FOVCircle.Position = center
    
    fovRadius = (camera.ViewportSize.X / 2) * (userFovValue / 50)
    FOVCircle.Radius = fovRadius
    
    if tracking then
        local targetPart = getClosestTargetInFOV()
        if targetPart then
            -- Aplicação instantânea e travada, sem piscar
            camera.CFrame = CFrame.new(camera.CFrame.Position, targetPart.Position)
        end
    end
end)

task.spawn(function()
    while task.wait(0.1) do
        updateESP()
    end
end)
