#Using JAX-WS

Objetivos Al finalizar este módulo, usted debe: 

* Comprender cómo crear servicios web utilizando JAX-WS: 
  + Bottom-up, a partir de las clases de Java 
  + Top-down, a partir de las descripciones WSDL 
* Entender cómo implementar los proveedores de servicios web utilizando JavaSE. 
* Entender cómo crear y desplegar clientes de servicios web sencillas utilizando JavaSE.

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


![](http://snag.gy/f1xwr.jpg)


##Terminología

###Namespace

XML and Namespaces Es un conjunto de nombres lógicamente relacionados en el que cada nombre debe ser único

* Facilita el acceso a nombres únicos
* Garantiza la unicidad de sus miembros reduciendo la ambigüedad en definiciones
* Antes de que un nuevo nombre se añada a un espacio de nombres, una autoridad de espacio de nombres debe asegurarse de que el nuevo nombre no existe en el espacio de nombres

En una familia existe un espacio de nombres, donde los representantes de la familia deciden que nombre tendrá cada
nuevo integrante.

Ellos se aseguran de que los nombres que identifican a cada miembro, sean únicos e irrepetibles.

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


###Java API for XML Web Services (JAX-WS):


* Es una tecnología para la creación de servicios web y clientes que se comunican mediante XML 
* Soporta servicios web orientados a mensajes y orientadas a RPC  
    + incluso servicios web RESTful, con un poco de trabajo ... 
* Se basa en gran medida en el uso de anotaciones 
* Soporta WS -I Perfil básico 1.1 
* Oculta la complejidad de la interacción de SOAP desde el desarrollador 
* Generar artefactos web de servicios utilizando la información contenida en un archivo WSDL 
* Crear interfaz de punto final de servicio (SEI) o clases de valor como archivos fuente de Java, y luego los utilizan como insumos para generar el descriptor WSDL asociado y otros artefactos portátiles

 En cualquier caso, JAX-WS genera la mayor parte del código de infraestructura requerida por el servicio.

###JAX-WS Artifacts Sun Services

![](http://snag.gy/9l6T0.jpg)

###Advanced Features of JAX-WS

* Proporciona un marco plug-in flexible para módulos de procesamiento de mensajes llamados controladores
* Proporciona bindings JAX-WS SOAP y JAX-WS XML / HTTP bindings
* Proporciona Dispatch API para aquellas aplicaciones de cliente de servicios web que trabajan a nivel de mensaje XML
* Proporciona soporte para las interacciones asíncronas
* Proporciona soporte para las interacciones con estado


###Creating a Web Service Using JAX-WS Bottom-Up Approach

Starting from a Java class:

* Para crear un servicio web que expone la funcionalidad de una aplicación existente o crear desde cero.
* Cuando comenzamos con un conjunto de componentes de la aplicación, generar los archivos de servicios web necesaria descriptivos y de infraestructura basados en la funcionalidad proporcionada por los componentes existentes.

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

Requisitos en el Java Class 
* Debe ser anotado con javax.ws.WebService 
* No debes estar declaradas final 
* No debe ser abstracta 
* Debe tener un constructor público predeterminado 
* No debe tener un método finalize 
* Debe ser público De manera predeterminada, cada método público en la clase será parte del servicio web. 
* No debe ser estática o final 
* Debe tener parámetros compatibles con [JAXB]() y volver tipos 
   + Parámetros y tipos de retorno no debe implementar la interfaz java.rmi.Remote. 
* La clase que implementa pueden utilizar thejavax.annotation.PostConstructor javax.annotation.PreDestroyannotations sobre sus métodos para el evento del ciclo de vida método callbacks.ThePostConstruct es llamado por el contenedor antes de la clase que implementa comienza a responder a clientes de servicios web.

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
  @WebService(name = "PassengerManager",  targetNamespace = "urn://Traveller/")
public interface PassengerManager {
  @WebMethod public long addPassenger( @WebParam(name = "firstName",targetNamespace = "urn://Traveller/")
  String firstName,  @WebParam(name = "lastName",  targetNamespace = "urn://Traveller/")  String lastName);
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
___________________________

##Comparación de los enfoques de desarrollo

* Cada uno de los enfoques de desarrollo tiene beneficios y costos, y es el más adecuado para escenarios específicos.
* Usted debe decidir sobre un enfoque de desarrollo específico basado en las necesidades del esfuerzo de desarrollo.

Typing fuerte para Servicios Web Una ventaja del enfoque de Top-Down totalmente trabajó WSDL puede especificar los datos y mensaje tipos de granularidad fina, utilizando todo el poder de esquema XML y permite a los clientes, así como servidores para validar el contenido del mensaje a nivel local de la siguiente manera:

* Cuando se genera Java desde WSDL, puede asignar fuertes tipos XML a Java y validar esos tipos con el código generado.
* Al generar WSDL de Java, los tipos generados son más débiles.

### Beneficios de un enfoque Bottom-Up

Al proporcionar una interfaz de servicio web para una aplicación empresarial existente, usted debe trabajar desde el código de Java:

* Puede utilizar el camino de desarrollo más rápido.
* Se trata de un enfoque natural, especialmente cuando la lógica de negocio ya ha sido implementado.
* Puede asignar modelos de dominio existentes directamente a WSDL con poco esfuerzo.
* Se puede volver a utilizar una fachada servicio como mediador a la lógica de dominio para otros tipos de aplicaciones y clientes.

### Beneficios de un enfoque de top-down

Trabajando a partir de WSDL proporciona las siguientes ventajas:

* WSDL es más adecuado cuando el desarrollador de servicio no es también el autor del servicio.
* La fuerte tipificación se comparte con el archivo WSDL en sí.
* La interoperabilidad es más fácil de lograr.
* Tipos serializables se expresan primero en el esquema XML y luego asignada a uno o más lenguajes de programación y modelos de objetos.
* Validación del lado del cliente es más fácil de implementar.

### Implementación POJO WS Proveedores

Hay dos formas de implementar un proveedor de servicios Web POJO:

* Utilice la maquinaria Punto en JAX-WS en JavaSE
* Confíe en un contenedor web que incluye soporte para JAX-WS

________________