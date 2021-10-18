The following routes exist in the API

### NOTES
* POST /api/note/
* GET /api/note/:noteId
* POST /api/note/:noteId/edit
* GET /api/note/:noteId/delete


### NOTEBOOKS
* POST /api/users/:userId/library (create new Notebook)
* GET /api/users/:userId/library (populate a user's library on session start)
* GET /api/notebook/:notebookId (delete notebook)

### SESSION
* POST /api/session (login)
* GET /api/session (restore session)
* DELETE /api/session (logout)

### USERS
* POST /api/users (sign up)

