---
title: "Event 2"
date: 2026-11-14
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# First Cloud AI Journey meetup (November 14, 2026)

The second meetup was also on a Saturday morning, from 9 a.m. to 12 p.m., on the 26th floor of Bitexco Tower. Unlike last time, the three sessions followed on from each other and answered one question: how do you take an AI prototype and run it for real in a company? I went as an attendee.

### Speakers

- Khang Duong, FCAJ member (session 1)
- Phương Huyền, former OJT trainee at FCAJ (session 2)
- Lâm Anh, AI Engineer (session 2)
- One more speaker in session 2 whose name I don't remember
- Khuong Huynh and Bao Nguyen (session 3)

### Sessions

#### 1. From Prototype to Production: Secure, Reliable, Scalable Enterprise AI on the Cloud

Khang Duong compared academic AI to a home kitchen and enterprise AI to a restaurant chain, which made it very easy to picture. At home you cook for a few people, the ingredients are clean and the food only has to taste good. In a restaurant chain the model is only the recipe, and there is a lot more to take care of if you want to serve customers every day. Their tastes also change, so an old recipe stops working after a while. In AI that is called data drift.

What you have to take care of comes down to security, scalability, reliability and cost. For security, KMS encrypts the data, IAM gives people only the access they need, the way a cashier only opens the till, and Guardrails block attacks specific to AI such as prompt injection. At rush hour there are Auto Scaling and a load balancer. If one oven breaks, another has to take over right away. Promising 99.9% uptime sounds very high, but it still allows about 8.8 hours of downtime a year.

Most of the money goes to inference, meaning every time the model answers. The advice was to use a large model as the head chef who hands out the work, and give the simple dishes to smaller, cheaper models. But if a task is already small, splitting it across several agents costs more than letting one do it.

![A large model is the head chef, and small, cheap models handle each dish](/images/4-Event/event2-use-ai-wisely.jpg)

*A large model is the head chef, and small, cheap models handle each dish*

On AWS, Amazon Bedrock has models ready to use, and AgentCore was compared to the restaurant manager.

#### 2. Scaling AI agents for the enterprise with Amazon Bedrock AgentCore

##### Cox Automotive and Mobileye

Phương Huyền opened this session with the stories of two companies.

Cox Automotive has more than 29,000 employees and many car brands, including Autotrader and Kelley Blue Book. Its agents had to read sensitive data from several brands at once, and the company had no shared environment to run them in. [AWS says](https://aws.amazon.com/solutions/case-studies/cox-auto-case-study) that after moving to AgentCore Runtime, Cox could put a solution into production in days, where it used to take months. It now has 17 running.

Mobileye builds technology for self-driving cars. 66% of the tickets its engineers received only asked how far a data-processing session had got, and answering meant opening several systems. The difficulty was that the ticket system sits inside the company network, where AWS can't reach it. They put a program on the inside that picks up tickets, sends them to the agent in the cloud and writes the answers back, so they didn't have to open a way in from outside. According to the [AWS blog](https://aws.amazon.com/blogs/machine-learning/how-mobileye-transformed-support-operations-using-amazon-bedrock-agentcore/), the agent now handles 66% of all tickets by itself and replies in about one minute, where people used to wait hours. The success rate is 98%, above the 95% they were aiming for.

Then came the question of how to check an agent. An agent that gets something wrong often doesn't show an error, so you have to go back through each step, from the request to the tool calls to the reply. When you grade it, you grade what it actually produced, and Duolingo was the example. You can write code to check it, ask another LLM to grade it, or try attacking it.

![Trace each of the agent's steps first, then grade the result](/images/4-Event/event2-observe-evaluate.jpg)

*Trace each of the agent's steps first, then grade the result*

The line I wrote down from this part was that you can't trust what you can't measure. So you keep logs and set a target before you start building.

##### Strands and Runtime

Lâm Anh went on to explain why companies want a shared platform. Customer service has an agent and internal support has one too. If each team builds its own infrastructure, the same work gets done twice and every bug has to be fixed in each place.

In the code, developers use the Strands Agents SDK, an open-source library from AWS. Strands asks the model, calls a tool, gives the result back to the model and repeats until there is enough to answer. Running it on your own machine is fine for testing. When customers use it over the internet, it goes on AgentCore Runtime. AWS takes care of the servers, keeps sessions apart and scales. Business rules, which data and tools the agent may use, and testing are still up to us.

##### Identity, Gateway, Memory and Observability

The third speaker covered four other parts of AgentCore. This part was quite long, so I only wrote down the main points.

Identity is about who may do what. After a user logs in, the system doesn't hand their token to the agent. It exchanges it for a Workload Access Token that names both the agent and the user, so it is always clear who the agent is working for.

Gateway sits between agents and tools. A large company can have a hundred agents and thousands of tools, far too many to connect by hand. A person can also step in here. Say the rule only allows automatic refunds under $100. If a $200 order arrives damaged, the agent passes it to an employee to decide.

Memory has the same short-term and long-term tiers I heard about at the first meetup. What was new is that it has to stay up to date: if a user says they like black in the morning and changes to yellow in the afternoon, the agent should answer yellow.

![Short-term memory is written synchronously, long-term memory is extracted asynchronously](/images/4-Event/event2-agentcore-memory.jpg)

*Short-term memory is written synchronously, long-term memory is extracted asynchronously*

Observability shows which tools the agent called, how many tokens it used and where it was slow. You can have it message your phone when the load gets too high. When an agent is slow, it is usually because the prompt is too long, a new tool was just added or the servers are running above 80%.

#### 3. From AgentCore to a real application with Langfuse

Khuong Huynh and Bao Nguyen started with a question for the room: does an agent have to run on AgentCore to be used in a company? The answer was no. If it is secure, scalable, reliable and affordable, you can build it yourself, and that is how the demo system was made.

The demo was an internal company assistant. Ask it about the password rules and it looks them up in the documents. Tell it you can't get into the VPN and it writes a support ticket, and only sends it to Slack after you approve. It can search the web too.

Inside, a router reads each question and passes it to one of three agents, `qa_agent`, `ticket_agent` or `research_agent`. `qa_agent` uses RAG: documents are cut into small pieces and turned into vectors, then FAISS finds the pieces closest to the question. Answers include their source so people can check them. `research_agent` searches the web with Tavily. The whole thing runs on FastAPI.

Besides the router, the speakers compared a few other ways for agents to work together. If they work one after another, one wrong step makes the next ones wrong. If they work in parallel it is fast, but each may come back with something different. Having one agent do the work and another grade it is more careful, but it takes longer and needs a limit on the number of rounds so they don't go on forever.

Langfuse is connected to show which steps each question went through, how much it cost and how long it took.

![AWS architecture of the example system](/images/4-Event/event2-aws-architecture.jpg)

*AWS architecture of the example system*

On AWS, the application is packaged as an image in ECR and runs on ECS/Fargate in two AZs, with an ALB in front to split the load. Models come from Bedrock, data is stored in DynamoDB and secrets are kept in Secrets Manager. The system already has the approval step, health checks and tracing. The team still plans to add identity management, monitoring and budgets.

### What I took away

The wrap-up split the work into three layers, Build, Control and Operate. Build is getting the agent to work. Control is keeping it from doing more than it should, like the ticket approval in the demo. Operate is running it day to day, including security and cost. A prototype usually only has the Build layer, so there is still a lot of work between that and production.

![Me at the meetup on November 14, 2026](/images/4-Event/event2-selfie.jpg)

*Me at the meetup on November 14, 2026*
