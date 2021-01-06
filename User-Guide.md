# User Guide
To Access the app, run server.js in the "backend" folder, and visit http://localhost:4000/ in a web browser.

The App has the following structure:

Home
View Tasks
---Edit Task - Edit Task Form (Update)
---Delete Task
---Toggle Complete (Update)
Add Tasks


# Pages
## Home
This is just a simple splash page to welcome the user.

## View Tasks
This is the meat of the application - Here, the user can view a list of tasks in the database, and can perform certain actions on each.

The tasks are presented in a list of collapsed accordions which have a border colour based on their completion status (green for complete, red for incomplete)

If a task is clicked, it expands itself and displays its details, along with buttons for certain actions the user can perform on it:

### Toggle Complete
This button allows the user to quickly toggle a tasks status between "Completed" and "Incomplete". Notice that it reflects this change in the colour around the task item in the list.

### Edit
This opens a form page that allows the user to edit this particular task. The form will already have the current details filled in.

Similar to the "Add Task" form, but displays the added_date (can't be changed), and allows for the completion status to be changed.

### Delete
Delete this task from the list and the database. It then automatically re-loads the updated list.


## Add Task
This is a form for adding new tasks to the list. It alerts the user if their task has been added successfully, and stays on the page in case they want to add more.

The form does not include completion status, as it is assumed new tasks are not yet completed. It automatically sets the added_date of the task when it is submitted.