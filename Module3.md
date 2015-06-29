###El protocolo SOAP

SOAP defines the XML messages exchanged between the consumer and the provider . SOAP is the standard web services application protocol. It gives the communication mechanism to connect web services and exchanging formatted XML data across a network protocol, commonly HTTP.

Like WSDL, SOAP relies heavily on XML because a SOAP message is an XML document containing several elements ( envelope, header, body, etc). Instead of using HTTP to request a web page from a browser, SOAP sends an XML message via a HTTP request and receives a reply via a HTTP response.

SOAP was implemented as a plug-in to many middleware platforms and enabled data exchange over the Internet in addition to intranet. The initial emphasis on RPC thus allowed SOAP to become widely implemented as a wire-protocol over the Internet. Eventually, the need for interactions other than RPC led to the Documentation type of exchange. 

Protocols other than HTTP have also emerged over the years (e.g., SMTP and JMS). SOAP Version 1.2 is a lightweight protocol intended for exchanging structured information in a decentralized, distributed environment (http://www.w3.org/TR/soap12-part1/#intro). SOAP specifications provide a formal set of conventions that governs how SOAP messages are generated and accepted by SOAP nodes (i.e., senders, receivers and intermediaries).

SOAP is designed to connect to a distributed services and these connected services can be built by using whatever/any combination of hardware and software that supports a given transport protocol.

Whereas SOAP can be used in a different messaging systems and can be sent via a variety of protocols, the priority of SOAP is remote procedure calls transported via HTTP.

By SOAP client applications are easily connect to remote services and invoke the remote methods.

Frameworks, like CORBA, DCOM, and Java RMI, give same functionality to the SOAP, but SOAP messages are written completely in XML so they are language and platform independent.

Describe the SOAP Message Structure along with their elements ?

A SOAP XML document instance, which is called a SOAP message, is generally carried as the charge/payload of some other protocol.

For example, the most common way to exchange SOAP messages is via HTTP, used by web browsers to access HTML web pages. SOAP messages are exchanged between applications on a network. HTTP is a useful way of sending and receiving SOAP Messages. By other network protocol these messages are carried out, such as FTP and raw TCP/IP.

A SOAP message is enclosed in a SOAP envelope that contains a SOAP header and a SOAP body. The SOAP body is mandatory, whereas the SOAP header is optional. The SOAP message is the basic unit of communication between SOAP nodes. A SOAP node can transmit, receive or relay a SOAP message. 

A SOAP message is a type of XML document. SOAP has its own Namespace, XML schema and processing rules. A SOAP message is analogous to an envelope used in postal service. A SOAP message contains XML data. XML namespaces are used to keep SOAP specific elements separate.
A Soap message have a XML declaration, that states the version of XML and the format:

< ?xml version=”1.0″ encoding=”UTF”?>

If an XML declaration is used, the version of XML must be 1.0 and the encoding must be UTF-8 or UTF 16. If encoding is not present, the SOAP message is based on XML 1.0 and the UTF-8. An XML declaration is not mandatory.

A SOAP message contain the following elements:

Envelope
It defines the message and the namespace used in the document. This is a compulsory root element.

Header
It enclose any optional attributes of the message or application-specific infrastructure such as security information or network routing.

Body
It include the message being exchanged between applications.

Fault
It gives information about errors that occur while the message is handled. This is optional element.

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

SOAP defines in what way messages can be structured and processed by a software that is independent of any programming language and thus aid interoperability between applications written in different languages that running on different operating systems.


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