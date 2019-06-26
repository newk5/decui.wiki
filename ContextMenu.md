## ContextMenu
You can attach right click context menus to any GUIElement by using the .contextMenu property.
### Example:
```javascript
UI.Editbox({
	id =  "editBoxID"
	Size = VectorScreen(70,20)
	Position = VectorScreen(100,40)
	contextMenu = {
		options = [
			{
				name =  "Option 1",
				color = Colour(255,0,0),
				onClick =  function() {
					Console.Print("option1");
				}
			},
			{
				name =  "Option 2",
				onClick =  function() {
					Console.Print("option2");
				}
			},
			{
				name =  "Option 3",
				onClick =  function() {
					Console.Print("option3");
				}
			}
		]
	}
})
```

![](http://i68.tinypic.com/zjbfnm.gif)
