# Acme Payments API

Payment processing, refunds, and transaction history for the Acme platform.

## Overview

- **Version:** 2.0.0
- **Base URL:** `https://api.acme.com/payments/v2`
- **Auth:** Bearer JWT

## Resources

| Resource | Description |
|---|---|
| `/payments` | Create, capture, and cancel payments |
| `/refunds` | Issue full or partial refunds |
| `/transactions` | Query transaction history |
| `/methods` | Manage saved payment methods |

## Quickstart

```bash
# Create a payment
curl -X POST https://api.acme.com/payments/v2/payments \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"amount": 4999, "currency": "USD", "method_id": "pm_01HXYZ123"}'
```

## Docs

- [OpenAPI Spec](./openapi.yaml)
- [Postman Collection](./postman/collections/)
- [Environments](./postman/environments/)
