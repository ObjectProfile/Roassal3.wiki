# Roassal3
_February 2020_

# Introduction

Roassal is a visualization engine, written in the Pharo and VisualWorks programming languages originally created at ObjectProfile in 2011 for describing the capabilities and requirements of data models in the Pharo environment.
Roassal has evolved and may continue to evolve in future iterations.
 
# Overview

This is the third version of Roassal. This visualization engine is currently working with the project [Athens](http://smalltalkhub.com/#!/~Pharo/Athens) and [Cairo](https://www.cairographics.org/), but in the future, you can select another back-ends like [Bloc ](https://github.com/pharo-graphics/Bloc) in a future.

# Installation 

Installing Roassal is relatively easy. In pharo 7 or pharo 8 open a playground and run the next script.

```Smalltalk
Metacello new
    baseline: 'Roassal3';
    repository: 'github://ObjectProfile/Roassal3';
    load.
```
Then run this example `RSAnimationExamples new example04BoxWindmill` that will produce the next image

<img src="https://user-images.githubusercontent.com/10532890/75562980-46214a80-5a28-11ea-8639-a8553a5350c2.png" width="300">
