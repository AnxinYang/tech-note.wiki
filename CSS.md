## Selector

### :is, :any and :where

[:is](https://developer.mozilla.org/en-US/docs/Web/CSS/:is)

[:where](https://developer.mozilla.org/en-US/docs/Web/CSS/:where)

> The difference between the two is that :is() counts towards the specificity of the overall selector (it takes the specificity of its most specific argument), whereas :where() has a specificity value of 0. 

### Counting
#### Custom Pseudo Classes
* :first-child()
* :last-child()
* :only-child()
* :first-of-type()
* :last-of-type()
* :only-of-type()

#### nth-type Pseudo Classes
* :nth-child()
* :nth-last-child()
* :nth-of-type()
* :nth-last-of-type()

**Note**

> nth-type pseudo classes takes a single argument that describes a pattern for matching element indices in a list of siblings. Element indices are 1-based.

**Keyword values**
`odd`
`even`
**Functional notation**
<An+B>

**Examples**

`tr:nth-child(odd) or tr:nth-child(2n+1)`

Represents the odd rows of an HTML table: 1, 3, 5, etc.

`tr:nth-child(even) or tr:nth-child(2n)`

Represents the even rows of an HTML table: 2, 4, 6, etc.

`:nth-child(7)`

Represents the seventh element.

`:nth-child(5n)`

Represents elements 5 [=5×1], 10 [=5×2], 15 [=5×3], etc. The first one to be returned as a result of the formula is 0 [=5x0], resulting in a no-match, since the elements are indexed from 1, whereas n starts from 0. This may seem weird at first, but it makes more sense when the B part of the formula is >0, like in the next example.

`:nth-child(n+7)`

Represents the seventh and all following elements: 7 [=0+7], 8 [=1+7], 9 [=2+7], etc.

`:nth-child(3n+4)`
Represents elements 4 [=(3×0)+4], 7 [=(3×1)+4], 10 [=(3×2)+4], 13 [=(3×3)+4], etc.

`:nth-child(-n+3)`

Represents the first three elements. [=-0+3, -1+3, -2+3]

`p:nth-child(n)`

Represents every `<p>` element in a group of siblings. This selects the same elements as a simple p selector (although with a higher specificity).

`p:nth-child(1) or p:nth-child(0n+1)`

Represents every `<p>` that is the first element in a group of siblings. This is the same as the :first-child selector (and has the same specificity).

`p:nth-child(n+8):nth-child(-n+15)`

Represents the eighth through the fifteenth `<p>` elements of a group of siblings.

## Container Query
> This is an early stage specification

[Details](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Container_Queries)
