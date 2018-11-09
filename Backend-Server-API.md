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

----


/league
POST
Request: {"headers":{"Session-Key":"6b3b7e84-d005-4a3f-9044-c1ebd6b558a6"},"body":"{\"name\":\"test123\",\"startDate\":\"2018-11-09T13:38:21.631+01:00\",\"endDate\":\"2018-12-09T12:38:21.631+01:00\"}"} -> Response: {"status":200}
Request: {"headers":{"Session-Key":"6b3b7e84-d005-4a3f-9044-c1ebd6b558a6"},"body":"{\"name\":\"test123\",\"startDate\":\"2018-11-09T13:38:21.186+01:00\",\"endDate\":\"2018-12-09T12:38:21.186+01:00\"}"} -> Response: {"status":400,"body":"{\"httpStatus\":400,\"errorCode\":\"league-name-exists\",\"errorMessage\":\"Name is already taken\"}"}
Request: {"headers":{"Session-Key":"badSession"},"body":"{\"name\":\"test123\",\"startDate\":\"2018-11-09T13:38:21.931+01:00\",\"endDate\":\"2018-12-09T12:38:21.931+01:00\"}"} -> Response: {"status":401,"body":"{\"httpStatus\":401,\"errorCode\":\"unauthorized\",\"errorMessage\":\"You do not have permission to do that\"}"}
Request: {"headers":{"Session-Key":"9818dd7b-d72c-496e-8dce-151eae16849d"},"body":"{\"name\":\"test123\",\"startDate\":\"2018-11-09T13:38:22.41+01:00\",\"endDate\":\"2018-12-09T12:38:22.41+01:00\"}"} -> Response: {"status":200}
Request: {"headers":{"Session-Key":"1a12ed9b-be85-4cdb-8b85-a4868a1acb28"},"body":"{\"name\":\"test123\",\"startDate\":\"2018-11-09T13:38:23.53+01:00\",\"endDate\":\"2018-12-09T12:38:23.53+01:00\"}"} -> Response: {"status":200}
Request: {"headers":{"Session-Key":"1a12ed9b-be85-4cdb-8b85-a4868a1acb28"},"body":"{\"name\":\"test124\",\"startDate\":\"2018-11-09T13:38:23.698+01:00\",\"endDate\":\"2018-12-09T12:38:23.698+01:00\"}"} -> Response: {"status":200}
Request: {"body":"{\"name\":\"test123\",\"startDate\":\"2018-11-09T13:38:23.92+01:00\",\"endDate\":\"2018-12-09T12:38:23.92+01:00\"}"} -> Response: {"status":401,"body":"{\"httpStatus\":401,\"errorCode\":\"unauthorized\",\"errorMessage\":\"You do not have permission to do that\"}"}
Request: {"headers":{"Session-Key":"5524e514-033d-42ac-bbd2-3806d9af9606"},"body":"{\"name\":\"test123\",\"startDate\":\"2018-11-09T13:38:24.347+01:00\",\"endDate\":\"2018-12-09T12:38:24.347+01:00\"}"} -> Response: {"status":200}

GET
Request: {"headers":{}} -> Response: {"status":200,"body":"[{\"id\":\"5be571ae15196604a4a18108\",\"name\":\"test123\",\"ownerDisplayName\":\"tester1\",\"startDate\":\"2018-11-09T13:38:22.41+01:00\",\"endDate\":\"2018-12-09T12:38:22.41+01:00\"}]"}
Request: {"headers":{}} -> Response: {"status":200,"body":"[{\"id\":\"5be571af15196604a4a1810b\",\"name\":\"test123\",\"ownerDisplayName\":\"tester1\",\"startDate\":\"2018-11-09T13:38:23.53+01:00\",\"endDate\":\"2018-12-09T12:38:23.53+01:00\"},{\"id\":\"5be571af15196604a4a1810c\",\"name\":\"test124\",\"ownerDisplayName\":\"tester1\",\"startDate\":\"2018-11-09T13:38:23.698+01:00\",\"endDate\":\"2018-12-09T12:38:23.698+01:00\"}]"}



/account
GET
Request: {"headers":{"Session-Key":"d93f2fc3-a940-4c2e-a39e-a8e0036b2cfc"}} -> Response: {"status":200,"body":"{\"email\":\"Not@registered.email\",\"displayName\":\"tester1\"}"}
Request: {"headers":{"Session-Key":"badSessionKey"}} -> Response: {"status":401,"body":"{\"httpStatus\":401,\"errorCode\":\"unauthorized\",\"errorMessage\":\"You do not have permission to do that\"}"}
Request: {"headers":{"Session-Key":"2b677287-904b-4cce-8251-38c567f1de25"}} -> Response: {"status":200,"body":"{\"email\":\"newEmail@email.com\",\"displayName\":\"newDisplayName\"}"}

PATCH
Request: {"headers":{"Session-Key":"6974ebe7-f253-491a-a80a-2ade484f450a"},"body":"{\"currentPassword\":\"testerpw\",\"password\":\"newPass\",\"email\":\"tester2@test.com\",\"displayName\":\"newDisplayName\"}"} -> Response: {"status":400,"body":"{\"httpStatus\":400,\"errorCode\":\"email-exists\",\"errorMessage\":\"Email is already taken\"}"}
Request: {"headers":{"Session-Key":"8b35baae-48df-431e-87c3-a929177411d5"},"body":"{\"currentPassword\":\"testerpw\",\"password\":\"newPass\",\"email\":\"newEmail@email.com\",\"displayName\":\"tester2\"}"} -> Response: {"status":400,"body":"{\"httpStatus\":400,\"errorCode\":\"display-name-exists\",\"errorMessage\":\"DisplayName is already taken\"}"}
Request: {"headers":{"Session-Key":"2b677287-904b-4cce-8251-38c567f1de25"},"body":"{\"currentPassword\":\"otherPassword\",\"password\":\"newPass\",\"email\":\"newEmail@email.com\",\"displayName\":\"newDisplayName\"}"} -> Response: {"status":200}
Request: {"headers":{"Session-Key":"52782e2c-30f5-41fb-a822-d9509afb9b1b"},"body":"{\"currentPassword\":\"badPass\",\"password\":\"newPass\",\"email\":\"newEmail@email.com\",\"displayName\":\"newDisplayName\"}"} -> Response: {"status":400,"body":"{\"httpStatus\":400,\"errorCode\":\"password-incorrect\",\"errorMessage\":\"Wrong password\"}"}



/league/5be571ae15196604a4a18108
GET
Request: {"headers":{}} -> Response: {"status":200,"body":"{\"id\":\"5be571ae15196604a4a18108\",\"name\":\"test123\",\"ownerDisplayName\":\"tester1\",\"startDate\":\"2018-11-09T13:38:22.41+01:00\",\"endDate\":\"2018-12-09T12:38:22.41+01:00\"}"}



/account/login
POST
Request: {"body":"{\"email\":\"Not@registered.email\",\"password\":\"testerpw\"}"} -> Response: {"status":400,"body":"{\"httpStatus\":400,\"errorCode\":\"user-does-not-exist\",\"errorMessage\":\"No account for that email exists\"}"}
Request: {"body":"{\"email\":\"Not@registered.email\",\"password\":\"otherPassword\"}"} -> Response: {"status":400,"body":"{\"httpStatus\":400,\"errorCode\":\"password-incorrect\",\"errorMessage\":\"Wrong password\"}"}
Request: {"body":"{\"email\":\"newEmail@email.com\",\"password\":\"newPass\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"8ed0732f-ad2a-4bb9-aa19-0ac28bc8373e\"}"}
Request: {"body":"{\"email\":\"Not@registered.email\",\"password\":\"otherPassword\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"0d883bbd-6ec7-407d-9433-b3d882e14305\"}"}



/account/register
POST
Request: {"body":"{\"email\":\"tester1@test.com\",\"displayName\":\"tester1\",\"password\":\"testerpw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"a642f328-d514-4d29-9cc7-ae36de1e629b\"}"}
Request: {"body":"{\"email\":\"tester2@test.com\",\"displayName\":\"tester2\",\"password\":\"testerpw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"b829c294-30f8-4b65-af00-f460ec656f0a\"}"}
Request: {"body":"{\"email\":\"tester1@test.com\",\"displayName\":\"tester1\",\"password\":\"testerpw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"6b3b7e84-d005-4a3f-9044-c1ebd6b558a6\"}"}
Request: {"body":"{\"email\":\"tester2@test.com\",\"displayName\":\"tester2\",\"password\":\"testerpw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"f70e6397-e9a6-4387-b854-ec61012b8a32\"}"}
Request: {"body":"{\"email\":\"tester1@test.com\",\"displayName\":\"tester1\",\"password\":\"testerpw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"4ff1c2cc-6f7f-4976-b1f5-a5649b852813\"}"}
Request: {"body":"{\"email\":\"tester2@test.com\",\"displayName\":\"tester2\",\"password\":\"testerpw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"8d164ebe-d066-4b57-aed2-bcee600744d6\"}"}
Request: {"body":"{\"email\":\"tester1@test.com\",\"displayName\":\"tester1\",\"password\":\"testerpw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"9818dd7b-d72c-496e-8dce-151eae16849d\"}"}
Request: {"body":"{\"email\":\"tester2@test.com\",\"displayName\":\"tester2\",\"password\":\"testerpw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"6055b6fe-d815-4b71-941b-a113882780c3\"}"}
Request: {"body":"{\"email\":\"tester1@test.com\",\"displayName\":\"tester1\",\"password\":\"testerpw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"1a12ed9b-be85-4cdb-8b85-a4868a1acb28\"}"}
Request: {"body":"{\"email\":\"tester2@test.com\",\"displayName\":\"tester2\",\"password\":\"testerpw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"2d31b1df-d2f9-4223-8560-a0e66566f830\"}"}
Request: {"body":"{\"email\":\"tester1@test.com\",\"displayName\":\"tester1\",\"password\":\"testerpw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"84149e4e-a1b8-4129-bd39-598f3aa56e79\"}"}
Request: {"body":"{\"email\":\"tester2@test.com\",\"displayName\":\"tester2\",\"password\":\"testerpw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"7ee93c14-a90f-468f-ac43-48f86953e77b\"}"}
Request: {"body":"{\"email\":\"tester1@test.com\",\"displayName\":\"tester1\",\"password\":\"testerpw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"5524e514-033d-42ac-bbd2-3806d9af9606\"}"}
Request: {"body":"{\"email\":\"tester2@test.com\",\"displayName\":\"tester2\",\"password\":\"testerpw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"54e5c5fb-9862-4c70-9009-bde6eb06913a\"}"}
Request: {"body":"{\"email\":\"tester1@test.com\",\"displayName\":\"tester1\",\"password\":\"testerpw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"6974ebe7-f253-491a-a80a-2ade484f450a\"}"}
Request: {"body":"{\"email\":\"tester2@test.com\",\"displayName\":\"tester2\",\"password\":\"testerpw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"717ab8e6-fb0b-40e7-baf9-439ae8b61e74\"}"}
Request: {"body":"{\"email\":\"tester1@test.com\",\"displayName\":\"tester1\",\"password\":\"testerpw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"9e1ea8e9-2bc9-41a2-8b80-143af25df6d0\"}"}
Request: {"body":"{\"email\":\"tester2@test.com\",\"displayName\":\"tester2\",\"password\":\"testerpw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"b66fca41-f10f-4b64-9db1-a9c36aa572d7\"}"}
Request: {"body":"{\"email\":\"Not@registered.email\",\"displayName\":\"tester1\",\"password\":\"testerpw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"8b35baae-48df-431e-87c3-a929177411d5\"}"}
Request: {"body":"{\"email\":\"tester2@test.com\",\"displayName\":\"tester2\",\"password\":\"testerpw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"9c8e7f1b-db9a-4afa-8ca7-b28988f6af33\"}"}
Request: {"body":"{\"email\":\"Not@registered.email\",\"displayName\":\"tester1\",\"password\":\"testerpw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"6dcb3b9a-1ed5-47f9-a413-711658cb0c89\"}"}
Request: {"body":"{\"email\":\"tester2@test.com\",\"displayName\":\"tester2\",\"password\":\"testerpw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"5f622f18-742f-4126-895a-f22b89fc12a4\"}"}
Request: {"body":"{\"email\":\"tester123@test.com\",\"displayName\":\"tester123\",\"password\":\"tester123pw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"f4bb9346-76df-4f7d-832b-9169613c8cbf\"}"}
Request: {"body":"{\"email\":\"tester124@test.com\",\"displayName\":\"tester123\",\"password\":\"tester123pw\"}"} -> Response: {"status":400,"body":"{\"httpStatus\":400,\"errorCode\":\"display-name-exists\",\"errorMessage\":\"DisplayName is already taken\"}"}
Request: {"body":"{\"email\":\"Not@registered.email\",\"displayName\":\"tester1\",\"password\":\"testerpw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"5d10488d-0503-4900-bbbb-bfab224c5fe3\"}"}
Request: {"body":"{\"email\":\"tester2@test.com\",\"displayName\":\"tester2\",\"password\":\"testerpw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"e8e1481c-8cfa-4eeb-a7d4-b9517d4c079c\"}"}
Request: {"body":"{\"email\":\"Not@registered.email\",\"displayName\":\"tester1\",\"password\":\"otherPassword\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"c533f95e-dbef-42c1-90b5-4e2ddbce4338\"}"}
Request: {"body":"{\"email\":\"tester2@test.com\",\"displayName\":\"tester2\",\"password\":\"testerpw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"2b2bf32d-f805-4ab4-ad23-b91b5d4ed5bf\"}"}
Request: {"body":"{\"email\":\"tester123@test.com\",\"displayName\":\"tester123\",\"password\":\"tester123pw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"060ab537-eaf8-4cc5-a79f-12a9a97fc4d1\"}"}
Request: {"body":"{\"email\":\"tester123@test.com\",\"displayName\":\"tester123\",\"password\":\"tester123pw\"}"} -> Response: {"status":400,"body":"{\"httpStatus\":400,\"errorCode\":\"email-exists\",\"errorMessage\":\"Email is already taken\"}"}
Request: {"body":"{\"email\":\"Not@registered.email\",\"displayName\":\"tester1\",\"password\":\"otherPassword\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"d93f2fc3-a940-4c2e-a39e-a8e0036b2cfc\"}"}
Request: {"body":"{\"email\":\"tester2@test.com\",\"displayName\":\"tester2\",\"password\":\"testerpw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"7eed0e20-6f0d-4072-8741-44609d21c594\"}"}
Request: {"body":"{\"email\":\"Not@registered.email\",\"displayName\":\"tester1\",\"password\":\"otherPassword\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"aba9e2bb-65fb-485b-b5c9-c80e300af25e\"}"}
Request: {"body":"{\"email\":\"tester2@test.com\",\"displayName\":\"tester2\",\"password\":\"testerpw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"73b9a642-b1e8-4950-9493-dabf52abaa9e\"}"}
Request: {"body":"{\"email\":\"Not@registered.email\",\"displayName\":\"tester1\",\"password\":\"otherPassword\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"2b677287-904b-4cce-8251-38c567f1de25\"}"}
Request: {"body":"{\"email\":\"tester2@test.com\",\"displayName\":\"tester2\",\"password\":\"testerpw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"18d0714d-44cb-4307-91ec-11ead7a665ce\"}"}
Request: {"body":"{\"email\":\"Not@registered.email\",\"displayName\":\"tester1\",\"password\":\"otherPassword\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"e2cc7c7b-3872-4a8e-bb9e-0836f0dddf2f\"}"}
Request: {"body":"{\"email\":\"tester2@test.com\",\"displayName\":\"tester2\",\"password\":\"testerpw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"dd358f33-98ba-471b-b99e-98b1c73edc28\"}"}
Request: {"body":"{\"email\":\"tester123@test.com\",\"displayName\":\"tester123\",\"password\":\"tester123pw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"a0ce0f71-04aa-49d8-9c2c-d1ad46bc29d6\"}"}
Request: {"body":"{\"email\":\"Not@registered.email\",\"displayName\":\"tester1\",\"password\":\"otherPassword\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"52782e2c-30f5-41fb-a822-d9509afb9b1b\"}"}
Request: {"body":"{\"email\":\"tester2@test.com\",\"displayName\":\"tester2\",\"password\":\"testerpw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"bc025cf9-5c1f-494b-aadf-34f9e190c98b\"}"}
Request: {"body":"{\"email\":\"Not@registered.email\",\"displayName\":\"tester1\",\"password\":\"otherPassword\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"b13ab45d-e094-4514-86a6-41f2264fce31\"}"}
Request: {"body":"{\"email\":\"tester2@test.com\",\"displayName\":\"tester2\",\"password\":\"testerpw\"}"} -> Response: {"status":200,"body":"{\"sessionKey\":\"b3cdff90-2e1e-4fd9-a885-932d11903fa1\"}"}



/league/badLeagueId
GET
Request: {"headers":{}} -> Response: {"status":404,"body":"{\"httpStatus\":404,\"errorCode\":\"league-does-not-exist\",\"errorMessage\":\"No league found\"}"}

