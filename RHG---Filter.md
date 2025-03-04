# Properties
| Property Name                  | Description   | 
| ------------------------------ | ------------- |
| Title                          | The title displayed in the component's card header.  |
| Target Object                  | API name of the Salesforce Object. For custom objects, be sure to append "__c".  |
| Field Names                    | Specify the API names of the Salesforce Object fields, separated by commas. For custom fields, be sure to append "__c". Appending ":relative" postfix for date/datetime field will change the default date picker into relative date picker.  |
| Card Variant                   | Specifies the display style of the component card. Selecting "Default" shows the card in a non-collapsible format. "Open" displays an expanded, collapsible card, while "Close" shows a collapsed, collapsible card. |
| Number of Columns              | Specifies the number of columns. |
| Show Object Names              | Displays object labels along with field labels. |
| Show Field Index               | Displays an automatically generated number alongside field labels. This number is useful when setting up custom logic, as it indicates the reference number for each field. |
| Record ID                      | Specify the Record ID. This can only be set in Experience Builder. |
| Default Values or Field Names  | Specifies default values or the API names of the Salesforce Object fields to be set as default values. For more details, refer to [[Configuring Default Values]]. |
| Custom Logic                   | Specifies the logic for conditions of each field using AND and OR. If not specified, all conditions will be treated as AND. |
| Order                          | The execution order of the component. For more details, refer to [[Execution Order]]. |