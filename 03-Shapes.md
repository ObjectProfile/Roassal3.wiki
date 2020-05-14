# Shapes

Roassal3 has some predefined shapes that can be used by developers.

## Bounding Shapes.

Instances of RSBoundingShapes has a transformation matrix `AthensAffineTransform` and a base Rectangle. Bounding shapes have their position on center, then the origin and the corner of this rectangle must be at the same distance.

## Box

Instances of RSBox can create a basic rectangle.

```Smalltalk
canvas := RSCanvas new.
canvas add: (RSBox new
	width: 100;
	height: 100;
	color: Color blue;
	position: 100@100).
"size sets the extent for red box"
canvas add: (RSBox new
	size: 100;
	color: Color red;
	position: 0@0).	
canvas
```
<img src="https://user-images.githubusercontent.com/10532890/81024553-be99f280-8e41-11ea-9f44-cb13b86c4d94.png" width="300">

Use `border:` to set the stroke for the shape, you will need to create an instance of `RSBorder`.
```Smalltalk
canvas := RSCanvas new.
canvas add: (RSBox new
	size: 100;
	color: Color red;
	border: (RSBorder new
		color: Color blue;
		width: 5);
	position: 0@0).	
canvas
```
<img src="https://user-images.githubusercontent.com/10532890/81024730-5b5c9000-8e42-11ea-968c-a3fa2c3a9a5e.png" width="300">

Use `cornerRadius:` and create corners around the box, you can use an instance of `RSCornerRadius` or a number.
```Smalltalk
canvas := RSCanvas new.
canvas add: (RSBox new
	extent: 300@200;
	color: (Color blue alpha: 0.3);
	border: (RSBorder new
		color: (Color red alpha: 0.3);
		width: 5);
	cornerRadius: 20;
	position: 0@0).	
canvas
```
<img src="https://user-images.githubusercontent.com/10532890/81024942-05d4b300-8e43-11ea-8ae0-adb6c5612099.png" width="300">

With an instance of RSCornerRadius you can modify the size of each corner.
```Smalltalk 
...
	cornerRadius: (RSCornerRadius new 
		topLeft: 50;
		bottomRight:50);
...
```
<img src="https://user-images.githubusercontent.com/10532890/81025108-8abfcc80-8e43-11ea-88ea-6f80a9fb31b1.png" width="300">

Check examples of RSCornerRadius for more combinations.

## Ellipse
## Polygon
## Bitmap
## PieSlice
## Label
## SVG
## Composite
## Custom shapes
