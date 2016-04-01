#Branch explanation:

### Master:
The current accepted best solution

### CompleteBottomUpRings:
Implementation of the original RINGS algorithm with complete descendent counting in stead of only direct children counting when calculating k.

### GreaterThanOneMinusF:
Implementation of a variant of the RINGS algorithm, where finding k is done as follows:
sum(children of first k folders)/sum(total number of children) >= 1- f(k)


The only change from the original algorithm is ">= f(k)" has been changed to ">=1-f(k)"


