---
title: "Event 2"
date: 2026-11-14
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# First Cloud AI Journey meetup: Taking AI from prototype to production (November 14, 2026)

The meetup ran from 9 a.m. to 12 p.m. on a Saturday, on the 26th floor of Bitexco Financial Tower and had three connected sessions. The first explained why a prototype that works well still isn't ready for a company to use, the second introduced Amazon Bedrock AgentCore, and the third put everything into a concrete application. I joined as an attendee.

### Speakers

- Khang Duong, FCAJ member (session 1)
- Not remember
- Khuong Huynh and Bao Nguyen (session 3)

### Sessions

#### 1. From Prototype to Production: Secure, Reliable, Scalable Enterprise AI on the Cloud

Khang Duong compared academic AI to a home kitchen and enterprise AI to a restaurant chain. In the home kitchen, the data is clean, there are few users and accuracy is the main goal. In the restaurant chain, the model is only the recipe. Serving customers every day also takes a data pipeline, monitoring and four pillars:

- Security uses KMS to protect data, IAM to control access and Guardrails for risks specific to AI.
- Scalability relies on Lambda, Auto Scaling and a load balancer to follow the number of customers.
- Reliability needs health checks, retries, failover and alarms. If one oven breaks, a backup has to be ready.
- Cost means paying per use, right-sizing resources and caching.

AWS handles the infrastructure: it scales with demand, offers redundant zones and charges for what you use. Amazon Bedrock provides ready-made models. AgentCore was compared to the restaurant manager, in charge of Runtime, Memory and Identity.

The advice on cost used the same kitchen image. A large model acts as head chef (the orchestrator) and hands out the work, while repetitive or specialized tasks go to smaller, cheaper models.

![A large model is the head chef, and small, cheap models handle each dish](/images/4-Event/event2-use-ai-wisely.jpg)

*A large model is the head chef, and small, cheap models handle each dish*

#### 2. Scaling AI agents for the enterprise with Amazon Bedrock AgentCore

This session opened with three challenges in scaling agents: security and scalability, integration and context, and observability and evaluation. Three companies served as examples.

Cox Automotive owns many brands, including Autotrader and Kelley Blue Book. Its agents access sensitive data across those brands, so they need least-privilege permissions, and the company had no standard environment or reference architecture for scaling. According to the [AWS case study](https://aws.amazon.com/solutions/case-studies/cox-auto-case-study), using AgentCore Runtime as the shared environment cut deployment time from months to days.

Mobileye's support ticket system is on-premises and can't be reached from AWS. A local orchestrator inside the internal network picks up tickets, sends them to the cloud agent and writes the answers back, so no inbound path has to be opened. The agent reads pipeline data through MCP, and every MCP tool call is traced. The [AWS blog post](https://aws.amazon.com/blogs/machine-learning/how-mobileye-transformed-support-operations-using-amazon-bedrock-agentcore/) reports that the system handles 66% of tickets automatically and that response time dropped from hours to about one minute. The team set a 95% target before building and reached 98%.

Duolingo was the example for evaluation: score the actual output the agent produces (the diff), not how good its wording sounds.

Agents are hard to check because they often don't raise a clear error when they get something wrong. To find the problem you have to follow each step, from the request to the tool call to the reply. The testing methods mentioned were code checks, LLM-as-a-judge and red teaming.

![Trace each of the agent's steps first, then grade the result](/images/4-Event/event2-observe-evaluate.jpg)

*Trace each of the agent's steps first, then grade the result*

The session ended its overview with three reminders. Build in security and scalability from the start. An agent is only valuable once it is connected to real systems and data. And what you can't measure, you can't trust, so log everything and set targets before you begin.

##### Runtime and shared responsibility

Running an agent on your own machine is enough for experiments. Serving customers over the internet calls for AgentCore Runtime, together with the Strands Agents SDK to coordinate models and tools. AWS manages compute, session isolation and scaling. Business rules, data, tools and testing remain our responsibility.

##### Four AgentCore capabilities

- Identity separates Inbound Auth from Outbound Auth. A Workload Access Token carries two identities, the agent and the end user, so the system knows which agent is acting for whom.
- Gateway sits between the agent and external APIs. It exchanges the incoming OAuth2 token (from Amazon Cognito) for a workload token, then exchanges that for an outbound token. Tokens are kept in a vault and cached.
- Memory stores chat and session state synchronously in the short-term tier. The long-term tier is extracted asynchronously using semantic, user preference, summarization, episodic or custom strategies.
- Observability follows the OpenTelemetry standard and shows tokens, latency, tool calls and LLM calls in one trace. That data feeds into AgentCore Evaluations, which scores agent quality.

![Short-term memory is written synchronously, long-term memory is extracted asynchronously](/images/4-Event/event2-agentcore-memory.jpg)

*Short-term memory is written synchronously, long-term memory is extracted asynchronously*

#### 3. From AgentCore to a real application with Langfuse

Khuong Huynh and Bao Nguyen turned the theory from the first two sessions into a working system. The agents follow the ReAct loop: reason, call a tool, read the result, then reason again. The speakers introduced four patterns for coordinating multiple agents: Routing/Supervisor, Sequential, Parallel and Evaluator-Optimizer.

The example system uses FastAPI and a router that sends each request to one of three agents:

- `qa_agent` answers questions with RAG and searches documents using FAISS.
- `ticket_agent` handles tickets and has an approval gate. The agent only makes a proposal, and nothing happens until a person approves it.
- `research_agent` looks things up on the web with Tavily.

Langfuse records the workflow and each tool call for later review.

The AWS architecture is designed for multiple AZs with ALB, NAT Gateway and ECS/Fargate, with images stored in ECR. Bedrock provides the models, DynamoDB stores data, Secrets Manager and IAM cover security, CloudWatch monitors the system, and Cost Explorer and Budgets track spending. ![AWS architecture of the example system](/images/4-Event/event2-aws-architecture.jpg)

*AWS architecture of the example system*

A Now/Next roadmap showed what is in place and what comes later. The system already has tool boundaries, an approval gate, health checks and tracing. Next steps include identity and secret management, system monitoring and budgeting.

### What I took away

The last session grouped everything into three layers:

- Build covers creating the agent with Strands, RAG and tool calling.
- Control keeps the agent within limits through human approval, validation and least privilege.
- Operate covers security, scalability, reliability and cost.

A prototype usually has only the Build layer. The other two are the extra work needed to take it to production.

![Me at the meetup on November 14, 2026](/images/4-Event/event2-selfie.jpg)

*Me at the meetup on November 14, 2026*
