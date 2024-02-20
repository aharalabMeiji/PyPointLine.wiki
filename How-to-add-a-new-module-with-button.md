## preparation

new icon: 100x100 image

## Add something to the followings

1. module.py
2. preference.py
3. menuitem.py
4. application.py

# module.py

## making a new class (here sample of crossing)

	class crossing(module):
		def __init__(self, app, line1:line, line2:line):
			pass
		def evaluate(self)->float:
			return 0
		def drawLog(self, app):
			pass
		def toString(self)-> str:
			return ""	
		def matter(self, obj)->bool:
			return False

## con'tor

	def __init__(self, app, line1:line, line2:line):
		super().__init__(app)
		self.thisis='module'
		self.moduletype='crossing'
		self.line1=line1## parameter1
		self.line2=line2## parameter2
		self.para1=0.1## as an epsilon
		self.pref=preference(self.app, self)# call con'tor of preference
		pass

## def ToString

	def toString(self)-> str:
		return "type=module,moduletype=crossing,tag=%s,line1=%s,line2=%s,para1=%f"%(self.tag,self.line1.tag,self.line2.tag, self.para1)


## def matter

	def matter(self, obj)->bool:
		if obj!=None and obj==self.line1:
			return True
		if obj!=None and obj==self.line2:
			return True
		return False

## evaluate

	def evaluate(self)->float:
		## something calculations
		if self.p0.fixed==False:
			self.p0.x += diffx
			self.p0.y += diffy
			return magnitude(difx, diffy)
		return 0

# preference.py

## preference.initModulePreference

		elif parent.moduletype=='crossing':
			thisLine="%s - %s"%(parent.object1.name, parent.object2.name)
			self.panes['label1']=self.prefPane(self, "moduleLabel", thisLine)
			self.panes['para1']=self.prefPane(self, "para", "Para1=", value=parent.para1)
			self.panes['para2']=self.prefPane(self, "para", "Para2=", value=parent.para2)

This is an initializer for Module preference.

## preference.restoreModulePreference

This is a procedure for restoring

		elif parent.moduletype=='crossing':
			self.panes['para1'].value=parent.para1
			self.panes['para2'].value=parent.para2


## preference.prefPane.click_OK_btn 

This is a procedure after the OK button is pressed

		elif parent.moduletype=="crossing":
			p1=float(pref.panes['para1'].entry_text.get())
			if p1!=0.0 and p1!=1.0:
				parent.para1=p1
			p2=float(pref.panes['para2'].entry_text.get())
			if p2!=0.0 and p2!=1.0:
				parent.para2=p2


# menuitem.py

	class menuCrossingItem(menuItem):
		def __init__(self, name, x, y):
			super().__init__(name, x, y)
			self.p0=None
			self.line1=None
			self.line2=None
			self.headerText=["Click one point.", "Click one Line.", "Click another Line."]
		def phaseActions(self, app):
			if app.mp.widget!=app.mainCanvas:
				return
			if app.onModePhase==0:
				if app.clickedPoint!=None:
					self.p0=app.clickedPoint
					app.onModePhase=1
					app.headerText=app.onMode.headerText[app.onModePhase]
					app.drawAll()
				else:
					return
			elif app.onModePhase==1:
				#########
			pass
	
# application.py

## application.initilizeMenuItems

		x+=1
		self.menuCrossing=menuCrossingItem("images\\Crossing.png", x, y)

## application.allButtonIcons

	@property
	def allButtonIcons(self):
		return [\
		self.menuAddPoint, self.menuMidPoint, self.menuAddLine, self.menuAddCircle, self.menuAddAngle, self.menuCrossing,
