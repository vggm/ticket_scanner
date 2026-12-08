# API

## Usage

```bash
curl -H "X-API-Key: $API_KEY" -F image=@ticket.jpg 127.0.0.1:8000/v1/tickets/extract
```

If the receipt is long and does not fit well in one photo, it can be split into several (from 1 to 5): repeat the `image` field in order, from top to bottom. The photos may overlap, because repeated lines are counted only once.

```bash
curl -H "X-API-Key: $API_KEY" -F image=@arriba.jpg -F image=@abajo.jpg 127.0.0.1:8000/v1/tickets/extract
```

### Response

```json
{
  "status": "ok",
  "warnings": [],
  "store": {"name": "MERCADONA", "tax_id": "A46103834"},
  "date": "2026-10-20",
  "currency": "EUR",
  "total_cents": 345,
  "items": [
    {"description": "LECHE ENTERA", "quantity": 2, "unit_price_cents": 95, "amount_cents": 190},
    {"description": "PLATANO", "quantity": 1.104, "unit_price_cents": 199, "amount_cents": 220},
    {"description": "DTO. TARJETA", "quantity": null, "unit_price_cents": null, "amount_cents": -65}
  ],
  "model": "gemini-3.5-flash-lite"
}
```

| Field | Meaning |
|---|---|
| `status` | `ok` if everything adds up; `revisar` if there are warnings and a person should look at it. |
| `warnings` | List of warnings (`code` + `message` in Spanish). Empty if `status` is `ok`. |
| `store` | Name and tax ID (NIF/CIF) of the merchant (`null` if they cannot be read). |
| `date` | Date of the receipt, `YYYY-MM-DD` (`null` if it cannot be read). |
| `total_cents` | Total paid, in cents. |
| `items[].quantity` | Units, or kg for products sold by weight; `null` if it does not appear. |
| `items[].unit_price_cents` | Price per unit or per kg; `null` if it does not appear. |
| `items[].amount_cents` | Amount of the line. Discounts come as negative lines. |
| `model` | Model that did the extraction in the end. |

Amounts are in whole cents to avoid rounding errors: €26.80 is `2680`.

### Warnings (`status: "revisar"`)

| Code | When it appears |
|---|---|
| `sum_mismatch` | The sum of the lines does not match the total. |
| `line_mismatch` | On a line, quantity × price does not give the amount. |
| `no_items` | No item was read. |
| `total_not_positive` | The total was not read or is not positive. |
| `date_invalid` | There is no date or it is not valid. |
| `date_future` | The date is after today (Madrid time). |
| `low_quality` | The photo is blurred, dark or cut off. Unreadable amounts are left empty instead of being invented. |
| `multiple_receipts` | There are several receipts in the photo and only one was extracted. |

A `revisar` is not an error: the response carries everything that could be read. The client decides whether to accept it, correct it or ask for another photo.

### Errors

Errors return `{"error": "<code>", "message": "<text>"}`.

| HTTP | `error` | Cause |
|---|---|---|
| 400 | `invalid_image` | The `image` field is missing, or the file is not a supported image. |
| 400 | `too_many_images` | More than 5 photos. |
| 401 | `unauthorized` | `X-API-Key` missing or wrong. |
| 413 | `too_large` | A photo exceeds `MAX_UPLOAD_MB`. |
| 422 | `not_a_receipt` | The image is not a shopping receipt. |
| 503 | `model_unavailable` | The model does not answer or the quota has run out. If Google says how long to wait, it goes in the `Retry-After` header (seconds). |

## How to get good results

- **One photo per receipt**, straight on, well lit, with the whole receipt flat.
- **Long receipts:** 2 or 3 overlapping photos are better than one taken from far away where the letters cannot be read.
- **Check `status`:** if you plug the service into an automated process, store the `ok` ones directly and leave the `revisar` ones for a manual review or to ask for another photo.
- **Timing:** normally between 3 and 15 s. If the retry kicks in and Gemini is overloaded, it can reach 1-2 min. Set a client timeout of at least 150 s.
- **Free quota:** Gemini 3.5 Flash-Lite allows about 500 requests a day and 15 a minute. The retry with 3.8 Flash only allows 20 a day: when they run out, the first result is returned. The exact limits are in AI Studio, under *Rate limit*.
- **Privacy:** Gemini's free quota can be used for testing. To serve users in the European Economic Area, Google's terms require the paid plan, or using Ollama locally.
