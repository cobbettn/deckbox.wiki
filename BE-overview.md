### Controller
* HTTP request/response
* top-most try catch
### Service
* Business logic
* handles sql result sets
* prepare sql statements
### DAO
* executes prepared sql statements
* return results


### Example:

**User on Vue app makes a request to the backend**:

Vue --(http request)--> BE -> Controller -> Service -> DAO -> Database

**Data being returned to the user**:

Vue <--(http response)-- BE <- Controller <- Service <- DAO <- Database

