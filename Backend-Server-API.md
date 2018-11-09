This is the backend server API for Fantasy Esports.

All requests are made over HTTPS. Some requests requires a session, which means that a request-header called "Session-Key" must be set.

Shared errors:
* 400: "Badly formed json-request or missing mandatory parameters"
* 401: "You do not have permission to do that" (Missing or bad session-key)

# **Account**

POST /account/register - Registers an account

* Request: String email, String displayName, String password

* Response: String sessionKey

  * 400: "Email is already taken"

  * 400: "DisplayName is already taken"


POST /account/login - Logs a user in

* Request: String email, String password

* Response: String sessionKey

  * 400: "No account for that email exists"

  * 400: "Wrong password"

# **League**

GET /league - Retrieves all leagues

* Request: -

* Response: Array of League-objects


GET /league/[id] - Retrieves a specific league

* Request: -

* Response: A League-object

  * 404: "No league found"

POST /league _Requires session_ - Creates a new league

* Request: String name, DateTime startDate, DateTime endDate

* Response: -

  * 400: "Name is already taken"


# **Objects**

* League: String id, String name, String ownerDisplayName, DateTime startDate, DateTime endDate


----
----

https://pastebin.com/i6AZttP7