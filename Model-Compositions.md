# Model Compositions

> ⚡ Compositions are not yet supported by modicio 0.1.2 but are introduced as part of the planned *stable metamodel* release.


Model compositions, or class compositions, to be more exact, are defined in the [modicio metamodel](https://github.com/modicio/modicio/wiki/Modicio-DSL) as class element members as follows:


Compositions are optional parts of the model. They specify composite associations which are direct members of the class.
Compositions are sepcified by composite classes and composition roles. A composite class is a ``Class`` which can only be used in the composition scope, i.e., it is a private class. The ``CompositionRole`` defines a usage of such a private class, just like an association.

Note that the composite mechanism is recursive. However, each additional composition depth introduces (presumably) linear load on most instance operations working on a composite model. Therefore, we recommend two composition layers at most, which is suitable for most modelling patterns.

```json
"compositions": {
    "children": ["Class"],
    "roles": ["CompositionRole"]
  },
```

**CompositionRole:**

```json
{
  "name": "STRING",
  "multiplicity": "STRING",
  "scope": "local | global",
  "model": "class name"
}
```

* ``name`` identifies the composition. Here, the name can be seen as the unique name of the collection containing the instances of the child model.
* ``multiplicity`` is a constraint defining how much elements of the child model can exist inside the parent model. Note that a multiplicity not containing the 0 case will lead to a weak validation error because no child will be initially created.
* ``scope`` is either ``local``or ``global``and specifies if the child is able to define outgoing associations not controlled by the root class. This is NOT validated at modelling time because of outer inheritance but at runtime. In short, "local" works as a barrier forbidding associations which do not target parts of the same ESI. 

* ``model`` specifies the child model class name.

## When to Use Composition

ESI when used without composition as initially introduced and formalized in Kegel23 (cite not available yet) can only model flat association structures. Because each ESI is independent by definition, ``partOf`` relationships can not be modeled semantically. This also leads to the problem that while an ESI is always self-retaining, associated ESI may get lost and thus the overall expressiveness of the model declines.

Therefore, to correctly model semantic *partOf* relationships, modicio enables compositions since version **tba**.

You should always use compositions, if a relationship that can not be separated without killing one of its members is modeled. For example, if a *Project* contains *Sprints*, this should be modeled as a composition, because if a *Project* instance is deleted, all its *Sprint* instances should be deleted as well. On the other side, it would make no sense for a *Sprint* to exist with out a *Project*.

You should use normal associations, if both members of the relationship can be removed without having structural impact on the other. For example, if a *Project* has a responsible *Employee*, then no composition must be used, because a *Project* instance should continue to live if the *Employee* is removed (maybe another *Employee* takes over). On the other side, if a *Project* is removed, the *Employee* should just continue to exist.

## How Compositions Behave

Compositions form hierarchical structures. For example, a *Room* has *Windows*, and *Doors* and a *Window* has a *Frame* and a *Glass*. In consequence, each class model has a clear composition root, which is *Room* in this example. All *Window* and *Door* instances will therefore live inside the now structured composed ESI of a *Room*. *Glass* and *Frame* instances will live recursively in the *Window* and thus also inside *Room*. 

All composite ESI inside the root ESI form the roots *Composite Closure Set*. This set can be imagined like applying ``flatMap``on the tree structure. At this point, the composite mechanism is not cleanly recursive. While the root has a closure set and all children know their root and thus also the composite closure set, the composite closure set for all children is the same, no matter how deep the recursion is. An example will be provided in the next section.

The composite closure sets are important for specifying associations. The root can specify associations to all other ESI and be associated by all other ESI (given that a valid association rule exists). Composite instances can only associate to other ESI in the global scope, if their scope is set to ``global`` (and that of all parents as well). If the scope is set to ``local``, the composite ESI can only associate to instances of the composite closure set (however no matter their positions in the composite tree). On the other side, composite ESI can never be target of association relations from the global scope. In summary, the may point outside, but are invisible from the outside of the root ESI. **Note that this behavior can only be checked at execution time**. The reason are parent relations. While a model may be defined as a child class, it may extend another class from another scope which is only resolved during instantiation. (Such cross extension relations should be avoided though).

## Example Model

```json
{
    "model": [
        {
            "name": "#:Employee",
            "template": false,
            "childOf": [],
            "associations": [],
            "attributes": [
                ":Name:STRING:false",
                ":Position:STRING:true"
            ],
            "values": []
        },
        {
            "name": "#:Project",
            "template": false,
            "childOf": [],
            "associations": [
                ":hasPart:Todo:*:"
            ],
            "attributes": [
                ":Deadline:DATETIME:false",
                ":Title:STRING:true",
                ":Responsible:STRING:true"
            ],
            "values": [],
            "compositions": [
              "children": [
                 {
                   "name": "#:Project.Todo",
                   "template": false,
                   "childOf": [],
                   "associations": [
                     ":assignedTo:ProjectMembership:*:>0"
                   ],
                   "attributes": [
                      ":Content:STRING:false",
                      ":Title:STRING:true"
                   ],
                   "values": []
                 },
                 {
                   "name": "#:Project.ProjectMembership",
                   "template": false,
                   "childOf": [],
                   "associations": [
                     ":of:Employee:1:>0"
                   ],
                   "attributes": [],
                   "values": []
                 }
              ],
              "roles": [
                 {
                   "name": "TODOs",
                   "multiplicity": "*",
                   "scope": "global",
                   "model": "#:Project.Todo"
                 },
                 {
                   "name": "Members",
                   "multiplicity": "*",
                   "scope": "global",
                   "model": "#:Project:ProjectMembership",
                 }
               ]
            ]
        }
    ]
}
```

The example model shows a basic business scenario where the two top level (root) class elements are *Employee* and *Project*. *Project* contains the composite classes *ProjectMembership* and *Todo*. Let us start with the latter. A *Project* can have an arbitrary large number of *Todo* instances, accessible under the naming *TODOs*. The same goes for *ProjectMembership*. Instances of both classes can only exist inside *Project*.

Also shown in the example, composite models enable nice design patterns such as the membership here. Each *ProjectMembership* is associated to exactly one *Employee* instance from the global scope. *Todo* on the other hand specifies responsible *ProjectMemberships*. In consequence, only *Employees* which are members of the *Project* can be responsible for a *Todo*.

