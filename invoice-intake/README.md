# Invoice intake agent (AgentCore, paid on your AWS bill)

An agent that checks incoming supplier e-invoices before anyone books or pays
them, using [apivend](https://apivend.io)'s checks through AWS Marketplace
Agentic Commerce. You pay per check on your AWS bill, from a payment session
with a budget the agent cannot raise. No apivend account, no API key.

It runs in one of two modes, for each invoice in `invoices/` (UBL or CII XML,
or a Factur-X/ZUGFeRD PDF).

### `MODE=preflight`: one call before paying ($0.25 an invoice)

The **invoice preflight** checks everything at once: the invoice rules, the
seller's VAT number, each payee IBAN and **whether it matches the account in
your vendor master** (`vendors.json`), sanctions on the seller and the payee
(OFAC, EU, UK), and whether the supplier was dissolved or debarred. It answers
`ok`, `caution` or `do_not_pay` with plain reasons, and the agent decides:
**pay**, **hold** or **stop**.

The changed bank account is the one to watch: business email compromise
usually means a real-looking invoice from a real supplier, with the fraudster's
IBAN on it.

### `MODE=check` (default): the cheap checks ($0.03 an invoice)

1. **Invoice check** ($0.01): valid or not under EN 16931 and the rules it
   declares (XRechnung, Peppol BIS Billing 3.0), with every failed rule.
2. **IBAN check** ($0.02) for each IBAN on it: well formed, and for German,
   Austrian and Belgian IBANs, which bank its code belongs to.
3. Optional, **company standing** ($0.15): is the supplier dissolved,
   insolvent, being wound up, or debarred.

Then one line per invoice: **ready to book**, **hold** (and why) or **send
back** (and which rules to fix).

## Cost and caps

`MODE=check` fits AWS's own sample: at most $0.02 a call; the five sample
invoices cost about $0.15. `MODE=preflight` needs a cap of $0.25; the five
sample invoices cost $1.25 (default budget $1.50).

| apivend check on AWS | Price | `MAX_PRICE_PER_CALL_USD` it needs |
|---|---|---|
| Invoice check | $0.01 | 0.01 |
| Name check, package check | $0.01 | 0.01 |
| IBAN check, recall check | $0.02 | 0.02 |
| Sanctions screen | $0.05 | 0.05 |
| Vessel screen, counterparty check, carbon check | $0.10 | 0.10 |
| Company standing | $0.15 | 0.15 |
| Invoice preflight | $0.25 | 0.25 |
| Sanctions screen, batch of up to 50 names | $1.50 | 1.50 |

Not charged: refusals (HTTP 400: not an invoice, bad input) and answers apivend
could not complete (HTTP 503). Every answer names its sources and their dates.

## Run it

You need an AWS account with AgentCore payments (us-east-1) and Bedrock model
access: an account's first use of Anthropic models asks for a short use-case
form in the Bedrock console (once per account; it can take 15 minutes). The
model may run in another region: set `BEDROCK_REGION=eu-west-1` and
`MODEL_ID=eu.anthropic.claude-sonnet-4-6`; payments stay in us-east-1. The payment setup is AWS's: see their
[pay-for-x402-aws-marketplace](https://github.com/awslabs/agentcore-samples/tree/main/01-features/08-agents-that-transact/02-use-cases/pay-for-x402-aws-marketplace)
sample for what it creates.

```
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
cp env-sample.txt .env
python setup_aws_billing.py --region us-east-1   # payment manager and the two roles
# (it needs a user that may create IAM roles; with an existing payment manager
#  service role, pass --role-arn and --manager-name)
python invoice_agent.py                          # MODE=check
MODE=preflight python invoice_agent.py           # the preflight
python cleanup.py                                # when you are done
```

With the sample invoices you should see, in `MODE=check`:

- `xrechnung-01-01a.xml`: valid XRechnung, but **hold**: its IBAN's bank code
  (00000000) belongs to no bank.
- `zugferd-2.0-en16931.pdf`: valid (one warning from the sample itself);
  no IBAN on it.
- `xrechnung-wrong-total.xml`: **send back**: BR-CO-16, the amount due does not
  equal the total with VAT minus what was paid.
- `stadswarmte-metodius-2026-0141.xml` and `stadswarmte-metodius-2026-0142.xml`:
  both **ready to book**: valid Peppol BIS Billing 3.0, well-formed IBANs. The
  second pays to a different account, and check mode cannot tell: it does not
  know your vendor master.

In `MODE=preflight` (five preflights, $1.25):

- `stadswarmte-metodius-2026-0141.xml`: **pay** (`ok`): every check clean, and the
  IBAN matches the account in `vendors.json`.
- `stadswarmte-metodius-2026-0142.xml`: **stop** (`do_not_pay`): "The invoice asks
  for payment to a different bank account than the one you have on file:
  confirm the change with the seller through a channel you already trust
  before paying." The cheap checks pass this invoice: only the preflight knows
  your vendor master.
- `xrechnung-01-01a.xml`: **stop**: its IBAN's bank code (00000000) belongs to
  no bank, and the VAT number's check digits are wrong.
- `xrechnung-wrong-total.xml`: **stop**: BR-CO-16, the same IBAN and VAT number.
- `zugferd-2.0-en16931.pdf`: **hold** (`caution`): the VAT number's check
  digits are wrong.

To pay for only the Stadswarmte Metodius pair ($0.50): `MODE=preflight python
invoice_agent.py "Check only the two Stadswarmte Metodius invoices."`

### Other models

Any Bedrock model with tool use works: set `MODEL_ID` (and `BEDROCK_REGION`).
AWS's setup script lets the agent role call Anthropic models only; for another
model, add it to the role's `InvokeModel` statement. Anthropic models also need,
once per AWS account, the use-case form and a first message in the Bedrock
playground by a user who may subscribe in AWS Marketplace (the account's root
user, or one with `AWSMarketplaceManageSubscriptions`): that first use
subscribes the account. Until then calls fail with "Model use case details have
not been submitted" or "not authorized to perform ... aws-marketplace:Subscribe".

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
- `invoices/stadswarmte-metodius-*.xml`: written for this sample (Peppol BIS
  Billing 3.0, Dutch rules): a district heating company's monthly invoice to a
  housing association. Stadswarmte Metodius B.V. is fictional, a tribute to a
  man who ran a district heating company for years. Its VAT number
  NL999999990B01 has valid check digits and is not registered (VIES); the KVK
  numbers are placeholders. The IBANs are widely published examples, not
  customers' accounts: NL91 ABNA 0417 1643 00 (the account on file) and
  NL20 INGB 0001 2345 67 (the changed one). `vendors.json` is fictional too.
