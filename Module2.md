#Using JAX-WS

Objectives On completion of this module, you should:
* Understand how to create web services using JAX-WS:
  + Bottom-up, starting from Java classes
  + Top-down, starting from WSDL descriptions
* Understand how to deploy web services providers using JavaSE.
* Understand how to create and deploy simple web services clients using JavaSE.


____________________________________________________________________________

### Servicios web Java Basados en SOAP

Un Web Service que usa SOAP puede incluir los siguientes elementos

* Un contrato formal que describa la interface que el Web Service ofrece para el intercambio de mensajes

* Debe de proveer elementos de direccionamiento automático y asistido, seguridad, confiabilidad, coordinación y manejo de transacciones

* Procesamiento sincrono y asíncrono de transacciones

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


###Java API for XML Web Services (JAX-WS):

* Is a technology for building web services and clients that communicate using XML
* Supports message-oriented and RPC-oriented web services
  + even RESTful web services, with a bit of work...
* Relies heavily on the use of annotations
* Supports WS-I Basic Profile 1.1
* Hides the complexity of SOAP interaction from the developer
* Generate web service artifacts using the information contained in a WSDL file
* Create service endpoint interface (SEI) or value classes as Java source files, and then use them as inputs to generate the associated WSDL descriptor and other portable artifacts

In either case, JAX-WS generates the majority of theinfrastructure code required by the service.

###JAX-WS Artifacts Sun Services

![](http://snag.gy/9l6T0.jpg)

###Advanced Features of JAX-WS

* Provides a flexible plug-in framework for message processing modules called handlers
* Provides JAX-WS SOAP binding and JAX-WS XML/HTTP binding
* Provides Dispatch API for those web service client applications which work at the XML message level
* Provides support for asynchronous interactions
* Provides support for stateful interactions


###Creating a Web Service Using JAX-WS Bottom-Up Approach

Starting from a Java class:

* For creating a web service that exposes the functionality of an existing application or creating from scratch.
* When you start with a suite of application components, generate the necessary web service descriptive and infrastructure files based on the functionality provided by the existing components.

![](http://snag.gy/XYUYB.jpg)

###Example 2 AirportManager

```java
com.example.standalone.AirportManager

 public class AirportManager {
   public long
   addAirport(String code, String name) {
     return dao.add(null, code, name).getId();
   }
   private AirportDAO dao = new AirportDAO();
 }
```

```java
com.example.jaxws.server.AirportManager
public class AirportManager {
   public long
   addAirport(String code, String name) {
      return dao.add(null, code, name).getId();
   }
   private AirportDAO dao = new AirportDAO();
 }
```
###JAX-WS Requirements

Requirements on the Java Class

* Must be annotated with javax.ws.WebService
* Must not be declared final
* Must not be abstract
* Must have a default public constructor
* Must not have a finalize method
* Must be public By default, every public method in the class will be part of the web service.
* must not be static or final
* must have JAXB-compatible parameters and return types
   + Parameters and return types must not implement the java.rmi.Remote interface.

##Generating Portable Artifacts
###WSDL Description and Supporting Files

* JAX-WS might need additional artifacts to support the web service provider:
  + JAXB classes, to represent SOAP messages
  + A WSDL file, for clients to access the web service
* These can be generated using apt or wsgen
  > apt [-d outputDir] sourceFile ...
    wsgen [-d outputDir] classFile ...
  + JAX-WS can deliver WSDL descriptions dynamically:
  http://host:port/path/to/service?WSDL

##Generated WSDL


###Default WSDL Description
```xml
 <message name="addAirport">
 <part name="parameters" element="tns:addAirport"/>
 </message>
 <message name="addAirportResponse">
 <part name="parameters" element="tns:addAirportResponse"/>
 </message>
 <portType name="AirportManager">
 <operation name="addAirport">
 <input message="tns:addAirport"/>
 <output message="tns:addAirportResponse"/>
 </operation>
 </portType>
 ```
###Default Schema
 ```xml
 <xs:element name="addAirport" type="tns:addAirport"/>
<xs:element name="addAirportResponse" type="tns:addAirportResponse"/>
<xs:complexType name="addAirport">
<xs:sequence>
<xs:element name="arg0" type="xs:string" minOccurs="0"/>
<xs:element name="arg1" type="xs:string" minOccurs="0"/>
</xs:sequence>
</xs:complexType>
 <xs:complexType name="addAirportResponse">
 <xs:sequence>
 <xs:element name="return" type="xs:long"/>
 </xs:sequence>
 </xs:complexType>
 ```
 
###Default Request
```xml 
 <S:Envelope xmlns:ser="http://server.jaxws.example.com/"
 xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
 <S:Header/>
 <S:Body>
 <ser:addAirport>
 <arg0>JFK</arg0>
 <arg1>New York Kennedy Airport</arg1>
 </ser:addAirport>
 </S:Body>
 </S:Envelope>
```
###Default Response
```xml
<S:Envelope
 xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
 <S:Body>
 <ns2:addAirportResponse
 xmlns:ns2="http://server.jaxws.example.com/">
 <return>1</return>
 </ns2:addAirportResponse>
 </S:Body>
 </S:Envelope>
```


##Starting From a WSDL Description

![](http://snag.gy/EL1Le.jpg)

##Structure of a WSDL file

![](http://snag.gy/vX85G.jpg)

###Definition of a Service Using WSDL

![](http://snag.gy/Bp3X6.jpg)

###Generation WSDL


```xml
<?xml version="1.0" encoding="UTF-8"?>
<definitions name="PassengerManagerPort.wsdl"
xmlns="http://schemas.xmlsoap.org/wsdl/"
xmlns:xsd="http://www.w3.org/2001/XMLSchema"
xmlns:wsdl="http://schemas.xmlsoap.org/wsdl/"
xmlns:soap="http://schemas.xmlsoap.org/wsdl/soap/"
xmlns:tns="urn://Traveller/"
targetNamespace="urn://Traveller/">
<types>
 <xsd:schema>
 <xsd:import namespace="urn://Traveller/"
 schemaLocation="PassengerManagerSchema.xsd"/>
 </xsd:schema>
 </types>
<message name="addPassengerRequest">
<part name="params" element="tns:addPassenger"/>
</message>
<message name="addPassengerResp">
<part name="params" element="tns:addPassengerResponse"/>
</message>
<portType name="PassengerManager">
<operation name="addPassenger">
<input name="in1" message="tns:addPassengerRequest"/>
<output name="out1" message="tns:addPassengerResp"/>
</operation>
</portType>
</definitions>
```
###WSDL Schema

```xml
<xsd:schema id="PassengerManagerSchema.xsd"
xmlns:xsd="http://www.w3.org/2001/XMLSchema"
xmlns:tns="urn://Traveller/"
elementFormDefault="qualified"
targetNamespace="urn://Traveller/">
<xsd:element name="addPassenger">
<xsd:complexType>
<xsd:sequence>
<xsd:element name="firstName" type="xsd:string"/>
 <xsd:element name="lastName" type="xsd:string"/>
 </xsd:sequence>
 </xsd:complexType>
 </xsd:element>
```

###Binding

```xml
 <binding name="binding" type="tns:PassengerManager">
<soap:binding style="document"
transport="http://schemas.xmlsoap.org/soap/http"/>
<operation name="addPassenger">
<soap:operation/>
<input><soap:body use="literal"/></input>
<output><soap:body use="literal"/></output>
</operation>
</binding>
 <service name="PassengerManagerService">
 <port name="PassengerManager" binding="tns:binding">
 <soap:address
 location="http://localhost:8080/passengerManager"/>
 </port>
 </service>
```


###Generating Implementation Artifacts

The wsimport tool is a command-line tool to import a WSDL and to generate a SEI interface.

* The generated interface can be either:
  + Implemented on the server to build a web service, or
  + Used on the client to invoke the web service
* Some of the important command-line switches include:
  + -d - location of generated class files
  + -s - location of generated source files
wsimport http://host:port/path?wsdl
wsimport PassengerManagerService.wsdl

###Generated Java SEI

```java
package com.example.generated;
@WebService(name = "PassengerManager",
targetNamespace = "urn://Traveller/")
public interface PassengerManager {
@WebMethod
public long addPassenger(
@WebParam(name = "firstName",
targetNamespace = "urn://Traveller/")
String firstName,
 @WebParam(name = "lastName",
 targetNamespace = "urn://Traveller/")
 String lastName);
}
```

```java
@WebService(endpointInterface="com.example.generated.PassengerManager")
public class PassengerManager implements com.example.generated.PassengerManager {
public long
addPassenger(String firstName, String lastName) {
Passenger newPassenger =
new Passenger(firstName, lastName, null, null);
return dao.add(null, newPassenger ).getId();
}
private PassengerDAO dao = new PassengerDAO();
}
```
###Customizing Generated Code
* Just as in the Java-to-WSDL scenario, one can customize:
  + the package name where generated classes will be placed
  + the name for the type generated for a WS port
  + the name for the method generated for a WS operation
* developer can introduce overloading in the generated code
* There are two ways to specify this customization detail:
  + embedded declarations within the WSDL file
  + separate customization XML file

###Embedded Customization
Custom Package Name

```xml
    <definitions name="CustomPassengerManagerService.wsdl" xmlns="http://schemas.xmlsoap.org/wsdl/">
	<jaxws:bindingsxmlns:jaxws="http://java.sun.com/xml/ns/jaxws">
		<jaxws:package name="com.example.custom"/>
	</jaxws:bindings>
	<service name="CustomPassengerManagerService">
		<port name="CustomPassengerManager" binding="tns:CustomPassengerManagerBinding">
			<soap:address  location="http://localhost:8080/customManager"/>
		</port>
	</service>
	<definitions name="CustomPassengerManagerPort.wsdl" xmlns:jaxws="http://java.sun.com/xml/ns/jaxws" xmlns="http://schemas.xmlsoap.org/wsdl/">
		<!-- types -->
		<portType name="CustomPassengerManager">
			<jaxws:bindings>
				<jaxws:class name="CustomManager"/>
			</jaxws:bindings>
			<!-- operations ... -->
		</portType>
	</definitions>

	<definitions name="CustomPassengerManagerPort.wsdl" xmlns:jaxws="http://java.sun.com/xml/ns/jaxws" xmlns="http://schemas.xmlsoap.org/wsdl/">
		<!-- types -->
		<portType name="CustomPassengerManager">
			<operation name="addPassenger">
				<jaxws:bindings>
					<jaxws:method name="add"/>
				</jaxws:bindings>
				<!-- messages ... -->
			</operation>
		</portType>
	</definitions>
```
###Generated Code

From Customized WSDL
```java
package com.example.custom;
@WebService(name = "CustomPassengerManager",
targetNamespace = "urn://Traveller")
public interface CustomManager {
@WebMethod(operationName = "addPassenger")
public long add(
@WebParam(name = "firstName",
targetNamespace = "urn://Traveller")
String firstName,
 @WebParam(name = "lastName",
 targetNamespace = "urn://Traveller")
 String lastName);
}

```

Schema Validation

* JAX-WS won’t validate web service calls against XML schema constraints unless requested:

```java

@SchemaValidation
@WebService(endpointInterface="com.example.generated.PassengerManager")
public class PassengerManager implements com.example.generated.PassengerManager {
public long addPassenger(String firstName, String lastName) {
  Passenger newPassenger =  new Passenger(firstName, lastName, null, null);
 return dao.add(null, newPassenger ).getId();
}
```

##Comparing Development Approaches

* Each of the development approaches has benefits and costs, and is best suited to specific scenarios.
* You should decide on a specific development approach based on the needs of the development effort.

Strong Typing for Web Services A benefit of the top-down approach Fully worked WSDL can specify data and message
types to fine granularity, using the full power of XML schema and allowing clients as well as servers to validate message content locally as follows:

* When you generate Java from WSDL, you can map strong XML types to Java and validate those types using generated code.
* When you generate WSDL from Java, the generated types are weaker.

###Benefits of a Bottom-Up Approach

When you provide a web service interface to an existing enterprise application, you should work from Java code:

* You can use the quickest development path.
* It is a natural approach, especially when business logic has already been implemented.
* You can map existing domain models directly to WSDL with little effort.
* You can re-use a service facade as a mediator to the domain logic for other types of applications and clients.

###Benefits of a Top-Down Approach

Working from WSDL provides the following advantages:

* WSDL is better suited when the service developer is not also the author of the service.
* The strong typing is shared using the WSDL file itself.
* Interoperability is easier to achieve.
* Serializable types are expressed first in the XML schema and then mapped to one or more program languages and object models.
* Client-side validation is easier to implement.

###Deploying POJO WS Providers

There are two ways to deploy a POJO Web Service Provider:

* Use the Endpoint machinery in JAX-WS on JavaSE
* Rely on a web container that includes support for JAX-WS



### SAAJ Client

Un SOAP con adjuntos API para Java (SAAJ) es más complejo de escribir. Permite a los desarrolladores tengan acceso directo a los métodos de creación de mensajes SOAP. Puede manipular XML directamente utilizando las API de Java.

A diferencia del ejemplo en el capítulo 1 de escribir el código de cliente que utiliza JAX-RPC, escribiendo un cliente SAAJ puede ser laborioso. SAAJ permite un tamaño reducido y soporte para datos binarios; sin embargo, es difícil trabajar con en varios formatos de datos binarios.

Los pasos para crear un cliente SOAP utilizando SAAJ son los siguientes:
  1. Crear un mensaje SOAP que incluye un encabezado SOAP y el cuerpo SOAP.
  2. Añada los elementos necesarios en el encabezado SOAP y el cuerpo SOAP.
  3. Crear una conexión SOAP (URL).
  4. Envíe el mensaje SOAP al servidor SOAP.
  5. Proceso el mensaje de respuesta.

Un cliente SOAP puede ser escrito en Java con una comprensión básica de los mensajes SOAP. Un código de cliente de
el servicio HelloWorld es como sigue.
