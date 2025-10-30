# polymerpshim-with-inhertence
# polymorhism with inheritence
class Widget:
    def render(self):
        pass

class Button(Widget):
    def render(self):
        print("Rendering a button")

class TextBox(Widget):
    def render(self):
        print("Rendering a text box")

Widgets = [Button(), TextBox()]
for Widget in   Widgets:
    Widget.render()   #outputs "Rendering a button" and "Rendering a text box"
        
