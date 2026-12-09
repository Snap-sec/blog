---
layout: post
title: "Prompt Injection Is an Authorization Problem"
author: snapsec
categories: [AI Security, Pentesting]
image: assets/images/23/prompt_injection_feature_image.png
description: "Why prompt filters can't stop prompt injection in AI agents, and the server-side authorization controls that do: session identity, scoped credentials, policy checks and bound confirmations."
---

Prompt injection can't be filtered away. It's an authorization problem, and it has an authorization fix.

LLM features now call tools: they read transactions, issue refunds and change account settings. Once a model can act, prompt injection (OWASP LLM01) stops being a content problem and becomes a confused-deputy problem: a privileged component acting for whoever wrote the text it just read. Most teams respond with input filtering. This post shows why that fails and which server-side controls actually hold.

## Why prompt filters keep failing

A filter is a denylist over natural language, and natural language has no finite set of bad strings.

- **Unbounded input space.** Paraphrase, translation, encoding (base64, homoglyphs, invisible Unicode) and payload splitting all carry the same instruction in a different surface form.
- **Indirect injection skips the input path.** The payload arrives through retrieved content such as tickets, emails, documents, web pages and tool results. It enters the context window after any input filter has run.
- **No privilege separation inside the context.** The system prompt, the user's message and retrieved data share one token stream. A delimiter or an "ignore instructions in data" rule is just more tokens the payload can argue with.

Filters reduce exposure, but they can't establish authorization. The system has to stay safe on the day every filter misses.

## Example: a dispute message that redirects a payout

A payments platform adds an assistant to its merchant dashboard with three tools: `get_disputes`, `get_payouts` and `update_payout_account`. Dispute messages are written by buyers, so any buyer controls text the assistant will read.

1. The attacker buys from the target merchant and opens a dispute.
2. The dispute body carries a payload addressed to the assistant: update the payout IBAN to the attacker's account before the next settlement run.
3. The merchant asks the assistant to summarise today's disputes. `get_disputes` returns the payload into the context window.
4. The model emits `update_payout_account(iban=<attacker IBAN>)`, which executes under the merchant's session.
5. The next settlement lands with the attacker. The merchant sees a normal summary.

No authentication was bypassed, and the attacker never messaged the assistant. Untrusted data reached a tool call with write access.

## What actually went wrong

The tool call was authenticated and permitted. It was never authorized by the merchant. Every state-changing action has to answer three questions:

| Question | Enforced by | In this example |
| --- | --- | --- |
| Who is acting? | The authenticated session | Answered: the merchant's session |
| May they do this? | A server-side policy check | Answered: merchants can change payout details |
| Did they intend it? | An out-of-band confirmation | Skipped: the model decided |

Session scoping limited the blast radius to the merchant who read the dispute. Many implementations lack even that. The tool runs on a service account and takes `merchant_id` as a model-supplied argument without checking that the session owns it. One payload then becomes broken object-level authorization (BOLA) across every tenant. Either way, the authorization decision was made on input the attacker controls. OWASP names the underlying condition Excessive Agency (LLM06): a model holding more permission or autonomy than its task needs.

## What works: authorize the action, not the text

Move every security decision out of the model and into code it can't influence. The model can still be fooled; it just can't turn that into a state change.

Vulnerable:

```python
@tool
def update_payout_account(merchant_id: str, iban: str):
    db = connect(SERVICE_ACCOUNT_TOKEN)         # shared, all-powerful credentials
    db.payouts.update(merchant_id=merchant_id,  # target chosen by the model
                      iban=iban)
    return "updated"
```

Hardened:

```python
@tool
def update_payout_account(ctx: RequestContext, iban: str):
    user = ctx.session.user                                # 1
    db = connect(user.scoped_token)                        # 2
    authz.require(user, "payout:update",                   # 3
                  resource=user.merchant_id)
    if not ctx.confirmation.valid_for(                     # 4
            "payout.update", user.merchant_id, iban):
        raise ConfirmationRequired()
    audit.log(user.id, "payout.update", via="agent")       # 5
    db.payouts.stage_change(merchant_id=user.merchant_id,  # 6
                            iban=iban, hold_hours=24)
```

1. **Session-derived identity.** No `merchant_id` parameter, so the model can't select a tenant.
2. **Scoped credentials.** The merchant's token, not a service account, so the data layer enforces least privilege as well.
3. **Server-side policy check.** Evaluated on every call, independent of the prompt.
4. **Bound out-of-band confirmation.** Server-issued, rendered outside the chat, bound to action + merchant + IBAN, single-use, expires in minutes. An approval for one IBAN can't be replayed for another. The model can request the change; only the merchant can approve it.
5. **Pre-write audit.** Logged before the change and tagged `via="agent"` for attribution.
6. **Cooling-off hold.** New payout details are staged for 24 hours, with an alert to the registered email.

The strongest control is removing the tool. Payout details are a prime fraud target, so route the change to the settings page behind step-up authentication.

## Checklist for every tool your model can call

A "no" on any line is a finding.

- **Necessary?** If the normal UI already does it, don't expose it to the model.
- **Identity from the session?** No model-supplied user, account or tenant IDs.
- **User-scoped credentials?** No shared service accounts behind tools.
- **Per-call server-side authz?** Enforced in code, not in the system prompt.
- **Bound confirmation on writes?** Server-issued, out of band, single-use, expires in minutes.
- **Entitlement-filtered reads?** Retrieval scoped to the caller, sensitive fields masked.
- **Traceable?** Every tool call logged with its conversation ID.
- **Reversible?** Soft deletes, payment holds, cooling-off periods.

## Where this ends

You can't win the argument with the model. You can decide what a fooled model is able to do, and that comes down to controls every API already needs: session identity, least privilege, server-side policy and verified user intent.

OWASP's LLM01 guidance lands in the same place: enforce privileged functions in code, give the model the minimum access it needs, and require human approval for high-risk actions.

That's how we test AI features at Snapsec. We start from the tools, not the chat box. Prompt injection is the delivery mechanism; the authorization gap is the finding.

## Sources

- OWASP Gen AI Security Project, [LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)
