##Welcome to the CursoWebServices wiki!


###Objetivos

Al término de este curso, usted debería ser capaz de: 
* Comprender y explicar por qué y cómo los _Frameworks_ de servicios web se pueden utilizar para desplegar y consumir servicios. 
* Comprender las ventajas y desventajas asociadas con el uso de los servicios basados en SOAP o REST web. 
* Comprender y utilizar la tecnología JAX-WS para desplegar y consumir servicios web. 
* Comprender y utilizar la tecnología JAX-RS para desplegar y consumir servicios web. 
* Comprender y explicar por qué y cómo los marcos de servicios web se pueden utilizar para desplegar y consumir servicios. 
* Comprender las ventajas y desventajas asociadas con el uso de los servicios basados en SOAP o REST web. 
* Comprender y utilizar la tecnología JAX-WS para desplegar y consumir servicios web. 
* Comprender y utilizar la tecnología JAX-RS para desplegar y consumir servicios web.


![comp1](http://snag.gy/WrZn2.jpg)
![comp2](http://s7.postimg.org/vh23matbd/D65185_GC11_ep_pdf_Foxit_Reader_Page_1.jpg)

________________________________________________________

###Web services 

Introducir un conjunto de especificaciones y APIs para la comunicación entre aplicaciones a través de Internet.

![](http://snag.gy/9q8it.jpg)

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


Hay dos modelos de arquitectura de servicios web: 

* Simple Object Access Protocol (SOAP) -basada Estilo tradicional de desarrollo de Web Services basado en mensajes XML y definición
de estructura y contenido a través de documentos WSDL y XSD. Utiliza el protocolo de intercambio de
mensajería SOAP. Estan implementados por el API JAX-WS

* Representational State Transfer (REST) -basado (también conocido como REST) Representational State Transfer (RESTful) es usado para transacciones simples y escenarios de integración adhoc. Intercambian mensajes en diferentes formatos sobre HTTP y no necesitan de una definición de estructura y/o contenido. Estan implementados por el API JAX-RS

Características comunes de los dos modelos son los siguientes: 

* El uso de XML 
* Confíe en HTTP como una diferencia clave protocolo de transporte entre los dos modelos: 
* Servicios web basados en SOAP tienen  definición formal de servicio (utilizando WSDL)

##Terminología

###SOAP: Simple Object Access Protocol

* Es un protocolo estándar que define la interacción entre dos objetos en procesos independientes a través de su interpretación como documentos XML.

* Fue desarrollado en 1998 y se basa en la especificación del modelo XML-RPC creado por Dave Winer.

* W3C es quien administra la definición y estándares de SOAP

###WSDL: Web Services Description Language

WSDL la naturaleza de un Web Service permitiendo identificar el formato de mensaje de entrada.


* Define la estructura y contenido de cada mensaje soportado por un determinado Web Service

* Está basado en XML

* W3C es quien administra la definición y estándares de WSDL

###XSD: XML Schema

* Se usa para describir la estructura y las restricciones de los contenidos de documentos XML

##Estrategias de Desarrollos de Servicios Soap.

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

