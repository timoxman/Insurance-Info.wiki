
Browse, load a spreadsheet of indeterminate format. Name the type of spreadsheet - "Spreadsheet in format 1 from Broker A"
System Identify the header record, and data records on each sheet.
For each header column use Header Mapping Table to work out most likely mappings.
display to the user
User chooses mapping or default
once mapping for that type of spreadsheet is decided, this mapping is saved so if same sort of spreadsheet is loaded again exactly same mapping can be used without manual intervention.

Header mapping table
 * MappingColumnID eg. 2
 * Input field eg. DateOfBirth
 * Output Field eg. DOB
 * Times used eg. 0 - number of times this was the correct mapping.

Data Defaults table
* Output Field eg. DOB
* Default value eg. "01/01/1980"

Spreadsheet Type table
 * SpreadsheetID   eg. 1
 * SpreadsheetName eg. "Spreadsheet in format 1 from Broker A"

SpreadsheetMappingRules
* MappingRuleID
* SpreadsheetID eg. 1
* ColumnNumber eg. 3
* MappingColumnID eg.2 - means that for spreadsheet of type 1 DateOfBirth maps to column in Member table of DOB.