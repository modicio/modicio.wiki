## Concrete Value Specification (Model-Space)

> Supported since release 0.1.2

ConcreteValues or short Values respresent concrete instance information of a clabject implemented as a Fragment. They restrict the degrees of freedom of a model-element and derived user-space instances. ConcreteValues can be managed in model-space at runtime or be part of the initial application model.

### native-language Representation

Examples taken from car-example of the example-models wiki show the DSL format of ConcreteValues for attributes and associations/links:

``":ATTRIBUTE:location(Germany:true)"`` sets the value of an attribute called "location" to "Germany". The flag ``true`` represents a final realisation. This reduces the degrees of freedom by one.


``":LINK:producedBy($:VW:true)"`` sets the value of a link with the relationName "producedBy" to the target "$:VW". The "$" represents the singleton-object identity. A ConcreteLink should always point to an exisitng singleton-object. The flag ``true`` represents a final realisation. This reduces the degrees of freedom by one, if the concretised link has a finite int multiplicity.

### Framework Usecase

codi-native handles ConcreteValue specifications exactly like handling Rules. ConcreteValue also extends Rule. For a full technical interface, check the reference documentation linked in [HOME](https://github.com/modicio/codi-native/wiki).

```scala
val isFinal = "true"
val valueType = "ATTRIBUTE"
val valueName = "location"
val content = "Germany"

registry.getType(name, identity) flatMap (typeOption =>
  typeOption.get.unfold() map (typeHandle => {
      val newRule = ConcreteValue.create(valueType, valueName, (content + ":" + isFinal).split(":"))  
      typeHandle.applyRule(newRule)   
  }))
```

Note that the third argument of the create() method requires a Seq[String] of values. In case of a "LINK", the seq has three elements tarting with the singleton-identity.

Deletion of ConcreteValues works via the same method as deleting Rules.

### Singleton Instances

If a Fragment has no remaining degrees of freedom because every type-rule is fulfilled by ConcreteValues, a Singleton-Instance can be derived. See [the respective wiki page](https://github.com/modicio/codi-native/wiki/Singleton-Instances) for more information.
