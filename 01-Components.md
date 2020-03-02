# Components

Roassal3, has different classes that you can use to create a visualization from a group of objects. In roassal3 all the classes start with the prefix **RS**, with the top class [RSObject](https://github.com/ObjectProfile/Roassal3/blob/master/src/Roassal3/RSObject.class.st), because Pharo does not have namespaces like other smalltalk dialects, and we do not want that one of our classes have the same name that other class in other project.

## Canvas

A container of shapes. Adding a shape to the canvas makes it visible and responsible to user events.

A [RSCanvas](https://github.com/ObjectProfile/Roassal3/blob/master/src/Roassal3/RSCanvas.class.st) describes an interactive visualization, and is not part of the visual environment of the [Pharo-Morphic](http://pharo.gforge.inria.fr/PBE1/PBE1ch12.html) system, but use a morph to render all the shapes with the method `createMorph`.

* Canvas has a viewing camera [RSCamera](https://github.com/ObjectProfile/Roassal3/blob/master/src/Roassal3/RSCamera.class.st), useful to scale and translate the shapes in the visualization.
* Canvas has collections of shapes in different levels and groups([RSGroup](https://github.com/ObjectProfile/Roassal3/blob/master/src/Roassal3/RSGroup.class.st)).
* Shapes, the origin of this shapes is in the center of the morph, the camera affects this group.
* Fixed shapes, a second layer that renders after the first group of shapes, the camera does not affect this group, and the origin is in the top left corner of the visual area.
* Also a canvas has animations [RSAnimation](https://github.com/ObjectProfile/Roassal3/blob/master/src/Roassal3/RSAnimation.class.st). These animations are executed by the canvas each time the canvas is updated.
* Canvas has a reference to the created morph, in order to access it and put it on other morphs for pharo.

Drawing a canvas and its shapes dependes on the backend library, for Pharo depends on Athens-Cairo.

## Shapes

Is a visual entity such as lines, boxes, text, and more. Shapes can have a fill paint, or a border. A paint is used by Cairo graphics and it can be, a Color, or a Gradient, or an Image. And a border is represented by[RSBorder](https://github.com/ObjectProfile/Roassal3/blob/master/src/Roassal3-Shapes/RSBorder.class.st), a border describes the line style, the paint, and the width of the border line of each shape.

There are two groups of shapes bounding shapes and line shapes, the position of a shape in Roassal is the center of the shape.

```Smalltalk
box := RSBox new.
box extent: 100@100.
box encompassingRectangle.
"(-50.0@ -50.0) corner: (50.0@50.0)"
box position: 100@100.
box encompassingRectangle.
"(50.0@50.0) corner: (150.0@150.0)"
```

## Attributes

RSCanvas and RSShapes are subclasses of [RSAttributableObject](https://github.com/ObjectProfile/Roassal3/blob/master/src/Roassal3/RSAttributableObject.class.st), this means that the canvas and the shapes has a dictionary of attributes, where you can put extra data for your visualization.

```Smalltalk
canvas attributeAt: #foo put: 'bar'
```

## Container

There are 2 types of shape containers in roassal, RSCanvas and RSComposite, for that reason Roassal has a trait [TCointainer](https://github.com/ObjectProfile/Roassal3/blob/master/src/Roassal3/TContainer.trait.st), containers in roassal has shapes and separate the shapes in nodes(bounding shapes) and edges(line shapes).

Also containers respond to the method `add:` and `addAll:`

```Smalltalk

canvas add: RSBox new.
"adding a new box"
canvas shapes size.
"1"
canvas add: RSLine new.
"adding a new line"
canvas shapes size.
"2"
canvas nodes size.
"1 box"
canvas edges size.
"1 line"
```

## RSGroup

The class[RSGroup](https://github.com/ObjectProfile/Roassal3/blob/master/src/Roassal3/RSGroup.class.st) is an ordered collection to contain shapes. Groups are used to uniformly manipulate a set of shapes.

Groups are not composite shapes but can perform some methods of composite shapes.

```Smalltalk
group := RSGroup new.
group add: (RSBox new size: 100).
group add: (RSEllipse new size: 200; position: 100@100).
group encompassingRectangle.
"(-50.0@ -50.0) corner: (200.0@200.0)"


```

## Events

Roassal uses instances of Announcer class from Pharo to handle and organize events or subclasses of[RSEvent](https://github.com/ObjectProfile/Roassal3/blob/master/src/Roassal3/RSEvent.class.st). please read more about Pharo-Announcement system.

Canvas, shapes and animations defines an announcer when the code has user events.

```Smalltalk
canvas := RSCanvas new.
"we create a canvas"
canvas privateAnnouncer.
"nil. the announcer has not been used"
canvas 
	when: RSExtentChangedEvent 
	do: [ :evt | canvas extent traceCr ].
canvas open
"transcript show (490.0@467.0)"
```

In the previous example the announcer is only created when we use the method `when:do:`, this method recibes a class subclass from Announcement, and a BlockClosure. The block can have or not and argument the event, usually an instance of the first argument, in this case `evt` is an instance of `RSExtentChangedEvent`.

The example register the events for the canvas, and triggers the event with `canvas open`, because the event will be executed when open creates the instance of RSMorph, this opening process will change the extent of the canvas and RSMorph will send the message `announce:` to the canvas.

## Layouts

## Animations


