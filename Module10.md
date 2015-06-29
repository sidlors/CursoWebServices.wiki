##RESTful Services

Dado que RESTful WS usa el modelo Internet Engineering Task Force (IETF) y sus estándares (HTTP, XML, URI, MIME) y además necesita una plataforma de infraestructura muy ligera, desarrollar RESTful WS es una tarea barata y rápida que ha puesto en jaque a Big WS

Un Restful WS tiene las siguientes características:

* Son completamente Stateless

* El modelo de intercambio de mensajes usa como protocolo de aplicación a HTTP lo que permite mapear operaciones complejas de persistencia y transacciones a operaciones comunes de HTTP

* El proveedor y consumidor del servicio conocen de forma clara el contexto de ejecución, por lo que no es necesaria una definición de la interface expuesta por el proveedor y mucho menos el formato de los mensajes a intercambiar

* El uso de Ancho de Banda es considerablemente menor al usado por Big WS, lo que permite que dispositivos con bajo nivel de Ancho de Banda y procesamiento esten dentro de una estrategia de exposición y consumo de servicios empresariales

* No dependen de una implementación compleja para ser consumidos. Pueden consumirse de AJAX a través de cualquier Framework JavaScript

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