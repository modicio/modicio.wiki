## Status of Testing

### Rules

| Test | Status |
|---|---|
| An AssociationRule should be correctly constructed from a (native value) DSL string with empty id | working |
| An ExtensionRule should be correctly constructed from a (native value) DSL string with empty id | working |
| A Rule should be correctly constructed from a (native value) DSL string with empty id | working |
| A Rule should be correctly evaluate a predefined id | working |
| A Rule should be correctly using autoId if enabled | working |

### Deep Instance

| Test | Status |
|---|---|
| DeepInstance.associate() should create correct AssociationData if a matching Slot is found | working |
| DeepInstance.associate() should fail if no matching Slot is found by targetName | working |
| DeepInstance.assignValue() should change the value of the correspondent key | working |
| DeepInstance.assignDeepValue() should change the value of the correspondent key of the parent | working |
| Creating a new DeepInstance should increment the running time of the model | working |
| Creating a new DeepInstance should not increment the running time of an older deepInstance | working |
| A DeepInstance edit should not change the timeIdentity | working |
| Incrementing the variant should not change timeIdentity of existing DeepInstances | working |

### Model Modification

| Test | Status |
|---|---|
| A new type should be correctly addable to the model | working |
| A type should be correctly removable from the model | working |
| An AssociationRule should be correctly addable to a model | working |
| An AssociationRule should be correctly removable from a model | working |
| A ParentRelationRule should be correctly addable to a model | working |
| A ParentRelationRule should be correctly removable from a model | working |
| An AttributeRule should be correctly addable to a model | working |
| An AttributeRule should be correctly removable from a model | working |

### Native Input Transformer

| Test | Status |
|---|---|
| The NativeInputTransformer should load the input model and extend the registry | working |