Assume the system is always open in a full desktop screen. A chosen browser should allow access the system (doesn't need to work with multiple versions of multiple browsers)

### Date Time
The date and time is stored within the system (the system date time is not used) It is this date and time which is recalled when a database record needs to be stored with a transaction date.
* during time system is up time ticks on, but can be reset at any time. (allows testing of system)

### Logging on
* Branded Page welcomes you to the system
* Security controls access to the system
* Enter Username(email address) and password
* Remember Username and password
* Pre-defined users have access to system, only if you have already been granted access to the system can you add a further user to the system
* Standard log on functionality, forgot password functionality (emails a one time link), password expires within a month etc.
* When Password entered need to monitor strength of password entered, ensure it passes threshold.
* For further details of User functionality see [User](https://github.com/timoxman/Insurance-Info/wiki/User) section

### Browser Functionality
* Browser menu functions should be restricted and hidden, for example the 'forward' and 'back' buttons should not be available, forcing the user to use the navigation within the system to control screen transitions.

### Home Page
After logging on - first screen to be displayed will be the search screen:
* [Search Function](https://github.com/timoxman/Insurance-Info/wiki/search) - allow you to find records in the system

or
* List of workflow Tasks assigned to you or your team. - items of work to be completed.
*(future enhancement) control first screen displayed to each user via configuration of user record.

## Screens
Every screen should have a standard look and feel, it will contain areas of the screen which are common across all all screens and an area of the screen which changes. Features/areas of the screen:
* Every screen has a unique name.
* Once logged on all screen look the same. (see ppt presentation)
* Main Menu that can appear and hides - appears on left hand side/top.
* Recent - Last quotes/clients touched - list last (say) 10 quotes which have been accessed by user. Allow user to go back quickly to them
* Summary Panel
  * User logged on, date time, environment name eg. Dev,Test, Live
  * display a standard set of summary info about each client/quote/policy when you have selected and are performing any action on that entity.
* (future enhancement) Navigation panel to allow you to move around related clients/policies claims.. tree structure?
* Main Panel - Large pane to allow data entry, viewing records and to display reports
  * Contains breadcrumb when screen is part of a larger flow of screens
  * (future enhancement) allow tabs so that more than one policy/client can be worked on at once
* Error Panel, displays latest error, can be expanded to display multiple errors if relevant.

## Data fields
data should be displayed in a similar way where ever it is displayed within the system.
* Identification of mandatory data with use of red * next to field label.
* Data items which have data to view have a similar look
* Data items which can be entered look consistent.
* Tool tip allows further detail of field (business and technical data) tool tip entered by configuration.

## Buttons
buttons should control actions which are available in the system, for example, save, progress to next screen, calculate rate etc.
if not available because of security or not the right place in the process to press then button should be greyed out, if pressed function should not occur, error message displayed saying why its not available (security, function not available etc)

## Right click context Menu
* (Future enhancement) Not sure if required 

## Tables
Where a table is displayed the same functionality is always available. A table will have:
* A set of column headers - describing the data displayed
* Under the column headers will be controls to allow the column to be filtered, or sorted (ascending/descending) via toggle.
* A set of data rows, displaying the data 
* At the end of each row will be an action button. Each row has a set of actions associated to it (allowing you to delete, edit, view restore the row for example)
  * Actions available maybe limited by security 
* The table will be paginated
* At the end of the table there will be a set of options allowing you to (create new record on the table, export to excel, import from excel)
  * Options available maybe limited by security
* Tables may contain further future functionality in future
  * (future functionality) - remember filter and sort options for each user
** filter with empty row
** click on title to sort, click again to sort descending.
  * (future functionality) - order/add/remove columns from table, choices remembered for each user.

## fields
Fields which need to be completed by users on the main data capture screen will have standard configurable functionality 
* the behaviour of the screens will behave as per the configuration data (see admin section)