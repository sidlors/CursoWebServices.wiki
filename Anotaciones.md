Resumen de Anotaciones JAX-WS

<table cellspacing="0" cellpadding="4" class="rotate" width="100%" frame="border" border="1" rules="all"><caption>Table 1. Web services
Metadata Annotations (JSR 181). Describes the supported
Web services metadata annotations and their associated properties. </caption>
<thead align="left">
<tr>
<th valign="top" width="17.803030303030305%" id="N101F1">Annotation class</th>

<th valign="top" width="43.56060606060606%" id="N101F9">Annotation</th>

<th valign="top" width="38.63636363636363%" id="N10201">Properties</th>

</tr>

</thead>

<tbody>
<tr>
<td valign="top" width="17.803030303030305%" headers="N101F1 "><samp class="codeph">javax.jws. WebService</samp></td>

<td valign="top" width="43.56060606060606%" headers="N101F9 ">The <strong>@WebService</strong> annotation marks a Java class as implementing a Web
service or marks a service endpoint interface (SEI) as implementing
a Web service interface.<p><strong>Important:</strong></p>
<p>• A Java class that implements a Web service must
specify either the @WebService or @WebServiceProvider annotation.
Both annotations cannot be present.</p>
<p>This annotation is applicable
on a client or server SEI or a server endpoint implementation class.</p>
<p>•
If the annotation references an SEI through the <samp class="codeph">endpointInterface</samp> attribute,
the SEI must also be annotated with the @WebService annotation. </p>
<p>•
See the exposing methods in SEI-based JAX-WS Web services information
to learn about best practices for using the @WebService and @WebMethod
annotations on a service endpoint implementation to specify Java methods that you want to expose
as JAX-WS Web services. </p>
</td>

<td valign="top" width="38.63636363636363%" headers="N10201 "><ul>
<li>Annotation target: Type</li>

<li>Properties: <dl>
<dt class="dlterm"><span class="parmname">- name</span> </dt>

<dd>The name of the <samp class="codeph">wsdl:portType</samp>. The default value
is the unqualified name of the Java class
or interface. (String)</dd>


<dt class="dlterm"><span class="parmname">- targetNamespace</span> </dt>

<dd>Specifies the XML namespace of the WSDL and XML elements generated
from the Web service. The default value is the namespace mapped from
the package name containing the Web service. (String)</dd>


<dt class="dlterm"><span class="parmname">- serviceName</span> </dt>

<dd>Specifies the service name of the Web service: <samp class="codeph">wsdl:service</samp>.
The default value is the simple name of the Java class + <em>Service</em>. (String)</dd>


<dt class="dlterm"><span class="parmname">- endpointInterface</span> </dt>

<dd>Specifies the qualified name of the service endpoint interface
that defines the services' abstract Web service contract. If specified,
the service endpoint interface is used to determine the abstract WSDL
contract. (String)</dd>


<dt class="dlterm"><span class="parmname">- portName</span> </dt>

<dd>The <samp class="codeph">wsdl:portName</samp>. The default value is WebService.name
+<em>Port </em>. (String)</dd>


<dt class="dlterm"><span class="parmname">- wsdlLocation</span> </dt>

<dd>Specifies the Web address of the WSDL document defining the Web
service. The Web address is either relative or absolute. (String)</dd>

</dl>
</li>

</ul>
</td>

</tr>

<tr>
<td valign="top" width="17.803030303030305%" headers="N101F1 "><samp class="codeph">javax.jws. WebMethod</samp></td>

<td valign="top" width="43.56060606060606%" headers="N101F9 ">The <strong>@WebMethod</strong> annotation denotes a method
that is a Web service operation.<p>Apply this annotation to methods
on a client or server Service Endpoint Interface (SEI) or a server
endpoint implementation class.</p>
<div class="p"><img src="../../solaris.gif" alt="[Solaris]" width="61" height="13"> <img src="../../hpux.gif" alt="[HP-UX]" width="61" height="13"> <img src="../../ngfp7.gif" alt="[Fix Pack 7 or later]" width="61" height="13"> <div class="note"><img src="../../spn_gotcha.gif" alt="Avoid trouble" width="16" height="16">  <span class="notetitle">Avoid trouble:</span> <span>Beginning with Sun and HP JDK Version
1.6 containing JAX-WS tooling Version 2.1.6, the behavior of the JAX-WS
runtime environments and tooling has changed in how it determines
which methods are exposed as Web services operations in an effort
to better adhere to the JAX-WS specifications. Applications that might
be affected by this change include Web services applications that
do not specify a WSDL file or an explicit service endpoint interface
(SEI). To learn more, see the exposing methods in SEI-based JAX-WS
Web services information. </span><span class="stealth">gotcha</span></div>
</div>
</td>

<td valign="top" width="38.63636363636363%" headers="N10201 "><ul>
<li>Annotation target: Method</li>

<li>Properties: <dl>
<dt class="dlterm"><span class="parmname">- operationName</span> </dt>

<dd>Specifies the name of the <samp class="codeph">wsdl:operation</samp> matching
this method. The default value is the name of Java method. (String)</dd>


<dt class="dlterm"><span class="parmname">- action</span> </dt>

<dd>Defines the action for this operation. For SOAP bindings, this
value determines the value of the SOAPAction header <span> <img src="../../delta.gif" alt="[Updated in September 2013]" width="9" height="9"> and
must be explicitly set <img src="../../deltaend.gif" alt="[Updated in September 2013]" width="9" height="9"><div style="display:none">sep2013</div> </span>.</dd>


<dt class="dlterm"><span class="parmname">- exclude</span> </dt>

<dd>Specifies whether to exclude a method from the Web service. The
default value is <samp class="codeph">false</samp>. (Boolean)</dd>

</dl>
</li>

</ul>
</td>

</tr>

<tr>
<td valign="top" width="17.803030303030305%" headers="N101F1 "><samp class="codeph">javax.jws. Oneway</samp></td>

<td valign="top" width="43.56060606060606%" headers="N101F9 ">The <strong>@Oneway</strong> annotation denotes a method
as a Web service one-way operation that only has an input message
and no output message. <p>Apply this annotation to methods on a client
or server Service Endpoint Interface (SEI) or a server endpoint implementation
class. </p>
</td>

<td valign="top" width="38.63636363636363%" headers="N10201 "><ul>
<li>Annotation target: Method</li>

<li>There are no properties on the Oneway annotation.</li>

</ul>
</td>

</tr>

<tr>
<td valign="top" width="17.803030303030305%" headers="N101F1 "><samp class="codeph">javax.jws. WebParam</samp></td>

<td valign="top" width="43.56060606060606%" headers="N101F9 ">The <strong>@WebParam</strong> annotation customizes the
mapping of an individual parameter to a Web service message part and
XML element.<p>Apply this annotation to methods on a client or server
Service Endpoint Interface (SEI) or a server endpoint implementation
class.</p>
</td>

<td valign="top" width="38.63636363636363%" headers="N10201 "><ul>
<li>Annotation target: Parameter</li>

<li>Properties: <dl>
<dt class="dlterm"><span class="parmname">- name</span> </dt>

<dd>The name of the parameter. If the operation is remote procedure
call (RPC) style and the <samp class="codeph">partName</samp> attribute is not
specified, then this is the name of the <samp class="codeph">wsdl:part</samp> attribute
representing the parameter. If the operation is document style or
the parameter maps to a header, then <samp class="codeph">-name</samp> is the
local name of the XML element representing the parameter. This attribute
is required if the operation is document style, the parameter style
is <samp class="codeph">BARE</samp>, and the mode is <samp class="codeph">OUT</samp> or <samp class="codeph">INOUT</samp>.
(String)</dd>


<dt class="dlterm"><span class="parmname">- partName</span> </dt>

<dd>Defines the name of <samp class="codeph">wsdl:part</samp> attribute representing
this parameter. This is only used if the operation is RPC style, or
the operation is document style and the parameter style is <samp class="codeph">BARE</samp>.
(String)</dd>


<dt class="dlterm"><span class="parmname">- targetNamespace</span> </dt>

<dd>Specifies the XML namespace of the XML element for the parameter.
Applies only for document bindings when the attribute maps to an XML
element. The default value is the <samp class="codeph">targetNamespace</samp> for
the Web service. (String)</dd>


<dt class="dlterm"><span class="parmname">- mode</span> </dt>

<dd>The value represents the direction the parameter flows for this
method. Valid values are <samp class="codeph">IN</samp>, <samp class="codeph">INOUT</samp>,
and <samp class="codeph">OUT</samp>. (String)</dd>


<dt class="dlterm"><span class="parmname">- header</span> </dt>

<dd>Specifies whether the parameter is in a message header rather
than a message body. The default value is <samp class="codeph">false</samp>.
(Boolean)</dd>

</dl>
</li>

</ul>
</td>

</tr>

<tr>
<td valign="top" width="17.803030303030305%" headers="N101F1 "><samp class="codeph">javax.jws. WebResult</samp></td>

<td valign="top" width="43.56060606060606%" headers="N101F9 ">The <strong>@WebResult</strong> annotation customizes
the mapping of a return value to a WSDL part or XML element.<p>Apply
this annotation to methods on a client or server Service Endpoint
Interface (SEI) or a server endpoint implementation class.</p>
</td>

<td valign="top" width="38.63636363636363%" headers="N10201 "><ul>
<li>Annotation target: Method</li>

<li>Properties: <dl>
<dt class="dlterm"><span class="parmname">- name</span> </dt>

<dd>Specifies the name of the return value as it is listed in the
WSDL file and found in messages on the wire. For RPC bindings, this
is the name of the <samp class="codeph">wsdl:part</samp> attribute representing
the return value. For document bindings, the <samp class="codeph">-name</samp> parameter
is the local name of the XML element representing the return value.
The default value is <samp class="codeph">return</samp> for RPC and DOCUMENT/WRAPPED
bindings. The default value is the method name + <samp class="codeph">Response</samp> for
DOCUMENT/BARE bindings. (String)</dd>


<dt class="dlterm"><span class="parmname">- targetNamespace</span> </dt>

<dd>Specifies the XML namespace for the return value. This parameter
is only used if the operation is RPC style or if the operation is
DOCUMENT style and the parameter style is BARE. (String)</dd>


<dt class="dlterm"><span class="parmname">- header</span> </dt>

<dd>Specifies whether the result is carried in a header. The default
value is <samp class="codeph">false</samp>. (Boolean)</dd>


<dt class="dlterm"><span class="parmname">- partName</span> </dt>

<dd>Specifies the part name for the result with RPC or DOCUMENT/BARE
operations. The default value is <samp class="codeph">@WebResult.name</samp>.
(String)</dd>

</dl>
</li>

</ul>
</td>

</tr>

<tr>
<td valign="top" width="17.803030303030305%" headers="N101F1 "><samp class="codeph">javax.jws. HandlerChain</samp></td>

<td valign="top" width="43.56060606060606%" headers="N101F9 ">The <strong>@HandlerChain</strong> annotation associates
the Web service with an externally defined handler chain.<p> You can
only configure the server side handler by using the @HandlerChain
annotation on the Service Endpoint Interface (SEI) or the server endpoint
implementation class.  </p>
<p>Use one of several ways to configure
a client side handler. You can configure a client side handler by
using the @HandlerChain annotation on the generated service class
or SEI. Additionally, you can programmatically register your own implementation
of the HandlerResolver interface on the Service, or programmatically
set the handler chain on the Binding object. </p>
</td>

<td valign="top" width="38.63636363636363%" headers="N10201 "><ul>
<li>Annotation target: Type</li>

<li>Properties: <dl>
<dt class="dlterm"><span class="parmname">- file</span> </dt>

<dd>Specifies the location of the handler chain file. The file location
is either an absolute java.net.URL in external form or a relative
path from the class file. (String) </dd>


<dt class="dlterm"><span class="parmname">- name</span> </dt>

<dd>Specifies the name of the handler chain in the configuration file.
(String)</dd>

</dl>
</li>

</ul>
</td>

</tr>

<tr>
<td valign="top" width="17.803030303030305%" headers="N101F1 "><samp class="codeph">javax.jws. SOAPBinding</samp></td>

<td valign="top" width="43.56060606060606%" headers="N101F9 ">The <strong>@SOAPBinding</strong> annotation specifies
the mapping of the Web service onto the SOAP message protocol.<p>Apply
this annotation to a type or methods on a client or server Service
Endpoint Interface (SEI) or a server endpoint implementation class.</p>
<p>The
method level annotation is limited in what it can specify and is only
used if the <samp class="codeph">style</samp> property is <samp class="codeph">DOCUMENT</samp>.
If the method level annotation is not specified, the <strong>@SOAPBinding</strong> behavior
from the type is used.</p>
</td>

<td valign="top" width="38.63636363636363%" headers="N10201 "><ul>
<li>Annotation target: Type or Method</li>

<li>Properties: <dl>
<dt class="dlterm"><span class="parmname">- style</span> </dt>

<dd>Defines encoding style for messages sent to and from the Web service.
The valid values are <samp class="codeph">DOCUMENT</samp> and <samp class="codeph">RPC</samp>.
The default value is <samp class="codeph">DOCUMENT</samp>. (String)</dd>


<dt class="dlterm"><span class="parmname">- use</span> </dt>

<dd>Defines the formatting used for messages sent to and from the
Web service. The default value is <samp class="codeph">LITERAL</samp>. <samp class="codeph">ENCODED</samp> is
not supported. (String)</dd>


<dt class="dlterm"><span class="parmname">- parameterStyle</span> </dt>

<dd>Determines whether the method's parameters represent the entire
message body or whether parameters are elements wrapped inside a top-level
element named after the operation. Valid values are <samp class="codeph">WRAPPED</samp> or <samp class="codeph">BARE</samp>.
You can only use the <samp class="codeph">BARE</samp> value with <samp class="codeph">DOCUMENT</samp> style
bindings. The default value is <samp class="codeph">WRAPPED</samp>. (String)</dd>

</dl>
</li>

</ul>
</td>

</tr>

</tbody>

</table>