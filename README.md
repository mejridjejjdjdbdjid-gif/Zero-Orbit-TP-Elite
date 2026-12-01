-- ORBIT TP | Made by zeroNHK0
-- ===== UTIL =====
local Pl=game:GetService("Players")
local RS=game:GetService("RunService")
local UIS=game:GetService("UserInputService")
local HS=game:GetService("HttpService")
local LP=Pl.LocalPlayer
if _G.__OG then pcall(_G.__OG) end
local cons={}
local function keep(c) cons[#cons+1]=c return c end
local function mk(cls,par,props)
	local o=Instance.new(cls)
	for k,v in pairs(props) do o[k]=v end
	o.Parent=par
	return o
end
local function isPress(i) return i.UserInputType==Enum.UserInputType.Touch or i.UserInputType==Enum.UserInputType.MouseButton1 end
-- coarser steps at high speed keep the slider usable on a small touch screen
local function snap(v) local s=v<50 and 1 or v<200 and 5 or v<1000 and 10 or 100 return math.floor(v/s+0.5)*s end
local UI,Targets,Orbit={rows={}},{},{running=false}

-- ===== CONFIG =====
local Cfg={
	FILE="orbit_tp_settings.json",
	R_MIN=8,R_MAX=40,SPD_MIN=10,SPD_MAX=10000,H_MIN=-10,H_MAX=30,FALL_MIN=20,FALL_MAX=300,CLN_MAX=6,
	SPD_FACTOR=0.25,DT_MAX=0.1,LOST_TIMEOUT=1,JUMP_STUDS=250,PHI=0.6180339887,
	SPIRAL_BASE=2,SPIRAL_AMP=3.5,SPIRAL_FREQ=1.5,WAVE_BASE=1.3,WAVE_AMP=0.3,FIG8_Z=0.6,
	W=210,PH=360,HEAD=26,
	MODES={"CIRCLE","SPIRAL","WAVE","POINTS","FIG-8"},
}
local C={
	acc=Color3.fromRGB(0,230,255),ok=Color3.fromRGB(0,230,160),warn=Color3.fromRGB(255,170,80),
	bad=Color3.fromRGB(255,120,120),dim=Color3.fromRGB(170,170,190),btn=Color3.fromRGB(40,40,64),
	sel=Color3.fromRGB(0,120,160),go=Color3.fromRGB(0,110,70),stop=Color3.fromRGB(170,40,40),
	bg=Color3.fromRGB(14,14,22),field=Color3.fromRGB(24,24,36),white=Color3.new(1,1,1),
}
local S={spd=40,R=10,H=2,fall=50,mode=1,view=true,cln=1,rev=false}
local function btn(par,txt,cb,col,order)
	local b=mk("TextButton",par,{Text=txt,BackgroundColor3=col or C.btn,TextColor3=C.white,Font=Enum.Font.GothamBold,TextSize=11,BorderSizePixel=0,LayoutOrder=order or 0})
	mk("UICorner",b,{CornerRadius=UDim.new(0,6)})
	b.Activated:Connect(cb)
	return b
end

-- ===== STORAGE =====
local function save()
	if not writefile then return end
	pcall(function() writefile(Cfg.FILE,HS:JSONEncode(S)) end)
end
do
	local ok,d=false,nil
	if readfile and isfile then
		ok,d=pcall(function() if isfile(Cfg.FILE) then return HS:JSONDecode(readfile(Cfg.FILE)) end end)
	end
	if ok and type(d)=="table" then
		-- clamp every loaded value: a hand-edited or old file must never break the script
		local function num(k,lo,hi,int)
			local v=d[k]
			if type(v)=="number" then S[k]=math.clamp(int and math.floor(v) or v,lo,hi) end
		end
		num("spd",Cfg.SPD_MIN,Cfg.SPD_MAX) num("R",Cfg.R_MIN,Cfg.R_MAX) num("H",Cfg.H_MIN,Cfg.H_MAX)
		num("fall",Cfg.FALL_MIN,Cfg.FALL_MAX) num("cln",1,Cfg.CLN_MAX,true)
		if type(d.mode)=="number" and Cfg.MODES[d.mode] then S.mode=d.mode end
		if type(d.view)=="boolean" then S.view=d.view end
		if type(d.rev)=="boolean" then S.rev=d.rev end
	end
end

-- ===== TARGETS =====
Targets.current=nil
function Targets.players(skip)
	local t={}
	for _,p in ipairs(Pl:GetPlayers()) do if p~=LP and p~=skip then t[#t+1]=p end end
	table.sort(t,function(a,b) return a.Name:lower()<b.Name:lower() end)
	return t
end
function Targets.pick(p)
	Targets.current=p
	Orbit.resetGuards()
	UI.markTarget(p)
end
function Targets.cycle(d)
	local t=Targets.players()
	if #t==0 then return end
	local idx=0
	for i,p in ipairs(t) do if p==Targets.current then idx=i break end end
	local n
	if idx==0 then n=d>0 and 1 or #t else n=(idx-1+d)%#t+1 end
	Targets.pick(t[n])
end
function Targets.remove(p)
	if p~=Targets.current then return end
	Targets.current=nil
	if Orbit.running then Orbit.stop(true,"Target left",C.warn) else UI.say("Target left",C.warn) end
end

-- ===== ORBIT =====
local V3new,ZERO=Vector3.new,Vector3.zero
local sin,cos,floor=math.sin,math.cos,math.floor
local TAU,QUARTER,JUMP2=math.pi*2,math.pi/2,Cfg.JUMP_STUDS^2
local look=CFrame.lookAt or function(p,t) return CFrame.new(p,t) end
local ang,tm,cloneN,home,lostSince,hasLast,lx,ly,lz=0,0,0,nil,nil,false,0,0,0
local myChar,myHum,myRoot,tChar,tHum,tRoot
-- weak keys: parts destroyed mid-orbit are collected without manual cleanup
local parts=setmetatable({},{__mode="k"})
local partConn
-- character parts are cached; lookups only repeat after a respawn or reparent
local function resolveSelf()
	local ch=LP.Character
	if ch~=myChar then
		myChar=ch
		myHum=ch and ch:FindFirstChildOfClass("Humanoid")
		myRoot=ch and ch:FindFirstChild("HumanoidRootPart")
	end
	if ch and (not myRoot or not myRoot.Parent) then myRoot=ch:FindFirstChild("HumanoidRootPart") end
	if ch and (not myHum or not myHum.Parent) then myHum=ch:FindFirstChildOfClass("Humanoid") end
	return myRoot,myHum
end
local function resolveTarget()
	local p=Targets.current
	local ch=p and p.Character
	if ch~=tChar then
		tChar=ch
		tHum=ch and ch:FindFirstChildOfClass("Humanoid")
		tRoot=ch and ch:FindFirstChild("HumanoidRootPart")
	end
	if ch and (not tRoot or not tRoot.Parent) then tRoot=ch:FindFirstChild("HumanoidRootPart") end
	if ch and (not tHum or not tHum.Parent) then tHum=ch:FindFirstChildOfClass("Humanoid") end
	return tRoot,tHum
end
local function grabParts(ch)
	table.clear(parts)
	for _,p in ipairs(ch:GetDescendants()) do
		if p:IsA("BasePart") then parts[p]=p.CanCollide p.CanCollide=false end
	end
	partConn=ch.DescendantAdded:Connect(function(d)
		if d:IsA("BasePart") and parts[d]==nil then parts[d]=d.CanCollide d.CanCollide=false end
	end)
end
local function releaseParts()
	if partConn then partConn:Disconnect() partConn=nil end
	for p,v in pairs(parts) do p.CanCollide=v end
	table.clear(parts)
end
function Orbit.resetGuards() lostSince=nil hasLast=false end
function Orbit.start()
	local t=Targets.current
	if not t then return UI.say("Select a target first",C.bad) end
	local root,hum=resolveSelf()
	if not root or not hum or hum.Health<=0 then return end
	home=root.CFrame
	Orbit.resetGuards()
	grabParts(myChar)
	Orbit.running=true
	UI.onRunState(true)
	UI.say("Orbiting "..t.DisplayName,C.ok)
end
function Orbit.stop(goHome,msg,col)
	if not Orbit.running then return end
	Orbit.running=false
	releaseParts()
	Orbit.resetGuards()
	UI.onRunState(false)
	local root,hum=resolveSelf()
	if hum and hum.Health>0 then
		local cam=workspace.CurrentCamera
		if cam then cam.CameraSubject=hum end
		if goHome and root and home then
			root.CFrame=home
			root.AssemblyLinearVelocity=ZERO
		end
	end
	home=nil
	if msg then UI.say(msg,col) else UI.idle() end
end
-- emergency stop: if stop() itself errors, force the idle state by hand
function Orbit.panic()
	local ok=pcall(Orbit.stop,true,"PANIC: returned home",C.warn)
	if ok and not Orbit.running then return end
	Orbit.running=false
	pcall(releaseParts)
	local root,hum=resolveSelf()
	local cam=workspace.CurrentCamera
	if hum and cam then cam.CameraSubject=hum end
	if root and home then pcall(function() root.CFrame=home end) end
	home=nil
	pcall(UI.onRunState,false)
end
-- adv=true only once per frame (RenderStepped): the angle advances once, but the
-- position is written on every event so more distinct clone slots reach the server
function Orbit.step(dt,adv)
	local root,hum=resolveSelf()
	if not root or not hum or hum.Health<=0 then return Orbit.stop(false,"Stopped (you died)",C.warn) end
	local tr,th=resolveTarget()
	if th and th.Health<=0 then return Orbit.stop(true,"Target died",C.warn) end
	if not tr then
		-- server time keeps the timeout honest even when local frames hitch
		local now=workspace:GetServerTimeNow()
		lostSince=lostSince or now
		if now-lostSince>=Cfg.LOST_TIMEOUT then return Orbit.stop(true,"Target lost",C.warn) end
		return
	end
	lostSince=nil
	-- re-applied every frame: the Humanoid turns CanCollide back on by itself
	for p in pairs(parts) do if p.CanCollide then p.CanCollide=false end end
	local cam=workspace.CurrentCamera
	if S.view and th and cam and cam.CameraSubject~=th then cam.CameraSubject=th end
	if adv then
		-- cap dt so a lag spike cannot make the angle jump across the circle
		if dt>Cfg.DT_MAX then dt=Cfg.DT_MAX end
		ang=(ang+(S.rev and -1 or 1)*S.spd*Cfg.SPD_FACTOR*dt)%TAU
		tm+=dt
	end
	local tp=tr.Position
	local tx,ty,tz=tp.X,tp.Y,tp.Z
	-- a huge one-frame move means respawn/teleport: following it would fling us across the map
	if hasLast then
		local dx,dy,dz=tx-lx,ty-ly,tz-lz
		if dx*dx+dy*dy+dz*dz>JUMP2 then return Orbit.stop(true,"Guard: target jumped",C.warn) end
	end
	lx,ly,lz,hasLast=tx,ty,tz,true
	local mode,a,rr,y=S.mode,ang,S.R,S.H
	if mode==2 then
		y=S.H+Cfg.SPIRAL_BASE+sin(tm*Cfg.SPIRAL_FREQ)*Cfg.SPIRAL_AMP
	elseif mode==3 then
		rr=rr*(Cfg.WAVE_BASE+Cfg.WAVE_AMP*sin(2*ang))
	elseif mode==4 then
		a=floor(ang/QUARTER)*QUARTER
	end
	-- clones: golden-ratio sequence spreads slots evenly so it cannot alias with the server sample rate
	if S.cln>1 then
		cloneN+=1
		a+=floor(((cloneN*Cfg.PHI)%1)*S.cln)*(TAU/S.cln)
	end
	local ox,oz
	if mode==5 then
		ox,oz=S.R*cos(a),S.R*Cfg.FIG8_Z*sin(2*a)
	else
		ox,oz=cos(a)*rr,sin(a)*rr
	end
	local py=ty+y
	-- stop before the void kills us: respawning loses the tower progress
	if py<workspace.FallenPartsDestroyHeight+S.fall then return Orbit.stop(true,"Guard: void risk",C.warn) end
	root.CFrame=look(V3new(tx+ox,py,tz+oz),V3new(tx,py,tz))
	-- zero velocity so leftover momentum cannot trip server speed checks
	root.AssemblyLinearVelocity=ZERO
	root.AssemblyAngularVelocity=ZERO
end

-- ===== UI =====
local gui,panel,body,head,search,list,status,startB,panicB,empty
local btns={}
function UI.say(t,c) if status then status.Text=t status.TextColor3=c or C.dim end end
function UI.idle() local t=Targets.current UI.say(t and ("Target: "..t.DisplayName) or "Pick a target") end
function UI.markTarget(p)
	UI.say((Orbit.running and "Orbiting " or "Target: ")..p.DisplayName,Orbit.running and C.ok or nil)
	for q,o in pairs(UI.rows) do o.BackgroundColor3=(q==p) and C.sel or C.btn end
end
function UI.setOpen(b)
	body.Visible=b
	panel.Size=UDim2.fromOffset(Cfg.W,b and Cfg.PH or Cfg.HEAD)
	UI.isOpen=b
end
-- the panel folds away while orbiting so it never blocks the view; PANIC stays on screen
function UI.onRunState(on)
	startB.Text=on and "STOP" or "START"
	startB.BackgroundColor3=on and C.stop or C.go
	panicB.Visible=on
	UI.setOpen(not on)
end
function UI.syncButtons()
	btns.mode.Text=Cfg.MODES[S.mode]
	btns.view.Text=S.view and "VIEW ON" or "VIEW OFF"
	btns.cln.Text="CLN "..S.cln
	btns.rev.Text=S.rev and "REV ON" or "REV OFF"
end
-- skip: PlayerRemoving fires while the leaving player is still listed by GetPlayers
function UI.rebuildList(skip)
	for _,o in pairs(UI.rows) do o:Destroy() end
	UI.rows={}
	if empty then empty:Destroy() empty=nil end
	local q=search.Text:lower()
	local all=Targets.players(skip)
	local shown=0
	for _,p in ipairs(all) do
		if q=="" or p.DisplayName:lower():find(q,1,true) or p.Name:lower():find(q,1,true) then
			local b=btn(list,p.DisplayName,function() Targets.pick(p) end)
			b.Size=UDim2.new(1,-6,0,26)
			if p==Targets.current then b.BackgroundColor3=C.sel end
			UI.rows[p]=b
			shown+=1
		end
	end
	if shown==0 then
		empty=mk("TextLabel",list,{Size=UDim2.new(1,-6,0,26),BackgroundTransparency=1,Text=#all>0 and "No match" or "No other players",TextColor3=C.dim,Font=Enum.Font.Gotham,TextSize=11})
	end
end
local function slider(y,label,lo,hi,step,key,log)
	local row=mk("Frame",body,{Size=UDim2.new(1,-12,0,26),Position=UDim2.new(0,6,0,y),BackgroundTransparency=1})
	local lab=mk("TextLabel",row,{Size=UDim2.new(0,70,1,0),BackgroundTransparency=1,TextColor3=C.white,Font=Enum.Font.GothamBold,TextSize=11,TextXAlignment=Enum.TextXAlignment.Left})
	local hit=mk("Frame",row,{Size=UDim2.new(1,-74,1,0),Position=UDim2.new(0,74,0,0),BackgroundTransparency=1,Active=true})
	local bar=mk("Frame",hit,{Size=UDim2.new(1,0,0,8),Position=UDim2.new(0,0,0.5,-4),BackgroundColor3=C.btn,BorderSizePixel=0})
	mk("UICorner",bar,{CornerRadius=UDim.new(1,0)})
	local fill=mk("Frame",bar,{Size=UDim2.new(0,0,1,0),BackgroundColor3=C.acc,BorderSizePixel=0})
	mk("UICorner",fill,{CornerRadius=UDim.new(1,0)})
	local function frac(v) return log and math.log(v/lo)/math.log(hi/lo) or (v-lo)/(hi-lo) end
	local function refresh()
		lab.Text=label.." "..S[key]
		fill.Size=UDim2.new(frac(S[key]),0,1,0)
	end
	-- relative drag: the value moves from where it was, so a touch never makes it jump
	local dI,sx,f0
	keep(hit.InputBegan:Connect(function(i) if isPress(i) then dI=i sx=i.Position.X f0=frac(S[key]) end end))
	keep(UIS.InputChanged:Connect(function(i)
		if dI and (i==dI or i.UserInputType==Enum.UserInputType.MouseMovement) then
			local f=math.clamp(f0+(i.Position.X-sx)/math.max(hit.AbsoluteSize.X,1),0,1)
			local v
			if log then v=snap(lo*(hi/lo)^f) else v=floor((lo+f*(hi-lo))/step+0.5)*step end
			S[key]=math.clamp(v,lo,hi)
			refresh()
		end
	end))
	keep(UIS.InputEnded:Connect(function(i) if i==dI then dI=nil save() end end))
	refresh()
end
function UI.build()
	gui=mk("ScreenGui",nil,{Name="OG_UI",ResetOnSpawn=false,IgnoreGuiInset=true,DisplayOrder=999})
	gui.Parent=(gethui and gethui()) or LP:WaitForChild("PlayerGui")
	panel=mk("Frame",gui,{Size=UDim2.fromOffset(Cfg.W,Cfg.PH),Position=UDim2.fromOffset(8,56),BackgroundColor3=C.bg,BackgroundTransparency=0.08,BorderSizePixel=0,ClipsDescendants=true})
	mk("UICorner",panel,{CornerRadius=UDim.new(0,12)})
	mk("UIStroke",panel,{Color=C.acc,Thickness=1.2,Transparency=0.4})
	local sc=mk("UIScale",panel,{})
	local function fit() sc.Scale=math.clamp((gui.AbsoluteSize.Y-70)/Cfg.PH,0.55,1) end
	keep(gui:GetPropertyChangedSignal("AbsoluteSize"):Connect(fit))
	fit()
	head=mk("Frame",panel,{Size=UDim2.new(1,0,0,Cfg.HEAD),BackgroundTransparency=1,Active=true})
	mk("TextLabel",head,{Size=UDim2.new(0,70,1,0),Position=UDim2.new(0,6,0,0),BackgroundTransparency=1,Text="ORBIT TP",TextColor3=C.acc,Font=Enum.Font.GothamBold,TextSize=13,TextXAlignment=Enum.TextXAlignment.Left})
	body=mk("Frame",panel,{Size=UDim2.new(1,0,1,-Cfg.HEAD),Position=UDim2.new(0,0,0,Cfg.HEAD),BackgroundTransparency=1})
	UI.isOpen=true
	local colB=btn(head,"-",function() UI.setOpen(not UI.isOpen) end)
	colB.Size=UDim2.fromOffset(26,22) colB.Position=UDim2.new(1,-30,0,2)
	panicB=btn(gui,"PANIC",function() Orbit.panic() end,C.stop)
	panicB.Size=UDim2.fromOffset(64,40) panicB.Position=UDim2.new(1,-74,0.5,-20) panicB.Visible=false
	search=mk("TextBox",body,{Size=UDim2.new(1,-12,0,24),Position=UDim2.new(0,6,0,0),BackgroundColor3=C.field,BorderSizePixel=0,Text="",PlaceholderText="Search player...",PlaceholderColor3=Color3.fromRGB(120,120,140),TextColor3=C.white,Font=Enum.Font.Gotham,TextSize=12,ClearTextOnFocus=false})
	mk("UICorner",search,{CornerRadius=UDim.new(0,6)})
	list=mk("ScrollingFrame",body,{Size=UDim2.new(1,-12,0,64),Position=UDim2.new(0,6,0,28),BackgroundColor3=C.field,BorderSizePixel=0,ScrollBarThickness=4,CanvasSize=UDim2.new(),AutomaticCanvasSize=Enum.AutomaticSize.Y})
	mk("UICorner",list,{CornerRadius=UDim.new(0,6)})
	mk("UIListLayout",list,{Padding=UDim.new(0,2)})
	status=mk("TextLabel",body,{Size=UDim2.new(1,-12,0,16),Position=UDim2.new(0,6,0,94),BackgroundTransparency=1,Text="Pick a target",TextColor3=C.dim,Font=Enum.Font.Gotham,TextSize=11,TextXAlignment=Enum.TextXAlignment.Left})
	slider(114,"SPD",Cfg.SPD_MIN,Cfg.SPD_MAX,1,"spd",true)
	slider(142,"R",Cfg.R_MIN,Cfg.R_MAX,1,"R")
	slider(170,"H",Cfg.H_MIN,Cfg.H_MAX,1,"H")
	slider(198,"FALL",Cfg.FALL_MIN,Cfg.FALL_MAX,5,"fall")
	local grid=mk("Frame",body,{Size=UDim2.new(1,-12,0,86),Position=UDim2.new(0,6,0,228),BackgroundTransparency=1})
	mk("UIGridLayout",grid,{CellSize=UDim2.new(0.333,-3,0,26),CellPadding=UDim2.fromOffset(4,4),SortOrder=Enum.SortOrder.LayoutOrder})
	startB=btn(grid,"START",function() if Orbit.running then Orbit.stop(true) else Orbit.start() end end,C.go,1)
	btns.mode=btn(grid,"",function() S.mode=S.mode%#Cfg.MODES+1 UI.syncButtons() save() end,nil,2)
	btns.view=btn(grid,"",function()
		S.view=not S.view
		if not S.view then local _,h=resolveSelf() local cam=workspace.CurrentCamera if h and cam then cam.CameraSubject=h end end
		UI.syncButtons() save()
	end,nil,3)
	btns.cln=btn(grid,"",function() S.cln=S.cln%Cfg.CLN_MAX+1 UI.syncButtons() save() end,nil,4)
	btns.rev=btn(grid,"",function() S.rev=not S.rev UI.syncButtons() save() end,nil,5)
	btn(grid,"< PREV",function() Targets.cycle(-1) end,nil,6)
	btn(grid,"NEXT >",function() Targets.cycle(1) end,nil,7)
	mk("TextLabel",body,{Size=UDim2.new(1,0,0,14),Position=UDim2.new(0,0,0,318),BackgroundTransparency=1,Text="Made by zeroNHK0",TextColor3=C.acc,Font=Enum.Font.GothamBold,TextSize=10})
	UI.syncButtons()
	UI.rebuildList()
	keep(search:GetPropertyChangedSignal("Text"):Connect(function() UI.rebuildList() end))
	-- draggable header; AbsoluteSize already includes UIScale, so the clamp keeps the whole panel on screen
	local drag,dIn,ds,sp=false,nil,nil,nil
	keep(head.InputBegan:Connect(function(i)
		if isPress(i) then drag,dIn,ds=true,i,i.Position sp=Vector2.new(panel.Position.X.Offset,panel.Position.Y.Offset) end
	end))
	keep(UIS.InputEnded:Connect(function(i) if i==dIn then drag,dIn=false,nil end end))
	keep(UIS.InputChanged:Connect(function(i)
		if drag and (i==dIn or i.UserInputType==Enum.UserInputType.MouseMovement) then
			local d,vp,sz=i.Position-ds,gui.AbsoluteSize,panel.AbsoluteSize
			panel.Position=UDim2.fromOffset(math.clamp(sp.X+d.X,0,math.max(vp.X-sz.X,0)),math.clamp(sp.Y+d.Y,0,math.max(vp.Y-sz.Y,0)))
		end
	end))
end
UI.build()

-- ===== MAIN =====
local errs=0
local function run(dt,adv)
	if not Orbit.running then return end
	local ok,e=pcall(Orbit.step,dt,adv)
	if ok then errs=0 return end
	-- one bad frame is tolerated, three in a row stops the orbit instead of spamming errors
	errs+=1
	if errs>=3 then
		errs=0
		Orbit.panic()
		UI.say("ERR: stopped (see console)",C.bad)
		warn("ORBIT TP: "..tostring(e))
	end
end
-- three writes per frame: before physics, after physics, and before render
keep(RS.Stepped:Connect(function(_,dt) run(dt,false) end))
keep(RS.Heartbeat:Connect(function(dt) run(dt,false) end))
keep(RS.RenderStepped:Connect(function(dt) run(dt,true) end))
keep(Pl.PlayerAdded:Connect(function() UI.rebuildList() end))
keep(Pl.PlayerRemoving:Connect(function(p) Targets.remove(p) UI.rebuildList(p) end))
keep(LP.CharacterAdded:Connect(function() Orbit.stop(false) end))
_G.__OG=function()
	pcall(Orbit.stop,false)
	for _,c in ipairs(cons) do pcall(function() c:Disconnect() end) end
	pcall(function() gui:Destroy() end)
	_G.__OG=nil
end
print("ORBIT TP loaded")
