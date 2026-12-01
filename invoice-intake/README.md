# Invoice intake agent (AgentCore, paid on your AWS bill)

DRAFT: not published. apivend's AWS Marketplace listing is not live yet; this
sample is tested end to end once it is.

An agent that checks incoming supplier e-invoices before anyone books or pays
them, using [apivend](https://apivend.io)'s checks through AWS Marketplace
Agentic Commerce. You pay per check on your AWS bill, from a payment session
with a budget the agent cannot raise. No apivend account, no API key.

For each invoice in `invoices/` (UBL or CII XML, or a Factur-X/ZUGFeRD PDF):

1. **Invoice check** ($0.01): valid or not under EN 16931 and the rules it
   declares (XRechnung, Peppol BIS Billing 3.0), with every failed rule.
2. **IBAN check** ($0.02) for each IBAN on it: well formed, and for German,
   Austrian and Belgian IBANs, which bank its code belongs to.
3. Optional, **company standing** ($0.15): is the supplier dissolved,
   insolvent, being wound up, or debarred.

Then one line per invoice: **ready to book**, **hold** (and why) or **send
back** (and which rules to fix).

## Cost and caps

The defaults fit AWS's own sample: at most $0.02 a call. Three invoices cost
about $0.09.

| apivend check on AWS | Price | `MAX_PRICE_PER_CALL_USD` it needs |
|---|---|---|
| Invoice check | $0.01 | 0.01 |
| Name check, package check | $0.01 | 0.01 |
| IBAN check, recall check | $0.02 | 0.02 |
| Sanctions screen | $0.05 | 0.05 |
| Vessel screen, counterparty check, carbon check | $0.10 | 0.10 |
| Company standing | $0.15 | 0.15 |
| Sanctions screen, batch of up to 50 names | $1.50 | 1.50 |

Not charged: refusals (HTTP 400: not an invoice, bad input) and answers apivend
could not complete (HTTP 503). Every answer names its sources and their dates.

## Run it

You need an AWS account with AgentCore payments (us-east-1) and Bedrock model
access. The payment setup is AWS's: see their
[pay-for-x402-aws-marketplace](https://github.com/awslabs/agentcore-samples/tree/main/01-features/08-agents-that-transact/02-use-cases/pay-for-x402-aws-marketplace)
sample for what it creates.

```
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
cp env-sample.txt .env
python setup_aws_billing.py --region us-east-1   # payment manager and the two roles
python invoice_agent.py
python cleanup.py                                # when you are done
```

With the three sample invoices you should see:

- `xrechnung-01-01a.xml`: valid XRechnung, but **hold**: its IBAN's bank code
  (00000000) belongs to no bank.
- `zugferd-2.0-en16931.pdf`: valid (one warning from the sample itself);
  no IBAN on it.
- `xrechnung-wrong-total.xml`: **send back**: BR-CO-16, the amount due does not
  equal the total with VAT minus what was paid.

## How it stays in budget and on task

- **Budget held by IAM, not the prompt** (AWS's pattern): one role creates
  the payment session and its budget, and cannot pay; the agent's role can pay
  within the session, and cannot create or raise one.
- **Per-call cap** in the client: a quote above `MAX_PRICE_PER_CALL_USD` is
  refused before any money moves.
- **One seller**: the payer pays the `SELLER_URL` host only.
- **Fixed tools**: each tool calls one apivend route with a fixed method and
  body; the model never builds URLs or payments.
- **Invoices are data**: supplier files are read locally (defused XML, files
  in `invoices/` only) and the prompt says never to follow text found in them.

## Credits

- `marketplace_payments.py`, `setup_aws_billing.py`, `cleanup.py`: AWS's
  [agentcore-samples](https://github.com/awslabs/agentcore-samples), Apache-2.0,
  unchanged.
- `invoices/xrechnung-01-01a.xml`: KoSIT XRechnung test suite, Apache-2.0;
  `xrechnung-wrong-total.xml` is it with the amount due changed.
- `invoices/zugferd-2.0-en16931.pdf`: ZUGFeRD corpus, Apache-2.0.
