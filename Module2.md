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


SOAP or Simple Object Access Protocol 
SOAP is a protocol for exchanging XML-based messages over the network using application protocols like http, smtp, etc as carrier. SOAP message comprises of a SOAP envelope. The envelope can be broken into a header and a body. Header contains context related definitions like security while the body contains actual application data. A typical SOAP message looks like
```java
<?xml version="1.0"?>
<soap:Envelope xmlns:soap="http://www.w3.org/2003/05/soap-envelope">
  <soap:Header>
  </soap:Header>
  <soap:Body>
    <m:GetStockPrice xmlns:m="http://www.example.org/stock">
      <m:StockName>IBM</m:StockName>
    </m:GetStockPrice>
  </soap:Body>
</soap:Envelope>
```
###WSDL or Web Services Description Language

WSDL is a standard based XML Language which is used to describe a web service. A WSDL completely describes what public interface an web service exposes, what parameter it expects, structure of output it returns, location of web service. A WSDL defines a web service as collection of communication end points that are capable of exchanging messages. These communication end points are called ports. Port are composed of two parts.
Contains the public interface exposed by the web service. The interface contains all the methods, parameter needed to invoke them and response structure returned by them.
The second part binds the public interface to network protocol like http. The binding comprises of information like location of the public interface and message format for the service.

###SOAP communication styles

There exists two types of communication styles
* Document
* RPC
The communication style used by SOAP web service is defined in its WSDL.

In the Document style the application data which is part of soap body is sent as XML document. This document can be validated completely by a xml schema which is also part of WSDL. As XML can contain structure as per wish of service developer hence the responsibility of marshaling and unmarshaling xml payload lies at end of provider and consumer code.

In RPC style as the name suggests the consumer invokes the methods of service as if he were invoking a local method. To facilitate this the RPC message consists of list of public interface methods that a consumer can invoke. These methods are listed by names as xml elements.  The method parameters needed by these method forms sub elements of  the method element. The responisibility of marshaling/unmarshaling lies with the web service framework. The framework contains its own marshaling/unmarshaling libraries. RPC style results in tightly coupled code between application code and the web service framework, hence norm is create document style services. With Key concepts in place let see an example of how to write a soap web service using Apache CXF.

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
