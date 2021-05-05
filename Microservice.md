1. We are using a microservice to perform user authentication. This is hosted on Google's Firebase. When logging into our application it will use a database on Firebase to confirm the authentication of the user.
2. A REST API is used to access the database containing the user authentication. 
- Can be accessed by using: curl 'https://jamsession-2fc87.firebaseio.com/users/jack/name.json
3. A description of how the microservice implements the characteristics of microservices.
- Self-contained: Microservices do not have external dependencies. They manage their own data and implement their own user interface.
- Lightweight: Microservices communicate using lightweight protocols, so that service communication overheads are low.
- Implementation-Independent: Microservices may be implemented using different programming languages and may sue different technologies, (e.g. different types of database) in their implementation.
- Independently deployable: Each microservice runs in its own process and is independently deployable, using automated systems.
- Business-oriented: Microservices should implement business capabilities and needs, rather than simply provide a technical service.
4. A description of whether any data consistency mechanisms were needed and how they were implemented.
5. How the service is called from your application, e.g., synchronously, asynchronously.