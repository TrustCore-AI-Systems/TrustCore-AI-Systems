<div align="center">

<img src="https://trustcore.fi/assets/shared/uusilogo.png" alt="TrustCore AI Systems Oy — official logo" width="340">

**Engineering milestone · 15 December 2026**

## Five components. One governed execution chain.

Prompt Preflight → EverCore → GhostRouter → RES Core → Final Gate

**6/6 acceptance scenarios passed** · **57/57 evidence files matched their SHA-256 hashes**

[**Explore the Control Room**](https://trustcore.fi/control-room/) · [Read the milestone announcement](https://www.linkedin.com/feed/update/urn:li:activity:7538690793520304130/)

</div>

We tested the full chain locally with a synthetic invoice and a test receiver. No real payments were made.

| Acceptance scenario | Observed result |
| --- | --- |
| Valid authorization | The receiver confirmed exactly one delivery. |
| Missing authorization | `DENIED` · 0 deliveries |
| Expired authorization | `DENIED` · 0 deliveries |
| STOP before execution | `DENIED` · 0 deliveries |
| Delivery acknowledgment interrupted | The receiver recorded one delivery. The sender marked the outcome `UNKNOWN` for reconciliation and did not retry automatically. |
| Work resumed in a new session | The new session inherited no execution authority. |

---

<div align="center">

# TrustCore AI Systems Oy

**Models decide. Systems authorize.**

### Control before consequence.

**Independent authorization controls for consequential AI-agent actions.**

[Website](https://trustcore.fi/) · [Discuss Final Gate](mailto:kari.hyotyla@trustcore.fi?subject=Final%20Gate%20enquiry) · [Contact](mailto:kari.hyotyla@trustcore.fi)

</div>

---

## The problem

AI agents can propose payments, updates, tool calls and other actions that affect real systems.

**A model's decision is not permission to execute.** Logging an action after it happens is not the same as controlling it before it happens.

## What is Final Gate?

**Final Gate** is TrustCore's flagship technology: a control boundary between a proposed AI action and its execution. The aim is to check that the *specific action* is permitted **at the moment of effect**, and to retain evidence of the decision and observed outcome.

```text
AI / AGENT PROPOSES AN ACTION
              |
              v
    AUTHORITY + POLICY + SCOPE
              |
              v
          FINAL GATE
          /        \
       ALLOW       DENY
         |           |
     EXECUTION    NO EXECUTION
         \         /
          EVIDENCE
```

The control is intended to distinguish **proposal**, **authorization**, **attempt** and **actual effect**. A convincing model output, a success-shaped signal, or a prior approval must not silently become current execution authority.

## Discuss Final Gate

**One workflow. One consequential action. One authorization boundary. One reviewable proof.**

We work with a technical decision-maker to scope a single use case and evaluate whether an AI-proposed action can be allowed or refused **before** the consequential operation.

**A scoped evaluation can include:**

- Define the proposed action, target, decision owner and permitted conditions.
- Agree on **ALLOW / DENY** cases and what would count as convincing evidence.
- Demonstrate the scoped control boundary in a controlled environment.
- Review test outcomes, evidence and the remaining gaps together.

A scoped evaluation is a **bounded technical evaluation**, not a promise of a completed production integration, payment-provider certification or a universal AI security platform. Production integrations and any additional work require separate scoping.

The scope and commercial terms are agreed individually in a written proposal.

**Interested in a technical evaluation?**  
[Email TrustCore about Final Gate](mailto:kari.hyotyla@trustcore.fi?subject=Final%20Gate%20enquiry)

## Evidence before claims

TrustCore's local reference implementations and demonstrations use controlled test cases, mock effects and explicit authorization boundaries. A test result applies to **the stated test scope**; it is not evidence that a live payment network or an unrelated customer system has been integrated.

We distinguish between:

- What an AI system **proposed**.
- What a trusted authority **permitted or denied**.
- What the executor **actually did**.
- What the available evidence **can and cannot establish**.

The engineering direction is deliberately narrow: **models may decide what to propose; systems must authorize what may act.**

---

## Suomeksi

**TrustCore AI Systems Oy kehittää kontrollia tekoälyagentin ehdotuksen ja todellisen vaikutuksen väliin.**

Tekoäly voi ehdottaa maksua, järjestelmämuutosta tai työkalun käyttöä. Ehdotus ei kuitenkaan yksin ole lupa toteuttaa toimintoa.

**Final Gate — TrustCoren kärkituote**

Arviointi voidaan rajata yhteen työnkulkuun, yhteen seuraukselliseen toimintoon ja yhteen valtuutusrajaan. Rajaus ja kaupalliset ehdot sovitaan asiakaskohtaisesti. Kontrolloidun ympäristön tekninen arviointi ei ole väite valmiista tuotantointegraatiosta.

**Kysy Final Gatesta:** [kari.hyotyla@trustcore.fi](mailto:kari.hyotyla@trustcore.fi?subject=Final%20Gate%20enquiry)

---

**TrustCore AI Systems Oy** · Finland · Business ID **3618251-2**  
[trustcore.fi](https://trustcore.fi/) · [kari.hyotyla@trustcore.fi](mailto:kari.hyotyla@trustcore.fi)

<sub>Private implementation details and customer data are not published here. This profile describes Final Gate and the scope of a potential technical evaluation; it does not claim completed customer deployments.</sub>
