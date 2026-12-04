# AWS re:Invent 2026 - CEO Keynote with Matt Garman

**Source:** https://www.youtube.com/watch?v=Q4zmoZfJdEs  
**Video ID:** `Q4zmoZfJdEs`

---

## Overview

AWS CEO Matt Garman used his re:Invent 2026 keynote to argue that agents are becoming the busiest users of compute, data and software, and that infrastructure designed around human traffic and human approvals won’t be enough. Tony Xu, Hannes Mühleisen, Peter DeSantis, Allianz COO Barbara Karuth-Zelle and Sam Altman illustrated different parts of that argument, from DoorDash’s vehicle simulation loop to open-weight inference and governance in a regulated enterprise. The most consequential announcement was AWS Greenlight: rather than asking a model to obey a prompt, it puts rule enforcement outside the agent’s harness. For teams deciding what to put into production, that is worth testing before a faster model, because it could change which actions an agent is allowed to take without human approval.

## Highlights

### Agents as infrastructure users

- **Production blockers.** Garman said customers want to build their own agents but are holding back over privacy, cybersecurity, unpredictable costs and whether agents will behave as expected on critical work. [06:18]
- **Bursts matter more than averages.** Garman contrasted a 30-second EC2 launch that a person might accept with agents expecting compute in milliseconds. He said three times as many agent instances burst above 100 Gbps as instances in AWS’s general-purpose fleet. [10:20] [10:50]
- **Capacity logistics.** AWS pre-ships and wires server components so newly fabricated chips can go straight into prepared racks at data centers. Garman said AWS installs an AI chip every 14 seconds and delivers tens of thousands of servers in a typical week. [13:23] [13:55]

### Nitro isolation and network capacity

- **Nitro and zero operator access.** Garman said Nitro has been standard on every EC2 instance AWS has launched since 2018. He described zero operator access as a technical property of Nitro isolation that AWS can attest to, rather than an employee access policy. [14:56] [15:26]
- **Nitro Sandboxes.** Garman described the feature as recently launched and said it brings hardware isolation to pods, tasks and EC2 workloads, including agent sandboxes that need EC2-native performance. [16:30]
- **Nitro V7.** AWS said it was rolling out its seventh-generation card, with up to 1.6 Tbps of bandwidth, four times V6. Garman also cited 50% higher packet-per-second performance and a tenfold increase in message-passing rate. [17:02] [17:33]
- **NATO’s data-sharing model.** NATO described binding labels to data so its 32 member nations can see how shared information is used and where it goes. Its Protected Business Network is the public-cloud environment it uses for restricted workloads. [18:05] [18:35] [19:07]

### Graviton, NVIDIA and Trainium

- **Graviton adoption and savings.** Garman put adoption at over 180,000 customers, including more than 98% of the top 1,000 EC2 customers. AWS estimated that Graviton saved customers $4.9 billion over the previous 12 months versus running the same workloads on other instances. [21:10] [22:14]
- **Supabase migration.** Garman said one engineer moved the PostgreSQL and API-server workloads to Graviton in under a week, with 28% better performance and 10% lower cost per instance. [22:14]
- **Ninth-generation C instances.** Garman said AWS was launching the Graviton5 and Nitro V7 instances, with up to 600 Gbps of networking. [22:47]
- **I9g instances.** AWS announced ninth-generation storage instances using third-generation Nitro SSDs for workloads such as databases, ETL and training. Garman claimed the best real-time storage price-performance among major cloud providers, without giving a comparison figure. [23:17]
- **Ninth-generation memory-focused instances.** Garman said AWS was releasing instances with up to 3 TB of memory. He described the Z version as originally built for AWS’s chip teams and co-designed with electronic design automation software partners; the family name is unclear in the transcript. [23:17] [23:48]
- **Meta’s Muse.** Garman said the agent, launched a few months earlier, uses tens of millions of Graviton cores for its workflows. [24:49]
- **NVIDIA fleet expansion.** Garman said AWS plans to deploy 2 million more NVIDIA GPUs over the next two years. [26:57]
- **P7 Vera Rubin EC2 UltraServers.** Available today. AWS claimed 2.5× the inference performance and nearly 2× the training performance of GB300 UltraServers, with EFA networking on Nitro V7. [27:28] [27:59]
- **P7 Rubin EC2 instances.** Also available today. Garman gave the comparison against GB300 for the UltraServers, not separately for these instances. [27:59]
- **Trainium3.** On SemiAnalysis’s InferenceX benchmark, Garman said Trainium3 UltraServers delivered more than twice the tokens per dollar of GB300 on GLM 5.3 at matched performance and interactivity. He also said Trainium powers most Bedrock usage and that 80% of Fortune 100 companies use Trainium-powered models through Bedrock. [29:02] [29:33] [30:04]
- **Trainium4.** Announced the previous year; AWS now expects UltraServers to start landing in production in the second half of 2027. Garman projected 10× the FP4 compute, 5× the memory bandwidth, 2× the memory capacity and 2× the power efficiency of Trainium3. [30:34] [31:06]

### DoorDash’s physical AI lessons

- **Start with the first and last ten feet.** Tony Xu said an autonomous vehicle can navigate a route without solving who loads it or where the package should go. Under WeDash, corporate employees make deliveries every quarter to keep those operational details visible to the people building the system. [35:21] [35:52]
- **Dispatch is a separate system.** DoorDash’s autonomous delivery platform uses existing merchant integrations to assign orders to a DoorDash Dot, DoorDash Air, a partner vehicle or a human Dasher. Xu invited physical AI builders to work with DoorDash on the operational side, not just the vehicle. [36:55]
- **Use simulation to shorten the release loop.** Xu said DoorDash runs 5.5 million scenarios against observed vehicle data. Regression detection fell from two weeks to two and a half days, letting DoorDash ship vehicle software weekly. [38:30]
- **A good demo does not settle scaling.** Xu cited battery outages, road construction, payment failures, porch steps, high-rises and extreme weather as problems the scaled delivery system still has to handle. [39:01] [39:33]

### DuckDB and AWS analytics

- **A different analytics load.** Garman described agents issuing dozens of parallel requests and following up immediately. He pointed to DuckDB overtaking Spark in monthly PyPI downloads as a signal, not a direct measurement of production agent usage. [41:45] [43:51]
- **DuckDB 2.0 agent mode.** Already shipped in DuckDB’s latest release, Mühleisen said. It detects agent use, switches to lower-token output and changes how it reports progress and estimated costs so a caller can cancel an unexpectedly large query. [49:42] [50:15]
- **DuckDB Scales.** Announced as open source and said to ship as part of DuckDB. It splits one query across machines running the same engine and reassembles the results without a separate SQL dialect. Mühleisen said at least 95% of real-world queries read less than 300 GB, with a median of 100 MB; his case for distribution was the small share of expensive jobs. [51:17] [52:18] [53:20]
- **DuckDB across AWS.** Garman said AWS plans to make DuckDB and its SQL dialect common across its storage and analytics services, with integrations appearing over the next year. Mühleisen said DuckDB Labs joined AWS a few months earlier and would keep leading the open-source project from Amsterdam. [53:52] [54:55]
- **Amazon Athena powered by DuckDB.** Announced onstage, with no formal release tier stated. AWS reported up to 2× the speed of the prior Athena on TPC-DS and up to 50% lower costs for large queries, such as those of 100 GB or more. Garman said Athena can process tens of terabytes in seconds with DuckDB Scales. [55:26] [55:56] [56:27]
- **DuckDB in Amazon EMR.** Native support is planned over the next year. [56:27]
- **DuckDB in Amazon Redshift.** Direct warehouse integration is planned as part of the same rollout. [56:58]
- **Graviton in AWS Glue.** AWS announced Graviton workers and claimed up to 30% faster performance and 30% lower cost versus x86-based workers. [56:58]
- **Redshift Serverless provisioning.** AWS announced near-instant provisioning: Garman said users can run SQL within seconds without setting up networking or configuring compute. [57:29]

### AWS Context and shared business definitions

- **AWS Context.** Generally available. Context maps business terms to governed metric definitions, source tables, valid joins and previously trusted queries. Human corrections and agent discoveries can feed back into the graph. Garman said creating and storing a graph across AWS analytics services and S3 Tables is free. [61:05] [62:07] [62:37]
- **Snowflake support.** AWS said it was launching native inclusion of Snowflake data in Context graphs. [63:08]
- **Databricks support.** AWS said it was also launching native inclusion of Databricks data, with additional sources planned through the rest of 2027. [63:08]
- **Amazon’s internal test.** Garman said Amazon’s internal graph had run for more than a year, with over 9 million nodes and over a million dashboards and datasets. In an internal search experiment, agents gave accurate answers 40% more often with the graph than without it. [63:41] [64:13]
- **BBVA’s preview test.** Garman said an agent assessing applicant default risk went from 54% correct using raw data to 89% with Context and BBVA’s definitions. After specialists corrected mistakes and fed them back into the graph, results were testing as high as 97%. [64:13] [64:44]
- **Code repository support.** Coming early next year. AWS said Context will help development agents understand application structure and dependencies across repositories. [65:50]

### Bedrock, Ergo and inference cost controls

- **Bedrock adoption and privacy.** Garman cited more than 300,000 Bedrock customers and nearly sevenfold growth in Fortune 500 usage over a year. He said customer data does not leave the VPC or go to model providers, and AWS operators cannot access it by default. [67:52] [68:22] [68:52]
- **Ergo.** Peter DeSantis announced Amazon’s open-weight reasoning model. He said standard Bedrock serving on Trainium3 reaches 400 tokens per second at $1 per million input tokens and $3 per million output tokens; he explicitly said this was not promotional pricing. [71:25] [75:07] [82:53]
- **Ergo’s task comparisons.** On Amazon’s private holdback evaluations, DeSantis said Ergo was 50% faster and 10% cheaper per task than Kimi K3.1 Pro, and 3.5× faster at one-tenth the cost of Claude Opus 5.5. He also said it fell short of the latest closed-weight models on capability. [74:36] [76:09] [76:41]
- **Trainium3 SR.** The new instance uses a specialized SRAM chip to take on token generation while Trainium3 handles compute-intensive prefill. The two share EFA and one SDK; broader capacity is planned for the new year. [80:15] [80:46] [81:49]
- **Ergo Turbo.** Available today as a limited preview. It is the same model in a different Bedrock serving mode, not a new set of weights; DeSantis cited 2,200 tokens per second. [81:17]
- **Ergo weights on Hugging Face.** Available immediately. [83:26]
- **Ergo self-hosting containers.** DeSantis said containers for vLLM and SGLang were available today for customers to run on their own hardware. [83:26]
- **Ergo on Amazon SageMaker.** Available for customers to customize and host on AWS. [83:26]
- **Bedrock Gateway.** AWS said it was launching a gateway built into Bedrock. It can use IAM, Okta or Entra to attribute requests to a person or application, enforce dollar budgets before a request reaches a model, and alert or stop spend. AWS described managing inference across Bedrock, self-hosted models and other clouds from one place as a next-year outcome. [86:31] [87:04] [87:34] [88:04]
- **Customer montage.** Daedalus Labs described a persistent agent VM that boots in under 50 milliseconds. A forecasting customer reported inference within 20 milliseconds and more than 30% lower forecasting error; the transcript does not give a clear comparison baseline. [89:04] [89:35] [90:08]

### AgentCore, identity and audit evidence

- **AgentCore adoption.** AWS said tens of thousands of customers use Bedrock AgentCore, which includes runtime, memory and tool-access components. Garman said customers deployed twice as many agents in the prior three months as in the preceding nine months combined. [91:10] [91:41]
- **Trust in depth.** Garman used a 0.1% error rate over 1,000 loops to illustrate why good step-level reliability can still give only about 35% end-to-end success in his example. His four layers were scope, know, bound and observe. [92:44] [93:46]
- **AWS IAM for agents.** AWS said it was launching dynamically generated, cryptographically verifiable identities on top of existing IAM roles and policies. Garman said the credentials use industry standards so agents can also authenticate to services outside AWS. [95:50] [96:21] [96:53]
- **CloudTrail with Agent Identity.** Garman said the integration records which agent acted, who authorized it and what it was authorized to do, rather than leaving auditors with only a shared human or application identity. [96:53] [97:25]
- **CloudWatch AI observability.** Garman described existing monitoring for agent traces, tool calls and model interactions across AWS, on-premises and other clouds, with latency, errors, token usage and quality scores in one place. [109:52] [110:24]
- **AWS Assurance.** Announced onstage. It scans AWS environments, collects and versions evidence about agent configuration and reach, and maps evidence to more than 15 compliance frameworks as well as customer-defined frameworks. [111:27] [112:00]

### Greenlight and rules outside the model

- **AWS Greenlight.** Announced onstage. Greenlight recommends rules from operating procedures, policies and past traces, checks for conflicts, and deploys enforcement outside the agent harness at a gateway or sandbox. It can recommend changes based on subsequent traces. [104:10] [104:42] [105:15] [106:15]
- **Strands Box.** AWS said this open-source sandbox was released a couple of weeks earlier. Its separate enforcement engine can apply Greenlight rules without giving the agent access to modify them. [105:45]
- **Delta Air Lines.** Garman said Delta was actively working with Greenlight on rebooking constraints, such as keeping a family together and carrying over paid baggage. The keynote did not report a live deployment or an outcome. [106:47]
- **ServiceNow integration.** Garman said ServiceNow was bringing Greenlight to more than 500 enterprises through Superintelligence Control Tower. [107:17]
- **Entergy.** AWS cited the utility, which serves more than 3 million electricity customers, as a use case for governing agent interactions during outages. Garman described the intended benefit, not a measured result. [107:50]
- **Accenture rule packs.** Accenture is developing services that turn customer regulations, policies and procedures into Greenlight rule packs. [108:20]
- **Project C2.** Garman referred to a project discussed at the previous night’s developer keynote that uses automated reasoning to validate properties of a customer’s codebase. [109:21]

### AWS Quick and Allianz’s rollout

- **AWS Marketplace.** Garman put its existing catalog at more than 6,000 agents and tools, distinguishing agents customers build themselves from those they buy. [112:32]
- **AWS Quick documents.** Announced the previous day and now included natively in Quick for creation and collaboration. [115:06]
- **AWS Quick spreadsheets.** Now included natively, so users can stay in Quick to create or collaborate on them. [115:06]
- **AWS Quick slides.** Also now included natively for creation and collaboration. [115:06]
- **Six months of Quick.** Garman offered re:Invent attendees six months of access for free, redeemable via the event QR code. [115:37]
- **Allianz adoption.** Karuth-Zelle said Allianz reached global launch in under four months and that 100,000 colleagues use Quick. Its separate AI Run training program has reached more than 150,000 colleagues. [120:58] [122:32]
- **Allianz governance.** The insurer gives staff access by default through one entry point, with Bedrock behind it. Karuth-Zelle said agents need demonstrable permissions before acting and described Allianz’s own encryption keys, an approval step and an audit trail as non-negotiable. [121:59] [123:02] [124:07]

### Continuum and the security release slate

- **Threat-response clock.** Garman contrasted 18,000 vulnerabilities logged across the industry in all of 2020 with roughly that many per month at current rates. He said one AWS MadPot honeypot saw an attempted exploit within 90 seconds of disclosure. [126:14] [126:46] [127:17]
- **AWS Continuum.** Garman described the existing security service as combining restricted-model access, AWS threat signals and customer context to prioritize findings. AWS said its detection network processes more than 200 billion requests per minute and claimed a top score for finding accuracy on an unnamed industry benchmark. [127:49] [128:52] [129:55]
- **Continuum code vulnerability discovery.** Introduced earlier in the year, according to Garman. Its remediation output is a mergeable pull request. [130:59]
- **Continuum for software supply chain.** Announced in preview. It screens images and libraries before they reach developers or agents, using a package repository proxy or an IDE plugin, and can block packages flagged as malicious. [133:02] [133:32] [134:02]
- **Continuum for agents.** Announced in preview. It inventories agents across AWS, Azure and Google Cloud, shows the evidence behind its classifications and flags permissions broader than expected. On AWS it can also register agents and connect to Greenlight and governance tools. [134:34] [135:06] [135:37]
- **Continuum for threats.** Announced in preview. AWS said it monitors live applications and can recommend containment actions in minutes using IAM, infrastructure configuration and business context. [136:08] [136:40]
- **Continuum for penetration testing.** Garman said AWS was releasing a continuous testing feature intended to surface newly introduced exposures and fixes to developers. No formal release tier was given. [136:40] [137:11]

### OpenAI on Bedrock and the 2027 outlook

- **Prioritization with deployment context.** Altman said OpenAI’s Daybreak models and Continuum are complementary: two findings can have similar severity on paper, while the application actually exposed in production should get attention first. [141:14]
- **GPT-6 Cyber.** Altman said it was available in Bedrock starting today for eligible customers. [141:45]
- **GPT-6.2 Cyber.** Planned for release “soon,” with same-day availability on OpenAI and Bedrock. Altman said same-day release is the goal for future OpenAI cyber models as well. [142:16]
- **Cyber model credits.** Altman said OpenAI and AWS would offer up to $25 million in AWS credits for eligible AWS customers to use the cyber models in Bedrock. No per-customer amount was stated. [142:16]
- **Joint forward-deployed engineering.** Garman referred to a newly announced offering in which OpenAI engineers, AWS engineers and a customer’s own team work on the customer’s code and deploy to its AWS account. Altman reported promising early work, with no quantified result. [142:48] [143:18]
- **2027 outlook.** Altman predicted that the next class of models would make substantial engineering and scientific work possible for much smaller teams. He framed this as an expectation, not a release schedule. Garman closed by directing attendees to hands-on sessions, workshops and AWS Heroes. [144:55] [147:26]

## Speakers, Guests and Customers

- **Matt Garman, CEO, AWS.** Framed the keynote around the production constraints of agents and presented the infrastructure, analytics, inference, governance and security announcements. [02:40]
- **NATO, featured customer.** Described a data-labeling standard for sharing information among 32 nations and its use of the Protected Business Network for restricted workloads. It did not provide a quantified migration result. [18:05]
- **Supabase, customer cited by Garman.** One engineer migrated PostgreSQL and API workloads to Graviton in under a week; AWS reported 28% better performance and 10% lower cost per instance. [22:14]
- **Meta, customer cited by Garman.** AWS said the recently launched Muse uses tens of millions of Graviton cores for agent workflows. [24:49]
- **NEURA Robotics, customer cited by Garman.** Uses AWS to run simulation and training alongside existing data and business workloads. No fleet or model result was quantified. [25:54]
- **Tony Xu, co-founder and CEO, DoorDash.** Traced the company from a landing page built in under 45 minutes to its autonomous delivery platform. Reported that 5.5 million simulation scenarios cut regression spotting from two weeks to two and a half days, supporting weekly vehicle software releases. [31:40]
- **Hannes Mühleisen, DuckDB co-creator and DuckDB Labs founder.** Reported more than 100 million monthly DuckDB downloads and explained why the distributed Scales feature keeps the same engine and SQL dialect. [46:31]
- **Amazon, internal Context user.** An internal graph running for more than a year gave agents accurate answers 40% more often in a search experiment than they gave without it, according to AWS. [63:41]
- **BBVA, Context preview customer.** For applicant default-risk assessment, AWS reported 54% correct on raw data, 89% with Context and tests reaching 97% after specialist feedback. These were preview results. [64:13]
- **Peter DeSantis, AWS.** Presented Ergo’s open weights, its $1/$3 per million input/output token pricing on Bedrock, and the limited preview of Ergo Turbo at a claimed 2,200 tokens per second. [70:53]
- **Daedalus Labs, featured customer.** Described a persistent agent VM that boots in under 50 milliseconds. The montage did not give a comparison baseline or a latency distribution. [89:04]
- **Delta Air Lines, Greenlight collaborator.** Working on enforcing passenger and baggage constraints for rebooking. No live operational result was reported. [106:47]
- **ServiceNow, Greenlight partner.** Integrating Greenlight into Superintelligence Control Tower to bring it to more than 500 enterprises, according to AWS. [107:17]
- **Entergy, utility cited by AWS.** Serves more than 3 million electricity customers; AWS described using Greenlight through ServiceNow for planned governance of outage interactions. [107:50]
- **Accenture, Greenlight partner.** Developing rule packs from customers’ regulations, procedures and policies. No delivery date was stated. [108:20]
- **Barbara Karuth-Zelle, COO, Allianz.** Said about 80% of Allianz runs in the cloud, with core insurance platforms on AWS. Reported a global Quick launch in under four months, 100,000 colleagues using Quick and more than 150,000 reached by AI Run training. [116:07]
- **Sam Altman, CEO, OpenAI.** Announced Bedrock cyber model availability, credits and a same-day release goal. Said some OpenAI agent-training workloads ran about 10× faster, without giving a detailed baseline. [137:41]
- **JPMorgan Chase, customer cited by Altman.** Its security team uses OpenAI cyber models on Bedrock to find weaknesses in the bank’s software. Altman did not give a deployment count or measured outcome. [138:42]

## Announcements

| Area / Product | Announcement | What it is | Status as stated | Why it matters and what to check |
| --- | --- | --- | --- | --- |
| Nitro | Nitro V7 [17:02] | Up to 1.6 Tbps, 4× V6 bandwidth; AWS cited 50% higher packet rate and 10× message-passing rate. | Rolling out | Verify support on the instance and in the region you need; regional rollout and pricing were not stated. [17:02] |
| EC2 | Ninth-generation C instances [22:47] | Graviton5 and Nitro V7 with up to 600 Gbps of networking. | Launching today | Test burst throughput on the intended size; prices and regions were not stated. [22:47] |
| EC2 | I9g instances [23:17] | Storage-focused instances with third-generation Nitro SSDs. | Announced; not stated | Ask for workload-level IOPS and throughput comparisons, prices and regions. [23:17] |
| EC2 | Ninth-generation memory-focused instances [23:17] | Up to 3 TB of memory; the Z version was built for chip design workloads. | Releasing | Confirm the exact family and size names, EDA results, prices and regions. [23:17] |
| NVIDIA capacity | 2 million additional GPUs [26:57] | Planned AWS fleet expansion over two years. | Planned over the next two years | Fleet count is not a reservation; ask about allocation and regional capacity. Pricing was not stated. [26:57] |
| EC2 GPU | P7 Vera Rubin UltraServers [27:28] | AWS cited 2.5× inference and nearly 2× training performance versus GB300 UltraServers. | Available today | Get the comparison configuration, price and regional capacity. [27:28] |
| EC2 GPU | P7 Rubin instances [27:59] | Vera Rubin EC2 instances separate from the UltraServer offering. | Available today | Ask for instance-level comparisons, prices and regions. [27:59] |
| Trainium | Trainium4 UltraServer update [30:34] | AWS projects 10× FP4 compute, 5× bandwidth and 2× memory capacity versus Trainium3. | Expected to start landing in production in the second half of 2027 | Ask when customer capacity follows production deployment; pricing and regions were not stated. [30:34] |
| DuckDB | DuckDB Scales [52:18] | Distributed execution for one DuckDB query using the same engine and dialect. | Open source; ships as part of DuckDB | Check the release version, execution environment and failure behavior; no version or rollout date was stated. [52:18] |
| AWS analytics | DuckDB engine and SQL standardization [54:55] | Common engine and dialect across AWS storage and analytics services. | Integrations planned over the next year | Inventory dialect differences and ask for a service-by-service sequence; no full schedule was given. [54:55] |
| Athena | Athena powered by DuckDB [55:26] | AWS reported up to 2× TPC-DS speed and up to 50% lower cost on large queries. | Announced; not stated | Replay your own queries; pricing terms, regions and release tier were not stated. [55:26] |
| EMR | Native DuckDB support [56:27] | Adds DuckDB to large data-processing clusters. | Planned over the next year | Ask how it will coexist with Spark and which deployment types and regions get it first. [56:27] |
| Redshift | DuckDB integration [56:58] | Brings DuckDB into the Redshift warehouse. | Planned over the next year | Ask which operations use DuckDB and how SQL compatibility is handled; pricing and regions were not stated. [56:58] |
| AWS Glue | Graviton workers [56:58] | AWS claimed up to 30% faster performance and 30% lower cost versus x86 workers. | Announced; not stated | Test jobs with native dependencies; exact worker rates, regions and release tier were not stated. [56:58] |
| Redshift Serverless | Near-instant provisioning [57:29] | AWS said SQL can run within seconds with no networking or compute setup. | Announced; not stated | Measure cold-start latency for your workload; regions, pricing and release tier were not stated. [57:29] |
| AWS Context | General availability and free graph creation/storage [62:07] | A shared semantic graph, free to create and store across AWS analytics services and S3 Tables. | Generally available | Confirm what indexing, querying and connectors cost beyond the stated free scope; regions were not stated. [62:07] |
| AWS Context | Snowflake support [63:08] | Native inclusion of Snowflake data in Context graphs. | Launching today | Check permissions, what is indexed and connector pricing and regions. [63:08] |
| AWS Context | Databricks support [63:08] | Native inclusion of Databricks data in Context graphs. | Launching today | Verify catalog scope and permission propagation; pricing and regions were not stated. [63:08] |
| AWS Context | Code repository support [65:50] | Repository context for application structure and dependencies. | Coming early next year | Ask which repository hosts and permission models are covered; pricing and regions were not stated. [65:50] |
| Bedrock | Ergo [71:25] | Open-weight reasoning model; AWS quoted 400 tokens/sec and $1/$3 per million input/output tokens. | Announced; formal Bedrock tier not stated | Compare cost per successful task, not just token price; check regional availability. [71:25] |
| Trainium | Trainium3 SR [80:15] | Specialized SRAM hardware offloads decode alongside Trainium3. | More capacity in the new year; standalone release tier not stated | Ask about direct instance access and other model support; pricing and regions were not stated. [80:15] |
| Bedrock | Ergo Turbo [81:17] | Same model, different serving mode; AWS cited 2,200 tokens/sec. | Available today as a limited preview | Inspect time to first token and sustained throughput; price, eligible regions and admission criteria were not stated. [81:17] |
| Open weights | Ergo on Hugging Face [83:26] | Downloadable weights for self-hosting or customization. | Starting immediately | Review license terms and hardware requirements, neither of which was detailed. [83:26] |
| Self-hosted inference | Ergo containers [83:26] | vLLM and SGLang containers for customer hardware. | Available today | Verify supported accelerators and configurations; none were enumerated. [83:26] |
| SageMaker | Ergo customization and hosting [83:26] | AWS-hosted route for running or adapting Ergo. | Available | Check supported deployment types, prices and regions. [83:26] |
| Bedrock | Bedrock Gateway [86:31] | Built-in identity attribution and pre-request enforcement of dollar budgets. | Launching today; unified inference management described for next year | Test budget behavior under concurrency and confirm when external endpoints are covered. Pricing and regions were not stated. [86:31] |
| IAM | IAM for agents [95:50] | Verifiable runtime identities layered onto existing roles and policies. | Launching today | Check credential lifetime, revocation and cross-service support; prices and regions were not stated. [95:50] |
| CloudTrail | Agent Identity integration [96:53] | Associates an agent action with the agent and its authorizing party. | “Now working with Agent Identity”; formal tier not stated | Verify event coverage and how events join to external-tool logs; no separate pricing or regional details were given. [96:53] |
| Agent policy | AWS Greenlight [104:10] | Rule authoring, conflict analysis and enforcement outside the agent harness. | Announced; not stated | Verify enforcement coverage and what happens if the evaluator is unavailable; pricing and regions were not stated. [104:10] |
| Agent policy | Greenlight in ServiceNow [107:17] | Integration through Superintelligence Control Tower intended to reach more than 500 enterprises. | “Bringing” it to enterprises; no date stated | Ask which ServiceNow edition and AWS components are required; pricing was not stated. [107:17] |
| Agent policy | Accenture Greenlight rule packs [108:20] | Packs derived from customer policies, regulations and procedures. | In development | Check who verifies the translation and maintains it as policies change; pricing and dates were not stated. [108:20] |
| Compliance | AWS Assurance [111:27] | Versions evidence and maps it to more than 15 compliance frameworks plus customer frameworks. | Announced; not stated | Confirm framework names, evidence retention, prices and regions. [111:27] |
| AWS Quick | Native documents [115:06] | Document creation and collaboration inside Quick. | Announced yesterday; now included | Check import, export and permissions; no separate price or regional terms were given. [115:06] |
| AWS Quick | Native spreadsheets [115:06] | Spreadsheet creation and collaboration inside Quick. | Announced yesterday; now included | Check formula compatibility and data access; no separate price or regional terms were given. [115:06] |
| AWS Quick | Native slides [115:06] | Slide creation and collaboration inside Quick. | Announced yesterday; now included | Check export and enterprise templates; no separate price or regional terms were given. [115:06] |
| AWS Quick | Six-month attendee offer [115:37] | Free Quick access for re:Invent attendees who claim it through the event QR code. | Offered to attendees | Confirm claim deadline, regional eligibility and what happens at the end of six months. [115:37] |
| Continuum | Software supply chain [133:02] | Screens images and libraries and can block packages flagged as malicious. | Preview | Test false positives and the effect on build availability; prices, eligibility and regions were not stated. [133:02] |
| Continuum | For agents [134:34] | Cross-cloud inventory and permission findings; deeper registration and governance integration on AWS. | Preview | Check discovery completeness and permissions required in each cloud; prices and regions were not stated. [134:34] |
| Continuum | For threats [136:08] | Live threat investigation and recommended containment actions in minutes, according to AWS. | Preview | Establish what can change production state and what requires approval; prices and regions were not stated. [136:08] |
| Continuum | Penetration testing [136:40] | Continuous defensive testing intended to raise exposure findings and fixes. | “We release”; formal tier not stated | Confirm authorization boundaries, reporting scope, price and regions. [136:40] |
| OpenAI / Bedrock | GPT-6 Cyber [141:45] | OpenAI cyber model in Bedrock for eligible customers. | Available starting today to eligible customers | Ask for the eligibility criteria, approved uses, rates and regions. [141:45] |
| OpenAI / Bedrock | GPT-6.2 Cyber and same-day releases [142:16] | Planned simultaneous OpenAI and Bedrock release; same-day releases are the future goal. | Planned “soon”; future parity is a goal | Ask whether eligibility, regions and limits will be the same on both platforms; no date or pricing was given. [142:16] |
| OpenAI / AWS | Up to $25 million in AWS credits [142:16] | Credit pool for eligible AWS customers using cyber models in Bedrock. | “Going to offer”; eligible customers only | Confirm allocation per customer, eligible charges and expiration. [142:16] |
| OpenAI / AWS | Joint forward-deployed engineering [142:48] | OpenAI, AWS and customer engineers work together to deploy into the customer’s AWS account. | Newly announced; formal tier not stated | Ask who owns the resulting code and production support, and check engagement pricing and eligibility. [142:48] |

*Status is as stated in the video and has not been checked against published release notes.*

## What Was Missing or Unclear

- **Greenlight’s operating limits.** AWS gave a rebooking example and described enforcement outside the harness, but provided no release tier, price, latency budget or failure behavior when an action cannot be evaluated.
- **Comparable inference numbers.** Ergo’s task results came from proprietary holdback evaluations. The 2,200-token-per-second Turbo figure did not come with time to first token, concurrency, prompt length or a price.
- **Analytics rollout and billing.** The Athena result used TPC-DS and “up to” comparisons. AWS did not give Athena’s release tier or enough billing detail to predict savings on a specific query mix; EMR and Redshift had no service-specific dates.
- **Context’s measurement and pricing boundaries.** The BBVA improvement was from a preview, with no sample size, test duration or error breakdown. Free graph creation and storage did not establish the cost of every connector or downstream operation.
- **Continuum’s evidence.** AWS did not name the benchmark behind its finding-accuracy claim or give false-positive and false-negative rates. For Continuum for threats, the keynote did not clearly separate automatic actions from recommendations that require an operator.
- **OpenAI access.** “Eligible” was not defined for GPT-6 Cyber or the $25 million credit pool, and “soon” was the only timing given for GPT-6.2 Cyber.

## Key Takeaways

- **Treat agent bursts as a sizing input.** Use Garman’s 100 Gbps example as a prompt to measure peak concurrency, startup delay and fan-out in your own fleet before buying for average utilization.
- **Separate Arm migration from hardware upgrades.** Supabase’s one-engineer migration is a reason to test an existing PostgreSQL or API workload on Graviton before assuming you need a ninth-generation instance.
- **Try one analytics workload on Athena before rewriting for DuckDB everywhere.** Replay small, bursty queries and the 100 GB-plus jobs separately; check cost, latency and SQL differences before planning an EMR or Redshift migration.
- **Pilot Context with one disputed business metric.** Start with a metric like “active customer,” use finance-approved definitions and joins, and score the same questions before and after specialist corrections.
- **Buy successful inference, not tokens per second.** Use Ergo’s $1/$3 pricing and claimed 400 tokens per second as inputs, then measure total task latency, retries, accuracy and cost against your incumbent model. Treat Turbo separately while it is capacity-limited.
- **Do not give an agent a person’s standing credentials.** Evaluate IAM for agents and CloudTrail on one workflow, with the acceptance test that each material action can be traced to an agent and its authorizer.
- **Make policy enforcement a production gate.** Use Greenlight on one workflow with clear constraints, and test whether the rule still holds after a prompt, tool or model change. Keep human approval where the enforcement boundary is not proven.
- **Keep security previews on a short leash.** Start by tracking whether Continuum’s package-screening, inventory and containment recommendations improve your team’s decisions; do not assume preview features are ready to change production state unattended.

## Questions to Follow Up

- **For AWS compute:** Which regions, sizes and purchase options can actually deliver the P7 and ninth-generation Graviton capacity we need, and can AWS share the configurations used for the GB300 comparisons?
- **For AWS analytics:** Can Athena’s DuckDB engine run our existing queries without rewrites, and how are distributed execution and large scans billed?
- **For the Context team:** How are Snowflake and Databricks permissions carried into the graph, and who can approve, version or roll back corrections that affect every agent?
- **For Bedrock:** What happens when concurrent requests approach a dollar limit, and which throttle, alert or stop behaviors apply to non-Bedrock endpoints?
- **For the Greenlight and Assurance teams:** Which actions can the external engine enforce, what happens if it cannot evaluate an action, and can Assurance export the evidence needed for our auditors?
- **For AWS and OpenAI:** What qualifies a customer for GPT-6 Cyber, how are the credits allocated, and what production support is included in the joint engineering offering?

## Notable Quotes

- “Before you or your AI agent writes that first line of code, I encourage you to start by doing the physical work first.” Tony Xu [36:24]
- “We didn’t design for agents. We designed for people who were impatient and wanted to get going immediately.” Hannes Mühleisen [49:11]
- “We don’t teach to the test.” Peter DeSantis [73:04]
- “Before any AI agent acts, we ask two questions. First, what exactly is it allowed to do?” Barbara Karuth-Zelle [123:02]
- “Because a prompt is not a control, but a policy is.” Barbara Karuth-Zelle [123:34]

---

## Podcast Script

**MIKE:** Welcome to Episode 22 of SlackCasts by PodSlacker — where AI does the watching so you can do the listening. If you want a richer experience with today's episode, visit PodSlacker dot com slash SlackCasts — you'll find a written summary, key frame moments from the video, and an interactive AI chat to explore the topic as deep as you like. Now let's get into it.

**MIKE:** AWS CEO Matt Garman built his re:Invent twenty twenty-six keynote around one argument: agents are becoming the busiest users of systems built for people. DoorDash CEO Tony Xu and DuckDB co-creator Hannes Mühleisen took that argument into delivery and analytics. AWS's Peter DeSantis, Allianz COO Barbara Karuth-Zelle and OpenAI CEO Sam Altman took it into inference, governance and security.

**JORDAN:** I’d separate the two halves of Garman’s argument. A platform can handle an agent’s burst traffic and still have no business letting that agent act without approval.

**MIKE:** That’s why my pick for the most consequential announcement is AWS Greenlight. It puts rule enforcement outside the agent harness, rather than relying on the model to follow instructions about what it may do.

**JORDAN:** I’d test that before shopping for a faster model. If Greenlight can actually stop a disallowed action at the boundary, that changes which approvals you can remove. The keynote announced it, though; it didn’t establish that you can go deploy it today.

**MIKE:** Garman said customers want to build their own agents but keep getting stuck on privacy, cybersecurity, unpredictable cost and behavior on critical work. His infrastructure example was Amazon Elastic Compute Cloud, or EC2: a person might accept a thirty-second launch, while an agent expects compute in milliseconds.

**JORDAN:** If a workflow spins up compute repeatedly, thirty seconds isn’t just a one-time wait. I’d measure how often that delay actually lands on the critical path before paying to eliminate it.

**MIKE:** AWS also said three times as many agent instances burst above one hundred gigabits per second as instances in its general-purpose fleet. On the supply side, AWS pre-ships and wires server components so new chips can go straight into prepared racks. Garman put the pace at one AI chip installed every fourteen seconds and tens of thousands of servers delivered in a typical week.

**JORDAN:** That hundred-gigabit figure is a reason to look at peak concurrency and fan-out, not a reason to size every workload for it. And a chip every fourteen seconds tells me nothing about whether I can get the capacity I need in my region.

**MIKE:** On isolation, Garman said the AWS Nitro System has been standard on every EC2 instance AWS has launched since twenty eighteen. He described zero operator access as a property of Nitro’s architecture that AWS can attest to, not a company policy telling employees to stay out.

**JORDAN:** For a regulated workload, that distinction is worth pursuing. I’d ask AWS for the attestation and check exactly which parts of my deployment it covers, rather than treating the Nitro claim as a blanket statement about every service I call.

**MIKE:** AWS Nitro Sandboxes were described as recently launched, extending hardware isolation to pods, tasks and EC2 workloads, including agent sandboxes that need EC2-native performance. AWS is also rolling out Nitro version seven. It cited up to one point six terabits per second, four times version six bandwidth, plus a fifty percent higher packet rate and ten times the message-passing rate.

**JORDAN:** Those are three different ceilings, and the card’s bandwidth isn’t a promise for every attached instance. I’d verify the instance and region before using any of those numbers in a capacity plan.

**MIKE:** The customer segment here was NATO. It described binding labels to data so its thirty-two member nations can understand where shared information goes and how it’s used. Its Protected Business Network is a public-cloud environment it uses for restricted workloads.

**JORDAN:** That’s an operating environment, not a quantified migration result. The useful detail is that NATO brought a data-labeling standard to the problem; hardware isolation alone doesn’t decide how a member nation’s information can be shared.

**MIKE:** AWS put Graviton adoption at over a hundred eighty thousand customers, including more than ninety-eight percent of the top thousand EC2 customers. It estimated four point nine billion dollars in savings over twelve months against running the same workloads on other instances. For Supabase specifically, Garman said one engineer moved PostgreSQL and API workloads in under a week, with twenty-eight percent better performance and ten percent lower cost per instance.

**JORDAN:** Supabase gives me a test I can actually run. The four point nine billion is AWS’s estimate against a hypothetical fleet; I’d start with an existing PostgreSQL or API workload on Arm and measure my own result before changing instance generations.

**MIKE:** The ninth-generation EC2 C instances were launching that day, with Graviton Five, Nitro version seven and up to six hundred gigabits per second of networking. AWS also announced I Nine G storage instances with third-generation Nitro solid-state drives for databases, data pipelines and training, but didn’t state a release tier or give a number behind its storage price-performance claim.

**JORDAN:** I’d check which C size gets the six hundred gigabits and whether my traffic can use it. On I Nine G, give me input-output operations per second, sustained throughput and price on the same database workload before asking me to rank providers.

**MIKE:** AWS said it was releasing ninth-generation memory-focused instances with up to three terabytes of memory. The Z version was built for its chip teams and co-designed with electronic design automation software partners; the exact family name wasn’t clear. Garman also said Meta’s recently launched Muse uses tens of millions of Graviton cores for agent workflows.

**JORDAN:** Muse makes the point that agent compute isn’t all accelerator time. For the Z version, though, I’d want the exact family and size names and results for the design tools my team actually runs.

**MIKE:** AWS plans to deploy two million more NVIDIA graphics processors over two years. The P Seven Vera Rubin EC2 UltraServers and the separate P Seven Rubin EC2 instances were both available that day. For the UltraServers specifically, AWS claimed two and a half times the inference performance and nearly twice the training performance of GB Three Hundred UltraServers, with Elastic Fabric Adapter networking on Nitro version seven.

**JORDAN:** Don’t carry the UltraServer comparison over to the individual P Seven instances. And don’t treat two million planned processors as a reservation; ask what’s allocatable, where, at what price, and on which purchase terms.

**MIKE:** For AWS Trainium Three UltraServers, Garman cited SemiAnalysis’s public Inference X benchmark. On GLM Five Point Three at matched performance and interactivity, he said Trainium delivered more than twice the tokens per dollar of GB Three Hundred. He also said Trainium powers most Amazon Bedrock usage and that eighty percent of Fortune One Hundred companies use Trainium-powered models through Bedrock.

**JORDAN:** Matching interactivity makes that comparison more useful than a raw throughput race. It’s still a result for GLM Five Point Three under a particular configuration, and using a Trainium-backed model through Bedrock doesn’t mean a team has tested a direct migration.

**MIKE:** Trainium Four was announced the previous year, and AWS now expects UltraServers to start landing in production in the second half of twenty twenty-seven. Against Trainium Three, it projects ten times the four-bit floating-point compute, five times the memory bandwidth, twice the memory capacity and twice the power efficiency.

**JORDAN:** The words to keep are “start landing in production.” That’s not a customer capacity date, and ten times the compute at that precision is not ten times the performance on your model.

**MIKE:** Tony Xu opened with DoorDash’s first landing page, built in under forty-five minutes. His team took an order by phone, picked up the food and delivered it themselves. He connected that to WeDash, where corporate employees still make deliveries every quarter to see problems like who loads a robot and how an order covers the final ten feet.

**JORDAN:** That’s a useful correction to a navigation-first roadmap. A DoorDash vehicle can finish its route and still fail the delivery if nobody can get the order from the vehicle to the right doorstep.

**MIKE:** DoorDash’s autonomous delivery platform uses the merchant integrations it already has and dispatches an order to DoorDash Dot, DoorDash Air, a partner vehicle or a human Dasher. Xu invited physical AI builders to work with DoorDash on those operations, not just supply a vehicle.

**JORDAN:** Keeping dispatch separate means Dot doesn’t have to be the answer to every order. I’d judge that system by whether it makes the right handoff when the route, merchant or delivery location rules out the first option.

**MIKE:** Xu said DoorDash runs five and a half million simulation scenarios against observations from its vehicles. He said that cut the time to spot regressions from two weeks to two and a half days, supporting weekly vehicle software releases. He also listed battery outages, road construction, payment failures, porch steps, high-rises and extreme weather as problems a demo doesn’t settle.

**JORDAN:** That was a report on an operating release loop, not a claim that DoorDash has solved fleet scaling. Two and a half days tells you how quickly they spot regressions; it doesn’t tell you how often deliveries fail in extreme weather.

**MIKE:** Garman carried the burst argument into analytics: agents issue dozens of requests in parallel and follow up immediately. He pointed out that DuckDB overtook Spark in monthly downloads on the Python Package Index. Mühleisen put total DuckDB downloads at more than a hundred million a month.

**JORDAN:** Downloads are a signal, not a breakdown of who ran which queries in production. I’d buy the case for low-overhead exploratory queries without buying the claim that the download chart tells us which Spark workloads should move.

**MIKE:** Mühleisen said agent mode already shipped in DuckDB Two Point Oh. It detects agent use, switches to output that takes fewer tokens, and changes progress and cost estimates so a caller can stop a query before it pulls, say, a terabyte.

**JORDAN:** The early estimate is the part I’d try first. I’d want to see whether an agent cancels the terabyte scan and corrects its query, or just starts the same expensive scan again.

**MIKE:** He announced DuckDB Scales as open source and said it ships as part of DuckDB, without naming a release version. It splits one query across machines running the same engine and reassembles the results without a second SQL dialect. He said at least ninety-five percent of real-world queries read under three hundred gigabytes, and the median reads a hundred megabytes.

**JORDAN:** His case for distribution is about the costly tail, not making the median query distributed. Before relying on Scales for that tail, I’d check what environment it needs and what happens if a worker fails partway through a query.

**MIKE:** Mühleisen said DuckDB Labs joined AWS a few months earlier and would keep leading the open-source project from Amsterdam. Garman said AWS plans to make DuckDB and its SQL dialect common across its storage and analytics services, with integrations appearing over the next year.

**JORDAN:** Same dialect is a useful target, but it’s not a service-by-service migration plan. I’d check what AWS intends to standardize beyond syntax, especially where a service already has its own behavior for the query I depend on.

**MIKE:** The first named integration was Amazon Athena powered by DuckDB, announced without a formal release tier. AWS reported up to twice the speed of prior Athena on TPC-DS and up to fifty percent lower costs on large queries, such as those scanning a hundred gigabytes or more. Garman also said Athena can process tens of terabytes in seconds with DuckDB Scales.

**JORDAN:** I’d replay small, bursty queries separately from the hundred-gigabyte-plus jobs. Otherwise the headline on large scans could hide what happened to the latency and cost of the queries your agents run all day.

**MIKE:** Native DuckDB support in Amazon EMR and direct integration in Amazon Redshift are both planned over the next year. Separately, AWS announced Graviton workers for AWS Glue, claiming up to thirty percent faster performance and thirty percent lower cost versus x eighty-six workers. It also announced near-instant Amazon Redshift Serverless provisioning, saying users could run SQL within seconds without setting up networking or configuring compute; neither announcement had a formal tier stated.

**JORDAN:** That’s four different decisions. Ask how DuckDB will coexist with Spark in EMR and which operations it’ll handle in Redshift; for Glue, run a job with native dependencies, and for Redshift Serverless, measure a genuine cold start.

**MIKE:** AWS Context went generally available. Garman’s example was a question about active customers: instead of guessing at a join or picking a deprecated table, an agent gets governed metric definitions, source tables, valid join keys and previously trusted queries. Human corrections and things agents learn can feed back into the graph.

**JORDAN:** A shared definition can stop every agent from inventing its own version of active customer. It can also spread a bad correction to every agent, so I’d want a named approver and a way to roll that change back.

**MIKE:** AWS said creating and storing a graph across AWS analytics services and Amazon S3 Tables is free. Native Snowflake and Databricks inclusion were both launching that day, with more sources planned through the rest of twenty twenty-seven.

**JORDAN:** I’d verify what gets indexed, what connector and downstream operations cost, and how permissions carry through from each of those catalogs. Free graph storage doesn’t tell me what it costs to use the whole system.

**MIKE:** Amazon’s own graph had been running for more than a year, with over nine million nodes and more than a million dashboards and datasets. Garman said in an internal search experiment, agents answered accurately forty percent more often with the graph than without it.

**JORDAN:** That’s forty percent more often, not forty percentage points, and it’s Amazon’s own search experiment. I’d take it as a reason to test a disputed metric on our data, not as an accuracy target.

**MIKE:** In a BBVA preview, AWS said an agent assessing applicant default risk went from fifty-four percent correct on raw data to eighty-nine percent with Context and BBVA’s definitions. After specialists corrected mistakes and fed them back, tests reached as high as ninety-seven percent. AWS also said code repository support for application structure and cross-repository dependencies was coming early next year.

**JORDAN:** The BBVA numbers don’t separate the graph from the work of supplying definitions and specialist corrections. And repository support is still planned, so I wouldn’t assume its permissions or behavior from the Snowflake and Databricks announcements.

**MIKE:** Moving to inference, Garman cited more than three hundred thousand Amazon Bedrock customers and nearly sevenfold growth in Fortune Five Hundred usage over a year. He said customer data doesn’t leave the virtual private cloud or go to model providers, and that AWS operators can’t access it by default.

**JORDAN:** I’d turn “by default” into a deployment question. Which settings and request paths preserve those properties, and can my team show that the Bedrock configuration we use matches what Garman described?

**MIKE:** Peter DeSantis announced Ergo, Amazon’s open-weight reasoning model. For standard Bedrock serving on Trainium Three, he quoted four hundred tokens per second at one dollar per million input tokens and three dollars per million output tokens. He said the price wasn’t promotional, but didn’t give a formal Bedrock release tier.

**JORDAN:** That’s a usable rate card, not a cost per completed task. At one and three dollars per million, I’d still want to measure how much the agent generates, when it retries and how often it gets the job right.

**MIKE:** On Amazon’s private holdback evaluations, DeSantis said Ergo was fifty percent faster and ten percent cheaper per task than Kimi K Three Point One Pro. He put it at three and a half times the speed and one-tenth the cost of Claude Opus Five Point Five. He also said Ergo fell short of the latest closed-weight models on capability.

**JORDAN:** That admission matters more than the speed ratio if the work is at the limit of what the model can do. Amazon’s held-back tasks aren’t a comparison I can reproduce, so I’d run Ergo and the incumbent against the same acceptance criteria.

**MIKE:** DeSantis described Trainium Three S R as a new instance using a specialized chip with static memory for token generation, while Trainium Three handles the compute-intensive prefill. The pair uses one Elastic Fabric Adapter network and one software development kit. More capacity is planned for the new year, without a standalone release tier stated.

**JORDAN:** Splitting prefill and decode makes sense as a hardware choice. What I’d want to know is whether customers can buy direct instance access, and which models besides Ergo can use it and when.

**MIKE:** That split powers Ergo Turbo, available that day as a limited preview in Bedrock. It’s the same model weights in a different serving mode, and DeSantis cited two thousand two hundred tokens per second.

**JORDAN:** That’s a decode figure, not the time from submitting a long prompt to getting a usable answer. I’d keep the limited preview out of the capacity plan until AWS can tell me about time to first token, pricing and throughput under concurrency.

**MIKE:** The Ergo weights were available immediately on Hugging Face. DeSantis said the vee L L M and S G Lang containers were available that day for customers’ own hardware, and Ergo was available on Amazon SageMaker for AWS-hosted customization and deployment.

**JORDAN:** Those are three distinct paths to verify. Check the weights license, what accelerators the containers support, and what SageMaker deployment actually costs; the keynote didn’t detail those terms.

**MIKE:** Amazon Bedrock Gateway was launching that day, built into Bedrock. It can use AWS Identity and Access Management, Okta or Microsoft Entra to attribute a request to a person or application, enforce a dollar budget before a request reaches the model, and alert or stop spend. AWS described unified management across Bedrock, self-hosted models and other clouds as a next-year outcome.

**JORDAN:** I’d want to see what happens when several requests hit the same dollar limit together. And until AWS spells out the external endpoint behavior, I wouldn’t assume a stop, throttle or alert works the same there as it does for Bedrock calls.

**MIKE:** In the customer montage, Daedalus Labs said it built a persistent agent virtual machine that boots in under fifty milliseconds. A forecasting customer reported inference within twenty milliseconds and more than thirty percent lower forecasting error.

**JORDAN:** Those were customer reports, not live demos or reproducible comparisons. Daedalus didn’t give a latency distribution, and the forecasting segment didn’t establish the baseline for that thirty percent.

**MIKE:** Amazon Bedrock AgentCore is AWS’s existing runtime, memory and tool-access platform. Garman said tens of thousands of customers use it and that they deployed twice as many agents in the preceding three months as in the prior nine months combined.

**JORDAN:** That comparison tells us something about deployment pace, but not whether the agents stayed running or were trusted with consequential actions. I’d want those distinctions before treating the AgentCore count as evidence of production maturity.

**MIKE:** Garman called his governance framework trust in depth: scope permissions, know who acted, bound what they can do, and observe the results. He illustrated the risk with a zero point one percent step error rate over a thousand loops, yielding about thirty-five percent end-to-end success in his example.

**JORDAN:** That example treats the steps as independent and a single error as enough to fail the run. Real workflows can recover from some mistakes and compound others, so I’d identify which tool calls are irreversible rather than just count loops.

**MIKE:** AWS Identity and Access Management for agents was launching that day, with dynamically issued, cryptographically verifiable identities on top of existing roles and policies. AWS said the credentials use industry standards for authentication outside AWS. Garman said AWS CloudTrail was now working with Agent Identity to record which agent acted, who authorized it and what it was authorized to do, without stating a separate release tier.

**JORDAN:** I’d give one workflow its own identity instead of somebody’s standing credentials. Then check credential lifetime and revocation, and see whether I can join the CloudTrail event to the external tool’s record of the same action.

**MIKE:** Garman described existing Amazon CloudWatch AI observability for traces, tool calls and model interactions across AWS, on-premises systems and other clouds, with latency, errors, token use and quality scores. He also announced AWS Assurance, which scans AWS environments, versions evidence about agent configuration and reach, and maps it to more than fifteen compliance frameworks plus customer-defined ones. No formal release tier was stated.

**JORDAN:** CloudWatch helps me investigate a run; Assurance is supposed to show what was configured and what the agent could reach. I’d ask whether Assurance can export that evidence in the form our auditors need, including what it looked like when the action happened.

**MIKE:** Now back to the part Garman called “bound”: AWS Greenlight, announced onstage without a formal release tier. It recommends rules from operating procedures, policies and past traces, and checks whether the rules conflict. It can also recommend revisions after seeing later traces.

**JORDAN:** The conflict check could catch a disagreement between two operating procedures before deployment. But Greenlight can only evaluate what’s represented in the rules and the state it sees; someone still has to own that translation.

**MIKE:** AWS said Greenlight deploys rules to a separate enforcement engine at a gateway or sandbox. Strands Box, its open-source sandbox released a couple of weeks before the keynote, has an enforcement engine separate from the agent harness, so the agent can’t modify the rules there.

**JORDAN:** That separation is why this is more than a prompt. The question I’d put to AWS is which actions must cross that boundary, and what the gateway or sandbox does when it can’t evaluate one.

**MIKE:** The example was a family of four rebooking a flight: keep everyone on the same flight, seat the right people together and carry over paid bags. Garman said Delta Air Lines was actively working with Greenlight on rebooking constraints, but showed no live deployment or measured outcome.

**JORDAN:** I’d want the case where no itinerary satisfies all the rules, not just the one with the aisle seat and all four tickets. Does rebooking stop and go to a person, and can the person see which constraints prevented it?

**MIKE:** Garman said ServiceNow was bringing Greenlight to more than five hundred enterprises through Superintelligence Control Tower, without giving a date. He cited Entergy, which serves more than three million electricity customers, for planned governance of agent interactions during outages. He didn’t give an operational result.

**JORDAN:** Five hundred enterprises describes potential reach, not five hundred live deployments. For an outage workflow like Entergy’s, I’d ask which ServiceNow edition and AWS components are required, and who takes over if the agent can’t continue.

**MIKE:** Accenture is developing Greenlight rule packs from customer regulations, procedures and policies, without a stated delivery date. Garman also referred to Project C Two, discussed at the previous night’s developer keynote, which uses automated reasoning to validate properties of a customer’s codebase.

**JORDAN:** With an Accenture rule pack, I’d ask who signs off on the translation and who maintains it when a procedure changes. Project C Two is a related use of automated reasoning, not evidence that a particular Greenlight policy is correct.

**MIKE:** On bought versus built agents, AWS put its existing Marketplace catalog at more than six thousand agents and tools. It also said native documents, spreadsheets and slides were now included in AWS Quick for creation and collaboration, after an announcement the previous day. Garman offered re:Invent attendees six months of Quick free via the event code.

**JORDAN:** The three document types have different acceptance tests: import and permissions for documents, formula compatibility for spreadsheets, and template and export fidelity for slides. For the attendee offer, I’d check when you have to claim it and what happens after six months.

**MIKE:** Barbara Karuth-Zelle said about eighty percent of Allianz runs in the cloud, with core insurance platforms on AWS. She said Allianz launched Quick globally in under four months and a hundred thousand colleagues use it. Its separate AI Run training program has reached more than a hundred fifty thousand.

**JORDAN:** That’s an enterprise rollout, not a pilot, but the two counts measure different things. A hundred fifty thousand people reached by training doesn’t tell you who uses Quick routinely, and neither count is a measure of task quality.

**MIKE:** Allianz gives staff access by default through one front door, with Amazon Bedrock behind it. Karuth-Zelle said the insurer requires its own encryption keys, an approval step, an audit trail and proof of exactly what an agent is allowed to do. Her line was, “Because a prompt is not a control, but a policy is.”

**JORDAN:** That’s a distinction between access to Quick and authorization for a particular agent action. I’d copy that distinction before copying Allianz’s access-by-default rollout.

**MIKE:** In the security section, Garman compared eighteen thousand vulnerabilities logged industry-wide in all of twenty twenty with roughly that many per month at current rates. He said one AWS MadPot honeypot saw an attempted exploit within ninety seconds of disclosure. He used that example to frame AWS Continuum, an existing service that combines restricted-model access, AWS threat signals and customer context to prioritize findings.

**JORDAN:** Ninety seconds is one event, not the typical response window. I’d use the example to question how quickly my team can triage an advisory, not as evidence that Continuum can reliably handle that clock for me.

**MIKE:** AWS said its threat detection network processes more than two hundred billion requests per minute and claimed a top finding-accuracy score on an unnamed industry benchmark. Garman said Continuum’s code vulnerability discovery was introduced earlier in the year and produces a mergeable pull request for remediation.

**JORDAN:** A mergeable pull request is an output the team can review, not an instruction to merge. I’d compare the fixes to what our reviewers would accept and ask AWS to name the benchmark behind the accuracy claim.

**MIKE:** Continuum for software supply chain was announced in preview. It screens images and libraries before they reach developers or agents, through a package repository proxy or an integrated development environment plugin, and can block packages flagged as malicious. Continuum for agents was also announced in preview, with inventory across AWS, Azure and Google Cloud, evidence behind its classifications, and findings when permissions look broader than expected.

**JORDAN:** A wrong package block can stop a build, and a wrong inventory classification can send reviewers after the wrong team. I’d measure both before relying on either preview, and note that AWS described the deeper agent registration and Greenlight connections for agents running on AWS.

**MIKE:** Continuum for threats was announced in preview, monitoring live applications and, according to AWS, recommending containment in minutes using identity, infrastructure and business context. Garman also said AWS was releasing Continuum for penetration testing, described as continuous defensive testing that surfaces new exposure findings and suggested fixes, with no formal release tier given.

**JORDAN:** Recommended containment is not the same as permission to change production. For the threats preview I’d insist on a clear approval boundary, and for the testing announcement I’d ask how authorization and reporting scope are documented.

**MIKE:** Sam Altman said OpenAI’s Daybreak models and AWS Continuum complement each other because deployment context changes what should be fixed first. His example was two findings with similar severity on paper, where the one in an application actually exposed in production should take priority.

**JORDAN:** That’s a better test than counting findings. I’d ask whether the Daybreak and Continuum combination moves the right items to the top of the review queue, and whether the analyst can see the evidence for that decision.

**MIKE:** Altman said OpenAI’s GPT Six Cyber was available in Bedrock starting that day for eligible customers. GPT Six Point Two Cyber was planned for release soon, with same-day availability on OpenAI and Bedrock. He said same-day releases are the goal for future cyber models, too.

**JORDAN:** Same day isn’t necessarily the same access. I’d ask whether eligibility, regions and limits match on both platforms, and I wouldn’t turn “soon” for Six Point Two into a date.

**MIKE:** Altman said the companies would offer up to twenty-five million dollars in AWS credits to eligible customers using the cyber models in Bedrock. Garman also referred to a newly announced joint forward-deployed engineering offering, where OpenAI, AWS and customer engineers work on the customer’s code and deploy to its AWS account. Altman cited promising early work without numbers, and no formal tier was stated.

**JORDAN:** The twenty-five million is a pool, not a per-customer amount. And getting something deployed in your AWS account is distinct from owning the code and supporting it there, so I’d ask who does both after the joint team leaves.

**MIKE:** For twenty twenty-seven, Altman predicted that the next class of models could make substantial engineering and scientific work possible for much smaller teams. He gave no release schedule for that outlook. Garman closed by sending attendees to hands-on sessions, workshops and AWS Heroes.

**JORDAN:** I’d treat Altman’s forecast as a demand scenario, not something to schedule around. Garman’s workshop suggestion is more actionable, especially if you bring a test case the keynote numbers didn’t cover.

**MIKE:** Before the gaps, a couple of customer details help separate operating examples from claims about what comes next. Garman said NEURA Robotics uses AWS for simulation and training alongside its existing data and business workloads, with no fleet or model result quantified. He also said Prime Video uses camera arrays and custom diffusion models on Trainium for its three-hundred-sixty-degree NBA views.

**JORDAN:** Both were descriptions of workloads in use, not head-to-head hardware demos. NEURA is a case for keeping simulation near the data it needs; Prime Video illustrates a specific application, not how much faster Trainium is than an alternative.

**MIKE:** And remember the breadth of the DoorDash and Allianz stories. Xu reported weekly releases to DoorDash vehicles, while Karuth-Zelle described a colleague in Portugal building a research agent and a colleague in Brazil reusing it that same week. She said work that used to take a morning took minutes in that example.

**JORDAN:** The Portugal-to-Brazil handoff is useful evidence of reuse in the Allianz rollout, not a timed study across its hundred thousand users. DoorDash gave a more specific operational measure: elapsed time to spot regressions in its simulation loop.

**MIKE:** Altman also said JPMorgan Chase’s security team uses OpenAI cyber models on Bedrock to find weaknesses in its own software. That was described as current use, not an onstage demo, but he gave no deployment count or measured outcome. Separately, he said some OpenAI agent-training workloads ran about ten times faster, without detailing the baseline.

**JORDAN:** I’d keep those stories separate. The tenfold training anecdote doesn’t measure JPMorgan’s defensive results, and neither story tells you the cost or impact of rolling out the model to another team.

**MIKE:** On the missing details, Greenlight was announced without a release tier, price, latency budget or stated behavior when the engine can’t evaluate an action. Assurance had a framework count, but the keynote didn’t give a framework list or evidence retention terms.

**JORDAN:** Those aren’t procurement footnotes. If Greenlight stops on an unavailable evaluation, you need to know what that does to the workflow; if it allows the action, you need to know which controls are still in place.

**MIKE:** The Ergo Turbo figure came without time to first token, concurrency, prompt length or pricing. For Athena, the TPC-DS speed result and the large-query savings were both “up to” claims. We didn’t get Athena’s release tier or enough billing detail to predict savings, and there were no individual dates for EMR or Redshift.

**JORDAN:** Both are cases where the shape of the workload can reverse the decision. For Turbo, replay the full task, not just generation; for Athena, run the same queries and compare the bill, not just elapsed time.

**MIKE:** On Context, AWS didn’t give BBVA’s sample size, test duration or error breakdown. On Continuum, AWS didn’t name the accuracy benchmark or give false-positive and false-negative rates. And the threats preview never clearly separated automatic actions from recommendations that require an operator.

**JORDAN:** I wouldn’t put the BBVA preview’s best result or Continuum’s accuracy claim into an approval memo as if either generalized. Start with scored answers for one metric and reviewed security findings that don’t change production state.

**MIKE:** The other access gap is OpenAI: the keynote didn’t define eligibility for GPT Six Cyber or the credit pool, and there was no date beyond “soon” for GPT Six Point Two Cyber. The P Seven and ninth-generation compute announcements likewise didn’t give the regional and pricing specifics a buyer would need.

**JORDAN:** “Available today” answers a release question, not whether your account can use the thing at the price and scale you need. I’d get those answers in writing before putting either Bedrock access or P Seven capacity into a delivery plan.

**MIKE:** My first takeaway is to size for bursts and measure before changing platforms. Ask AWS which regions, sizes and purchase options can deliver P Seven and ninth-generation Graviton, and ask for the exact GB Three Hundred comparison configurations. Then replay an existing workload on Graviton, and ask whether Athena runs your current SQL unchanged and how distributed execution and large scans are billed.

**JORDAN:** My first test would be Context on one disputed metric, with finance-approved definitions and the same scored questions before and after corrections. Ask how Snowflake and Databricks permissions carry over, and who can approve, version or roll back those changes. For Ergo, use the quoted token rates to measure cost per successful task, and ask Bedrock what concurrent calls do near a dollar limit, including which behaviors apply to external endpoints.

**MIKE:** My production gate would be one tightly scoped workflow with its own agent identity and a CloudTrail record tying each material action to its authorizer. Ask Greenlight which actions its external engine can enforce, what it does when evaluation fails, and whether Assurance can export the evidence your auditors need. Then verify the same rule still holds after changing the prompt, model or tool.

**JORDAN:** I’d keep human approval where that boundary isn’t proven, and keep the Continuum previews focused on whether their findings help people make better decisions. Ask AWS and OpenAI who qualifies for GPT Six Cyber, how credits are allocated, and what production support comes with the joint engineering offer. The keynote gave us plenty to test; it didn’t give us a reason to skip the tests.

**MIKE:** That's a wrap on today's SlackCast. Head over to PodSlacker dot com slash SlackCasts for the written summary, visual key moments, and an AI chat to dive even deeper into today's topic. Until next time — slack off smarter.

