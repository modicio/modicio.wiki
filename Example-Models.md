## ConnectionInterfaces and Slots

💡 **Please note before using the following models!**

In modicio, associations are modelled using association rules. An association rule has an id, a relation name, a target model class, a multiplicity and multiple variant slots. Please see the [modicio DSL](https://github.com/modicio/modicio/wiki/Modicio-DSL) section for more information on that.

As mentioned there, the variant slot always refers to a variant timestamp. However, modicio allows non-timed input models which do not specify time identities. Instead, the time identity is assigned during first model load (possibly at first system start). If such a non-timed model is used, the model can not specify variant slots because no variant times are known yet. In this case, your programm logic or user must add the variant slots manually before using the model for the first time, otherwise, association rules are inactive.

To avoid that, timed models can be used including all variant slots (maybe from creation time). If it makes any sense, the initial variant timestamps could also be initialised to 0 marking 0 milliseconds after UTC root as first variant time.

Time first example will point this out explicitely.

## Non-Timed Minimal Project Example

Because this model is not timed i.e., contains no time identities, also no variant slots can be specified.

You can see this becase the association rule ends with a ":" indicating that the slots value is missing. Timed models e.g. the one following have time identities and slots. There, the association rule ends with the slot timestamp.

```json
"associations": [
   "2f83a90d-c8a8-4924-943b-afe8f6e05020:hasPart:Todo:*:"
]
```

```json
{
    "model": [
        {
            "name": "Todo:#",
            "template": false,
            "childOf": [],
            "associations": [],
            "attributes": [
                "0eaf0ca7-b01e-4e78-be3d-8c680e012c60:Content:STRING:false",
                "80a91e16-0a73-442a-8ebb-3f323f391724:Title:STRING:true",
                "a70b79fa-b582-4c3c-b7b5-f03b5fa1c010:State:BOOLEAN:false"
            ],
            "values": []
        },
        {
            "name": "Project:#",
            "template": false,
            "childOf": [],
            "associations": [
                "2f83a90d-c8a8-4924-943b-afe8f6e05020:hasPart:Todo:*:"
            ],
            "attributes": [
                "4039869d-2c35-4e32-873f-bc3c76612c4a:Deadline:DATETIME:false",
                "5dde7c4b-20c4-4c0e-b5a6-f18b47b45b0a:Title:STRING:true",
                "e0966562-66dd-4f15-b5e5-06f06b88db64:Responsible:STRING:true"
            ],
            "values": []
        }
    ]
}
```

## Minimal Project Example

```json
{
    "model": [
        {
            "name": "Todo:#",
            "template": false,
            "timeDescriptor": {
                "variantTime": 1667077496602,
                "runningTime": 1667077496597,
                "versionTime": 1667077496596,
                "variantId": "24c42755-5ef0-4e74-9700-f5d7e1ee210f",
                "runningId": "95019730-05a7-499e-9787-5503355745bd",
                "versionId": "ff5d75d2-5b7f-4c32-91dd-100aeba53ab4"
            },
            "childOf": [],
            "associations": [],
            "attributes": [
                "0eaf0ca7-b01e-4e78-be3d-8c680e012c60:Content:STRING:false",
                "80a91e16-0a73-442a-8ebb-3f323f391724:Title:STRING:true",
                "a70b79fa-b582-4c3c-b7b5-f03b5fa1c010:State:BOOLEAN:false"
            ],
            "values": []
        },
        {
            "name": "Project:#",
            "template": false,
            "timeDescriptor": {
                "variantTime": 1667077496602,
                "runningTime": 1667077496597,
                "versionTime": 1667077496596,
                "variantId": "24c42755-5ef0-4e74-9700-f5d7e1ee210f",
                "runningId": "95019730-05a7-499e-9787-5503355745bd",
                "versionId": "f1af66b2-699b-4b6e-8a7b-0050bd19ebbc"
            },
            "childOf": [],
            "associations": [
                "2f83a90d-c8a8-4924-943b-afe8f6e05020:hasPart:Todo:*:1667077496602"
            ],
            "attributes": [
                "4039869d-2c35-4e32-873f-bc3c76612c4a:Deadline:DATETIME:false",
                "5dde7c4b-20c4-4c0e-b5a6-f18b47b45b0a:Title:STRING:true",
                "e0966562-66dd-4f15-b5e5-06f06b88db64:Responsible:STRING:true"
            ],
            "values": []
        }
    ]
}
```

## Non-Timed Extended Project Example

```json
{
    "model": [
        {
            "name": "NamedElement:#",
            "template": true,
            "childOf": [
                "1577b250-c98e-4903-9e81-1edde05f8c52:#:ROOT"
            ],
            "associations": [],
            "attributes": [],
            "values": []
        },
        {
            "name": "Todo:#",
            "template": false,
            "childOf": [
                "13f2dfa7-b35c-4532-aa96-491242ad4b04:#:ProjectItem"
            ],
            "associations": [],
            "attributes": [
                "50ebdcbb-2a95-47c1-9591-a915cef1fb8b:Content:STRING:false",
                "e9e7e683-6bfe-403a-b458-4e81df572730:State:BOOLEAN:false"
            ],
            "values": []
        },
        {
            "name": "Project:#",
            "template": false,
            "childOf": [
                "3f02a965-a952-475b-9198-5749aa15cb1c:#:NamedElement"
            ],
            "associations": [
                "db40fa92-8d9f-44d6-b041-85fa5c2c686d:hasPart:ProjectItem:*:"
            ],
            "attributes": [
                "aec1b32a-f24b-4122-946a-a60736df13e8:Responsible:STRING:true",
                "d6d24313-dd4c-4e69-889a-4b6ee40b48ca:Deadline:DATETIME:false"
            ],
            "values": []
        },
        {
            "name": "ProjectItem:#",
            "template": true,
            "childOf": [
                "dea77ee4-8669-41c6-80ae-6362e7d9dc29:#:NamedElement"
            ],
            "associations": [
                "ea5fb2ea-8a93-4abe-843c-9cd61aa9caf5:partOf:Project:1:"
            ],
            "attributes": [
                "da448389-4a01-4820-9bf2-a638318d4619:Title:STRING:true"
            ],
            "values": []
        }
    ]
}
```

## Extended Project Example

```json
{
    "model": [
        {
            "name": "NamedElement:#",
            "template": true,
            "timeDescriptor": {
                "variantTime": 1667077219155,
                "runningTime": 1667077219153,
                "versionTime": 1667077219149,
                "variantId": "beb0f8f2-e0d0-4700-b728-a302dea5b169",
                "runningId": "d33e5458-9a2b-4b29-87a7-d9403dac4f03",
                "versionId": "68a93a1e-41a7-4cfa-a476-c9b7e72d68a3"
            },
            "childOf": [
                "1577b250-c98e-4903-9e81-1edde05f8c52:#:ROOT"
            ],
            "associations": [],
            "attributes": [],
            "values": []
        },
        {
            "name": "Todo:#",
            "template": false,
            "timeDescriptor": {
                "variantTime": 1667077219155,
                "runningTime": 1667077219153,
                "versionTime": 1667077219150,
                "variantId": "beb0f8f2-e0d0-4700-b728-a302dea5b169",
                "runningId": "d33e5458-9a2b-4b29-87a7-d9403dac4f03",
                "versionId": "7f21f120-a1fc-48b6-bf3b-a5290417452a"
            },
            "childOf": [
                "13f2dfa7-b35c-4532-aa96-491242ad4b04:#:ProjectItem"
            ],
            "associations": [],
            "attributes": [
                "50ebdcbb-2a95-47c1-9591-a915cef1fb8b:Content:STRING:false",
                "e9e7e683-6bfe-403a-b458-4e81df572730:State:BOOLEAN:false"
            ],
            "values": []
        },
        {
            "name": "Project:#",
            "template": false,
            "timeDescriptor": {
                "variantTime": 1667077219155,
                "runningTime": 1667077219153,
                "versionTime": 1667077219150,
                "variantId": "beb0f8f2-e0d0-4700-b728-a302dea5b169",
                "runningId": "d33e5458-9a2b-4b29-87a7-d9403dac4f03",
                "versionId": "7d8ec6cb-afd9-4fa9-ba5c-94239b8d2b21"
            },
            "childOf": [
                "3f02a965-a952-475b-9198-5749aa15cb1c:#:NamedElement"
            ],
            "associations": [
                "db40fa92-8d9f-44d6-b041-85fa5c2c686d:hasPart:ProjectItem:*:1667077219155"
            ],
            "attributes": [
                "aec1b32a-f24b-4122-946a-a60736df13e8:Responsible:STRING:true",
                "d6d24313-dd4c-4e69-889a-4b6ee40b48ca:Deadline:DATETIME:false"
            ],
            "values": []
        },
        {
            "name": "ProjectItem:#",
            "template": true,
            "timeDescriptor": {
                "variantTime": 1667077219155,
                "runningTime": 1667077219153,
                "versionTime": 1667077219149,
                "variantId": "beb0f8f2-e0d0-4700-b728-a302dea5b169",
                "runningId": "d33e5458-9a2b-4b29-87a7-d9403dac4f03",
                "versionId": "a63f6831-fba5-4964-a6d3-86951e33aed0"
            },
            "childOf": [
                "dea77ee4-8669-41c6-80ae-6362e7d9dc29:#:NamedElement"
            ],
            "associations": [
                "ea5fb2ea-8a93-4abe-843c-9cd61aa9caf5:partOf:Project:1:"
            ],
            "attributes": [
                "da448389-4a01-4820-9bf2-a638318d4619:Title:STRING:true"
            ],
            "values": []
        }
    ]
}
```