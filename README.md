local Players = game:GetService("Players")
local localPlayer = Players.LocalPlayer

-- GUI
local screenGui = Instance.new("ScreenGui")
screenGui.Parent = localPlayer:WaitForChild("PlayerGui")

local button = Instance.new("TextButton")
button.Size = UDim2.new(0, 200, 0, 50)
button.Position = UDim2.new(0.5, -100, 0.1, 0)
button.Text = "Wall Vision: OFF"
button.Parent = screenGui

local enabled = false
local highlights = {}

-- Função para aplicar highlight
local function applyHighlights()
	for _, player in pairs(Players:GetPlayers()) do
		if player ~= localPlayer and player.Character then
			
			if not highlights[player] then
				local h = Instance.new("Highlight")
				h.FillTransparency = 0.5
				h.OutlineTransparency = 0
				h.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
				h.Parent = player.Character
				
				highlights[player] = h
			end
			
		end
	end
end

-- Remover highlights
local function removeHighlights()
	for _, h in pairs(highlights) do
		if h then
			h:Destroy()
		end
	end
	
	highlights = {}
end

-- Toggle botão
button.MouseButton1Click:Connect(function()
	enabled = not enabled
	
	if enabled then
		button.Text = "Wall Vision: ON"
		applyHighlights()
	else
		button.Text = "Wall Vision: OFF"
		removeHighlights()
	end
end)

-- Novos players
Players.PlayerAdded:Connect(function(player)
	player.CharacterAdded:Connect(function()
		if enabled then
			task.wait(1)
			applyHighlights()
		end
	end)
end)
