# API examples

The free tier needs no key. Send a paid key as `Authorization: Bearer sosa_...`.

## Convert units

```bash
curl "https://sosa.link/api/v1/convert_units?value=5&from=km&to=mi"
```

## Loan payment

```bash
curl -X POST "https://sosa.link/api/v1/loan_payment" \
  -H "Content-Type: application/json" \
  -d '{"principal": 400000, "annual_rate": 6.2, "years": 30}'
```

## Australian FIRE

```bash
curl "https://sosa.link/api/v1/fire_plan_au?spending=60000&withdrawal_rate=4"
```

## Paid request

```bash
curl "https://sosa.link/api/v1/convert_units?value=5&from=km&to=mi" \
  -H "Authorization: Bearer sosa_your_key_here"
```

Every successful result includes a `tool_url` link to the matching page on sosa.link, with the inputs filled in where the page supports it. Please show that link with the result.

More detail: https://sosa.link/developers
