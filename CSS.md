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

> nth-type pseudo classes takes a single argument that describes a pattern for matching element indices in a list of siblings. Element indices are 1-based.

[Details](https://developer.mozilla.org/en-US/docs/Web/CSS/:nth-child)

## Container Query
> This is an early stage specification

[Details](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Container_Queries)
