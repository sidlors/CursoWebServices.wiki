##Estrategias de Desarrollos de Servicios Soap.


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

###Creating a Web Service Using JAX-WS Bottom-Up Approach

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

