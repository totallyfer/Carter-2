-- 🔊 Script: passos e pulo personalizados (versão aprovada)
-- Coloque dentro de Workspace

local workspace = game:GetService("Workspace")

-- volumes
local FOOTSTEP_VOLUME = 0.3
local JUMP_VOLUME = 0.3
local LAND_VOLUME = 0.3

-- nomes dos sons padrões do personagem
local soundNames = {"Running", "Jumping", "Landing", "Climbing"}

-- IDs personalizados (ATUALIZADOS)
local FOOTSTEP_ID = "rbxassetid://73623962649821"     -- 👣 Passos-normal
local JUMP_ID = "rbxassetid://124750537408062"        -- 🦘 Pulo-normal
local LAND_ID = "rbxassetid://83323788759262"        -- ⬇️ Som de queda

local function setCustomSounds(character)
    local root = character:FindFirstChild("HumanoidRootPart")
    if not root then return end

    for _, name in ipairs(soundNames) do
        local sound = root:FindFirstChild(name)
        if sound and sound:IsA("Sound") then
            if name == "Running" then
                sound.SoundId = FOOTSTEP_ID
                sound.Volume = FOOTSTEP_VOLUME
                sound:GetPropertyChangedSignal("Volume"):Connect(function()
                    if sound.Volume ~= FOOTSTEP_VOLUME then
                        sound.Volume = FOOTSTEP_VOLUME
                    end
                end)

            elseif name == "Jumping" then
                sound.SoundId = JUMP_ID
                sound.Volume = JUMP_VOLUME
                sound:GetPropertyChangedSignal("Volume"):Connect(function()
                    if sound.Volume ~= JUMP_VOLUME then
                        sound.Volume = JUMP_VOLUME
                    end
                end)

            elseif name == "Landing" then
                sound.SoundId = LAND_ID
                sound.Volume = LAND_VOLUME
                sound:GetPropertyChangedSignal("Volume"):Connect(function()
                    if sound.Volume ~= LAND_VOLUME then
                        sound.Volume = LAND_VOLUME
                    end
                end)
            end
        end
    end
end

-- aplica aos personagens já presentes
for _, child in ipairs(workspace:GetChildren()) do
    if child:FindFirstChild("HumanoidRootPart") then
        setCustomSounds(child)
    end
end

-- aplica aos novos personagens que entrarem
workspace.ChildAdded:Connect(function(child)
    if child:WaitForChild("HumanoidRootPart", 3) then
        setCustomSounds(child)
    end
end)

print("✅ Som de passos, pulo e queda aplicados com sucesso!")
