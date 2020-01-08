# About the module
The Javax module generates the backend code using J2EE. It currently does not use JavaBeans and doesn't deal with transactions, but uses `javax.ws` and `javax.inject`.

# Templates
* **Façade**
façade to the actual service. A layer that may be used for security.

* **RepositoryJPA**
implements the persistence layer. JPA implementation of the repository.

* **RestController**
REST endpoints to call CRUD services.

* **Service**
implements a service layer. Delegates CRUD operations to the persistence layer. May be used to contain application logic.
