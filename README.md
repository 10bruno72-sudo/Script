# Script
Delta
```
-- Variables
local player = game.Players.LocalPlayer
local basePosition = Vector3.new(0, 0, 0) -- Reemplaza con la posición de tu base

-- Crear menú
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Parent = player.PlayerGui

local Frame = Instance.new("Frame")
Frame.Parent = ScreenGui
Frame.Size = UDim2.new(0, 200, 0, 300)
Frame.Position = UDim2.new(0, 10, 0, 10)
Frame.BackgroundColor3 = Color3.new(0, 0, 0)
Frame.BackgroundTransparency = 0.5

local calaveraButton = Instance.new("ImageButton")
calaveraButton.Parent = Frame
calaveraButton.Size = UDim2.new(0, 50, 0, 50)
calaveraButton.Position = UDim2.new(0, 10, 0, 10)
calaveraButton.Image = "rbxassetid://calavera" -- Reemplaza con la ID de la imagen de la calavera

-- Funciones
local function autoSteal()
    -- Código para auto-steal aquí
    player.Character.HumanoidRootPart.CFrame = CFrame.new(basePosition)
end

local function xRay()
    -- Código para X-Ray aquí
    print("X-Ray activado")
end

local function spawnBrainrot()
    -- Código para spawnear Brainrots aquí
    print("Brainrot spawneado")
end

local function mutateBrainrot(mutationType)
    -- Código para mutar Brainrot aquí
    print("Brainrot mutado a " .. mutationType)
end

local function increaseSpeed()
    -- Código para aumentar velocidad aquí
    print("Velocidad aumentada")
end

local function decreaseSpeed()
    -- Código para disminuir velocidad aquí
    print("Velocidad disminuida")
end

local function toggleInvincibility()
    -- Código para invicibilidad aquí
    print("Invicibilidad activada")
end

-- Bot
```
