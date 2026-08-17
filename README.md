pcall(function()
    -- Optimasi kualitas Roblox
    settings().Rendering.QualityLevel = Enum.QualityLevel.Level01

    local Lighting = game:GetService("Lighting")
    Lighting.GlobalShadows = false
    Lighting.FogEnd = 100000

    -- Kurangi efek visual berat
    for _, v in ipairs(workspace:GetDescendants()) do
        if v:IsA("ParticleEmitter")
        or v:IsA("Trail")
        or v:IsA("Beam")
        or v:IsA("Smoke")
        or v:IsA("Fire") then
            v.Enabled = false
        end
    end

    -- Cap 120 FPS jika executor menyediakan API ini
    if typeof(setfpscap) == "function" then
        setfpscap(120)
    end
end)
