if getgenv().WC_Loaded then pcall(function() getgenv().WC_Cleanup() end) task.wait(0.15) end
getgenv().WC_Loaded = true
local Players = game:GetService("Players")
local WS = game:GetService("Workspace")
local RS = game:GetService("RunService")
local UIS = game:GetService("UserInputService")
local CoreGui = game:GetService("CoreGui")
local RSvc = game:GetService("ReplicatedStorage")
local TeamsSvc = game:GetService("Teams")
local LP = Players.LocalPlayer
local Camera = WS.CurrentCamera
local Mouse = LP:GetMouse()
local HD = false
pcall(function() HD = Drawing ~= nil and Drawing.new ~= nil end)
local ADAPT = {}
ADAPT.GameName = "" pcall(function() ADAPT.GameName = game.Name end)
ADAPT.PlaceId = game.PlaceId
ADAPT.IsGuerra = false
pcall(function()
local n = (ADAPT.GameName or ""):lower()
if n:find("guerra") or n:find("subterr") or n:find("underground") or n:find("trench") then ADAPT.IsGuerra = true end
end)
ADAPT.TunnelMode = ADAPT.IsGuerra
local cfg = {}
cfg.Speed = 120 cfg.MaxSpeed = 300 cfg.MinSpeed = 0 cfg.Accel = 0.12 cfg.Flying = false cfg.Tab = "FLY"
cfg.ESP_On = true cfg.Box = true cfg.BoxFill = false cfg.Tracers = false cfg.Name = false cfg.Dist = false cfg.Alt = ADAPT.IsGuerra cfg.Health = false cfg.HealthTxt = false cfg.HeadDot = false cfg.Chams = false cfg.Skeleton = false cfg.Weapon = false
cfg.FOV_On = true cfg.FOV_R = 300
cfg.Aimbot = true cfg.AimAuto = true cfg.AimKey = Enum.KeyCode.E cfg.Smooth = 0.9 cfg.AimPart = "Head" cfg.AimLOS = true cfg.AimWall = false
cfg.Silent = true cfg.SilentKey = Enum.KeyCode.Q cfg.SilentFOV = 350 cfg.BulletSpeed = 400 cfg.SilentChest = true cfg.SilentFollow = true cfg.SilentAlways = true cfg.SilentLOS = true cfg.SilentWall = false
cfg.Wallhack = false cfg.WallESP = false
cfg.InstaKill = false cfg.InstaKillDelay = 0.25
cfg.ESPColorMode = "Auto" cfg.ESPColor = Color3.fromRGB(0,255,100) cfg.Rainbow = false
cfg.MeleeDamage = 999
cfg.GodMode = false cfg.GodKeep1 = true cfg.GodAntiVoid = true
cfg.GodAntiBullet = true cfg.GodAntiRagdoll = true cfg.GodAntiBugPiso = true
local S = {} S.Velocity = Vector3.new(0,0,0) S.Keys = {} S.BV = nil S.BG = nil S.NoclipConn = nil S.LastPos = Vector3.new(0,10,0) S.Firing = false S.SilentTarget = nil S.LastKill = 0 S.RainbowHue = 0 S.LastMelee = 0 S.PowerIndex = 1 S.KillIndex = 1 S.GodFF = nil S.LastGodPos = Vector3.new(0,10,0) S.GodConn = nil S.GodDiedConn = nil S.GodStateConn = nil S.GodStuckTime = 0
local DR = {}
local ActiveTouches = {}
local LastCamDrag = 0
local CurrentAim = nil
local CurrentSilent = nil
local LOSCache = {}
local AimLock = nil
local AimLockTime = 0
local AimLockLostTime = 0
local SilentLock = nil
local SilentLockLostTime = 0
local function NewDraw(class, props)
if not HD then return nil end
local d = nil local ok = pcall(function() d = Drawing.new(class) for k,v in pairs(props or {}) do d[k]=v end d.Transparency=1 d.Visible=false d.ZIndex=5 end)
if ok and d then DR[#DR+1]=d return d end return nil
end
local function GetChar()
local c = LP.Character if not c then return nil end
local hrp = c:FindFirstChild("HumanoidRootPart") local hum = c:FindFirstChildOfClass("Humanoid")
if hrp and hum then return c,hrp,hum end return nil
end
local function GetPlayerGui()
local pg = LP:FindFirstChild("PlayerGui")
if pg then return pg end
local ok, res = pcall(function() return LP:WaitForChild("PlayerGui", 2) end)
if ok and res then return res end
return CoreGui
end
local function GetHui()
local ok, res = pcall(function() if gethui then return gethui() end return nil end)
if ok and res then return res end
return GetPlayerGui()
end
pcall(function()
if CoreGui:FindFirstChild("WC_Hub") then CoreGui.WC_Hub:Destroy() end
local pg = LP:FindFirstChild("PlayerGui") if pg and pg:FindFirstChild("WC_Hub") then pg.WC_Hub:Destroy() end
if CoreGui:FindFirstChild("WC_ESP") then CoreGui.WC_ESP:Destroy() end
if pg and pg:FindFirstChild("WC_ESP") then pg.WC_ESP:Destroy() end
end)
local Gui = Instance.new("ScreenGui") Gui.Name="WC_Hub" Gui.ResetOnSpawn=false Gui.ZIndexBehavior=Enum.ZIndexBehavior.Sibling Gui.IgnoreGuiInset=true Gui.DisplayOrder=999
pcall(function() Gui.Parent=GetHui() end)
local EspGui = Instance.new("ScreenGui") EspGui.Name="WC_ESP" EspGui.ResetOnSpawn=false EspGui.ZIndexBehavior=Enum.ZIndexBehavior.Sibling EspGui.IgnoreGuiInset=true EspGui.DisplayOrder=998
pcall(function() EspGui.Parent=GetHui() end)
local CONNS = {}
local GuiFOV = Instance.new("Frame") GuiFOV.Name="WC_FOV_AIM" GuiFOV.Size=UDim2.new(0,600,0,600) GuiFOV.Position=UDim2.new(0.5,-300,0.5,-300) GuiFOV.BackgroundTransparency=1 GuiFOV.Visible=true GuiFOV.ZIndex=998 GuiFOV.Parent=Gui
local GuiFOVC = Instance.new("UICorner") GuiFOVC.CornerRadius=UDim.new(0.5,0) GuiFOVC.Parent=GuiFOV
local GuiFOVS = Instance.new("UIStroke") GuiFOVS.Color=Color3.fromRGB(255,30,60) GuiFOVS.Thickness=2 GuiFOVS.Parent=GuiFOV
local GuiSilentFOV = Instance.new("Frame") GuiSilentFOV.Name="WC_FOV_SILENT" GuiSilentFOV.Size=UDim2.new(0,700,0,700) GuiSilentFOV.Position=UDim2.new(0.5,-350,0.5,-350) GuiSilentFOV.BackgroundTransparency=1 GuiSilentFOV.Visible=true GuiSilentFOV.ZIndex=997 GuiSilentFOV.Parent=Gui
local GuiSilentFOVC = Instance.new("UICorner") GuiSilentFOVC.CornerRadius=UDim.new(0.5,0) GuiSilentFOVC.Parent=GuiSilentFOV
local GuiSilentFOVS = Instance.new("UIStroke") GuiSilentFOVS.Color=Color3.fromRGB(255,80,200) GuiSilentFOVS.Thickness=2 GuiSilentFOVS.Transparency=0.3 GuiSilentFOVS.Parent=GuiSilentFOV
local Main = Instance.new("Frame") Main.Size=UDim2.new(0,250,0,310) Main.Position=UDim2.new(1,-265,0.5,-155) Main.BackgroundColor3=Color3.fromRGB(7,7,14) Main.BackgroundTransparency=0.08 Main.BorderSizePixel=0 Main.ClipsDescendants=true Main.Parent=Gui
local MC = Instance.new("UICorner") MC.CornerRadius=UDim.new(0,14) MC.Parent=Main
local MS = Instance.new("UIStroke") MS.Color=Color3.fromRGB(0,255,170) MS.Thickness=1 MS.Transparency=0.4 MS.Parent=Main
local Grad = Instance.new("UIGradient") Grad.Color=ColorSequence.new({ColorSequenceKeypoint.new(0,Color3.fromRGB(12,12,24)),ColorSequenceKeypoint.new(0.5,Color3.fromRGB(10,22,30)),ColorSequenceKeypoint.new(1,Color3.fromRGB(22,10,32))}) Grad.Rotation=35 Grad.Parent=Main
local TopBar = Instance.new("Frame") TopBar.Size=UDim2.new(1,0,0,36) TopBar.BackgroundTransparency=1 TopBar.Active=true TopBar.ZIndex=20 TopBar.Parent=Main
local Logo = Instance.new("TextLabel") Logo.Size=UDim2.new(0,26,0,26) Logo.Position=UDim2.new(0,8,0,5) Logo.BackgroundColor3=Color3.fromRGB(0,255,170) Logo.Text="W" Logo.TextColor3=Color3.fromRGB(0,0,0) Logo.TextSize=14 Logo.Font=Enum.Font.GothamBlack Logo.ZIndex=21 Logo.Parent=TopBar
local LC = Instance.new("UICorner") LC.CornerRadius=UDim.new(0,8) LC.Parent=Logo
local Title = Instance.new("TextLabel") Title.Size=UDim2.new(1,-80,0,16) Title.Position=UDim2.new(0,40,0,5) Title.BackgroundTransparency=1 Title.Text="WC • HUB" Title.TextColor3=Color3.fromRGB(255,255,255) Title.TextSize=12 Title.Font=Enum.Font.GothamBlack Title.TextXAlignment=Enum.TextXAlignment.Left Title.ZIndex=21 Title.Parent=TopBar
local Sub = Instance.new("TextLabel") Sub.Size=UDim2.new(1,-80,0,12) Sub.Position=UDim2.new(0,40,0,20) Sub.BackgroundTransparency=1 Sub.Text=ADAPT.IsGuerra and "GUERRA SUBTERRANEA • ADAPTADO" or "UNIVERSAL • TODOS LOS JUEGOS" Sub.TextColor3=Color3.fromRGB(255,30,60) Sub.TextSize=8 Sub.Font=Enum.Font.GothamBold Sub.TextXAlignment=Enum.TextXAlignment.Left Sub.ZIndex=21 Sub.Parent=TopBar
local MinBtn = Instance.new("TextButton") MinBtn.Size=UDim2.new(0,24,0,24) MinBtn.Position=UDim2.new(1,-30,0,6) MinBtn.BackgroundColor3=Color3.fromRGB(30,30,45) MinBtn.Text="—" MinBtn.TextColor3=Color3.fromRGB(255,255,255) MinBtn.TextSize=12 MinBtn.Font=Enum.Font.GothamBold MinBtn.ZIndex=22 MinBtn.Parent=TopBar
local MBC = Instance.new("UICorner") MBC.CornerRadius=UDim.new(0,8) MBC.Parent=MinBtn
local FloatBtn = Instance.new("TextButton") FloatBtn.Size=UDim2.new(0,42,0,42) FloatBtn.Position=UDim2.new(1,-52,0.5,-21) FloatBtn.BackgroundColor3=Color3.fromRGB(0,255,170) FloatBtn.Text="WC" FloatBtn.TextSize=11 FloatBtn.Font=Enum.Font.GothamBlack FloatBtn.Visible=false FloatBtn.Active=true FloatBtn.Draggable=true FloatBtn.Parent=Gui
local FC = Instance.new("UICorner") FC.CornerRadius=UDim.new(0,21) FC.Parent=FloatBtn
CONNS[#CONNS+1]=MinBtn.MouseButton1Click:Connect(function() Main.Visible=false FloatBtn.Visible=true end)
CONNS[#CONNS+1]=FloatBtn.MouseButton1Click:Connect(function() Main.Visible=true FloatBtn.Visible=false end)
local draggingUI=false local dragStart=nil local startPos=nil
CONNS[#CONNS+1]=TopBar.InputBegan:Connect(function(input)
if input.UserInputType==Enum.UserInputType.MouseButton1 or input.UserInputType==Enum.UserInputType.Touch then draggingUI=true dragStart=input.Position startPos=Main.Position input.Changed:Connect(function() if input.UserInputState==Enum.UserInputState.End then draggingUI=false end end) end
end)
CONNS[#CONNS+1]=UIS.InputChanged:Connect(function(input)
if draggingUI and (input.UserInputType==Enum.UserInputType.MouseMovement or input.UserInputType==Enum.UserInputType.Touch) then local delta=input.Position-dragStart Main.Position=UDim2.new(startPos.X.Scale,startPos.X.Offset+delta.X,startPos.Y.Scale,startPos.Y.Offset+delta.Y) end
if input.UserInputType==Enum.UserInputType.Touch then
local t=ActiveTouches[tostring(input)]
if t then
local dist=(input.Position-t.startPos).Magnitude t.moved=math.max(t.moved or 0,dist)
if not t.isJoy and dist>25 then t.isCam=true end
end
end
if input.UserInputType==Enum.UserInputType.MouseMovement or input.UserInputType==Enum.UserInputType.Touch then
local d=input.Delta
if d and (math.abs(d.X)>28 or math.abs(d.Y)>28) then AimLock=nil SilentLock=nil CurrentAim=nil CurrentSilent=nil AimLockLostTime=0 SilentLockLostTime=0 end
end
end)
CONNS[#CONNS+1]=UIS.InputEnded:Connect(function(input) if input.UserInputType==Enum.UserInputType.MouseButton1 or input.UserInputType==Enum.UserInputType.Touch then draggingUI=false end end)
local TabBar=Instance.new("Frame") TabBar.Size=UDim2.new(1,-16,0,28) TabBar.Position=UDim2.new(0,8,0,40) TabBar.BackgroundColor3=Color3.fromRGB(20,20,32) TabBar.BorderSizePixel=0 TabBar.ZIndex=5 TabBar.Parent=Main
local TBC=Instance.new("UICorner") TBC.CornerRadius=UDim.new(0,8) TBC.Parent=TabBar
local function MakeTabBtn(txt,x,w)
local b=Instance.new("TextButton") b.Size=UDim2.new(0,w,0,22) b.Position=UDim2.new(0,x,0,3) b.BackgroundColor3=Color3.fromRGB(30,30,45) b.Text=txt b.TextColor3=Color3.fromRGB(200,200,210) b.TextSize=8 b.Font=Enum.Font.GothamBlack b.ZIndex=6 b.Parent=TabBar
local c=Instance.new("UICorner") c.CornerRadius=UDim.new(0,6) c.Parent=b return b
end
local TabFlyBtn=MakeTabBtn("FLY",3,34) local TabESPBtn=MakeTabBtn("ESP",40,34) local TabAimBtn=MakeTabBtn("AIM",77,34) local TabSilentBtn=MakeTabBtn("SILENT",114,42) local TabKillBtn=MakeTabBtn("FULL",159,34) local TabGodBtn=MakeTabBtn("DIOS",196,34)
local function MakePage()
local p=Instance.new("ScrollingFrame") p.Size=UDim2.new(1,-16,0,230) p.Position=UDim2.new(0,8,0,74) p.BackgroundTransparency=1 p.ZIndex=5 p.Parent=Main p.CanvasSize=UDim2.new(0,0,0,0) p.AutomaticCanvasSize=Enum.AutomaticSize.Y p.ScrollBarThickness=2 p.BorderSizePixel=0 return p
end
local PageFly=MakePage() local PageESP=MakePage() PageESP.Visible=false local PageAim=MakePage() PageAim.Visible=false local PageSilent=MakePage() PageSilent.Visible=false local PageKill=MakePage() PageKill.Visible=false local PageGod=MakePage() PageGod.Visible=false
local function SwitchTab(tab)
cfg.Tab=tab PageFly.Visible=tab=="FLY" PageESP.Visible=tab=="ESP" PageAim.Visible=tab=="AIM" PageSilent.Visible=tab=="SILENT" PageKill.Visible=tab=="FULL" PageGod.Visible=tab=="DIOS"
if tab=="FLY" then TabFlyBtn.BackgroundColor3=Color3.fromRGB(0,255,170) TabFlyBtn.TextColor3=Color3.fromRGB(0,0,0) else TabFlyBtn.BackgroundColor3=Color3.fromRGB(30,30,45) TabFlyBtn.TextColor3=Color3.fromRGB(200,200,210) end
if tab=="ESP" then TabESPBtn.BackgroundColor3=Color3.fromRGB(255,80,200) TabESPBtn.TextColor3=Color3.fromRGB(255,255,255) else TabESPBtn.BackgroundColor3=Color3.fromRGB(30,30,45) TabESPBtn.TextColor3=Color3.fromRGB(200,200,210) end
if tab=="AIM" then TabAimBtn.BackgroundColor3=Color3.fromRGB(255,200,0) TabAimBtn.TextColor3=Color3.fromRGB(0,0,0) else TabAimBtn.BackgroundColor3=Color3.fromRGB(30,30,45) TabAimBtn.TextColor3=Color3.fromRGB(200,200,210) end
if tab=="SILENT" then TabSilentBtn.BackgroundColor3=Color3.fromRGB(255,30,60) TabSilentBtn.TextColor3=Color3.fromRGB(255,255,255) else TabSilentBtn.BackgroundColor3=Color3.fromRGB(30,30,45) TabSilentBtn.TextColor3=Color3.fromRGB(200,200,210) end
if tab=="FULL" then TabKillBtn.BackgroundColor3=Color3.fromRGB(255,0,0) TabKillBtn.TextColor3=Color3.fromRGB(255,255,255) else TabKillBtn.BackgroundColor3=Color3.fromRGB(30,30,45) TabKillBtn.TextColor3=Color3.fromRGB(200,200,210) end
if tab=="DIOS" then TabGodBtn.BackgroundColor3=Color3.fromRGB(255,215,0) TabGodBtn.TextColor3=Color3.fromRGB(0,0,0) else TabGodBtn.BackgroundColor3=Color3.fromRGB(30,30,45) TabGodBtn.TextColor3=Color3.fromRGB(200,200,210) end
end
CONNS[#CONNS+1]=TabFlyBtn.MouseButton1Click:Connect(function() SwitchTab("FLY") end)
CONNS[#CONNS+1]=TabESPBtn.MouseButton1Click:Connect(function() SwitchTab("ESP") end)
CONNS[#CONNS+1]=TabAimBtn.MouseButton1Click:Connect(function() SwitchTab("AIM") end)
CONNS[#CONNS+1]=TabSilentBtn.MouseButton1Click:Connect(function() SwitchTab("SILENT") end)
CONNS[#CONNS+1]=TabKillBtn.MouseButton1Click:Connect(function() SwitchTab("FULL") end)
CONNS[#CONNS+1]=TabGodBtn.MouseButton1Click:Connect(function() SwitchTab("DIOS") end)
local function Lbl(parent,txt,y,sz,col,bold)
local l=Instance.new("TextLabel") l.Size=UDim2.new(1,0,0,sz) l.Position=UDim2.new(0,0,0,y) l.BackgroundTransparency=1 l.Text=txt l.TextColor3=col l.TextSize=sz
if bold then l.Font=Enum.Font.GothamBlack else l.Font=Enum.Font.GothamBold end
l.TextXAlignment=Enum.TextXAlignment.Left l.ZIndex=6 l.Parent=parent return l
end
local function ToggleBtn(parent,txt,y,colOn,colOff,state)
local b=Instance.new("TextButton") b.Size=UDim2.new(1,0,0,26) b.Position=UDim2.new(0,0,0,y)
if state then b.BackgroundColor3=colOn else b.BackgroundColor3=colOff end
b.Text=txt b.TextColor3=Color3.fromRGB(255,255,255) b.TextSize=10 b.Font=Enum.Font.GothamBold b.ZIndex=6 b.Parent=parent
local c=Instance.new("UICorner") c.CornerRadius=UDim.new(0,8) c.Parent=b return b
end
local function MakeSlider(parent,y,col1,col2,initPct)
local wrap=Instance.new("Frame") wrap.Size=UDim2.new(1,0,0,28) wrap.Position=UDim2.new(0,0,0,y) wrap.BackgroundTransparency=1 wrap.ZIndex=6 wrap.Parent=parent
local bg=Instance.new("Frame") bg.Size=UDim2.new(1,0,0,14) bg.Position=UDim2.new(0,0,0,6) bg.BackgroundColor3=Color3.fromRGB(25,25,38) bg.BorderSizePixel=0 bg.Active=true bg.ZIndex=6 bg.Parent=wrap
local bc=Instance.new("UICorner") bc.CornerRadius=UDim.new(0,7) bc.Parent=bg
local fill=Instance.new("Frame") fill.Size=UDim2.new(initPct,0,1,0) fill.BackgroundColor3=col1 fill.BorderSizePixel=0 fill.ZIndex=7 fill.Parent=bg
local fc=Instance.new("UICorner") fc.CornerRadius=UDim.new(0,7) fc.Parent=fill
local grad=Instance.new("UIGradient") grad.Color=ColorSequence.new({ColorSequenceKeypoint.new(0,col1),ColorSequenceKeypoint.new(1,col2)}) grad.Parent=fill
local knob=Instance.new("Frame") knob.Size=UDim2.new(0,22,0,22) knob.Position=UDim2.new(initPct,-11,0.5,-11) knob.BackgroundColor3=Color3.fromRGB(255,255,255) knob.BorderSizePixel=0 knob.ZIndex=8 knob.Parent=wrap
local kc=Instance.new("UICorner") kc.CornerRadius=UDim.new(0,11) kc.Parent=knob
local ks=Instance.new("UIStroke") ks.Color=col1 ks.Thickness=2 ks.Parent=knob
return bg,fill,knob
end
local function SetSlider(fill,knob,pct) pct=math.clamp(pct,0,1) fill.Size=UDim2.new(pct,0,1,0) knob.Position=UDim2.new(pct,-11,0.5,-11) end
local FlyStatus=Lbl(PageFly,"● OFF  •  ON = Solo flotas",0,10,Color3.fromRGB(255,90,90),true)
local SpeedVal=Lbl(PageFly,"VELOCIDAD  120",18,11,Color3.fromRGB(0,255,170),true)
local SpeedBG,SpeedFill,SpeedKnob=MakeSlider(PageFly,36,Color3.fromRGB(0,255,170),Color3.fromRGB(0,180,255),120/300)
local FlyBtn=Instance.new("TextButton") FlyBtn.Size=UDim2.new(1,0,0,36) FlyBtn.Position=UDim2.new(0,0,0,70) FlyBtn.BackgroundColor3=Color3.fromRGB(0,255,170) FlyBtn.Text="✈️  FLY: OFF" FlyBtn.TextColor3=Color3.fromRGB(0,0,0) FlyBtn.TextSize=12 FlyBtn.Font=Enum.Font.GothamBlack FlyBtn.ZIndex=6 FlyBtn.Parent=PageFly
local FBC=Instance.new("UICorner") FBC.CornerRadius=UDim.new(0,10) FBC.Parent=FlyBtn
Lbl(PageFly,"Fly suave por CFrame • Sin BodyMovers",114,9,Color3.fromRGB(150,150,165),false)
Lbl(PageFly,"En Guerra Subterranea: vuela por tuneles",128,9,Color3.fromRGB(0,255,170),false)
local function UpdSpeed(pct) cfg.Speed=math.floor(cfg.MinSpeed+(cfg.MaxSpeed-cfg.MinSpeed)*pct) SpeedVal.Text="VELOCIDAD  "..cfg.Speed SetSlider(SpeedFill,SpeedKnob,pct) end
CONNS[#CONNS+1]=SpeedBG.InputBegan:Connect(function(input)
if input.UserInputType==Enum.UserInputType.MouseButton1 or input.UserInputType==Enum.UserInputType.Touch then
local dragging=true local function upd(pos) local rel=(pos.X-SpeedBG.AbsolutePosition.X)/SpeedBG.AbsoluteSize.X UpdSpeed(math.clamp(rel,0,1)) end upd(input.Position)
local mv=nil mv=UIS.InputChanged:Connect(function(inp) if (inp.UserInputType==Enum.UserInputType.MouseMovement or inp.UserInputType==Enum.UserInputType.Touch) and dragging then upd(inp.Position) end end)
local en=nil en=UIS.InputEnded:Connect(function(inp) if inp.UserInputType==Enum.UserInputType.MouseButton1 or inp.UserInputType==Enum.UserInputType.Touch then dragging=false if mv then mv:Disconnect() end if en then en:Disconnect() end end end)
end
end)
Lbl(PageESP,"ESP SOLO ENEMIGOS • SOLO CAJAS",0,10,Color3.fromRGB(0,255,100),true)
local ESPMasterBtn=ToggleBtn(PageESP,"ESP: ON",18,Color3.fromRGB(255,80,200),Color3.fromRGB(40,40,55),true)
local ESPBoxBtn=ToggleBtn(PageESP,"✓  BOXES",46,Color3.fromRGB(0,255,170),Color3.fromRGB(40,40,55),true)
local ESPFillBtn=ToggleBtn(PageESP,"✗  RELLENO BOX",74,Color3.fromRGB(0,180,255),Color3.fromRGB(40,40,55),false)
local ESPLineBtn=ToggleBtn(PageESP,"✗  LÍNEAS",102,Color3.fromRGB(0,255,170),Color3.fromRGB(40,40,55),false)
local ESPNameBtn=ToggleBtn(PageESP,"✗  NOMBRES",130,Color3.fromRGB(255,200,0),Color3.fromRGB(40,40,55),false)
local ESPDistBtn=ToggleBtn(PageESP,"✗  DISTANCIA",158,Color3.fromRGB(255,255,0),Color3.fromRGB(40,40,55),false)
local ESPAltBtn=ToggleBtn(PageESP,ADAPT.IsGuerra and "✓  ALTITUD (TUNEL)" or "✗  ALTITUD",186,Color3.fromRGB(0,255,255),Color3.fromRGB(40,40,55),ADAPT.IsGuerra)
local ESPHealthBtn=ToggleBtn(PageESP,"✗  BARRA VIDA",214,Color3.fromRGB(0,255,100),Color3.fromRGB(40,40,55),false)
local ESPHealthTxtBtn=ToggleBtn(PageESP,"✗  TEXTO VIDA",242,Color3.fromRGB(0,255,100),Color3.fromRGB(40,40,55),false)
local ESPChamsBtn=ToggleBtn(PageESP,"✗  CHAMS X PARED",270,Color3.fromRGB(255,80,200),Color3.fromRGB(40,40,55),false)
local ESPSkelBtn=ToggleBtn(PageESP,"✗  SKELETON",298,Color3.fromRGB(255,255,255),Color3.fromRGB(40,40,55),false)
local ESPHeadBtn=ToggleBtn(PageESP,"✗  PUNTO CABEZA",326,Color3.fromRGB(255,40,90),Color3.fromRGB(40,40,55),false)
local ESPWallBtn=ToggleBtn(PageESP,"✗  WALLHACK ESP X PARED",354,Color3.fromRGB(255,80,200),Color3.fromRGB(40,40,55),false)
Lbl(PageESP,"— PALETA ESP • CAJAS Y LÍNEAS —",382,10,Color3.fromRGB(255,255,255),true)
local PaletteLbl=Lbl(PageESP,"Color actual: AUTO (Verde/Rojo)",396,10,Color3.fromRGB(0,255,100),false)
local function MakeColorBtn(name,col,x,y)
local b=Instance.new("TextButton") b.Size=UDim2.new(0,34,0,22) b.Position=UDim2.new(0,x,0,y) b.BackgroundColor3=col b.Text="" b.ZIndex=6 b.Parent=PageESP
local c=Instance.new("UICorner") c.CornerRadius=UDim.new(0,6) c.Parent=b
local s=Instance.new("UIStroke") s.Color=Color3.fromRGB(255,255,255) s.Thickness=1 s.Transparency=0.6 s.Parent=b
CONNS[#CONNS+1]=b.MouseButton1Click:Connect(function()
if name=="AUTO" then cfg.ESPColorMode="Auto" cfg.Rainbow=false PaletteLbl.Text="Color actual: AUTO (Verde/Rojo)" PaletteLbl.TextColor3=Color3.fromRGB(0,255,100)
elseif name=="ARCOIRIS" then cfg.ESPColorMode="Rainbow" cfg.Rainbow=true PaletteLbl.Text="Color actual: ARCOIRIS" PaletteLbl.TextColor3=Color3.fromRGB(255,80,200)
else cfg.ESPColorMode=name cfg.ESPColor=col cfg.Rainbow=false PaletteLbl.Text="Color actual: "..name PaletteLbl.TextColor3=col end
end)
return b
end
MakeColorBtn("AUTO",Color3.fromRGB(0,255,100),0,412)
MakeColorBtn("Verde",Color3.fromRGB(0,255,100),38,412)
MakeColorBtn("Rojo",Color3.fromRGB(255,30,60),76,412)
MakeColorBtn("Azul",Color3.fromRGB(0,120,255),114,412)
MakeColorBtn("Morado",Color3.fromRGB(170,0,255),152,412)
MakeColorBtn("Amarillo",Color3.fromRGB(255,220,0),190,412)
MakeColorBtn("Rosa",Color3.fromRGB(255,80,200),0,438)
MakeColorBtn("Blanco",Color3.fromRGB(255,255,255),38,438)
MakeColorBtn("Cyan",Color3.fromRGB(0,255,255),76,438)
MakeColorBtn("Naranja",Color3.fromRGB(255,140,0),114,438)
MakeColorBtn("ARCOIRIS",Color3.fromRGB(255,0,255),152,438)
local function RefreshESP()
if cfg.ESP_On then ESPMasterBtn.Text="ESP: ON" ESPMasterBtn.BackgroundColor3=Color3.fromRGB(255,80,200) else ESPMasterBtn.Text="ESP: OFF" ESPMasterBtn.BackgroundColor3=Color3.fromRGB(40,40,55) end
if cfg.Box then ESPBoxBtn.Text="✓  BOXES" ESPBoxBtn.BackgroundColor3=Color3.fromRGB(0,255,170) else ESPBoxBtn.Text="✗  BOXES" ESPBoxBtn.BackgroundColor3=Color3.fromRGB(40,40,55) end
if cfg.BoxFill then ESPFillBtn.Text="✓  RELLENO BOX" ESPFillBtn.BackgroundColor3=Color3.fromRGB(0,180,255) else ESPFillBtn.Text="✗  RELLENO BOX" ESPFillBtn.BackgroundColor3=Color3.fromRGB(40,40,55) end
if cfg.Tracers then ESPLineBtn.Text="✓  LÍNEAS" ESPLineBtn.BackgroundColor3=Color3.fromRGB(0,255,170) else ESPLineBtn.Text="✗  LÍNEAS" ESPLineBtn.BackgroundColor3=Color3.fromRGB(40,40,55) end
if cfg.Name then ESPNameBtn.Text="✓  NOMBRES" ESPNameBtn.BackgroundColor3=Color3.fromRGB(255,200,0) else ESPNameBtn.Text="✗  NOMBRES" ESPNameBtn.BackgroundColor3=Color3.fromRGB(40,40,55) end
if cfg.Dist then ESPDistBtn.Text="✓  DISTANCIA" ESPDistBtn.BackgroundColor3=Color3.fromRGB(255,255,0) else ESPDistBtn.Text="✗  DISTANCIA" ESPDistBtn.BackgroundColor3=Color3.fromRGB(40,40,55) end
if cfg.Alt then ESPAltBtn.Text="✓  ALTITUD" ESPAltBtn.BackgroundColor3=Color3.fromRGB(0,255,255) else ESPAltBtn.Text="✗  ALTITUD" ESPAltBtn.BackgroundColor3=Color3.fromRGB(40,40,55) end
if cfg.Health then ESPHealthBtn.Text="✓  BARRA VIDA" ESPHealthBtn.BackgroundColor3=Color3.fromRGB(0,255,100) else ESPHealthBtn.Text="✗  BARRA VIDA" ESPHealthBtn.BackgroundColor3=Color3.fromRGB(40,40,55) end
if cfg.HealthTxt then ESPHealthTxtBtn.Text="✓  TEXTO VIDA" ESPHealthTxtBtn.BackgroundColor3=Color3.fromRGB(0,255,100) else ESPHealthTxtBtn.Text="✗  TEXTO VIDA" ESPHealthTxtBtn.BackgroundColor3=Color3.fromRGB(40,40,55) end
if cfg.Chams then ESPChamsBtn.Text="✓  CHAMS X PARED" ESPChamsBtn.BackgroundColor3=Color3.fromRGB(255,80,200) else ESPChamsBtn.Text="✗  CHAMS X PARED" ESPChamsBtn.BackgroundColor3=Color3.fromRGB(40,40,55) end
if cfg.Skeleton then ESPSkelBtn.Text="✓  SKELETON" ESPSkelBtn.BackgroundColor3=Color3.fromRGB(255,255,255) else ESPSkelBtn.Text="✗  SKELETON" ESPSkelBtn.BackgroundColor3=Color3.fromRGB(40,40,55) end
if cfg.HeadDot then ESPHeadBtn.Text="✓  PUNTO CABEZA" ESPHeadBtn.BackgroundColor3=Color3.fromRGB(255,40,90) else ESPHeadBtn.Text="✗  PUNTO CABEZA" ESPHeadBtn.BackgroundColor3=Color3.fromRGB(40,40,55) end
if cfg.WallESP then ESPWallBtn.Text="✓  WALLHACK ESP X PARED" ESPWallBtn.BackgroundColor3=Color3.fromRGB(255,80,200) else ESPWallBtn.Text="✗  WALLHACK ESP X PARED" ESPWallBtn.BackgroundColor3=Color3.fromRGB(40,40,55) end
end
CONNS[#CONNS+1]=ESPMasterBtn.MouseButton1Click:Connect(function() cfg.ESP_On=not cfg.ESP_On RefreshESP() end)
CONNS[#CONNS+1]=ESPBoxBtn.MouseButton1Click:Connect(function() cfg.Box=not cfg.Box RefreshESP() end)
CONNS[#CONNS+1]=ESPFillBtn.MouseButton1Click:Connect(function() cfg.BoxFill=not cfg.BoxFill RefreshESP() end)
CONNS[#CONNS+1]=ESPLineBtn.MouseButton1Click:Connect(function() cfg.Tracers=not cfg.Tracers RefreshESP() end)
CONNS[#CONNS+1]=ESPNameBtn.MouseButton1Click:Connect(function() cfg.Name=not cfg.Name RefreshESP() end)
CONNS[#CONNS+1]=ESPDistBtn.MouseButton1Click:Connect(function() cfg.Dist=not cfg.Dist RefreshESP() end)
CONNS[#CONNS+1]=ESPAltBtn.MouseButton1Click:Connect(function() cfg.Alt=not cfg.Alt RefreshESP() end)
CONNS[#CONNS+1]=ESPHealthBtn.MouseButton1Click:Connect(function() cfg.Health=not cfg.Health RefreshESP() end)
CONNS[#CONNS+1]=ESPHealthTxtBtn.MouseButton1Click:Connect(function() cfg.HealthTxt=not cfg.HealthTxt RefreshESP() end)
CONNS[#CONNS+1]=ESPChamsBtn.MouseButton1Click:Connect(function() cfg.Chams=not cfg.Chams RefreshESP() end)
CONNS[#CONNS+1]=ESPSkelBtn.MouseButton1Click:Connect(function() cfg.Skeleton=not cfg.Skeleton RefreshESP() end)
CONNS[#CONNS+1]=ESPHeadBtn.MouseButton1Click:Connect(function() cfg.HeadDot=not cfg.HeadDot RefreshESP() end)
CONNS[#CONNS+1]=ESPWallBtn.MouseButton1Click:Connect(function() cfg.WallESP=not cfg.WallESP RefreshESP() end)
Lbl(PageAim,"AIMBOT PEGADO • SOLO VERDE",0,10,Color3.fromRGB(255,30,60),true)
local FOVVal=Lbl(PageAim,"FOV AIM  300 • MAX 500 = ATRAS SI SE VE",16,10,Color3.fromRGB(255,200,0),true)
local FOVBG,FOVFill,FOVKnob=MakeSlider(PageAim,32,Color3.fromRGB(255,200,0),Color3.fromRGB(255,80,200),(300-40)/(500-40))
local FOVBtn=ToggleBtn(PageAim,"✓  FOV AIM: ON • SOLO 1 CIRCULO",66,Color3.fromRGB(255,200,0),Color3.fromRGB(40,40,55),true)
local AimBtn=ToggleBtn(PageAim,"✓  AIMBOT PEGADO: ON",94,Color3.fromRGB(255,60,80),Color3.fromRGB(40,40,55),true)
local AimLOSBtn=ToggleBtn(PageAim,"✓  AIM: SOLO CON VISIÓN",122,Color3.fromRGB(0,255,170),Color3.fromRGB(40,40,55),true)
local AimWallBtn=ToggleBtn(PageAim,"✗  AIM: BALAS X PARED",150,Color3.fromRGB(255,30,60),Color3.fromRGB(40,40,55),false)
local AimWallhackBtn=ToggleBtn(PageAim,"✗  AIM: WALLHACK",178,Color3.fromRGB(255,80,200),Color3.fromRGB(40,40,55),false)
Lbl(PageAim,"Giro fuerte = se despega • Suave = pegado",208,9,Color3.fromRGB(255,30,60),false)
Lbl(PageAim,"Verde = afuera • Rojo = nunca apunta",222,9,Color3.fromRGB(0,255,100),false)
Lbl(PageAim,"Un solo controlador de camara • Sin pelea",236,9,Color3.fromRGB(0,255,170),false)
local function RefreshAim()
if cfg.FOV_On then FOVBtn.Text="✓  FOV AIM: ON • SOLO 1 CIRCULO" FOVBtn.BackgroundColor3=Color3.fromRGB(255,200,0) FOVBtn.TextColor3=Color3.fromRGB(0,0,0) else FOVBtn.Text="✗  FOV AIM: OFF" FOVBtn.BackgroundColor3=Color3.fromRGB(40,40,55) FOVBtn.TextColor3=Color3.fromRGB(255,255,255) end
if cfg.Aimbot then AimBtn.Text="✓  AIMBOT PEGADO: ON" AimBtn.BackgroundColor3=Color3.fromRGB(255,60,80) else AimBtn.Text="✗  AIMBOT: OFF" AimBtn.BackgroundColor3=Color3.fromRGB(40,40,55) end
if cfg.AimLOS then AimLOSBtn.Text="✓  AIM: SOLO CON VISIÓN" AimLOSBtn.BackgroundColor3=Color3.fromRGB(0,255,170) else AimLOSBtn.Text="✗  AIM: SOLO CON VISIÓN" AimLOSBtn.BackgroundColor3=Color3.fromRGB(40,40,55) end
if cfg.AimWall then AimWallBtn.Text="✓  AIM: BALAS X PARED" AimWallBtn.BackgroundColor3=Color3.fromRGB(255,30,60) else AimWallBtn.Text="✗  AIM: BALAS X PARED" AimWallBtn.BackgroundColor3=Color3.fromRGB(40,40,55) end
if cfg.Wallhack then AimWallhackBtn.Text="✓  AIM: WALLHACK" AimWallhackBtn.BackgroundColor3=Color3.fromRGB(255,80,200) else AimWallhackBtn.Text="✗  AIM: WALLHACK" AimWallhackBtn.BackgroundColor3=Color3.fromRGB(40,40,55) end
end
CONNS[#CONNS+1]=FOVBtn.MouseButton1Click:Connect(function() cfg.FOV_On=not cfg.FOV_On RefreshAim() end)
CONNS[#CONNS+1]=AimBtn.MouseButton1Click:Connect(function() cfg.Aimbot=not cfg.Aimbot if not cfg.Aimbot then AimLock=nil CurrentAim=nil end RefreshAim() end)
CONNS[#CONNS+1]=AimLOSBtn.MouseButton1Click:Connect(function() cfg.AimLOS=not cfg.AimLOS if cfg.AimLOS then cfg.AimWall=false end RefreshAim() end)
CONNS[#CONNS+1]=AimWallBtn.MouseButton1Click:Connect(function() cfg.AimWall=not cfg.AimWall if cfg.AimWall then cfg.AimLOS=false end RefreshAim() end)
CONNS[#CONNS+1]=AimWallhackBtn.MouseButton1Click:Connect(function() cfg.Wallhack=not cfg.Wallhack RefreshAim() RefreshESP() RefreshSilent() end)
local function UpdFOV(pct) cfg.FOV_R=math.floor(40+(500-40)*pct) FOVVal.Text="FOV AIM  "..cfg.FOV_R..(cfg.FOV_R>=450 and " • MAX = ATRAS SI SE VE" or "") SetSlider(FOVFill,FOVKnob,pct) end
CONNS[#CONNS+1]=FOVBG.InputBegan:Connect(function(input)
if input.UserInputType==Enum.UserInputType.MouseButton1 or input.UserInputType==Enum.UserInputType.Touch then
local dragging=true local function upd(pos) local rel=(pos.X-FOVBG.AbsolutePosition.X)/FOVBG.AbsoluteSize.X UpdFOV(math.clamp(rel,0,1)) end upd(input.Position)
local mv=nil mv=UIS.InputChanged:Connect(function(inp) if (inp.UserInputType==Enum.UserInputType.MouseMovement or inp.UserInputType==Enum.UserInputType.Touch) and dragging then upd(inp.Position) end end)
local en=nil en=UIS.InputEnded:Connect(function(inp) if inp.UserInputType==Enum.UserInputType.MouseButton1 or inp.UserInputType==Enum.UserInputType.Touch then dragging=false if mv then mv:Disconnect() end if en then en:Disconnect() end end end)
end
end)
Lbl(PageSilent,"SILENT SIEMPRE • PECHO PEGADO • NO HAY QUE PRESIONAR NADA",0,10,Color3.fromRGB(255,30,60),true)
local SilentBtn=ToggleBtn(PageSilent,"✓  SILENT: ON • SIEMPRE",18,Color3.fromRGB(255,30,60),Color3.fromRGB(40,40,55),true)
local SilentFollowBtn=ToggleBtn(PageSilent,"✓  BALA SIGUE AL ENEMIGO",46,Color3.fromRGB(255,30,60),Color3.fromRGB(40,40,55),true)
local SilentChestBtn=ToggleBtn(PageSilent,"✓  OBJETIVO: PECHO",74,Color3.fromRGB(255,30,60),Color3.fromRGB(40,40,55),true)
local SilentLOSBtn=ToggleBtn(PageSilent,"✓  SILENT: SOLO CON VISIÓN",102,Color3.fromRGB(0,255,170),Color3.fromRGB(40,40,55),true)
local SilentWallBtn=ToggleBtn(PageSilent,"✗  SILENT: BALAS X PARED",130,Color3.fromRGB(255,30,60),Color3.fromRGB(40,40,55),false)
local SilentWallhackBtn=ToggleBtn(PageSilent,"✗  SILENT: WALLHACK",158,Color3.fromRGB(255,80,200),Color3.fromRGB(40,40,55),false)
local SilentAlwaysBtn=ToggleBtn(PageSilent,"✓  SIEMPRE ACTIVO",186,Color3.fromRGB(255,30,60),Color3.fromRGB(40,40,55),true)
local SilentFOVVal=Lbl(PageSilent,"FOV SILENT  350",214,10,Color3.fromRGB(255,80,200),true)
local SilentFOVBG,SilentFOVFill,SilentFOVKnob=MakeSlider(PageSilent,230,Color3.fromRGB(255,80,200),Color3.fromRGB(255,200,0),(350-40)/(500-40))
Lbl(PageSilent,"No presiones nada • Solo apunta solo al pecho",262,9,Color3.fromRGB(255,80,200),false)
Lbl(PageSilent,"Verde = afuera • Se pega y no se suelta",276,9,Color3.fromRGB(0,255,170),false)
local function RefreshSilent()
if cfg.Silent then SilentBtn.Text="✓  SILENT: ON • SIEMPRE" SilentBtn.BackgroundColor3=Color3.fromRGB(255,30,60) else SilentBtn.Text="✗  SILENT: OFF" SilentBtn.BackgroundColor3=Color3.fromRGB(40,40,55) end
if cfg.SilentFollow then SilentFollowBtn.Text="✓  BALA SIGUE AL ENEMIGO" SilentFollowBtn.BackgroundColor3=Color3.fromRGB(255,30,60) else SilentFollowBtn.Text="✗  BALA SIGUE AL ENEMIGO" SilentFollowBtn.BackgroundColor3=Color3.fromRGB(40,40,55) end
if cfg.SilentChest then SilentChestBtn.Text="✓  OBJETIVO: PECHO" SilentChestBtn.BackgroundColor3=Color3.fromRGB(255,30,60) else SilentChestBtn.Text="✗  OBJETIVO: PECHO" SilentChestBtn.BackgroundColor3=Color3.fromRGB(40,40,55) end
if cfg.SilentLOS then SilentLOSBtn.Text="✓  SILENT: SOLO CON VISIÓN" SilentLOSBtn.BackgroundColor3=Color3.fromRGB(0,255,170) else SilentLOSBtn.Text="✗  SILENT: SOLO CON VISIÓN" SilentLOSBtn.BackgroundColor3=Color3.fromRGB(40,40,55) end
if cfg.SilentWall then SilentWallBtn.Text="✓  SILENT: BALAS X PARED" SilentWallBtn.BackgroundColor3=Color3.fromRGB(255,30,60) else SilentWallBtn.Text="✗  SILENT: BALAS X PARED" SilentWallBtn.BackgroundColor3=Color3.fromRGB(40,40,55) end
if cfg.Wallhack then SilentWallhackBtn.Text="✓  SILENT: WALLHACK" SilentWallhackBtn.BackgroundColor3=Color3.fromRGB(255,80,200) else SilentWallhackBtn.Text="✗  SILENT: WALLHACK" SilentWallhackBtn.BackgroundColor3=Color3.fromRGB(40,40,55) end
if cfg.SilentAlways then SilentAlwaysBtn.Text="✓  SIEMPRE ACTIVO" SilentAlwaysBtn.BackgroundColor3=Color3.fromRGB(255,30,60) else SilentAlwaysBtn.Text="✗  SIEMPRE ACTIVO" SilentAlwaysBtn.BackgroundColor3=Color3.fromRGB(40,40,55) end
end
CONNS[#CONNS+1]=SilentBtn.MouseButton1Click:Connect(function() cfg.Silent=not cfg.Silent if cfg.Silent then cfg.SilentAlways=true end RefreshSilent() end)
CONNS[#CONNS+1]=SilentFollowBtn.MouseButton1Click:Connect(function() cfg.SilentFollow=not cfg.SilentFollow RefreshSilent() end)
CONNS[#CONNS+1]=SilentChestBtn.MouseButton1Click:Connect(function() cfg.SilentChest=not cfg.SilentChest RefreshSilent() end)
CONNS[#CONNS+1]=SilentLOSBtn.MouseButton1Click:Connect(function() cfg.SilentLOS=not cfg.SilentLOS if cfg.SilentLOS then cfg.SilentWall=false end RefreshSilent() end)
CONNS[#CONNS+1]=SilentWallBtn.MouseButton1Click:Connect(function() cfg.SilentWall=not cfg.SilentWall if cfg.SilentWall then cfg.SilentLOS=false end RefreshSilent() end)
CONNS[#CONNS+1]=SilentWallhackBtn.MouseButton1Click:Connect(function() cfg.Wallhack=not cfg.Wallhack RefreshAim() RefreshESP() RefreshSilent() end)
CONNS[#CONNS+1]=SilentAlwaysBtn.MouseButton1Click:Connect(function() cfg.SilentAlways=not cfg.SilentAlways if cfg.SilentAlways then cfg.Silent=true end RefreshSilent() end)
local function UpdSilentFOV(pct) cfg.SilentFOV=math.floor(40+(500-40)*pct) SilentFOVVal.Text="FOV SILENT  "..cfg.SilentFOV SetSlider(SilentFOVFill,SilentFOVKnob,pct) end
CONNS[#CONNS+1]=SilentFOVBG.InputBegan:Connect(function(input)
if input.UserInputType==Enum.UserInputType.MouseButton1 or input.UserInputType==Enum.UserInputType.Touch then
local dragging=true local function upd(pos) local rel=(pos.X-SilentFOVBG.AbsolutePosition.X)/SilentFOVBG.AbsoluteSize.X UpdSilentFOV(math.clamp(rel,0,1)) end upd(input.Position)
local mv=nil mv=UIS.InputChanged:Connect(function(inp) if (inp.UserInputType==Enum.UserInputType.MouseMovement or inp.UserInputType==Enum.UserInputType.Touch) and dragging then upd(inp.Position) end end)
local en=nil en=UIS.InputEnded:Connect(function(inp) if inp.UserInputType==Enum.UserInputType.MouseButton1 or inp.UserInputType==Enum.UserInputType.Touch then dragging=false if mv then mv:Disconnect() end if en then en:Disconnect() end end end)
end
end)
Lbl(PageKill,"FULL DESCARADO • INSTAKILL",0,12,Color3.fromRGB(255,0,0),true)
Lbl(PageKill,"Enemigo muere al instante, AUN X PARED",18,10,Color3.fromRGB(255,255,255),false)
Lbl(PageKill,"Sin bala • Sin disparar • Sin apuntar",32,10,Color3.fromRGB(255,200,0),false)
local KillBtn=ToggleBtn(PageKill,"✗  FULL DESCARADO: OFF",56,Color3.fromRGB(255,0,0),Color3.fromRGB(40,40,55),false)
Lbl(PageKill,"Solo enemigos que SI se les puede",90,9,Color3.fromRGB(0,255,100),false)
Lbl(PageKill,"hacer dano. Aliados nunca mueren.",104,9,Color3.fromRGB(0,255,100),false)
Lbl(PageKill,"Ahora mata X PARED y CUENTA LA KILL.",118,9,Color3.fromRGB(255,30,60),false)
Lbl(PageKill,"NUEVO: A PUÑOS / SIN ARMA • 999 DANO",132,10,Color3.fromRGB(255,0,255),true)
Lbl(PageKill,"Capo de Batalla y juegos sin pistola",146,9,Color3.fromRGB(255,255,255),false)
Lbl(PageKill,"ya mueren de la nada, sin tocarlos.",160,9,Color3.fromRGB(255,255,255),false)
local PowerLbl=Lbl(PageKill,"Poderes encontrados: buscando...",174,9,Color3.fromRGB(0,255,255),false)
local function RefreshKill()
if cfg.InstaKill then KillBtn.Text="✓  FULL DESCARADO: ON • INSTAKILL X PARED" KillBtn.BackgroundColor3=Color3.fromRGB(255,0,0) else KillBtn.Text="✗  FULL DESCARADO: OFF" KillBtn.BackgroundColor3=Color3.fromRGB(40,40,55) end
end
CONNS[#CONNS+1]=KillBtn.MouseButton1Click:Connect(function() cfg.InstaKill=not cfg.InstaKill RefreshKill() end)
Lbl(PageGod,"MODO DIOS • INMORTAL",0,12,Color3.fromRGB(255,215,0),true)
Lbl(PageGod,"Siempre quedas a 1 de vida • Nunca mueres",18,10,Color3.fromRGB(255,255,255),false)
Lbl(PageGod,"Funciona en todos los juegos",32,10,Color3.fromRGB(0,255,170),false)
local GodBtn=ToggleBtn(PageGod,"✗  MODO DIOS: OFF",56,Color3.fromRGB(255,215,0),Color3.fromRGB(40,40,55),false)
local GodKeepBtn=ToggleBtn(PageGod,"✓  QUEDAR A 1 DE VIDA",84,Color3.fromRGB(255,215,0),Color3.fromRGB(40,40,55),true)
local GodVoidBtn=ToggleBtn(PageGod,"✓  ANTI-VACIO / ANTI-CAIDA",112,Color3.fromRGB(255,215,0),Color3.fromRGB(40,40,55),true)
local GodBulletBtn=ToggleBtn(PageGod,"✓  BALAS NO TE HACEN NADA",140,Color3.fromRGB(255,215,0),Color3.fromRGB(40,40,55),true)
local GodRagBtn=ToggleBtn(PageGod,"✓  NO TE CAES / NO TE BUGEAS",168,Color3.fromRGB(255,215,0),Color3.fromRGB(40,40,55),true)
local GodStatus=Lbl(PageGod,"Estado: Mortal",196,10,Color3.fromRGB(255,90,90),true)
Lbl(PageGod,"Si te disparan, no bajas de 1 y no te tumbas.",214,9,Color3.fromRGB(255,255,255),false)
Lbl(PageGod,"Si te intentan matar, te levantas al instante.",228,9,Color3.fromRGB(255,255,255),false)
local function RefreshGod()
if cfg.GodMode then GodBtn.Text="✓  MODO DIOS: ON • INMORTAL" GodBtn.BackgroundColor3=Color3.fromRGB(255,215,0) GodBtn.TextColor3=Color3.fromRGB(0,0,0) GodStatus.Text="Estado: INMORTAL • BALAS NO PEGAN" GodStatus.TextColor3=Color3.fromRGB(0,255,100)
else GodBtn.Text="✗  MODO DIOS: OFF" GodBtn.BackgroundColor3=Color3.fromRGB(40,40,55) GodBtn.TextColor3=Color3.fromRGB(255,255,255) GodStatus.Text="Estado: Mortal" GodStatus.TextColor3=Color3.fromRGB(255,90,90) end
if cfg.GodKeep1 then GodKeepBtn.Text="✓  QUEDAR A 1 DE VIDA" GodKeepBtn.BackgroundColor3=Color3.fromRGB(255,215,0) else GodKeepBtn.Text="✗  QUEDAR A 1 DE VIDA" GodKeepBtn.BackgroundColor3=Color3.fromRGB(40,40,55) end
if cfg.GodAntiVoid then GodVoidBtn.Text="✓  ANTI-VACIO / ANTI-CAIDA" GodVoidBtn.BackgroundColor3=Color3.fromRGB(255,215,0) else GodVoidBtn.Text="✗  ANTI-VACIO / ANTI-CAIDA" GodVoidBtn.BackgroundColor3=Color3.fromRGB(40,40,55) end
if cfg.GodAntiBullet then GodBulletBtn.Text="✓  BALAS NO TE HACEN NADA" GodBulletBtn.BackgroundColor3=Color3.fromRGB(255,215,0) else GodBulletBtn.Text="✗  BALAS NO TE HACEN NADA" GodBulletBtn.BackgroundColor3=Color3.fromRGB(40,40,55) end
if cfg.GodAntiRagdoll then GodRagBtn.Text="✓  NO TE CAES / NO TE BUGEAS" GodRagBtn.BackgroundColor3=Color3.fromRGB(255,215,0) else GodRagBtn.Text="✗  NO TE CAES / NO TE BUGEAS" GodRagBtn.BackgroundColor3=Color3.fromRGB(40,40,55) end
end
local function ReviveInstant()
local char,hrp,hum=GetChar() if not char or not hrp or not hum then return end
pcall(function()
hum.BreakJointsOnDeath=false
hum.Health=hum.MaxHealth
hum.PlatformStand=false
hum.AutoRotate=true
hum:SetStateEnabled(Enum.HumanoidStateType.Dead,false)
hum:SetStateEnabled(Enum.HumanoidStateType.Ragdoll,false)
hum:SetStateEnabled(Enum.HumanoidStateType.FallingDown,false)
hum:SetStateEnabled(Enum.HumanoidStateType.Physics,false)
hum:ChangeState(Enum.HumanoidStateType.GettingUp)
local pos=hrp.Position
if S.LastGodPos and (pos-S.LastGodPos).Magnitude<200 then
hrp.CFrame=CFrame.new(pos+Vector3.new(0,0.5,0))
end
hrp.AssemblyLinearVelocity=Vector3.new(0,0,0)
hrp.AssemblyAngularVelocity=Vector3.new(0,0,0)
end)
end
local function ApplyGodMode()
local char,hrp,hum=GetChar() if not char or not hum then return end
pcall(function()
hum.BreakJointsOnDeath=false
hum:SetStateEnabled(Enum.HumanoidStateType.Dead,false)
hum:SetStateEnabled(Enum.HumanoidStateType.Ragdoll,false)
hum:SetStateEnabled(Enum.HumanoidStateType.FallingDown,false)
hum:SetStateEnabled(Enum.HumanoidStateType.Physics,false)
if hrp then S.LastGodPos=hrp.Position end
end)
if S.GodFF and S.GodFF.Parent~=char then S.GodFF=nil end
if not S.GodFF then
local ff=Instance.new("ForceField") ff.Name="WC_GOD" ff.Visible=false
pcall(function() ff.Parent=char S.GodFF=ff end)
end
if S.GodConn then pcall(function() S.GodConn:Disconnect() end) S.GodConn=nil end
if S.GodDiedConn then pcall(function() S.GodDiedConn:Disconnect() end) S.GodDiedConn=nil end
if S.GodStateConn then pcall(function() S.GodStateConn:Disconnect() end) S.GodStateConn=nil end
S.GodConn=hum.HealthChanged:Connect(function()
if not cfg.GodMode then return end
if hum.Health<hum.MaxHealth then
pcall(function() hum.Health=hum.MaxHealth end)
end
if hum.Health<=1 then ReviveInstant() end
end)
S.GodDiedConn=hum.Died:Connect(function()
if not cfg.GodMode then return end
task.spawn(function()
for i=1,5 do
if not cfg.GodMode then break end
ReviveInstant()
task.wait(0.05)
end
end)
end)
S.GodStateConn=hum.StateChanged:Connect(function(_,new)
if not cfg.GodMode then return end
if new==Enum.HumanoidStateType.Dead or new==Enum.HumanoidStateType.Ragdoll or new==Enum.HumanoidStateType.FallingDown or new==Enum.HumanoidStateType.Physics or new==Enum.HumanoidStateType.Seated then
ReviveInstant()
end
end)
end
local function RemoveGodMode()
if S.GodConn then pcall(function() S.GodConn:Disconnect() end) S.GodConn=nil end
if S.GodDiedConn then pcall(function() S.GodDiedConn:Disconnect() end) S.GodDiedConn=nil end
if S.GodStateConn then pcall(function() S.GodStateConn:Disconnect() end) S.GodStateConn=nil end
if S.GodFF then pcall(function() S.GodFF:Destroy() end) S.GodFF=nil end
local char,hrp,hum=GetChar() if hum then pcall(function() hum.BreakJointsOnDeath=true hum:SetStateEnabled(Enum.HumanoidStateType.Dead,true) hum:SetStateEnabled(Enum.HumanoidStateType.Ragdoll,true) hum:SetStateEnabled(Enum.HumanoidStateType.FallingDown,true) hum:SetStateEnabled(Enum.HumanoidStateType.Physics,true) end) end
end
CONNS[#CONNS+1]=GodBtn.MouseButton1Click:Connect(function() cfg.GodMode=not cfg.GodMode if cfg.GodMode then ApplyGodMode() ReviveInstant() else RemoveGodMode() end RefreshGod() end)
CONNS[#CONNS+1]=GodKeepBtn.MouseButton1Click:Connect(function() cfg.GodKeep1=not cfg.GodKeep1 RefreshGod() end)
CONNS[#CONNS+1]=GodVoidBtn.MouseButton1Click:Connect(function() cfg.GodAntiVoid=not cfg.GodAntiVoid RefreshGod() end)
CONNS[#CONNS+1]=GodBulletBtn.MouseButton1Click:Connect(function() cfg.GodAntiBullet=not cfg.GodAntiBullet if cfg.GodAntiBullet and cfg.GodMode then ApplyGodMode() end RefreshGod() end)
CONNS[#CONNS+1]=GodRagBtn.MouseButton1Click:Connect(function() cfg.GodAntiRagdoll=not cfg.GodAntiRagdoll if cfg.GodAntiRagdoll and cfg.GodMode then ApplyGodMode() end RefreshGod() end)
local function UpdateFlyUI()
if cfg.Flying then FlyBtn.Text="🔥  FLY: ON" FlyBtn.BackgroundColor3=Color3.fromRGB(255,60,80) FlyBtn.TextColor3=Color3.fromRGB(255,255,255) FlyStatus.Text="● ON  •  Quieto = Flotas" FlyStatus.TextColor3=Color3.fromRGB(0,255,170) FloatBtn.BackgroundColor3=Color3.fromRGB(255,60,80)
else FlyBtn.Text="✈️  FLY: OFF" FlyBtn.BackgroundColor3=Color3.fromRGB(0,255,170) FlyBtn.TextColor3=Color3.fromRGB(0,0,0) FlyStatus.Text="● OFF  •  ON = Solo flotas" FlyStatus.TextColor3=Color3.fromRGB(255,90,90) FloatBtn.BackgroundColor3=Color3.fromRGB(0,255,170) end
end
local function RemoveMovers() if S.BV then pcall(function() S.BV:Destroy() end) S.BV=nil end if S.BG then pcall(function() S.BG:Destroy() end) S.BG=nil end end
local function SetNoclip(char,enabled)
if S.NoclipConn then S.NoclipConn:Disconnect() S.NoclipConn=nil end
if enabled then S.NoclipConn=RS.Stepped:Connect(function() if not cfg.Flying then return end for _,v in ipairs(char:GetDescendants()) do if v:IsA("BasePart") and v.CanCollide then v.CanCollide=false end end end)
else for _,v in ipairs(char:GetDescendants()) do if v:IsA("BasePart") and v.Name~="HumanoidRootPart" then pcall(function() v.CanCollide=true end) end end end
end
local function ToggleFly()
local char,hrp,hum=GetChar() if not char then return end
cfg.Flying=not cfg.Flying
if cfg.Flying then S.LastPos=hrp.Position hum.PlatformStand=false SetNoclip(char,true) hrp.AssemblyLinearVelocity=Vector3.new(0,0,0) S.Velocity=Vector3.new(0,0,0)
else SetNoclip(char,false) hrp.AssemblyLinearVelocity=Vector3.new(0,0,0) S.Velocity=Vector3.new(0,0,0) end
UpdateFlyUI()
end
CONNS[#CONNS+1]=FlyBtn.MouseButton1Click:Connect(ToggleFly)
CONNS[#CONNS+1]=UIS.InputBegan:Connect(function(input,gpe)
if input.UserInputType==Enum.UserInputType.Touch or input.UserInputType==Enum.UserInputType.MouseButton1 then
local key=tostring(input) local isJoy=false local cam=WS.CurrentCamera if cam and input.UserInputType==Enum.UserInputType.Touch and input.Position.X<cam.ViewportSize.X*0.45 then isJoy=true end
ActiveTouches[key]={startPos=input.Position,startTime=tick(),isJoy=isJoy,isCam=false,moved=0}
S.Firing=true
end
if gpe then return end
if input.UserInputType==Enum.UserInputType.Keyboard then S.Keys[input.KeyCode]=true if input.KeyCode==Enum.KeyCode.F then ToggleFly() end end
end)
CONNS[#CONNS+1]=UIS.InputEnded:Connect(function(input)
if input.UserInputType==Enum.UserInputType.MouseButton1 or input.UserInputType==Enum.UserInputType.Touch then
local key=tostring(input) S.Firing=false ActiveTouches[key]=nil
end
if input.UserInputType==Enum.UserInputType.Keyboard then S.Keys[input.KeyCode]=false end
end)
local ESP_Data={}
local function GetOwner(m)
local o=nil pcall(function() o=Players:GetPlayerFromCharacter(m) end) if o then return o end
local attr=nil pcall(function() attr=m:GetAttribute("Owner") or m:GetAttribute("OwnerId") or m:GetAttribute("Player") end)
if attr then
if typeof(attr)=="Instance" and attr:IsA("Player") then return attr end
for _,p in ipairs(Players:GetPlayers()) do if p.Name==tostring(attr) or p.UserId==tonumber(attr) then return p end end
end
local ov=m:FindFirstChild("Owner") or m:FindFirstChild("Player") or m:FindFirstChild("Creator")
if ov and ov.Value and typeof(ov.Value)=="Instance" and ov.Value:IsA("Player") then return ov.Value end
if ov and ov.Value then for _,p in ipairs(Players:GetPlayers()) do if p.Name==tostring(ov.Value) then return p end end end
for _,p in ipairs(Players:GetPlayers()) do if p.Name==m.Name or p.DisplayName==m.Name then return p end end
return nil
end
local function GetTeamValue(plr, charModel)
if plr then
if plr.Team then return tostring(plr.Team.Name) end
local v1=plr:FindFirstChild("Team") if v1 and v1.Value then return tostring(v1.Value) end
if plr:GetAttribute("Team")~=nil then return tostring(plr:GetAttribute("Team")) end
local ls=plr:FindFirstChild("leaderstats") if ls then local t=ls:FindFirstChild("Team") or ls:FindFirstChild("Equipo") if t and t.Value then return tostring(t.Value) end end
end
if charModel then
if charModel:GetAttribute("Team")~=nil then return tostring(charModel:GetAttribute("Team")) end
local v2=charModel:FindFirstChild("Team") if v2 and v2.Value then return tostring(v2.Value) end
local shirt=charModel:FindFirstChildOfClass("Shirt") if shirt and shirt.ShirtTemplate and shirt.ShirtTemplate~="" then return "SHIRT:"..shirt.ShirtTemplate end
end
return nil
end
local function ClearLockForNewRound()
AimLock=nil CurrentAim=nil CurrentSilent=nil SilentLock=nil AimLockLostTime=0 SilentLockLostTime=0 LOSCache={}
end
local function DistinctTeamAttrCount()
local set={} local n=0
for _,plr in ipairs(Players:GetPlayers()) do
if plr.Character then local v=plr.Character:GetAttribute("Team") if v~=nil and set[tostring(v)]==nil then set[tostring(v)]=true n=n+1 end end
end
return n
end
local function HasProtection(m)
if m:FindFirstChildOfClass("ForceField") then return true end
if m:GetAttribute("Invincible")==true or m:GetAttribute("GodMode")==true or m:GetAttribute("SpawnProtection")==true then return true end
local hum=m:FindFirstChildOfClass("Humanoid")
if hum then
if hum:GetAttribute("Invincible")==true then return true end
if hum.MaxHealth>=100000 then return true end
end
for _,v in ipairs(m:GetDescendants()) do if v:IsA("ForceField") then return true end end
return false
end
local function IsAlly(m)
local owner=GetOwner(m)
if owner then
if owner==LP then return true end
if HasProtection(m) then return true end
if LP.Neutral==true or owner.Neutral==true then return false end
local myTeam=GetTeamValue(LP, LP.Character) local otherTeam=GetTeamValue(owner, m)
if myTeam and otherTeam and myTeam~="" and otherTeam~="" and myTeam==otherTeam then return true end
if LP.Team~=nil and owner.Team~=nil and owner.Team==LP.Team then return true end
if LP.TeamColor and owner.TeamColor and LP.TeamColor.Color~=Color3.fromRGB(255,255,255) and LP.TeamColor.Color==owner.TeamColor.Color then return true end
if DistinctTeamAttrCount()>=2 then
local myV=LP.Character and LP.Character:GetAttribute("Team")
local otherV=m:GetAttribute("Team")
if myV~=nil and otherV~=nil and myV==otherV then return true end
end
do local v1=LP:FindFirstChild("Team") local v2=owner:FindFirstChild("Team") if v1 and v2 and v1.Value~=nil and v1.Value~="" and v1.Value==v2.Value then return true end end
do local v1=LP.Character and LP.Character:FindFirstChild("Team") local v2=m:FindFirstChild("Team") if v1 and v2 and v1.Value~=nil and v1.Value~="" and v1.Value==v2.Value then return true end end
if ADAPT.IsGuerra then
local s1=LP.Character and LP.Character:FindFirstChildOfClass("Shirt") local s2=m:FindFirstChildOfClass("Shirt")
if s1 and s2 and s1.ShirtTemplate~="" and s1.ShirtTemplate==s2.ShirtTemplate then return true end
end
return false
end
if HasProtection(m) then return true end
if m:GetAttribute("Friendly")==true or m:GetAttribute("IsAlly")==true then return true end
if m.Name:lower():find("ally") or m.Name:lower():find("friendly") or m.Name:lower():find("teammate") then return true end
return false
end
local function CanDamage(m)
if not m then return false end
if IsAlly(m) then return false end
if HasProtection(m) then return false end
local hum=m:FindFirstChildOfClass("Humanoid")
if not hum or hum.Health<=0 then return false end
return true
end
local function IsAllyPlayer(plr)
if plr==LP then return true end
if plr.Character then return IsAlly(plr.Character) end
if LP.Neutral==true or plr.Neutral==true then return false end
if LP.Team~=nil and plr.Team~=nil and plr.Team==LP.Team then return true end
if LP.TeamColor and plr.TeamColor and LP.TeamColor.Color~=Color3.fromRGB(255,255,255) and LP.TeamColor.Color==plr.TeamColor.Color then return true end
return false
end
local function GetTipo(m)
if not m:IsA("Model") then return nil end
local h=m:FindFirstChildOfClass("Humanoid") local r=m:FindFirstChild("HumanoidRootPart") if not h or not r or h.Health<=0 then return nil end
if LP.Character and m:IsDescendantOf(LP.Character) then return nil end
if not CanDamage(m) then return nil end
local o=GetOwner(m) if o==LP then return nil end if o then return "JUGADOR" end return "NPC"
end
local function RayClear(fromPos,toPos,targetModel)
local dir=toPos-fromPos local dist=dir.Magnitude if dist<1 then return true end
local params=RaycastParams.new() params.FilterType=Enum.RaycastFilterType.Exclude params.IgnoreWater=true
pcall(function() params.RespectCanCollide=true end)
local filt={} if LP.Character then table.insert(filt,LP.Character) end
for _,plr in ipairs(Players:GetPlayers()) do if plr.Character and plr.Character~=targetModel then table.insert(filt,plr.Character) end end
table.insert(filt,targetModel)
params.FilterDescendantsInstances=filt
local res=WS:Raycast(fromPos,dir,params)
if not res then return true end
if res.Instance and (res.Instance.Transparency>=1 or res.Instance.CanCollide==false) then return true end
if ADAPT.IsGuerra and res.Instance then local n=res.Instance.Name:lower() if n:find("dirt") or n:find("deco") or n:find("grass") then return true end end
return res.Distance>=dist-2
end
local function HasLOS_Raw(fromPos,targetModel)
local head=targetModel:FindFirstChild("Head") local chest=targetModel:FindFirstChild("UpperTorso") or targetModel:FindFirstChild("Torso") local root=targetModel:FindFirstChild("HumanoidRootPart")
local hits=0 local total=0
if head then total=total+1 if RayClear(fromPos,head.Position,targetModel) then hits=hits+1 end end
if chest then total=total+1 if RayClear(fromPos,chest.Position,targetModel) then hits=hits+1 end end
if root then total=total+1 if RayClear(fromPos,root.Position,targetModel) then hits=hits+1 end end
if total==0 then return true end
return hits>=1
end
local function HasLOS_Stable(fromPos,targetModel)
local raw=HasLOS_Raw(fromPos,targetModel)
local key=targetModel
local st=LOSCache[key]
if not st then st={state=raw,pending=raw,count=1} LOSCache[key]=st return raw end
if raw==st.state then st.pending=raw st.count=0 return st.state end
if raw==st.pending then st.count=st.count+1 if st.count>=2 then st.state=raw st.count=0 end else st.pending=raw st.count=1 end
return st.state
end
local function GetESPColor(canShoot)
if cfg.Rainbow or cfg.ESPColorMode=="Rainbow" then S.RainbowHue=(S.RainbowHue+0.005)%1 return Color3.fromHSV(S.RainbowHue,1,1) end
if cfg.ESPColorMode~="Auto" then return cfg.ESPColor end
if canShoot then return Color3.fromRGB(0,255,100) else return Color3.fromRGB(255,30,60) end
end
local ESP_GUI={}
local function HideESP_GUI(d) if not d then return end end
local function GetAimPart(m)
return m:FindFirstChild(cfg.AimPart) or m:FindFirstChild("Head") or m:FindFirstChild("HumanoidRootPart") or m:FindFirstChild("UpperTorso") or m:FindFirstChild("Torso")
end
local function CreateESP(m,tipo)
if ESP_Data[m] then return end
local d={} d.m=m d.tipo=tipo d.root=m:FindFirstChild("HumanoidRootPart") d.h=m:FindFirstChildOfClass("Humanoid") d.lastPos=d.root.Position d.lastVel=Vector3.new(0,0,0)
d.Box=NewDraw("Square",{Thickness=1,Filled=false,Color=Color3.fromRGB(255,40,90),ZIndex=6})
d.BoxFill=NewDraw("Square",{Filled=true,Color=Color3.fromRGB(255,40,90),ZIndex=5}) if d.BoxFill then d.BoxFill.Transparency=0.12 end
d.Tracer=NewDraw("Line",{Thickness=1,Color=Color3.fromRGB(255,255,255),ZIndex=6})
d.TracerDot=NewDraw("Circle",{Radius=3,Filled=true,Color=Color3.fromRGB(255,255,255),ZIndex=6})
d.Name=NewDraw("Text",{Size=12,Center=true,Outline=true,Color=Color3.fromRGB(255,255,255),Font=2,ZIndex=6})
d.Dist=NewDraw("Text",{Size=11,Center=true,Outline=true,Color=Color3.fromRGB(255,255,0),Font=2,ZIndex=6})
d.Alt=NewDraw("Text",{Size=10,Center=true,Outline=true,Color=Color3.fromRGB(0,255,255),Font=2,ZIndex=6})
d.HPBG=NewDraw("Line",{Thickness=3,Color=Color3.fromRGB(0,0,0),ZIndex=6})
d.HP=NewDraw("Line",{Thickness=1,Color=Color3.fromRGB(0,255,100),ZIndex=6})
d.HPTxt=NewDraw("Text",{Size=10,Center=true,Outline=true,Color=Color3.fromRGB(0,255,100),Font=2,ZIndex=6})
d.HeadDot=NewDraw("Circle",{Radius=3,Filled=true,Color=Color3.fromRGB(255,40,90),ZIndex=6})
d.Skel={} local HUE={{"Head","UpperTorso"},{"UpperTorso","LowerTorso"},{"UpperTorso","LeftUpperArm"},{"LeftUpperArm","LeftLowerArm"},{"UpperTorso","RightUpperArm"},{"RightUpperArm","RightLowerArm"},{"LowerTorso","LeftUpperLeg"},{"LeftUpperLeg","LeftLowerLeg"},{"LowerTorso","RightUpperLeg"},{"RightUpperLeg","RightLowerLeg"},{"Head","Torso"},{"Torso","Left Arm"},{"Torso","Right Arm"},{"Torso","Left Leg"},{"Torso","Right Leg"}}
for i=1,#HUE do d.Skel[i]=NewDraw("Line",{Thickness=1,Color=Color3.fromRGB(255,255,255),ZIndex=6}) end
d.HUE=HUE d.Highlight=nil d.cn={}
local hum=d.h if hum then d.cn[#d.cn+1]=hum.Died:Connect(function() end) end
d.cn[#d.cn+1]=m.AncestryChanged:Connect(function(_,p) end)
ESP_Data[m]=d
end
local function HideOne(obj) if obj then pcall(function() obj.Visible=false end) end end
local function HideAllESP(d) if d.Highlight then d.Highlight.Enabled=false end HideOne(d.Box) HideOne(d.BoxFill) HideOne(d.Tracer) HideOne(d.TracerDot) HideOne(d.Name) HideOne(d.Dist) HideOne(d.Alt) HideOne(d.HPBG) HideOne(d.HP) HideOne(d.HPTxt) HideOne(d.HeadDot) if d.Skel then for _,ln in ipairs(d.Skel) do HideOne(ln) end end end
local function RemoveESP(m)
local d=ESP_Data[m] if not d then return end HideAllESP(d) pcall(function() if d.Highlight then d.Highlight:Destroy() end end)
for _,k in ipairs({"Box","BoxFill","Tracer","TracerDot","Name","Dist","Alt","HPBG","HP","HPTxt","HeadDot"}) do if d[k] then pcall(function() d[k]:Remove() end) end end
if d.Skel then for _,ln in ipairs(d.Skel) do if ln then pcall(function() ln:Remove() end) end end end
if d.cn then for _,c in ipairs(d.cn) do pcall(function() c:Disconnect() end) end end
ESP_Data[m]=nil LOSCache[m]=nil
end
local function IsModelAlive(m)
if not m or not m.Parent then return false end
if not m:IsDescendantOf(WS) then return false end
local h=m:FindFirstChildOfClass("Humanoid") if not h or h.Health<=0 then return false end
local r=m:FindFirstChild("HumanoidRootPart") if not r then return false end
local owner=GetOwner(m) if owner and not Players:FindFirstChild(owner.Name) then return false end
return true
end
local function EvalModel(m) local t=GetTipo(m) if t then CreateESP(m,t) elseif ESP_Data[m] then RemoveESP(m) end end
local function Scan() for _,d in ipairs(WS:GetDescendants()) do if d:IsA("Model") then EvalModel(d) end end for m,_ in pairs(ESP_Data) do if not IsModelAlive(m) or not CanDamage(m) then RemoveESP(m) end end end
CONNS[#CONNS+1]=WS.DescendantAdded:Connect(function(d) if d:IsA("Model") then task.defer(EvalModel,d) end end)
CONNS[#CONNS+1]=WS.DescendantRemoving:Connect(function(d) if ESP_Data[d] then RemoveESP(d) end end)
CONNS[#CONNS+1]=LP:GetPropertyChangedSignal("Team"):Connect(function() ClearLockForNewRound() task.defer(Scan) end)
CONNS[#CONNS+1]=LP:GetPropertyChangedSignal("TeamColor"):Connect(function() ClearLockForNewRound() task.defer(Scan) end)
CONNS[#CONNS+1]=LP:GetPropertyChangedSignal("Neutral"):Connect(function() ClearLockForNewRound() task.defer(Scan) end)
CONNS[#CONNS+1]=Players.PlayerAdded:Connect(function(plr) CONNS[#CONNS+1]=plr:GetPropertyChangedSignal("Team"):Connect(function() task.defer(Scan) end) end)
CONNS[#CONNS+1]=Players.PlayerRemoving:Connect(function(plr) if plr.Character and ESP_Data[plr.Character] then RemoveESP(plr.Character) end ClearLockForNewRound() end)
for _,plr in ipairs(Players:GetPlayers()) do if plr~=LP then CONNS[#CONNS+1]=plr:GetPropertyChangedSignal("Team"):Connect(function() task.defer(Scan) end) end end
Scan()
local SilentDot=NewDraw("Circle",{Radius=5,Filled=false,Color=Color3.fromRGB(255,30,60),ZIndex=7})
local SilentTxt=NewDraw("Text",{Size=11,Center=true,Outline=true,Color=Color3.fromRGB(255,30,60),Font=2,ZIndex=7})
local function GetChest(m) return m:FindFirstChild("UpperTorso") or m:FindFirstChild("Torso") or m:FindFirstChild("Chest") or m:FindFirstChild("HumanoidRootPart") end
local function PredictChest(m,camPos,dt)
local chest=GetChest(m) if not chest then return nil end
local hrp=m:FindFirstChild("HumanoidRootPart") local vel=Vector3.new(0,0,0) if hrp then vel=hrp.AssemblyLinearVelocity end
local dist=(chest.Position-camPos).Magnitude local travel=dist/math.max(cfg.BulletSpeed,1) local predicted=chest.Position+(vel*travel) return predicted,chest,dist,travel
end
local function PredictAimPos(model,part,camPos)
if not part then return nil end
local hrp=model:FindFirstChild("HumanoidRootPart") local vel=Vector3.new(0,0,0) if hrp then vel=hrp.AssemblyLinearVelocity end
vel=Vector3.new(vel.X,vel.Y*0.25,vel.Z)
local dist=(part.Position-camPos).Magnitude
local bulletSpeed=900
local travel=dist/bulletSpeed
local ping=0.06
local total=travel+ping
local predicted=part.Position+(vel*total)
if vel.Magnitude<2 then predicted=part.Position end
return predicted,dist,vel
end
local KillRemotes={} local PowerTools={} local PowerCacheDone=false local PowerCacheTime=0
local function IsPowerName(n)
n=n:lower()
return n:find("power") or n:find("ability") or n:find("skill") or n:find("damage") or n:find("hit") or n:find("shoot") or n:find("kill") or n:find("attack") or n:find("fire") or n:find("bullet") or n:find("sword") or n:find("rifle") or n:find("gun") or n:find("weapon") or n:find("melee") or n:find("punch") or n:find("fist") or n:find("capo") or n:find("batalla") or n:find("combat") or n:find("fight") or n:find("shovel") or n:find("dig") or n:find("spell") or n:find("magic") or n:find("ultimate") or n:find("super")
end
local function GetBackpackSafe()
local bp = LP:FindFirstChild("Backpack")
if bp then return bp end
local ok, res = pcall(function() return LP:WaitForChild("Backpack", 2) end)
if ok and res then return res end
return nil
end
local function CollectPowers()
if PowerCacheDone and tick()-PowerCacheTime<10 then return end
PowerCacheTime=tick()
task.spawn(function()
local function addRem(v) for _,e in ipairs(KillRemotes) do if e==v then return end end KillRemotes[#KillRemotes+1]=v end
local function addTool(t) for _,e in ipairs(PowerTools) do if e==t then return end end PowerTools[#PowerTools+1]=t end
pcall(function()
local bp = GetBackpackSafe()
if bp then for _,t in ipairs(bp:GetChildren()) do if t:IsA("Tool") then addTool(t) for _,v in ipairs(t:GetDescendants()) do if (v:IsA("RemoteEvent") or v:IsA("RemoteFunction")) and IsPowerName(v.Name) then addRem(v) end end end end end
if LP.Character then for _,t in ipairs(LP.Character:GetChildren()) do if t:IsA("Tool") then addTool(t) for _,v in ipairs(t:GetDescendants()) do if (v:IsA("RemoteEvent") or v:IsA("RemoteFunction")) and IsPowerName(v.Name) then addRem(v) end end end end end
end)
task.wait(0.1)
pcall(function()
local count=0
for _,v in ipairs(RSvc:GetDescendants()) do
count=count+1 if count>2000 then break end
if (v:IsA("RemoteEvent") or v:IsA("RemoteFunction")) and IsPowerName(v.Name) then addRem(v) end
if count%500==0 then task.wait(0.02) end
end
end)
PowerCacheDone=true
pcall(function() if PowerLbl then PowerLbl.Text="Poderes encontrados: "..#PowerTools.." Tools + "..#KillRemotes.." Remotos" end end)
end)
end
task.spawn(function() task.wait(1) CollectPowers() end)
CONNS[#CONNS+1]=LP.CharacterAdded:Connect(function() task.wait(1) PowerCacheDone=false CollectPowers() if cfg.GodMode then task.wait(0.5) ApplyGodMode() end end)
pcall(function()
local bp = GetBackpackSafe()
if bp then
CONNS[#CONNS+1]=bp.ChildAdded:Connect(function(t) task.wait(0.2) PowerCacheDone=false CollectPowers() end)
else
task.spawn(function()
local bp2 = LP:WaitForChild("Backpack", 5)
if bp2 then CONNS[#CONNS+1]=bp2.ChildAdded:Connect(function(t) task.wait(0.2) PowerCacheDone=false CollectPowers() end) end
end)
end
end)
local function TagCreator(m)
pcall(function()
local hum=m:FindFirstChildOfClass("Humanoid") if not hum then return end
local old=hum:FindFirstChild("creator") if old then old:Destroy() end
local tag=Instance.new("ObjectValue") tag.Name="creator" tag.Value=LP tag.Parent=hum
local tag2=Instance.new("ObjectValue") tag2.Name="Killer" tag2.Value=LP tag2.Parent=hum
end)
end
local function UsePowerOn(m)
if not m then return end
local hum=m:FindFirstChildOfClass("Humanoid") if not hum then return end
local hrp=m:FindFirstChild("HumanoidRootPart") local head=m:FindFirstChild("Head") local chest=GetChest(m)
local targetPart=head or chest or hrp
TagCreator(m)
pcall(function()
local char=LP.Character if char then
for _,tool in ipairs(char:GetChildren()) do if tool:IsA("Tool") then pcall(function() tool:Activate() end) end end
end
end)
if #KillRemotes>0 then
S.PowerIndex=S.PowerIndex+1 if S.PowerIndex>#KillRemotes then S.PowerIndex=1 end
local rem=KillRemotes[S.PowerIndex]
pcall(function()
if rem:IsA("RemoteEvent") then
rem:FireServer(m, cfg.MeleeDamage, targetPart)
rem:FireServer(targetPart, cfg.MeleeDamage)
rem:FireServer(hum, cfg.MeleeDamage)
elseif rem:IsA("RemoteFunction") then
rem:InvokeServer(m, cfg.MeleeDamage)
end
end)
end
pcall(function()
if firetouchinterest and LP.Character then
local fist=LP.Character:FindFirstChild("Right Arm") or LP.Character:FindFirstChild("RightArm") or LP.Character:FindFirstChild("HumanoidRootPart")
if fist and targetPart then
pcall(function() firetouchinterest(fist, targetPart, 0) end)
pcall(function() firetouchinterest(fist, targetPart, 1) end)
end
end
end)
pcall(function() hum:TakeDamage(cfg.MeleeDamage) end)
pcall(function() hum.Health=0 end)
end
local function TryMeleeKill(m)
if not m or not CanDamage(m) then return end
UsePowerOn(m)
task.delay(0.05,function() TagCreator(m) end)
end
local function TryInstaKill(m)
if not m or not CanDamage(m) then return end
UsePowerOn(m)
task.delay(0.05,function() TagCreator(m) end)
end
local function GetClosestInFOV(cam,center,radius,needLOS)
if AimLock and AimLock.Model and AimLock.Model.Parent then
local lm=AimLock.Model local hum=lm:FindFirstChildOfClass("Humanoid")
if hum and hum.Health>0 and IsModelAlive(lm) and CanDamage(lm) then
local part=GetAimPart(lm)
if part then
if needLOS and not HasLOS_Raw(cam.CFrame.Position,lm) then AimLock=nil AimLockLostTime=0 return nil end
local pred=PredictAimPos(lm,part,cam.CFrame.Position)
local sp=cam:WorldToViewportPoint(pred or part.Position)
return {Model=lm,Part=part,Screen=Vector2.new(sp.X,sp.Y),Dist=(part.Position-cam.CFrame.Position).Magnitude,Locked=true,Predicted=pred}
end
else AimLock=nil end
end
local isMax = cfg.FOV_R>=450
local best=nil local bestScore=math.huge
for m,d in pairs(ESP_Data) do
if not IsModelAlive(m) then continue end
if not CanDamage(m) then continue end
local part=GetAimPart(m) local hum=d.h
if part and hum and hum.Health>0 then
if needLOS then if not HasLOS_Raw(cam.CFrame.Position,m) then continue end end
if isMax then
local dist3D=(part.Position-cam.CFrame.Position).Magnitude
if dist3D<bestScore then bestScore=dist3D best={Model=m,Part=part,Screen=Vector2.new(center.X,center.Y),Dist=dist3D,Behind=true} end
else
local pred=PredictAimPos(m,part,cam.CFrame.Position)
local sp=cam:WorldToViewportPoint(pred or part.Position)
if sp.Z>0 then local sd=(Vector2.new(sp.X,sp.Y)-center).Magnitude if sd<bestScore and sd<radius then bestScore=sd best={Model=m,Part=part,Screen=Vector2.new(sp.X,sp.Y),Dist=(part.Position-cam.CFrame.Position).Magnitude,Predicted=pred} end end
end
end
end
if best then AimLock=best AimLockTime=tick() AimLockLostTime=0 end
return best
end
local function GetSilentTarget(cam,center,needLOS)
if SilentLock and SilentLock.Model and SilentLock.Model.Parent then
local lm=SilentLock.Model local hum=lm:FindFirstChildOfClass("Humanoid")
if hum and hum.Health>0 and IsModelAlive(lm) and CanDamage(lm) then
if not needLOS or HasLOS_Raw(cam.CFrame.Position,lm) then
SilentLockLostTime=0
local predicted=PredictChest(lm,cam.CFrame.Position,0.016)
if predicted then local sp=cam:WorldToViewportPoint(predicted) return {Model=lm,Chest=GetChest(lm),Predicted=predicted,Screen=Vector2.new(sp.X,sp.Y),Locked=true} end
else SilentLock=nil SilentLockLostTime=0 return nil end
else SilentLock=nil end
end
local best=nil local bestDist=cfg.SilentFOV
for m,d in pairs(ESP_Data) do
if not IsModelAlive(m) then continue end
if not CanDamage(m) then continue end
local chest=GetChest(m) local hum=d.h
if chest and hum and hum.Health>0 then
local predicted=PredictChest(m,cam.CFrame.Position,0.016)
if predicted then local sp=cam:WorldToViewportPoint(predicted) if sp.Z>0 then local sd=(Vector2.new(sp.X,sp.Y)-center).Magnitude if sd<bestDist then if needLOS then if not HasLOS_Raw(cam.CFrame.Position,m) then continue end end bestDist=sd best={Model=m,Chest=chest,Predicted=predicted,Screen=Vector2.new(sp.X,sp.Y)} end end end
end
end
if best then SilentLock=best SilentLockLostTime=0 end
return best
end
local ESPLoop=RS.RenderStepped:Connect(function(dt)
if not getgenv().WC_Loaded then return end
if cfg.GodMode then
local char,hrp,hum=GetChar()
if char and hrp and hum then
if hrp.Position.Y>-400 and hum:GetState()~=Enum.HumanoidStateType.Dead then S.LastGodPos=hrp.Position end
pcall(function()
hum.BreakJointsOnDeath=false
hum.PlatformStand=false
hum.AutoRotate=true
hum:SetStateEnabled(Enum.HumanoidStateType.Dead,false)
if cfg.GodAntiRagdoll then hum:SetStateEnabled(Enum.HumanoidStateType.Ragdoll,false) hum:SetStateEnabled(Enum.HumanoidStateType.FallingDown,false) hum:SetStateEnabled(Enum.HumanoidStateType.Physics,false) end
end)
if cfg.GodAntiBullet and hum.Health<hum.MaxHealth then
pcall(function() hum.Health=hum.MaxHealth end)
elseif cfg.GodKeep1 and hum.Health<=1 then
pcall(function() hum.Health=hum.MaxHealth end)
end
if cfg.GodAntiRagdoll then
local st=hum:GetState()
if st==Enum.HumanoidStateType.Dead or st==Enum.HumanoidStateType.Ragdoll or st==Enum.HumanoidStateType.FallingDown or st==Enum.HumanoidStateType.Physics or st==Enum.HumanoidStateType.Seated then
ReviveInstant()
end
local up=hrp.CFrame.UpVector
if up.Y<0.5 then
S.GodStuckTime=S.GodStuckTime+dt
if S.GodStuckTime>0.3 then S.GodStuckTime=0 ReviveInstant() end
else S.GodStuckTime=0 end
end
if cfg.GodAntiVoid and hrp.Position.Y<-400 then pcall(function() hrp.CFrame=CFrame.new(S.LastGodPos+Vector3.new(0,5,0)) hrp.AssemblyLinearVelocity=Vector3.new(0,0,0) hum.Health=hum.MaxHealth end) end
if S.GodFF and S.GodFF.Parent~=char then ApplyGodMode() end
if not S.GodFF then ApplyGodMode() end
end
end
local cam=WS.CurrentCamera if not cam then return end
local vp=cam.ViewportSize local center=Vector2.new(vp.X/2,vp.Y/2)
if GuiFOV then GuiFOV.Visible=cfg.FOV_On if cfg.FOV_On then GuiFOV.Size=UDim2.new(0,cfg.FOV_R*2,0,cfg.FOV_R*2) GuiFOV.Position=UDim2.new(0.5,-cfg.FOV_R,0.5,-cfg.FOV_R) GuiFOVS.Color=cfg.Aimbot and Color3.fromRGB(255,30,60) or Color3.fromRGB(255,255,255) end end
if GuiSilentFOV then GuiSilentFOV.Visible=cfg.Silent if cfg.Silent then GuiSilentFOV.Size=UDim2.new(0,cfg.SilentFOV*2,0,cfg.SilentFOV*2) GuiSilentFOV.Position=UDim2.new(0.5,-cfg.SilentFOV,0.5,-cfg.SilentFOV) end end
local aimTarget=nil
if cfg.Aimbot then
local needLOS=cfg.AimLOS and not cfg.AimWall
aimTarget=GetClosestInFOV(cam,center,cfg.FOV_R,needLOS)
end
CurrentAim=aimTarget
if aimTarget then AimLock=aimTarget AimLockTime=tick() end
if cfg.Aimbot and aimTarget and aimTarget.Part and aimTarget.Part.Parent then pcall(function() local pred=aimTarget.Predicted or PredictAimPos(aimTarget.Model,aimTarget.Part,cam.CFrame.Position) Mouse.Hit=CFrame.new(pred or aimTarget.Part.Position) Mouse.Target=aimTarget.Part end) end
local silentTarget=nil
if cfg.Silent then
local needLOS=cfg.SilentLOS and not cfg.SilentWall
silentTarget=GetSilentTarget(cam,center,needLOS) S.SilentTarget=silentTarget CurrentSilent=silentTarget
if silentTarget then SilentLock=silentTarget end
else S.SilentTarget=nil CurrentSilent=nil SilentLock=nil end
if SilentDot and SilentTxt then
if silentTarget then
local predicted,chest,dist=PredictChest(silentTarget.Model,cam.CFrame.Position,dt)
if predicted then
local sp=cam:WorldToViewportPoint(predicted)
SilentDot.Visible=cfg.Silent SilentDot.Position=Vector2.new(sp.X,sp.Y) SilentDot.Radius=6 SilentTxt.Visible=false
pcall(function() Mouse.Hit=CFrame.new(predicted) Mouse.Target=chest end)
else SilentDot.Visible=false SilentTxt.Visible=false end
else SilentDot.Visible=false SilentTxt.Visible=false end
end
if cfg.InstaKill and tick()-S.LastKill>=cfg.InstaKillDelay then
local list={} for m,d in pairs(ESP_Data) do if IsModelAlive(m) and CanDamage(m) then list[#list+1]=m end end
if #list>0 then
S.KillIndex=S.KillIndex+1 if S.KillIndex>#list then S.KillIndex=1 end
local target=list[S.KillIndex]
if target then TryInstaKill(target) S.LastKill=tick() end
end
end
local myHRP=LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") local myY=0 if myHRP then myY=myHRP.Position.Y end
local arr={}
for m,d in pairs(ESP_Data) do
if not IsModelAlive(m) then RemoveESP(m) continue end
if not CanDamage(m) then RemoveESP(m) continue end
local r=d.root local h=d.h
if not r or not r.Parent or not h or h.Health<=0 then RemoveESP(m) else local delta=r.Position-cam.CFrame.Position local dist3D=delta.Magnitude local flatDist=Vector3.new(delta.X,0,delta.Z).Magnitude local alt=r.Position.Y-myY arr[#arr+1]={m=m,d=d,dist=dist3D,flat=flatDist,alt=alt} end
end
table.sort(arr,function(a,b) return a.dist<b.dist end)
local highlightCount=0
for _,e in ipairs(arr) do
local m=e.m local d=e.d local r=d.root local h=d.h local head=m:FindFirstChild("Head") or r
local topV=cam:WorldToViewportPoint(head.Position+Vector3.new(0,0.7,0)) local botV=cam:WorldToViewportPoint(r.Position-Vector3.new(0,3,0)) local midV=cam:WorldToViewportPoint(r.Position)
local onScreen=midV.Z>0
local canShoot=false if onScreen then canShoot=HasLOS_Raw(cam.CFrame.Position,m) end
local boxCol=GetESPColor(canShoot)
local isSilentTarget=false if silentTarget and silentTarget.Model==m then isSilentTarget=true end
local chamsOn=cfg.ESP_On and cfg.Chams and onScreen and highlightCount<8
if chamsOn then highlightCount=highlightCount+1 if not d.Highlight then d.Highlight=Instance.new("Highlight") d.Highlight.Name="WC_CHAMS" d.Highlight.DepthMode=Enum.HighlightDepthMode.AlwaysOnTop d.Highlight.FillTransparency=0.6 d.Highlight.OutlineTransparency=0.2 d.Highlight.OutlineColor=Color3.fromRGB(255,255,255) end if isSilentTarget then d.Highlight.FillColor=Color3.fromRGB(255,30,60) else d.Highlight.FillColor=boxCol end d.Highlight.Enabled=true d.Highlight.Parent=m d.Highlight.Adornee=m else if d.Highlight then d.Highlight.Enabled=false end end
if not cfg.ESP_On or not onScreen then HideAllESP(d) else
local hh=math.clamp(math.abs(topV.Y-botV.Y),18,400) local ww=hh*0.58 local x=midV.X-ww/2 local y=topV.Y local botY=y+hh
local owner=GetOwner(m) local displayName=m.Name if owner then displayName=owner.Name end
local altTxt=" ▬0m" if e.alt>2 then altTxt=" ▲+"..math.floor(e.alt).."m" elseif e.alt<-2 then altTxt=" ▼"..math.floor(e.alt).."m" end
if d.Box then d.Box.Visible=cfg.Box if cfg.Box then if isSilentTarget then d.Box.Color=Color3.fromRGB(255,30,60) else d.Box.Color=boxCol end d.Box.Size=Vector2.new(ww,hh) d.Box.Position=Vector2.new(x,y) end end
if d.BoxFill then d.BoxFill.Visible=cfg.BoxFill if cfg.BoxFill then d.BoxFill.Color=boxCol d.BoxFill.Size=Vector2.new(ww,hh) d.BoxFill.Position=Vector2.new(x,y) end end
if d.Tracer then d.Tracer.Visible=cfg.Tracers if cfg.Tracers then if isSilentTarget then d.Tracer.Color=Color3.fromRGB(255,30,60) else d.Tracer.Color=boxCol end d.Tracer.Transparency=1 d.Tracer.From=Vector2.new(vp.X/2,0) d.Tracer.To=Vector2.new(midV.X,y) end end
if d.TracerDot then d.TracerDot.Visible=false end
if d.Name then d.Name.Visible=cfg.Name if cfg.Name then if canShoot then d.Name.Text=displayName.." • AFUERA" else d.Name.Text=displayName.." • TAPADO" end if canShoot then d.Name.Color=Color3.fromRGB(0,255,100) else d.Name.Color=Color3.fromRGB(255,255,255) end d.Name.Position=Vector2.new(midV.X,y-16) end end
if d.Dist then d.Dist.Visible=cfg.Dist if cfg.Dist then d.Dist.Text=math.floor(e.dist).."m" d.Dist.Color=Color3.fromRGB(255,255,0) d.Dist.Position=Vector2.new(midV.X,botY+6) end end
if d.Alt then d.Alt.Visible=cfg.Alt if cfg.Alt then d.Alt.Text="ALT"..altTxt d.Alt.Color=Color3.fromRGB(0,255,255) d.Alt.Position=Vector2.new(midV.X,botY+18) end end
if d.HPBG then d.HPBG.Visible=cfg.Health if cfg.Health then d.HPBG.From=Vector2.new(x-8,botY) d.HPBG.To=Vector2.new(x-8,y) end end
if d.HP then local hpPct=math.clamp(h.Health/h.MaxHealth,0,1) local hpCol=Color3.fromRGB(0,255,100) if hpPct<=0.5 and hpPct>0.25 then hpCol=Color3.fromRGB(255,200,0) elseif hpPct<=0.25 then hpCol=Color3.fromRGB(255,40,40) end d.HP.Visible=cfg.Health if cfg.Health then d.HP.Color=hpCol d.HP.From=Vector2.new(x-8,botY) d.HP.To=Vector2.new(x-8,botY-(botY-y)*hpPct) end if d.HPTxt then d.HPTxt.Visible=cfg.HealthTxt if cfg.HealthTxt then d.HPTxt.Text=math.floor(h.Health).." HP" d.HPTxt.Color=hpCol d.HPTxt.Position=Vector2.new(x-8,botY+10) end end end
if d.HeadDot then d.HeadDot.Visible=cfg.HeadDot if cfg.HeadDot then local headV=cam:WorldToViewportPoint(head.Position) d.HeadDot.Position=Vector2.new(headV.X,headV.Y) d.HeadDot.Color=boxCol end end
if d.Skel then for i,pr in ipairs(d.HUE) do local ln=d.Skel[i] if ln then if cfg.Skeleton then local a=m:FindFirstChild(pr[1]) local b=m:FindFirstChild(pr[2]) if a and b and a:IsA("BasePart") and b:IsA("BasePart") then local av=cam:WorldToViewportPoint(a.Position) local bv=cam:WorldToViewportPoint(b.Position) if av.Z>0 and bv.Z>0 then ln.Visible=true ln.From=Vector2.new(av.X,av.Y) ln.To=Vector2.new(bv.X,bv.Y) ln.Color=boxCol else ln.Visible=false end else ln.Visible=false end else ln.Visible=false end end end end
end
end
end)
CONNS[#CONNS+1]=ESPLoop
pcall(function() RS:UnbindFromRenderStep("WC_Aimbot") end)
pcall(function() RS:UnbindFromRenderStep("WC_Silent") end)
RS:BindToRenderStep("WC_Aimbot",Enum.RenderPriority.Camera.Value+1,function()
if not getgenv().WC_Loaded then return end
if not cfg.Aimbot and not cfg.Silent then return end
if cfg.InstaKill then return end
local cam=WS.CurrentCamera if not cam then return end
local target=nil local isSilent=false
if cfg.Aimbot and CurrentAim and CurrentAim.Part and CurrentAim.Part.Parent and IsModelAlive(CurrentAim.Model) and CanDamage(CurrentAim.Model) then target=CurrentAim
elseif cfg.Silent and CurrentSilent and CurrentSilent.Model and CurrentSilent.Model.Parent and IsModelAlive(CurrentSilent.Model) and CanDamage(CurrentSilent.Model) then target=CurrentSilent isSilent=true end
if not target then return end
local aimPos=nil
if isSilent then aimPos=PredictChest(target.Model,cam.CFrame.Position,0.016)
else aimPos=PredictAimPos(target.Model,target.Part,cam.CFrame.Position) or target.Part.Position end
if not aimPos then return end
if (cfg.AimLOS or cfg.SilentLOS) and not HasLOS_Raw(cam.CFrame.Position,target.Model) then AimLock=nil SilentLock=nil CurrentAim=nil CurrentSilent=nil return end
pcall(function()
local cur=cam.CFrame local want=CFrame.lookAt(cur.Position,aimPos)
local alpha=0.99
if cfg.FOV_R>=450 then alpha=0.995 end
cam.CFrame=cur:Lerp(want,alpha)
if isSilent then local chest=GetChest(target.Model) pcall(function() Mouse.Hit=CFrame.new(aimPos) if chest then Mouse.Target=chest end end)
else pcall(function() Mouse.Hit=CFrame.new(aimPos) Mouse.Target=target.Part end) end
end)
end)
local Loop=RS.Heartbeat:Connect(function(dt)
if not getgenv().WC_Loaded then return end
if not cfg.Flying then return end
local char,hrp,hum=GetChar() if not char then return end
local camCF=Camera.CFrame local camLook=camCF.LookVector local camRight=camCF.RightVector
local dir=Vector3.new(0,0,0) local hasInput=false local joyMag=hum.MoveDirection.Magnitude
if joyMag>0.08 then dir=hum.MoveDirection hasInput=true local flatCam=Vector3.new(camLook.X,0,camLook.Z) if flatCam.Magnitude>0.01 then flatCam=flatCam.Unit else flatCam=Vector3.new(0,0,-1) end local fwd=dir:Dot(flatCam) local pitch=camLook.Y if math.abs(pitch)>0.05 and math.abs(fwd)>0.05 then dir=Vector3.new(dir.X,pitch*fwd*1.2,dir.Z) if dir.Magnitude>0.01 then dir=dir.Unit*math.max(joyMag,0.3) end end end
if S.Keys[Enum.KeyCode.W] then dir=dir+camLook hasInput=true end
if S.Keys[Enum.KeyCode.S] then dir=dir-camLook hasInput=true end
if S.Keys[Enum.KeyCode.A] then dir=dir-camRight hasInput=true end
if S.Keys[Enum.KeyCode.D] then dir=dir+camRight hasInput=true end
if S.Keys[Enum.KeyCode.Space] then dir=dir+Vector3.new(0,1,0) hasInput=true end
if S.Keys[Enum.KeyCode.LeftShift] then dir=dir-Vector3.new(0,1,0) hasInput=true end
local move=Vector3.new(0,0,0)
if hasInput and dir.Magnitude>0.01 then local power=cfg.Speed if joyMag>0.08 and joyMag<1 then power=cfg.Speed*math.clamp(joyMag,0.25,1) end move=dir.Unit*power*math.min(dt,0.05) else move=Vector3.new(0,0,0) end
S.Velocity=S.Velocity:Lerp(move,0.25) local step=S.Velocity
if step.Magnitude>0.01 then pcall(function() hrp.CFrame=hrp.CFrame+step end) end
hrp.AssemblyLinearVelocity=Vector3.new(0,0,0)
if hrp.Position.Y<-500 then hrp.CFrame=CFrame.new(S.LastPos+Vector3.new(0,10,0)) S.Velocity=Vector3.new(0,0,0) end
S.LastPos=hrp.Position
end)
CONNS[#CONNS+1]=Loop
getgenv().WC_Cleanup=function()
getgenv().WC_Loaded=false cfg.Flying=false cfg.GodMode=false RemoveMovers() RemoveGodMode()
pcall(function() RS:UnbindFromRenderStep("WC_Aimbot") end)
pcall(function() RS:UnbindFromRenderStep("WC_Silent") end)
for _,c in ipairs(CONNS) do pcall(function() c:Disconnect() end) end
if S.NoclipConn then pcall(function() S.NoclipConn:Disconnect() end) end
for m,_ in pairs(ESP_Data) do RemoveESP(m) end
for _,d in ipairs(DR) do pcall(function() d:Remove() end) end
local char=GetChar() if char then local _,_,hum=GetChar() if hum then hum.PlatformStand=false end end
pcall(function() Gui:Destroy() end)
pcall(function() EspGui:Destroy() end)
end
CONNS[#CONNS+1]=LP.CharacterAdded:Connect(function() task.wait(1) ClearLockForNewRound() cfg.Flying=false S.Velocity=Vector3.new(0,0,0) RemoveMovers() UpdateFlyUI() Scan() end)
task.spawn(function() while getgenv().WC_Loaded do task.wait(2) if not getgenv().WC_Loaded then break end pcall(function() if not Gui.Parent then Gui.Parent=GetHui() end Scan() end) end end)
SwitchTab("SILENT") RefreshESP() RefreshAim() RefreshSilent() RefreshKill() RefreshGod() UpdateFlyUI()