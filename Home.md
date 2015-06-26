##Welcome to the CursoWebServices wiki!


###Gols

On completion of this course, you should be able to:
* Understand and explain why and how web services frameworks can be used to deploy and consume services.
* Understand the trade-offs associated with the use of SOAP-based or RESTful web services.
* Understand and use the JAX-WS technology to deploy and consume web services.
* Understand and use the JAX-RS technology to deploy and consume web services.
* Understand and explain why and how web services frameworks can be used to deploy and consume services.
* Understand the trade-offs associated with the use of SOAP-based or RESTful web services.
* Understand and use the JAX-WS technology to deploy and consume web services.
* Understand and use the JAX-RS technology to deploy and consume web services.

![](http://snag.gy/WrZn2.jpg)
![](http://s7.postimg.org/vh23matbd/D65185_GC11_ep_pdf_Foxit_Reader_Page_1.jpg)

________________________________________________________

###Web services 

Introduce a suite of specifications and APIs for communicating between applications across the Internet.

![](http://snag.gy/9q8it.jpg()

###Conceptual Model

![](http://snag.gy/7u8tc.jpg)

###Exposing Business Logic as Web Services

![](http://snag.gy/8mxb9.jpg)

###Web Service Life Cycle Sun Services

![](http://snag.gy/YMmuP.jpg)

* Registry 

![](http://snag.gy/QkiaV.jpg)

* Direct

![](http://snag.gy/Rc7h7.jpg)

There are two models for web service architecture:

* Simple Object Access Protocol (SOAP)-based
* Representational State Transfer (REST)-based (also known as RESTful)

Common characteristics of the two models are:

* Use XML
* Rely on HTTP as a transport protocol Key difference between the two models:
* SOAP-based web services have formal service definition (using WSDL)

###Development Approaches

![](http://snag.gy/Jy7iY.jpg)

###Code First Approach

* Annotate your code.
* Deploy it in a container that supports JAX-WS,JAX-RS.
* The JAX-WS runtime will:
  > Generate WSDL
  > Translate SOAP request to a Java technology-based method invocation
  > Translate method return into a SOAP response
* The JAX-RS runtime will:
  > Translate HTTP request to a Java technology-base method invocation
  > Translate method return into HTTP response

* “Compile” the WSDL for the service that you would like to deploy.
  > wsimport reads the WSDL and generates and interface for each portType.
* Create a class that implements each interface. The business logic of these classes implements your Web services.
* Deploy these Service Endpoint Implementation classes to a JAX-WS container.

###Web Service Endpoints

Although almost any Java component could act as a web service, there are three primary models for a
service endpoint as represented by a Java component:

* A stand-alone Java application can listen for SOAP messages and respond appropriately.
* The servlet service endpoint model – the most common endpoint type.
* The Enterprise JavaBeans™(EJB™) service endpoint model.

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

