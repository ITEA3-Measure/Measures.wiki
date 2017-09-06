## Overview
The Weighted Class Complexity (WCC) metric measures the quality of code design and its maintainability. This metric is based on CC and adds the cognitive weights of attributes of each class to compute the cognitive weight of a class. Then to compute the full code weight, WCC adds the weight of each class. 

[![WCC.png](https://s26.postimg.org/d2nydl54p/WCC.png)](https://postimg.org/image/8gru58jlh/)

## Measure Architecture
### Type : Derived Measure
### Data Model
* value : Integer

### Scope
* Property1 : The link of the SVN repository of the java project
* Property2 : The login of the SVN repository
* Property3 : The password associated to the login
### Depenpendency
ClassComplexity metric

## Algorithmes
The implementation of that measure computes the cognitive weight of a Java project by adding the sum of the cognitive weight of each attribute of each class to the cognitive weight of the classComplexity measure result (sum of the cognitive weight of each method of each class).
In order to compute the cognitive weight of an attribute, we focus on the type of the attribute. As shown in the pseudocode below, each type is associated with a weight (a number) and thus all these weights are summed. Therefore, we add the weights of all attributes to have the attributes cognitive weight of a class. finally, the attributes weight is summed with the cognitive weight of the methods computing by the ClassComplexity measure.

```
AttributeCognitiveWeight(attributes attSet, integer weight): 
	For each attribute A of attSet
		If A is primitive type:
			weight=1
                else If A is List<primitive> type:
		        weight=weight+2
                else If A is object type:
		        weight=weight+3
                else If A is List<object> type:
		        weight=weight+5
                else If A is other type:
		        weight=weight+4
                else If A is List<other> type:
		        weight=weight+6

	        End If
        End For
End
```
### Execution result
The result of the WeightedClassComplexity measure is the number representing the cognitive weight of the project, in other terms, it returns the sum of the weight of each attribute of each class and add to this weight the result of the classComplexitymeasure of the project provided as the scope parameter. 
