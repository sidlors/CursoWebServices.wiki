###El protocolo SOAP

SOAP define los mensajes XML intercambiados entre el consumidor y el proveedor. SOAP es el protocolo de aplicación de servicios web estándar. Le da al mecanismo de comunicación para conectar servicios web e intercambio de datos con formato XML a través de un protocolo de red, comúnmente HTTP. 


Asi como WSDL, SOAP se basa principalmente en XML porque un mensaje SOAP es un documento XML que contiene varios elementos.

* Envelope: ( Obligatorio ) Define el inicio y fin del mensaje.

* Header: ( Opcional ) Contiene un conjunto opcional de atributos que identifican el formato del mensaje y son usados al momento de procesar el mensaje

* Body: ( Obligatorio ) Contiene los datos del mensaje en formato XML pudiendo encapsular otros formatos dentro de un atributo XML

* Fault: ( Opcional ) Contiene información acerca de errores que currieron mientras se procesaba el mensaje en el
sistema destino

En lugar de utilizar HTTP para solicitar una página web desde un navegador, SOAP envía un mensaje XML a través de una petición HTTP y recibe una respuesta a través de una respuesta HTTP. 

SOAP puede ser utilizado en un diferentes sistemas de mensajería y puede ser enviado a través de una variedad de protocolos, la prioridad de SOAP es llamadas a procedimientos remotos transportados a través de HTTP. Otros protocolos puedon ser, FTP y raw TCP/IP.

Frameworks, como CORBA, DCOM, and Java RMI, Cumplen el mismo objetivo, pero los mensajes SOAP están escritos completamente en XML por lo que son lenguaje/plataforma independientes.

SOAP tiene sus reglas propias de espacio de nombres, schema XML y procesamiento. Un mensaje SOAP es análogo a un sobre utilizado en el servicio postal. Un mensaje SOAP contiene datos XML. Espacios de nombres XML se utilizan para mantener los elementos SOAP específicos separado. Un mensaje de SOAP tiene una declaración XML, que indica la versión de XML y el formato:

< ?xml version=”1.0″ encoding=”UTF”?>

Si se utiliza una declaración XML, la versión de XML debe ser 1.0 y la codificación debe ser UTF-8 o UTF 16. Si la codificación no está presente, el mensaje SOAP se basa en XML 1.0 y la codificación UTF-8. la declaración XML no es obligatorio.

Ejemplo: 

```xml
<?xml version="1.0"?>
<soap:Envelope
xmlns:soap="http://www.w3.org/2001/12/soap-envelope"
soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
 
<soap:Header>
...
</soap:Header>
 
<soap:Body>
...
<soap:Fault>
...
</soap:Fault>
</soap:Body>
 
</soap:Envelope>
```

##WSDL


WSDL ayuda a los clientes de servicios que necesitan saber cómo enlazar un servicio automáticamente. Un contrato de servicio debe ser establecido entre el consumidor y el proveedor de servicio. 

Un WSDL publicado describe en detalle el contrato, que puede incluir _messages, operations, bindings_ y _locations_ del servicio. Cuando un servicio web está listo para su uso, su ubicación y el acceso se da a conocer a los sistemas externos. WSDL está basado en el lenguaje de descripción de interfaz (IDL), que describe la interfaz de un componente de software para otros componentes a utilizar.

En RPC, un desarrollador define una interfaz de un componente que se expone a las aplicaciones externas que no comparten el mismo lenguaje. 

Una vez que se describe una interfaz, en la mayoría de los casos una herramienta ([wsimport]())es utilizada para generar stubs cliente y  stubs del lado  del servidor para usar. La aplicación de servidor utiliza la agrupación de servidor para su ejecución del servicio, mientras que la aplicación cliente utiliza el resguardo del cliente por su invocación de servicio.

Once an interface is described, in most cases, a tool is used to generate client and server stubs for the client side and the server side, respectively, to use. The server application uses the server stub for its implementation of the service, while the client application uses the client stub for its service invocation.


###WSDL structure


WSDL consists of two parts: abstract interface and concrete implementation. While the abstract interface describes the operations and messages of a service, the concrete implementation part binds the abstract interface with a concrete network address. Thus, the two together comprise a service. 

A WSDL is an XML document with a root element named definitions. The definition includes two parts: abstract and concrete. The abstract descriptions consist oftypes, message, andportType. The concrete part consists of binding, andservice.Abstract parts describe the operations that are independent of way in which the service will be implemented, while the concrete part specifies the protocol and location of the service where it can be invoked

![](http://snag.gy/qxcOR.jpg)


The service interface is defined using the portType element. This element contains a list of operation elements that make up a Web Service. Each operation consists of one in and one out message, and optionally one fault message. All operations exchange messages between a client and a server. A message is an abstract data type that contains the data. 

Refer to listings 3-1 and 3-2 above, which highlight the elements of a basic WSDL document. The five 
major components of the WSDL and their relationships are visible.

###\<types\> element
All data types are defined inside this element types. Usually, the element types points to an external URL 
that contains an XML schema which may contain other schemas. WSDL specification does not prohibit 
the use of other type definition systems; however, it prefers the XML schema.

###\<message\> element

A message element is an abstract data type describing the input and output of an operation. It consists 
of parts that are linked to types. Each operation (@WebMethod) may contain three message types: input, 
output, and fault. Each of these message types is unique throughout the entire WSDL document. Each 
has a unique name. Inside each message, the parts define the actual types that are properly defined inside 
the <types> element specifically (RPC style) or via a schema (Document style).

###\<portType\> element

The <portType> element consists of an abstract set of operations. These operations may be supported 
by one or more endpoints. Operations are used to exchange messages between a service consumer and 
the provider. Message exchange protocol can take one of the following patterns:
 * One-way – the service endpoint receives a message
 * Request-response – the service endpoint receives a message and sends a correlated message
 * Solicit-response – the service endpoint sends a message and receives a correlated message
 * Notification – the service endpoint sends a message

###\<operation\> element

A service may have one or more operations (or methods). Each operation is independently defined with 
one input message, one output message, and an optional fault message. These messages are defined using 
the message element. Similar to a Java class definition, each operation defines a behavior of a service.

###WSDL Implementation

The <binding> element of the WSDL connects the WSDL abstract interface to concrete implementation. 
In this section, we will pay specific attention to the <binding> element where the connection takes place. 
Thus, in some way, <binding> is the central element of the entire WSDL specification. This is where the 
two worlds meet.

###\<binding\> element

Binding maps \<portType\> to a implementation specified in the <service> element. From listing 3-1, \<portType\> HelloWorld is bound to <port> HelloWorldPort inside the \<service\> element. The implementation of HelloWorld is SOAP over HTTP (\<soap:binding\>). SOAP specifies data formats and HTTP is a specific protocol to be used for the service offering.

Binding does not specify any particular language in its implementation. The way in which the service is implemented is beyond the scope of the WSDL. 

###\<service\> element
A service is a collection of network-specific addresses (\<port\>) where the service may be rendered. \<port\> and \<portType\> are linked via a \<binding\> element. The connection is critical for runtime dynamic binding between the service consumers and providers.

The \<port\> element describes the network address that enables a service consumer to interact with the service being offered. A service with multiple ports is possible; thus, the choice is left to the consumer. 

In the sample WSDL, only one port is provided and its location is specified as http://localhost:9999/javaws/hello. Note that the host name and port number can be modified at runtime to point to whichever server is hosting the service.

The following describes the linkages between the major elements of a WSDL.

![](http://snag.gy/zoQUs.jpg)

###JAXB

Con JAXB podemos
* Generate JAXB Java classes from an XML schema
* Use schema-derived JAXB classes to unmarshal and marshal XML content in a Java application
* Create a Java content tree from scratch using schema-derived JAXB classes
* Validate XML content during unmarshalling and at runtime
* Customize JAXB schema-to-Java bindings

###XML Schema


##Streaming API for XML

###Streaming API for XML (StAX)

This chapter focuses on the Streaming API for XML (StAX), a streaming Java-based, event-driven, pull-parsing API for reading and writing XML documents. StAX enables you to create bidrectional XML parsers that are fast, relatively easy to program, and have a light memory footprint.

StAX provides is the latest API in the JAXP family, and provides an alternative to SAX, DOM, TrAX, and DOM for developers looking to do high-performance stream filtering, processing, and modification, particularly with low memory and limited extensibility requirements.

The primary goal of the StAX API is to give “parsing control to the programmer by exposing a simple iterator based API. This allows the programmer to ask for
the next event (pull the event) and allows state to be stored in procedural fashion.” StAX was created to address limitations in the two most prevalent parsing
APIs, SAX and DOM.

>Note:To synopsize, StAX provides a standard, bidirectionalpull parserinterface for streaming XML processing, offering a simpler programming model than SAX and more efficient memory management than DOM. StAX enables developers to parse and modify XML streams as events, and to extend XML information models to allow application-specific additions. More detailed comparisons of StAX with several alternative APIs are provided below, in “Comparing StAX to Other JAXPAPIs.”

###Streaming Versus DOM

Generally speaking, there are two programming models for working with XML infosets: documentstreamingand thedocument object model(DOM).

The DOM model involves creating in-memory objects representing an entire document tree and the complete infoset state for an XML document. Once in memory, DOM trees can be navigated freely and parsed arbitrarily, and as such
provide maximum flexibility for developers. 

However the cost of this flexibility is a potentially large memory footprint and significant processor requirements, as the entire representation of the document must be held in memory as objects for the duration of the document processing. This may not be an issue when working with small documents, but memory and processor requirements can escalate quickly with document size.

Streaming models for XML processing are particularly useful when your application has strict memory limitations



### SAAJ Client

Un _SOAP with Attachment API for Java_ (SAAJ) permite un tamaño reducido y soporte para datos binarios; sin embargo, es difícil trabajar con en varios formatos de datos binarios. 

A diferencia del ejemplo en el capítulo anterior donde se escribio el código de cliente que utilizando JAX-RPC, ahora escribiendo un cliente SAAJ puede ser laborioso. 

Los pasos para crear un cliente SOAP utilizando SAAJ son los siguientes:
  1. Crear un mensaje SOAP que incluye un encabezado SOAP y el cuerpo SOAP.
  2. Añada los elementos necesarios en el encabezado SOAP y el cuerpo SOAP.
  3. Crear una conexión SOAP (URL).
  4. Envíe el mensaje SOAP al servidor SOAP.
  5. Proceso el mensaje de respuesta.

Un cliente SOAP puede ser escrito en Java con una comprensión básica de los mensajes SOAP. Un código de cliente de
el servicio HelloWorld es como sigue.