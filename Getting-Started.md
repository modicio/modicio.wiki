> 🚑 **Deprecated - no longer part of modicio. Modicio can be used directly from Java, doc is coming.**

## General Notes

> 📦 modicio is developed in Scala and used as a direct JAR dependecy by other projects. The future roadmap is to make modicio available as an SBT maven package. The compiled JAR is not explicetly tested with any Java environment, but usage may be possible.

> 🚀 A further goal is to release modicio in parallel as a direct port in other languages such as Python and C#. **An experimental Java port is available!** If you are interested in creating such a port, feel free to contact the modicio team by creating an issue and we are going to provide support and repository access.



## Using modicio in your Project

As of right now, modicio can only be build from sources. 

**Directly use the compiled dist package** by going to the CI log of the repository [here](https://github.com/modicio/modicio/actions). On this page, click on the top-most successful CI run. The ``dist`` package is provided as an artifact that can be downloaded as ZIP. The unpacked archive contains the current modicio build as a JAR that can be used directly. Alternatively, the compiled .class files are available as well.

**Compile modicio yourself** by cloning this repository. You need SBT (Scala build system) and a recent JDK (we recommend OpenJDK 14+) installed and working on your system. In the toplevel directory where the build.sbt and README is located, execute ``sbt package``. Afterwards the build artifacts and the compiled JAR is located in the generated ``target/`` folder.

### Java Usage ☕ 

Modicio is maintained in Scala and we recommend Scala as target language for modicio based applications. However, we integrated Java support directly in our main framework repository. 

By this, you can use modicio in Java nearly the same way as you would in Scala. To point out hints and differences, take a look at the dedicated [Java Integration](https://github.com/modicio/modicio/wiki/Java-Integration) page.

## Basic Setup

**Most of the following functionality is documented as part of the [modicio package documentation](https://modicio.github.io/modicio-docs/)**

Before modicio workflows can be used, certain objects need to be initialised and prepared. In this context, the ``Registry`` plays the most central role because it represents a modicio workspace. If ``SimpleMapRegistry`` is used (no true persistance) only one registry object must exist per workspace. It is recommended to store the setup state in a Singleton or static context to make it available during workflow execution.

```scala
//Here we use the default framework placeholder-verifiers which let everything pass
val modelVerifier = new SimpleModelVerifier()
val definitionVerifier = new SimpleDefinitionVerifier()

//The TypeFactory which is later used to create new Fragments:
val typeFactory = new TypeFactory(definitionVerifier, modelVerifier)

//The InstanceFactory to instantiate Fragment-hierarchies:
val instanceFactory = new InstanceFactory(definitionVerifier, modelVerifier)

//Rules do now generate their own UUIDs:
Rule.enableAutoID()

//The registry instance represents the workspace of our runtime model.
//Multiple registries can be used for parallel runtime models with different purposes.
//Here, we use the SimpleMapRegistry which simulates persistence but stores only until application shutdown:
val registry = new SimpleMapRegistry(typeFactory, instanceFactory))

//We have to add the registry to our factories:
typeFactory.setRegistry(registry)
instanceFactory.setRegistry(registry)
```

After the above setup, the model and instance store are empty (At least if no persistence-enabled Registry extension is used). In some cases, an intial model should be loaded on system start to leverage the modelling workload at runtime. The code below shows how such an initial model is loaded from a file. Some examples for initial model definitions are provided in our [example collection](https://github.com/modicio/modicio/wiki/Example-Models).

Note that his is an async operation. While you execute this function, no other model modifications must take place.

```scala
def applyInitialModel(/*any arguments*/): Future[Unit] = {

  //Load the initial model file and print its content to debug:
  val source = Source.fromFile("resources/model_file.json")
  val fileContents = source.getLines.mkString
  println(fileContents)
  source.close()

  //Parse and transform the inital input to a model representation
  //The model contents are added to the registry workspace automatically and are available later on
  //The NativeInput... can be used as long as the model file matches our native_language specification
  //Custom Transformator trait implementations are required otherwise
  val initialInput: NativeInput = NativeInputParser.parse(fileContents)
  val transformator: NativeInputTransformator = new NativeInputTransformator(registry, definitionVerifier, modelVerifier)

  //Complete the async setup. See further doc to assure the right execution order!
  for{
    //... any other async setup operation (*1) 
     _ <- transformator.extendModel(initialInput)
  } yield Future.successful()
}
```

The last part of the code snippet is a for-comprehension, which basically executes a block of async operations in linear order. One operation is to extend the registry whith the provided input model. However, this becomes a bit difficult if BaseModels are used. The snipped below shows a BaseModel initialisation which could also be added in the for block. Here, it must be taken care that the order is correct. If the loaded model requires a certain BaseModel to exist, it must be loaded before. If for some reason (absolutely not recommended) a BaseModel is dependend on an initial dynamic model, the order must be changed.

```scala
//(*1) Add a BaseModel as part of the initial setup
_ <- new NamedElement().setup(registry, definitionVerifier)
```

To understand the usage of BaseModels, please check the BaseModel class documentation in the ScalaDoc (referenced in the repository readme), the BaseModel wiki [here](https://github.com/modicio/modicio/wiki/BaseModel-Extensions) or check the [modicio-insights](https://github.com/modicio/modicio-insights) project. There, an extended setup is performed in [RegistryProvider.scala](https://github.com/modicio/modicio-insights/blob/main/app/env/RegistryProvider.scala).

## Usecases by Example

> 💡 Note that most of the following calls are returning a Future. This means they are processed asynchronously. You must await the Future in your respective context or chain calls to the returning future. See the modicio-insights example project for those code-snippets in context.

**Most of the following functionality is documented as part of the [modicio core package documentation](https://modicio.github.io/modicio-docs/)**.

The usage of **ConcreteValues** and **Singleton-Instances** are documented on their separate respective wiki page.

### Add Type-Fragment

Adding a type i.e. a Fragment is done by using the TypeFactory and the
newType() factory method. The returned Fragment must the be added to the registry and is
persisted asynchronously.

```scala
val typeName = "Todo"
val isTemplate = false

val newType = typeFactory.newType(typeName, Fragment.REFERENCE_IDENTITY, isTemplate)

registry.setType(newType) map (_ => println("New fragment added"))
```

### Edit Type-Fragment

Editing a type with existing instances or editing a type without instances does not make a difference, because the types (Fragment-hierarchies) are owned by the instance and are transcendent in consequence. If a type is edited, always the reference identity of it is target for changes.
If an instantiated type, which provides the same interface, is edited, an exception is thrown.
Editing a type corresponds to editing a Fragment and can be divided in the operations: add attribute; remove attribute; add association; remove association; add extension; remove extension.

Each operation can be performed by simple method calls using the framework.

#### Add AttributeRule

```scala
val attributeName = "Title"
val datatype = "String"
val nonEmpty = true

//Here, we use not the constructor but a creator method instead:
val newRule = AttributeRule.create(attributeName, datatype, nonEmpty)

//Get the Fragment to edit from the registry
registry.getType("Todo", Fragment.REFERENCE_IDENTITY) flatMap (typeOption =>

  //Unfold the Fragment, not required if no special verification is applied
  typeOption.get.unfold() map (typeHandle => {
    //Actually add the new Rule
    typeHandle.applyRule(newRule)
    typeHandle.commit //optional in SimpleRegistry mode
    println("Rule added successfully")
}))
```

#### Add AssociationRule

```scala
val linkName = "partOf"
val targetName = "Project"
val multiplicity = "*"

//Here, we use not the constructor but a creator method instead:
val newRule = AssociationRule.create(linkName, targetName, multiplicity)

//Get the Fragment to edit from the registry
registry.getType("Todo", Fragment.REFERENCE_IDENTITY) flatMap (typeOption =>

  //Unfold the Fragment, not required if no special verification is applied
  typeOption.get.unfold() map (typeHandle => {
    typeHandle.applyRule(newRule)
    typeHandle.commit //optional in SimpleRegistry mode
    println("Rule added successfully")
}))
```
#### Add ExtensionRule

```scala
val parentName = "Collectible"

//Here, we use not the constructor but a creator method instead:
val newRule = ExtensionRule.create(parentName, Fragment.REFERENCE_IDENTITY)

//Get the Fragment to edit from the registry
registry.getType("Todo", Fragment.REFERENCE_IDENTITY) flatMap (typeOption =>

  //Unfold the Fragment, not required if no special verification is applied
  typeOption.get.unfold() map (typeHandle => {
    typeHandle.applyRule(newRule)
    typeHandle.commit //optional in SimpleRegistry mode
    println("Rule added successfully")
}))
```

#### Remove Attribute/Association/ExtensionRule/ConcreteValue

```scala
val ruleId = someRule.id

//Get the Fragment to edit from the registry
registry.getType("Todo", Fragment.REFERENCE_IDENTITY) flatMap (typeOption => {

  //Unfold the Fragment, not required if no special verification is applied
  typeOption.get.unfold() map (typeHandle => {
    typeHandle.removeRule(ruleId)
    typeHandle.commit //optional in SimpleRegistry mode
    println("Rule removed successfully")
  })
})
```

### Instance Handling

#### Add Instance

Note that Instance operations also are mostly async. For example the newInstance can only be used after the async newInstance() call is finalised.

```scala
//Specify the Fragment-Name of the new Instance
//The whole type-hierarchy will be instantiated
//The Fragment must hold isTemplate=false
val ofType = "Todo"

instanceFactory.newInstance(ofType) map (instance => 
  println("Instance created successfully))
```

#### Get Instances

As of right now, you can only access an Instance by its id as shown in the other examples or get all Instances of a certain Fragment via its name:

```scala
val typeName = "Todo"

registry.getAll(typeName) map (deepInstances => {
  println("Got a Seq of DeepInstances")
}
```

> 🚑 Future versions should support filter operations to access Instances.

However, the client could manage an index table with instanceIds in their custom implementation aside from the framework.

#### Instance Operations

A detailed documentation of all Instance operations can be found [here](https://modicio.github.io/modicio-docs/modicio/codi/DeepInstance.html). Note that you can click on the method-cards in the ui-viewer.

#### Edit Instance Attributes

```scala
val instanceId = "SomeInstanceID"
val attributeName = "Title"
val newValue = "Thesis"

registry.get(instanceId) flatMap (instanceOption =>
  instanceOption.get.unfold() map (deepInstance => {
    deepInstance.assignDeepValue(attributeName, newValue)
    deepInstance.commit
    println("Attribute value updated")
}))
```

#### Edit Instance Associations

##### Add Association

> 💡 In the following example, we expect to have only the instanceIDs of both instances to associate given a relation.

```scala
val aInstanceId = "InstanceIDofA"
val bInstanceId = "InstanceIDofB"

val associateAsType = "SomePolymorphTypeOfB"
val relation = "SomeAssociationName"

(for {
    aInstanceOption <- registry.get(aInstanceId)
    bInstanceOption <- registry.get(bInstanceId)
    aInstance <- aInstanceOption.get.unfold()
    bInstance <- bInstanceOption.get.unfold()
  } yield (aInstance, bInstance)).map(res => {
    val (aInstance, bInstance) = res
    aInstance.associate(bInstance, associateAsType, relation)
    aInstance.commit
    println("Association added")
  })
})
```

If both instances are known and unfolded from the start, this can be quite simple instead:

```scala
val associateAsType = "SomePolymorphTypeOfB"
val relation = "SomeAssociationName"

aInstance.associate(bInstance, associateAsType, relation)
aInstance.commit
println("Association added")
```

##### Delete Association

Here, we again expect the instance to be known and unfolded.

```scala
//associationId is fetched from aInstance beforehand

aInstance.removeAssociation(associationId)
aInstance.commit
println("Association removed")
```