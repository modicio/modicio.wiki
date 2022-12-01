# Modicio DSL / Metamodel Specification

The modicio framework uses a JSON based DSL to serialise models and instance compartments using the same format. The DSL is not defined by a formal grammar yet but specified by the following textual description.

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
  "name": "STRING",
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


## Compartment DSL