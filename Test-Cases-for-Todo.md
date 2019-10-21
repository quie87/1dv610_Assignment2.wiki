## TC 1.1 Add Todo

Main scenario: A user succeeds to Add/Create a new Todo
Preconditions: A user is logged in.

1. System presents a form that says ”Enter a new Todo”. There is a field to enter and a button that says ”Add”.
2. Enter ”Shopping” in the field and click the ”Add” button.

Expected result:
Below the form a headline reads ”Current Todos”. As a list item ”Shopping” should now appear beneath it with a ”Delete” button next to it.

## TC 1.2 Add Todo failes

2.1 Press the ”Add” button with a bland field.

Expected result: A message should appear above the input field that reads ”Pls enter something Todo”.

## TC2 Delete Todo

Main scenario: A user succeeds to delete a Todo

Preconditions: TC 1.1 has been performed successfully

1. Click the ”Delete” button next to the name ”Shopping”. 

Expected result: ”Shopping” should be removed from the list and not be seen anymore.
