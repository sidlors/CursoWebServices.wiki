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


##WSDL

WSDL assists service clients that need to know how to bind a service automatically. A service contract must be established between the service consumer and provider. A published WSDL describes in detail the contract, which may include messages, operations, bindings and locations of the service.

When a Web Service is ready for use, its location and access are made known to external systems. 
WSDL is based on the Interface Description Language (IDL), which describes the interface of a software component for other components to use. In RPC, a developer defines an interface of a component to be exposed to external applications that do not share the same language. 

Once an interface is described, in most cases, a tool is used to generate client and server stubs for the client side and the server side, respectively, to use. The server application uses the server stub for its implementation of the service, while the client application uses the client stub for its service invocation.


###WSDL structure


WSDL consists of two parts: abstract interface and concrete implementation. While the abstract interface describes the operations and messages of a service, the concrete implementation part binds the abstract interface with a concrete network address. Thus, the two together comprise a service. 

A WSDL is an XML document with a root element named definitions. The definition includes two parts: abstract and concrete. The abstract descriptions consist oftypes, message, andportType. The concrete part consists of binding, andservice.Abstract parts describe the operations that are independent of way in which the service will be implemented, while the concrete part specifies the protocol and location of the service where it can be invoked

![](http://snag.gy/qxcOR.jpg)

