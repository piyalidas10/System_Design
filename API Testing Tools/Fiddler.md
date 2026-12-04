# Fiddler: API Debugging Proxy & Network Traffic Inspector

> **Overview:** Fiddler is an HTTP/HTTPS debugging proxy server used to capture, inspect, and manipulate network traffic between applications (frontend/mobile/services) and backend servers.

---

## 📌 Table of Contents
1. [Core Difference: Postman vs. SoapUI vs. Fiddler](#-core-difference-postman-vs-soapui-vs-fiddler)
2. [What is Fiddler?](#-1-what-is-fiddler)
3. [How Does Fiddler Work?](#-2-how-does-fiddler-work)
4. [SoapUI vs. Postman vs. Fiddler: Feature Matrix](#-3-soapui-vs-postman-vs-fiddler-feature-matrix)
5. [When Should You Use Each Tool?](#-4-when-should-you-use-each-tool)
6. [Real-World Example: Debugging an Airline API (401 Unauthorized)](#-5-real-world-example-debugging-an-airline-api-401-unauthorized)
7. [Fiddler vs. Chrome DevTools Network Tab](#-6-fiddler-vs-chrome-devtools-network-tab)
8. [Summary & Key Takeaways](#-7-summary--key-takeaways)

---

## 🧠 Core Difference: Postman vs. SoapUI vs. Fiddler

The easiest way to understand the difference between the three primary API tools:

* **Postman:** Sends API requests and tests API responses (API Client).
* **SoapUI:** Tests SOAP and REST web services, especially WSDL/XML-based enterprise services.
* **Fiddler:** Captures, inspects, and debugs HTTP/HTTPS network traffic between client applications and servers (Network Proxy).

```
┌─────────────────────────────────┐   ┌─────────────────────────────────┐   ┌─────────────────────────────────┐
│            Postman              │   │             SoapUI              │   │             Fiddler             │
│          [API Client]           │   │      [Web Service Tester]       │   │        [Traffic Proxy]          │
├─────────────────────────────────┤   ├─────────────────────────────────┤   ├─────────────────────────────────┤
│ • Generates and sends requests  │   │ • Tests SOAP (WSDL/XML) & REST  │   │ • Sits as intermediary proxy    │
│ • Validates response schemas    │   │ • Enterprise WS-Security checks │   │ • Captures all HTTP/HTTPS calls │
│ • Automated test collections    │   │ • Data-driven test suites       │   │ • Modifies live request/response│
└─────────────────────────────────┘   └─────────────────────────────────┘   └─────────────────────────────────┘
```

---

## 🔍 1. What is Fiddler?

**Fiddler** (by Telerik) operates as a **local proxy server** situated between your client application and the backend API server.

When enabled, all HTTP and HTTPS traffic emitted by your browser, desktop app, mobile emulator, or CLI passes through Fiddler before reaching the destination server.

```
┌───────────────────────┐             ┌───────────────────────┐             ┌───────────────────────┐
│  Client Application   │  Request    │     Fiddler Proxy     │  Forward    │      Backend API      │
│ (Angular, Mobile, App)│ ──────────> │     (Port 8888)       │ ──────────> │   (Node.js / AWS)     │
│                       │ <────────── │ Captures & Inspects   │ <────────── │                       │
│                       │  Response   │ Traffic Bidirectionally│  Response   │                       │
└───────────────────────┘             └───────────────────────┘             └───────────────────────┘
```

### What Fiddler Allows You to Inspect:
- **API Request URLs & Query Parameters** (e.g., `/api/flights/search?origin=JFK&destination=LHR`)
- **HTTP Methods** (`GET`, `POST`, `PUT`, `DELETE`, `PATCH`, `OPTIONS`)
- **Request Headers** (e.g., `Authorization: Bearer <token>`, `Content-Type`, `Cookie`, `User-Agent`)
- **Request Payload / Body** (JSON, XML, Form data, Multipart file uploads)
- **Response Status Codes** (`200 OK`, `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `500 Internal Server Error`)
- **Response Headers & Body** (Raw payload, compressed streams, caching directives)
- **Network Errors, Latency & Timings** (DNS lookup time, TCP handshake, TLS negotiation, TTFB)

---

## ⚙️ 2. How Does Fiddler Work?

Imagine you are developing an **Angular Airline Application**. When a user searches for a flight:

```mermaid
sequenceDiagram
    autonumber
    actor User as User / Browser
    participant Angular as Angular Application
    participant Fiddler as Fiddler Proxy
    participant Backend as Airline Backend API

    User->>Angular: User searches for a flight (JFK -> LHR)
    Angular->>Fiddler: HTTP Request sent (GET /api/flights/search)
    Note over Fiddler: Inspect Traffic:<br/>• URL & Query parameters<br/>• Request headers (Authorization, Content-Type)<br/>• Request payload / cookies
    Fiddler->>Backend: Forward request to destination server
    Backend->>Fiddler: Process flight search & return response (200 OK or 401/500)
    Note over Fiddler: Inspect Response:<br/>• Status code<br/>• Response headers & payload<br/>• Network latency & timings
    Fiddler->>Angular: Response travels back through Fiddler to client
    Angular->>User: Display flight search results or error
```

**Key Benefit:** Fiddler captures the entire communication stream so you can pinpoint exactly what is happening between the frontend client and the backend server.

---

## 📊 3. SoapUI vs. Postman vs. Fiddler: Feature Matrix

| Feature | SoapUI | Postman | Fiddler |
| :--- | :---: | :---: | :---: |
| **Send API requests** | ✅ Yes | ✅ Yes | ✅ Yes (via Composer) |
| **Capture application traffic** | ❌ No *(Not primary purpose)* | ❌ No *(Not primary purpose)* | ✅ **Yes (Primary Purpose)** |
| **SOAP testing** | 🌟 **Excellent** | ⚠️ Supported | 🔍 Inspect traffic |
| **REST testing** | ✅ Yes | 🌟 **Excellent** | 🔍 Inspect traffic |
| **HTTP/HTTPS debugging** | ⚠️ Limited | ⚠️ Limited | 🌟 **Excellent** |
| **Request/response inspection** | ✅ Yes | ✅ Yes | 🌟 **Yes (Deep inspection)** |
| **Network troubleshooting** | ❌ Limited | ❌ Limited | 🌟 **Excellent** |
| **API automation** | ✅ Yes | ✅ Yes | ⚠️ Different focus |

---

## 🎯 4. When Should You Use Each Tool?

| Real-World Situation | Recommended Tool | Why? |
| :--- | :---: | :--- |
| **Test a REST API manually** | **Postman** | Intuitive interface, collection runner, environment variable management. |
| **Test a SOAP service using WSDL** | **SoapUI** | Automatically parses WSDL schema, generates XML templates, handles WS-Security. |
| **Check why Angular API calls are failing** | **Fiddler** | Sits between Angular and backend; captures actual outbound payload and headers. |
| **Investigate HTTP 401 or 403 errors** | **Fiddler / Postman** | Fiddler checks if token is sent by frontend; Postman tests token validity independently. |
| **Validate XML SOAP response** | **SoapUI** | Built-in XSD schema assertion and XML structure validator. |
| **Inspect request headers and payload sent by Angular** | **Fiddler** | Transparently logs real runtime requests from browser or mobile client. |
| **Test API authentication using tokens** | **Postman** | Built-in OAuth 2.0 / Bearer token flows and pre-request scripts. |

---

## 🛠️ 5. Real-World Example: Debugging an Airline API

Suppose your Angular application triggers:

```http
GET /api/flights/search
Authorization: Bearer <token>
```

However, the backend returns:

```http
HTTP/1.1 401 Unauthorized
Content-Type: application/json

{
  "error": "Invalid or expired token",
  "code": "AUTH_TOKEN_EXPIRED"
}
```

### Investigation Checklist Using Fiddler:

1. **Is Angular sending the `Authorization` header?**
   - Check the Fiddler Inspector tab under `Headers` to confirm the header is not missing or stripped by an HTTP interceptor.
2. **Is the token actually present?**
   - Check whether the value is populated or unexpectedly sent as `Bearer undefined` or `Bearer null`.
3. **Is the API URL correct?**
   - Verify that the request is pointing to the intended endpoint (e.g., API Gateway `/v1/flights` vs staging `/v2/flights`).
4. **Is the backend returning 401?**
   - Confirm whether the 401 response is generated by the API Gateway, an authentication reverse proxy, or the upstream microservice.
5. **What error message is returned by the backend?**
   - Read the exact JSON/XML response body captured by Fiddler to see detailed error codes (e.g., signature mismatch, expired timestamp).

> **Outcome:** This diagnostic flow instantly clarifies whether the root cause lies in frontend state management, network proxy configuration, token expiration, or backend service logic.

---

## 🔬 6. Fiddler vs. Chrome DevTools Network Tab

Both Fiddler and the Chrome DevTools Network panel inspect HTTP/HTTPS network traffic, but they serve different scopes:

| Capability | Chrome DevTools Network Tab | Fiddler (Classic / Everywhere) |
| :--- | :--- | :--- |
| **Capture Scope** | Single browser tab / window | **System-wide** (all browsers, desktop apps, Node.js scripts, mobile simulators) |
| **Traffic Modification** | Read-only with limited overrides | **Live breakpoints** (pause, alter headers/body, and resume request/response) |
| **AutoResponder / Mocking** | Limited local overrides | **Full rule engine** (return mock JSON, redirect URLs, simulate server errors) |
| **HTTPS Decryption** | Built-in for browser | Uses local Root CA certificate to decrypt HTTPS across all system processes |
| **Session Archiving** | `.har` export | `.saz` (Session Archive Zip) containing complete raw binary streams & timings |
| **Upstream Proxy Chaining** | Not supported natively | Easily chains to corporate proxies or upstream gateways |

---

## 📝 7. Summary & Key Takeaways

```
┌────────────────────────────────────────────────────────────────────────┐
│                          Mental Model                                  │
├────────────────────────────────────────────────────────────────────────┤
│ • Postman  = API Client               (Creates & sends requests)       │
│ • SoapUI   = Web Service Testing      (Tests SOAP/REST & WSDL contracts)│
│ • Fiddler  = Network Traffic Inspector(Captures & debugs live wire)    │
└────────────────────────────────────────────────────────────────────────┘
```

* **Frontend & Full-Stack Debugging:** Use Fiddler when debugging Angular, React, mobile apps, or microservices to observe live network traffic and diagnose authentication, CORS, or payload anomalies.
* **API Development & Manual Testing:** Use Postman for prototyping endpoints, sharing collections, and testing REST/GraphQL APIs.
* **Enterprise Web Services:** Use SoapUI for legacy enterprise architectures, banking, and airline integrations requiring strict WSDL and XML validation.
