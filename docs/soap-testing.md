# SOAP API Testing — SoapUI

## Purpose

Practice SOAP/XML contract testing using SoapUI Open Source.

## Practice Service

- Service: Learn Web Services — Hello
- WSDL: https://apps.learnwebservices.com/services/hello?WSDL
- Operation: SayHello
- Tool: SoapUI Open Source 5.10.1
- Project: `soap/hello-soapui-project.xml`

## Positive Test

**TestCase:** SayHello - Positive

Input: `Name = QA Automation`

Expected response: `Hello QA Automation!`

Assertions:

- SOAP Response validation
- XPath Match for HelloResponse/Message

Result: PASSED

## Negative Test

**TestCase:** SayHello - Invalid Operation

Input: UnknownRequest instead of HelloRequest.

Expected behavior: SOAP Fault.

Assertions:

- SOAP Response validation
- SOAP Fault
- XPath Match: faultcode = Client

Result: PASSED

## REST vs SOAP

| Aspect             | REST API                   | SOAP API   |
| ------------------ | -------------------------- | ---------- |
| Message format     | Commonly JSON              | XML        |
| Interface contract | OpenAPI / JSON Schema      | WSDL / XSD |
| Error handling     | HTTP status and error body | SOAP Fault |
| Common QA tools    | Playwright, Postman        | SoapUI     |

## iGaming Relevance

SOAP may be used in legacy payment, wallet, or provider integrations.

QA should validate the XML contract, SOAP Faults, business data,
authentication requirements, and downstream state.

## Security

Do not commit credentials, authentication tokens, or sensitive user data
in SoapUI project files.
