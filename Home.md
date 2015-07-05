##Bienvenido al curso Java Web Services.

###¿Cómo me llamo?
###¿Dónde trabajo? ¿Cuál es mi puesto o rol?
###¿Cuál ha sido mi experiencia con Java?
###¿Cuál es mi expectativa del Curso?


![Dukes](http://snag.gy/LxD1C.jpg)


###Objetivos Oficiales de la certificación 
[Java EE 6 Web Services Developer Certified Expert](http://education.oracle.com/pls/web_prod-plq-dad/db_pages.getpage?page_id=5001&get_params=p_exam_id:1Z0-897&p_org_id=&lang=)

* Create an SOAP web service in a servlet container
* Create a RESTful web service in a servlet container
* Create a SOAP based web service implemented by an EJB component
* Create a RESTful web service implemented by an EJB component
* Configure JavaEE security for a SOAP web service
* Create a web service client for a SOAP based web service
* Create a web service client for a RESTful web service
* Create a SOAP based web service using Java SE platform
* Create handlers for SOAP web services
* Create low-level SOAP web services
* Use MTOM and MIME in a SOAP web service
* Use WS-Addressing with a SOAP web service
* Configure Message Level security for a SOAP web service
* Apply best practices to design and implement web services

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

###Web Services da muchos beneficios:

  1.  Independencia en plataforma: 
    Web Services are now available in nearly all platforms:
      a) Hardware: mainframe, midrange, personal and mobile devices
      b) SO: UNIX, Windows, Mainframe OS, Android, and iPhones
  2.  Re-uso de la infraestructura existente: HTTP, SMTP, and JMS protocols
  3.  Bajo acoplamiento entre los componentes de software
  4.  Reducen costos e incrementan su velocidad en de intregración.
  5.  Dejan una arquitectura abierta a protocolos de comunicación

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

Es una pila de protocolos de servicio web que se pueden utilizar para probar y ejecutar los servicios web. Toda la pila tiene 4 capas,  es decir la capa de transporte de servicio, Capa de mensajería XML, capa de descripción del servicio y capa de descubrimiento de servicios.

![](http://snag.gy/YosFK.jpg)

###The Service Transport layer

Esta capa es la de transferencia de mensajes entre las diferentes aplicaciones, Por ejemplo: HTTP, SMTP, FTP, and Blocks Extensible Exchange Protocol (BEEP).

###The XML Messaging layer

En esta capa cada punto final codifica mensajes en formato XML para que que los mensajes sean fácilmente entendidos, como ejemplo tenemos: XML-RPC y SOAP.

###The Service Description layer 

Esta capa especifica la interface al usuario del servicio, ejemplo: WSDL.

###The Service Discovery layer

Esta capa ensambla un registro comun y ofrece la funcionalidad, es esta caso: UDDI.