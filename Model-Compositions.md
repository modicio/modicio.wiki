# Model Compositions

> ⚡ Compositions are not yet supported by modicio 0.1.2 but are introduced as part of the planned *stable metamodel* release.


Model compositions, or class compositions, to be more exact, are defined in the [modicio metamodel](https://github.com/modicio/modicio/wiki/Modicio-DSL) as class element members as follows:


Compositions are optional parts of the model. They specify composite associations which are direct members of the class.
Each composition contains a class itself and specifies a multiplicity and scoping mechanism as explained in the following. Note that the composite mechanism is recursive. However, each additional composition depth introduces (presumably) linear load on most instance operations working on a composite model. Therefore, we recommend two composition layers at most, which is suitable for most modelling patterns.

```json
{
  "name": "STRING",
  "multiplicity": "STRING",
  "scope": "local | global",
  "element": "Class"
}
```

* ``name`` identifies the composition. Here, the name can be seen as the unique name of the collection containing the instances of the child model.
* ``multiplicity`` is a constraint defining how much elements of the child model can exist inside the parent model. Note that a multiplicity not containing the 0 case will lead to a weak validation error because no child will be initially created.
* ``scope`` is either ``local``or ``global``and specifies if the child is able to define outgoing associations not controlled by the root class. This is NOT validated at modelling time because of outer inheritance but at runtime. In short, "local" works as a barrier forbidding associations which do not target parts of the same ESI. 

* ``element`` specifies the child model and is itself a full ``Class`` model.

## When to Use Composition

ESI when used without composition as initially introduced and formalized in Kegel23 (cite not available yet) can only model flat association structures. Because each ESI is independent by definition, ``partOf`` relationships can not be modeled semantically. This also leads to the problem that while an ESI is always self-retaining, associated ESI may get lost and thus the overall expressiveness of the model declines.

...

## How Compositions Behave

## Example Model
