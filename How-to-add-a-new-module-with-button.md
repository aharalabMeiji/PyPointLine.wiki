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
			canvas=app.prefCanvas
			x,y,w,h=5, app.logLineFeed+5, 280, 90
			app.logLineFeed += 100
			canvas.create_rectangle(x,y,x+w,y+h,fill="turquoise",width=3)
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

This is an initializer for Module preference.

## preference.restoreModulePreference

This is a procedure for restoring

## preference.prefPane.click_OK_btn 

This is a procedure after the OK button is pressed

# menuitem.py

	class menuBisectorItem(menuItem):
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


