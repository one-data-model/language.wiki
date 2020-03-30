# Terminology

| ODM Definition | [OMA IPSO/LwM2M][lwm2m-spec]      |  [Open Connectivity Foundation (OCF)][ocf-spec]|
| -------------  | ------------------- |------------------- |
| odmThing       | LwM2M device        |    OCF Device  |
| odmObject      | Object              |    OCF Resource    |
| odmAction      | Resource            |    OCF Resource |
| odmEvent       | (SEND interface?)   |    response of Observe   |
| odmProperty    | Resource            |    JSON property   |




##  Qualities

| Quality       | Description                                                             | OMA IPSO/LwM2M      | OCF [OpenAPI][oas]   |
| ------------- | ----------------------------------------------------------------------- | ------------------- | -------------------- |
| name          | human readable name                                                     | Name                | n (as JSON property) |
| description   | human readable description                                              | Description         | description          |
| title         | human readable title to display                                         | Name                | title                |
| $comment      | explanatory comments                                                    | XML comments        | N/A                  |
| odmRequired   | Array of JSON Pointers to mandatory items in a valid definition         | Optional            | JSON required        |
| odmComponent  | Array of JSON Pointers to definitions to be included                    | N/A                 | N/A                  |
| odmRef        | reference to a definition to be used as a template for a new definition | Re-usable resources | $ref                 |
| readable      | Reads are allowed                                                       | Operations: R       | readOnly             |
| writeable     | Writes are allowed                                                      | Operations: W       | N/A                  |
| observable    | flag to indicate asynchronous notification is available                 | (always)            | (always)             |
| contentFormat | IANA media type string                                                  | text/raw/SenML      | N/A                  |
| subtype       | subtype enumeration                                                     | (Part of) Type      | N/A                  |
| widthInBits   | hint for protocol binding                                               | N/A                 | N/A                  |
| units         | SenML unit code                                                         | Units               | N/A                  |
| nullable      | indicates a null value is available for this type                       | true                | N/A                  |
| scaleMinimum  | lower limit of value in units                                           | N/A                 | N/A                  |
| scaleMaximum  | upper limit of value in units                                           | N/A                 | N/A                  |
| type          | JSON data type                                                          | Type                | identical            |
| minimum       | lower limit of value in the representation format                       | RangeEnumeration    | identical            |
| maximum       | upper limit of value in the representation format                       | RangeEnumeration    | identical            |
| multipleOf    | indicates the resolution of the number in representation format         | N/A                 |  N/A                 |
| enum          | enumeration constraint                                                  | TBD: Enumeration    | identical            |
| pattern       | regular expression to constrain a string pattern                        | N/A                 | identical            |
| format        | JSON Schema formats                                                     | N/A                 | identical            |
| minLength     | shortest length string in octets                                        | RangeEnumeration    | identical            |
| maxLength     | longest length string in octets                                         | RangeEnumeration    | identical            |
| default       | specifies the default value for initialization                          | N/A                 | identical            |
| const         | specifies a constant value for a data item or property                  | N/A                 | N/A                  |


Note: OCF is using [Open API Specification 2.0][oas] as data model mechanism.


[lwm2m-spec]: http://www.openmobilealliance.org/release/LightweightM2M/V1_1_1-20190617-A/HTML-Version/OMA-TS-LightweightM2M_Core-V1_1_1-20190617-A.html
[ocf-spec]: https://openconnectivity.org/developer/specifications/
[oas]: https://github.com/OAI/OpenAPI-Specification/blob/master/versions/2.0.md
