
local player = game.Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")
local corner = Instance.new ("UICorner")
local screenGui = Instance.new("ScreenGui")
screenGui.Parent = playerGui
local aviso = Instance.new("TextLabel")
aviso.Parent = screenGui

aviso.Size = UDim2.new(0, 220, 0, 50)
aviso.Position = UDim2.new(1, -10, 1, -10) -- canto inferior direito com margem
aviso.AnchorPoint = Vector2.new(1, 1) -- ancora no canto inferior direito

aviso.Text = "Script Executado com precisão..."
aviso.TextSize = 15
aviso.Font = Enum.Font.GothamBold
aviso.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
aviso.TextColor3 = Color3.fromRGB(255, 255, 255)

local corner2 = Instance.new("UICorner")
corner2.CornerRadius = UDim.new(0, 20)
corner2.Parent = aviso

task.wait(3)
aviso:Destroy()

local frame = Instance.new("Frame")
frame.Parent = screenGui

frame.Size = UDim2.new(0,300,0,200)
frame.Position = UDim2.new(0.5,-150,0.5,-100)

frame.Active = true
frame.Draggable = true
corner.CornerRadius = UDim.new(0, 15)
corner.Parent = frame
frame.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
frame.BorderSizePixel = 0
local titulo = Instance.new("TextLabel")
titulo.Parent = frame
titulo.Size = UDim2.new(1,0,0,40)
titulo.BackgroundTransparency = 1
titulo.Text = "Auto Buy Seeds"
titulo.TextColor3 = Color3.fromRGB(255,255,255)
titulo.Font = Enum.Font.GothamBold
titulo.TextSize = 22

local botao = Instance.new("TextButton")
botao.Parent = frame
botao.Size = UDim2.new(0, 220, 0, 45)
botao.Position = UDim2.new(0.5, -110, 0.5, -22)
botao.Text = "Buy seeds 1x.."
botao.Font = Enum.Font.GothamBold
botao.TextSize = 18

botao.MouseButton1Click:Connect(function()
 while true do
   local args = {
	"BuyFlower",
	"Daisy"
}
game:GetService("ReplicatedStorage"):WaitForChild("Framework"):WaitForChild("Features"):WaitForChild("HoneySystem"):WaitForChild("FlowerUtil"):WaitForChild("RemoteEvent"):FireServer(unpack(args))
local args = {
	"BuyFlower",
	"Lavender"
}
game:GetService("ReplicatedStorage"):WaitForChild("Framework"):WaitForChild("Features"):WaitForChild("HoneySystem"):WaitForChild("FlowerUtil"):WaitForChild("RemoteEvent"):FireServer(unpack(args))
local args = {
	"BuyFlower",
	"Clover"
}
game:GetService("ReplicatedStorage"):WaitForChild("Framework"):WaitForChild("Features"):WaitForChild("HoneySystem"):WaitForChild("FlowerUtil"):WaitForChild("RemoteEvent"):FireServer(unpack(args))
local args = {
	"BuyFlower",
	"Sunflower"
}
game:GetService("ReplicatedStorage"):WaitForChild("Framework"):WaitForChild("Features"):WaitForChild("HoneySystem"):WaitForChild("FlowerUtil"):WaitForChild("RemoteEvent"):FireServer(unpack(args))
local args = {
	"BuyFlower",
	"Dahlia"
}
game:GetService("ReplicatedStorage"):WaitForChild("Framework"):WaitForChild("Features"):WaitForChild("HoneySystem"):WaitForChild("FlowerUtil"):WaitForChild("RemoteEvent"):FireServer(unpack(args))
local args = {
	"BuyFlower",
	"Bamboo"
}
task.wait(0.1)
end
game:GetService("ReplicatedStorage"):WaitForChild("Framework"):WaitForChild("Features"):WaitForChild("HoneySystem"):WaitForChild("FlowerUtil"):WaitForChild("RemoteEvent"):FireServer(unpack(args))
   
end)
