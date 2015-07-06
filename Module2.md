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


