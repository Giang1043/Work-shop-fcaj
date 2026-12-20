---
title: "Event 1"
date: 2026-10-24
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# First Cloud AI Journey meetup (October 24, 2026)

The meetup ran from 9 a.m. to 12 p.m. on a Saturday, on the 26th floor of Bitexco Financial Tower. It packed five sessions on cloud and AI agents into three hours, most of them given by engineers working in industry. I joined as an attendee.

### Speakers

- Kiệt Trần, Revve AI
- Long Huỳnh, Styl Solution
- Thịnh Nguyễn, Styl Solution
- Xuân An, Leader of AWS Student Builder Group HCMUTE
- Khoa Kiều, Tech Lead at ACB
- Nghị Danh, AI Engineer at Renova Cloud, AWS Community Builder

### Sessions

#### 1. Hear, Think, Speak: Building a Vietnamese voice-AI contact center on AWS

Kiệt Trần walked through the architecture of a voice-AI contact center that speaks Vietnamese. The main problem is latency: if callers have to wait too long after they finish speaking, the conversation feels awkward. According to the slides, the system waits 0.3-1.8 seconds to be sure the caller has finished, and the LLM returns its first token after about 0.47 seconds. Callers can also interrupt the AI, while filler words such as "vâng" and "dạ" don't count as interruptions.

![The path of one call through Revve AI's system](/images/4-Event/event1-voice-ai.jpg)

*The path of one call through Revve AI's system*

The demo was live. The AI phoned someone and ran a screening interview in Vietnamese for a Cloud Engineer position, and it sounded very natural.

#### 2. AWS Resource Access Manager

Long Huỳnh introduced AWS Resource Access Manager (RAM), which shares resources between accounts in the same AWS Organization. For example, a networking account can create subnets or a transit gateway and share them, so the other accounts don't have to build their own. This saves money and keeps network administration in one place.

On permissions, IAM policies grant access to individual users and roles, while SCPs set a ceiling for the whole account. However broad an IAM policy is, the effective permissions can't go past that ceiling.

![A network account shares subnets with accounts A and B through AWS RAM](/images/4-Event/event1-ram-shared-vpc.jpg)

*A network account shares subnets with accounts A and B through AWS RAM*

#### 3. AWS Pentest with AWS Continuum / Security Agent

Thịnh Nguyễn talked about checking security early, before deployment. The tooling reviews Terraform code and plugs into GitHub or GitLab pull requests, so problems show up during review. Once the application is on SIT/UAT, Security Agent acts as a real user and pentests it automatically.

![Slide on security review inside pull requests](/images/4-Event/event1-code-security-review.jpg)

*Slide on security review inside pull requests*

The tool has limits too. MFA, biometrics or mTLS will stop the agent, and it struggles to find business-logic flaws without enough context.

AWS launched Continuum in June 2026, and Security Agent is now part of it. According to the [AWS documentation](https://docs.aws.amazon.com/securityagent/latest/userguide/cicd-pentest.html), the pentest can run as a CI/CD step right after a deployment and block promotion to production when a finding reaches the severity you set.

#### 4. Amazon Bedrock AgentCore

Xuân An focused on two components an agent needs in production.

Agent Runtime is where the agent runs. Each session gets its own microVM, which is [terminated when the session ends](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-sessions.html), so one user's data doesn't leak into another's session. On [cost](https://aws.amazon.com/bedrock/agentcore/pricing/), CPU is billed only while the agent is working, not while it waits for I/O. Memory is billed on peak usage.

![Each session_id goes to its own microVM with its own disk and memory](/images/4-Event/event1-agentcore-microvm.jpg)

*Each session_id goes to its own microVM with its own disk and memory*

Memory has two tiers. Short-term memory stores the current conversation synchronously. Long-term memory works asynchronously in the background and extracts things worth keeping, such as user preferences, for later sessions.

#### 5. Kiro Crew

This was my favorite session. Khoa Kiều and Nghị Danh showed how to keep an AI agent running 24/7 to help with code review and system checks. Kiro Crew is an open-source tool AWS released in August 2026. You host it yourself, and its [Slack bot and scheduled jobs keep running](https://kiro.dev/docs/crew/running-24-7/) while you are away from your desk.

The Q&A at the end covered three practical topics:

- Kiro Crew can create artifacts inside the chat. The example was collecting real job-market data and charting it.
- When the context is about 70-90% full, Auto Compact summarizes the older part to free up space. Break down context shows how many tokens each component is using.
- Old memories need regular cleanup, otherwise costs keep growing. The agent also needs guardrails so it can't delete infrastructure on its own or leak the server's secrets and credentials.

![The checks a request passes through before a tool is allowed to run](/images/4-Event/event1-kiro-crew-guardrails.jpg)

*The checks a request passes through before a tool is allowed to run*

### What I took away

What people deal with in real projects is much broader than what I knew before. Besides features, the sessions covered things that have to be handled in production, such as latency, cost, permissions and limits on what the AI may do.

I also realized I need to be more confident about talking to people and making connections at events like this. Thank you to the speakers and organizers for taking the time to share with students.

![Me at the meetup on October 24, 2026](/images/4-Event/event1-selfie.jpg)

*Me at the meetup on October 24, 2026*
