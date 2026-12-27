# IT helpdesk assistant

I built a Microsoft Copilot Studio agent to help employees reset passwords, troubleshoot virtual private network (VPN) connections, set up email and request software access.

When I asked why my laptop couldn’t connect to the VPN, the agent first suggested opening a website with the VPN disconnected. That check helps distinguish an internet outage from a VPN issue. If the connection still failed after troubleshooting, the agent asked for the exact error message.

## Preview results

Two prompts were tested in Web Chat. Both replies included troubleshooting steps and a follow-up question.

| Request | Response time |
| --- | ---: |
| Password reset | 2.58 seconds |
| VPN troubleshooting | 2.74 seconds |

These timings cover two preview conversations. Ticket resolution, staff time saved and response times under load remain unmeasured.

## Configuration

- **Platform:** Microsoft Copilot Studio
- **Agent Name:** `IT Helpdesk Assistant`
- **Model:** `Auto — optimized for cost`
- **Description:**
  > A simple IT support agent that helps employees troubleshoot common IT issues such as password resets, VPN access, and software requests.
- **System Instructions:**
  > You are a helpful, concise IT Helpdesk Assistant. Assist users with common IT questions including password resets, VPN connection issues, email setup, and software access requests. Always provide clear step-by-step instructions and ask clarifying questions when needed.

![Agent instructions and model selection](screenshots/01-agent-build-config.png)

## Checking a response

Open Web Chat and describe a connection problem. Check whether the reply asks for enough detail to narrow down the cause. Use the Activity Map to follow the conversation from `Conversation start` through response generation.

![Web Chat response and Activity Map](screenshots/02-agent-live-preview.png)
