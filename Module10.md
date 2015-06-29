##RESTful Services


###Definiciones
* REpresentational State Transfer defines the architectural style of the World Wide Web
* Its four principles can explain the success and the scalability of the HTTP protocol implementing them
  1. Resource Identificationthrough URI
  2. Uniform Interfacefor all resources:
     GET (Query the state, idempotent, can be cached)
     POST (Update a resource or create child resource)
     PUT (Transfer the state on existing/new resource)
    DELETE (Delete a resource)
  3. “Self-Descriptive”Message representations
  4. Hyperlinksto define relationships between resources and valid state transitions of the service interaction