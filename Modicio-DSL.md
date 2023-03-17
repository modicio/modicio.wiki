# Modicio DSL / Metamodel Specification

The modicio framework uses a JSON based DSL to serialise models and instance compartments using the same format. The DSL is not defined by a formal grammar yet but specified by the following textual description.

## Notation

* every modicio model is a valid JSON
* values in ``CAPITALS`` denote terminals of the given type
* ``ID`` denotes terminals expressing a string name literal (Xtext terminal)
* placeholders (e.g. ``Class`` or ``Parent Relation Rule``) describe the sub-model they stand for and are defined later on

## Model DSL

The model DSL is used to represent standalone models and models used inside the compartment DSL.

### Model

A model is defined by the root model block and the model itself contains an array of model elements of class type.

```json
{
  "model": [
    "Class"
  ]
}
```

### Class

A model element of class type is defined by the following schema:

```json
{
  "name": "name",
  "template": "BOOLEAN",
  "timeDescriptor": "Time Descriptor"
  "childOf": [
    "Parent Relation Rule"
  ],
  "associations": [
    "Association Relation Rule"
  ],
  "attributes": [
    "Attribute Rule"
  ],
  "values": [
    "Concrete Value Rule"
  ],
  "compositions": {
    "children": ["Class"],
    "roles": ["CompositionRole"]
  },
  "plugins": [
    "Plugin"
  ]
}
```

* **name** is a string of the format "IDENTITY:CLASS_NAME"
  * where IDENTITY is #, $ or ID depending on the context
  * where CLASS_NAME is ID

#### Parent Relation Rule

is a string of the format ``id:identity:target``
* where ``id`` is the technical unique rule identifier and is ID or empty
* where ``identity`` is the identity of the target class and is #, $ or ID
* where ``target``is the name of the target class and is ID

#### Association Relation Rule

is a string of the format ``id:relationName:target:multiplicity:slots``
* where ``id`` is the technical unique rule identifier and is ID or empty
* where ``relationName`` is ID
* where ``target`` is the exact class name of the class to associate
* where ``multiplicity`` contains an interval of the format ``Int | Int...Int | Int...* | *``
* where ``slots`` contains a list of slot specifications of the format ``comparator:variant`` separated by "."
   * where ``comparator``is ``= | > | <``
   * where ``variant``is the variantTime of the target

#### Attribute Rule

is a string of the format ``id:name:datatype:obligatory``
* where ``id`` is the technical unique rule identifier and is ID or empty
* where ``name`` is the name of the attribute and ID
* where ``datatype`` is "STRING", "NUMBER" or "DATETIME"
* where ``obligatory`` marks if the attribute must not be empty and is BOOLEAN

#### Concrete Value Rule

is a string of the format ``id:type:descriptor(value:final)``
* where ``id`` is the technical unique rule identifier and is ID or empty
* where ``type`` is "ATTRIBUTE" or "ASSOCIATION"
  * if "ATTRIBUTE": ``descriptor`` is the attribute name, ``value`` is the attribute value 
  * if "ASSOCIATION": ``descriptor`` is the relationName, ``value`` is the target instance of the format ``identity:name``
* where final is BOOLEAN and marks if the value can be overwritten or not

### Time Descriptor

is an optional object describing the TimeIdentity of the model element. If empty, a new TimeIdentity will be generated based on the time the model is loaded by modicio for the first time.

```json
{
  "variantTime": "variant time",
  "runningTime": "running time",
  "versionTime": "version time",
  "variantId": "variant id",
  "runningId": "running id",
  "versionId": "version id"
}
```

* where ``variantId`` is the unique identifier of the variant, typically a UUID
* where ``runningId`` is the unique identifier of the running version, typically a UUID
* where ``versionId`` is the unique identifier of the version, typically a UUID
* where ``...Time`` are the timestamps (millis UTC) in INT of the time the variant/running/version was created

### Plugin

> ⚡ Plugins are not yet supported by modicio 0.1.2 but are introduced as part of the planned *stable metamodel* release.

Plugins are optional extensions of the model e.g. specifications of constraint sets or behavior. A plugin is defined as follows:

```json
{
  "description": "STRING",
  "resolver": "STRING",
  "content": "STRING" 
}
```

* where ``description`` describes the plugin type as ID
* where ``resolver`` contains information how the ``content`` is processed
* where ``content`` contains the plugin values as STRING.

**Note that plugins are not processed by modicio itself but are just a facility to store additional ESI extensions depending on the domain specific usecase.**

Example:

```json
{
  "description": "constraint spec",
  "resolver": "de.tud.EMF_DSL:v1.0",
  "content": "this.name.length > 5" 
}
```

### Compositions

> ⚡ Compositions are not yet supported by modicio 0.1.2 but are introduced as part of the planned *stable metamodel* release.

Compositions are optional parts of the model. They specify composite associations which are direct members of the class.
Compositions are sepcified by composite classes and composition roles. A composite class is a ``Class`` which can only be used in the composition scope, i.e., it is a private class. The ``CompositionRole`` defines a usage of such a private class, just like an association.

Note that the composite mechanism is recursive. However, each additional composition depth introduces (presumably) quadratic load on most instance operations working on a composite model. Therefore, we recommend two composition layers at most, which is suitable for most modelling patterns.

**Example on working with compositions are provided and explained on the [Model Compositions](https://github.com/modicio/modicio/wiki/Model-Compositions) page.**

**CompositionRole:**

```json
{
  "name": "STRING",
  "multiplicity": "STRING",
  "scope": "local | global",
  "element": "class name"
}
```

* ``name`` identifies the composition. Here, the name can be seen as the unique name of the collection containing the instances of the child model.
* ``multiplicity`` is a constraint defining how much elements of the child model can exist inside the parent model. Note that a multiplicity not containing the 0 case will lead to a weak validation error because no child will be initially created.
* ``scope`` is either ``local``or ``global``and specifies if the child is able to define outgoing associations not controlled by the root class. This is NOT validated at modelling time because of outer inheritance (see [Model Compositions](https://github.com/modicio/modicio/wiki/Model-Compositions) but at execution time. In short, "local" works as a barrier forbidding associations which do not target parts of the same ESI. 

* ``element`` specifies the child model class.

## Compartment DSL

A compartment or ESI consists of its model and instance data thus forming a clabject.

```json
{
  "definition": {
    "model": [
      "Class"
    ]
  }
  "configuration": [
    "Instance Tuple"
  ]
}
```

The model part is defined as the Model DSL definition. The only difference are obligatory rule ids in the compartment case. Note the general definition of ESI where the compartment contains only certain parts of the model used for instance self-representation. Modicio uses an ESI coverage depth of 0.

### Configuration

The configuration part contains the **Instance Tuples** representing the deep instance data.

#### Instance Tuple

An instance tuple is an array with **fixed ordering** of the following structure:

```json
[
  {
    "instanceId": "STRING",
    "instanceOf": "class name",
    "identity": "compartment identity"
  },
  ["Concrete Parent Relation"],
  ["Concrete Attribute"],
  ["Concrete Association"]
]
```

* where the first element is the instance description containing...
  * ``instanceId`` as the unique identifier of the instance, typically a UUID
  * ``instanceOf`` the ``name`` of the class this is the instance of
  * ``identity`` the compartment identity, typically a UUID

##### Concrete Parent Relation

```json
{
  "id": "INT",
  "instanceId": "instance id",
  "parentInstanceId": "parent instance id"
}
```

* where ``id`` is the technical unique identifier (🚑 removed in a future release)
* where ``instanceId`` is the instanceId of the container instance
* where ``parentInstanceId`` is the instanceId of the parent relation target (must be part of the ESI)  

##### Concrete Attribute

```json
{
  "id": "INT",
  "instanceId": "instance id",
  "key": "STRING",
  "value": "STRING",
  "isFinal": "BOOLEAN"
}
```

* where ``id`` is the technical unique identifier (🚑 removed in a future release)
* where ``instanceId`` is the instanceId of the container instance
* where ``key``is the attribute ``name``
* where ``value``is the user-assigned attribute value
* where ``isFinal`` specifies if this is a mutable of final field


##### Concrete Association

```json
{
  "id": "INT",
  "byRelation": "STRING"
  "instanceId": "instance id",
  "targetInstanceId": "target instance id",
  "isFinal": "BOOLEAN"
}
```
* where ``id`` is the technical unique identifier (🚑 removed in a future release)
* where ``byRelation`` is the ``relationName`` specified by the corresponding rule
* where ``instanceId`` is the instanceId of the container instance
* where ``targetInstanceId`` is the ``instanceId`` of the root element of the target ESI
* where ``isFinal`` specifies if this is a mutable of final association value

##### Concrete Composite Object 

> 🚑 TODO