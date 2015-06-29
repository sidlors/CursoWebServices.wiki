##Bienvenido al curso Java Web Services.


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
![comp2](http://tinyurl.com/o49sso9)

________________________________________________________

###Web services 

Introducir un conjunto de especificaciones y APIs para la comunicación entre aplicaciones a través de Internet.

![](http://snag.gy/9q8it.jpg)

###Conceptual Model

![](http://snag.gy/7u8tc.jpg)

###Exposing Business Logic as Web Services

![](http://snag.gy/8mxb9.jpg)

###Modelos De Servicios

Hay dos modelos de arquitectura de servicios web: 

* Simple Object Access Protocol (SOAP) -Estilo tradicional de desarrollo de Web Services basado en mensajes XML y definición
de estructura y contenido a través de documentos WSDL y XSD. Utiliza el protocolo de intercambio de
mensajería SOAP. Estan implementados por el API JAX-WS

* Representational State Transfer (REST) - Representational State Transfer (RESTful) es usado para transacciones simples y escenarios de integración adhoc. Intercambian mensajes en diferentes formatos sobre HTTP y no necesitan de una definición de estructura y/o contenido. Estan implementados por el API JAX-RS

Características comunes de los dos modelos son los siguientes: 

* El uso de XML 
* Confíe en HTTP como una diferencia clave protocolo de transporte entre los dos modelos: 
* Servicios web basados en SOAP tienen  definición formal de servicio (utilizando WSDL)


Big Web Services y RESTful no comparten los mismos criterios de implementación e integración. Estan diseñados para propósitos distintos y su uso debe estar justificado por las necesidades técnicas y de negocio.

![](http://snag.gy/kP7zU.jpg)

Oracle dice:

![](http://snag.gy/Y7dpU.jpg)

##Modelo SOAP

A web service protocol stack is a set of various protocols that can be used to test and execute web services. The whole stack has layers which are four in number i.e. Service Transport Layer, XML Messaging Layer, Service Description Layer and Service Discovery layer.

![](http://snag.gy/YosFK.jpg)

###The Service Transport layer

This layer transfer messages between different applications, For example: HTTP, SMTP, FTP, and Blocks Extensible Exchange Protocol (BEEP).

###The XML Messaging layer

This layer at each end encodes messages in XML format so that messages can be easily understood , For example: XML-RPC and SOAP.

###The Service Description layer 

This layer specify the user interface to a web service, For example: WSDL.

###The Service Discovery layer

This layer assemble services to a common registry and offer plain publish functionality, For example: UDDI.

