# icarMetaDataResource
[Link to JSON Schema Source](./../blob/master/Release%20Candidate%20Messages/icarMetaDataResource.json)

The ICAR ADE MetaData Resource is intended to be used as a sub-component in all "resources".
Its properties are based on [Dublin Core](https://www.dublincore.org/specifications/) elements.

| Property | Required | Data Type | Description | Format or values |
|---|---|---|---|---|
| source | * | string | The original source system for the resource. |   |
| modified | * | icarDateTime | The date of last modification/update of the resource.  | ISO Date Time |
| created |   | icarDateTime | The date the resource was first created. | ISO Date Time |
| creator |   | string | Identification of the creator of the resource |   |
| validFrom |   | icarDateTime | Start date and time from which the resource is valid. | ISO Date Time |
| validTo |   | icarDateTime | If specified, last date and time at which the resource is valid. | ISO Date Time |
