# LiteLLM

**Status**: [Development][DocumentStatus]

<!-- toc -->

- [Value map](#value-map)
- [Model identifiers](#model-identifiers)
- [Joining](#joining)
- [Open items](#open-items)

<!-- tocstop -->

How to fill the `focus.*` keys so telemetry from calls through a LiteLLM proxy joins to the proxy's own [FOCUS export](https://docs.litellm.ai/docs/observability/focus). LiteLLM is a gateway that is also a FOCUS data generator: its export is an internal view of the same calls the upstream provider bills. This page covers joins to that export only. Joins to the upstream provider's bill are covered by that provider's page. This page is non-normative.

The values below were checked on [v1.115.1](https://github.com/BerriAI/litellm/tree/v1.115.1/litellm/integrations/focus) with a local proxy and a local OpenAI-compatible stub as the upstream. Export rows were built with LiteLLM's own export query and transformer. LiteLLM marks the export as experimental, so it may change. Older releases differ: v1.110.3 fills ProviderName instead of ServiceProviderName and has no SkuPriceDetails.

## Value map

| Attribute | FOCUS column | LiteLLM value | Runtime source | Related OTel attribute |
|---|---|---|---|---|
| `focus.service_provider.name` | ServiceProviderName | The LiteLLM provider ID of the deployment, such as `openai` | The gateway, from the deployment's provider | `gen_ai.system`, or `gen_ai.provider.name` with `gen_ai_latest_experimental`, which LiteLLM sets to the same value |
| `focus.billing_account.id` | BillingAccountId | The stored hash of the virtual key | The gateway, from the authenticated key | None. LiteLLM puts the same value on its spans as `metadata.user_api_key_hash` |
| `focus.sub_account.id` | SubAccountId | The team ID of the virtual key. Null for a key without a team | The gateway, from the authenticated key | None. LiteLLM puts the same value on its spans as `metadata.user_api_key_team_id` |
| `focus.resource.id` | ResourceId | The deployment's model string as configured, such as `openai/gpt-4o-mini` | Leave unset; see [below](#joining) | None |
| `focus.service.name` | ServiceName | A model group: the model name the client requests, such as `support-bot`. Not reliable when model groups share a model; see [below](#joining) | The gateway, from its configuration | None. LiteLLM puts the model group on its spans as `litellm.model_group` |
| `gen_ai.response.model` | SkuPriceDetails.ModelId | The deployment's model string, the same value as ResourceId | See [below](#model-identifiers) | Itself, but the values do not match. LiteLLM puts the matching value on its spans as `litellm.provider.model` |

InvoiceIssuerName and HostProviderName carry the same provider ID as ServiceProviderName.

## Model identifiers

One call through the proxy carries several model names. In the test, the model group `support-bot` had one deployment configured as `openai/gpt-4o-mini`, and the stub returned model `gpt-4o-mini-2024-07-18`:

| Where | Default | With `gen_ai_latest_experimental` |
|---|---|---|
| Export: ResourceId and SkuPriceDetails.ModelId | `openai/gpt-4o-mini` | `openai/gpt-4o-mini` |
| Span: `litellm.provider.model` | `openai/gpt-4o-mini` | `openai/gpt-4o-mini` |
| Span: `litellm.model_group` | `support-bot` | `support-bot` |
| Span: `gen_ai.request.model` | `gpt-4o-mini` | `gpt-4o-mini` |
| Span: `gen_ai.response.model` | `support-bot` | `gpt-4o-mini-2024-07-18` |

The second column is LiteLLM with `OTEL_SEMCONV_STABILITY_OPT_IN=gen_ai_latest_experimental`. In neither mode does `gen_ai.response.model` match ModelId in LiteLLM's own export.

## Joining

- **Grain:** each row covers one day for one user, virtual key, model string, provider, and endpoint. It is metered in requests, with no split by token direction and no request ID, so a span joins to a pool of calls and not to a row of its own.
- **Keys:** join on the billing account, the provider, the model string, and the charge period. Take the model string from `litellm.provider.model`.
- **Service:** the model group is not part of what identifies a row. When two model groups use the same model string, calls made with the same key share a row, and ServiceName keeps the name of only one of them. In the test, a call to `sales-bot` was counted in the `support-bot` row. Use `focus.service.name` in the join only when each model string belongs to one model group.
- **Resource:** ResourceId repeats the model string on every key, team, and day, so it does not identify one billed resource, and a join on it alone matches every account's rows for the model. Leave `focus.resource.id` unset, as for other pay-per-token usage.

## Open items

- The gateway's export and the provider's invoice are two views of the same spend, and nothing on a span says which one its `focus.*` values describe. Discussed in [#8](https://github.com/FinOps-Open-Cost-and-Usage-Spec/focus-otel-semconv/issues/8).
- GenAI conventions have one request model and one response model. A gateway also has the name the client asked for and the deployment it routed to, which LiteLLM records only in its own `litellm.*` attributes.
- Raise with LiteLLM whether ResourceId should stay empty for pay-per-token usage, and whether rows should be split by model group.
- Check whether a session token, where LiteLLM logs the key alias in place of the hash, still matches BillingAccountId.

[DocumentStatus]: https://opentelemetry.io/docs/specs/otel/document-status
