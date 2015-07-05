###WS-I (Web Services Interoperability)

Dentro de la arquitectura SOA para la implementación de Servicios Web, la interoperabilidad es tal vez el principio más importante. Como método de implementación de SOA, Web Services debe ofrecer importantes beneficios de interoperabilidad, y permitir la ejecución de servicios Web distribuidos en múltiples plataformas de software y arquitecturas de hardware.

Su objetivo es fomentar y promover la Interoperabilidad de Servicios Web  sobre cualquier plataforma, sobre aplicaciones, y sobre lenguajes de programación.

Hay varios estándares que necesitan ser coordinados para llevar a buen término las cuestiones de interoperabilidad de servicios. Dichos estándares se están desarrollando en paralelo y de manera independiente. Para superar estas cuestiones, la WS-I ha desarrollado el concepto de 'perfil' (profile) La WS-I define un perfil como:

Un conjunto de definiciones/especificaciones comúnmente aceptadas por la industria y a partir del apoyo a estándares basados en XML, junto con un conjunto de indicaciones que recomiendan cómo se deben usar las especificaciones para desarrollar servicios web interoperables entre sí.

1. [WS-I Basic Profile 1.0](http://www.ws-i.org/Profiles/BasicProfile-1.0-2004-04-16.html)
1. [WS-I Basic Profile 1.1](http://www.ws-i.org/Profiles/BasicProfile-1.1.html)
1. [WS-I Basic Profile 1.2](http://ws-i.org/Profiles/BasicProfile-1.2-2010-11-09.html)

[WS-I Basic Profile 1.0](http://www.ws-i.org/Profiles/BasicProfile-1.0-2004-04-16.html)  es una especificación que consta de un conjunto de especificaciones de servicios web no propietario junto con aclaraciones, ajustes, interpretaciones y ampliaciones de las especificaciones que promueven la interoperabilidad, como SOAP y WSDL.

###El protocolo SOAP

SOAP define los mensajes XML intercambiados entre el consumidor y el proveedor. SOAP es el protocolo de aplicación de servicios web estándar. Le da al mecanismo de comunicación para conectar servicios web e intercambio de datos con formato XML a través de un protocolo de red, comúnmente HTTP. 


Asi como WSDL, SOAP se basa principalmente en XML porque un mensaje SOAP es un documento XML que contiene varios elementos.

* Envelope: ( Obligatorio ) Define el inicio y fin del mensaje.

* Header: ( Opcional ) Contiene un conjunto opcional de atributos que identifican el formato del mensaje y son usados al momento de procesar el mensaje

* Body: ( Obligatorio ) Contiene los datos del mensaje en formato XML pudiendo encapsular otros formatos dentro de un atributo XML

* Fault: ( Opcional ) Contiene información acerca de errores que currieron mientras se procesaba el mensaje en el
sistema destino

En lugar de utilizar HTTP para solicitar una página web desde un navegador, SOAP envía un mensaje XML a través de una petición HTTP y recibe una respuesta a través de una respuesta HTTP. 

SOAP puede ser utilizado en un diferentes sistemas de mensajería y puede ser enviado a través de una variedad de protocolos, la prioridad de SOAP es llamadas a procedimientos remotos transportados a través de HTTP. Otros protocolos pueden ser: _SMTP_, _FTP_ e incluso _Raw TCP/IP_.

![](http://snag.gy/99xx2.jpg)

Frameworks, como CORBA, DCOM, and Java RMI, Cumplen el mismo objetivo, pero los mensajes SOAP están escritos completamente en XML por lo que son lenguaje/plataforma independientes.

SOAP tiene sus reglas propias de espacio de nombres, schema XML y procesamiento. Un mensaje SOAP es análogo a un sobre utilizado en el servicio postal. Un mensaje SOAP contiene datos XML. Espacios de nombres XML se utilizan para mantener los elementos SOAP específicos separado. Un mensaje de SOAP tiene una declaración XML, que indica la versión de XML y el formato:
```xml
<?xml version=”1.0″ encoding=”UTF”?>
```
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

Una vez que se describe una interfaz, en la mayoría de los casos una herramienta ([wsimport]()) es utilizada para generar stubs cliente y  proxy del lado  del servidor. La aplicación de servidor utiliza la agrupación de servidor para su ejecución del servicio, mientras que la aplicación cliente utiliza el resguardo del cliente por su invocación de servicio.

###Estructura WSDL 


WSDL se compone de dos partes: la interfaz abstracta y concreta. Mientras que la interfaz abstracta describe las operaciones y mensajes de un servicio, la parte concreta se une la interfaz abstracta con una dirección de red concreto. Por lo tanto, los dos juntos comprenden un servicio.

Un WSDL es un documento XML con un elemento raíz llamado definitions. 

**definitions** incluye dos partes: [abstract](#wsdl-parte-abstracta) y [concrete](#wsdl-implementacion-concreta). Las descripciones abstractas consisten en types, message, y portType. La parte concreta se compone de binding y service. 

Abstract describen las operaciones que son independientes del modo en que  servicio sera implementado, mientras que la parte de concrete especifica el protocolo y la ubicación del servicio donde puede ser invocado


![](http://snag.gy/qxcOR.jpg)


La interfaz de servicio se define utilizando el elemento __portType__. Este elemento contiene una lista de elementos de operación que conforman un servicio Web. Cada operación consiste en una entrada y una salida de mensajes, y opcionalmente, un mensaje de fallo. Todas las operaciones intercambian mensajes entre cliente y servidor. Un mensaje es un tipo abstracto que contiene los datos.

##WSDL parte abstracta

###\<types\> element

Todos los tipos de datos se definen dentro de este \<types\>. Por lo general, los tipos de elementos apunta a un URL externo que contiene un esquema XML que puede contener otros esquemas. La especificación WSDL no prohíbe el uso de otros sistemas de tipo de definición; sin embargo, este se prefiere el esquema XML.

###\<message\> element

Un elemento de \<message\> es un tipo de datos abstracto que describe la entrada y la salida de una operación. Se compone de partes que están vinculados a los types. Cada operación (@WebMethod) puede contener tres tipos de mensajes: de entrada, de salida, y de fallo. Cada uno de estos tipos de mensajes es único en todo el documento WSDL. Cada uno tiene un nombre único. Dentro de cada mensaje, las partes definen los tipos reales que son propiamente definidos de \<types\>, espeficicamente (RPC style) o por medio de un esquema (Document style).

###\<portType\> element

El elemento \<portType\> consiste en un conjunto abstracto de las operaciones. Estas operaciones pueden ser soportadas por uno o más endpoints. Las operaciones se utilizan para el intercambio de mensajes entre un consumidor de servicios y el proveedor. Protocolo de intercambio de mensajes puede tomar uno de los siguientes patrones: 
* _One-way_ - el extremo de servicio recibe un mensaje 
* _Request-response_ - el extremo de servicio recibe un mensaje y envía un mensaje correlacionado 
* _Solicit-response_ - el extremo de servicio envía un mensaje y recibe un mensaje correlacionado 
* _Notification_ - el extremo de servicio envía un mensaje

![](http://snag.gy/KQvUl.jpg)

###\<operation\> element

Un servicio puede tener una o más operaciones (o métodos). Cada operación se define independientemente con un mensaje de entrada, un mensaje de salida, y un mensaje de fallo opcional. Estos mensajes se definen mediante el elemento \<message \>. Similar a una definición de clases Java, cada operación define un comportamiento de un servicio.

##WSDL implementación concreta

El elemento \<binding\> del WSDL conecta la interfaz abstracta WSDL para la implementación concreta. En esta sección, vamos a prestar atención específica al elemento \<binding\>, donde la conexión se lleva a cabo. Esto, de alguna manera, \<binding\> es el elemento central de toda la especificación WSDL. Aquí es donde los dos "mundos" se encuentran.

###\<binding\> element

Binding mapea \<portType\> a una aplicación especificada en el elemento \<service\>.  \<portType\> HelloWorld está referido a \<port\> HelloWorld dentro del elemento \<service\> . La implementación de HelloWorld es SOAP a través de HTTP (\<soap:binding\>). SOAP especifica los formatos de datos y HTTP es un protocolo específico que se utilizará para la oferta de servicios.

Binding  no especifica ningún idioma en particular en su implementación. La forma en que se implementa el servicio está más allá del alcance de la WSDL.

###\<service\> element

Un \<service\> es una colección de direcciones específicas de red (\<port\>) donde el servicio puede ser despachado. \<port\> y \<portType\> están vinculados a través de un elemento \<binding\. El elemento \<port\> describe la dirección de red que permite a un consumidor de servicios de interactuar con el servicio que se ofrece. 

Un servicio con múltiples puertos es posible; Por lo tanto, la elección se deja al consumidor.

![](http://snag.gy/zoQUs.jpg)


![](http://snag.gy/z811V.jpg)

###XML Schema

* XML Schema es una alternativa basada en XML de DTD. 
* Los esquemas XML son mucho más poderosas que los DTD. 
* El lenguaje de esquema XML también se conoce como definición de esquemas XML (XSD). 
* Tipos de datos Soporte esquemas XML 

Una de la mayor fortaleza de esquemas XML es el apoyo a los tipos de datos. Con soporte para tipos de datos: 

* Es más fácil describir el contenido del documento admisible 
* Es más fácil para validar la exactitud de los datos 
* Es más fácil trabajar con los datos en una base de datos 
* Es más fácil definir las facetas de datos (restricciones a los datos) 
* Es más fácil para definir patrones de datos (formatos de datos) 
* Es más fácil para convertir datos entre diferentes tipos de datos


###JAXB

Con JAXB podemos
* Generate JAXB Java classes from an XML schema
* Use schema-derived JAXB classes to unmarshal and marshal XML content in a Java application
* Create a Java content tree from scratch using schema-derived JAXB classes
* Validate XML content during unmarshalling and at runtime
* Customize JAXB schema-to-Java bindings



##Streaming API for XML

###Streaming API for XML (StAX)


Which API offers a simpler programming model than SAX and more efficient memory management than DOM?

The StAX APIs defined in javax.xml.stream provide a streaming Java technology-based, event-driven, pull-parsing API for reading and writing XML documents. StAX offers a simpler programming model than SAX and more efficient memory management than DOM.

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

### JAXR (Java API for XML Registries)



Java API for XML Registries (JAXR) define una API estándar para las aplicaciones de la plataforma Java para acceder e interactuar programáticamente con diversos tipos de registros de metadatos. La API de JAXR se desarrolló bajo el Java Community Process como JSR 93.

JAXR proporciona una API de Java uniforme y estándar para acceder a diferentes tipos de registros de metadatos basados en XML. Las implementaciones actuales de JAXR soportan ebXML Registry versión 2.0 y UDDI versión 2.0. Más tipos de registros podrían ser definidos en el futuro. JAXR proporciona una API para que los clientes interactúen con registros XML y una interfaz de proveedor de servicios (SPI) para los proveedores de registros para que puedan conectar sus implementaciones de registro. La API de JAXR aísla el código de la aplicación del mecanismo de registro subyacente. Al escribir un cliente basado en JAXR para navegar o llenar un registro, el código no tiene que cambiar si el registro cambia, por ejemplo, de UDDI a ebXML.

Which API provides interfaces for managing the life cycle of registry objects?

The Java API for XML Registries (JAXR) gives you a uniform way to use business registries that are based on open standards (such as ebXML) or industry consortium-led specifications (such as UDDI). It provides interfaces for managing the life cycle of registry objects. Every JAXR RegistryObject has a unique key.

Key - Represents a unique key that identifies a RegistryObject. Must be a DCE 128 UUID (Universal Unique IDentifier). Getter method: RegistryObject.getKey.