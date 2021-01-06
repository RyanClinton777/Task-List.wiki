# Task List
This is my submission for the project requirement for Data Representation and Querying in Year 3 of Computing in Software Development.

## What
This is a simple productivity app that allows users to manage a list of their tasks that need to do.

## Technical
This is a MERN Client-Server application, both have been consolidated in the production build, and the server will send front end components when run from localhost:4000 now.
It has full CRUD capability, with a cloud-hosted MongoDB database.

Tasks are stored as JSON in a cloud-hosted MongoDB database and have the following structure:
{
    _id: ObjectID
    name: String
    description: String
    priority: String [Low, Medium, High]
    category: String [Errand, Personal, Professional, Health]
    status: String [Complete, Incomplete]
    date_added: Date (Value given when added through the form)
}

### Client
It uses the React framework for the frontend, including react-router-dom for client-side routing. It uses React-Bootstrap components for responsiveness and aesthetics.
### Server
The backend API uses ExpressJS, and the Axios promise-client is used throughout the application, for asynchronous, deferred database operations.