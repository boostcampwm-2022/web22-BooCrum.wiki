- 작성자: J201_최명성

---

## 목차
- <a href="#Init"> Init </a>
- <a href="#CRUD"> CRUD </a>
  - <a href="#CREATE"> CREATE </a>
  - <a href="#READ"> READ </a>
  - <a href="#UPDATE"> UPDATE </a>
  - <a href="#DELETE"> DELETE </a>
- <a href="#Event"> Event </a>
  - <a href="#Canvas"> Canvas </a>
  - <a href="#Object"> Object </a>
- <a href="#Interactive-Object"> Interactive Object </a>
- <a href="#그-외의-기능"> 그 외의 기능 </a>
  - <a href="#Customization"> Customization </a>
  - <a href="#Free-Drawing"> Free Drawing </a>

## Init

```jsx
// npm install fabric @types/fabirc --save

import { fabric } from "fabric";

function FabricCanvas() {
	useEffect(() => {
    canvas.current = initCanvas();

    // destroy fabric on unmount
    return () => {
      canvas.current.dispose();
      canvas.current = null;
    };
  }, []);

  const initCanvas = () =>
    new fabric.Canvas("canvas", {
      height: 800,
      width: 800,
      backgroundColor: "pink",
    });
	return (<>
		<canvas id="canvas" />
		</>
	);
}
```

![image](https://user-images.githubusercontent.com/52180188/204085157-83ef2326-ca69-4236-9ff0-58c45aa75214.png)

## CRUD

### CREATE

```jsx
const rect = new fabric.Rect({
      height: 280,
      width: 200,
      top: 100,
      left: 100,
      fill: "yellow",
    });

canvas.currnet.add(rect)
```

### READ

```jsx
const rect = new fabric.Rect({
      height: 280,
      width: 200,
      top: 100,
      left: 100,
      fill: "yellow",
    });

rect.get('속성') //ex) height, widht, top, left...
```

### UPDATE

```jsx
const rect = new fabric.Rect({
      height: 280,
      width: 200,
      top: 100,
      left: 100,
      fill: "yellow",
    });

rect.set('속성', value) 
```

### DELETE

```jsx
const rect = new fabric.Rect({
      height: 280,
      width: 200,
      top: 100,
      left: 100,
      fill: "yellow",
    });

canvas.currnet.remove(rect)
```

## Event

### Canvas

```jsx
canvas.current.on("eventname", callback);
```

- Canvas Event 종류
    - object:modified at the end of a transform or any change when statefull is true
    - object:rotating while an object is being rotated from the control
    - object:scaling while an object is being scaled by controls
    - object:moving while an object is being dragged
    - object:skewing while an object is being skewed from the controls
    - before:transform before a transform is is started
    - before:selection:cleared
    - selection:cleared
    - selection:updated
    - selection:created
    - path:created after a drawing operation ends and the path is added
    - mouse:down
    - mouse:move
    - mouse:up
    - mouse:down:before on mouse down,event: before the inner fabric logic runs
    - mouse:move:before on mouse move,event: before the inner fabric logic runs
    - mouse:up:before on mouse up,event: before the inner fabric logic runs
    - mouse:over
    - mouse:out
    - mouse:dblclick whenever a native dbl click event fires on the canvas.
    - event:dragover
    - event:dragenter
    - event:dragleave
    - drop:before before drop event. same native event.event: This is added to handle edge cases
    - event:drop
    - after:render at the end of the render process,event: receives the context in the callback
    - before:render at start the render process,event: receives the context in the callback

### Object

```jsx
const rect = new fabric.Rect({
      height: 280,
      width: 200,
      top: 100,
      left: 100,
      fill: "yellow",
    });

rect.on("eventname", callback);
```

- Object Event 종류
    - event:added
    - event:removed
    - event:selected
    - event:deselected
    - event:modified
    - event:modified
    - event:moved
    - event:scaled
    - event:rotated
    - event:skewed
    - event:rotating
    - event:scaling
    - event:moving
    - event:skewing
    - event:mousedown
    - event:mouseup
    - event:mouseover
    - event:mouseout
    - event:mousewheel
    - event:mousedblclick
    - event:dragover
    - event:dragenter
    - event:dragleave
    - event:drop

참고 : 

[[Working with events · fabricjs/fabric.js Wiki](https://github.com/fabricjs/fabric.js/wiki/Working-with-events)](https://github.com/fabricjs/fabric.js/wiki/Working-with-events)

## Interactive Object

![fabric](https://user-images.githubusercontent.com/52180188/204085188-bd4b17f2-dd85-473e-99da-c95e032f8c30.gif)

## 그 외의 기능

### Customization

```jsx
object.set({
	borderColor: 'red',
	cornerColor: 'black'
});
```

![image](https://user-images.githubusercontent.com/52180188/204085208-74522fc6-c578-497e-9486-34baa6e3d2ea.png)

### Free Drawing

```jsx
new fabric.Canvas("canvas", {
      height: 800,
      width: 800,
      backgroundColor: "pink",
      isDrawingMode: true,
    });

```

![fabric2](https://user-images.githubusercontent.com/52180188/204085221-1030f2ff-ee9e-4214-8678-0d87be1a7d62.gif)