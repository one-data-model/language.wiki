# Terminology 

| ODM Definition | [OMA IPSO/LwM2M][lwm2m-spec]      |  [OCF][ocf-spec]|
| -------------  | ------------------- |------------------- |
| odmThing       | LwM2M device        |    OCF Device  |
| odmObject      | Object              |    OCF Resource    |
| odmAction      | Resource            |    OCF Resource |
| odmEvent       | (SEND interface?)   |    response of Observe   |
| odmProperty    | Resource            |    JSON property   |




##  Qualities

| Quality       | Description                                                             | OMA IPSO/LwM2M      |
| ------------- | ----------------------------------------------------------------------- | ------------------- |
| name          | human readable name                                                     | Name                |
| description   | human readable description                                              | Description         |
| title         | human readable title to display                                         | Name                |
| $comment      | explanatory comments                                                    | XML comments        |
| odmRequired   | Array of JSON Pointers to mandatory items in a valid definition         | Optional            |
| odmComponent  | Array of JSON Pointers to definitions to be included                    | N/A                 |
| odmRef        | reference to a definition to be used as a template for a new definition | Re-usable resources |
| readable      | Reads are allowed                                                       | Operations: R       |
| writeable     | Writes are allowed                                                      | Operations: W       |
| observable    | flag to indicate asynchronous notification is available                 | (always)            |
| contentFormat | IANA media type string                                                  | text/raw/SenML      |
| subtype       | subtype enumeration                                                     | (Part of) Type      |
| widthInBits   | hint for protocol binding                                               | N/A                 |
| units         | SenML unit code                                                         | Units               |
| nullable      | indicates a null value is available for this type                       | true                |
| scaleMinimum  | lower limit of value in units                                           | N/A                 |
| scaleMaximum  | upper limit of value in units                                           | N/A                 |
| type          | JSON data type                                                          | Type                |
| minimum       | lower limit of value in the representation format                       | RangeEnumeration    |
| maximum       | upper limit of value in the representation format                       | RangeEnumeration    |
| multipleOf    | indicates the resolution of the number in representation format         | N/A                 |
| enum          | enumeration constraint                                                  | TBD: Enumeration    |
| pattern       | regular expression to constrain a string pattern                        | N/A                 |
| format        | JSON Schema formats                                                     | N/A                 |
| minLength     | shortest length string in octets                                        | RangeEnumeration    |
| maxLength     | longest length string in octets                                         | RangeEnumeration    |
| default       | specifies the default value for initialization                          | N/A                 |
| const         | specifies a constant value for a data item or property                  | N/A                 |


[lwm2m-spec]: http://www.openmobilealliance.org/release/LightweightM2M/V1_1_1-20190617-A/HTML-Version/OMA-TS-LightweightM2M_Core-V1_1_1-20190617-A.html
[ocf-spec]: https://openconnectivity.org/developer/specifications/