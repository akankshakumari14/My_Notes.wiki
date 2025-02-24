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