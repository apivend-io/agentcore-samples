# apivend AgentCore samples

Agents built on Amazon Bedrock AgentCore that pay for
[apivend](https://apivend.io)'s APIs through AWS Marketplace Agentic Commerce
(x402): per call, on your AWS bill, from a payment session with a budget the
agent cannot raise. No apivend account, no API key.

| Sample | What it does | Cost |
|---|---|---|
| [invoice-intake](invoice-intake/) | Checks incoming supplier e-invoices before they are paid: one invoice preflight per invoice (rules, VAT number, a bank account that changed, sanctions, company standing), or the cheap checks only | $0.25 or $0.03 an invoice |

The payment code and the IAM setup are AWS's own, from
[awslabs/agentcore-samples](https://github.com/awslabs/agentcore-samples)
(Apache-2.0).

Licence: Apache-2.0 (see `LICENSE` and `NOTICE`).
