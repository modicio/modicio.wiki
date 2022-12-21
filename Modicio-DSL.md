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

## Compartment DSL