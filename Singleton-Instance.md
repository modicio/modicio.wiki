## Singleton Instances (Model-Space)

In concept, singleton-instance is a model-space clabject with no degrees of freedom which lives inside the instance-space. However, the separation of spaces ralised by our implementation does not allow for a model-element to be both type-reference and instance. In consequence, singleton-instance are realised as explicitely marked common user-space instances on allowed to exist once and only allowed to exist for model-elements with no degrees of freedom.

If you have created a Fragment with no degrees of freedom, a singleton-instance does not exisit automatically, but you must trigger the creation once.

### Degrees of Freedom

The below DSL example (simplified, no version/variant identifiers) shows a part of the car-example model:

```JSON
{
  "model": [
    {
      "name": "#:Manufacturer",
      "template": true,
      "childOf": [
        ":#:NamedElement"
      ],
      "associations": [],
      "attributes": [
        ":location:String:true",
        ":title:String:true"
      ],
      "values": []
    },
    {
      "name": "#:VW",
      "template": false,
      "childOf": [
        ":#:Manufacturer"
      ],
      "associations": [],
      "attributes": [],
      "values": [
        ":ATTRIBUTE:location(Germany:true)",
        ":ATTRIBUTE:title(Volkswagen:true)"
      ]
    }
  ]
}
``` 

In this example, Manufacturer specifies two attributes, no links and no extensions. In cosequence, it posesses two degrees of freedom (DoF) and is just a normal Fragment living in the model-space. VW on the other hand, derives the two DoFs from Manufacturer but adds no new DoFs. Instead, VW specifies two final ConcreteValues matching the DoFs of Manufacturer and thus reduces the overall DoFs of VW to zero.

With zero DoFs, VW is qualified to become a singleton-instance.

### Singleton Creation

A TypeHandle as commonly provided by the framework specifies the methods:
* ``def isConcrete: Boolean``
* ``hasSingleton: Future[Boolean]``
* ``hasSingletonRoot: Future[Boolean]``
* ``updateSingletonRoot(): Future[Any]``

> 💡 All those methods must be called on and unfolded TypeHandle only!

**isConcrete** returns true if the target model posesses zero DoFs and is qualified to create a singleton-instance. The singleton instance can then be created by calling **updateSingletonRoot** and awaiting the future. The singleton instance can the be accessed just like a default DeepInstance from the registry by the pseudo-instanceId provided by ``DeepInstance.deriveRootSingletonInstanceId(typeName: String)``.

Singleton-instance creation works following the model-user-space instantiation intorduced in our theoretical works and applied to create default user-space DeepInstances.

If a singleton-instance was created that way, the method **hasSingletonRoot** returns true.

#### Client-Dependent Safety Measures

The singleton-instance created by our implementation fulfills our concept, but needs a client-dependent solution for the issue of variability. 

Basically, if the model-element is changed after a singleton-instance was created, the singleton-instance remains unchanged and is thus outdated. In this case,  **updateSingletonRoot** can be called again to update the singleton. If the change however introduces a new DoF, the singleton-instance will be removed and links pointing to this instance will become invalid!

To avoid this, we recommend clients to forbid changes of model-elements i.e. TypeHandles which return ``true`` for **hasSingleton** meaning, that singleton-instances depend on the model-element, also if such an instance was created for a child.