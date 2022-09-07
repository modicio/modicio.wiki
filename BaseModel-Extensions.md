## When and How to use BaseModels

The ``BaseModel`` is an abstract class part of the codi-native framework, and especially an explicit part of the Fragment type-hierarchy.

A BaseModel is used as a template-class to specify constant model Fragment with custom functionality.
The followin example shows a BaseModel called NamedElement. As you see there, the implementation must provide all Rules of the constant model as class members: 

```Scala
class NamedElement extends BaseModel(
    name = "NamedElement", 
    identity = Fragment.REFERENCE_IDENTITY, 
    isTemplate = true){
  
  private val attributes: Set[AttributeRule] = Set(
      AttributeRule.create(name = "Title", datatype = "String", nonEmpty = true)
    )

  override def onModelChange(): Future[Unit] = {
    Future.successful()
  }

  override def getAttributeRules: Set[AttributeRule] = attributes

  override def getAssociationRules: Set[AssociationRule] = Set()

  override def getConstraintRules: Set[ConstraintRule] = Set()

  override def getBehaviourRules: Set[BehaviourRule] = Set()

  override def getConcreteValues: Set[ConcreteValue] = Set()

}
```

In the constructor of the NamedElement, the values ``name``, ``identity`` and ``isTemplate`` must be specified as constant values. The name is the name of the Fragment, the identity must be set to REFERENCE_IDENTITY (except you now exactly what you are doing) and isTemplate holds the flag if this Fragment is abstract or instantiable.

If autoID in Rule is disabled, make sure to provide unique ids to the hard-coded Rules. See the Getting-Started Guide for more information.