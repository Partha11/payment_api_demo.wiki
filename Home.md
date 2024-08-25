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
### GET /

#### Description:
Returns a simple "Hello World" message.

#### Request:

```bash
GET /
```

#### Response:

```json
{
  "message": "Hello World"
}
```

### GET /invoices

#### Description:
Retrieves a list of all invoices.

#### Request:
```bash
GET /invoices
```
#### Response:
```json
{
  "invoices": [
    {
      "id": 489008,
      "title": "TWC-775313",
      "amount": 1334,
      "due_amount": 834,
      "created_at": "2024-08-25 13:49:23"
    }
  ]
}
```

### GET /invoices/{id}

#### Description:
Retrieves a specific invoice by its ID.

#### Request:
```bash
GET /invoices/{id}
```

#### Path Parameter:
- `id`: The ID of the invoice to retrieve.

#### Response

```json
{
  "id": 489008,
  "title": "TWC-775313",
  "amount": 1334,
  "due_amount": 834,
  "created_at": "2024-08-25 13:49:23"
}
```

### POST /payments

#### Description:
Updates an existing invoice. Typically, this would involve sending a JSON object with the fields to be updated. Upon success, this API will return a status code of `204` with an empty response body.

#### Request:
```bash
POST /payments
```

#### Request Body Example:
```json
{
    "id": 489008,
    "amount": 150.00,
    "trx_id": "trx_id"
}

```

### POST /invoices

#### Description:
Creates a new invoice.

#### Request:
```bash
POST /invoices
```

#### Request Body Example:
This method doesn't require any request body

#### Response:
```json
{
  "id": 1,
  "invoice": {
    "id": 138016,
    "title": "TWC-749998",
    "amount": 9664,
    "due_amount": 9664,
    "created_at": "2024-08-25 15:42:13"
  }
}
```

## Notes
- Ensure to replace localhost:8000 with the correct base URL and port for your server environment.
- For POST requests, make sure the content-type is set to application/json in the request headers.