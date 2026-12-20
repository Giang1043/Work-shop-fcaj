---
title: "Event 1"
date: 2026-09-29
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# AWS Cloud and AI Day Hanoi 2026 (September 29, 2026)

The main event was at the JW Marriott Hotel in Hanoi. I joined remotely, at the live viewing in the AWS office in Ho Chi Minh City, on the 26th floor of Bitexco Tower. The program ran all day on a Tuesday, from 9 a.m. to 5 p.m.: a keynote in the morning, then sessions about using AI in software development.

This page covers the sessions I have photos or recordings of, so it is not the full program.

![The viewing room at the AWS office during the morning break](/images/4-Event/event1-room.jpg)

*The viewing room at the AWS office during the morning break*

### Speakers

Keynote, as listed on the [event page](https://aws.amazon.com/events/cloud-day-hanoi/):

- Dr. Werner Vogels, CTO of Amazon
- Eric Yeo, Country General Manager Malaysia, Vietnam, Indochina, AWS
- Dr. Jens Lottner, CEO of Techcombank
- Mai Le, Director of Product Management, Katalon

Sessions after the keynote:

- Tuan Vo, Senior Solutions Architect, G-AsiaPacific Vietnam
- Hải Bằng, Solutions Engineer, Datadog
- Lại Trung Hiếu, Senior Solutions Architect, AWS
- Speakers from TCBS and GoTyme

### Sessions

#### 1. Keynote: Techcombank and Katalon

Techcombank showed results from using Kiro, the AI coding tool from AWS. According to the slide, productivity went up about 30% in three months, with about 70% "agentic completion". Roles changed as well. Solution architects, developers and business analysts used to handle one stage each. Now one person follows a piece of work from start to finish.

The bank also ran a pilot of AI Frontline from May to July 2026. It is an assistant for sales staff that shows customer information, helps prepare meetings and suggests what to say.

![Techcombank's slide on its results with Kiro](/images/4-Event/event1-techcombank.jpg)

*Techcombank's slide on its results with Kiro*

Katalon makes software testing tools. It calls OpenAI models, Claude and Amazon Nova through a single gateway, Amazon Bedrock, and also uses AgentCore Runtime.

#### 2. Building software like never before with agentic AI

The speaker went over the last three years. In 2024 AI mostly suggested single lines of code. By 2025 an agent could take a whole task, such as adding an endpoint, writing unit tests or updating documents. A team needs a common process to work this way, and the one presented was AI-DLC (AI-Driven Development Lifecycle).

People and AI write the specification together first. It works like a contract for how the software must behave, and both the code and the tests follow it. Testing changes too, with property-based testing. If an input is a number from 0 to 5, you only declare that range, and the tool generates many random values to try.

#### 3. Adopt Agentic AI Without Losing Control

G-AsiaPacific talked about companies that have bought AI tools but do not know how their staff use them. When employees copy internal data into an AI tool, that data can leak. The IT team cannot see where the tokens go. Tuan Vo compared it to giving everyone a car and watching each person drive their own way.

The suggested order was to monitor first, then set limits, then standardize the process. The two tools shown were Amazon Quick for business teams and Kiro for engineers. Both report usage and let you look back at prompts. On process, Tuan Vo suggested spec-driven development for small solo projects and AI-DLC for larger teams.

![A three-phase plan: assess in 2-4 weeks, migrate in 1-3 months, then extend](/images/4-Event/event1-roadmap.jpg)

*A three-phase plan: assess in 2-4 weeks, migrate in 1-3 months, then extend*

#### 4. From Sprints to AI-Native Delivery: TCBS' Transformation of SDLC

TCBS is a securities company. According to a [press release from the same day](https://press.aboutamazon.com/aws/2026/9/tcbs-goes-all-in-with-kiro-amazon-web-services-agentic-coding-environment), more than 460 of its staff use Kiro, and the time from backlog to release has dropped by nearly 25%.

The slides followed the example of registering to buy IPO shares on TCInvest. The user story is split into small tasks. The task that calculates the expected amount states its goal, what it must not touch (payment and allocation), how to verify it, and when to stop. If the IPO price or the fee is unclear, the agent has to stop and may not change it on its own.

A team's knowledge is usually spread across Confluence, the repository and people's heads. TCBS collects it into a package that goes with the task, so the agent follows the team's way of working. Finished code goes through build, unit tests (80% coverage), automated tests, a quality check and a security scan. If a step fails, the result goes back to the agent, which fixes the code and runs it again. The human reviewer then only looks at business logic, design and risk.

![Code passes the automated checks before a person reviews it](/images/4-Event/event1-tcbs-gates.jpg)

*Code passes the automated checks before a person reviews it*

#### 5. Monitoring AI applications, by Datadog

Hải Bằng told a story about a chatbot called Bruce. It was built in a weekend, the boss liked it, and it went straight to production. The numbers looked good: half of the requests took less than a second, there were no errors, and the CPU was fine. Users were still annoyed, and what they typed most often was a request to talk to a real person.

The four usual signals (latency, errors, traffic, saturation) are still needed, but they only tell you that the system is running. An AI application needs three more measurements: cost, safety and answer quality.

Cost can grow without anyone noticing. Going from a 4k to a 32k token context makes it about 8 times higher. Switching to a stronger model or forgetting to cache repeated questions raises it too, and the advice was to add a cache first because it saves money fastest. On safety there are prompt injection, jailbreaks and leaks of personal data. On quality, a wrong answer can still come back with status 200, so another LLM is used to grade the answers.

![Security risks of GenAI applications](/images/4-Event/event1-genai-threats.jpg)

*Security risks of GenAI applications*

#### 6. Tackling Anti-patterns with AI-Driven Development Lifecycle (AI-DLC)

This session was about habits that make work with AI go wrong.

The first is giving it one huge task and waiting. It is better to split the work down to functions, files and flows, so that each task is sure to succeed. With an old system that already has a lot of code, do not feed in the whole codebase at once. Build a description of the system first, then make changes.

Vibe coding was not rejected completely. It is quick for simple tasks with enough context, but with complex ones you can end up with something broken and no idea where to start fixing. The speaker said you should understand AI-written code well enough to call it your own.

#### 7. Supercharging AI Coding with MCP Servers and Your Knowledge Servers

Lại Trung Hiếu compared AI to a driver you have just called. When the road looks strange, you start to worry. AI that writes code is the same: it does not know your company's rules and systems.

MCP is a common standard that lets AI call tools and fetch data. AWS has its own MCP server, and [Agent Toolkit for AWS](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/what-is-agent-toolkit.html) adds plugins, skills and rules files. It also deals with permissions. IAM has condition keys that separate calls made by an agent from calls made by a person, so you can forbid only the agent from deleting a database. API calls are recorded in CloudTrail.

![The four parts of Agent Toolkit for AWS](/images/4-Event/event1-agent-toolkit.jpg)

*The four parts of Agent Toolkit for AWS*

In the demo, Kiro was asked how to build a chatbot that answers from documents. It gave three options with estimated costs: a prototype, a medium size and a production version.

The last part was about building an MCP server for internal documents. The files sit on S3, go into Bedrock Knowledge Bases and are then connected to Kiro. The longer a session runs, the more the AI forgets, so important information stays outside and is fetched when needed. The speaker's advice was to put the effort into good MCP servers and not to chase the number of agents.

#### 8. From Symptom to Source: AI-Driven Root Cause Analysis in Minutes

GoTyme is a digital bank with more than 22 million customers in South Africa, the Philippines, Indonesia and Hong Kong. One login goes through a CDN, an API gateway, a shared network, several microservices and some third-party systems. When something fails, the cause can be in any layer, and no single person owns all of them.

![GoTyme's infrastructure, read from left to right along the path of a request](/images/4-Event/event1-gotyme.jpg)

*GoTyme's infrastructure, read from left to right along the path of a request*

They connected AWS DevOps Agent to Datadog, logs, traces and the network map. When an alert fires, the agent checks several sources at once, then gives a cause with evidence and a way to fix it. According to [Amazon's press release](https://press.aboutamazon.com/aws/2026/9/gotyme-cuts-customer-disruption-time-by-reducing-incident-diagnosis-3-5-times-faster-with-ai-powered-operations-solution-built-on-amazon-web-services), the median time to find the cause fell from 34.5 minutes to 10 minutes, tested on sample incidents from six months. Engineers still have to review and approve before anything is changed.

### What I took away

The companies that day do different work, but each keeps one step for a person. At TCBS it is the reviewer at the end of the pipeline, at GoTyme it is the engineer who approves the fix. The MCP session went further and blocked it in IAM, so the agent cannot delete anything even if it tries.

The second thing they share is context. TCBS packs documents with each task, GoTyme gives the agent its network map, and Lại Trung Hiếu's session puts documents in a knowledge base. I came across AgentCore again at both meetups, in [October](../4.3-event3/) and [November](../4.4-event4/).

![Me at the live viewing of AWS Cloud and AI Day Hanoi on September 29, 2026](/images/4-Event/event1-selfie.jpg)

*Me at the live viewing of AWS Cloud and AI Day Hanoi on September 29, 2026*
