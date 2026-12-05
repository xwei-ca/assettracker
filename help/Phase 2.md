# Phase 2 — SOAP Web Service with JAXB
## Goal
Add a SOAP endpoint alongside your existing REST API. By the end, you'll have:

- An XSD defining the SOAP contract

- JAXB-generated Java classes from that XSD

- A Spring-WS endpoint that handles SOAP requests

- A WSDL you can inspect in the browser

- The ability to test it with a raw SOAP request

This mirrors what many enterprises actually run: **REST for new development, SOAP for legacy integration**.

---

## Step 1: Add dependencies to `pom.xml`
Inside `<dependencies>`, add:
```
<!-- Spring Web Services (SOAP) -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webservices</artifactId>
</dependency>

<!-- WSDL4J runtime dependency (required for WSDL generation) -->
<dependency>
    <groupId>wsdl4j</groupId>
    <artifactId>wsdl4j</artifactId>
</dependency>
```
**Note on Boot 4 test dependency**: Spring's guide uses `spring-boot-starter-webservices-test` for testing . If you want to add SOAP tests later, you'd include that too — but we'll focus on getting the service working first.

---

## Step 2: Add the JAXB Maven plugin
Inside `<build><plugins>`, add:
```
<plugin>
    <groupId>org.codehaus.mojo</groupId>
    <artifactId>jaxb2-maven-plugin</artifactId>
    <version>4.0.0</version>
    <executions>
        <execution>
            <id>xjc</id>
            <goals>
                <goal>xjc</goal>
            </goals>
        </execution>
    </executions>
    <configuration>
        <sources>
            <source>${project.basedir}/src/main/resources/META-INF/schemas/assetWs.xsd</source>
        </sources>
    </configuration>
</plugin>
```
**What this does:** 

On `mvn compile`, Maven reads your XSD and generates Java classes into `target/generated-sources/jaxb/`. You never write these classes by hand — they're derived from the contract. This is the **contract-first** approach Spring-WS is built around .

---

## Step 3: Create the XSD (the SOAP contract)
Create the directory `src/main/resources/META-INF/schemas/` and the file `assetWs.xsd`:
```
<?xml version="1.0" encoding="UTF-8"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema"
           xmlns:tns="http://example.com/assettracker/soap"
           targetNamespace="http://example.com/assettracker/soap"
           elementFormDefault="qualified">

    <!-- Request: GetAssetRequest -->
    <xs:element name="getAssetRequest">
        <xs:complexType>
            <xs:sequence>
                <xs:element name="id" type="xs:long"/>
            </xs:sequence>
        </xs:complexType>
    </xs:element>

    <!-- Response: GetAssetResponse -->
    <xs:element name="getAssetResponse">
        <xs:complexType>
            <xs:sequence>
                <xs:element name="asset" type="tns:asset" minOccurs="0"/>
            </xs:sequence>
        </xs:complexType>
    </xs:element>

    <!-- The Asset type -->
    <xs:complexType name="asset">
        <xs:sequence>
            <xs:element name="id" type="xs:long"/>
            <xs:element name="name" type="xs:string"/>
            <xs:element name="type" type="xs:string"/>
            <xs:element name="status" type="xs:string"/>
            <xs:element name="serialNumber" type="xs:string" minOccurs="0"/>
            <xs:element name="assignedTo" type="xs:string" minOccurs="0"/>
        </xs:sequence>
    </xs:complexType>

</xs:schema>
```
**What this does:** 

Defines the SOAP contract. `getAssetRequest` and `getAssetResponse` are the messages; `asset` is the data type. Note `minOccurs="0"` on nullable fields — SOAP/XML has no "null," so we use optional elements.

---

## Step 4: Generate the JAXB classes
Run:
```
bash
./mvnw compile
```
Check `target/generated-sources/jaxb/` — you should see classes like:

- `GetAssetRequest.java`

- `GetAssetResponse.java`

- `Asset.java` (in the SOAP namespace package)

**Important**: This `Asset` is a **separate class** from your JPA `com.example.assettracker.model.Asset`. The SOAP one lives in the generated package (e.g., `com.example.assettracker.soap`). You'll map between them in the endpoint. This separation is intentional — the SOAP contract shouldn't be coupled to your database entity.

---

## Step 5: Create the Web Service configuration
Create `src/main/java/com/example/assettracker/config/WebServiceConfig.java`:
```
package com.example.assettracker.config;

import org.springframework.boot.web.servlet.ServletRegistrationBean;
import org.springframework.context.ApplicationContext;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.io.ClassPathResource;
import org.springframework.ws.config.annotation.EnableWs;
import org.springframework.ws.config.annotation.WsConfigurer;
import org.springframework.ws.soap.server.endpoint.SoapFaultAnnotationExceptionResolver;
import org.springframework.ws.transport.http.MessageDispatcherServlet;
import org.springframework.ws.wsdl.wsdl11.DefaultWsdl11Definition;
import org.springframework.xml.xsd.SimpleXsdSchema;
import org.springframework.xml.xsd.XsdSchema;

@EnableWs
@Configuration
public class WebServiceConfig implements WsConfigurer {

    @Bean
    public ServletRegistrationBean<MessageDispatcherServlet> messageDispatcherServlet(
            ApplicationContext applicationContext) {
        MessageDispatcherServlet servlet = new MessageDispatcherServlet();
        servlet.setApplicationContext(applicationContext);
        servlet.setTransformWsdlLocations(true);
        return new ServletRegistrationBean<>(servlet, "/ws/*");
    }

    @Bean(name = "assets")
    public DefaultWsdl11Definition defaultWsdl11Definition(XsdSchema assetSchema) {
        DefaultWsdl11Definition wsdl11Definition = new DefaultWsdl11Definition();
        wsdl11Definition.setPortTypeName("AssetsPort");
        wsdl11Definition.setLocationUri("/ws");
        wsdl11Definition.setTargetNamespace("http://example.com/assettracker/soap");
        wsdl11Definition.setSchema(assetSchema);
        return wsdl11Definition;
    }

    @Bean
    public XsdSchema assetSchema() {
        return new SimpleXsdSchema(new ClassPathResource("META-INF/schemas/assetWs.xsd"));
    }
}
```
**What this does:**

- The old `WsConfigurerAdapter` class has been deprecated since Spring Web Services 4.1.0 and is marked for removal. Instead of extending `WsConfigurerAdapter`, the `WebServiceConfig` has been updated to implement the` WsConfigurer` interface directly.

- `@EnableWs` — turns on Spring Web Services

- `MessageDispatcherServlet` at `/ws/*` — the SOAP endpoint

- `DefaultWsdl11Definition` — auto-generates the WSDL from your XSD (i.e. `assetWs.xsd`)

- `XsdSchema` — points to your contract file

**Test the WSDL:** after starting the app, open `http://localhost:8080/ws/assets.wsdl` — you should see the generated WSDL.

---

## Step 6: Proper SOAP Fault Handling
### The Concept
In REST, you return HTTP status codes (404, 400, 500). In SOAP, errors are returned as **SOAP Faults** inside the XML body, with a `faultcode` and `faultstring`. Clients expect this structure, and returning an empty response for an error is poor practice.

**Spring-WS provides two main approaches:**

Approach | Class | Best For
---|---|---
**Annotation-based** | `@SoapFault` on exceptions + `SoapFaultAnnotationExceptionResolver` | Clean, declarative, one exception per fault type
**Mapping-based** | `SoapFaultMappingExceptionResolver` | Mapping multiple exception classes to faults via properties

The annotation approach is cleaner for this project.

### 6.1: Create a custom exception with `@SoapFault`
Create `src/main/java/com/example/assettracker/soap/AssetSoapFaultException.java`:
```
package com.example.assettracker.soap;

import org.springframework.ws.soap.server.endpoint.annotation.FaultCode;
import org.springframework.ws.soap.server.endpoint.annotation.SoapFault;

@SoapFault(faultCode = FaultCode.CLIENT,
           faultStringOrReason = "Asset not found")
public class AssetSoapFaultException extends RuntimeException {

    public AssetSoapFaultException(String message) {
        super(message);
    }
}
```
**What this does:**

- `@SoapFault` tells Spring-WS how to translate this exception into a SOAP Fault

- `FaultCode.CLIENT` means the client's request was the problem (analogous to a 4xx)

- `FaultCode.SERVER` would mean the server failed (analogous to 5xx)

### 6.2: Register the exception resolver
In `WebServiceConfig`, add:
```
@Bean
public SoapFaultAnnotationExceptionResolver soapFaultExceptionResolver() {
    return new SoapFaultAnnotationExceptionResolver();
}
```
**What this does:** 

Registers the resolver that scans for `@SoapFault`-annotated exceptions and converts them to proper SOAP Faults .

---

## Step 7: Create the SOAP endpoint
Create `src/main/java/com/example/assettracker/soap/AssetSoapEndpoint.java`
```
package com.example.assettracker.soap;

import com.example.assettracker.exception.AssetSoapFaultException;
import com.example.assettracker.exception.RecordNotFoundException;
import com.example.assettracker.service.AssetService;
import org.springframework.ws.server.endpoint.annotation.Endpoint;
import org.springframework.ws.server.endpoint.annotation.PayloadRoot;
import org.springframework.ws.server.endpoint.annotation.RequestPayload;
import org.springframework.ws.server.endpoint.annotation.ResponsePayload;

@Endpoint
public class AssetSoapEndpoint {

    private static final String NAMESPACE_URI = "http://example.com/assettracker/soap";

    private final AssetService assetService;

    public AssetSoapEndpoint(AssetService assetService) {
        this.assetService = assetService;
    }

    @PayloadRoot(namespace = NAMESPACE_URI, localPart = "getAssetRequest")
    @ResponsePayload
    public GetAssetResponse getAsset(@RequestPayload GetAssetRequest request) {
        GetAssetResponse response = new GetAssetResponse();

        com.example.assettracker.model.Asset entity;
        try {
            entity = assetService.findById(request.getId());
        } catch (RecordNotFoundException ex) {
            throw new AssetSoapFaultException(
                "Asset not found with ID: " + request.getId());
        }

        com.example.assettracker.soap.Asset soapAsset =
                new com.example.assettracker.soap.Asset();
        soapAsset.setId(entity.getId());
        soapAsset.setName(entity.getName());
        soapAsset.setType(entity.getType());
        // entity.getStatus() returns enum AssetStatus
        soapAsset.setStatus(entity.getStatus().toString());
        soapAsset.setSerialNumber(entity.getSerialNumber());
        soapAsset.setAssignedTo(entity.getAssignedTo());

        response.setAsset(soapAsset);

        return response;
    }
}
```
**What this does:**

- `@Endpoint` — registers this as a SOAP endpoint

- `@PayloadRoot` — maps `getAssetRequest` in your namespace to this method

- `@RequestPayload` / `@ResponsePayload` — JAXB marshalling/unmarshalling happens automatically

- The **mapping between JPA entity and generated SOAP class** is explicit — this is normal and correct

---

## Step 8: Test the SOAP service
Start the app:
```
bash
./mvnw spring-boot:run
```
**First, verify the WSDL**: open `http://localhost:8080/ws/assets.wsdl` in a browser. You should see the full WSDL XML.

**Then send a SOAP request** using curl:
```
bash
curl -X POST http://localhost:8080/ws \
  -H "Content-Type: text/xml" \
  -d '<?xml version="1.0" encoding="UTF-8"?>
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
                  xmlns:tns="http://example.com/assettracker/soap">
   <soapenv:Header/>
   <soapenv:Body>
      <tns:getAssetRequest>
         <tns:id>1</tns:id>
      </tns:getAssetRequest>
   </soapenv:Body>
</soapenv:Envelope>'
```
**Prerequisite**: this call needs an asset with ID 1 exists in the database. First create an asset record via the following REST API:
```
bash
curl -X POST http://localhost:8080/api/assets \
  -H "Content-Type: application/json" \
  -d '{"name":"Dell Laptop","type":"LAPTOP","status":"IN_USE","serialNumber":"SN-001","assignedTo":"Alice"}'
```
Then re-run the SOAP request — a XML response containing the asset should return.

**Test SOAP fault handling:**
Send a SOAP request for a nonexistent ID (e.g., 999):
```
bash
curl -X POST http://localhost:8080/ws \
  -H "Content-Type: text/xml" \
  -d '<?xml version="1.0" encoding="UTF-8"?>
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
                  xmlns:tns="http://example.com/assettracker/soap">
   <soapenv:Body>
      <tns:getAssetRequest>
         <tns:id>999</tns:id>
      </tns:getAssetRequest>
   </soapenv:Body>
</soapenv:Envelope>'
```
You should now see a SOAP Fault response like:
```
xml
<SOAP-ENV:Fault>
   <faultcode>SOAP-ENV:Client</faultcode>
   <faultstring>Asset not found</faultstring>
</SOAP-ENV:Fault>
```

---

## Step 9: SOAP Test with `@WebServiceServerTest`
It would be easier to put the SOAP Test instructions here rather than later in **Phase 4 — Testing: JUnit + Selenium**. 

### The Concept
Spring Boot provides `@WebServiceServerTest` for slice-testing SOAP endpoints in isolation — analogous to `@WebMvcTest` for REST controllers . It loads only `@Endpoint` beans and their collaborators, making tests fast.

We'll use `MockWebServiceClient` to send SOAP requests and assert on responses.

### 9.1: Add the test dependency
In `pom.xml`, inside `<dependencies>` (test scope), add:
```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webservices-test</artifactId>
    <scope>test</scope>
</dependency>
```

### 9.2: Create the test class
Create `src/test/java/com/example/assettracker/soap/AssetSoapEndpointTest.java`.

**What this does:**

- `@WebServiceServerTest(AssetSoapEndpoint.class)` — loads only the endpoint, not the full app 

- `@MockitoBean` — replaces the real `AssetService` with a mock

- ``MockWebServiceClient` — sends SOAP payloads and asserts on responses

- `payload(expected)` — compares the raw XML

- `clientOrSenderFault(message)` — asserts a SOAP Fault with `Client` code

### 9.3: Run the tests
```
bash
./mvnw test -Dtest=AssetSoapEndpointTest
```

**Note on Boot 4**: The `@WebServiceServerTest` annotation is in package `org.springframework.boot.webservices.test.autoconfigure.server` in Boot 4 (it was `org.springframework.boot.test.autoconfigure.webservices.server` in Boot 3.x). If your IDE doesn't resolve the import, check the Boot 4 API docs for the exact package .

---

## What You'll Have Learned

Concept | Where It Appeared
---|---
**Contract-first SOAP** | XSD defines the interface, not the code
**JAXB marshalling** | Generated classes ↔ XML automatically
**Spring-WS endpoint model** | `@Endpoint`, `@PayloadRoot`, `@RequestPayload`
**WSDL generation** | Auto-generated from XSD via `DefaultWsdl11Definition`
**Dual API styles** | REST (JSON) + SOAP (XML) in the same app
**Entity/DTO separation** | JPA `Asset` vs generated SOAP `Asset`
**SOAP Fault handling** | `@SoapFault` + `SoapFaultAnnotationExceptionResolver`
**Contract-first error design** | Faults declared in code, not HTTP codes
**SOAP slice testing** | `@WebServiceServerTest` + `MockWebServiceClient`
**Mocking in SOAP tests** | `@MockitoBean` for the service layer
**Payload assertions** | `payload()` and `clientOrSenderFault()` matchers
