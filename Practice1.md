JAX-WS proporciona las herramientas de línea de comandos WSGEN y wsimport para generar artefactos portátiles para servicios web JAX-WS. Al crear servicios web JAX-WS, usted puede comenzar con un archivo WSDL o una clase bean.

Si usted comienza con una clase de bean aplicación, utilice la herramienta de línea de comandos wsgen para generar todos los artefactos de proveedores de servicios web, incluyendo un archivo WSDL si así lo solicita.

If you start with a  WSDL file , use the  wsimport command-line tool to generate all the web services artifacts for either the server or the client. The  wsimport command-line tool processes the WSDL file with schema definitions to generate the portable artifacts, which include the service class, the service endpoint interface class, and the JAXB 2.1 classes for the corresponding XML schema.
The wsimport tool generates JAX-WS portable artifacts, such as:

1. Service Endpoint Interface (SEI)
1. Service
1. Exception class mapped from  wsdl:fault (if any)
1. Async Reponse Bean derived from response  wsdl:message (if any)
1. JAXB generated value types (mapped Java classes from schema types)

Multiple JAX-WS and JAXB binding files can be specified using  -b option and they can be used to customize various things like package names, bean names, etc.
Example:

>wsimport -p stockquote http://java.boot.by/StockQuote?wsdl

This will generate the Java artifacts and compile them by importing the  http://java.boot.by/StockQuote?wsd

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