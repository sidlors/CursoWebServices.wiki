JAX-WS proporciona las herramientas de línea de comandos WSGEN y wsimport para generar artefactos portátiles para servicios web JAX-WS. Al crear servicios web JAX-WS, usted puede comenzar con un archivo WSDL o una clase bean.

Si usted comienza con una clase de bean aplicación, utilice la herramienta de línea de comandos wsgen para generar todos los artefactos de proveedores de servicios web, incluyendo un archivo WSDL si así lo solicita.

Si usted comienza con un archivo WSDL, utilice la herramienta de línea de comandos wsimport para generar todos los artefactos de servicios Web tanto para el servidor como para el cliente. La herramienta de línea de comandos wsimport procesa el archivo WSDL con definiciones de esquema para generar los artefactos portátiles, que incluyen la clase de servicio, la clase de interfaz de punto final de servicio, y los JAXB 2.1 clases para el esquema XML correspondiente. 

La herramienta wsimport genera JAX-WS artefactos portátiles, tales como:


1. Service Endpoint Interface (SEI)
1. Service
1. Exception class mapped from  wsdl:fault (if any)
1. Async Reponse Bean derived from response  wsdl:message (if any)
1. JAXB generated value types (mapped Java classes from schema types)


>wsimport [options] <wsdl>

Options:
-d <directory>
Specify where to place generated output files
-b <path>
Specify external JAX-WS or JAXB binding files or additional schema files (Each  <file> must have its own  -b)
-B <jaxbOption>
Pass this option to JAXB schema compiler
-keep
Keep generated source code files. It is enabled when  -s option.
-p
Specifying a target package via this command-line option, overrides any wsdl and schema binding customization for package name and the default package name algorithm defined in the specification.
-s <directory>
Specify where to place generated source code files.  -keep is turned on with this option.
-wsdllocation <location>
@WebServiceClient.wsdlLocation value

Múltiples archivos JAX-WS y JAXB se pueden especificar mediante la opción -b y pueden ser utilizados para personalizar varias cosas como nombres de paquetes, nombres de bean, etc. Ejemplo:
>wsimport -p stockquote http://java.boot.by/StockQuote?wsdl

Esto generará los artefactos Java y los compila  importando el  http://java.boot.by/StockQuote?wsd

_______________________________________________________________________________

When invoking the remote methods on the stub, the client performs these steps:

1. Uses thejavax.xml.ws.WebServiceRefannotation to declare a reference to a web service.WebServiceRefuses the wsdlLocationelement to specify the URI of the deployed service’s WSDL file.

@WebServiceRef(wsdlLocation="http://localhost:8080/helloservice/hello?wsdl")
static HelloService service;

2. Retrieves a proxy to the service, also known as a port, by invokinggetHelloPorton the service.
Hello port = service.getHelloPort();
The port implements the SEI defined by the service.

3. Invokes the port’s sayHello method, passing to the service a name.

String response = port.sayHello(name);
Here’s the full source of HelloClient, located in the
<INSTALL>/javaeetutorial5/examples/jaxws/simpleclient/src/ directory.


```java

package simpleclient;
import javax.xml.ws.WebServiceRef;
import helloservice.endpoint.HelloService;
import helloservice.endpoint.Hello;
public class HelloClient {
@WebServiceRef(wsdlLocation="http://localhost:8080/
helloservice/hello?wsdl")
static HelloService service;
public static void main(String[] args) {
try {
HelloClient client = new HelloClient();
client.doTest(args);
} catch(Exception e) {
e.printStackTrace();
}
}
public void doTest(String[] args) {
try {
System.out.println("Retrieving the port from
the following service: " + service);
Hello port = service.getHelloPort();
System.out.println("Invoking the sayHello operation
on the port.");
String name;
if (args.length > 0) {
name = args[0];
} else {
name = "No Name";
}
String response = port.sayHello(name);
System.out.println(response);
} catch(Exception e) {
e.printStackTrace();
}
}
}
```