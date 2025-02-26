->>>>>  # Selector

We can divide CSS selectors into five categories:

1. Simple selectors (select elements based on name, id, class)

2. [Combinator selectors](select elements based on a specific relationship between them)

3. [Pseudo-class selectors](select elements based on a certain state)

4. [Pseudo-elements selectors] (select and style a part of an element)

5. [Attribute selectors] (select elements based on an attribute or attribute value)


## In Simple selectors

class = .ak

id = #ak

universal = *

element = p

grouping selector = p, div , ...



## In Combinator selectors

 There are four different combinators in CSS:

### Descendant combinator (space)  --- descented selected --  div p

<div> 
  <p>akk</p>
</div>

### Child combinator (>) -- only child selected -- div > p  [read more](https://www.w3schools.com/css/tryit.asp?filename=trycss_sel_element_element)

<div>
  <p>Paragraph 1 in the div.</p>
  <p>Paragraph 2 in the div.</p>
  <section>
    <!-- not Child but Descendant -->
    <p>Paragraph 3 in the div (inside a section element).</p>
  </section>
  <p>Paragraph 4 in the div.</p>
</div>



### ajacent sibling combinator (+) -- div + p -- div ke bgl wala div [read more](https://www.w3schools.com/css/tryit.asp?filename=trycss_sel_element_pluss)

### General-sibling combinator (~) -- div ~ p  -- jo sibling hoga div ka p [read more](https://www.w3schools.com/css/tryit.asp?filename=trycss_sel_element_tilde)




##  Pseudo-Classes

- ### Hover (:hover) – Applies when hovering over an element

 a:hover { color: red; }

-### First Child (:first-child) – Selects the first child of a parent

ul li:first-child { font-weight: bold; }  -- li jis parent ka first child wo [read more](https://www.w3schools.com/css/tryit.asp?filename=trycss_first-child1)


- ### nth Child - selects specific 

ul li:nth-child(3);


## Pseudo Element 

-###  First Letter (::first-letter) – Styles the first letter

p::first-letter { font-size: 2em; }


- ###  First Line (::first-line) – Styles the first line


p::first-line { font-weight: bold; }


### Before (::before) – Inserts content before an element

p::before { content: "📌 "; }


### After (::after) – Inserts content after an element

p::after { content: " ✔"; }



## Attribute Selector


Attribute Selector ([attribute]) – Selects elements with a specific attribute


input[type="text"] { border: 1px solid blue; }

a[target] {
  background-color: yellow;
}



# Text Shadow

text-shadow: horizontal-offset vertical-offset blur-radius color;

horizontal-offset → Moves the shadow left (-) or right (+).

vertical-offset → Moves the shadow up (-) or down (+).

blur-radius (optional) → Defines the blur effect (higher = softer).

color → Defines the shadow color.

 h1 {
  text-shadow: 2px 2px 4px gray;
}


# box-shadow

box-shadow: h-offset v-offset blur spread color;

h-offset → Shadow ka horizontal position

v-offset → Shadow ka vertical position

blur → Shadow kitna blur hoga

spread → Shadow kitna bada hoga

color → Shadow ka color


Example 👍 
  
box-shadow: 0px 0px 10px 5px rgba(0, 0, 0, 0.2);


# background-gradient





