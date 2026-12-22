# Omnio Brokers plugin

<img src="assets/logo.png" alt="Omnio Brokers" width="96" />

Connects your assistant (Cursor, Grok Bot) to **Omnio Brokers**, the portfolio platform for Chilean insurance brokerages. It reads the portfolio of the user who authorizes the session, can create leads, and can quote auto insurance with the companies enabled for the brokerage.

This repository only holds the plugin manifest. The plugin is a hosted remote MCP server:

```
https://api.omnio-brokers.com/mcp
```

Authentication is OAuth 2.1 with dynamic client registration and PKCE. You sign in with your own Omnio account on the Omnio screen; there are no API keys or client secrets to configure.

## What it does

- Identifies the signed-in user and brokerage.
- Searches and opens clients, policies, renewals, claims, overdue installments and leads.
- Returns counts of active policies, policies expiring in 30 days, open claims and overdue installments.
- Creates a lead with an idempotency key (the same key returns the existing lead, no duplicates) and updates a lead's phone, notes or estimated value.

Searches return at most 20 rows, and only data from your brokerage within your scope (the whole brokerage or only your assigned records).

## Tools

| Tool | Purpose |
| --- | --- |
| `get_current_user` | Who you are and which brokerage the session belongs to |
| `search_clients`, `get_client` | Find and open clients |
| `get_client_policies`, `get_client_debt` | A client's policies and outstanding installments |
| `search_policies`, `get_policy` | Find and open policies |
| `get_renewals` | Policies coming up for renewal |
| `search_claims`, `get_claim` | Find and open claims |
| `get_overdue_payments` | Overdue installments |
| `get_portfolio_summary` | Portfolio counts |
| `search_leads`, `get_lead` | Find and open leads |
| `create_lead`, `update_lead` | Create a lead (idempotent) or update phone, notes or estimated value |
| `list_quote_risks`, `prepare_native_quote`, `complete_quote_risk` | List a client's AUTO quotations, create the native quotation, or complete missing vehicle data |
| `get_quote_requirements`, `get_quote_providers` | Quotation requirements and companies enabled for the brokerage |
| `create_quote`, `quote_native_auto` | Request an AUTO quotation through the Omnio quotation engine, after confirmation |
| `get_quote_status`, `get_quote_results`, `get_native_quote` | Progress by company and real offers with deductible, monthly and annual premium, currency and coverages |
| `list_native_quote_reviews`, `acknowledge_native_quote` | List and close uncertain executions after review |

## What it does not do

Quotation uses the same engine, connectors and stored offers as Omnio Brokers. It requires the `quotes:read` and `quotes:write` scopes, which are granted only to users whose role can read or create quotations. Offers produced by simulation modes are not presented as real offers. In ChatGPT, quotation tools can display a visual quotation view with a comparison table and a link to the quotation in Omnio Brokers.

It does not issue policies, open claims, collect payments, show commissions, or switch brokerage. If a producer already escalated a lead to the internal executive, Omnio rejects changes to it.

## Support and legal

- Support: soporte@omnio-brokers.com
- Website: https://omnio-brokers.com
- Privacy policy: https://app.omnio-brokers.com/legal/privacidad
- Terms of service: https://app.omnio-brokers.com/legal/terminos

## En español

Omnio Brokers conecta tu asistente con la cartera de tu corredora de seguros en Omnio: clientes, pólizas, renovaciones, siniestros, cuotas vencidas, leads y cotización de seguros automotrices. Inicias sesión con tu propia cuenta de Omnio. Soporte: soporte@omnio-brokers.com.

## License

MIT. See [LICENSE](LICENSE).
