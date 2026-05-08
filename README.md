# Quantum-ABYSS
I'm the one who thinks that the earth is round
local UIS = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local CoreGui = game:GetService("CoreGui")
local Lighting = game:GetService("Lighting")

-- Clean up existing GUI
if CoreGui:FindFirstChild("DeltaNeonMenu") then
    CoreGui.DeltaNeonMenu:Destroy()
end

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "DeltaNeonMenu"
ScreenGui.Parent = CoreGui
ScreenGui.ResetOnSpawn = false

-- 1. INTERNAL LOADING OVERLAY
local LoadingFrame = Instance.new("Frame")
LoadingFrame.Size = UDim2.new(0, 250, 0, 100)
LoadingFrame.Position = UDim2.new(0.5, -125, 0.5, -50)
LoadingFrame.BackgroundColor3 = Color3.fromRGB(10, 10, 10)
LoadingFrame.Parent = ScreenGui
Instance.new("UICorner", LoadingFrame)

local LoadingStroke = Instance.new("UIStroke", LoadingFrame)
LoadingStroke.Color = Color3.fromRGB(0, 255, 150)
LoadingStroke.Thickness = 2

local LoadingText = Instance.new("TextLabel", LoadingFrame)
LoadingText.Size = UDim2.new(1, 0, 0, 40)
LoadingText.BackgroundTransparency = 1
LoadingText.Font = Enum.Font.GothamBold
LoadingText.TextColor3 = Color3.fromRGB(255, 255, 255)
LoadingText.TextSize = 14
LoadingText.Text = "Initializing Delta Neon..."

local BarBg = Instance.new("Frame", LoadingFrame)
BarBg.Size = UDim2.new(0.8, 0, 0, 4)
BarBg.Position = UDim2.new(0.1, 0, 0.7, 0)
BarBg.BackgroundColor3 = Color3.fromRGB(30, 30, 30)

local Bar = Instance.new("Frame", BarBg)
Bar.Size = UDim2.new(0, 0, 1, 0)
Bar.BackgroundColor3 = Color3.fromRGB(0, 255, 150)

-- 2. CREATE UI ELEMENTS (Main Frame & Toggle)
local MainFrame = Instance.new("Frame")
local ToggleButton = Instance.new("TextButton")
local Sidebar = Instance.new("Frame")
local ContentArea = Instance.new("ScrollingFrame")
local Title = Instance.new("TextLabel")
local Blur = Instance.new("BlurEffect", Lighting)
Blur.Size = 0
Blur.Enabled = false

-- Toggle Button Setup (Hidden initially)
ToggleButton.Parent = ScreenGui
ToggleButton.BackgroundColor3 = Color3.fromRGB(0, 255, 150)
ToggleButton.Position = UDim2.new(0, 25, 0, -60)
ToggleButton.Size = UDim2.new(0, 45, 0, 45)
ToggleButton.Text = "★"
ToggleButton.TextColor3 = Color3.fromRGB(255, 255, 255)
ToggleButton.TextSize = 20
Instance.new("UICorner", ToggleButton).CornerRadius = UDim.new(1, 0)

-- Main Frame Setup (Next to button)
MainFrame.Parent = ScreenGui
MainFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
MainFrame.Position = UDim2.new(0, 80, 0, 25) 
MainFrame.Size = UDim2.new(0, 0, 0, 320)
MainFrame.Visible = false
MainFrame.ClipsDescendants = true
Instance.new("UICorner", MainFrame).CornerRadius = UDim.new(0, 12)
local FrameStroke = Instance.new("UIStroke", MainFrame)
FrameStroke.Color = Color3.fromRGB(0, 255, 150)

-- Sidebar
Sidebar.Parent = MainFrame
Sidebar.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
Sidebar.Size = UDim2.new(0, 85, 1, 0)
local SidebarList = Instance.new("UIListLayout", Sidebar)
SidebarList.Padding = UDim.new(0, 8)
SidebarList.HorizontalAlignment = "Center"
SidebarList.VerticalAlignment = "Center"

-- Content
ContentArea.Parent = MainFrame
ContentArea.Position = UDim2.new(0, 95, 0, 40)
ContentArea.Size = UDim2.new(1, -105, 1, -50)
ContentArea.BackgroundTransparency = 1
ContentArea.ScrollBarThickness = 0

Title.Parent = MainFrame
Title.Position = UDim2.new(0, 95, 0, 15)
Title.Size = UDim2.new(0, 100, 0, 20)
Title.BackgroundTransparency = 1
Title.Font = "GothamBold"
Title.Text = "MAIN"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.TextSize = 16
Title.TextXAlignment = "Left"

-- 3. LOADING STRINGS & LOGIC
local loadSequences = {
    "Checking Version...",
    "Bypassing Security...",
    "Injecting Assets...",
    "Loading Delta Neon...",
    "Done!"
}

local function RunStartup()
    print("--- DELTA NEON INITIALIZING ---")
    for i, msg in ipairs(loadSequences) do
        LoadingText.Text = msg
        local progress = i / #loadSequences
        TweenService:Create(Bar, TweenInfo.new(0.5), {Size = UDim2.new(progress, 0, 1, 0)}):Play()
        task.wait(0.7)
    end
    
    -- Fade out loader
    TweenService:Create(LoadingFrame, TweenInfo.new(0.5), {Position = UDim2.new(0.5, -125, 0.4, -50), BackgroundTransparency = 1}):Play()
    TweenService:Create(LoadingText, TweenInfo.new(0.5), {TextTransparency = 1}):Play()
    TweenService:Create(BarBg, TweenInfo.new(0.5), {BackgroundTransparency = 1}):Play()
    TweenService:Create(Bar, TweenInfo.new(0.5), {BackgroundTransparency = 1}):Play()
    TweenService:Create(LoadingStroke, TweenInfo.new(0.5), {Transparency = 1}):Play()
    
    task.wait(0.5)
    LoadingFrame:Destroy()
    
    -- Slide button in
    TweenService:Create(ToggleButton, TweenInfo.new(0.8, Enum.EasingStyle.Back), {Position = UDim2.new(0, 25, 0, 25)}):Play()
    print("--- DELTA NEON LOADED ---")
end

-- TAB FUNCTION
local function AddTab(name)
    local Tab = Instance.new("TextButton", Sidebar)
    Tab.Size = UDim2.new(0, 65, 0, 40)
    Tab.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
    Tab.Text = name
    Tab.TextColor3 = Color3.fromRGB(150, 150, 150)
    Tab.Font = "Gotham"
    Tab.TextSize = 12
    Instance.new("UICorner", Tab).CornerRadius = UDim.new(0, 8)
    
    Tab.MouseButton1Click:Connect(function()
        Title.Text = name:upper()
        Title.TextTransparency = 0.5
        TweenService:Create(Title, TweenInfo.new(0.3), {TextTransparency = 0}):Play()
    end)
end

AddTab("Main")
AddTab("Visual")
AddTab("Setting")

-- TOGGLE LOGIC
local isOpen = false
ToggleButton.MouseButton1Click:Connect(function()
    isOpen = not isOpen
    if isOpen then
        MainFrame.Visible = true
        Blur.Enabled = true
        TweenService:Create(MainFrame, TweenInfo.new(0.5, Enum.EasingStyle.Quint), {Size = UDim2.new(0, 280, 0, 320)}):Play()
        TweenService:Create(Blur, TweenInfo.new(0.5), {Size = 15}):Play()
        ToggleButton.Text = "×"
    else
        TweenService:Create(Blur, TweenInfo.new(0.3), {Size = 0}):Play()
        local t = TweenService:Create(MainFrame, TweenInfo.new(0.3, Enum.EasingStyle.Quint), {Size = UDim2.new(0, 0, 0, 320)})
        t:Play()
        t.Completed:Connect(function() if not isOpen then MainFrame.Visible = false Blur.Enabled = false end end)
        ToggleButton.Text = "★"
    end
end)

-- Start
coroutine.wrap(RunStartup)()
