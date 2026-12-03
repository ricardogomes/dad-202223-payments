# DAD Mock Payments API

## Usage

With this API we can POST a payment or a withdrawal, applying validation rules specified on the 2026-27 DAD project statement.

The API is deployed on [Vercel](vercel.com) at https://dad-payments-api.vercel.app

```
POST https://dad-payments-api.vercel.app/api/payments

{
  "type": "MBWAY|PAYPAL|IBAN|MB|VISA",
  "reference": "915785345|john.doe@gmail.com|PT50123456781234567812349|45634-123456789|4321567812345678",
  "value": 10
}
```

```
POST https://dad-payments-api.vercel.app/api/withdraws

{
  "type": "MBWAY|PAYPAL|IBAN|MB|VISA",
  "reference": "915785345|john.doe@gmail.com|PT50123456781234567812349|45634-123456789|4321567812345678",
  "value": 10
}
```


Example of a payment or withdrawal request body:
```
{
  "type": "MBWAY",
  "reference": "915785345",
  "value": 10
}
```

**NOTE** Value limits defined in the DAD project statement are relative to payments only. Withdraws have no limit, as they are not subject to the same constraints.