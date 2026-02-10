# API Learning Journal

## 1. GET (Read)
**Analogy:** Building a Jira Query (JQL).
Just like searching for tickets in Jira using filters (e.g., `project = "MyProject" AND status = "Open"`), a GET request asks the system to *find* and *show* you specific information that already exists. You aren't changing anything, just looking.

- **Example:** `GET http://localhost:3000/posts`
- **What it did:** Listed all the posts in our database.

## 2. POST (Create)
**Analogy:** Clicking the "Create" button in Jira.
When you click "Create" in Jira, fill out the summary and description, and hit "Save", you are sending a POST request. You are giving the system *new* information to generate a brand new record (ticket) that didn't exist before.

- **Example:** `POST http://localhost:3000/posts`
- **Body:**
  ```json
  {
    "title": "My first API post",
    "views": 50
  }
  ```
- **What it did:** Created a new post and assigned it a unique ID.

## 3. PATCH (Update)
**Analogy:** Editing a Jira ticket.
This is like opening an existing ticket and changing just the "Status" or updating the "Description". You aren't replacing the entire ticket; you're just modifying specific fields.

- **Example:** `PATCH http://localhost:3000/posts/Njahf7y`
- **Body:**
  ```json
  {
    "title": "Updated Title: I know how to PATCH!"
  }
  ```
- **What it did:** Updated only the title of that specific post, leaving the views and ID alone.

## 4. DELETE (Delete)
**Analogy:** Deleting a Jira ticket.
(Rarely done in Jira, but the concept is the same!) You are telling the system to permanently remove a specific record.

- **Example:** `DELETE http://localhost:3000/posts/Njahf7y`
- **What it did:** Removed the post we created.
