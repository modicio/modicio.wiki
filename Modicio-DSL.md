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


## Compartment DSL