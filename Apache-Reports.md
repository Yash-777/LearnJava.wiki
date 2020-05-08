

#### The Apache™ FOP Project <sup>[`xmlgraphics/fop/trunk`](http://svn.apache.org/viewvc/xmlgraphics/fop/trunk/fop/)</sup>

 * [Configuration File Basics](https://xmlgraphics.apache.org/fop/0.95/configuration.html) <sup>[`fop.xconf`](http://svn.apache.org/viewvc/xmlgraphics/fop/trunk/fop/conf/fop.xconf?revision=1735268&view=markup)</sup>
 * [Upgrading from Version 1.1](https://xmlgraphics.apache.org/fop/2.4/upgrading.html) 
 * [Apache™ FOP: Embedding with Examples](https://xmlgraphics.apache.org/fop/0.95/embedding.html#config-internal)

Example: Find below used xml file over [here...](http://svn.apache.org/viewvc/xmlgraphics/fop/trunk/fop/examples/embedding/xml/)

```java
public static void main(String[] args) {
    try {
        // Setup directories
        File baseDir = new File("./FOP");
        // Setup input and output files
        File xmlfile = new File(baseDir, "/projectteam.xml");
        File xsltfile = new File(baseDir, "/projectteam2fo.xsl");
        File pdffile = new File("C:/Yash/ResultXML2.pdf");

        System.out.println("Transforming...");

        // Setup output
        OutputStream out = FopIO.setupOutput(pdffile);

        try {
            // Construct fop with desired output format
            Fop fop = FopIO.getFopInstance(FopIO.fopXConf, out);

            String xmlStr = "<projectteam> <projectname>The Killer Application</projectname>"
                    + "<member> <name>John Doe</name> <function>lead</function> <email>jon.doe@killerapp.fun</email> </member>"
                    + "</projectteam>";
            FopIO.setupXSLTwithXML(fop, xsltfile, xmlStr);
                            
            // FopIO.setupXSLTwithXML(fop, xsltfile, xmlfile);
        } finally {
            out.close();
        }

        System.out.println("Success!");
    } catch (Exception e) {
        e.printStackTrace(System.err);
    }
}
```

```java
import java.io.File;
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.IOException;
import java.io.OutputStream;
import java.io.StringReader;

import javax.xml.transform.Result;
import javax.xml.transform.Source;
import javax.xml.transform.Transformer;
import javax.xml.transform.TransformerConfigurationException;
import javax.xml.transform.TransformerFactory;
import javax.xml.transform.sax.SAXResult;
import javax.xml.transform.sax.SAXSource;
import javax.xml.transform.sax.SAXTransformerFactory;
import javax.xml.transform.sax.TransformerHandler;
import javax.xml.transform.stream.StreamSource;

import org.apache.fop.apps.Fop;
import org.apache.fop.apps.FopConfParser;
import org.apache.fop.apps.FopFactory;
import org.apache.fop.apps.FopFactoryBuilder;
import org.xml.sax.InputSource;
import org.xml.sax.SAXException;

public class FopIO {
    /*// Setup directories
    File baseDir = new File("./FOP");
    // Setup input and output files
    File xmlfile = new File(baseDir, "/projectteam.xml");
    File xsltfile = new File(baseDir, "/projectteam2fo.xsl");
    File pdffile = new File("C:/Yash/ResultXML2PDF.pdf");*/

    static File fopXConf = new File("./FOP/fop.xconf");
    public static OutputStream setupOutput(File pdffile) throws FileNotFoundException {
        OutputStream out = new java.io.FileOutputStream(pdffile);
        out = new java.io.BufferedOutputStream(out);
        return out;
    }
    public static Fop getFopInstance(File fopXConf, OutputStream outStream) throws SAXException, IOException {
        FopConfParser parser = new FopConfParser(fopXConf); //parsing configuration  
        FopFactoryBuilder builder = parser.getFopFactoryBuilder(); //building the factory with the user options
        FopFactory fopFactory = builder.build();
        // Construct fop with desired output format
        Fop fop = fopFactory.newFop("application/pdf", outStream);
        return fop;
    }
    public static Transformer setupXSLTwithXML(Fop fop, File xsltfile, File xmlInput) throws Exception {
        TransformerFactory factory = TransformerFactory.newInstance();
        Transformer transformer = factory.newTransformer(new StreamSource(xsltfile));
        
        // Set the value of a <param> in the stylesheet
        transformer.setParameter("versionParam", "2.0");
        
        // Setup input for XSLT transformation
        Source src = new StreamSource(xmlInput);
        
        // Resulting SAX events (the generated FO) must be piped through to FOP
        Result res = new SAXResult(fop.getDefaultHandler());
        
        // Start XSLT transformation and FOP processing
        transformer.transform(src, res);
        
        return transformer;
    }
    public static void setupXSLTwithXML(Fop fop, File xsltfile, String xmlStr) throws Exception {
        TransformerHandler handler = FopIO.setXSLTWrapper(fop, xsltfile);
        handler.startDocument();
        
        // SAX implementation... SAX and DOM have no major difference in performance or memory consumption..
        StringReader reportFilterXmlReader = new StringReader(xmlStr);
        InputSource xmlSource = new InputSource(reportFilterXmlReader);
        SAXSource reportFilterSource = new SAXSource(xmlSource);
        
        SAXTransformerFactory factory = (SAXTransformerFactory) new net.sf.saxon.TransformerFactoryImpl();

        Transformer t = factory.newTransformer();

        SAXResult sr = new SAXResult(handler);

        t.transform(reportFilterSource, sr);
        
        handler.endDocument();
    }
    public static TransformerHandler setXSLTWrapper(Fop fop, File xsltfile) throws SAXException, TransformerConfigurationException, FileNotFoundException {
        // https://www.antenna.co.jp/XML/downfree/howto1023/howtodevelop-en1025.pdf
        // XML to XSL-FO according to XSL
        SAXTransformerFactory factory = (SAXTransformerFactory) new net.sf.saxon.TransformerFactoryImpl();
        TransformerHandler xmlContentHandler = factory.newTransformerHandler();
        
        Source xslSource = new StreamSource(new FileInputStream(xsltfile));
        TransformerHandler xslTransformer = factory.newTransformerHandler(xslSource);
        SAXResult sr = new SAXResult(xslTransformer);
        
        xmlContentHandler.setResult(sr);
        
        Result res = new SAXResult(fop.getDefaultHandler());
        xslTransformer.setResult(res);
        return xmlContentHandler;
    }
}
```

POM.xml

```xml
<dependencies>
    <dependency>
        <groupId>net.sf.saxon</groupId>
        <artifactId>Saxon-HE</artifactId>
        <version>9.7.0-15</version>
    </dependency>
    <dependency>
        <groupId>org.apache.xmlgraphics</groupId>
        <artifactId>fop</artifactId>
        <version>2.4</version>
    </dependency>
    <dependency>
        <groupId>org.apache.xmlgraphics</groupId>
        <artifactId>fop-util</artifactId>
        <version>2.4</version>
    </dependency>
    <dependency>
        <groupId>org.apache.xmlgraphics</groupId>
        <artifactId>fop-events</artifactId>
        <version>2.4</version>
    </dependency>
    <dependency>
        <groupId>org.apache.xmlgraphics</groupId>
        <artifactId>fop-core</artifactId>
        <version>2.4</version>
    </dependency>
    <dependency>
        <groupId>org.apache.xmlgraphics</groupId>
        <artifactId>xmlgraphics-commons</artifactId>
        <version>2.4</version>
    </dependency>
    <dependency>
        <groupId>org.apache.avalon.framework</groupId>
        <artifactId>avalon-framework-api</artifactId>
        <version>4.3.1</version>
    </dependency>
    <dependency>
        <groupId>org.apache.avalon.framework</groupId>
        <artifactId>avalon-framework-impl</artifactId>
        <version>4.3.1</version>
    </dependency>
    
    <!--
    <dependency>
        <groupId>org.apache.xmlgraphics</groupId>
        <artifactId>fop</artifactId>
        <version>2.1</version>
        <exclusions>
            <exclusion>
                <artifactId>xml-apis</artifactId>
                <groupId>xml-apis</groupId>
            </exclusion>
        </exclusions>
    </dependency>
    -->
<dependencies>
```

`fop.xconf`

```xml
<!-- This is the default version retrieved from documentation, 
 we need to enhance it further based on common configuration that we can pull -->

<fop version="1.0">
  <!-- Strict user configuration -->
  <strict-configuration>true</strict-configuration>

  <!-- Strict FO validation -->
  <strict-validation>true</strict-validation>

  <!-- Base URL for resolving relative URLs -->
  <base>./</base>

  <!-- Font Base URL for resolving relative font URLs -->
  <font-base>./</font-base>

  <!-- Source resolution in dpi (dots/pixels per inch) for determining the size of pixels in SVG and bitmap images, default: 72dpi -->
  <source-resolution>72</source-resolution>
  <!-- Target resolution in dpi (dots/pixels per inch) for specifying the target resolution for generated bitmaps, default: 72dpi -->
  <target-resolution>72</target-resolution>

  <!-- default page-height and page-width, in case
       value is specified as auto -->
  <default-page-settings height="11in" width="8.26in"/>

  <!-- Use file name nl_Bel instead of the default nl_BE -->
  <hyphenation-pattern lang="en" country="US">en_US</hyphenation-pattern>

  <!-- etc. etc..... -->
  <renderers>
 <renderer mime="application/pdf">
    <filterList>
      <!-- provides compression using zlib flate (default is on) -->
      <value>flate</value>
    </filterList>
    <fonts>
      <font metrics-url="arial.xml" kerning="yes" embed-url="arial.ttf">
        <font-triplet name="Arial" style="normal" weight="normal"/>
        <font-triplet name="ArialMT" style="normal" weight="normal"/>
      </font>
      <font metrics-url="arialb.xml" kerning="yes" embed-url="arialb.ttf">
        <font-triplet name="Arial" style="normal" weight="bold"/>
        <font-triplet name="ArialMT" style="normal" weight="bold"/>
      </font>
    </fonts>
  </renderer>
  </renderers>
</fop>
```