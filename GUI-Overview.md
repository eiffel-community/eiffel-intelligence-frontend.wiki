Eiffel Intelligence Frontend GUI can be divided into two parts a navigation window and a work window.

## Navigation Window

As the name suggests, navigation window provides its users one click access to the resources to interact with EI. This window contains some buttons. Clicking on any of these buttons result in either opening an interactive form in the work window or opening a new window with some information resource. Here is a brief description of all the elements present in this window:

### Subscription handling ###
Clicking on Subscription Handling element will display some buttons in main page which help perform different subscription related actions. A table may become visible, which is populates by the information about the stored (if any) subscriptions in the connected database. This view is also the default view of the Eiffel Intelligence Frontend after authentication is done (if enabled).

### _Add Subscription_ ### This button opens a form with a number of fields to create a subscription through subscription endpoint (POST /subscriptions). 
### _Reload_ ### This button reloads the data from the database and refresh the data in the subscription table
### _Bulk Delete_ ### This button deletes all the selected subscriptions in the table from the database.
### _Get Template_ ### This button downloads a subscription template
### _Upload Subscriptions_ ### This button help uploads a subscription by opening a file explorer
EI Backend Status- This button indicates, through its colour, whether backend is connected or not. The green colour means backend is connected while red means otherwise.
