### Controller
* HTTP request/response
* topmost try/catch
### Service
* Business logic
* prepare sql statements
* handles sql result sets
* logging
### DAO
* executes prepared sql statements
* return results


### Example:

**User on Vue app makes a request to the backend**:

Vue → (http request) → BE → Controller → Service → DAO -> Database

**Data being returned to the user**:

Vue ← (http response) ← BE ← Controller ← Service ← DAO ← Database

