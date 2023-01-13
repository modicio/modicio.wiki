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

Therefore, to correctly model semantic *partOf* relationships, modicio enables compositions since version **tba**.

You should always use compositions, if a relationship that can not be separated without killing one of its members is modeled. For example, if a *Project* contains *Milestones*, this should be modeled as a composition, because if a *Project* instance is deleted, all its *Milestone* instances should be deleted as well. On the other side, it would make no sense for a *Milestone* to exist with out a *Project*.

You should use normal associations, if both members of the relationship can be removed without having structural impact on the other. For example, if a *Project* has a responsible *Employee*, then no composition must be used, because a *Project* instance should continue to live if the *Employee* is removed (maybe another *Employee* takes over). On the other side, if a *Project* is removed, the *Employee* should just continue to exist.

## How Compositions Behave



## Example Model
