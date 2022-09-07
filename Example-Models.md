## Car-Example

```json
{
  "model": [
    {
      "name": "#:Car",
      "template": true,
      "childOf": [],
      "associations": [
        ":producedBy:Manufacturer:1"
      ],
      "attributes": [
        ":isElectric:BOOLEAN:true",
        ":licensePlate:String:true"
      ],
      "values": []
    },
    {
      "name": "#:Manufacturer",
      "template": true,
      "childOf": [],
      "associations": [],
      "attributes": [
        ":location:String:true"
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
        ":ATTRIBUTE:location(Germany:true)"
      ]
    },
    {
      "name": "#:Bully",
      "template": false,
      "childOf": [
        ":#:Car"
      ],
      "associations": [],
      "attributes": [],
      "values": [
        ":ATTRIBUTE:isElectric(false:true)",
        ":LINK:producedBy($:VW:true)"
      ]
    }
  ]
}
```

## Example Project Domain Model

```json
{
  "model": [
    {
      "name": "#:NamedElement",
      "template": true,
      "childOf": [],
      "associations": [],
      "attributes": [
        ":Title:String:false"
      ],
      "values": []
    },
    {
      "name": "#:ProjectItem",
      "template": true,
      "childOf": [
        ":#:NamedElement"
      ],
      "associations": [
        ":partOf:Project:1"
      ],
      "attributes": [],
      "values": []
    },
    {
      "name": "#:Project",
      "template": false,
      "childOf": [
        ":#:NamedElement"
      ],
      "associations": [
        ":hasPart:ProjectItem:*"
      ],
      "attributes": [
        ":Responsible:STRING:true",
        ":Deadline:DATETIME:false"
      ],
      "values": []
    },
    {
      "name": "#:Todo",
      "template": false,
      "childOf": [
        ":#:ProjectItem"
      ],
      "associations": [],
      "attributes": [
        ":Content:STRING:false",
        ":State:BOOLEAN:false"
      ],
      "values": []
    }
  ]
}
```

## Example Project Domain Model (simplified)

```json
{
  "model": [
    {
      "name": "#:Project",
      "template": false,
      "childOf": [],
      "associations": [
        ":hasPart:Todo:*"
      ],
      "attributes": [
        ":Title:String:false"
        ":Responsible:STRING:true",
        ":Deadline:DATETIME:false"
      ],
      "values": []
    },
    {
      "name": "#:Todo",
      "template": false,
      "childOf": [],
      "associations": [
        ":partOf:Project:1"
      ],
      "attributes": [
        ":Title:String:false"
        ":Content:STRING:false",
        ":State:BOOLEAN:false"
      ],
      "values": []
    }
  ]
}
```

## Example Project Domain Model + BaseModel

This model can be loaded as an inital setup. It contains Todos which are child of ProjectItems. ProjectItems can be associated to Projects in an 1 to n relation. **Note that the model expects a prepared BaseModel called NamedElement**. This is the inital model used by the codi-insights starter project.

```json
{
  "model": [
    {
      "name": "#:ProjectItem",
      "template": true,
      "childOf": [
        ":#:NamedElement"
      ],
      "associations": [
        ":partOf:Project:1"
      ],
      "attributes": [],
      "values": []
    },
    {
      "name": "#:Project",
      "template": false,
      "childOf": [
        ":#:NamedElement"
      ],
      "associations": [
        ":hasPart:ProjectItem:*"
      ],
      "attributes": [
        ":Responsible:STRING:true",
        ":Deadline:DATETIME:false"
      ],
      "values": []
    },
    {
      "name": "#:Todo",
      "template": false,
      "childOf": [
        ":#:ProjectItem"
      ],
      "associations": [],
      "attributes": [
        ":Content:STRING:false",
        ":State:BOOLEAN:false"
      ],
      "values": []
    }
  ]
}
```