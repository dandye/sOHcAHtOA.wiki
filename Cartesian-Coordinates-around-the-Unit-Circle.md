Please use the interactive widget on the [Math Is Fun Sine, Cosine and Tangent](https://www.mathsisfun.com/sine-cosine-tangent.html) page with this tutorial.

These X and Y coordinates around the Unit Circle look pretty intimidating at first:

![][xylabels]

The trick to them is finding the pattern and then repeating that pattern around the circle.  Let's pick off the easy ones first.  We'll first find the pattern in [[Quadrant I]] (since it is the easiest one).  The values of X and Y are nice and round at the two extremes of [[Quadrant I]] where x=1 & y=0 OR x=0 & y=1: 

| x=0 and y=1   | x=1 and y=0   |
| ------------- |:-------------:|
| ![x][x0y1]    | ![y][x1y0]    |

There are two more places where x or y have nice and easy decimal values (.500) at 60° and 30° respectively.

| 60° x=.500    | 30° y=.500    |
| ------------- |:-------------:|
| ![s][xeqpt5]  | ![t][yeqpt5]  |

What about all of those odd square roots of 2 and 3?  How the heck are we going to memorize those?  **Don't!** Remember the pattern instead and then "replay" the pattern as you "walk" around the circle.

You can *almost* see the pattern with the red boxes here but if you substitute 1 for square root of 1 it suddenly "pops out": 

![y][ypattern]

The denominator is always 2 and the numerator is the square root +1 with each stop. Do that same trick with the next number in the sequence (the square root of 4): sqrt(4)==2, which would be 90° and where *y* is an its maximum: y = 1 because...

sqrt(4)/2 == (2/2) == 1!

Here are those patterns again:
```
>>> math.sqrt(4)/2.
1.0
>>> math.sqrt(3)/2.
0.8660254037844386
>>> math.sqrt(2)/2.
0.7071067811865476
>>> math.sqrt(1)/2.
0.5
>>> math.sqrt(0)/2.
0.0
```

And her sister counts up:
``` 
>>> math.sqrt(0)/2.
0.0
>>> math.sqrt(1)/2.
0.5
>>> math.sqrt(2)/2.
0.7071067811865476
>>> math.sqrt(3)/2.
0.8660254037844386
>>> math.sqrt(4)/2.
1.0
>>>
```

It would be easy to confuse these two sisters (i.e. forget if x counts up or down) if you were trying to **memorize** but you have your nice and round numbers to do a "sanity check" (aka a "checksum") as you replay the pattern.  Check your work at 0° and 90° where x=1 and x=0 respectively to be sure that you walked your square roots in the right direction. You can use a piece of scrap paper to sketch your walk and write the sqrt(4) and sqrt(1) to make it more obvious and then simplify those square roots to whole integers when you fill in your final answers.  Use these two images for practice and remember to use the "checksums" like 0, .500, and 1 to confirm your work.

![][deg30] ![][deg60]

So that takes care of [[Quadrant 1]] and you have a "checksum" to be sure that it is correct.  That is important because if you get the pattern wrong in [[Quadrant 1]], your will repeat that mistake everywhere and get a *really* bad grade!  So, once [[Quadrant 1]] has been filled out and checked, you extend the pattern to [[Quadrant II]].

What is the pattern that you see when you compare these two?

![][top]

My first impulse is to want to copy the right side over to the left but if I look a little closer, I notice some things:
 - As you walk the perimeter of the [[Unit Circle]] in [[Quadrant I]], y increases from 0 to 1
 - When y crosses the 90° point it starts to decrease from 1 to 0

Since the pattern was counting sqrt(n)/2 up to 90°, doesn't it make sense for it to count back down in [[Quadrant II]]?

![][yqIaII]

Finally, you need another "checksum" as you repeat that same pattern in all of the other quadrants.  Sketch a quick "Quad Diagram" (examples: [[Quadrants]]) on your scratch paper to make it easy to see and remember that the top half (Quadrants I and II) is where y is positive, and the right half (Quadrants I and IV) is where x is positive.  Check your signs and increasing decreasing square roots to be sure that the x's and y's are increasing and decreasing where they should be and that the positive and negative signs are correct all the way around.  

I hope all of those intimidating square roots suddenly make sense!

![][xylabels]

Gambate!!!


![image](https://cloud.githubusercontent.com/assets/121151/6767198/8d41bcbe-cffa-11e4-834f-d5e4dbe1a573.png)
![image](https://cloud.githubusercontent.com/assets/121151/6767217/d4b96a1a-cffa-11e4-897b-abe3b7b37721.png)


[xylabels]: https://cloud.githubusercontent.com/assets/121151/6767233/8b93a8f4-cffb-11e4-9605-493fdfd3cb97.png
[deg30]: https://cloud.githubusercontent.com/assets/121151/6767177/dcedb138-cff9-11e4-9b23-c810723bb486.png
[deg60]: https://cloud.githubusercontent.com/assets/121151/6767183/0c88f0e2-cffa-11e4-8fe7-3f3d130a7978.png
[yeqpt5]: https://cloud.githubusercontent.com/assets/121151/6767258/055d94b4-cffd-11e4-8f14-67e728040e6d.png
[xeqpt5]: https://cloud.githubusercontent.com/assets/121151/6767341/28981842-d001-11e4-8b48-4e19f578f729.png
[x0y1]: https://cloud.githubusercontent.com/assets/121151/6766966/4c99ecde-cff2-11e4-826a-96cbe8f5c950.png
[x1y0]: https://cloud.githubusercontent.com/assets/121151/6766991/53f01dcc-cff3-11e4-94f3-675ce51a83c9.png
[ypattern]: https://cloud.githubusercontent.com/assets/121151/6767363/49261388-d002-11e4-84b0-b14f127a93f6.png
[top]: https://cloud.githubusercontent.com/assets/121151/6767445/750c1f02-d006-11e4-941c-bca21d509115.png
[yqIaII]: https://cloud.githubusercontent.com/assets/121151/6767483/a2657f5a-d008-11e4-8695-00e712067b3e.png
