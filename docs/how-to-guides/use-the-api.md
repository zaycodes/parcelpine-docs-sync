# Use the Parcelpine API

The REST API lets you create labels and track parcels from your own systems. API access is included in the Growth and Scale plans.

## Get an API key

1. Go to **Settings** and then **API keys**.
2. Click **Create key** and give it a name.
3. Copy the key. Parcelpine only shows it once.

Send the key as a bearer token in the `Authorization` header of every request.

## Rate limit

Each API key can make [VARIABLE: api_rate_limit] requests per minute. If you go over the limit, the API returns `429 Too Many Requests` with a `Retry-After` header giving the number of seconds to wait.

## Create a label

```bash
curl -X POST https://api.parcelpine.example/v1/labels \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "order_id": "1042",
    "service": "ups_ground",
    "weight_kg": 1.2,
    "format": "pdf"
  }'
```

A successful request returns the label and also its tracking number.

```json
{
  "label_id": "lbl_8f2k1",
  "tracking_number": "1Z999AA10123456784",
  "label_url": "https://api.parcelpine.example/v1/labels/lbl_8f2k1.pdf",
  "cost": { "amount": 8.45, "currency": "USD" }
}
```

## Errors

Errors return a JSON body with a `code` and a `message`. See [Troubleshooting label errors](08-troubleshooting-label-errors.md) for what each code means.
