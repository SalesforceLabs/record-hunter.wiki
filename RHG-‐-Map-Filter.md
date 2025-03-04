# Properties
| Property Name                  | Description   | 
| ------------------------------ | ------------- |
| Title                          | The title displayed in the component's card header.  |
| Target Object                  | API name of the Salesforce Object. For custom objects, be sure to append "__c".  |
| Record ID                      | Specify the Record ID. This can only be set in Experience Builder.  |
| Geolocation Field Name         | Specify the API name of the geolocation field, For custom fields, be sure to append "__c".  |
| Marker Title Field Name        | Specify the API name of text field which contains the title for the marker. For custom fields, be sure to append "__c".  |
| Marker Content Field Name      | Specify the API name of text field which contains the description for the marker. For custom fields, be sure to append "__c". |
| Map Height                     | Specifies the height of the map in pixels(px). |
| Google Cloud API Key           | Set the google map API key to enable geolocation feature. Be sure to activate geolocation API on GCP. |
| Default Center or Field Name   | Set the default center location of the map in latitude and longitude(ie, 10.000,10.000), or the address if Google Map API key is set. This can be a field of context record object. |
| Default Distance or Field Name | Set the default distance from the center of the map in number.  This can be a field of context record object. |
| Default Unit of Distance or Field Name | Set the default unit of distance. This can be a field of context record object.  |
| Order                          | The execution order of the component. For more details, refer to [[Execution Order]]. |