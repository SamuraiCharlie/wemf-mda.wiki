# About the module
The Spring module generates the backend code using Spring boot. It is similar to the Javax module. But uses Spring instead of Java Enterprise Edition.

# Templates
* **application**
generates the `application.properties` configuration file.

* **AccessControlFilter**
utility filter to allow cross origin requests from port 3000 (npm).

* **Façade**
façade to the actual service. A layer that may be used for security.

* **RepositoryJPA**
implements the persistence layer. JPA implementation of the repository. It does not use spring-data features currently.

* **RestController**
REST endpoints to call CRUD services.

* **Service**
implements a service layer. Delegates CRUD operations to the persistence layer. May be used to contain application logic.

* **SpringApplication**
generates the Spring boot [Application](https://spring.io/guides/gs/spring-boot/).
