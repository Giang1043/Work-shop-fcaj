---
title: "Event 1"
date: 2026-10-24
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# First Cloud AI Journey meetup (October 24, 2026)

The meetup was on a Saturday morning, from 9 a.m. to 12 p.m., on the 26th floor of Bitexco Tower. There were five talks about cloud and AI agents, most of them by people working in industry. I went as an attendee.

### Speakers

- Kiệt Trần, Revve AI
- Long Huỳnh, Styl Solution
- Thịnh Nguyễn, Styl Solution
- Xuân An, Leader of AWS Student Builder Group HCMUTE, former backend developer, now freelancing
- Khoa Kiều, Technical Lead, Digital Transformation at ACB
- Nghị Danh, AI Engineer at Renova Cloud, AWS Community Builder

### Sessions

#### 1. Hear, Think, Speak: Building a Vietnamese voice-AI contact center on AWS

Kiệt Trần talked about how Revve AI built a contact center that speaks Vietnamese. The hard part is latency, because a call feels awkward when you finish talking and then have to wait. On the slide, the system waits 0.3-1.8 seconds to be sure the caller is done, and the LLM needs about 0.47 seconds more to return its first token. Callers can interrupt the AI. It also knows to ignore small filler words like "vâng" and "dạ".

![The path of one call through Revve AI's system](/images/4-Event/event1-voice-ai.jpg)

*The path of one call through Revve AI's system*

The demo was live. The AI phoned someone and ran a screening interview in Vietnamese for a Cloud Engineer position, and it sounded very natural.

Some models now listen and speak directly in audio, but Revve AI still takes the longer route: turn speech into text, send it to an LLM, then read the answer aloud. That way they can check the text before the AI says it and pick models that work well in Vietnamese. Vietnamese has its own problems too. The model that decides whether a caller has finished speaking gets 94% in English but only 79% in Vietnamese. And something like "500K" has to be written out in words first, or the AI reads it wrong.

#### 2. AWS Resource Access Manager

Long Huỳnh's talk was about AWS Resource Access Manager (RAM), which lets accounts in the same AWS Organization use the same resources. The example was an account that only looks after networking. It creates a subnet or a transit gateway and shares it, and the other accounts use it without building their own. The company spends less and has one place to manage the network. RAM costs nothing extra, and you can share with a whole OU without typing in account IDs.

![A network account shares subnets with accounts A and B through AWS RAM](/images/4-Event/event1-ram-shared-vpc.jpg)

*A network account shares subnets with accounts A and B through AWS RAM*

The talk also went over IAM policies and SCPs. An IAM policy gives permissions to a user or role, and an SCP is the ceiling for the whole account, so even a very broad IAM policy can't get past it. One easy mistake is with AZ names: the same name can be a different place in another account, so you have to look at the AZ ID when sharing subnets.

#### 3. AWS Pentest with AWS Continuum / Security Agent

According to Thịnh Nguyễn's slides, a manual pentest takes weeks, and hiring an outside firm costs around $5,000-$20,000 each time. The talk showed how to check security earlier with AWS Security Agent. The agent can look at a design document, review Terraform code and leave comments directly on a GitHub or GitLab pull request. Once the application is on SIT/UAT, it acts as a real user and pentests it.

![Slide on security review inside pull requests](/images/4-Event/event1-code-security-review.jpg)

*Slide on security review inside pull requests*

Security Agent can't get past MFA, biometrics or mTLS. It also has trouble finding business-logic flaws if nobody gives it enough context.

Security Agent is now part of AWS Continuum, which launched in June 2026. The [AWS documentation](https://docs.aws.amazon.com/securityagent/latest/userguide/cicd-pentest.html) explains how to run the pentest in a CI/CD pipeline right after a deployment. You choose a severity level, and if the agent finds anything at that level or above, the release is blocked.

#### 4. Amazon Bedrock AgentCore

AgentCore has a lot of parts, and Xuân An picked two to explain in detail, Runtime and Memory.

Runtime is where the agent runs. Each conversation gets its own microVM, which is [deleted when the session ends](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-sessions.html), so one person's data doesn't end up in another person's session. According to the [pricing page](https://aws.amazon.com/bedrock/agentcore/pricing/), you don't pay for CPU while the agent is waiting on I/O. Xuân An said the microVMs run on EC2 Spot, which is cheap but can be reclaimed. I wrote that down as it was said in the talk; the AWS documentation doesn't mention it.

![Each session_id goes to its own microVM with its own disk and memory](/images/4-Event/event1-agentcore-microvm.jpg)

*Each session_id goes to its own microVM with its own disk and memory*

To put an agent on Runtime, you package the code as a Docker image and push it to ECR, or zip it and upload it to S3. Xuân An tried this live but couldn't create the runtime because the account had hit a limit. This often happens with new or rarely used accounts, and you have to ask AWS to raise it.

As for Memory, short-term memory keeps the current conversation word for word. Long-term memory runs in the background and picks out things worth remembering, such as what the user likes, for next time. The example was an agent that gives work to two others, one booking flights and one booking hotels. Each has its own branch of memory, so they don't mix up each other's conversations.

At the end, Xuân An said that back in third year it was all still unclear: no knowledge of cloud, and no idea which field to go into. The advice to us was to study on our own, because what we learn at school is only a very small part, and to join the AWS Student Builder Group at our university so we have people to learn with.

#### 5. Kiro Crew

This was my favorite session. Kiro Crew is an open-source tool AWS released in August 2026 for running an AI agent 24/7 on your own server. You can shut your laptop and go to bed, and [the bot and its scheduled jobs keep running](https://kiro.dev/docs/crew/running-24-7/).

Khoa Kiều and Nghị Danh gave this session together. Nghị Danh mostly talked about how to hand work to an agent without worrying. It can write files by itself, but before deploying CloudFormation it has to stop and wait for someone to approve. Delete commands are blocked at the tool level, and secrets are masked. When it gets something wrong, it saves that to memory or turns it into a skill so it won't do it again.

![The checks a request passes through before a tool is allowed to run](/images/4-Event/event1-kiro-crew-guardrails.jpg)

*The checks a request passes through before a tool is allowed to run*

The Q&A was mostly about the context filling up. At around 70-90%, Auto Compact summarizes the older part. To see where the tokens are going, you open Break down context. Old memories have to be cleaned up as well, or the agent keeps bringing up old things and costs more to run.

### What I took away

Listening to the speakers, I realized how much more there is to know in real work than what I knew. A voice AI that already speaks Vietnamese still has to worry about tenths of a second. An agent that already does its job still needs someone to decide what it is allowed to delete.

I also realized I need to be more confident and go up and talk to people at events like this. Thank you to the speakers and organizers for making time for students.

![Me at the meetup on October 24, 2026](/images/4-Event/event1-selfie.jpg)

*Me at the meetup on October 24, 2026*
