->>>>>  Selector

We can divide CSS selectors into five categories:

Simple selectors (select elements based on name, id, class)
[Combinator selectors](select elements based on a specific relationship between them)
[Pseudo-class selectors](select elements based on a certain state)
[Pseudo-elements selectors] (select and style a part of an element)
[Attribute selectors] (select elements based on an attribute or attribute value)


In Simple selectors
class = .ak
id = #ak
universal = *
element = p
grouping selector = p, div , ...


In Combinator selectors
 There are four different combinators in CSS:
Descendant combinator (space)  --- descented selected --  div p
<div> 
  <p>akk</p>
</div>

Child combinator (>) -- only child selected -- div > p  [read more](https://www.w3schools.com/css/tryit.asp?filename=trycss_sel_element_element)
<div>
  <p>Paragraph 1 in the div.</p>
  <p>Paragraph 2 in the div.</p>
  <section>
    <!-- not Child but Descendant -->
    <p>Paragraph 3 in the div (inside a section element).</p>
  </section>
  <p>Paragraph 4 in the div.</p>
</div>


ajacent sibling combinator (+) -- div + p -- div ke bgl wala div [read more](https://www.w3schools.com/css/tryit.asp?filename=trycss_sel_element_pluss)
Subsequent-sibling combinator (~) -- div ~ p  -- jo sibling hoga div ka p [read more](https://www.w3schools.com/css/tryit.asp?filename=trycss_sel_element_tilde)

 