<?xml version="1.0" encoding="utf-8"?>
<html xmlns:MadCap="http://www.madcapsoftware.com/Schemas/MadCap.xsd">
<head>
  <title>Payment API Integration Guide</title>
</head>
<body>

<h1>Payment API Integration Guide</h1>

<p>The <b>Payment API</b> enables secure online transactions through RESTful endpoints.
This document describes authentication, request and response formats, and common error handling.</p>

<h2>1. Overview</h2>

<p>The current API version is <MadCap:variable name="General.Version" />.
All endpoints use the base URL: 
<code><MadCap:variable name="General.BaseURL" /></code>.</p>

<MadCap:snippetBlock src="../Snippets/note_best_practices.flsnp" />

<h2>2. Authentication</h2>

<p>To access any endpoint, first obtain an access token.</p>

<h3>Endpoint</h3>
<pre><code>POST /auth/token</code></pre>

<h3>Request Example</h3>
<pre><code class="language-json">
{
  "client_id": "your_client_id",
  "client_secret": "your_client_secret"
}
</code></pre>

<h3>Response Example</h3>
<pre><code class="language-json">
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9",
  "token_type": "Bearer",
  "expires_in": 3600
}
</code></pre>

<p>Include the token in the header of subsequent requests:</p>
<pre><code>Authorization: Bearer &lt;access_token&gt;</code></pre>

<h2>3. Create a Payment</h2>

<h3>Endpoint</h3>
<pre><code>POST /payments</code></pre>

<h3>Request Body</h3>
<pre><code class="language-json">
{
  "amount": 250.75,
  "currency": "USD",
  "payment_method": {
    "type": "card",
    "card": {
      "number": "4111111111111111",
      "exp_month": "12",
      "exp_year": "2026",
      "cvv": "123"
    }
  },
  "description": "Order #2458"
}
</code></pre>

<h3>Response (201 Created)</h3>
<pre><code class="language-json">
{
  "payment_id": "pay_01hxyzab123",
  "status": "pending",
  "created_at": "2025-10-15T12:30:00Z"
}
</code></pre>

<MadCap:snippetBlock src="../Snippets/warning_test_environment.flsnp" />

<h2>4. Retrieve Payment Status</h2>

<h3>Endpoint</h3>
<pre><code>GET /payments/{payment_id}</code></pre>

<h3>Response</h3>
<pre><code class="language-json">
{
  "payment_id": "pay_01hxyzab123",
  "status": "completed",
  "amount": 250.75,
  "currency": "USD",
  "description": "Order #2458",
  "completed_at": "2025-10-15T12:32:00Z"
}
</code></pre>

<h2>5. Error Handling</h2>

<table>
<thead>
<tr><th>HTTP&nbsp;Code</th><th>Description</th><th>Example&nbsp;Message</th></tr>
</thead>
<tbody>
<tr><td>400</td><td>Bad Request</td><td>Invalid card number</td></tr>
<tr><td>401</td><td>Unauthorized</td><td>Missing or invalid token</td></tr>
<tr><td>404</td><td>Not Found</td><td>Payment not found</td></tr>
<tr><td>500</td><td>Internal Server Error</td><td>Unexpected processing error</td></tr>
</tbody>
</table>

<h3>Sample Error Response</h3>
<pre><code class="language-json">
{
  "error": {
    "code": "invalid_request",
    "message": "Card number format is invalid"
  }
}
</code></pre>

<h2>6. Best Practices</h2>

<ul>
  <li>Validate input fields on the client side before sending.</li>
  <li>Use HTTPS for all communications.</li>
  <li>Implement retry logic for transient 5xx errors.</li>
  <li>Log both successful and failed requests.</li>
  <li>Store API credentials securely in environment variables.</li>
</ul>

<h2>7. Versioning and Changelog</h2>

<table>
<thead>
<tr><th>Version</th><th>Date</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>1.0</td><td>2025-10-15</td><td>Initial release of Payment API documentation.</td></tr>
</tbody>
</table>

<h2>8. About This Document</h2>

<p>This topic was created for a Technical Writer portfolio project to demonstrate:</p>
<ul>
  <li>Topic-based structure and use of variables.</li>
  <li>Reusable snippets for notes and warnings.</li>
  <li>Conditional text for environment-specific output.</li>
  <li>Support for multi-channel publishing (HTML5 and PDF).</li>
</ul>

<p class="note">
  All sample data and endpoints are fictitious and provided solely for demonstration purposes.
</p>

</body>
</html>
