#### Listing of the Options
* `backgroundColor` - change the background color of the drop area (default white)
* `hide` - set `true` if you want to hide the drop area it, `false` if not (default true)
* `initOpacity`	- initial opacity of the drop area (default 0)
* `flowOpacity` - opacity on drop area:hover (default 0.4)
* `borderRadius` - border radius of the drop area (default 40px)
* `initialTop` - initial top space to the parent div (default 40px)
* `initialBottom` - initial bottom space to the parent div (default 40px)
* `initialLeft` - initial left space to the parent div (default 40px)		
* `initialRight` - initial right space to the parent div (default 40px)
* `hoveredTop` - hovered top space to the parent div (default 10px)
* `hoveredBottom` - hovered bottom space to the parent div (default 10px)
* `hoveredLeft` - hovered left space to the parent div (default 10px)
* `hoveredRight` - hovered right space to the parent div (default 10px)	
* `text` - text that is displayed in the drop area (default "" - means it shows the filetype)
* `textColor` - color of the text displayed in the drop area (default black)
* `fontSize` - font size of the text displayed in the drop area (default 35px)
* `fontFamily` - font family of the text displayed in the drop area (default sans-serif)

#### Example how to create your drop area

```
var callback = function(files) {
    console.log(files[0].type);
};

var options = {
    "color": "#ff0000", 
    "hide": false, 
    "initOpacity": "1", 
    "text": "drop files"
};

var test = new Droparea("droparea_div_id", callback, options);
```