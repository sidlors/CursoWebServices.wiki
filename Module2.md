#Using JAX-WS

Objectives On completion of this module, you should:
* Understand how to create web services using JAX-WS:
  > Bottom-up, starting from Java classes
  > Top-down, starting from WSDL descriptions
* Understand how to deploy web services providers using JavaSE.
* Understand how to create and deploy simple web services clients using JavaSE.

###Java API for XML Web Services (JAX-WS):

* Is a technology for building web services and clients that communicate using XML
* Supports message-oriented and RPC-oriented web services
  > even RESTful web services, with a bit of work...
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
   > Parameters and return types must not implement the java.rmi.Remote interface.

##Generating Portable Artifacts
###WSDL Description and Supporting Files

* JAX-WS might need additional artifacts to support the web service provider:
  > JAXB classes, to represent SOAP messages
  > A WSDL file, for clients to access the web service
* These can be generated using apt or wsgen
 > apt [-d outputDir] sourceFile ...
wsgen [-d outputDir] classFile ...
  > JAX-WS can deliver WSDL descriptions dynamically:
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
###Schema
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
 
 Respose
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