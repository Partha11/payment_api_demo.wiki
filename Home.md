# API Endpoints

This document provides an overview of the available API endpoints in the demo API, including request methods, expected parameters, and example responses.

Table of Contents
- [Base URL](https://github.com/Partha11/payment_api_demo/wiki/_new#base-url)
- [Endpoints](https://github.com/Partha11/payment_api_demo/wiki/_new#endpoints)
    - [GET /](https://github.com/Partha11/payment_api_demo/wiki/_new#get-)
    - [GET /invoices](https://github.com/Partha11/payment_api_demo/wiki/_new#get-invoices)
    - [GET /invoices/{id}](https://github.com/Partha11/payment_api_demo/wiki/_new#get-invoicesid)
    - [PUT /invoices](https://github.com/Partha11/payment_api_demo/wiki/_new#put-invoices)
    - [POST /invoices](https://github.com/Partha11/payment_api_demo/wiki/_new#post-invoices)
    - [POST /payments](https://github.com/Partha11/payment_api_demo/wiki/_new#post-payments)

## Base URL

The base URL for all API requests is:

```bash
http://localhost:8000
```

## Endpoints
GET /

Description:
Returns a simple "Hello World" message.

Request:

```bash
GET /
```

Response:

```json
{
  "message": "Hello World"
}
```