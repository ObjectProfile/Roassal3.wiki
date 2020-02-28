# Components

Roassal3, has different classes that you can use to create a visualization from a group of objects. In roassal3 all the classes start with the prefix **RS**, with the top class [RSObject](https://github.com/ObjectProfile/Roassal3/blob/master/src/Roassal3/RSObject.class.st), because Pharo does not have namespaces like other smalltalk dialects, and we do not want that one of our classes have the same name that other class in other project.

## Canvas

A [RSCanvas](https://github.com/ObjectProfile/Roassal3/blob/master/src/Roassal3/RSCanvas.class.st) describes an interactive visualization, and is not part of the visual environment of the [Pharo-Morphic](http://pharo.gforge.inria.fr/PBE1/PBE1ch12.html) system, but use a morph to render all the shapes with the method `createMorph`.

A canvas has a viewing camera [RSCamera](https://github.com/ObjectProfile/Roassal3/blob/master/src/Roassal3/RSCamera.class.st), useful to scale and translate the shapes in the visualization.

A canvas has collections of shapes in different levels and groups([RSGroup](https://github.com/ObjectProfile/Roassal3/blob/master/src/Roassal3/RSGroup.class.st)):
* Shapes, the origin of this shapes is in the center of the morph, the camera affects this group.
* Fixed shapes, a second layer that renders after the first group of shapes, the camera does not affect this group, and the origin is in the top left corner of the visual area.

Also a canvas has animations [RSAnimation](https://github.com/ObjectProfile/Roassal3/blob/master/src/Roassal3/RSAnimation.class.st). These animations are executed by the canvas each time the canvas is updated.

Also the canvas has a reference to the created morph, in order to access it and put it on other morphs for pharo.

## Shapes

## Attributes

## Container

## RSGroup

## Events

## Layouts

## Animations


