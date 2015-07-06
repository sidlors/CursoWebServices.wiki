###Practice 1

A Simplest Web Service

com.example.jaxws.server.AirportManager
```java
@WebService
 public class AirportManager {
   public long addAirport(String code, String name) {
       return dao.add(null, code, name).getId();
   }
   private AirportDAO dao = new AirportDAO();
 }
```
###Client

```java
 public class SimpleClient {
    public static void main(String[] args) {
         AirportManagerService service =
         new AirportManagerService();
         AirportManager port = service.getAirportManagerPort();
         java.lang.String code = "LGA";
         java.lang.String name = "New York LaGuardia";
         long result = port.addAirport(code, name);
         System.out.println("Result = "+result);
    }
 }
```

###JavaEE Web Service Support

As of version 1.4, the Java Platform, Enterprise Edition (JavaEE) platform adds native support for web services:

* Both servlet and EJB containers can host web service components and service endpoints.
* All three Java 2 Platform, Enterprise Edition (J2EE™) containers offer client-side implementations of the web service APIs.
* JMS defines a standard for asynchronous messaging, which could play a role in SOAP interactions.

Session Beans as Service Endpoints Web service endpoints implemented in session beans benefit from the EJB component model’s support for enterprise features:

* Declarative, even implicit, transaction control
  > transparent injection of JPA EntityManager and persistence context
* Declarative Security Authentication and Authorization
* Scalability through pooling
* Availability through clustering
