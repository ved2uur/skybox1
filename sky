local Lighting = game:GetService("Lighting")

-- 1. Remove any old sky elements so they don't block this
for _, child in ipairs(Lighting:GetChildren()) do
    if child:IsA("Sky") or child:IsA("Atmosphere") then
        child:Destroy()
    end
end

-- 2. Create the new Skybox
local sky = Instance.new("Sky")

-- Hide the sun, moon, and stars to keep it completely flat
sky.CelestialBodiesShown = false

-- 3. Use a darker, deep charcoal gray skybox asset ID
local darkGraySkyboxId = "rbxassetid://13264424364" 

sky.SkyboxBk = darkGraySkyboxId
sky.SkyboxDn = darkGraySkyboxId
sky.SkyboxFt = darkGraySkyboxId
sky.SkyboxLf = darkGraySkyboxId
sky.SkyboxRt = darkGraySkyboxId
sky.SkyboxUp = darkGraySkyboxId

-- 4. Apply it to Lighting
sky.Parent = Lighting

print("Skybox successfully changed to a darker gray!")
