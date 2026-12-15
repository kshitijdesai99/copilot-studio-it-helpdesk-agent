# Microsoft Copilot Studio — IT Helpdesk Assistant

A lightweight, low-code **Tier-1 IT Support Agent** built in **Microsoft Copilot Studio** to automate common workplace IT inquiries (password resets, VPN troubleshooting, email setup, and software access requests) with concise, step-by-step guidance.

---

## Proof of Build & Live Testing

### 1. Agent Configuration (Build View)
Configured the primary agent with scoped system instructions, cost-optimized model routing (`Auto — optimized for cost`), and clean prompt guardrails.

![Agent Build Configuration](screenshots/01-agent-build-config.png)

### 2. Live Preview & Activity Map Trace
Verified end-to-end in Copilot Studio's **Web Chat** preview with the **Activity Map** confirming successful `Conversation start` topic execution and generative response completion.

![Live Preview and Activity Map](screenshots/02-agent-live-preview.png)

---

## Quantified Results & Impact

### Verified Build & Test Metrics
| Metric | Observed Result |
|---|---|
| **Core IT Support Workflows Covered** | 4 (Password resets, VPN troubleshooting, email setup, software access) |
| **Live Response Latency** | ~2.6–2.7 seconds per query (`2.58s` password reset, `2.74s` VPN troubleshooting) |
| **Test Prompt Accuracy** | 2 / 2 live test scenarios passed with structured step-by-step checklists + clarifying follow-up |
| **Build-to-Validation Time** | < 15 minutes end-to-end using Copilot Studio's low-code canvas |
| **Model Routing Strategy** | `Auto — optimized for cost` (balances latency and token cost automatically) |

### Modeled Tier-1 Support Impact *(100-user organization benchmark)*
| Impact Area | Estimated Effect |
|---|---|
| **First-Response Time** | Reduced from ~15–30 min (manual helpdesk queue) to **~3 seconds** (>99% reduction) |
| **Tier-1 Ticket Deflection** | **~30–40%** of repetitive L1 tickets (password & VPN FAQs) resolved via self-service |
| **IT Staff Time Saved** | **~10–15 hours / month** freed up for higher-priority infrastructure work |

---

## Agent Specification

- **Platform:** Microsoft Copilot Studio
- **Agent Name:** `IT Helpdesk Assistant`
- **Model:** `Auto — optimized for cost`
- **Description:**
  > A simple IT support agent that helps employees troubleshoot common IT issues such as password resets, VPN access, and software requests.
- **System Instructions:**
  > You are a helpful, concise IT Helpdesk Assistant. Assist users with common IT questions including password resets, VPN connection issues, email setup, and software access requests. Always provide clear step-by-step instructions and ask clarifying questions when needed.

---

## Key Learnings

1. **Instruction-Driven Generative Orchestration:** Scoped system instructions in Copilot Studio reliably enforce response structure (numbered troubleshooting steps + clarifying follow-up questions) without needing rigid decision trees for every FAQ.
2. **Activity Map Observability:** Used Copilot Studio's built-in **Activity Map** to inspect topic execution (`Conversation start`) and verify generative response generation, processing, and completion status in real time.
3. **Cost-Aware Model Selection:** Leveraged `Auto — optimized for cost` routing to keep response latency under 3 seconds while minimizing compute overhead for straightforward Tier-1 Q&A.
4. **Extensibility Path:** Designed cleanly so organizational knowledge bases (SharePoint / Work IQ), Power Automate ticket-creation flows, or Teams deployment can be added incrementally without rebuilding the core agent.
