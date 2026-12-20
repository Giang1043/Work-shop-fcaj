---
title: "Event 2"
date: 2026-10-02
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Chat with Dr. Werner (October 2, 2026)

On Friday morning, October 2, three days after AWS Cloud and AI Day Hanoi, Dr. Werner Vogels gave a talk at the AWS office in Ho Chi Minh City, on the 26th floor of Bitexco Tower. It started at 9 a.m., lasted about an hour and was entirely in English. A host asked questions and he answered with stories from his time at Amazon. I went as an attendee. AWS Heroes and Community Builders were in the room too.

### Speaker

- Dr. Werner Vogels, CTO of Amazon, who has worked there for 22 years

![Dr. Werner Vogels answering questions at the AWS office](/images/4-Event/event2-werner.jpg)

*Dr. Werner Vogels answering questions at the AWS office*

### What was discussed

#### 1. From research to Amazon

Before Amazon, Werner Vogels was a researcher at Cornell University. When Amazon invited him to speak, he thought it was just a bookshop that needed a web server and a database. Once there, he saw that they had built everything themselves, because commercial software could not handle that scale.

He talked about December 12, which was the busiest day of the year back then, because later orders might not arrive before Christmas. On that day the relational database cluster hit a bug that only appears under very high load. The system was down all day and Amazon lost millions of dollars. The vendor came in and said: you should have tested better.

His team then looked at what they used databases for. About 70% was only fetching data by key, like a shopping cart: with the customer ID you get that customer's cart. Another 20% stayed within a single table. Only 10% really needed relations between tables. So they wrote Dynamo, and DynamoDB came later. The person he asked about this was Swami, an intern at the time and now the vice president in charge of AI at AWS.

#### 2. Preparing for failure

He said the team spent one whole year only on measuring. A median response time of 1.5 seconds does not say much, because half of the customers wait longer than that. Amazon looks at the 99.9th percentile.

The next year they removed the single points of failure. They ran game days, where they cut the network to a data center as if it had disappeared. The first time, every team was warned in advance and said it was ready, and things still went wrong because many steps had to be done by hand. They had also forgotten something: when the old data center comes back, how do you merge the data from both sides?

This is close to the Route 53 failover test I did in [week 11](../../1-worklog/1.11-week11/). There I also measured both directions, the switch to the standby Region and the switch back.

#### 3. Paying only for what you use

As CTO, he hated having to deal with software vendors. To get a good price you had to sign for 5-10 years and pay millions up front, without knowing how much you would need in a few years. Once you had paid, they stopped caring.

With AWS he wanted to turn that around. Customers pay for what they use and can leave at any time, so AWS has to serve them well every day. He compared it to a restaurant: nobody would put a large sum of money on the table before being let in. He said he is even more proud of this pricing model than of the technology.

#### 4. The Renaissance Developer

The host asked about the five qualities of the Renaissance Developer from his [re:Invent 2025 keynote](https://siliconangle.com/2025/12/05/amazon-cto-werner-vogels-foresees-rise-renaissance-developer-final-keynote-aws-reinvent/): being curious, thinking in systems, communicating, owning what you build, and knowing more than one field.

On learning, he started with Pascal, COBOL and assembly, which few people use now. Languages and tools will keep changing, and if you do not want to learn for the rest of your life, this is the wrong job. On ownership, if AI writes code with a bug, it is the bug of the person using it. When a regulator asks, you cannot answer that the AI did it.

In his view the most underrated quality is communication. Customers often arrive with a ready-made solution, such as "we need to use AI", and the engineer's job is to find the real problem behind it. His example was the Amazon site. Ask the business and they want every part to work 99.99% of the time. Once they see what that costs, only search, browsing, the cart, checkout and reviews must always work. Recommendations can be a little lower, and it does not hurt the business if the bestseller list is down for two hours.

Knowing more than one field does not mean giving up your specialty. A database engineer still has to be good at databases. But one who knows how the data is used will design better tables and can tell a colleague which query is scanning a whole table.

#### 5. AI and prototypes

Amazon has a process that works backwards from the customer: write the press release, the FAQ and the user guide before any code. AI now makes prototypes very quick, so he thinks you can build one first to get the idea clear and then write those documents. He said Kiro started this way, as a tool that an internal team made for itself.

He also compared AI with a compiler. Nobody reads machine code, because a compiler takes in a programming language with clear rules. AI takes in everyday language, where swapping two words changes the result. It also does not know how to say "I don't know". So you still have to read the code AI writes. Reading all of it would make you as slow as before, so you choose by risk: skim a meeting summary, but have someone approve anything that goes to customers.

#### 6. Being proud of your work

At the end he said that an engineer's best work is often never seen. A customer clicks buy and gets a package, and nobody thinks about the forecasting behind it. That is why you need your own pride in what you do.

He also reminded us that technology is made for people. People are good at judgment, creativity and empathy, and AI should support those.

### What I took away

The story about the Amazon site also works for a student project. Before choosing how many Regions or copies to run, ask which parts must always work and what the extra uptime costs.

I also wrote down what he said about new engineers: you only become senior after doing the junior work and collecting the scars that come with it.

![Me at Chat with Dr. Werner on October 2, 2026](/images/4-Event/event2-selfie.jpg)

*Me at Chat with Dr. Werner on October 2, 2026*
