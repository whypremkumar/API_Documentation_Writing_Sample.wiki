This is the Technical Writing Sample.

# Sample Stripe API Documentation
## Introduction to Stripe API
What is Stripe?

Stripe is a payment processing platform that lets your business safely and effectively accept online and credit card payments. Stripe supports a wide variety of popular payment options, including credit, debit, online, and mobile.

What is the purpose of this API?

This API helps you process payments with authorization.

## How to Connect to the Stripe API?
1. To connect to the stripe API, you need to log on to base URL (https://api.stripe.com).
2. It is necessary to sign up for an account on stripe.com to gain full access.

## How to Authenticate Stripe API?
1. Log on to Stripe.
2. Search for “API Keys.”
3. Open the Developers > API Keys.
4. Find your “Secret Key.”

If you need to authenticate via bearer auth (for example, for a cross-origin request) use -H "Authorization: Bearer
sk_test_51P94yuSIrXqJVl9Paxra4iZCrH3gnyg8cr3sBvFiGTZKiVQVMs0u7lXP98HTZf7A9qvat2iWf8v6LLhagA4WNlHA00swWO09l9"

## Types of Authentication
Stripe API supports the following types the authentication.

Inherit auth from parent
No Auth
Postman won't send authorization details with a request unless you specify an auth type.

`Basic Auth`

Basic authentication involves sending a verified username and password with your request.

`Bearer Token`

Bearer tokens enable requests to authenticate using an access key, such as a JSON Web Token (JWT). The token is a text string, included in the request header.

`JWT bearer`

Postman also supports generating JWT bearer tokens to authorize requests. You can enter a payload in an editor, and JWT tokens are generated and added to the request.

`Digest Auth`

With Digest auth, the client sends a first request to the API, and the server responds with a few details, including a number that can be used only once (a nonce), a realm value, and a 401 unauthorized response.

`OAuth 1.0`

OAuth 1.0 enables client applications to access data provided by a third-party API. For example, as a user of a service, you can grant another application access to your data with that service without exposing details like your username and password. Accessing user data with OAuth 1.0 involves a few requests back and forth between client application, user, and service provider.

`OAuth 2.0`

With OAuth 2.0, you first retrieve an access token for the API, then use that token to authenticate future requests. Access tokens are typically short-lived, but the authorization server can also provide a long-lived refresh token. A client application can use the refresh token to automatically refresh the access token.

`Hawk Authentication`

Hawk authentication enables you to authorize requests using partial cryptographic verification.

`AWS Signature`

AWS Signature is the authorization workflow for Amazon Web Services requests. AWS uses a custom HTTP scheme based on a keyed-HMAC (Hash Message Authentication Code) for authentication.

`NTLM Authentication`

Windows Challenge/Response (NTLM) is the authorization flow for the Windows operating system and for standalone systems.

`Akamai EdgeGrid`

Atlassian S2S Authentication Protocol (ASAP) is a JSON Web Token (JWT) bearer token that an API server can use to authenticate requests from the client.

Akamai EdgeGrid is an authorization helper developed and used by Akamai.

## Requests and Responses of Stripe API

The Requests that you can use:
The Responses that you can expect:

## Functionality
What can one do using the Stripe API?

As a Developer, using the Stripe API, you can check the balance on the credit card or debit card.

### Balance
The balance request can be used to determine the balance amount available on the credit card or debit card.

`GET` operation is possible with this requestion.

End-Point for this operation is

`{{baseUrl}}/v1/balance`

#### Responses
Responses will return standard codes:

Response Code `200: OK`

`{`
    `"object": "balance",`
    `"available": [`
        `{`
            `"amount": 0,`
            `"currency": "inr",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"livemode": false,`
    `"pending": [`
        `{`
            `"amount": 0,`
            `"currency": "inr",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `]`
`}`





