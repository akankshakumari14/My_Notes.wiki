#  Transition - Transitions allow you to smoothly change property values over a specified duration .

### In transition We have four properties

transition-delay  -- means kitne time baad transition hoga

transition-duration -- means kitne time ka transiotion hoga 

transition-property --  transition hone pe ky ky hoga like width:1000px ,height also , bg color etc.

transition-timing-function  -- ease(slow start then fast and end slow(default)) , linear(same speed start and end both),ease-in(slow start and fast end), ease-out(fast start and end slow), ease-in-out(slow start and  slow end ) , cubic-bezier(n,n,n,n)(define own transition-timing-function).


div {
  width: 100px;

  height: 100px;

  background: red;

  transition-property: all;  (all prefer more if we give width only then width Changes only now width and background both change)

  transition-duration: 2s;

  transition-timing-function: linear;

  transition-delay: 1s;
}


div:hover {

  width: 300px;
 
  background:yellow
}


[read more](https://www.w3schools.com/css/tryit.asp?filename=trycss3_transition4)


### shorthand for transition - (tansition-property, transition-duration, transition-timing-function, transition-delay)

transition : all 0.1s ease-in 0.5;


# Transform - transform property is used to apply transformations to elements, such as rotating, scaling, skewing, or translating (moving) them.
                +y
                |
+x -------------|-------------- -x
                |
                |
               -Y
1) Translate 👎 

 .box {

  transform: translate(50px, 100px); /* Moves 50px right and 100px down */

}

2) Scale 👎 

.box {

  transform: scale(1.5); /* Increases size by 1.5 times */

}


3) Rotate 👎 

.box {

  transform: rotate(45deg); /* Rotates the element 45 degrees */

}

4)  Skew 👎 

.box {

  transform: skew(20deg, 10deg); /* Skews X by 20° and Y by 10° */

}



👍  Note :   Two Types of transform - 2D and 3D

in  2D x and y axes

in  3D x ,y and z axes.



