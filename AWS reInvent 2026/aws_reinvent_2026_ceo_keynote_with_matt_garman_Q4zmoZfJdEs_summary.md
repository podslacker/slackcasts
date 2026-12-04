# YouTube Video Summary

**Source:** https://www.youtube.com/watch?v=Q4zmoZfJdEs  
**Video ID:** `Q4zmoZfJdEs`

---

## Overview

In this AWS re:Invent keynote, CEO Matt Garman argued that agents are becoming the heaviest users of cloud infrastructure, data and inference, and that systems designed around human traffic and human approvals won’t handle them well. Peter DeSantis introduced Amazon’s open-weight Ergo model, DuckDB co-creator Hannes Mühleisen explained why DuckDB is going distributed, and speakers from DoorDash, Allianz and OpenAI brought perspectives from physical delivery, regulated rollout and security. The most consequential announcement was AWS Greenlight: enforcing rules outside the agent is a better basis for granting autonomy than asking a model to follow instructions. For teams deciding what to put into production, the test is whether they can prove what an agent was allowed to do, who authorized it and what stopped it—not just whether it passed an evaluation.

## Highlights

### Agent traffic, capacity and hardware isolation

- **Agents change the peaks.** Garman said three times as many agent instances burst above 100 Gbps as instances in the general-purpose fleet. He contrasted an EC2 launch time of 30 seconds, which a person might accept, with agents expecting compute in milliseconds. [10:30]
- **Capacity is a deployment problem as well as a supply problem.** AWS pre-ships and validates server components so newly manufactured chips can go straight to prepared racks. Garman said AWS was installing an AI chip every 14 seconds and delivering tens of thousands of servers in a typical week. [13:05]
- **Nitro and zero operator access.** Garman said Nitro has been standard on every newly launched EC2 instance since 2018 and that its hardware isolation lets AWS attest that AWS operators and other tenants cannot access customer data on the server. [14:41]
- **Nitro Sandboxes.** Garman described them as recently launched and said they extend hardware isolation to EKS pods, ECS tasks and EC2 workloads, including agent sandboxes. [16:16]
- **Nitro V7.** AWS is rolling out the seventh-generation card. Garman cited up to 1.6 Tbps, four times V6 bandwidth, with 50% higher packet-rate performance and ten times the message-passing rate. [16:50]
- **NATO’s restricted workloads.** In a recorded segment, NATO described binding labels to data so its 32 nations can share it with a clearer understanding of how it will be used and where it goes. Its Protected Business Network is the public-cloud environment it uses for restricted workloads. [17:54]

### Graviton and ninth-generation EC2

- **Graviton adoption and savings.** Garman said more than 180,000 customers use Graviton, including over 98% of the top 1,000 EC2 customers. AWS estimated $4.9 billion in customer savings over the previous 12 months versus running the same workloads on other instances. [21:03]
- **Supabase migration.** Garman said one engineer moved PostgreSQL and API server workloads in less than a week; Supabase saw 28% better performance at 10% lower cost per instance. [22:37]
- **Ninth-generation C instances.** AWS said it was launching Graviton5 and Nitro V7 instances with up to 600 Gbps of networking. Garman pointed to bandwidth-heavy AI workloads as a fit. [22:37]
- **I9g.** AWS announced storage-focused instances with third-generation Nitro SSDs for databases, ETL and AI training. Garman made a real-time storage price-performance claim against major clouds but gave no workload or results in the narration. [23:08]
- **Ninth-generation high-memory instances.** AWS said it was releasing a family with up to 3 TB of RAM for uses including in-memory databases and key-value stores. The Z variant was originally built for AWS’s own chip-design team; the family name is unclear in the transcript. [23:39]
- **Meta’s Muse.** Garman said Muse, launched a few months earlier, uses tens of millions of Graviton cores for agent workflows. His point was that analytics, tool execution and compilation can make CPU capacity a constraint even when inference runs elsewhere. [24:41]

### NVIDIA and Trainium capacity

- **NVIDIA fleet expansion.** Garman said AWS plans to deploy another two million NVIDIA GPUs over the next two years. He cited Neura Robotics as a customer using AWS for both robot simulation and training and the data and business workloads alongside them. [26:19]
- **P7 Vera Rubin EC2 UltraServers.** Available today, according to Garman. AWS reported 2.5× inference performance and nearly 2× training performance versus GB300 UltraServers; the new systems use EFA and Nitro V7. [27:55]
- **P7 Rubin EC2 instances.** Also available today. Garman announced them alongside the UltraServers but did not give a separate performance figure for the individual instances. [27:55]
- **Trainium3 benchmark.** On SemiAnalysis’s public InferenceX benchmark with the open-weight GLM 5.3 model, Garman said Trainium3 UltraServers produced more than twice the tokens per dollar of GB300 at matched performance and interactivity. He said Trainium already powered most Bedrock customer usage. [28:59]
- **Trainium4 update.** Compared with Trainium3, AWS projects 10× FP4 compute, 5× memory bandwidth, 2× memory capacity and 2× power efficiency. AWS expects the UltraServers to start landing in production in the second half of 2027. [30:34]

### DoorDash: the first and last ten feet

- **From a landing page to operating at scale.** Tony Xu said the founders built PaloAltoDelivery.com in under 45 minutes in 2013 and took the first order by phone. He recalled $35,000 in early AWS credits and an AWS engineering team helping DoorDash keep up with instance demand around March 2020. [32:10]
- **DoorDash Air.** Xu identified Air as DoorDash’s drone program. His point was that getting the vehicle to its destination is only part of delivery: neither loading nor final handoff happens by itself. [34:51]
- **DoorDash Dot.** Xu described Dot as a delivery robot built to operate on roads, sidewalks and bike lanes. He recommended doing the physical job before writing software; DoorDash’s WeDash program has corporate staff make deliveries every quarter. [34:51]
- **Autonomous delivery platform.** DoorDash is building dispatch logic that uses existing merchant integrations to route an order to Dot, Air, a partner vehicle or a human Dasher. Xu invited companies building physical AI to work with DoorDash on the operational side as well as distribution. [36:30]
- **Simulation and release cadence.** DoorDash runs 5.5 million simulation scenarios against observed vehicle data. Xu said it cut regression spotting from two weeks to 2.5 days, allowing weekly software releases to its autonomous vehicles. He distinguished that progress from the unsolved work of handling weather, construction, battery outages and failed payments at scale. [38:39]

### DuckDB: one engine for local and distributed analytics

- **Why AWS wants a different query pattern.** Garman argued that dozens of parallel agent queries, followed by immediate follow-ups, favor low startup latency and cheap small queries. He cited DuckDB overtaking Spark in monthly PyPI downloads and said effective single-server compute had risen roughly 200× since 2010. [41:21]
- **DuckDB 2.0 agent mode.** Mühleisen said the last release ships with automatic agent detection, lower-token output, and progress and cost estimates that let an agent cancel before pulling, for example, a terabyte. DuckDB can query Parquet and CSV directly without a load step. [49:52]
- **DuckDB Scales.** Announced as open source and shipped as part of DuckDB, not as a fork or a separate engine. A single query can be split across machines running standard DuckDB and have its results recombined. Mühleisen said at least 95% of real-world queries run on less than 300 GB and the median reads 100 MB; he argued the costly tail justified distribution. [52:32]
- **DuckDB Labs at AWS.** Mühleisen said the team joined AWS a few months earlier and will continue to lead the open-source project from Amsterdam. [53:34]

### AWS analytics adopts DuckDB

- **A common SQL dialect.** Garman said AWS will integrate DuckDB SQL and the DuckDB engine across its analytics portfolio over the next year, starting with Athena. The aim is to run the same query on a laptop and across AWS analytics services. [54:36]
- **Amazon Athena powered by DuckDB.** AWS announced a fully managed Athena engine. On TPC-DS, Garman reported up to 2× the prior performance and up to 50% lower cost on queries of 100 GB or more. He also said Athena with DuckDB Scales can process tens of terabytes in seconds. [55:38]
- **DuckDB in Amazon EMR.** Native support is planned throughout the next year for customers running larger processing jobs in EMR. [56:43]
- **DuckDB in Amazon Redshift.** Direct warehouse integration is also planned throughout the next year. [56:43]
- **Graviton in AWS Glue.** AWS is bringing Graviton workers to Glue; Garman cited up to 30% faster performance and 30% lower cost versus x86-based workers. [57:16]
- **Redshift Serverless provisioning.** AWS said it is bringing “almost instant provisioning,” with SQL running within seconds and no networking or compute setup. [57:16]

### AWS Context: definitions an agent can reuse

- **AWS Context goes generally available.** Context ties terms such as *active customer* or *net revenue* to governed definitions, source tables, approved join keys and previously trusted queries. Agent findings and human corrections can feed back into the graph. AWS said graph creation and storage are free across its data and analytics services and S3 Tables. [61:56]
- **Snowflake support.** AWS said it was launching native support for including Snowflake data in Context graphs. It did not say whether the free terms for AWS data sources extend to Snowflake. [63:04]
- **Databricks support.** AWS also said it was launching native Databricks support, with more sources to follow through the rest of 2027. [63:04]
- **Amazon’s internal experiment.** Garman said Amazon had used an internal version for more than a year. Its graph had over nine million nodes and over one million dashboards and datasets, and powered millions of queries per day. In an internal comparison with and without the graph, agents answered accurately 40% more often with it. [63:37]
- **BBVA’s preview test.** For assessing applicant default risk, Garman said an agent went from 54% correct with raw data to 89% with BBVA’s definitions, policies and specialist information mapped in Context. After specialists fed back corrections, it was testing at up to 97%; the keynote did not present that as a production result. [64:08]
- **Code-repository support.** Coming “early next year,” Context will map relationships in code so development agents can reason about dependencies and how applications fit together. [65:42]

### Bedrock inference and Amazon’s Ergo model

- **Bedrock adoption and privacy.** Garman reported over 300,000 Bedrock customers and nearly 7× Fortune 500 usage versus a year earlier. He said model providers never see customer data and AWS operators cannot access it by default. [68:19]
- **Ergo on Bedrock.** DeSantis introduced Amazon’s open-weight reasoning model at 400 tokens per second on Trainium3, priced at $1 per million input tokens and $3 per million output tokens. He explicitly said the price was not a promotion. [71:32]
- **Ergo’s internal comparisons.** On private Amazon tasks withheld from training, DeSantis said Ergo outperformed the open-weight models tested but trailed the latest closed-weight models on capability. He reported 50% faster task completion at 10% lower cost than Kimi K3.1 Pro, and 3.5× faster at one-tenth the cost of Opus 5.5. [74:09]
- **Trainium3 SR.** AWS disclosed an instance pairing Trainium3 with a specialized SRAM-based chip that takes over token generation. DeSantis described one EFA scale-out network and one SDK for the two chips; AWS said it would add capacity in the new year. [80:32]
- **Ergo Turbo.** Available today as a limited preview. It is the same model running in a different Bedrock mode on Trainium3 and Trainium3 SR; AWS reported 2,200 tokens per second, more than 5× the standard mode. No Turbo price was given. [81:06]
- **Other models on Trainium3 SR.** AWS plans to optimize additional Amazon and partner models for the hardware; no models or dates were named. [81:37]
- **Ergo weights on Hugging Face.** Available immediately. AWS invited users to run or post-train the model on their own hardware and compare it on their own workloads. [83:11]
- **Ergo self-hosting containers.** Available today, according to DeSantis, with vLLM and SGLang support. [83:11]
- **Ergo on SageMaker.** Available for customization and hosting on AWS. No separate instance or hosting price was stated. [83:41]

### Bedrock Gateway: who spent what, and when to stop

- **Bedrock Gateway.** AWS said it was launching a gateway built into Bedrock. It connects to IAM or an identity provider such as Okta or Entra, attributes requests to people or applications, and can track end users if the application passes through their sign-in information. [86:51]
- **Budget enforcement.** AWS said the gateway checks dollar budgets for users, groups and applications before requests reach the model. For Bedrock inference, token spend appears within minutes by model, provider and IAM principal; customers can set alerts or stop spend across accounts. Garman discussed switching to a cheaper model as a customer need, but did not clearly confirm it as a launch capability. [87:55]
- **Models outside Bedrock.** AWS said the gateway will extend to self-hosted models on AWS and models in other clouds, with the aim of managing all inference from one place next year. [87:22]

### AgentCore, agent identity and audit attribution

- **Bedrock AgentCore adoption.** Garman said tens of thousands of customers use AgentCore, which provides runtime, memory, tool access and policies. He said customers deployed twice as many agents in the past three months as in the preceding nine months combined. [91:06]
- **“Trust in depth.”** Garman proposed four independent layers: scope access, know who authorized actions, bound behavior outside the model, and observe what happened. He used a 0.1% per-step error rate across 1,000 steps to illustrate why he expects only about 35% end-to-end success on a long run without effective controls. [92:10]
- **AWS IAM for agents.** AWS said it was launching cryptographically verifiable identities generated at runtime. They sit above existing IAM roles and policies, so permissions and attribution to a specific agent are separate; AWS said the credentials can authenticate to services outside AWS. [95:47]
- **CloudTrail with Agent Identity.** AWS said CloudTrail will capture tagged agent actions and show who authorized the agent and what it was authorized to do. The keynote did not say whether that visibility extends to non-AWS services. [97:22]

### Greenlight: enforcing rules outside the agent

- **AWS Greenlight.** AWS announced an automated-reasoning service that proposes rules from procedures, security policies and prior agent traces, checks how rules interact or conflict, and deploys them to a separate enforcement engine. Garman said later traces can be used to recommend refinements. No release stage was stated. [104:10]
- **Strands Box.** Released a couple of weeks before the keynote, the open-source sandbox keeps the agent harness separate from policy enforcement. Garman said Greenlight rules can be applied automatically to it. [105:45]
- **Delta Air Lines.** Delta is actively working with Greenlight on rebooking rules, including keeping a family on the same flight and preserving seat and baggage requirements. The keynote walked through a target experience, not a measured live outcome. [106:19]
- **ServiceNow integration.** ServiceNow is bringing Greenlight into its Superintelligence Control Tower governance platform for more than 500 enterprises. AWS cited Entergy, which serves more than three million electricity customers, as a use case for policy checks on outage interactions. [107:22]
- **Accenture rule packs.** Accenture is developing automated-reasoning services that translate client regulations, policies and procedures into Greenlight rule packs. [108:25]
- **Project C2.** Garman pointed to a project discussed at the previous night’s developer keynote that uses automated reasoning to validate properties of a codebase. He gave no release stage here. [109:28]

### Observability, audit evidence and AWS Quick

- **Amazon CloudWatch AI observability.** Garman described existing visibility into agent traces, tool calls and model interactions alongside latency, errors, token usage and quality scores, including workloads outside AWS. [109:58]
- **AWS Assurance.** AWS announced a service that collects and versions evidence about AWS configurations and agent access and maps it to more than 15 compliance frameworks and customers’ own requirements. Garman’s rationale: changing a model, prompt or tool can change agent behavior without a code change. [111:35]
- **AWS Marketplace.** Garman said more than 6,000 agents and tools were already listed. He contrasted buying them with building agents for an organization’s own processes. [112:40]
- **AWS Quick documents.** Announced the day before the keynote and described as now included: users can create and collaborate on documents without leaving Quick. [115:15]
- **AWS Quick spreadsheets.** Spreadsheet creation and collaboration were also described as now included. [115:15]
- **AWS Quick slides.** Users can create and collaborate on slides natively, including turning an idea they have already developed in Quick into a presentation. [115:15]
- **AWS Quick attendee offer.** AWS offered everyone attending re:Invent six months of Quick for free, claimable via the on-stage QR code. [115:45]

### Allianz: broad access without broad permissions

- **Cloud migration.** The Allianz COO said the AWS relationship began ten years earlier with a few workloads and expanded to customer portals and databases. She said 80% of Allianz now runs in the cloud and its core insurance platforms run on AWS. [118:58]
- **Deployment and training.** Allianz’s AI Run program reached more than 150,000 colleagues. The COO said Quick went from start to global launch in under four months and was being used by 100,000 colleagues, with access on by default. [121:03]
- **Reuse across countries.** A colleague in Portugal used Quick to turn a morning of research into a couple of minutes; by Friday, a colleague in Brazil was using the same agent. This was an example of reuse, not a company-wide productivity estimate. [121:33]
- **Controls before action.** Allianz uses Bedrock for models, agents and guardrails, and requires its own encryption keys, an approval step and an audit trail. The COO’s test was whether the team can say exactly what an agent is allowed to do and prove it to an auditor. [123:08]

### AWS Continuum and defensive security operations

- **Shorter response windows.** Garman contrasted 18,000 vulnerabilities logged across the industry in 2020 with roughly that many per month at the rate AWS was seeing. He cited one disclosure followed by an attempted attack within 90 seconds in AWS’s isolated MadPot monitoring environment. [126:21]
- **AWS Continuum.** Garman said the security service had gone generally available that October. He described it as using Anthropic and OpenAI models, AWS threat signals and customer deployment context to prioritize findings. AWS said its threat-detection network processes more than 200 billion requests per minute, but Garman did not name the benchmark behind the accuracy claim. [127:55]
- **Continuum code vulnerability discovery.** Introduced earlier in the year, according to Garman. The defensive workflow surfaces code findings and gives developers a mergeable fix. [131:08]
- **Continuum for software supply chain.** In preview. It screens images and libraries before they reach developers or agents, via a package-repository proxy or an IDE plugin, and blocks packages flagged as malicious. Garman said AWS’s detection engine contributed 82% of the malicious packages in the Open Source Security Foundation dataset. [133:19]
- **Continuum for agents.** In preview. It inventories running agents across AWS, Azure and Google Cloud, showing models, frameworks, tools, identities and the evidence behind classification. It flags potentially excessive permissions; on AWS it can also register agents and connect them with Greenlight and AWS governance tools. [134:53]
- **Continuum for threats.** In preview. AWS said it monitors live applications and recommends containment actions in minutes using IAM, infrastructure, configuration and business context. The keynote did not make clear which actions require approval. [135:57]
- **Continuum for penetration testing.** Garman said AWS was releasing this capability and described the intended defensive outcome as getting findings and fixes to developers between periodic security reviews. He did not specify a preview or general-availability label. [136:30]

### OpenAI on Bedrock and what comes next

- **JPMorgan Chase.** Sam Altman said the bank’s security team uses OpenAI models on Bedrock to find weaknesses in its own software. He gave no figures for findings, fixes or time saved. [138:34]
- **OpenAI as an AWS customer.** Altman confirmed an unquantified speedup for critical workloads moved to Graviton and said some agent-training runs were about 10× faster. He did not give a baseline configuration or say that the training improvement came from Graviton. [139:05]
- **OpenAI Daybreak and Continuum.** Garman and Altman discussed combining model findings with knowledge of what is actually running and exposed, so teams know which fixes to prioritize. They did not state a separate integration release stage. [140:38]
- **GPT-6 Cyber on Bedrock.** Altman said it was available starting today to eligible customers. He did not define eligibility. [141:41]
- **GPT-6.2 Cyber.** OpenAI plans to release it “soon,” with same-day Bedrock availability. Altman said same-day release on OpenAI and Bedrock is the goal for future cyber models, not a stated guarantee. [142:16]
- **AWS credits for eligible customers.** Altman announced up to $25 million in AWS credits for eligible AWS customers to use the cyber models on Bedrock. He directed interested attendees to the OpenAI booth without specifying an individual allocation. [142:16]
- **Joint forward-deployed engineering.** Garman cited a newly announced AWS–OpenAI offering. Altman said OpenAI, AWS and the customer’s team work together on the customer’s own code and deploy it in the customer’s AWS account. He characterized early results as promising without giving figures. [142:48]
- **Altman’s 2027 outlook.** Asked what might become practical in 2027, Altman predicted more use of models for complete applications, hard engineering and scientific work. Garman closed by directing builders to re:Invent sessions and workshops and inviting the AWS Heroes onstage. [143:54]

## Speakers, Guests and Customers

- **Matt Garman, CEO, AWS.** Hosted the keynote and linked AWS’s infrastructure, data, inference, agent controls and security announcements to the problem of moving agents into production. [02:40]
- **NATO, recorded customer segment.** Described using data labels to support sharing among 32 nations and running restricted workloads in its Protected Business Network. No measured migration or operating result was given. [17:54]
- **Supabase, customer cited by Garman.** One engineer moved PostgreSQL and API servers to Graviton in less than a week; Garman reported 28% better performance and 10% lower cost per instance. [22:37]
- **Meta, customer cited by Garman.** Garman said the live Muse service uses tens of millions of Graviton cores for agent workflows. [25:12]
- **Neura Robotics, customer cited by Garman.** Uses AWS for simulation and robot training alongside existing data and business workloads; no comparative figures were given. [26:19]
- **Prime Video, Amazon business cited by Garman.** Uses camera arrays and Trainium-hosted diffusion models to produce 360-degree NBA views. [30:02]
- **Tony Xu, co-founder and CEO, DoorDash.** Reported reducing regression detection from two weeks to 2.5 days with 5.5 million simulation scenarios, supporting weekly autonomous-vehicle software releases. He distinguished that release cadence from the harder work of scaling delivery operations. [31:40]
- **Hannes Mühleisen, DuckDB co-creator and DuckDB Labs founder.** Announced DuckDB Scales and said DuckDB sees more than 100 million downloads a month. He said the project remains open source after the Labs team joined AWS. [46:35]
- **Amazon, internal Context user.** Garman reported a year-plus deployment and a separate internal comparison in which agents using the graph gave accurate answers 40% more often than those without it. [63:37]
- **BBVA, AWS Context preview customer.** Garman cited an improvement from 54% to 89% correct on default-risk assessments and up to 97% in testing after specialist feedback. No production or test timeframe was stated. [64:08]
- **Peter DeSantis, Amazon.** Introduced Ergo, its managed price and open weights, and the Trainium3 SR design behind the limited Turbo preview. He distinguished Amazon’s internal task evaluations from public benchmarks. [70:59]
- **Delta Air Lines, Greenlight customer cited by Garman.** Working on automated rebooking rules; no live rollout or operational result was reported. [106:19]
- **ServiceNow, AWS partner.** Is bringing Greenlight to its Superintelligence Control Tower platform for more than 500 enterprises; the keynote did not give a deployment count. [107:22]
- **Entergy, ServiceNow customer cited by Garman.** A utility serving more than three million customers, cited for planned policy enforcement on outage interactions, not for a measured deployment result. [107:53]
- **Accenture, AWS partner.** Is developing Greenlight rule packs based on clients’ regulations, policies and procedures. [108:25]
- **Barbara Rosella (name unclear in transcript), COO, Allianz.** Said Quick reached global launch in under four months and had 100,000 users. Described the encryption, approval and audit requirements that sit behind broad employee access. [116:17]
- **Sam Altman, CEO, OpenAI.** Announced eligible Bedrock access to GPT-6 Cyber, plans for GPT-6.2 Cyber and up to $25 million in credits. Also cited some OpenAI agent-training runs at about 10× speed, without naming the baseline. [137:32]
- **JPMorgan Chase, customer cited by Altman.** Uses OpenAI security models on Bedrock to identify weaknesses in bank software. No effectiveness or remediation figures were reported. [138:34]

## Announcements

| Area / Product | Announcement | What it is | Status as stated | Why it matters and what to check |
| --- | --- | --- | --- | --- |
| EC2 isolation | Nitro Sandboxes [16:16] | Extends hardware isolation to EKS pods, ECS tasks and EC2 workloads. | Recently launched | Check workload and runtime support; regions and pricing not stated. |
| EC2 networking | Nitro V7 [16:50] | Card rated up to 1.6 Tbps, 4× V6, with 10× the message-passing rate. | Rolling out | Check which instances expose the improvements; regional rollout not stated. |
| EC2 compute | Ninth-generation C instances [22:37] | Graviton5 and Nitro V7, with up to 600 Gbps networking. | Launching today | Check which sizes reach 600 Gbps; prices and regions not stated. |
| EC2 storage | I9g [23:08] | Storage-focused instances using third-generation Nitro SSDs. | Announced; release stage not stated | Ask for I/O and cost figures against your current instance; prices and regions not stated. |
| EC2 memory | Ninth-generation high-memory instances [23:39] | Up to 3 TB of memory, with a Z variant built for chip design. | Releasing | Confirm family and SKU names, prices and regions. |
| NVIDIA capacity | Two million additional GPUs [26:49] | Planned fleet expansion over two years. | Planned | Fleet totals do not guarantee a reservation in your region; no allocation by region or customer was given. |
| EC2 GPU | P7 Vera Rubin EC2 UltraServers [27:55] | AWS reported 2.5× inference and nearly 2× training performance versus GB300 UltraServers. | Available today | Ask for benchmark settings, reservation terms, pricing and regions. |
| EC2 GPU | P7 Rubin EC2 instances [27:55] | Individual instances in the P7 series. | Available today | Ask for instance-level figures rather than the UltraServer comparison; prices and regions not stated. |
| AWS silicon | Trainium4 UltraServers [30:34] | AWS projects 10× FP4 compute and 5× memory bandwidth versus Trainium3. | Expected to start landing in production in the second half of 2027 | Production arrival is not the same as broad availability; prices and regions not given. |
| Open-source analytics | DuckDB 2.0 agent mode [49:52] | Detects agent use and adapts output, progress reporting and cost estimates. | Ships in the last release | Measure token savings and check whether existing parsers handle the changed output. |
| Open-source analytics | DuckDB Scales [52:32] | Runs a single DuckDB query across multiple machines without changing engines or SQL dialects. | Open source; ships as part of DuckDB | Check host requirements, failure handling and data movement before replacing a distributed engine. |
| AWS analytics | DuckDB SQL and engine across AWS [54:36] | A common query dialect and engine for AWS analytics services. | Integration over the next year | Ask how SQL compatibility and migrations will work service by service. |
| Athena | Amazon Athena powered by DuckDB [55:38] | Managed engine; AWS reported up to 2× performance and up to 50% lower cost for large queries. | Announced; release stage not stated | Re-run your own workload mix; prices, regions and access terms not stated. |
| EMR | Native DuckDB support [56:43] | Adds DuckDB to EMR processing workloads. | Coming throughout the next year | Check supported EMR deployments and versions; no price or region detail. |
| Redshift | DuckDB integration [56:43] | Adds DuckDB directly to the warehouse. | Coming throughout the next year | Ask which queries and SQL features will use it; no date, price or regions given. |
| AWS Glue | Graviton workers [57:16] | AWS cited up to 30% faster performance and 30% lower cost versus x86 workers. | Bringing to Glue; release stage not stated | Test dependencies and worker types; rates and regions not given. |
| Redshift Serverless | Almost instant provisioning [57:16] | SQL within seconds without network or compute setup. | Bringing to Redshift Serverless; release stage not stated | Test cold starts with your identity and network controls; rates and regions not given. |
| Business context | AWS Context [61:56] | Shared graph of definitions, relationships and feedback; free graph creation and storage for supported AWS data services and S3 Tables. | Generally available | Check indexing permissions and any adjacent compute charges; regions not stated. |
| AWS Context | Snowflake support [63:04] | Includes Snowflake data natively in a Context graph. | Launching today | Ask what is copied, how permissions propagate and whether the free terms apply; regions not stated. |
| AWS Context | Databricks support [63:04] | Includes Databricks data natively in a Context graph. | Launching today | Check catalog and permission support; pricing and regions not stated. |
| AWS Context | Code repositories [65:42] | Adds code and application dependencies to the graph. | Coming early next year | Ask which hosts and repository boundaries are supported; pricing not given. |
| Bedrock models | Ergo [71:32] | Open-weight model; AWS cited 400 tokens/sec at $1/M input and $3/M output tokens. | Announced; Bedrock release stage not stated | Benchmark quality, latency and cost per successful task; regions not stated. |
| AI accelerators | Trainium3 SR [80:32] | Pairs Trainium3 with an SRAM-based chip for token generation. | Capacity to scale out in the new year | Ask whether customers can provision it directly and at what rate; regions not stated. |
| Bedrock model serving | Ergo Turbo [81:06] | Same model at a reported 2,200 tokens/sec using Trainium3 and Trainium3 SR. | Available today as a limited preview | Ask for price, eligibility, concurrency and regional capacity. |
| Trainium3 SR | Additional model support [81:37] | AWS will optimize other Amazon and partner models for the hardware. | Planned | No models, dates, prices or regions stated. |
| Open weights | Ergo on Hugging Face [83:11] | Downloadable model weights for independent hosting or post-training. | Available immediately | Check the license and hardware requirements; neither was stated in the keynote. |
| Self-hosting | Ergo containers [83:11] | Containers for vLLM and SGLang. | Available today | Check tested hardware and versions; the keynote did not list them. |
| SageMaker | Ergo customization and hosting [83:41] | Managed AWS route to customize and host the model. | Available | Compare with self-hosting; hosting prices and regions not stated. |
| Inference governance | Bedrock Gateway [86:51] | Built-in request attribution, model access controls and pre-request budget enforcement. | Launching today | Test hard stops and spend-reporting delay; pricing and regions not stated. |
| Inference governance | Gateway support beyond Bedrock [87:22] | Extends management to self-hosted and other-cloud models. | Next year for managing all inference in one place | Ask whether attribution and budget enforcement carry over to each provider; pricing not given. |
| IAM | AWS IAM for agents [95:47] | Runtime-generated, verifiable identities sit on top of IAM roles and policies. | Launching today | Check credential lifetime, revocation, delegation and external integration; pricing and regions not given. |
| CloudTrail | Agent Identity attribution [97:22] | Captures tagged actions and who authorized the agent. | Now working with Agent Identity | Check event coverage and retention costs; no price or regional detail in the keynote. |
| Agent policy | AWS Greenlight [104:10] | Proposes and checks business rules and enforces them outside the agent harness. | Announced; release stage not stated | Ask which actions can bypass enforcement, what happens on failure, and what it costs; regions not stated. |
| Agent isolation | Strands Box [105:45] | Open-source sandbox with separate policy enforcement and Greenlight integration. | Released a couple of weeks ago | Check supported environments and the boundary between the sandbox and external services. |
| Agent governance | ServiceNow–Greenlight integration [107:22] | Brings Greenlight to Superintelligence Control Tower for more than 500 enterprises. | Bringing to the platform; release stage not stated | Check licensing, rollout and supported policies; prices and regions not stated. |
| Agent governance | Accenture Greenlight rule packs [108:25] | Services to turn client policies and regulations into reusable rules. | Developing | Ask which industries and jurisdictions are covered; timing and price not stated. |
| Code verification | Project C2 [109:28] | Uses automated reasoning to validate codebase properties. | Discussed at the prior developer keynote; release stage not stated | Ask which properties and languages it handles; no access terms or price given. |
| Compliance | AWS Assurance [111:35] | Collects and versions evidence and maps it to more than 15 compliance frameworks or custom requirements. | Announced; release stage not stated | Ask for framework list, evidence freshness, export and retention; prices and regions not given. |
| AWS Quick | Native documents [115:15] | Create and collaborate on documents inside Quick. | Announced yesterday; now included | Check export and access controls; no new pricing or regional detail given. |
| AWS Quick | Native spreadsheets [115:15] | Create and collaborate on spreadsheets inside Quick. | Announced yesterday; now included | Check compatibility with existing spreadsheets; no new pricing or regional detail given. |
| AWS Quick | Native slides [115:15] | Create and collaborate on slides inside Quick. | Announced yesterday; now included | Check export and template support; no new pricing or regional detail given. |
| AWS Quick | Six months free for re:Invent attendees [115:45] | Attendees can claim access using the event QR code. | Offered to everyone attending re:Invent | Check redemption deadline and post-offer billing; neither was stated. |
| Security | AWS Continuum [127:55] | Security service combining model analysis, AWS threat signals and customer context. | Generally available since October | Ask for the named benchmark, deployment coverage, pricing and regions. |
| Continuum | Code vulnerability discovery [131:08] | Flags code findings and offers mergeable fixes. | Brought to Continuum earlier this year | Check supported codebases, developer review flow and price; regions not stated. |
| Continuum | Software supply chain [133:19] | Screens images and libraries and blocks packages identified as malicious. | Preview | Check package ecosystem coverage and false positives; price, regions and access terms not stated. |
| Continuum | Agents [134:53] | Inventories agents and flags permission issues across AWS, Azure and Google Cloud. | Preview | Check what it can discover on each cloud and which controls are AWS-only; price and regions not given. |
| Continuum | Threats [135:57] | Monitors live applications and recommends containment actions in minutes. | Preview | Check what gets executed versus recommended, approval controls, pricing and regions. |
| Continuum | Penetration testing [136:30] | Ongoing defensive assessment that surfaces findings and fixes to developers. | Releasing; no preview or GA label stated | Ask about authorization, scope controls, reporting, pricing and regions. |
| AWS–OpenAI security | Daybreak and Continuum [140:38] | Combines model findings with deployment context for prioritization. | Working together; release stage not stated | Ask what access is included and how findings are ranked; pricing and regions not stated. |
| Bedrock security models | GPT-6 Cyber [141:41] | OpenAI security model offered on Bedrock to eligible customers. | Available starting today to eligible customers | Confirm eligibility, permitted use, pricing and regions. |
| Bedrock security models | GPT-6.2 Cyber [142:16] | Planned same-day availability on OpenAI and Bedrock. | Planned “soon” | Ask for the launch date, eligibility, pricing and regions. |
| AWS–OpenAI credits | Up to $25 million in AWS credits [142:16] | Credit offer for eligible AWS customers using the cyber models on Bedrock. | Will offer | Confirm per-customer amounts, application process, eligible usage and expiration. |
| AWS–OpenAI services | Joint forward-deployed engineering [142:48] | AWS, OpenAI and customer engineers deploy on the customer’s code and AWS account. | Newly announced; early teams underway | Ask for eligibility, fees, time to start and responsibility after handoff. |

*Status is as stated in the video and has not been checked against published release notes.*

## What Was Missing or Unclear

- **Greenlight’s guarantees need a boundary.** AWS described rules that agents cannot bypass, but did not explain coverage of external tools, behavior when the enforcement engine fails, or how teams establish that generated rules reflect the policy they intended.
- **Ergo’s economics are easier to quote than reproduce.** The keynote gave token prices and private task comparisons with Kimi K3.1 Pro and Opus 5.5, but not a reproducible task set, concurrency conditions or a price for Turbo.
- **Analytics performance was mostly best case.** Athena’s “up to” 2× speed and 50% lower cost came from TPC-DS and large queries. The keynote did not show tail latencies, mixed concurrency or compatibility results from migrating real Athena workloads.
- **Context’s strongest customer result was still a test.** BBVA’s 54% → 89% → up to 97% sequence was useful, but there was no sample size, test timeframe or breakdown of errors that remained.
- **Continuum’s accuracy comparison lacked a named benchmark.** AWS said it scored above other offerings without reporting the benchmark name or false-positive and false-negative rates. Several modules were previews, and threat-response approval behavior was unclear.
- **Access terms could change the buying decision.** The keynote did not specify GPT-6 Cyber eligibility, how the $25 million credit offer is divided, or which regions receive Ergo Turbo and the new EC2 capacity.

## Key Takeaways

- **Load-test for the agent, not the person.** Use Garman’s 100 Gbps burst example and the parallel query pattern to test cold starts, concurrency and tail latency before buying more steady-state capacity.
- **Split analytics by query size before changing engines.** Try DuckDB locally and compare it with Athena on short, bursty requests; keep a separate test for large joins and scans, the costly tail that DuckDB Scales is meant to handle.
- **Settle business definitions before tuning prompts.** Build a small Context graph around a disputed metric such as *active customer*, then measure correct answers, SQL retries and query cost against raw-schema access.
- **Score models per successful task.** Ergo’s $1/$3 token prices and 400 tokens per second are useful inputs, but compare end-to-end completion, retries and tool calls on your own tasks before switching. Evaluate Turbo separately once its price and access are clear.
- **Exercise the budget stop before rollout.** In Bedrock Gateway, test application and end-user attribution, then exceed a test budget and verify exactly what stops, how quickly spend is reflected and what still runs.
- **Separate identity, enforcement and evidence.** Use IAM for agents to identify the actor, a control outside the model to stop prohibited actions, and CloudTrail or Assurance to retain evidence. Don’t count approval of a prompt as approval of everything the agent can do.
- **Use DoorDash’s regression loop as a rollout model.** Collect observed failures, replay them before release and track time to detect regressions. The actionable DoorDash result was the cut from two weeks to 2.5 days, not the size of the simulation suite on its own.
- **Adopt defensive security features in stages.** Start with findings, agent inventory and permission review. For the Continuum previews, measure signal quality and confirm approval and rollback behavior before authorizing changes to live services.

## Questions to Follow Up

1. Which tool calls does Greenlight mediate, what happens if its enforcement engine is unavailable, and how can auditors distinguish an allowed action from one that was never checked?
2. Does Bedrock Gateway enforce the same user and application budgets on self-hosted and other-cloud models? How does it handle in-flight requests when a budget is reached?
3. Under what prompt lengths, output lengths and concurrency did Ergo and Turbo reach 400 and 2,200 tokens per second, and what will Turbo cost?
4. How does AWS Context preserve Snowflake or Databricks permissions, approve shared corrections, and roll back a bad definition? Which charges sit outside free graph creation and storage?
5. What benchmark supports the Continuum accuracy claim, and what authorization, approval and rollback controls apply in live environments?
6. Who qualifies for GPT-6 Cyber and the credit offer, how much can one customer receive, and what does the joint engineering engagement require from the customer team?

## Notable Quotes

- “Demos are really easy, and scaling is incredibly hard.” Tony Xu [39:14]
- “We didn’t design for agents. We designed for people who were impatient and wanted to get going immediately.” Hannes Mühleisen [49:19]
- “What really matters is the time it takes the model to execute your task and the cost it takes the model to complete your tasks.” Peter DeSantis [75:45]
- “First, what exactly is it allowed to do? And second, can we prove it to an auditor?” Barbara Rosella (name unclear in transcript) [123:08]
- “A prompt is not a control, but a policy is.” Barbara Rosella (name unclear in transcript) [123:42]

---

## Podcast Script

**MIKE:** Welcome to Episode 22 of SlackCasts by PodSlacker — where AI does the watching so you can do the listening. If you want a richer experience with today's episode, visit PodSlacker dot com slash SlackCasts — you'll find a written summary, key frame moments from the video, and an interactive AI chat to explore the topic as deep as you like. Now let's get into it.

**MIKE:** AWS chief executive Matt Garman built his re:Invent keynote around a claim: agents are becoming the heaviest users of systems designed for people. DoorDash chief executive Tony Xu talked about the physical work software leaves behind, and DuckDB co-creator Hannes Mühleisen explained why an engine built for one machine is going distributed.

**JORDAN:** The DuckDB story tells you why the infrastructure discussion matters: the same workload can look very different when an agent fires off dozens of queries instead of waiting for one dashboard. But accommodating that demand doesn't tell you whether to let the agent act on the results.

**MIKE:** That's why I'd put AWS Greenlight ahead of the new capacity and even Amazon's Ergo model, which Peter DeSantis introduced. Greenlight was announced without a release stage, but the idea is consequential: put the rules in an enforcement engine outside the agent harness.

**JORDAN:** That's the announcement I'd follow, not the one I'd put straight into a procurement plan. If Greenlight can show who authorized an action and whether the action actually passed a policy check, that tells me something a model evaluation can't.

**MIKE:** Garman started with Amazon Elastic Compute Cloud, or EC2. He said three times as many agent instances burst above a hundred gigabits per second as instances in the general-purpose fleet, and contrasted a thirty-second EC2 launch a human might accept with the milliseconds agents expect.

**JORDAN:** Notice that's three times as many instances crossing a threshold, not three times the average traffic. I'd use the hundred-gigabit example to justify measuring burst concurrency and tail latency, not to size a fleet from the keynote.

**MIKE:** On capacity, AWS pre-ships server components and gets racks wired and validated before the chips are ready. Garman said AWS was installing an AI chip every fourteen seconds and delivering tens of thousands of servers in a typical week.

**JORDAN:** The pre-validation is the useful detail there, because it cuts the time between getting a chip and putting it to work. A chip every fourteen seconds is still a fleet statistic, though, not a promise that my region has capacity when my reservation comes up.

**MIKE:** Garman said the AWS Nitro System has been standard on newly launched EC2 instances since twenty eighteen. He said its hardware isolation lets AWS attest that its operators and other tenants can't access customer data on the server, and that the recently launched Nitro Sandboxes extend hardware isolation to Amazon Elastic Kubernetes Service pods, Amazon Elastic Container Service tasks and EC2 workloads.

**JORDAN:** For an agent sandbox, I'd check which runtimes get that isolation and where the boundary ends. Nitro's zero operator access claim is about data on the server. It doesn't tell me what a tool call is allowed to send elsewhere.

**MIKE:** AWS is also rolling out the seventh-generation Nitro card, Nitro V Seven. Garman cited up to one point six terabits per second, four times the sixth generation's bandwidth, plus fifty percent higher packet-rate performance and ten times the message-passing rate. In a recorded segment, NATO described running restricted workloads in its public-cloud Protected Business Network and binding labels to data so its thirty-two nations can see how shared data is meant to be used and where it goes.

**JORDAN:** NATO's labels address a different problem from Nitro's isolation, and neither is a substitute for the other. That segment described an operating environment, not a sandbox demo, but gave no measured migration or operating result.

**MIKE:** Garman said more than a hundred and eighty thousand customers use AWS Graviton, including more than ninety-eight percent of the top thousand EC2 customers. AWS estimated four point nine billion dollars in customer savings over the previous twelve months compared with running the same workloads on other instances.

**JORDAN:** That four point nine billion is AWS's estimate against a counterfactual. And the ninety-eight percent tells me those customers use Graviton somewhere, not what fraction of their fleets they've moved.

**MIKE:** Supabase was the more concrete migration example. According to Garman, one engineer moved PostgreSQL and API servers to Graviton in less than a week, and Supabase saw twenty-eight percent better performance at ten percent lower cost per instance. AWS also said it was launching ninth-generation EC2 C instances that day, pairing Graviton Five and Nitro V Seven for up to six hundred gigabits per second of networking.

**JORDAN:** Supabase gives me a reason to test that migration, not a reason to budget for the same gains. On the C instances, I'd ask which sizes reach six hundred gigabits and compare that with where my workload actually saturates.

**MIKE:** AWS announced the storage-focused Amazon EC2 I Nine G instances with third-generation Nitro solid-state drives for databases, extract-transform-load jobs and AI training. No release stage was stated, and Garman claimed leading real-time storage price-performance across major clouds without narrating the workload or results. AWS also said it was releasing ninth-generation high-memory instances with up to three terabytes of RAM; the Z variant started as a design for AWS's chip team.

**JORDAN:** Those are separate buying decisions. I'd want an I Nine G I/O profile before trusting the storage comparison, and I'd confirm the high-memory family and exact sizes before planning around three terabytes, because the family name wasn't clear in the keynote.

**MIKE:** Garman's agent example was Meta's live Muse service, which he said uses tens of millions of Graviton cores for agent workflows. He pointed to analytics, tool execution and Java compilation as work that still needs a CPU even if inference is running elsewhere.

**JORDAN:** That's the useful part of the Muse example for a smaller team. Measure how much time the agent spends waiting on a query or a compile before paying to make generation faster.

**MIKE:** On accelerators, Garman said AWS plans to deploy another two million NVIDIA graphics processors over two years. He cited Neura Robotics as already running robot simulation and training on AWS alongside its data and business workloads.

**JORDAN:** Neura Robotics is a use case for keeping those workloads together, but we didn't get comparison numbers from it. And two million planned GPUs doesn't answer how much capacity is reservable by a particular customer or in a particular region.

**MIKE:** Garman said both Amazon EC2 P Seven Vera Rubin UltraServers and P Seven Rubin EC2 instances were available that day. The UltraServers use Elastic Fabric Adapter networking and Nitro V Seven, and AWS reported two and a half times the inference performance and nearly twice the training performance of its G B Three Hundred UltraServers.

**JORDAN:** The performance comparison is for the UltraServers, not the individual P Seven instances. I'd ask for instance-level results, plus the benchmark settings, regional capacity, prices and reservation terms, before treating either as a drop-in replacement.

**MIKE:** Garman contrasted that with an AWS result on SemiAnalysis's public Inference X benchmark. Using the open-weight G L M Five Point Three model, he said Trainium Three UltraServers delivered more than twice the tokens per dollar of G B Three Hundred at matched performance and interactivity. He also said Trainium powers most Amazon Bedrock customer usage and cited Prime Video's use of camera arrays and Trainium-hosted diffusion models to produce three-hundred-and-sixty-degree NBA views.

**JORDAN:** Inference X gives you a named workload and comparison to examine, which is more than we got for some of the other claims. The Prime Video example shows a different use in practice, but there was no cost or latency comparison for that workflow.

**MIKE:** For AWS Trainium Four, the projections versus Trainium Three were ten times the four-bit floating-point compute, five times the memory bandwidth, twice the memory capacity and twice the power efficiency. Garman said AWS expects those UltraServers to start landing in production in the second half of twenty twenty-seven.

**JORDAN:** Starting to land in production isn't broad availability. And I'd separate the tenfold four-bit compute projection from the question of how much faster or cheaper my particular model would be.

**MIKE:** DoorDash's Tony Xu went back to twenty thirteen, when the founders made their Palo Alto Delivery landing page in under forty-five minutes. The first order came in by phone, and Xu picked it up and delivered it himself. He recalled thirty-five thousand dollars in early AWS credits and AWS engineers helping when DoorDash struggled to keep up with instance demand around March twenty twenty.

**JORDAN:** The phone order matters more to his autonomy argument than the startup credits do. Xu got to see the whole job, from taking the order to carrying the food to the door, rather than optimizing only the part that shows up on a route map.

**MIKE:** Xu called that the first and last ten feet. DoorDash Air is the drone program, and DoorDash Dot is a delivery robot designed for roads, sidewalks and bike lanes, but neither makes loading and final handoff disappear. DoorDash's WeDash program has corporate employees make deliveries every quarter so they see those details themselves.

**JORDAN:** That's a good test for a robotics demo. If Dot reaches the address but the order can't get to the customer's door, the vehicle met a navigation objective and the delivery still failed.

**MIKE:** DoorDash is building an autonomous delivery platform on top of the integrations merchants already use. Its dispatch logic is meant to choose among Dot, Air, a partner vehicle and a human Dasher. Xu invited physical AI partners to work with DoorDash on operations as well as distribution.

**JORDAN:** Keeping a human Dasher in that choice is telling. My read is that the dispatch platform is about picking the right means for an order, not making the autonomous option win every time; Xu didn't give a broad rollout figure for the platform.

**MIKE:** Xu said DoorDash runs five and a half million simulation scenarios against data observed from its vehicles. He reported that regression spotting dropped from two weeks to two and a half days, enough to support weekly software releases to those vehicles. He separated that result from the still-unsolved scaling work around extreme weather, construction, battery outages and failed payments.

**JORDAN:** That's a live release process with a reported engineering result, not proof of autonomous delivery at scale. I'd borrow the observed-data replay loop and measure the time to spot a regression, rather than treating five and a half million as a target.

**MIKE:** Back on data, Garman said an agent can issue dozens of parallel queries and immediately follow up. He argued that favors low startup latency and cheap small queries, cited DuckDB overtaking Spark in monthly Python Package Index downloads, and put effective single-server compute at roughly two hundred times its twenty ten level.

**JORDAN:** The query pattern is a better argument than the download chart. Python Package Index downloads don't establish that agents are displacing Spark in production, but they give you a reason to look at DuckDB for short, bursty work.

**MIKE:** Mühleisen said DuckDB gets more than a hundred million downloads a month and that its latest release, DuckDB Two Point Oh, ships with agent mode. It detects agent use, formats output to consume fewer tokens and reports progress and estimated cost so an agent can cancel before pulling, say, a terabyte. Agents can also query Parquet and C S V directly without a load step.

**JORDAN:** I'd measure the token savings and check whether any existing parser depends on the human-readable output. The terabyte example is also a reason to check that cancellation actually works for the query you're running, not just that the estimate appears.

**MIKE:** Then Mühleisen announced DuckDB Scales. One query is split across machines running standard DuckDB and the results are recombined; it ships as open source in DuckDB itself, not as a fork or a separate engine. He said at least ninety-five percent of real-world queries touch less than three hundred gigabytes, and the median reads a hundred megabytes.

**JORDAN:** His argument was that the small tail by query count can be a large tail by cost. I'd test Scales on that tail and ask what happens when a worker fails, what the hosts need, and how much data crosses the network during a big join.

**MIKE:** Mühleisen also said the DuckDB Labs team had joined AWS a few months earlier. He said the same team would keep leading the open-source project from Amsterdam, while AWS would give it reach into more workloads.

**JORDAN:** That's worth separating from AWS's service roadmap. Scales shipping with DuckDB doesn't mean every managed AWS service is already running that engine, and it doesn't settle what each service will expose.

**MIKE:** Garman said AWS plans to integrate both DuckDB SQL and the DuckDB engine across its analytics portfolio over the next year, starting with Amazon Athena. Amazon Athena powered by DuckDB was announced as a fully managed engine, but the keynote didn't state a release stage.

**JORDAN:** I'd take one laptop query with the SQL features and data formats I depend on and check it against the managed engine when I can get access. A common dialect is the goal; identical behavior across the portfolio wasn't demonstrated.

**MIKE:** On the T P C D S benchmark, Garman reported up to twice the prior Athena performance and up to fifty percent lower cost for queries of a hundred gigabytes or more. He also said Athena with DuckDB Scales could process tens of terabytes in seconds.

**JORDAN:** The phrase “up to” is doing work there, and the hundred-gigabyte threshold matters. I'd keep a separate benchmark for short parallel requests and look at tail latency under mixed concurrency, rather than infer either from the big-scan numbers.

**MIKE:** Native DuckDB support in Amazon E M R and direct integration into Amazon Redshift are both planned throughout the next year. E M R was pitched for bigger processing jobs, Redshift for running DuckDB directly in the warehouse.

**JORDAN:** I'd ask which E M R versions get it and which Redshift queries use it. Until there's a service-by-service compatibility picture, the laptop-to-cloud portability pitch isn't a migration schedule.

**MIKE:** AWS also said it was bringing Graviton workers to AWS Glue, with up to thirty percent faster performance and thirty percent lower cost than x eighty-six workers. And it said it was bringing almost instant provisioning to Amazon Redshift Serverless, with SQL running in seconds and no network or compute setup. It gave no release stage for either.

**JORDAN:** For Glue, I'd check dependency compatibility and test the worker types I actually need. For Redshift Serverless, I'd time a cold start with my identity and network controls in place, not just an empty environment.

**MIKE:** The next data announcement, AWS Context, did go generally available. Garman used active customer and net revenue as examples: the graph connects a business term to a governed definition, source tables, valid join keys and previously trusted queries. Agent findings and human corrections can feed back into the graph, and AWS said graph creation and storage are free for supported AWS data and analytics services and Amazon S Three Tables.

**JORDAN:** That would address a failure faster SQL can't fix: a query can run perfectly against the wrong definition of active customer. But a correction that gets shared across agents needs an owner and a rollback path, because one bad correction can be shared just as widely.

**MIKE:** AWS said native Snowflake and Databricks support was launching that day, with more sources to follow through the rest of twenty twenty-seven. It also said code-repository support would come early the next year, mapping code relationships and application dependencies for development agents.

**JORDAN:** I wouldn't assume the free AWS-source terms cover Snowflake or Databricks. I'd ask what gets indexed or copied, how permissions follow it, and which repository hosts and boundaries the later code support will respect.

**MIKE:** Amazon had been running an internal version for more than a year, Garman said. Its graph had over nine million nodes and more than a million dashboards and datasets, powering millions of queries a day. In a separate internal comparison, agents answered accurately forty percent more often with the graph than without it.

**JORDAN:** That's a relative improvement, not a forty-percentage-point gain. The internal usage figures tell us it was operating at scale, but they don't tell us the starting accuracy or whether the comparison generalizes to a different data estate.

**MIKE:** Garman's other example was BBVA, a Context preview customer testing applicant default-risk assessments. According to him, the agent went from fifty-four percent correct on raw data to eighty-nine percent after BBVA mapped its definitions, policies and specialist knowledge. After expert corrections fed back into the graph, it was testing at up to ninety-seven percent.

**JORDAN:** That's a preview test, not a production underwriting result. I'd want the sample size, the test period, whether the final score used fresh cases, and what kinds of errors remained at ninety-seven percent.

**MIKE:** For inference, Garman put Amazon Bedrock at over three hundred thousand customers and said Fortune Five Hundred usage was nearly seven times what it was a year earlier. His privacy claim was that model providers never see customer data and AWS operators can't access it by default.

**JORDAN:** I'd want to know exactly what “by default” means for the Bedrock deployment I'm reviewing. It isn't the same wording as the Nitro claim about technical isolation on a server, and I'd document the boundaries separately.

**MIKE:** DeSantis then introduced Amazon's open-weight reasoning model, Ergo, at a reported four hundred tokens per second on Trainium Three in Bedrock. The announced price was one dollar per million input tokens and three dollars per million output tokens, explicitly not a promotion. The keynote didn't state a release stage for standard Ergo on Bedrock.

**JORDAN:** The sticker price is useful, but I'd pay more attention to cost per successful task. Four hundred tokens per second doesn't tell me how many tokens it takes to finish a job or how many retries I'll need.

**MIKE:** DeSantis used private Amazon tasks that he said were held out of training. On those tests, Ergo beat the open-weight models Amazon tried but trailed the latest closed-weight models on capability. He reported fifty percent faster completion at ten percent lower cost than Kimi K Three Point One Pro, and three and a half times faster at one-tenth the cost of Opus Five Point Five.

**JORDAN:** Amazon's holdback approach is more useful to me than a raw token-rate comparison, but we can't reproduce those private tasks. I'd want to see whether the lower cost survives on work that needs the extra capability DeSantis said the top closed models still have.

**MIKE:** DeSantis also disclosed the AWS Trainium Three S R instance. Trainium Three handles compute-heavy prefill, while a specialized chip using on-chip static memory takes over token generation, with one Elastic Fabric Adapter scale-out network and one software development kit across the pair. AWS said it would add capacity in the new year.

**JORDAN:** So the hardware is aimed at the decode bottleneck, not necessarily the whole task. I'd want time to first token and end-to-end latency alongside generation throughput, and I'd ask whether customers can provision Trainium Three S R directly.

**MIKE:** Ergo Turbo is that same model in a different Bedrock serving mode, using Trainium Three and Trainium Three S R. AWS reported twenty-two hundred tokens per second, more than five times standard mode, and said Turbo was available that day as a limited preview. AWS plans to optimize more of its own and partner models for the hardware, but named no models or dates.

**JORDAN:** Limited preview is the operative phrase, and there was no Turbo price. Until we know concurrency, prompt and output lengths, and regional capacity, twenty-two hundred tokens per second isn't a production sizing number.

**MIKE:** There were firmer availability statements outside Bedrock. Ergo weights were available immediately on Hugging Face for running or post-training on your own hardware. DeSantis said self-hosting containers for v L L M and S G Lang were available that day, and Ergo was also available for customization and hosting on Amazon SageMaker.

**JORDAN:** That gives teams a way to run their own evaluation without waiting on Turbo access. I'd check the weights license and tested hardware for the containers, then compare the real operating cost with SageMaker hosting, for which no price was given.

**MIKE:** Garman's answer to runaway inference costs was Amazon Bedrock Gateway, described as launching that day and built into Bedrock. It connects to AWS Identity and Access Management or an identity provider such as Okta or Entra and attributes requests to a person or application. It can attribute end-user activity too, if the application passes through sign-in information.

**JORDAN:** That last condition is crucial for a shared application. I'd send two users through the same app and see whether Bedrock Gateway can distinguish them, rather than assume their usage won't all land on the application's identity.

**MIKE:** AWS said the gateway can control model access and check dollar budgets for users, groups and applications before a request reaches the model. For Bedrock inference, spend appears within minutes by model, provider and IAM principal, and budgets can alert or stop spend across accounts. Garman mentioned falling back to a cheaper model as something customers want, not as a clearly confirmed launch feature.

**JORDAN:** I'd deliberately hit a small test budget and see what happens to requests already in flight. Spend reporting within minutes and a pre-request stop are two separate promises; I'd verify both before relying on the gateway as a hard cap.

**MIKE:** AWS said Gateway support would extend to self-hosted models on AWS and models in other clouds, with the aim of managing all inference from one place the following year. Garman didn't spell out how the controls would carry across those providers.

**JORDAN:** That's where I'd ask for a provider-by-provider answer. Routing a self-hosted model through Bedrock Gateway doesn't on its own establish that end-user attribution or dollar caps work the same way as they do for Bedrock inference.

**MIKE:** On the agent side, Garman said tens of thousands of customers use Amazon Bedrock AgentCore for runtime, memory, tool access and policies. He said customers deployed twice as many agents in the preceding three months as in the nine months before that combined.

**JORDAN:** That's deployment momentum, not a count of long-running production agents. AgentCore adoption tells me people are trying the platform, not which actions they're prepared to let it take without review.

**MIKE:** Garman called his answer trust in depth: scope access, know who authorized the action, bound behavior outside the model, and observe what happened. He illustrated the need with a zero point one percent per-step error rate over a thousand steps, which he said leaves roughly thirty-five percent end-to-end success.

**JORDAN:** That's a useful illustration if errors are independent and any single error means the run fails. It isn't an observed AgentCore success rate, and in a real workflow I'd distinguish a recoverable mistake from an irreversible action.

**MIKE:** AWS said it was launching AWS IAM for agents that day. It generates cryptographically verifiable identities at runtime on top of existing IAM roles and policies, separating permission from attribution to a specific agent. AWS said those credentials can authenticate outside AWS, and that AWS CloudTrail now works with Agent Identity to capture tagged actions, who authorized them and what the agent was authorized to do.

**JORDAN:** An identity that travels outside AWS isn't the same as a CloudTrail record that follows it there. I'd check external event coverage, credential lifetime and revocation, and whether delegation preserves the original authorizer.

**MIKE:** Greenlight handles the bound part. Garman said it can propose rules from procedures, security policies and prior agent traces, then use automated reasoning to check how those rules interact or conflict. It deploys the rules to a separate enforcement engine, and later traces can suggest refinements. AWS announced the service without stating a release stage.

**JORDAN:** Proving something about a set of rules is not the same as proving those are the rules the business meant. I'd want policy owners to review Greenlight's proposals and see examples of what gets allowed, what gets denied and what never reaches the enforcement engine.

**MIKE:** One place AWS said those rules can run is Strands Box, the open-source sandbox released a couple of weeks before the keynote. The agent harness runs inside the sandbox, separate from the built-in policy engine, and Garman said Greenlight rules can be applied automatically.

**JORDAN:** Strands Box makes the separation concrete. The next question is which external tool calls are always mediated, and whether an action is rejected when the enforcement engine is unavailable.

**MIKE:** Delta Air Lines is actively working with Greenlight on rebooking. Garman walked through the target experience for a family of four: everybody on the same flight, the required seating arrangements preserved and paid bags transferred.

**JORDAN:** That's a walkthrough, not a measured live outcome at Delta. I'd like to see what it does when no available itinerary satisfies all those constraints, because safely declining a rebooking matters as much as finding one.

**MIKE:** Garman said ServiceNow is bringing Greenlight into its Superintelligence Control Tower for more than five hundred enterprises, without giving a release stage or a deployment count. The example was Entergy, which serves more than three million electricity customers and wants policy checks on outage interactions. AWS didn't report a live result there.

**JORDAN:** Entergy's customer count gives you the stakes, not the scope of a rollout. I'd ask ServiceNow which policies the integration covers, what it costs and how it records decisions during an outage.

**MIKE:** Accenture is developing Greenlight rule packs that turn client regulations, policies and procedures into rules. Garman also pointed back to Project C Two from the previous night's developer keynote, which uses automated reasoning to validate properties of a codebase. There was no release stage for Project C Two.

**JORDAN:** I'd ask Accenture who keeps those rule packs current when a policy changes and who signs off for each jurisdiction. For Project C Two, I'd want to know which code properties and languages it can verify before drawing a parallel with Greenlight's runtime controls.

**MIKE:** For the observe layer, Garman described existing Amazon CloudWatch AI observability. It brings traces, tool calls and model interactions together with latency, errors, token usage and quality scores, including for workloads outside AWS.

**JORDAN:** Those traces can explain a bad response, but I'd still look for a record of the authorization and policy decision. A CloudWatch tool-call trace and an audit trail showing why the call was allowed answer different questions.

**MIKE:** AWS also announced AWS Assurance, with no release stage stated. Garman said it collects and versions evidence about AWS configurations and agent access and maps it to more than fifteen compliance frameworks or to customer requirements. His argument was that a model, prompt or tool change can alter behavior without a code change.

**JORDAN:** That's a reason to version evidence, but framework mapping isn't itself an audit finding. I'd ask Assurance how fresh the evidence is, how long it stays available, and whether you can export exactly what was true when an action happened.

**MIKE:** Garman said AWS Marketplace already lists more than six thousand agents and tools, and contrasted buying those with building for your own business processes. Then he turned to AWS Quick: native document and spreadsheet creation and collaboration had been announced the day before and were described as now included.

**JORDAN:** The Marketplace count doesn't tell me which agents come with adequate controls. And with Quick documents and spreadsheets moving into the same workspace as agent-generated research, I'd check access inheritance, export and compatibility with existing files.

**MIKE:** Native slides were also described as now included in AWS Quick, so users can turn an idea they've developed there into a presentation and collaborate on it. AWS offered re:Invent attendees six months of Quick free through the onstage scan code.

**JORDAN:** The six months was an attendee offer, not a general free tier. I'd check the redemption deadline, post-offer billing and whether Quick slides can use the templates and export formats a team already depends on.

**MIKE:** The Allianz chief operating officer said the AWS relationship began ten years earlier with a few workloads, then expanded to customer portals and databases. She said eighty percent of Allianz now runs in the cloud and that its core insurance platforms run on AWS.

**JORDAN:** Those are different claims: eighty percent in the cloud doesn't mean eighty percent on AWS. What matters to the AI rollout is that Allianz already had operating experience with core systems and with the controls that go around them.

**MIKE:** Allianz's AI Run training program reached more than a hundred and fifty thousand colleagues, and the chief operating officer said Quick went from start to global launch in under four months. It was on by default and being used by a hundred thousand colleagues. One person in Portugal reportedly turned a morning's research into a couple of minutes, and by Friday a colleague in Brazil was using the same agent.

**JORDAN:** The hundred thousand is the scale of an actual rollout. The Portugal-to-Brazil story shows reuse, but it doesn't make a couple of minutes the average research time or quantify a company-wide productivity gain.

**MIKE:** Allianz uses Bedrock behind that common entry point for models, agents and guardrails. The chief operating officer said Allianz requires its own encryption keys, an approval step and an audit trail. Her test was whether the team could say exactly what an agent was allowed to do and prove it to an auditor.

**JORDAN:** That's the best distinction in her segment: broad employee access didn't mean broad agent permissions. The Allianz rollout gives that argument more weight than a demo, though we didn't get a breakdown of what approvals are required for each kind of action.

**MIKE:** Garman opened the security section by contrasting eighteen thousand vulnerabilities logged across the industry in twenty twenty with roughly that many per month at the rate AWS said it was seeing. He cited an attempted attack within ninety seconds of one disclosure in AWS's isolated MadPot monitoring environment.

**JORDAN:** Ninety seconds is one observation, not a typical response window, and it was an attempt, not a reported breach. It does explain why Garman spent more time on defensive triage than on waiting for a periodic review.

**MIKE:** AWS Continuum, which Garman said went generally available that October, combines Anthropic and OpenAI models with AWS threat signals and customer deployment context to prioritize findings. He said the threat-detection network processes more than two hundred billion requests per minute and claimed Continuum had outscored other offerings for accuracy, without naming the benchmark. Code vulnerability discovery had been added earlier in the year and surfaces findings with a mergeable fix.

**JORDAN:** Request volume doesn't establish accuracy. I'd measure false positives, missed findings and developer acceptance of those fixes before treating Continuum's accuracy claim as a reason to change the review process.

**MIKE:** Continuum for software supply chain was announced in preview. It screens images and libraries through a package-repository proxy or an IDE plugin and blocks packages flagged as malicious. Garman said AWS's detection engine contributed eighty-two percent of the malicious packages in the Open Source Security Foundation dataset.

**JORDAN:** That's a contribution share, not an eighty-two percent detection rate. I'd check ecosystem coverage and how teams review an incorrect block before relying on the preview in a build pipeline.

**MIKE:** Continuum for agents is also in preview. AWS said it inventories running agents across AWS, Microsoft Azure and Google Cloud, showing models, frameworks, tools, identities and classification evidence, and flags potentially excessive permissions. For agents on AWS, it can go further with registration and connections to Greenlight and AWS governance tools.

**JORDAN:** Cross-cloud inventory and cross-cloud control are not the same promise. I'd start with a read-only inventory, check what the preview misses in each cloud and verify the permission findings before enabling any governance integration.

**MIKE:** Continuum for threats is in preview too, with AWS describing monitoring of live applications and recommended containment actions in minutes, informed by IAM, infrastructure, configuration and business context. Garman also said AWS was releasing Continuum for penetration testing to surface defensive findings and fixes between periodic reviews, without specifying preview or general availability.

**JORDAN:** For the threats preview, I'd ask what is merely recommended, what can change live state, who approves it and how to roll it back. For the testing capability, I wouldn't infer availability or authorization from the stage wording; I'd ask about access, scope controls and reporting.

**MIKE:** OpenAI chief executive Sam Altman said JPMorgan Chase's security team uses OpenAI models on Bedrock to find weaknesses in its own software. As an AWS customer, OpenAI also saw an unquantified speedup moving some critical workloads to Graviton, and Altman separately said some agent-training runs were about ten times faster.

**JORDAN:** Neither example came with enough detail to put in a business case. JPMorgan Chase was described as using the models, not showing a demo, but there were no finding or remediation figures; and Altman didn't give the training baseline or attribute the tenfold speedup to Graviton.

**MIKE:** Garman and Altman also discussed OpenAI Daybreak working with AWS Continuum. They described using what is running and exposed to decide which model-flagged findings to fix first, but didn't state an integration release stage.

**JORDAN:** That's a useful distinction between severity on paper and priority in a deployment. I'd ask how the Daybreak and Continuum combination handles incomplete inventory and what access is actually included, rather than assume the integration is available.

**MIKE:** Altman said OpenAI GPT Six Cyber was available on Bedrock starting that day to eligible customers. OpenAI plans GPT Six Point Two Cyber soon, with same-day Bedrock availability. He described same-day releases on OpenAI and Bedrock as the goal for future cyber models, not a guarantee.

**JORDAN:** Eligible is doing a lot of work in that first announcement. I'd confirm who qualifies, permitted defensive uses, price and regions, and treat “soon” for GPT Six Point Two Cyber as a plan rather than a date.

**MIKE:** Altman said OpenAI would offer up to twenty-five million dollars in AWS credits to eligible AWS customers using the cyber models on Bedrock, and directed interested attendees to the OpenAI booth. Separately, the newly announced joint forward-deployed engineering offering has AWS, OpenAI and the customer's engineers work on the customer's code and deploy it in the customer's AWS account.

**JORDAN:** Up to twenty-five million is the announced offer, not an allocation to one customer. The joint engineering effort had early teams underway but no quantified outcomes, so I'd ask about fees, staffing on the customer side and who operates the result after handoff.

**MIKE:** Asked about twenty twenty-seven, Altman predicted more use of models for complete applications, hard engineering and scientific work. Garman closed by pointing builders to re:Invent sessions and workshops and bringing the AWS Heroes onstage.

**JORDAN:** I heard Altman's twenty twenty-seven comments as a forecast, not a release roadmap. The more useful evidence for a team making decisions now came from the guest stories, once you separate actual operations from previews and target experiences.

**MIKE:** On the operations side, NATO described restricted workloads in its Protected Business Network, Supabase described a completed Graviton migration through Garman, and Meta's Muse was presented as live. Neura Robotics was cited for current simulation and training use, and Prime Video for its Trainium-backed NBA views, without comparative results for either.

**JORDAN:** Of those, Supabase is the one that gave me a concrete migration result to test against. DoorDash's two-and-a-half-day regression figure and Allianz's hundred thousand Quick users are also useful because they measure different things: a release process and adoption, not generalized autonomy.

**MIKE:** On the test and rollout side, Amazon's Context graph was in internal use but its forty percent figure came from a separate experiment, and BBVA's result was a preview test. Delta was working toward the rebooking experience, ServiceNow was bringing Greenlight to its platform, Entergy was the planned outage use case, and Accenture was developing rule packs.

**JORDAN:** That keeps BBVA's up-to-ninety-seven percent from turning into a production result, and ServiceNow's five hundred enterprises from turning into an installation count. Likewise, DeSantis gave us prices and internal Ergo comparisons, not a customer production result on Turbo, and Mühleisen gave us a shipping open-source feature, not a measured customer migration to Scales.

**MIKE:** The biggest evidence gaps, for me, are Greenlight's external enforcement boundary, the missing Continuum benchmark and the conditions behind Ergo's rates. Athena had a named benchmark, but not migration compatibility or mixed-concurrency results. BBVA had percentages without a sample size, timeframe or breakdown of the remaining errors.

**JORDAN:** And several of those gaps change the buying decision, not just the evaluation. We didn't get Turbo's price or regional capacity, availability by region for the new EC2 capacity, or the eligibility and per-customer amounts for the GPT Six Cyber credit offer.

**MIKE:** My first next step would be a workload test: replay agent bursts and cold starts, split small DuckDB queries from the large joins you'd try in Athena, and build one Context graph around a disputed metric like active customer. Then I'd ask how it preserves Snowflake or Databricks permissions, who approves shared corrections, how you roll one back and what charges sit outside free graph creation and storage.

**JORDAN:** I'd bring the same discipline to Ergo: measure cost per successful task, counting retries and tool calls, and ask what prompt lengths, output lengths and concurrency produced four hundred and twenty-two hundred tokens per second. Then I'd force a Bedrock Gateway budget stop, check in-flight requests and get a provider-by-provider answer on whether self-hosted and other-cloud models honor the same user and application caps.

**MIKE:** My takeaway from DoorDash is to replay observed failures before expanding autonomy, and my takeaway from Allianz is to make the approval and audit requirements explicit before enabling actions. For Continuum, I'd start with findings and inventory, ask for the named benchmark and verify live authorization, approval and rollback controls. For GPT Six Cyber, I'd ask who qualifies, how much credit one customer can receive and what the joint engineering team needs from us.

**JORDAN:** My final test is whether IAM for agents, Greenlight and CloudTrail can give three distinct answers: who acted, which rule stopped or allowed the action, and what evidence is retained. Ask which tool calls Greenlight mediates, what happens when enforcement is unavailable and how an auditor distinguishes an allowed action from one that was never checked. Until I can answer those, I wouldn't grant broader autonomy on the strength of an evaluation score.

**MIKE:** That's a wrap on today's SlackCast. Head over to PodSlacker dot com slash SlackCasts for the written summary, visual key moments, and an AI chat to dive even deeper into today's topic. Until next time — slack off smarter.

