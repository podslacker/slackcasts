# AWS re:Invent 2026 - CEO Keynote with Matt Garman

**Source:** https://www.youtube.com/watch?v=Q4zmoZfJdEs  
**Video ID:** `Q4zmoZfJdEs`

---

## Overview

AWS CEO Matt Garman used his re:Invent 2026 keynote to argue that agents are becoming the heaviest users of cloud infrastructure, analytics and inference—and that enterprises won’t give them consequential work without better control over spending and behavior. DoorDash CEO Tony Xu, DuckDB co-creator Hannes Mühleisen, Amazon’s Peter DeSantis, Allianz COO Barbara Karuth-Zelle and OpenAI CEO Sam Altman showed what that means for delivery operations, data access, model selection, compliance and security. The most consequential announcement was AWS Greenlight: if its enforcement covers every path an agent can take, teams can put business rules outside the model rather than relying on prompts or asking people to approve every step. That’s worth testing alongside the Bedrock Gateway budget controls, but the keynote gave much more detail about how these services are meant to work than about their rollout, pricing or production results.

## Highlights

### Why AWS is redesigning for agents

- **The production blockers.** Garman said customers are willing to build their own agents, but data privacy, cybersecurity and unpredictable inference spend can stop deployments. His argument was that trust determines whether agents get mission-critical work or stay limited to small tasks. [06:18]
- **Agents as infrastructure users.** Garman contrasted an EC2 launch time of 30 seconds, which a person might accept, with agents wanting compute in milliseconds. AWS sees three times as many agent instances burst above 100 Gbps as in its general-purpose fleet, he said. [10:20]
- **Capacity planning.** Rather than waiting to assemble complete servers, AWS pre-ships other components, validates and wires racks, then sends chips directly to data centers. Garman said AWS was installing one AI chip every 14 seconds and delivering tens of thousands of servers in a typical week. [12:52]

### Nitro isolation and EC2 CPU capacity

- **AWS Nitro System.** Nitro offloads infrastructure work from the hardware running customer workloads. Garman said it has been standard on every EC2 instance AWS has launched since 2018 and can mitigate some hypervisor and CPU side-channel issues with little or no customer action. [14:25]
- **Zero operator access.** Garman described isolation from AWS operators as a property of Nitro’s design, not just a policy. He said AWS can attest that operators and other customers cannot access customer data on a server. [15:26]
- **Nitro Sandboxes.** Garman described the recent launch as extending hardware isolation to pods, tasks and EC2 workloads, including customers’ own agent sandboxes. He framed it as a way to get isolation without giving up EC2-native performance. [16:30]
- **Nitro V7.** AWS said it was rolling out its seventh-generation Nitro card, with up to 1.6 Tbps of bandwidth, four times V6. It also claimed 50% higher packet-per-second performance and 10 times the message-passing rate. [17:02]
- **NATO’s protected cloud.** NATO speakers described binding labels to data so the alliance’s 32 nations can understand where shared data goes and how it is used. Its Protected Business Network is a public-cloud environment for restricted workloads. [18:05]
- **Graviton economics.** Garman said more than 180,000 customers use Graviton, including over 98% of the top 1,000 EC2 customers, and estimated $4.9 billion in savings over 12 months versus running the same workloads on other instances. He cited Supabase, where one engineer moved Postgres and API server workloads in under a week and AWS reported 28% better performance at 10% lower cost per instance. [21:10]
- **Ninth-generation EC2 C instances.** AWS said it was launching these with Graviton5 and Nitro V7, delivering up to 600 Gbps of networking. Garman singled out bandwidth-heavy AI workloads as a fit. [22:47]
- **EC2 I9g.** The new ninth-generation storage instance uses third-generation Nitro SSDs. Garman named databases, ETL and AI training as target workloads and claimed the best real-time storage price-performance among major cloud providers, without giving the test setup. [23:17]
- **Ninth-generation memory-intensive EC2 instances.** AWS said it was releasing instances with up to 3 TB of memory for workloads such as key-value stores and in-memory databases. The highest-end Z version came from AWS’s own chip-design needs and was co-designed with electronic design automation software partners. [23:17]
- **Graviton for Meta’s Muse.** Garman said the agent launched a few months earlier and uses tens of millions of Graviton cores for workflow tasks. His point was that tool use, data processing and code execution create CPU demand separate from model inference. [24:18]

### NVIDIA GPUs and Trainium

- **NVIDIA fleet expansion.** Garman said AWS planned to deploy two million additional NVIDIA GPUs over the next two years. He named Nitro isolation and Elastic Fabric Adapter (EFA) networking as reasons customers choose to run inference on AWS. [26:57]
- **P7 Vera Rubin EC2 Ultra Servers.** Available today, AWS said. Garman claimed 2.5 times the inference performance and nearly twice the training performance of GB300 Ultra Servers. The P7 Ultra Servers use EFA from Nitro V7. [27:28]
- **P7 Rubin EC2 instances.** AWS announced these separately from the Ultra Servers and said they were also available today. The keynote did not provide a separate performance comparison for the instances. [27:59]
- **Trainium3 in production.** On SemiAnalysis’s InferenceX benchmark, AWS reported more than twice the tokens per dollar of GB300 when running GLM-5.3 at matched performance and interactivity. Garman said Trainium powers most Bedrock usage and that 80% of Fortune 100 companies use Trainium-powered models through Bedrock. [29:02]
- **Trainium4.** AWS revised its chip-level expectations upward: versus Trainium3, it now projects 10 times the FP4 compute, five times the memory bandwidth, twice the memory capacity and twice the power efficiency. AWS expects Trainium4 Ultra Servers to start landing in production in the second half of 2027. [30:34]

### DoorDash: physical AI beyond the demo

- **DoorDash Air and DoorDash Dot.** Tony Xu contrasted the drone program with Dot, a delivery robot designed for roads, sidewalks and bike lanes. For both, the first and last ten feet matter: orders don’t load themselves, and the system has to integrate with merchants and deliver to the exact customer location. [34:51]
- **WeDash.** Corporate employees perform deliveries every quarter under a program that Xu said started as a daily practice. His advice was to do the physical job before writing the software so the team understands where autonomy must fit. [35:52]
- **Autonomous Delivery Platform.** DoorDash’s decision engine routes orders among Dot, Air, partner vehicles and human Dashers through the integrations merchants already use. Xu’s pitch to vehicle developers was that DoorDash can provide demand and help solve operations, not just supply an order feed. [36:55]
- **Regression testing.** Xu said DoorDash runs 5.5 million scenarios in simulation against observed vehicle data. He reported that regression detection fell from two weeks to two and a half days, allowing weekly software releases to its autonomous vehicles. [38:30]
- **Scaling constraints.** Xu listed battery outages, road construction, payment failures, porch steps, high-rises and extreme weather as real problems DoorDash still has to handle. His distinction was that a bad physical outcome can cost a sale or customer trust, not just produce a bad answer. [39:01]

### DuckDB and the analytics engine shift

- **Query patterns.** Garman said agents fire dozens of parallel requests and follow up immediately, unlike people who pause to read dashboards. He pointed to DuckDB overtaking Spark in monthly PyPI downloads as evidence of a shift; the measure shown was downloads, not a direct count of agent queries. [41:14]
- **DuckDB’s single-node case.** Mühleisen said DuckDB receives over 100 million downloads per month. He also said that at least 95% of real-world queries in the data he cited read less than 300 GB and that the median reads 100 MB. [48:05]
- **DuckDB 2.0 Agent Mode.** Mühleisen said the last DuckDB release detects usage by agents such as Claude Code, changes the output format to use fewer tokens, and reports progress and estimated cost so an agent can cancel a large scan early. [49:42]
- **DuckDB Scales.** Mühleisen announced distributed query execution using the same engine and SQL: it splits a query across regular DuckDB workers and combines the results. He said it is open source and ships as part of DuckDB, not as an AWS-only fork. [52:18]
- **DuckDB as a common AWS analytics engine.** Garman said AWS would integrate DuckDB and its SQL dialect across its analytics portfolio over the next year, so agents would have fewer interfaces and dialects to work with. [54:55]
- **Amazon Athena powered by DuckDB.** AWS announced a managed Athena engine using DuckDB. In its TPC-DS tests, AWS reported up to twice the previous speed and up to 50% lower cost for large queries, such as those of 100 GB or more. Garman also said DuckDB Scales lets Athena process tens of terabytes in seconds; he gave no release tier or region on stage. [55:26]
- **DuckDB on Amazon EMR.** AWS said native support would come to EMR over the next year for customers running larger data-processing clusters. [56:27]
- **DuckDB in Amazon Redshift.** AWS said it would bring DuckDB directly into its warehouse over the next year, without specifying a release date or which functions would ship first. [56:58]
- **Graviton on AWS Glue.** AWS announced Graviton workers and claimed up to 30% faster performance and 30% lower cost versus x86 workers. Garman did not specify the eligible worker types or a release tier. [56:58]
- **Amazon Redshift Serverless provisioning.** AWS announced provisioning that it said lets users run SQL within seconds, with no networking or compute to set up. It did not give a regional rollout or a latency distribution. [57:29]

### AWS Context and governed business definitions

- **AWS Context.** Now generally available, Context maps business terms to governed metrics, source tables, valid joins and previously trusted queries. Garman said teams can feed corrections back into the shared graph and that creating and storing a graph across AWS analytics services and S3 Tables is free. [61:05]
- **Snowflake support.** AWS said it was launching native inclusion of Snowflake data in Context graphs after preview customers asked for third-party catalog support. [63:08]
- **Databricks support.** AWS also said it was launching native inclusion of Databricks data in Context graphs. It did not specify catalog, region or connector limitations for either integration. [63:08]
- **Additional Context data sources.** Garman said AWS would add sources throughout 2027, without naming the next ones. [63:08]
- **Amazon’s internal Context experiment.** Garman said Amazon had run its internal version for more than a year, mapping over 9 million nodes and over a million dashboards and datasets. In an internal search experiment, agents using the graph gave an accurate answer 40% more often than agents without it, he said. [63:41]
- **BBVA’s preview test.** For an agent assessing loan applicants’ default risk, Garman said BBVA reported 54% correct with raw data and 89% after adding business definitions and specialist knowledge. It tested as high as 97% after specialists’ corrections were fed back into the graph. These were preview test results, not a reported production loan outcome. [64:13]
- **Code repositories in Context.** Coming early next year, according to Garman. The plan is to let software-development agents reason about repositories, applications and their dependencies using the same context service. [65:50]

### Bedrock inference and Amazon’s Ergo model

- **Bedrock usage and privacy.** Garman said Bedrock has over 300,000 customers and that Fortune 500 usage was up nearly sevenfold from a year earlier. He said customer data stays in the customer’s VPC, model providers do not see it, and AWS operators cannot access it by default. [67:52]
- **Bedrock model selection.** Garman described Anthropic and OpenAI frontier models alongside open-weight options including Kimi, Mistral, GLM and NVIDIA Nemotron. He said customers moving OpenAI workloads to Bedrock had reported better stability, privacy and performance, without quantifying those changes. [69:53]
- **Ergo on Amazon Bedrock.** Peter DeSantis announced Amazon’s agentic reasoning model and said the Trainium3 version runs at 400 tokens per second, priced at $1 per million input tokens and $3 per million output tokens. He described that as its price, not a promotion. [71:25]
- **Ergo on Amazon’s private evaluations.** DeSantis said Amazon withholds test cases from training and uses work from businesses including retail and chip design. He said Ergo beat the open-weight models Amazon tested but trailed the latest closed-weight models on capability. On those private tasks, he reported 50% faster completion and 10% lower cost than Kimi K3.1 Pro, and 3.5 times faster completion at one-tenth the cost of Opus 5.5. [73:04]
- **Trainium3 SR.** DeSantis announced specialized SRAM-based hardware that works with Trainium3 to offload decoding. He distinguished compute-heavy prefill from memory-bandwidth-bound token generation and said the two chips share EFA and one software development kit. There was no separate release status for the hardware; AWS said it would add capacity in the new year. [80:15]
- **Ergo Turbo.** Available today as a limited preview, this is the same model in a Bedrock mode that uses Trainium3 and Trainium3 SR. DeSantis claimed 2,200 tokens per second, more than five times standard Ergo’s reported speed. [81:17]
- **Other models on Trainium3 SR.** Amazon plans to optimize both its own and partner models for the new hardware. DeSantis gave no model list or dates. [81:49]
- **Ergo open weights.** DeSantis said the weights could be downloaded immediately from Hugging Face for self-hosting or customization. The keynote did not state the license terms. [82:53]
- **Ergo self-hosting containers.** DeSantis said vLLM and SGLang containers were available today to run Ergo on customers’ own hardware. [83:26]
- **Ergo on Amazon SageMaker.** DeSantis said Ergo was available on SageMaker for customers who want to customize or host it on AWS. [83:26]

### Bedrock Gateway and inference budgets

- **Bedrock Gateway.** AWS said it was launching the gateway directly in Bedrock, without a separate deployment to maintain. It can tie traffic to IAM, Okta or Microsoft Entra identities, attribute spend to applications and, where applications pass through sign-in information, track individual end users. It allows model access by team and dollar budgets by user, group or app, enforced before requests reach the model. Garman said Bedrock spend would be visible within minutes by model, provider and IAM principal, with options to alert or stop spend across accounts. [86:31]
- **Gateway coverage beyond Bedrock.** Garman said the gateway also supports non-Bedrock models, including those hosted on AWS or in other clouds, and said customers would be able to manage all inference in one place next year. He did not say which controls will apply identically to external endpoints or what will ship first. [87:34]
- **Customer montage.** One speaker reported a persistent agent VM booting in under 50 milliseconds; another reported inference within 20 milliseconds and a reduction in forecasting error of more than 30%. The transcript does not reliably identify every speaker or give a workload, evaluation period or comparator for those figures. [89:04]

### AgentCore and “trust in depth”

- **Amazon Bedrock AgentCore.** Garman described the existing runtime, memory, tool gateway and policies as building blocks for production agents. He said tens of thousands of customers use AgentCore and that they deployed twice as many agents in the most recent three months as in the prior nine months combined. [91:10]
- **Four layers of trust.** Garman illustrated compounding error with a 0.1% error rate over 1,000 steps, giving about 35% success under a simple independent-step model. His answer was to **scope** access, **know** which agent acted and who authorized it, **bound** behavior outside the model, and **observe** what happened. [92:44]
- **AWS IAM for agents.** AWS said it was launching cryptographically verifiable agent identities generated at runtime on top of existing IAM roles and policies. Garman said the service issues industry-standard credentials so the identity can also be used outside AWS. [95:50]
- **AWS CloudTrail and Agent Identity.** Garman said CloudTrail now works with Agent Identity so an audit record can distinguish agent actions and show who authorized them and what was authorized. He gave no separate rollout status. [96:53]
- **AWS Greenlight.** AWS announced an automated-reasoning service that proposes rules from procedures, policies and agent traces, then checks for conflicts and possible violations. It deploys rules to an enforcement engine outside the agent harness, attached to a gateway or sandbox. Garman used a Delta rebooking example: keep a family of four on the same flight, meet seating constraints and transfer paid bags. He did not state a release tier. [104:10]
- **Strands Box integration.** Garman said the open-source sandbox had been released a couple of weeks earlier. Greenlight rules can be applied to its separate enforcement engine rather than being kept inside the agent harness. [105:45]
- **ServiceNow integration.** Garman said ServiceNow was bringing Greenlight to more than 500 enterprises through its Superintelligence Control Tower governance platform. He cited Entergy’s outage interactions as a use case, not a measured result. [107:17]
- **Accenture rule packs.** Garman said Accenture was developing services to translate client regulations, policies and procedures into Greenlight rule packs. No release date or pack list was given. [108:20]
- **Project C2.** Garman referred back to the previous evening’s developer keynote, where AWS discussed using automated reasoning to validate properties of customers’ codebases. He did not give a new date or status here. [109:21]
- **Amazon CloudWatch agent monitoring.** Garman described existing monitoring of reasoning traces, tool calls and model interactions, with latency, errors, token use and quality scores visible alongside infrastructure across AWS, on-premises and other clouds. [109:52]
- **AWS Assurance.** AWS announced a service that collects and versions evidence about agent configuration and access, mapping it to more than 15 compliance frameworks as well as customer-defined requirements. Garman’s example was proving that rules still apply after a model, prompt or tool changes. He gave no release tier. [111:27]

### AWS Quick and Allianz’s rollout

- **AWS Marketplace.** Garman said the marketplace had more than 6,000 agents and tools. He framed buying them as an option alongside building agents for business-specific work. [112:32]
- **AWS Quick.** Garman described Quick as a work application that uses context from files, chats, calendars and projects. He named campaign automation, billing and research as uses, but did not provide an evaluation for the general claim that some work had gone from hours or days to minutes. [113:32]
- **Native documents in Quick.** Garman said the feature had been announced the previous day and that creating and collaborating on documents was now included natively. [115:06]
- **Native spreadsheets in Quick.** The previous day’s announcement also included creating and collaborating on spreadsheets without leaving Quick. [115:06]
- **Native slides in Quick.** Slide creation and collaboration were likewise described as now included natively. [115:06]
- **Six months of Quick for re:Invent attendees.** Garman said everyone attending could claim six months free by scanning the QR code. The keynote did not give the redemption deadline or what happens after six months. [115:37]
- **Allianz migration and training.** Karuth-Zelle said 80% of Allianz runs in the cloud and its core insurance platforms run on AWS. She said the AI Run training program had reached more than 150,000 colleagues. [119:22]
- **Allianz’s production Quick deployment.** Karuth-Zelle said Allianz launched globally in under four months and that 100,000 colleagues now use Quick. One example: a colleague in Portugal built a research agent that took minutes rather than a morning; a colleague in Brazil was using it by Friday. [121:29]
- **Allianz’s controls.** Karuth-Zelle described a single entry point backed by Bedrock, with Allianz’s own encryption keys, an approval step and an audit trail. Her bar for letting an agent act was being able to state exactly what it can do and prove that to an auditor. [123:02]

### AWS Continuum and the change in security response times

- **Vulnerability volume and speed.** Garman said the industry recorded 18,000 new vulnerabilities across all of 2020 and now sees about that many per month. He cited one recent disclosure for which Amazon’s MadPot system observed an exploit attempt within 90 seconds. He did not identify the disclosure or give a distribution for response times. [126:14]
- **AWS Continuum.** Garman described a security service that combines Anthropic and OpenAI models, including some that are not generally available, with customer context and Amazon’s threat signals. He said AWS’s detection network processes more than 200 billion requests a minute and claimed Continuum ranked first for finding accuracy on an unnamed benchmark. [127:49]
- **Continuum code vulnerability discovery.** Garman said AWS brought this to Continuum earlier in the year to find weaknesses in customer code and hand developers a mergeable remediation pull request. No customer fix rate was given. [130:59]
- **Continuum for Software Supply Chain.** Announced in preview, it checks images and libraries before they reach developers or agents and can block packages flagged as malicious. Garman cited AWS’s contribution to finding 82% of all malicious packages in the Open Source Security Foundation dataset. [133:02]
- **Continuum for Agents.** Announced in preview, it inventories running agents across AWS, Azure and Google Cloud, listing model, framework, tools, identity and evidence used for classification. AWS-hosted agents get additional integration with the agent registry, Greenlight, prompt protection and AWS governance tools. [134:34]
- **Continuum for Threats.** Announced in preview, it monitors live applications and, according to AWS, recommends containment actions in minutes using information such as IAM policies, infrastructure configuration and business context. Garman also described autonomous response, but did not distinguish actions it can take on its own from those it only recommends. [136:08]
- **Continuum for Pen Testing.** AWS said it was releasing a continuous assessment service that flags newly exposed issues and surfaces fixes to developers. It did not specify a preview or general-availability tier, pricing or scope limits. [136:40]

### OpenAI on Bedrock and the close

- **JPMorgan Chase.** Altman said the bank’s security team uses OpenAI cyber models on Bedrock to find weaknesses in its software. No deployment size, number of fixes or time savings was given. [138:11]
- **OpenAI as an AWS customer.** Altman confirmed that some workloads on Graviton ran faster than OpenAI’s engineers expected. He separately said some agent-training runs were about 10 times faster, without naming the prior environment or workload. [139:12]
- **Continuum and OpenAI Daybreak.** Garman described work to connect OpenAI’s Daybreak models with Continuum. Altman’s point was that two findings can have the same nominal severity while differing in priority because only one affects an exposed application. [140:42]
- **GPT-6 Cyber on Bedrock.** Altman said it was available starting today for eligible customers. Eligibility rules and regions were not specified. [141:45]
- **GPT-6.2 Cyber on Bedrock.** Altman said OpenAI planned to release it “soon,” with same-day availability on Bedrock. He described same-day releases across OpenAI and Bedrock as a goal for all future cyber models, not a dated schedule. [142:16]
- **Cyber-model AWS credits.** Altman said OpenAI would offer up to $25 million in AWS credits for eligible AWS customers using the cyber models in Bedrock. He did not give a per-customer amount. [142:16]
- **Joint forward-deployed engineering.** Garman and Altman described a new offering in which engineers from OpenAI and AWS work with the customer’s team and deploy to the customer’s AWS account. Altman cited promising early results without giving a customer, scope or metric. [142:48]
- **Altman’s 2027 outlook.** Altman expects the next class of models to accelerate scientific and engineering work that previously took teams years. His examples of startups doing years’ worth of work in a weekend or afternoon were impressions, not measured outcomes or dated product promises. [143:54]
- **Garman’s close.** Garman returned to the builder focus of the opening, encouraged attendees to try the tools in sessions and workshops, and brought the AWS Heroes on stage. [146:56]

## Speakers, Guests and Customers

- **Matt Garman, CEO, AWS.** Made the case for designing AWS around agent traffic and presented the infrastructure, data, governance and security announcements. He used an AWS observation that agent instances burst above 100 Gbps at three times the rate of the general-purpose fleet. [02:40]
- **NATO, customer segment.** Speakers described operational use of a Protected Business Network for restricted workloads and a system of bound data labels for sharing across 32 nations. No migration timeframe or measured operating improvement was given. [18:05]
- **Supabase, Graviton customer.** Garman said one engineer moved Postgres and API servers in under a week, with 28% better performance and 10% lower per-instance cost after the move. [22:14]
- **Meta, Graviton customer.** Garman said Muse had launched a few months earlier and uses tens of millions of Graviton cores for workflows behind the agent. [24:49]
- **NEURA Robotics, AWS customer.** Garman cited the humanoid robot maker’s use of AWS for compute-heavy simulation and training alongside data and business workloads. He did not give a fleet or training result. [25:54]
- **Prime Video, Amazon.** Garman cited a deployed viewing feature that combines arena camera arrays with diffusion models running on Trainium to produce 360-degree views of NBA moments. [30:04]
- **Tony Xu, co-founder and CEO, DoorDash.** Reported that 5.5 million simulated scenarios reduced regression detection from two weeks to two and a half days and enabled weekly autonomous-vehicle software releases. He differentiated that engineering result from the still-difficult task of scaling physical delivery. [31:40]
- **Hannes Mühleisen, co-creator of DuckDB and founder of DuckDB Labs.** Reported more than 100 million monthly downloads and introduced DuckDB Scales. He said the team had joined AWS a few months earlier but would keep leading the open-source project from Amsterdam. [46:31]
- **Amazon, internal Context user.** Garman said an internal graph in use for more than a year powered millions of queries a day. In a separate internal experiment, agents gave accurate answers 40% more often with the graph. [63:41]
- **BBVA, AWS Context preview customer.** Garman reported 54% correct with raw data, 89% with Context and specialist knowledge, and tests up to 97% after specialists’ feedback. The keynote did not claim automated loan decisions in production. [64:13]
- **Peter DeSantis, Amazon.** Presented Ergo and Trainium3 SR, comparing models on Amazon’s private work evaluations. He acknowledged that Ergo’s capability trailed the latest closed-weight models even as he argued it took less time and money on the tasks Amazon tested. [70:53]
- **Delta Air Lines, Greenlight customer.** Garman said Delta is actively working on applying Greenlight to rebooking policies such as keeping families on the same replacement flight. The family example was illustrative, not a reported production result. [106:15]
- **ServiceNow, Greenlight integration partner.** AWS said it was bringing Greenlight into Superintelligence Control Tower for more than 500 enterprises, without saying how many had deployed it. [107:17]
- **Entergy, ServiceNow customer.** Garman cited a planned use of policy controls for agents interacting with customers during outages. Entergy serves more than three million electricity customers; there was no reported outage deployment result. [107:50]
- **Accenture, Greenlight partner.** Garman said its teams were developing rule packs from clients’ regulations, policies and procedures. No pack or client result was presented. [108:20]
- **Barbara Karuth-Zelle, COO, Allianz.** Reported a global Quick launch in under four months, 100,000 colleagues using it and over 150,000 reached by AI Run training. She described encryption keys, approvals and audit trails as requirements for the rollout, not optional follow-up work. [116:07]
- **Infor, Luminate Data (name unclear in transcript), and IBM, cited Continuum customers.** Garman named these organizations as users but did not break out individual deployments, validation rates or time to remediation. [130:27]
- **Sam Altman, CEO, OpenAI.** Discussed OpenAI as both a Bedrock model provider and AWS customer, reported about 10 times faster agent training in some cases without a specified baseline, and announced eligible Bedrock access to GPT-6 Cyber and a credit program. [137:41]
- **JPMorgan Chase, Bedrock customer.** Altman said the bank’s security team uses OpenAI cyber models on Bedrock to identify software weaknesses; he did not give a quantified outcome. [138:11]

## Announcements

| Area / Product | Announcement | What it is | Status as stated | Why it matters and what to check |
| --- | --- | --- | --- | --- |
| EC2 isolation | Nitro Sandboxes [16:30] | Extends hardware isolation to pod, task and EC2 workloads. | Recently launched | Check supported runtimes, overhead and attestations; pricing and regions not mentioned. [16:30] |
| EC2 networking | Nitro V7 [17:02] | Up to 1.6 Tbps, four times V6; AWS also claims 50% higher packet rates and 10 times the message-passing rate. | Rolling out | Check which instance sizes expose these limits and in which regions; pricing not mentioned. [17:02] |
| EC2 compute | Ninth-generation C instances [22:47] | Graviton5 and Nitro V7, with up to 600 Gbps of networking. | Launching today | Check sizes, Arm compatibility and sustained versus peak throughput; prices and regions not mentioned. [22:47] |
| EC2 storage | I9g [23:17] | Ninth-generation storage instances using third-generation Nitro SSDs. | Announcing; release tier not stated | Ask for IOPS and tail latency on your storage mix; pricing and regions not mentioned. [23:17] |
| EC2 memory | Ninth-generation memory-intensive instances [23:17] | Up to 3 TB of memory; the Z version targets demanding work such as chip design. | Releasing; release tier not stated | Confirm exact SKUs, software certification and capacity; pricing and regions not mentioned. [23:17] |
| GPU capacity | NVIDIA fleet expansion [26:57] | AWS plans to add two million NVIDIA GPUs over two years. | Planned over the next two years | A fleet-wide figure is not a capacity reservation; ask about GPU mix and regional allocations. Pricing not mentioned. [26:57] |
| EC2 GPU | P7 Vera Rubin EC2 Ultra Servers [27:28] | AWS claims 2.5 times the inference and nearly twice the training performance of GB300 Ultra Servers. | Available today | Ask for workload settings and allocation terms; regions and pricing not mentioned. [27:28] |
| EC2 GPU | P7 Rubin EC2 instances [27:59] | Rubin instances launched alongside the Ultra Servers. | Available today | Don’t assume the Ultra Server comparison applies to individual instances. Prices and regions not mentioned. [27:59] |
| AWS accelerators | Trainium4 performance and production update [30:34] | AWS projects 10 times the FP4 compute, five times the bandwidth, twice the memory and twice the power efficiency versus Trainium3. | Ultra Servers expected to start landing in production in the second half of 2027 | Ask when customers get capacity; production arrival is not the same as regional availability. Pricing not mentioned. [30:34] |
| DuckDB | DuckDB Scales [52:18] | Distributes a query over regular DuckDB workers using the same SQL engine. | Open source; ships as part of DuckDB | Verify worker management, failure handling and supported queries; no version number or hosted pricing given. [52:18] |
| AWS analytics | Common DuckDB engine and SQL dialect [54:55] | AWS plans to integrate both across its analytics portfolio. | Over the next year | Check SQL compatibility between particular services rather than assuming full portability; rollout and pricing not specified. [54:55] |
| Amazon Athena | DuckDB-powered Athena [55:26] | AWS reports up to twice the prior speed and up to 50% lower cost for large queries in TPC-DS tests. | Announced today; release tier not stated | Run your own query mix; the cost comparison isn’t a published rate. Regions and prices not mentioned. [55:26] |
| Amazon EMR | Native DuckDB support [56:27] | AWS plans to add the engine to EMR clusters. | Over the next year | Ask about cluster modes, catalog support and job compatibility; no exact date, price or regions given. [56:27] |
| Amazon Redshift | DuckDB integration [56:58] | AWS plans to bring the engine directly into Redshift. | Over the next year | Ask how it will coexist with existing Redshift SQL and workload management; pricing and regions not mentioned. [56:58] |
| AWS Glue | Graviton workers [56:58] | AWS claims up to 30% faster performance and 30% lower cost than x86 workers. | Announced; release tier not stated | Ask which worker types, jobs and libraries qualify; prices and regions not mentioned. [56:58] |
| Redshift Serverless | Provisioning in seconds [57:29] | AWS says users can run SQL within seconds without configuring networking or compute. | Announced; release tier not stated | Test cold-start latency with your identity and data configuration; prices and regions not mentioned. [57:29] |
| AWS Context | General availability [62:07] | Shared graph of business definitions, valid joins and corrections. Creation and storage across AWS analytics services and S3 Tables are free. | Generally available | Ask what retrieval, indexing or underlying query charges remain and where it is offered. Regions not mentioned. [62:07] |
| AWS Context | Snowflake support [63:08] | Brings Snowflake data into a Context graph. | Launching today | Confirm which catalog objects and permissions sync, and whether third-party charges apply; regions not mentioned. [63:08] |
| AWS Context | Databricks support [63:08] | Brings Databricks data into a Context graph. | Launching today | Confirm catalog coverage, freshness and permission handling; pricing and regions not mentioned. [63:08] |
| AWS Context | Additional source support [63:08] | AWS plans to bring in more data sources. | Throughout 2027 | Don’t plan a migration around an unnamed connector; sources, pricing and regions not specified. [63:08] |
| AWS Context | Code repository support [65:50] | Lets development agents use application and dependency context. | Coming early next year | Ask which repository hosts and languages are included and how branch permissions work; pricing and regions not mentioned. [65:50] |
| Amazon Bedrock | Ergo [71:25] | Reasoning model at a claimed 400 tokens per second on Trainium3, $1 per million input and $3 per million output tokens. | Announced; Bedrock release tier not stated | Compare accepted-task cost, not just token price. Regions and quotas not given. [71:25] |
| AWS accelerators | Trainium3 SR [80:15] | Uses specialized SRAM hardware with Trainium3 to accelerate decode. | Built; capacity to scale in the new year; no standalone release tier stated | Check whether you can acquire it directly or only through model modes; pricing and regions not mentioned. [80:15] |
| Amazon Bedrock | Ergo Turbo [81:17] | Same model as Ergo, at a claimed 2,200 tokens per second using Trainium3 SR. | Available today as a limited preview | Clarify enrollment, quotas, Turbo price and end-to-end latency; regions not mentioned. [81:17] |
| Trainium3 SR | Additional model support [81:49] | AWS plans to optimize first-party and partner models for the hardware. | Planned | Wait for a named model list and workload numbers; dates, pricing and regions not given. [81:49] |
| Ergo | Open weights on Hugging Face [82:53] | Downloadable weights for hosting or customization. | Starting immediately | Read the license and check memory needs before standardizing on it; serving costs not given. [82:53] |
| Ergo | vLLM and SGLang containers [83:26] | Containers for running Ergo on customers’ own hardware. | Available today | Verify accelerator, precision and runtime support; operating costs not given. [83:26] |
| Amazon SageMaker | Ergo hosting and customization [83:26] | AWS-hosted option for serving and customizing the model. | Available | Check supported instance families, regional coverage and hosting charges; none were specified. [83:26] |
| Amazon Bedrock | Bedrock Gateway [86:31] | Identity attribution, model access controls and dollar budgets enforced before requests reach the model. | Launching today; release tier not stated | Test budget enforcement across concurrent requests and accounts; gateway pricing and regions not mentioned. [86:31] |
| Amazon Bedrock | Gateway coverage for external inference [87:34] | Covers self-hosted and other-cloud models as well as Bedrock. | Support described; managing all inference from one place “next year” | Confirm visibility and enforcement per provider, and where requests are routed; pricing and regions not given. [87:34] |
| AWS IAM | IAM for agents [95:50] | Dynamic, verifiable agent identities augment existing roles and policies. | Launching today; release tier not stated | Check credential lifetime, delegation and revocation; pricing and regions not mentioned. [95:50] |
| AWS CloudTrail | Agent Identity attribution [96:53] | Agent-tagged records show who authorized work and what was authorized. | Now working with Agent Identity | Verify supported event types and external-system visibility; no separate region or price details given. [96:53] |
| Agent governance | AWS Greenlight [104:10] | Checks rule conflicts and deploys enforcement outside the agent harness. | Announced today; release tier not stated | Ask which actions are covered and what happens if the enforcement service is unavailable. Pricing and regions not mentioned. [104:10] |
| Agent sandboxes | Greenlight with Strands Box [105:45] | Can apply rules to a separate engine in the open-source sandbox. | Strands Box released a couple of weeks earlier; integration tier not stated | Map which tool calls actually pass through the enforcement engine; hosted costs and regions not mentioned. [105:45] |
| AWS / ServiceNow | Greenlight in Superintelligence Control Tower [107:17] | Integration intended to bring Greenlight to more than 500 enterprises. | Bringing to customers; no date stated | Ask which release includes it and whether it requires separate licensing; regions not specified. [107:17] |
| AWS / Accenture | Greenlight rule packs [108:20] | Accenture is turning regulations and internal procedures into reusable packs. | In development | Ask who approves, updates and validates each pack; pricing, dates and regions not mentioned. [108:20] |
| AWS compliance | AWS Assurance [111:27] | Versions evidence and maps it to more than 15 frameworks plus custom requirements. | Announced today; release tier not stated | Request the framework list and evidence export details; pricing and regions not mentioned. [111:27] |
| AWS Quick | Native documents [115:06] | Create and collaborate on documents within Quick. | Announced yesterday; now included natively | Check sharing, retention and export before adopting; plan and regional limits not mentioned. [115:06] |
| AWS Quick | Native spreadsheets [115:06] | Create and collaborate on spreadsheets within Quick. | Announced yesterday; now included natively | Test formulas and workbook compatibility; plan and regional limits not mentioned. [115:06] |
| AWS Quick | Native slides [115:06] | Create and collaborate on slides within Quick. | Announced yesterday; now included natively | Check templates, comments and export formats; plan and regional limits not mentioned. [115:06] |
| AWS Quick | Six months free for attendees [115:37] | re:Invent attendees can claim access via a QR code. | Six months free for everyone attending | Verify the redemption deadline and what happens after six months; renewal price not stated. [115:37] |
| AWS Continuum | Software Supply Chain [133:02] | Screens images and libraries, with blocking for packages flagged as malicious. | Preview | Check registry coverage, override and review processes; pricing and regions not mentioned. [133:02] |
| AWS Continuum | Continuum for Agents [134:34] | Inventories agents on AWS, Azure and Google Cloud; AWS agents get additional governance integrations. | Preview | Ask what can be seen on each cloud, what permissions discovery needs and how blind spots appear; prices and regions not mentioned. [134:34] |
| AWS Continuum | Continuum for Threats [136:08] | Monitors live applications and recommends containment actions in minutes, according to AWS. | Preview | Verify what it can execute versus recommend, and what approval and rollback controls exist; prices and regions not mentioned. [136:08] |
| AWS Continuum | Continuum for Pen Testing [136:40] | Continuous security assessment that surfaces issues and fixes to developers. | Releasing; release tier not stated | Ask about authorization boundaries and remediation ownership; pricing and regions not mentioned. [136:40] |
| AWS / OpenAI | Continuum and Daybreak [140:42] | AWS and OpenAI described work to bring Daybreak models together with Continuum. | Work described; rollout not stated | Ask whether using the integration requires separate model approval and what data the model receives; pricing and regions not given. [140:42] |
| OpenAI on Bedrock | GPT-6 Cyber [141:45] | OpenAI’s cyber model on Bedrock for approved customers. | Available starting today to eligible customers | Ask for eligibility, data handling and supported regions; no price given. [141:45] |
| OpenAI on Bedrock | GPT-6.2 Cyber [142:16] | Planned model release on OpenAI and Bedrock on the same day. | Planned “soon” | Don’t assume the same eligibility or terms as GPT-6 Cyber; date, price and regions not given. [142:16] |
| OpenAI on Bedrock | Same-day cyber-model releases [141:45] | OpenAI’s stated goal for future cyber-model launches. | Goal going forward | Ask how approval and regional rollouts affect same-day access; no schedule or pricing terms given. [141:45] |
| AWS / OpenAI | Cyber-model credit program [142:16] | Up to $25 million in AWS credits for eligible customers using the cyber models in Bedrock. | Will offer to eligible AWS customers | Confirm per-account limits, eligible charges and expiry; no dates, regions or allocation rules given. [142:16] |
| AWS / OpenAI | Joint forward-deployed engineering [142:48] | AWS, OpenAI and customer engineers work together to deploy in the customer’s AWS account. | Announced; early engagements described | Ask about fees, qualification, deliverables and who owns ongoing operations; no regional availability stated. [142:48] |

*Status is as stated in the video and has not been checked against published release notes.*

## What Was Missing or Unclear

- **Greenlight’s enforcement boundary.** The architecture separates policy from the agent harness, but the keynote did not show what happens when a tool sits outside the gateway, rules conflict at runtime, or the enforcement engine is unavailable. Delta, ServiceNow and Entergy were examples of work underway or planned, not evidence of lower production error rates.
- **What Gateway budgets cover.** AWS described pre-request enforcement and spend reporting within minutes, but didn’t explain how it reserves for output tokens or concurrent calls, handles calls already in flight, or applies the same rules to third-party endpoints.
- **How well the analytics results generalize.** PyPI downloads don’t establish that agents caused DuckDB’s growth. Athena’s TPC-DS figures are “up to” results, without a per-query breakdown, concurrency conditions or the engine settings used for comparison.
- **How comparable the Ergo numbers are.** Amazon’s holdback evaluations were private, and the keynote did not give enough detail to reproduce the comparisons with Kimi K3.1 Pro and Opus 5.5. Turbo’s 2,200 tokens per second also says little about time to first token, end-to-end latency or its price.
- **Release details for security products.** Several Continuum features had explicit preview labels, but Pen Testing did not. AWS didn’t name the finding-accuracy benchmark, and the keynote gave no pricing or regional rollouts for the Continuum additions.
- **Scope of customer results.** BBVA’s result of up to 97% was a test without a sample size or production outcome. Allianz gave rollout scale, but not a controlled measure of company-wide time savings, incidents or audit effort.

## Key Takeaways

- **Pilot Greenlight on one rule you can test independently.** The Delta example suggests starting with a concrete invariant—such as keeping a rebooked family together—then checking that every relevant action passes through enforcement before reducing human approvals.
- **Make spending tests part of agent load tests.** Bedrock Gateway’s pre-request budget check is promising, but test how much spend can still accrue through parallel calls, retries and in-flight requests before using it as a hard financial control.
- **Benchmark DuckDB and Spark on different slices of the workload.** Start with the small, bursty queries that motivated AWS’s shift, and separately test the large jobs Mühleisen said drive disproportionate cost. Athena’s TPC-DS result isn’t a reason by itself to move both.
- **Pilot Context with one disputed business metric.** Use a term such as “active customer,” lock down its approved definition and joins, and measure correct answers, retries and query spend before and after. BBVA’s 54% to 89% shift gives you a comparison to interrogate, not an expected result.
- **Compare models by acceptable tasks delivered.** Test Ergo at the stated $1/$3 token rates against your current model on correctness, completion time and total cost. Evaluate Turbo separately: its decode-speed claim and limited preview do not tell you whether it improves the entire workflow.
- **Separate CPU needs from inference needs.** DoorDash’s simulation loop and Meta’s Graviton workflow example point to substantial work outside the model. Profile tool execution, data handling and code tasks before spending the whole performance budget on GPU or accelerator capacity.
- **Design the audit record before broad rollout.** Use Allianz’s two questions—what can the agent do, and can you prove it?—to decide what IAM, CloudTrail and Assurance must record when prompts, models or tools change.
- **Verify security coverage and remediation ownership before expanding access.** For the Continuum previews, use a narrow scope and check what is inventoried, what gets blocked, what is merely recommended, and who can approve or reverse a change. AWS described different coverage for agents on AWS and on other clouds.

## Questions to Follow Up

- For **Greenlight and Strands Box**, which tool calls and external systems are covered by enforcement, and what is the behavior when policy evaluation fails or is unavailable?
- For **Bedrock Gateway**, how are dollars reserved and reconciled for concurrent requests, and which budget and identity controls also apply to non-Bedrock endpoints?
- For **Athena powered by DuckDB**, can AWS provide the per-query TPC-DS results, pricing assumptions, concurrency settings and a list of SQL incompatibilities with the existing Athena engine?
- For **AWS Context**, do source permissions carry through to derived definitions and corrections, who can approve graph changes, and what can incur charges beyond free graph creation and storage?
- For **Ergo Turbo**, what are the preview quotas, pricing, supported regions and latency measurements at long prompt lengths and production concurrency?
- For **Continuum and the OpenAI credit program**, what are the eligibility and data-handling terms, which actions require customer approval, and which Bedrock usage qualifies for credits?

## Notable Quotes

- “Before you or your AI agent writes that first line of code, I encourage you to start by doing the physical work first.” Tony Xu [36:24]
- “Demos are really easy, and scaling is incredibly hard.” Tony Xu [39:01]
- “We didn't design for agents. We designed for people who were impatient and wanted to get going immediately.” Hannes Mühleisen [49:11]
- “What really matters is the time it takes the model to execute your task and the cost it takes the model to complete your tasks.” Peter DeSantis [75:38]
- “Because a prompt is not a control, but a policy is.” Barbara Karuth-Zelle [123:34]
- “You need to be able to know which ones to prioritize first.” Sam Altman [141:14]

---

## Podcast Script

**MIKE:** Welcome to Episode 22 of SlackCasts by PodSlacker — where AI does the watching so you can do the listening. If you want a richer experience with today's episode, visit PodSlacker dot com slash SlackCasts — you'll find a written summary, key frame moments from the video, and an interactive AI chat to explore the topic as deep as you like. Now let's get into it.

**MIKE:** AWS CEO Matt Garman used his twenty twenty-six re:Invent keynote to make two arguments. Agents are changing the load on everything from Amazon Elastic Compute Cloud to analytics and inference, and enterprises won't give them consequential work without better control over spending and behavior.

**JORDAN:** The second argument is the one I'd build a deployment plan around. Meeting Garman's target of compute in milliseconds doesn't help if the agent can make an unauthorized decision or burn through its inference budget before anyone sees the bill.

**MIKE:** The most consequential announcement was AWS Greenlight, which puts rule enforcement outside the agent harness. DoorDash CEO Tony Xu, DuckDB co-creator Hannes Mühleisen, Amazon's Peter DeSantis, Allianz COO Barbara Karuth-Zelle and OpenAI CEO Sam Altman each took a different piece of the bigger argument.

**JORDAN:** Greenlight is the one I'd test first because the architectural claim is concrete. If every relevant action goes through the policy engine, you have something you can verify without assuming the model will follow a prompt. If some actions don't, the distinction between the policy and the prompt won't save you.

**MIKE:** Garman said customers want to build their own agents, but privacy, cybersecurity and unpredictable inference bills are keeping some deployments out of production. His distinction was between letting an agent handle a small, constrained task and trusting it with mission-critical work.

**JORDAN:** That distinction is why I wouldn't treat Amazon Bedrock Gateway's budget controls as a billing dashboard feature. The question is whether finance can sign off before deployment, not whether the team can explain the bill afterward.

**MIKE:** On infrastructure, Garman contrasted the thirty seconds a person might tolerate to launch an Amazon EC2 instance with the milliseconds an agent wants. He said AWS sees three times as many agent instances burst above one hundred gigabits per second as in its general-purpose fleet.

**JORDAN:** I'd take the burst data more seriously than the claim that every agent needs millisecond provisioning. For a workload like Garman's, measure how often those peaks coincide and what that does to tail latency. The average throughput won't tell you whether parallel jobs stall together.

**MIKE:** AWS is also changing how it assembles capacity. Garman said it ships other components in advance, wires and validates the racks, then sends chips straight to the data centers. He put the installation rate at one AI chip every fourteen seconds and server deliveries at tens of thousands in a typical week.

**JORDAN:** That's a way to take time out of the supply chain, not an availability promise. One chip every fourteen seconds doesn't tell a customer whether their preferred instance will be allocatable in the region where their data already lives.

**MIKE:** The AWS Nitro System offloads infrastructure work to dedicated hardware and software. Garman said it has been standard on every EC2 instance AWS has launched since twenty eighteen, and that it lets AWS mitigate some hypervisor and CPU side-channel issues with little or no customer action.

**JORDAN:** The sharper claim was zero operator access. Garman said Nitro is designed so that AWS operators and other customers can't access customer data on a server, and that AWS can attest to that. I'd ask what the attestation covers for the specific service and configuration I'm buying.

**MIKE:** Garman said the recently launched Nitro Sandboxes extend hardware isolation to pods, tasks and EC2 workloads, including customer-built agent sandboxes. He pitched them as a way to keep isolation without giving up EC2-native performance.

**JORDAN:** For Nitro Sandboxes, I'd check runtimes and attestations first, then benchmark overhead on tool-heavy jobs. Hardware isolation is a useful property, but it doesn't answer which external systems the workload is allowed to reach.

**MIKE:** The seventh-generation Nitro card is rolling out. AWS puts Nitro V seven at up to one point six terabits per second, four times the prior generation, with fifty percent higher packet rates and ten times the message-passing rate.

**JORDAN:** Those are card-level claims, not promises for every virtual machine. I'd ask which instance sizes and regions expose those limits, and whether the packet-rate gain holds on the request sizes I actually send.

**MIKE:** NATO's segment showed a different kind of isolation problem. Its Protected Business Network is an operational public-cloud environment for restricted workloads, and NATO speakers described binding labels to data so the alliance's thirty-two nations can understand where shared data goes and how it is used.

**JORDAN:** That was evidence of operational use, not a measured before-and-after migration. It also made a point the Nitro numbers don't: isolating the server and governing where labeled data may go are separate jobs.

**MIKE:** Garman said more than a hundred eighty thousand customers use AWS Graviton, including over ninety-eight percent of the top thousand EC2 customers. AWS estimates four point nine billion dollars in savings over twelve months versus running the same workloads on other instances. For Supabase specifically, he said one engineer moved Postgres and API server workloads in under a week, with twenty-eight percent better performance and ten percent lower cost per instance.

**JORDAN:** Supabase gives me a useful migration story, but I'd still ask which instances it moved from and what performance metric improved. The fleet-wide savings estimate depends on a counterfactual, and a ten percent per-instance saving doesn't by itself give you the total cost of serving the same traffic.

**MIKE:** AWS said its ninth-generation EC2 C instances were launching that day with Graviton Five and Nitro V seven, at up to six hundred gigabits per second. It also announced the storage-focused EC2 I nine G, using third-generation Nitro solid-state drives for databases, extract-transform-load jobs and AI training, without stating a release tier. The ninth-generation memory-intensive instances were described as releasing, also without a tier, at up to three terabytes of memory; AWS co-designed the high-end Z version with electronic design automation software partners after building for its own chip teams.

**JORDAN:** I'd test Arm compatibility and sustained network throughput on the C instances, not just the peak. For I nine G, AWS claimed the best real-time storage price-performance among major clouds without giving the test setup, so I'd ask for tail latency and input-output operations on my mix. For the Z version, software certification and actual capacity matter at least as much as the memory ceiling.

**MIKE:** Garman said Meta's Muse had launched a few months earlier and uses tens of millions of Graviton cores behind the agent. He called out Python data work, Java compilation and other tool execution as CPU demand that's separate from model inference.

**JORDAN:** Muse is a reason to profile the full workflow before buying more accelerator capacity. If the time goes into compilation, data pulls or tool execution, faster decode won't change that part of the critical path.

**MIKE:** On accelerators, Garman said AWS plans to deploy two million additional NVIDIA graphics processors over the next two years. His case for running them on AWS was Nitro isolation and more consistent networking through Elastic Fabric Adapter.

**JORDAN:** Two million is a fleet plan, not a reservation. I'd ask which accelerator mix is coming to my region and how much of that capacity I can book, rather than treating Garman's total as an answer to either question.

**MIKE:** The P seven Vera Rubin EC2 Ultra Servers were available that day, according to AWS, and use Elastic Fabric Adapter networking from Nitro V seven. Garman claimed two and a half times the inference performance and nearly twice the training performance of the previous G B three hundred Ultra Servers. The separate P seven Rubin EC2 instances were also available that day.

**JORDAN:** The comparison was for Ultra Servers, not the individual P seven instances. I'd want the model, precision, batch settings and allocation terms before putting either performance multiplier into a capacity plan.

**MIKE:** For AWS Trainium Three, Garman cited SemiAnalysis's public Inference X benchmark. In the comparison AWS showed, running G L M five point three at matched performance and interactivity yielded more than twice the tokens per dollar of G B three hundred. He also said Trainium powers most Amazon Bedrock usage and that eighty percent of Fortune one hundred companies use Trainium-powered models through Bedrock.

**JORDAN:** Matching interactivity makes that a more useful comparison than peak throughput alone. I'd still treat it as a result for that model and configuration, not as proof that a different model, prompt mix or serving target will have the same economics. The Fortune one hundred figure is adoption, not a workload comparison.

**MIKE:** AWS revised its chip-level projections for Trainium Four. Versus Trainium Three it now expects ten times the F P four compute, five times the memory bandwidth, twice the memory capacity and twice the power efficiency. It expects Ultra Servers to start landing in production in the second half of twenty twenty-seven.

**JORDAN:** I'd put Trainium Four on a watch list, not a procurement schedule. Production arrival is not a regional availability date, and ten times the low-precision compute isn't a forecast of ten times the throughput for a whole application.

**MIKE:** DoorDash's Tony Xu moved from data-center plans to the physical job. DoorDash Air is the drone program, while DoorDash Dot is the delivery robot designed for roads, sidewalks and bike lanes. Xu said both face the first-and-last-ten-feet problem: someone has to load the order, the merchant has to be integrated, and the food has to land at the exact customer location.

**JORDAN:** So a route completed by Dot isn't necessarily a delivery completed by DoorDash. I'd want to know how often the pickup and handoff go right without intervention, not just whether the robot can navigate the route.

**MIKE:** That's where Xu brought in WeDash. Corporate employees do deliveries every quarter, a practice he said began as a daily routine. His advice was to do the physical job before writing the software.

**JORDAN:** The value of WeDash, in my view, is seeing the handoffs that don't make it into a routing diagram. If your requirements start at vehicle dispatch, you've already missed the merchant side of the job Xu described.

**MIKE:** DoorDash's Autonomous Delivery Platform is the decision engine that routes orders among Dot, Air, partner vehicles and human Dashers. It uses the same integrations merchants already have. Xu's pitch to vehicle developers was that DoorDash can provide demand and work through the operational problems with them, not just hand them an order feed.

**JORDAN:** That's a stronger proposition than asking every merchant to adopt a separate integration for each vehicle. But I'd judge that decision engine on how it handles exceptions, including when a human Dasher is the better choice, not on how much volume it can route to Dot.

**MIKE:** Xu said the team runs five and a half million scenarios in simulation against observed vehicle data. He credited that loop with cutting regression detection from two weeks to two and a half days and enabling weekly software releases to its autonomous vehicles. He still listed battery outages, road construction, payment failures, porch steps, high-rises and extreme weather as obstacles to scale.

**JORDAN:** That's a reported result from an operating engineering workflow, not a result about fleet-wide delivery reliability. Weekly releases tell me DoorDash can iterate faster; they don't tell me how often a failed handoff costs a sale or a customer's trust.

**MIKE:** Back on analytics, Garman said people pause to read dashboards while agents fire dozens of parallel requests and follow up immediately. The chart he used showed DuckDB overtaking Spark in monthly Python Package Index downloads. He also said the cores and memory available on a single EC2 instance had grown fiftyfold.

**JORDAN:** Better single-node hardware is a reason to revisit the design. The download chart isn't proof that agents caused DuckDB's growth, and it doesn't show query volume, concurrency or the fraction of agent jobs Spark still runs.

**MIKE:** DuckDB co-creator Hannes Mühleisen said it now sees more than a hundred million downloads a month. In the query data he cited, at least ninety-five percent of real-world queries read less than three hundred gigabytes, and the median reads a hundred megabytes.

**JORDAN:** The median makes a good case for measuring single-node startup and execution on small jobs. Mühleisen also noted that the small fraction of queries at the other end can account for disproportionate cost. I wouldn't lump those two workload slices into one benchmark.

**MIKE:** Mühleisen said DuckDB two point oh ships with Agent Mode. It can detect an agent such as Claude Code, use an output format that consumes fewer tokens, and report progress and estimated cost so the agent can cancel a large scan early.

**JORDAN:** Fewer output tokens addresses one cost, and early cancellation addresses another. I'd test how early Agent Mode estimates a large scan and how many bytes it has already read by the time the agent acts on that estimate.

**MIKE:** Mühleisen also announced DuckDB Scales. It splits one query across regular DuckDB workers, then combines the results using the same engine and SQL dialect. He said it is open source and ships as part of DuckDB, not as an AWS-only fork.

**JORDAN:** Same dialect is useful, but I wouldn't assume the distributed execution has the same operational behavior as a local run. I'd check worker management, which queries are supported and what happens when a worker drops out halfway through a large job.

**MIKE:** Garman said AWS plans to make DuckDB and its SQL dialect common across its analytics portfolio over the next year. First up was Amazon Athena powered by DuckDB, a managed engine announced without a release tier. In AWS's own T P C D S tests, Garman reported up to twice the prior speed and up to fifty percent lower cost for large queries, such as those reading a hundred gigabytes or more.

**JORDAN:** I'd ask for per-query results, settings, concurrency and the pricing assumptions behind that fifty percent. Garman also said Athena with DuckDB Scales can process tens of terabytes in seconds, but neither that claim nor the best benchmark result tells me what my query mix will cost.

**MIKE:** AWS said native DuckDB support is coming to Amazon EMR clusters over the next year, and that DuckDB will go directly into Amazon Redshift over that same window. It didn't say which functions would ship first or give exact dates for either service.

**JORDAN:** I'd check what actually ports between Athena, EMR and Redshift. The same dialect doesn't settle catalog permissions, function compatibility or how the engine fits into Redshift workload management.

**MIKE:** AWS also announced Graviton workers for AWS Glue, claiming up to thirty percent faster performance and thirty percent lower cost than x eighty-six workers. And it announced provisioning for Amazon Redshift Serverless that it says lets users run SQL within seconds without configuring compute or networking. Neither announcement came with a stated release tier.

**JORDAN:** On Glue, I'd ask which worker types and libraries qualify for the comparison. For Redshift Serverless, I'd measure cold-start latency with my own identity and data configuration. The keynote gave a time in seconds, not a latency distribution.

**MIKE:** AWS Context is now generally available. Garman used the question of how many active customers a company had last quarter: instead of guessing from column names, the agent gets an approved definition, source tables, valid joins and previously trusted queries. Teams can feed corrections back into the shared graph, and AWS says creating and storing it across AWS analytics services and Amazon S Three Tables is free.

**JORDAN:** I'd start with that active-customer example because it's easy to end up with SQL that runs and an answer that's wrong. The next question is who can approve a change to the definition and whether source permissions carry through to derived metrics and corrections. Free graph storage doesn't answer what retrieval or underlying queries cost.

**MIKE:** AWS said native Snowflake and Databricks support for Context was launching that day, after preview users asked for third-party catalog support. Garman said more sources would be added throughout twenty twenty-seven, but didn't name the next ones.

**JORDAN:** I'd check Snowflake and Databricks separately for which catalog objects sync, how fresh they are and how permissions are handled. The keynote didn't give connector or regional limits, and I wouldn't plan around an unnamed future source.

**MIKE:** Garman said Amazon's internal version had been running for more than a year, with over nine million nodes and more than a million dashboards and datasets. It powers millions of queries a day, he said. In a separate internal search experiment, agents with the graph gave accurate answers forty percent more often than agents without it.

**JORDAN:** Those are two different results: the query volume describes operational use, and the forty percent improvement comes from an experiment. I'd want the baseline accuracy and the task mix before assuming my agents would see the same gain.

**MIKE:** In BBVA's preview test for assessing loan-applicant default risk, Garman reported fifty-four percent correct with raw data and eighty-nine percent with business definitions and specialist knowledge. Tests went as high as ninety-seven percent after specialists' corrections were fed back into the graph. Separately, he said Context support for code repositories and application dependencies was coming early the next year.

**JORDAN:** BBVA added expert knowledge and feedback, so I'd test the full process rather than budget for a graph alone and expect ninety-seven percent. And I'd hold off on repository planning until AWS names supported hosts and explains how repository and branch permissions work.

**MIKE:** Garman said Amazon Bedrock has over three hundred thousand customers and that Fortune five hundred usage was up nearly sevenfold in a year. He said customer data stays in the customer's virtual private cloud, model providers don't see it, and AWS operators can't access it by default. For model choice, he named frontier models from Anthropic and OpenAI, and open-weight options including Kimi, Mistral, G L M and NVIDIA Nemotron.

**JORDAN:** Garman said customers moving OpenAI workloads to Bedrock reported better stability, privacy and performance, but didn't quantify any of those improvements. I'd verify the data-handling terms and measure the same workload on the two paths before treating that as a migration result.

**MIKE:** Peter DeSantis announced Ergo, Amazon's agentic reasoning model, at a claimed four hundred tokens per second on Trainium Three. He quoted one dollar per million input tokens and three dollars per million output tokens and said those rates were not promotional. He didn't state a Bedrock release tier for standard Ergo.

**JORDAN:** Those rates are clear enough to build a comparison, but the unit I'd use is cost per acceptable task. If Ergo saves on each token but needs more attempts or more tool calls to finish, the bill for completed work can tell a different story.

**MIKE:** On Amazon's private holdback evaluations, DeSantis said Ergo beat the open-weight models Amazon tested and trailed the latest closed-weight models on capability. The tasks came from Amazon businesses including retail and chip design, and he said the test cases were withheld from training. Against Kimi K three point one Pro, he reported fifty percent faster completion and ten percent lower cost; against Opus five point five, three and a half times faster completion at one-tenth the cost.

**JORDAN:** Holding back examples is good evaluation hygiene, but it doesn't let me reproduce Amazon's comparison. DeSantis's own capability caveat is why I'd check acceptance rates and compare time and cost at the same quality threshold, especially against Opus.

**MIKE:** DeSantis then announced Trainium Three S R, specialized hardware that uses on-chip static memory to offload decode while Trainium Three handles compute-heavy prefill. The two chips share Elastic Fabric Adapter networking and one software development kit. AWS said it would add capacity in the new year, but didn't give the hardware its own release tier.

**JORDAN:** Offloading the memory-bandwidth-bound part makes sense, but there's a deployment question. Can a customer get Trainium Three S R capacity directly, or only through a Bedrock model mode? The keynote didn't settle that.

**MIKE:** That model mode is Ergo Turbo, the same model running on the two-chip setup, available that day as a limited preview. DeSantis claimed twenty-two hundred tokens per second, more than five times standard Ergo's reported speed. He said Amazon plans to optimize its own and partner models for the hardware but didn't name models or dates.

**JORDAN:** Twenty-two hundred tokens per second tells me about decode under the conditions AWS measured, not time to first token or total task latency. I'd ask for preview quotas, pricing and regions, then measure long prompts at realistic concurrency. Tool waits won't go away just because the tokens come out faster.

**MIKE:** DeSantis said Ergo's weights were immediately downloadable from Hugging Face. Containers for vee L L M and S G Lang were available that day for customers running on their own hardware, and Ergo was available on Amazon SageMaker for AWS-hosted customization and serving.

**JORDAN:** Open weights give you a deployment alternative, but the keynote didn't state the license terms. Before standardizing, I'd read the license and test memory, accelerator and precision support in the containers, then compare that operating cost with SageMaker hosting.

**MIKE:** AWS said it was launching Amazon Bedrock Gateway directly inside Bedrock, with nothing separate to provision. It ties requests to AWS Identity and Access Management, Okta or Microsoft Entra identities, attributes them to applications, and can track individual users if the application passes through their sign-in information. Garman didn't give a release tier.

**JORDAN:** That pass-through qualification matters. If a shared application never forwards the user identity, I'd expect to manage the application budget rather than assume I can allocate costs or enforce limits per employee.

**MIKE:** Gateway can restrict which models teams use and apply dollar budgets by user, group or application before a request reaches the model. Garman said Bedrock spend would show up within minutes by model, provider and IAM principal, with options to alert or stop spend across accounts.

**JORDAN:** Seeing spend within minutes and refusing a request before it runs are two different mechanisms. I'd load-test the dollar cap with parallel calls, retries and long outputs to see what gets reserved before admission and what happens to requests already in flight.

**MIKE:** Garman said Gateway also supports non-Bedrock models, including self-hosted models on AWS and endpoints in other clouds. He put managing all inference from one place in the following year and didn't say which identity or budget controls would apply identically outside Bedrock. A customer montage followed, with claims of a persistent agent virtual machine booting in under fifty milliseconds, inference within twenty milliseconds and forecasting error down more than thirty percent.

**JORDAN:** I'd verify external endpoint controls provider by provider rather than treating that as parity. And the montage numbers aren't evidence for Gateway: AWS didn't give enough detail to tie each result reliably to a named speaker, workload, comparator or evaluation period.

**MIKE:** Garman described the existing Amazon Bedrock AgentCore runtime, memory, tool gateway and policies. He said tens of thousands of customers use it, and they deployed twice as many agents in the latest three months as in the previous nine months combined. To explain why deployments still need controls, he used a zero point one percent error rate over a thousand steps, giving about thirty-five percent success in his example.

**JORDAN:** That's an illustration based on treating steps as independent and requiring them all to succeed. Real workflows can recover from some errors and compound others. The useful point is that per-step accuracy, unlike an enforced policy, doesn't tell you which outcomes are ruled out.

**MIKE:** AWS calls its approach trust in depth: scope access, know who acted and who authorized it, bound behavior outside the model, and observe what happened. AWS said it was launching IAM for agents, which generates cryptographically verifiable identities at runtime on top of existing roles and policies. Garman said the industry-standard credentials can be used outside AWS too.

**JORDAN:** A verifiable identity helps separate the agent from the human who delegated work. I'd test credential lifetime and revocation before delegating anything sensitive, and check whether the external service preserves the same attribution.

**MIKE:** Garman said AWS CloudTrail now works with Agent Identity. Tagged records can distinguish agent actions and show who authorized them and what was authorized. He didn't give a separate rollout status for that integration.

**JORDAN:** I'd trace one approval through to a completed action and see what CloudTrail actually records. For calls to external systems, I wouldn't assume that CloudTrail alone can reconstruct the whole chain.

**MIKE:** With AWS Greenlight, the service proposes rules from procedures, security policies and agent traces, then checks how the rules interact and where they could conflict or be violated. The resulting rules deploy to an enforcement engine outside the agent harness, attached to a gateway or sandbox. AWS announced it without giving a release tier.

**JORDAN:** Checking the rules for contradictions and enforcing them on real actions are separate tests. A proof about the modeled rules only applies to the actions and states represented in that model. I want to see the enforcement engine make the decision on every consequential path.

**MIKE:** One route is Strands Box, the open-source sandbox released a couple of weeks before the keynote. Greenlight rules can go into its separate enforcement engine; AWS didn't state an integration tier. Garman illustrated the idea with Delta Air Lines rebooking: keep a family of four on the same flight, meet seating constraints and transfer paid bags.

**JORDAN:** Delta is working on it, but the family example wasn't a production demonstration. I'd start with the same-flight rule and verify that every path that can commit a booking goes through enforcement. I'd also ask what happens when no valid itinerary exists or policy evaluation is unavailable.

**MIKE:** Garman said ServiceNow was bringing Greenlight into its Superintelligence Control Tower for more than five hundred enterprises, with no rollout date. He cited Entergy, which serves more than three million electricity customers, as a potential outage-interaction use case. Accenture is developing rule packs from client regulations, policies and procedures, without a pack list or release date.

**JORDAN:** Five hundred enterprises is potential reach, not five hundred deployments, and the keynote didn't give an Entergy outage result. For the Accenture packs I'd ask who approves local interpretations, who updates them after a rule changes, and who owns validation at deployment.

**MIKE:** Garman also referred back to Project C Two, the automated-reasoning work for checking properties of customer codebases from the previous evening's developer keynote. No new date or status there. On observation, he described existing Amazon CloudWatch monitoring for reasoning traces, tool calls and model interactions, with latency, errors, token use and quality scores alongside infrastructure on AWS, on premises and in other clouds.

**JORDAN:** CloudWatch is where I'd look for why an action happened, but seeing a trace isn't the same as proving the action was authorized. I'd want the trace linked to both the agent identity and the policy version used for that decision.

**MIKE:** AWS Assurance is the announced service for collecting and versioning configuration and access evidence. Garman said it maps that evidence to more than fifteen compliance frameworks plus customer-defined requirements, so teams can show what still applies after a model, prompt or tool changes. He didn't give a release tier.

**JORDAN:** Before relying on Assurance, I'd ask for the framework list and an example of the exported evidence after a tool or prompt change. Mapping a control is useful only if the record is good enough for the person who has to sign off on it.

**MIKE:** Garman said AWS Marketplace has more than six thousand agents and tools, as an alternative to building everything. Then he focused on AWS Quick, the work application that uses context from files, chats, calendars and projects. He cited campaign automation, billing and research, and claimed some work went from hours or days to minutes without presenting a general evaluation.

**JORDAN:** The Marketplace count doesn't tell me which tools fit our policies. With Quick, I'd start with one research or billing workflow and check what it can read and share, then measure time saved after review rather than just how fast it produces a draft.

**MIKE:** Garman said the previous day's announcement added native creation and collaboration for documents, spreadsheets and slides in Quick, all now included. He offered everyone attending re:Invent six months free through a code scanned at the event. He didn't give a redemption deadline or the renewal price.

**JORDAN:** A six-month offer is enough time to try the workflows, but I'd check the exit path first. For Quick documents that means sharing, retention and export; for spreadsheets, formula compatibility; and for slides, templates, comments and export formats.

**MIKE:** Allianz COO Barbara Karuth-Zelle said eighty percent of Allianz runs in the cloud and its core insurance platforms run on AWS. Its AI Run training program had reached more than a hundred fifty thousand colleagues. She said Allianz launched Quick globally in under four months and a hundred thousand colleagues now use it.

**JORDAN:** That's a production rollout with adoption numbers, not a pilot that happened to get airtime. I'd still separate the hundred thousand users from the broader training figure, and neither number tells me the company-wide change in productivity, incidents or audit effort.

**MIKE:** Karuth-Zelle described a colleague in Portugal who built a Quick research agent that took minutes instead of a morning, and a colleague in Brazil who was using it by Friday. Allianz put a single entry point in front of Bedrock and required its own encryption keys, an approval step and an audit trail. Her line was, “Because a prompt is not a control, but a policy is.”

**JORDAN:** The Portugal-to-Brazil story shows reuse, not average time saved. The part I'd copy from Allianz is the rollout gate: say exactly what the agent can do and prove it to an auditor before letting it act.

**MIKE:** For security, Garman compared eighteen thousand new vulnerabilities reported in all of twenty twenty with roughly that many per month now. He said Amazon's MadPot system saw an exploit attempt within ninety seconds of one recent disclosure. He didn't identify the disclosure.

**JORDAN:** Ninety seconds is one observation, not a distribution of time to first attack. I'd read it as a reason to compare your triage time with your exposure, not as evidence that every vulnerability needs the same response or the same deadline.

**MIKE:** Garman described AWS Continuum as combining customer context and Amazon threat signals with Anthropic and OpenAI models, some not generally available. He said the detection network processes more than two hundred billion requests a minute and claimed Continuum ranked first for finding accuracy on a benchmark he didn't name. He also said code vulnerability discovery, added earlier in the year, hands developers a mergeable remediation pull request.

**JORDAN:** The volume of threat signals doesn't tell me the precision on my repositories. I'd ask for the finding-accuracy benchmark and then measure how many Continuum pull requests are accepted, how much review they take and whether fixes introduce regressions. AWS didn't report a customer fix rate.

**MIKE:** AWS Continuum for Software Supply Chain was announced in preview. It checks images and libraries before they reach developers or agents and can block packages flagged as malicious. Garman said AWS contributed to finding eighty-two percent of the malicious packages in the Open Source Security Foundation dataset.

**JORDAN:** That eighty-two percent is a contribution to a dataset, not the preview's detection rate. I'd check registry coverage, false blocks and who can review or override a block before making it part of a build gate.

**MIKE:** AWS Continuum for Agents was also announced in preview. AWS says it inventories running agents on AWS, Azure and Google Cloud and lists the model, framework, tools, identity and evidence behind the classification. AWS-hosted agents get additional integration with the agent registry, Greenlight, prompt protection and governance tools.

**JORDAN:** That's multicloud discovery as described, not multicloud governance parity. I'd compare the inventory with a known set of agents on each cloud and ask how it reports blind spots, not just what it shows when it finds something.

**MIKE:** AWS Continuum for Threats is in preview and monitors live applications, using details like IAM policies and infrastructure configuration to recommend containment actions in minutes, according to AWS. Garman also spoke about autonomous response without separating it from recommendations. AWS said it was releasing Continuum for Pen Testing, a continuous assessment service that surfaces findings and fixes to developers, but didn't specify a preview or general-availability tier.

**JORDAN:** For Threats, I'd want to see what requires approval, who can reverse a change and what is only a recommendation. For Pen Testing, I'd ask about authorization boundaries, scope limits and who owns remediation. Neither one came with pricing or regions on stage.

**MIKE:** OpenAI CEO Sam Altman said JPMorgan Chase's security team uses OpenAI cyber models on Amazon Bedrock to find weaknesses in the bank's software, without giving deployment size or fix counts. As an AWS customer, OpenAI also saw some Graviton workloads run faster than its engineers expected. Altman separately said some agent-training runs were about ten times faster.

**JORDAN:** I'd keep those stories separate. JPMorgan is a reported use, not a measured outcome, and Altman didn't identify the workload or baseline for that tenfold training figure. He didn't attribute it to Graviton either.

**MIKE:** Garman described work to bring OpenAI Daybreak models together with Continuum, with no rollout status given. Altman's example was two findings with similar nominal severity, but only one in an application that's meaningfully exposed.

**JORDAN:** Prioritizing the exposed application is the useful point, not generating a longer list of findings. For that Daybreak integration I'd ask what customer data the model receives and whether access requires separate approval.

**MIKE:** Altman said OpenAI's GPT Six Cyber was available on Bedrock starting that day for eligible customers. He said GPT Six Point Two Cyber was planned soon, with same-day availability on Bedrock. Same-day releases on OpenAI and Bedrock for future cyber models are a goal, not a dated schedule.

**JORDAN:** I'd distinguish the model release date from when a given customer can use it. Altman didn't specify eligibility rules or regions for GPT Six Cyber, and he didn't say that GPT Six Point Two Cyber would have the same terms.

**MIKE:** Altman said OpenAI would offer up to twenty-five million dollars in AWS credits for eligible AWS customers using the cyber models in Bedrock. Garman and Altman also announced joint forward-deployed engineering, with engineers from both companies and the customer working together and deploying in the customer's AWS account. Altman cited early engagements but gave no customer, scope or result you could measure.

**JORDAN:** Twenty-five million is the program figure, not a per-customer offer. I'd confirm per-account caps, qualifying charges and expiry. For the engineering engagement, I'd ask about fees, deliverables and who runs the deployment after the joint team leaves.

**MIKE:** Looking ahead to twenty twenty-seven, Altman said he expects the next class of models to accelerate scientific and engineering work that once took teams years. The startup examples of years' worth of work in a weekend or afternoon were his impressions. Garman closed by pointing attendees to sessions and workshops and bringing the AWS Heroes on stage.

**JORDAN:** I'd keep Altman's forecast out of the business case. The more useful invitation was Garman's suggestion to get hands-on, provided the test has a concrete question and a baseline that doesn't come from the keynote.

**MIKE:** Two deployed examples worth separating from the forecasts: Garman said NEURA Robotics uses AWS for compute-heavy simulation and training alongside its data and business workloads, without giving a fleet or training result. Prime Video's deployed viewing feature combines arena camera arrays with diffusion models running on Trainium to show three-hundred-sixty-degree views of NBA moments.

**JORDAN:** Prime Video is a shipped feature, and NEURA is a reported operating workflow, but neither gives me an accelerator comparison. DoorDash was more specific about the engineering outcome it measured, from two weeks to two and a half days for regression detection, while still stopping short of a claim about delivery scale.

**MIKE:** For the open-source story, Mühleisen said the DuckDB Labs team joined AWS a few months earlier and would keep leading the project from Amsterdam. For security, Garman cited Infor, IBM and a company whose name sounds like Luminate Data as Continuum users, but didn't break out individual deployments or outcomes.

**JORDAN:** DuckDB Scales shipping as part of the open-source project is a concrete status; the AWS-wide engine plan is still a rollout. The Continuum customer names are a different kind of evidence. They don't tell us whether each deployment was a pilot or production, or how long remediation took.

**MIKE:** The biggest evidence gap is still around Greenlight and Gateway. Delta's rebooking story was illustrative, ServiceNow described an integration in progress, and Entergy's outage use was prospective. None showed a production reduction in agent errors, and the Gateway segment didn't explain how dollars are reserved and reconciled for parallel requests.

**JORDAN:** Those are the missing tests that could change a deployment decision. With Greenlight I'd want to see what happens when a rule conflicts at runtime or the enforcement engine is down. With Gateway I'd want to see whether a budget still holds when multiple requests are admitted before the spend data arrives.

**MIKE:** There are comparison gaps too. AWS didn't publish a per-query breakdown or concurrency conditions for DuckDB-powered Athena, and Amazon's Ergo holdback tasks weren't made available for reproduction. BBVA's up-to-ninety-seven-percent preview figure came without sample size or production loan outcomes.

**JORDAN:** I'd ask for per-query T P C D S results and SQL incompatibilities before planning an Athena migration. I'd evaluate Ergo on an internal acceptance set at the quoted dollar rates, then treat Turbo as a separate experiment. A private task comparison and a decode-speed claim answer different questions.

**MIKE:** And on security, the three Continuum previews were explicitly labeled, Pen Testing had no stated tier, and pricing and regional rollout weren't given for the additions. Daybreak integration work and restricted access to GPT Six Cyber aren't the same as broad access.

**JORDAN:** Before expanding access, I'd ask which environments Continuum can inventory, which actions require customer approval, what data the models receive and which Bedrock usage qualifies for credits. Start with a narrow defensive scope and make sure someone owns review and reversal before increasing it.

**MIKE:** My first test would be the Delta-style invariant: one rule, with an independent check of every tool call and external system that can affect it. I'd ask AWS which of those calls Greenlight and Strands Box actually cover and what happens if policy evaluation fails. Alongside that I'd run a Gateway spend test with retries and parallel calls on both Bedrock and the external endpoints I use.

**JORDAN:** My first data test would be one disputed metric in AWS Context, with approved joins and someone accountable for graph changes. Ask how source permissions carry through and what costs beyond graph creation and storage, then measure correct answers, retries and query spend. For DuckDB versus Spark, run the small bursty jobs separately from the large jobs that dominate cost.

**MIKE:** I'd also separate CPU time from inference time, the lesson I took from Meta's Muse and DoorDash's simulation loop. Compare standard Ergo with the current model on accepted tasks, elapsed time and total cost, and ask for Turbo's quotas, price, regions and latency with long prompts under load before making a capacity call.

**JORDAN:** My rollout test comes from Allianz: pick a decision, document what the agent may do and prove what happened after a model, prompt or tool change. If IAM, CloudTrail and Assurance can't produce evidence your reviewer accepts, keep that approval step. Faster inference isn't a reason to remove it.

**MIKE:** That's a wrap on today's SlackCast. Head over to PodSlacker dot com slash SlackCasts for the written summary, visual key moments, and an AI chat to dive even deeper into today's topic. Until next time — slack off smarter.

