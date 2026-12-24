# Evaluating a Hybrid Conversational AI and Robotic Process Automation Framework for Health-Camp Registration

> **Direct Paper Access:** [Open Full IEEE PDF Paper (9 Pages)](./CampPulse_AI_Research_Paper.pdf) | [Back to Repository](../README.md)

**Authors:** Dr. Ankit Verma (Associate Professor), Mudassar Quraishi, Faisal Khan, Nikhil Mittal, Ayush Kumar  
**Affiliation:** Department of Computer Applications, KIET Group of Institutions, Ghaziabad, Uttar Pradesh, India

## Abstract

Registering people at a community health camp involves collecting personal details, checking mandatory fields, clarifying vague answers, and entering verified records into a central registry. Conversational large language models (LLMs) let participants give this information in plain language, but raw model output often has missing fields, unsupported values, or broken formatting. Robotic process automation (RPA) enters repetitive data reliably, but struggles when the input is free-form speech.

We present **CampPulse AI**, a hybrid registration framework that combines conversational LLM extraction, deterministic rule validation, human-in-the-loop (HITL) review, and idempotent UiPath automation. Schema and business-rule checks run before any record reaches the RPA queue, and every request moves through an explicit state machine with an audit trail.

**Index Terms:** Conversational AI, large language models, robotic process automation, health-camp registration, data validation, human-in-the-loop, process automation, idempotency, software testing.

## Key Benchmark Highlights (200-Case Suite & 780 Concurrent Requests)

| Metric | Denominator | Measured Value | 95% Wilson CI |
| --- | --- | --- | --- |
| Field extraction match (FEM) | 600 fields | **92.3%** (554) | 89.9%–94.2% |
| Record exact match (REM) | 100 records | **84.0%** (84) | 75.6%–89.9% |
| True rejection rate (TRR) | 50 invalid | **94.0%** (47) | 83.8%–97.9% |
| False acceptance rate (FAR) | 50 invalid | **6.0%** (3) | 2.1%–16.2% |
| False rejection rate (FRR) | 100 valid | **8.0%** (8) | 4.1%–15.0% |
| Confirmed registration rate (CRR) | 100 approved | **96.0%** (96) | 90.2%–98.4% |
| Median / p95 end-to-end latency | 100 approved | **4.2 s / 9.8 s** | — |
| Concurrency error rate (CER) | 780 requests | **3.1%** (24) | 2.1%–4.5% |

## Full Paper Preview (Pages 1–9)

---

### Page 1

![Research Paper Page 1](./pages/page_01.jpg)

---

### Page 2

![Research Paper Page 2](./pages/page_02.jpg)

---

### Page 3

![Research Paper Page 3](./pages/page_03.jpg)

---

### Page 4

![Research Paper Page 4](./pages/page_04.jpg)

---

### Page 5

![Research Paper Page 5](./pages/page_05.jpg)

---

### Page 6

![Research Paper Page 6](./pages/page_06.jpg)

---

### Page 7

![Research Paper Page 7](./pages/page_07.jpg)

---

### Page 8

![Research Paper Page 8](./pages/page_08.jpg)

---

### Page 9

![Research Paper Page 9](./pages/page_09.jpg)
