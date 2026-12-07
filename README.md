# Bulko API for Postman

[Bulko](https://bulko.io/en/?utm_source=github&utm_medium=repo&utm_campaign=bulko-api)
is a managed B2B email campaign platform with pay-as-you-go credits, SMTP
infrastructure, suppression checks, reply collection, and campaign analytics.

This directory contains the publishable Bulko Postman collection and a
secret-free production environment template.

## Public workspace

The collection and environment are also published as a public Postman
workspace: [Bulko API on Postman](https://www.postman.com/bulkoio/workspace/bulko-api).
Fork the collection and environment into your own workspace and set your own
`apiKey` there.

## Import

1. Import `Bulko_API.postman_collection.json` into Postman.
2. Import `Bulko_Production.postman_environment.json`.
3. Create an API key in the Bulko dashboard and set the local `apiKey`
   environment value. Do not share or publish its current value.
4. Run `API discovery`, then `Get account balance`.

Campaign requests have a safety pre-request script and will not run until the
collection variable `allowSending` is explicitly set to `true`.

The authoritative API contract is also available from:

`https://bulko.io/api/v1/openapi.yaml`

## Safety

- API keys start with `bulko_live_` and are displayed only once.
- Never commit an environment containing a real key.
- Campaign requests are disabled by default with `allowSending=false`.
- Only send to recipients you are legally permitted to contact and follow the
  [Bulko Acceptable Use Policy](https://bulko.io/en/acceptable-use/?utm_source=github&utm_medium=repo&utm_campaign=bulko-api).

## Resources

- [API and integrations](https://bulko.io/en/integrations/?utm_source=github&utm_medium=repo&utm_campaign=bulko-api)
- [Create an API key](https://bulko.io/en/accounts/api-keys/?utm_source=github&utm_medium=repo&utm_campaign=bulko-api)
- [OpenAPI 3.1 schema](https://bulko.io/api/v1/openapi.yaml)
- [Pricing](https://bulko.io/en/pricing/?utm_source=github&utm_medium=repo&utm_campaign=bulko-api)
