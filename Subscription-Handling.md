Clicking on the Subscription Handling element will display some buttons in main page which help perform a number of subscription related actions. A table may become visible, which is populated by the information about the stored (if any) subscriptions in the connected database. This view is also the default view of the Eiffel Intelligence Frontend, once the authentication (if enabled)is done .

#### _Add Subscription_ 
This button opens a form with a number of fields to create a subscription through subscription endpoint (POST /subscriptions). 
#### _Reload_ 
This button reloads the data from the database and refresh the data in the subscription table
#### _Bulk Delete_
This button deletes all the selected subscriptions in the table from the database.
#### _Get Template_
This button downloads a subscription template
#### _Upload Subscriptions_
This button help uploads a subscription by opening a file explorer
#### _EI Backend Status_
This button indicates, through its colour, whether backend is connected or not. The green colour means backend is connected while red means otherwise.

More information about the subscription can be found [here](https://github.com/eiffel-community/eiffel-intelligence/wiki/Subscription-API) and [here](https://github.com/eiffel-community/eiffel-intelligence/wiki/Subscriptions)