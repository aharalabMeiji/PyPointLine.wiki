## preparation

new icon: 100x100 image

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

