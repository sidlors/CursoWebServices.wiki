###Uso de wsimport

wsimport
The wsimport tool generates JAX-WS portable artifacts, such as: 
* Service Endpoint Interface (SEI)
* Service
* Exception class mapped from wsdl:fault (if any)
* Async Reponse Bean derived from response wsdl:message (if any)
* JAXB generated value types (mapped java classes from schema types)

These artifacts can be packaged in a WAR file with the WSDL and schema documents along with the endpoint implementation to be deployed.

wsimport tool can be launched using the command line script wsimport.sh (Unix) or wsimport.bat(windows). There is also and ant task to import and compile the wsdl, see the details below.

###Command-line Syntax

wsimport [options] <wsdl>
The following table lists the wsimport options.

<table border="1" cellpadding="2" cellspacing="2">
  <tbody>
    <tr>
      <th>
      <p align="center">Option</p>
      </th>
      <th>
      <p align="center">Description</p>
      </th>
    </tr>
    <tr>
      <td>
      <p align="left"><code>-d &lt;directory&gt;</code></p>
      </td>
      <td>
      <p align="left">Specify where to place generated output files</p>
      </td>
    </tr>
    <tr>
      <td>
      <p><code>-b &lt;path&gt;</code></p>
      </td>
      <td>
      <p>Specify external JAX-WS or JAXB binding files (Each <code>&lt;file&gt;</code>
must have its own <code>-b</code>)</p>
      </td>
    </tr>
    <tr>
      <td style="vertical-align: top;">-catalog<br>
      </td>
      <td style="vertical-align: top;">Specify catalog file to resolve
external entity references, it supports TR9401, XCatalog, and OASIS XML
Catalog format. Please read the <a href="catalog.html">XML Entity and
URI Resolvers</a> document or see <span style="font-weight: bold;">wsimport_catalog</span>
sample. </td>
    </tr>
    <tr>
      <td>
      <p align="left"><code>-extension</code></p>
      </td>
      <td>
      <p align="left">allow vendor extensions (functionality not
specified by the specification). Use of extensions may result in
applications that are not portable or may not interoperate with other
implementations </p>
      </td>
    </tr>
    <tr>
      <td>
      <p><code>-help</code></p>
      </td>
      <td>
      <p>Display help</p>
      </td>
    </tr>
    <tr>
      <td>
      <p align="left"><code>-httpproxy:&lt;host&gt;:&lt;port&gt;</code></p>
      </td>
      <td>
      <p align="left">Specify an HTTP proxy server (port defaults to
8080)</p>
      </td>
    </tr>
    <tr>
      <td>
      <p align="left"><code>-keep</code></p>
      </td>
      <td>
      <p align="left">Keep generated files</p>
      </td>
    </tr>
    <tr>
      <td style="vertical-align: top;"><code>-p</code></td>
      <td style="vertical-align: top;">Specifying a target package via
this command-line option, overrides any wsdl and schema binding
customization for package name and the default package name algorithm
defined in the specification</td>
    </tr>
    <tr>
      <td>
      <p align="left"><code>-s &lt;directory&gt;</code></p>
      </td>
      <td>
      <p align="left">Specify where to place generated source files</p>
      </td>
    </tr>
    <tr>
      <td>
      <p align="left"><code>-verbose</code></p>
      </td>
      <td>
      <p align="left">Output messages about what the compiler is doing</p>
      </td>
    </tr>
    <tr>
      <td>
      <p align="left"><code>-version</code></p>
      </td>
      <td>
      <p align="left">Print version information</p>
      </td>
    </tr>
    <tr>
      <td style="vertical-align: top;"><code>-wsdllocation
&lt;location&gt;</code><br>
      </td>
      <td style="vertical-align: top;"><code>@WebService.wsdlLocation</code>
and <code>@WebServiceClient.wsdlLocation</code> value<br>
      </td>
    </tr>
  </tbody>
</table>

Option

Description

-d <directory>

Specify where to place generated output files

-b <path>

Specify external JAX-WS or JAXB binding files (Each <file> must have its own -b)

-catalog
Specify catalog file to resolve external entity references, it supports TR9401, XCatalog, and OASIS XML Catalog format. Please read the XML Entity and URI Resolvers document or see wsimport_catalog sample.
-extension

allow vendor extensions (functionality not specified by the specification). Use of extensions may result in applications that are not portable or may not interoperate with other implementations

-help

Display help

-httpproxy:<host>:<port>

Specify an HTTP proxy server (port defaults to 8080)

-keep

Keep generated files

-p	Specifying a target package via this command-line option, overrides any wsdl and schema binding customization for package name and the default package name algorithm defined in the specification
-s <directory>

Specify where to place generated source files

-verbose

Output messages about what the compiler is doing

-version

Print version information

-wsdllocation <location>
@WebService.wsdlLocation and @WebServiceClient.wsdlLocation value
Multiple JAX-WS and JAXB binding files can be specified using -b option and they can be used to customize various things like package names, bean names, etc. More information on JAX-WS and JAXB binding files can be found in the customization documentation.
Ant task
An Ant task for the wsimport tool is provided along with the tool. The attributes and elements supported by the Ant task are listed below: 
   <wsimport           
      wsdl="..."      
      destdir="directory for generated class files"
      sourcedestdir="directory for generated source files"
      keep="true|false"
      extension="true|false"
      verbose="true|false"
      version="true|false"
      wsdlLocation="..."
      catalog="catalog file"
      package="package name"
      <binding dir="..." includes="..." />
  </wsimport>

<table border="0" cellpadding="2" cellspacing="2" width="90%">
  <tbody>
    <tr valign="top">
      <td bgcolor="#ffffbd" width="15%">
      <p><b>Attribute</b></p>
      </td>
      <td bgcolor="#ffffbd" width="70%">
      <p><b>Description</b></p>
      </td>
      <td bgcolor="#ffffbd" width="15%">
      <p><b>Command line</b></p>
      </td>
    </tr>
    <tr valign="top">
      <td width="15%">
      <p><code>wsdl</code></p>
      </td>
      <td width="70%">
      <p>WSDL file</p>
      </td>
      <td width="15%">
      <p>WSDL</p>
      </td>
    </tr>
    <tr valign="top">
      <td width="15%">
      <p><code>destdir</code></p>
      </td>
      <td width="70%">
      <p>Specify where to place output generated classes</p>
      </td>
      <td width="15%">
      <p><code>-d</code></p>
      </td>
    </tr>
    <tr valign="top">
      <td width="15%">
      <pre>sourcedestdir</pre>
      </td>
      <td width="70%">
      <p>Specify where to place generated source files, keep is turned
on with this option<br>
      </p>
      </td>
      <td width="15%">
      <p><code>-s</code></p>
      </td>
    </tr>
    <tr valign="top">
      <td width="15%">
      <p><code>keep</code></p>
      </td>
      <td width="70%">
      <p>Keep generated files, tunred on with sourcedestdir option<br>
      </p>
      </td>
      <td width="15%">
      <p><code>-keep</code></p>
      </td>
    </tr>
    <tr valign="top">
      <td width="15%">
      <p><code>verbose</code></p>
      </td>
      <td width="70%">
      <p>Output messages about what the compiler is doing</p>
      </td>
      <td width="15%">
      <p><code>-verbose</code></p>
      </td>
    </tr>
    <tr valign="top">
      <td width="15%">
      <p><code>binding</code></p>
      </td>
      <td width="70%">
      <p>Specify external JAX-WS or JAXB binding files</p>
      </td>
      <td width="15%">
      <p><code>-b</code></p>
      </td>
    </tr>
    <tr valign="top">
      <td width="15%">
      <p><code>extension<br>
      </code></p>
      </td>
      <td width="70%">
      <p>allow vendor extentions (funcionality not specified by the
specification). Use of extensions may result in applications that are
not portable or may not interoperate with other implementations<br>
      </p>
      </td>
      <td width="15%">
      <p><code>-extension</code></p>
      </td>
    </tr>
    <tr>
      <td style="vertical-align: top;"><code>wsdllocation</code><br>
      </td>
      <td style="vertical-align: top;">The wsdl URI passed thru this
option will be used to set the value of <code>@WebService.wsdlLocation</code>
and <code>@WebServiceClient.wsdlLocation</code> annotation elements
on the generated SEI
and Service interface<br>
      </td>
      <td style="vertical-align: top;"><code>-wsdllocation</code><br>
      </td>
    </tr>
    <tr>
      <td style="vertical-align: top;"><code>catalog</code><br>
      </td>
      <td style="vertical-align: top;">Specify catalog file to resolve
external entity references, it supports TR9401, XCatalog, and OASIS XML
Catalog format. Additionally, ant xmlcatalog type can be used to
resolve entities, see wsimport_catalog sample.<br>
      </td>
      <td style="vertical-align: top;"><catalog><code>-catalog</code></catalog><br>
      </td>
    </tr>
    <tr>
      <td style="vertical-align: top;"><code>package</code><br>
      </td>
      <td style="vertical-align: top;">Specifies the target package</td>
      <td style="vertical-align: top;"><code>-p</code><br>
      </td>
    </tr>
  </tbody>
</table>

The binding attributes is like a path-like structure and can also be set via nested <binding> elements, respectively. Before this task can be used, a <taskdef> element needs to be added to the project as given below:

  <taskdef name="wsimport" classname="com.sun.tools.ws.ant.WsImport">
      <classpath path="jaxws.classpath"/>
  </taskdef>
where jaxws.classpath is a reference to a path-like structure, defined elsewhere in the build environment, and contains the list of classes required by the JAX-WS tools.

Examples

  <wsimport
      destdir="${build.classes.home}"
      debug="true"
      wsdl="AddNumbers.wsdl"
      binding="custom.xml"/>


The above example generates client-side artifacts for AddNumbers.wsdl, stores .class files in the ${build.classes.home} directory using the custom.xml customization file. The classpath used is xyz.jar and compiles with debug information on.

  <wsimport
      keep="true"
      sourcedestdir="${source.dir}"
      destdir="${build.classes.home}"
      wsdl="AddNumbers.wsdl">
      <binding dir="${basedir}/etc" includes="custom.xml"/>
  </wsimport>


The above example generates portable artifacts for AddNumbers.wsdl, stores .java files in the ${source.dir} directory, stores .class files in the ${build.classes.home} directory. 
Summary of Changed and Removed wsimport ant attributes

base replaced by destdir

sourceBase is replaced by sourcedestdir

wsdlFile is replaced by wsdl

httpProxy is removed. Use ant's setproxy task instead for proxy configuration.

version is removed
