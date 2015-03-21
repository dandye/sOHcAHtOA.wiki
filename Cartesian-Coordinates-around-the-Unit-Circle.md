These X and Y coordinates around the Unit Circle look pretty intimidating at first:

![image](https://cloud.githubusercontent.com/assets/121151/6767233/8b93a8f4-cffb-11e4-9605-493fdfd3cb97.png)

The trick to them is finding the pattern and then repeating that pattern around the circle.  Let's pick off the easy ones first.  We'll first find the pattern in [[Quadrant I]] (since it is the easiest one).  The values of X and Y are nice and round at the two extremes of Quadrant I]] where x=1 & y=0 OR x=0 & y=1: 

| x=0 and y=1   | x=1 and y=0   |
| ------------- |:-------------:|
| ![][x0y1]     | ![][x1y0]     |

There are two more places where x or y have nice and easy decimal values (.5) at 60° and 30° respectively.

| 60°           | 30°           |
| ------------- |:-------------:|
| ![][xeqpt5]   | ![][yeqpt5]   |

What about all of those odd square roots of 2 and 3?  How the heck are we going to memorize those?  **Don't!** Remember the pattern instead and then "replay" the pattern as you "walk" around the circle.

You can *almost* see the pattern with the red boxes here but if you substitute 1 for \sqrt{1} it suddenly "pops out": 

![][ypattern]

You can do that same trick for the next number in the sequence, which would be 90° and where y is an its maximum: y = 1.  At that point y = \sqrt{4} / 2 == 2 / 2 == 1! 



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
>>>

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

![][deg30] ![][deg60]


[deg30]: https://cloud.githubusercontent.com/assets/121151/6767177/dcedb138-cff9-11e4-9b23-c810723bb486.png
[deg60]: https://cloud.githubusercontent.com/assets/121151/6767183/0c88f0e2-cffa-11e4-8fe7-3f3d130a7978.png

![image](https://cloud.githubusercontent.com/assets/121151/6767198/8d41bcbe-cffa-11e4-834f-d5e4dbe1a573.png)
![image](https://cloud.githubusercontent.com/assets/121151/6767217/d4b96a1a-cffa-11e4-897b-abe3b7b37721.png)

```
>>> math.sqrt(3)
1.7320508075688772
>>> math.sqrt(3)/2.
0.8660254037844386
```

[yeqpt5]: https://cloud.githubusercontent.com/assets/121151/6767258/055d94b4-cffd-11e4-8f14-67e728040e6d.png
[xeqpt5]: https://cloud.githubusercontent.com/assets/121151/6767341/28981842-d001-11e4-8b48-4e19f578f729.png
[x0y1]: https://cloud.githubusercontent.com/assets/121151/6766966/4c99ecde-cff2-11e4-826a-96cbe8f5c950.png
[x1y0]: https://cloud.githubusercontent.com/assets/121151/6766991/53f01dcc-cff3-11e4-94f3-675ce51a83c9.png

[ypattern]: https://cloud.githubusercontent.com/assets/121151/6767363/49261388-d002-11e4-84b0-b14f127a93f6.png

https://cloud.githubusercontent.com/assets/121151/6767247/3927f5b0-cffc-11e4-9fa0-09860f3b1b71.png



°