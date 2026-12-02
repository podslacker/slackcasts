# AWS re:Invent 2026 - CEO Keynote with Matt Garman

**Source:** https://www.youtube.com/watch?v=Q4zmoZfJdEs  
**Video ID:** `Q4zmoZfJdEs`

---

## Overview

AWS CEO Matt Garman used the re:Invent 2026 keynote to argue that agents are becoming the heaviest users of cloud services—and that infrastructure, analytics, and security designed for human-paced work won’t hold up under agent workloads. DoorDash CEO Tony Xu, DuckDB co-creator Hannes Mühleisen, Amazon’s Peter DeSantis, Allianz COO Barbara Karuth-Zelle, and OpenAI CEO Sam Altman joined him to discuss what it takes to move from a demo to production. The most consequential announcement was AWS Greenlight: it puts business-rule enforcement outside the agent, so a model can decide how to do a job without also deciding whether the rules apply. For practitioners, that is a better reason to revisit a stalled deployment than a faster model alone—but only if AWS can show that the enforcement covers every path to a consequential action.

## Highlights

### Agents change the load profile

- **The production blockers.** Garman said customers are holding back deployments over data privacy, cybersecurity, unpredictable costs, and uncertainty about whether agents will behave as intended on mission-critical work. [06:18]
- **Build for bursts, not averages.** Garman contrasted a 30-second EC2 launch that feels fast to a person with agents that expect compute in milliseconds. He said three times as many agent instances burst above 100 Gbps as instances in the general-purpose fleet. [10:30]
- **Capacity before demand.** AWS pre-ships and validates rack components, then sends chips directly from manufacturing to the prepared sites. Garman said AWS was installing an AI chip every 14 seconds and delivering tens of thousands of servers in a typical week. [13:37]

### Nitro, isolation, and sovereignty

- **Nitro and zero operator access.** Nitro offloads infrastructure functions to dedicated hardware and software and has been standard on new EC2 instances since 2018. Garman said its design lets AWS attest that even AWS operators cannot access customer data on a server. [14:41]
- **Nitro Sandboxes.** Garman described the sandboxes as “recently launched” and said they bring hardware isolation to EKS pods, ECS tasks, and EC2 workloads, including agent sandboxes. [16:16]
- **Nitro V7.** AWS said it was rolling out the seventh-generation card, rated at up to 1.6 Tbps, four times V6 bandwidth, with a 50% higher packet rate and ten times the message-passing rate. [16:50]
- **NATO’s cloud migration.** NATO described binding labels to data so its 32 member nations can see how shared data may be used and where it goes. Its Protected Business Network is a public-cloud environment for restricted workloads. [17:54]

### EC2 and Graviton for agent tool execution

- **Graviton adoption and savings.** Garman said more than 180,000 customers use Graviton, including over 98% of the top 1,000 EC2 customers. AWS estimated that customers saved $4.9 billion over the previous 12 months compared with running the same workloads on other instances. [21:03] [22:05]
- **Supabase’s migration.** Garman said one engineer moved PostgreSQL and API workloads to Graviton in less than a week; Supabase saw 28% better performance at a 10% lower cost per instance. [22:37]
- **Ninth-generation C instances.** AWS said it was launching these with Graviton5 and Nitro V7, offering up to 600 Gbps of network bandwidth. The family-level description is clearer than the transcript’s inconsistent Graviton generation wording. [22:37]
- **EC2 I9g.** AWS announced ninth-generation storage instances using third-generation Nitro SSDs for databases, ETL, and AI training. Garman claimed leading real-time storage price-performance but gave no comparison figures in the narration. [23:08]
- **Ninth-generation memory instances.** AWS said it was releasing instances with up to 3 TB of memory for workloads such as key-value stores and in-memory databases. The high-end Z variant was designed for chip-design workloads and co-designed with electronic design automation software partners; the family name is unclear in the transcript. [23:39]
- **Meta Muse.** Garman said Meta uses tens of millions of Graviton cores for Muse agent workflows. His point was that tool execution—Python, analytics, and compilation—still needs substantial CPU capacity even when inference runs on accelerators. [25:12]

### NVIDIA capacity and Trainium economics

- **NVIDIA deployment plan.** Garman said AWS plans to deploy two million additional NVIDIA GPUs over the next two years. He cited Nitro isolation and the Elastic Fabric Adapter (EFA) as reasons customers choose AWS for GPU workloads. [26:49]
- **P7 Vera Rubin EC2 UltraServers.** Available “today,” according to AWS. Garman claimed 2.5 times the inference performance and nearly twice the training performance of GB300 UltraServers; the new servers use EFA from Nitro V7. [27:55]
- **P7 Rubin EC2 instances.** Garman also said the P7 Rubin instances were available “today.” The performance multiples he quoted were for the UltraServers, not separately for these instances. [27:55]
- **Trainium3 benchmark.** Garman cited SemiAnalysis’s public InferenceX benchmark: on GLM 5.3 at matched performance and interactivity, Trainium3 delivered more than twice the tokens per dollar of GB300, according to AWS. He also said Trainium powers most Bedrock usage and that 80% of Fortune 100 companies use Trainium-powered models through Bedrock. [28:59] [30:02]
- **Trainium4 timetable.** AWS expects Trainium4 UltraServers to start landing in production in the second half of 2027. Compared with Trainium3, AWS projects 10 times the FP4 compute, five times the memory bandwidth, twice the memory capacity, and twice the power efficiency. [30:34]
- **Physical AI workloads.** Garman cited NEURA Robotics using AWS for simulation and training alongside its business workloads, and Prime Video combining arena cameras with Trainium-hosted diffusion models for 360-degree NBA replays. [26:19] [30:02]

### DoorDash: learn the physical workflow before automating it

- **Start with the first and last ten feet.** Tony Xu said DoorDash Air and DoorDash Dot have to solve loading, merchant integration, and precise handoff—not just navigation. The quarterly WeDash program puts corporate employees on deliveries to keep those constraints visible. [34:51] [35:58]
- **Keep dispatch independent of vehicle type.** DoorDash’s autonomous delivery platform uses existing merchant integrations and routes an order to Dot, Air, a partner vehicle, or a human Dasher. [36:30]
- **Replay observed conditions.** Xu said DoorDash runs 5.5 million simulated scenarios against observed vehicle data. Regression detection went from two weeks to two and a half days, and the company now ships vehicle software weekly. [38:39]
- **Test the handoffs that demos skip.** Xu singled out potholes, battery outages, road construction, payment failures, porch steps, and routes shared by people and vehicles as reasons a successful demo is not evidence that a system will scale. [39:14]

### DuckDB: start on one node, distribute when needed

- **Garman’s case against making every query distributed.** He said agents fire dozens of parallel requests and follow up immediately. He cited DuckDB overtaking Spark in monthly PyPI downloads and estimated that a single server has roughly 200 times the effective compute it had in 2010. [41:21] [43:56] [45:31]
- **DuckDB 2.0 agent mode.** Mühleisen said the latest release detects agent use and changes output formatting to consume fewer tokens. It also changes progress and cost reporting so an agent can cancel before an unexpectedly large read. [49:52]
- **DuckDB Scales.** Mühleisen announced open-source distributed execution that ships as part of DuckDB: it splits a query across machines running the same engine, then combines the results. His rationale for keeping single-node execution as the default: at least 95% of real-world queries read less than 300 GB, with a median of 100 MB, but the largest jobs account for substantial cost. [52:32]
- **DuckDB Labs joins AWS.** Mühleisen said the team joined AWS a few months before the keynote and would continue leading the open-source project from Amsterdam. He reported more than 100 million DuckDB downloads per month. [53:34] [48:12]

### AWS analytics: where DuckDB lands first

- **DuckDB as a common AWS engine and dialect.** Garman said AWS would integrate DuckDB SQL and the engine across its analytics portfolio over the next year, with the goal of using the same query on a laptop and across AWS analytics services. [54:36]
- **Amazon Athena powered by DuckDB.** Announced onstage with no explicit release status. On TPC-DS, AWS reported up to twice the previous Athena speed and up to 50% lower cost for queries of 100 GB or more. Garman said the distributed engine could process tens of terabytes in seconds. [55:38]
- **Native DuckDB support in Amazon EMR.** Planned over the next year for large data-processing clusters. [56:43]
- **DuckDB in Amazon Redshift.** Planned over the next year for warehouse workloads; no rollout order was given. [56:43]
- **Graviton workers in AWS Glue.** AWS announced up to 30% faster performance and 30% lower costs than x86 workers. No explicit release status was stated. [57:16]
- **Faster Redshift Serverless provisioning.** AWS announced that users could run SQL within seconds without configuring networking or compute. No explicit release status was stated. [57:16]

### AWS Context: give agents the definitions behind the tables

- **AWS Context general availability.** The service maps business terms to governed metrics, approved joins, source tables, and previously trusted queries. Garman said it can propagate human corrections to other agents through the graph and that creating and storing graphs over AWS analytics services and S3 Tables is free. [61:56] [62:34]
- **Snowflake support.** AWS said it was launching native inclusion of Snowflake data in the Context graph. [63:04]
- **Databricks support.** AWS said it was also launching native inclusion of Databricks data. Additional sources were planned through 2027 but were not named. [63:04]
- **Code repositories.** Context support was announced for “early next year” so software-development agents can reason about code relationships and application dependencies. [65:42]
- **Amazon’s internal result.** Garman said Amazon had run its internal version for more than a year. The graph had over nine million nodes and more than a million dashboards and datasets; an internal search experiment produced accurate answers 40% more often with the graph than without it. [63:37]
- **BBVA’s preview result.** Garman said the bank’s loan-default-risk assessment went from 54% correct with raw data to 89% with its definitions and policies mapped in Context. After specialists fed corrections back into the graph, it was testing at up to 97%. [64:08]

### Bedrock model choice and Amazon Ergo

- **Bedrock adoption and privacy.** Garman reported more than 300,000 customers and nearly sevenfold year-over-year usage growth among Fortune 500 companies. He said Bedrock data stays within the customer’s VPC, is not seen by model providers, and is inaccessible by default to AWS operators. [68:19] [68:52]
- **Ergo on Bedrock.** Peter DeSantis announced an agentic reasoning model optimized for Trainium3 at a stated 400 tokens per second. The price was $1 per million input tokens and $3 per million output tokens, which he described as the actual price, not a promotion. He did not give a formal Bedrock release status for standard Ergo. [71:32] [75:12]
- **Ergo’s internal evaluations.** On Amazon’s private holdback tasks, DeSantis said Ergo finished 50% faster and at 10% lower cost than Kimi K3.1 Pro, and 3.5 times faster at one-tenth the cost of Opus 5.5. He said Ergo beat the open-weight models tested on quality but still trailed the latest closed-weight generation. [74:09] [76:15]
- **Ergo open weights.** DeSantis said the weights were available immediately on Hugging Face. [83:11]
- **Ergo self-hosting containers.** AWS said containers developed with vLLM and SGLang were available “today” for customers’ own hardware. [83:11]
- **Ergo on SageMaker.** DeSantis said the model was available on Amazon SageMaker for customization and hosting. [83:41]

### Faster decode and tighter inference budgets

- **Trainium3 SR.** DeSantis introduced a specialized SRAM-based chip that works with Trainium3: Trainium3 handles compute-heavy prefill, while the companion chip offloads memory-bandwidth-heavy token generation. Both use one EFA network and one SDK. He gave no standalone release status. [80:32]
- **Ergo Turbo.** Available “today as a limited preview.” It is the same Ergo model on Trainium3 plus Trainium3 SR, with a stated 2,200 tokens per second versus 400 for standard Ergo. AWS said it would add capacity in the new year; Turbo pricing was not stated. [81:06] [81:37]
- **Other models on Trainium3 SR.** AWS plans to optimize Amazon and partner models for the hardware but gave no model list or date. [81:37]
- **Bedrock Gateway.** AWS said it was launching a built-in gateway that attributes requests to people or applications through IAM, Okta, or Entra. It can enforce dollar budgets before a request reaches the model and show Bedrock spend within minutes by model, provider, and IAM principal; budgets can alert or stop spend across accounts. [86:51] [87:55] [88:27]
- **Gateway coverage beyond Bedrock.** Garman said the gateway supports self-hosted and other-cloud models and framed unified inference management as a capability for “next year.” He did not distinguish what was available immediately from what would roll out later. [87:22]

### Agent trust: identity, attribution, and enforceable rules

- **AgentCore and “trust in depth.”** Garman said tens of thousands of customers use Bedrock AgentCore and that they deployed twice as many agents in the latest three months as in the prior nine combined. He then laid out four layers—scope, know, bound, observe—using an example in which a 0.1% step error rate leaves only about a 35% chance of a clean thousand-step run. [91:38] [92:41] [93:43]
- **AWS IAM for agents.** AWS said it was launching cryptographically verifiable identities generated at runtime on top of existing IAM roles and policies. Garman said the credentials use industry standards so the same identity can authenticate outside AWS. [95:47]
- **CloudTrail with Agent Identity.** Garman said CloudTrail now captures agent actions and shows who authorized an action and what the agent was authorized to do. He did not specify how far the audit chain extends outside AWS. [97:22]
- **AWS Greenlight.** Announced with no formal release status. The service proposes rules from policies and procedures, checks for conflicts, and deploys them to an enforcement engine outside the agent harness. It also uses traces to recommend refinements. The airline example was enforcing rules for a family rebooking—same flight, required seating, and transferred bags—without asking the model to remember every constraint. [104:10] [104:42] [105:15]
- **Strands Box.** Garman said the open-source sandbox had been released a couple of weeks earlier. It isolates the agent harness from a built-in enforcement engine to which Greenlight rules can be applied automatically. [105:45]
- **ServiceNow Greenlight integration.** ServiceNow is bringing Greenlight into its Superintelligence Control Tower, which Garman said would bring it to more than 500 enterprises. Entergy was cited as an example for regulated customer interactions during outages, not as a measured production result. [107:22]
- **Accenture Greenlight rule packs.** Accenture is developing services that turn client regulations, policies, and procedures into rule packs. No delivery date was given. [108:25]
- **Project C2.** Garman referred back to the developer keynote’s project for using automated reasoning to validate properties of customers’ codebases. He gave no release status here. [109:28]

### Observability, audit evidence, and Amazon Quick

- **CloudWatch AI observability.** Garman described existing monitoring for reasoning traces, tool calls, model interactions, latency, errors, token use, and quality scores across frameworks and environments. [109:58]
- **AWS Assurance.** Announced without a formal release status. It scans AWS environments, collects and versions evidence, and maps it to more than 15 compliance frameworks as well as customer-defined frameworks. Garman presented it as a way to preserve evidence when prompts, models, or tools change without a code release. [111:05] [111:35]
- **Build versus buy.** Garman said AWS Marketplace lists more than 6,000 agents and tools. He named Quick, Connect, Transform, Kiro, and Continuum as AWS’s own application areas, then focused on Quick and Continuum. [112:40] [113:11]
- **Quick documents.** Garman said AWS had announced native document creation and collaboration the previous day and that the capability was “now” included in Quick. [115:15]
- **Quick spreadsheets.** The same announcement added native spreadsheet creation and collaboration inside Quick. [115:15]
- **Quick slides.** The announcement also added native slide creation and collaboration inside Quick. [115:15]
- **Six free months of Quick.** Garman said everyone attending re:Invent could claim six months of access by scanning the displayed QR code. He did not give an edition or redemption deadline. [115:45]

### Allianz: broad access, separate permission to act

- **Ten years of migration.** Barbara Karuth-Zelle said Allianz started with front ends, then moved portals and databases. About 80% of Allianz runs in the cloud, with its core insurance platforms on AWS. [118:58] [119:29]
- **Train people before measuring adoption.** Allianz’s AI Run reached more than 150,000 colleagues. Karuth-Zelle described a Portugal-based employee who cut a morning’s research to a couple of minutes with a Quick agent; a Brazil-based colleague was using it by Friday. [121:03] [121:33]
- **One entry point, with audit controls behind it.** Allianz launched globally in under four months and reported 100,000 Quick users. Bedrock sits behind the entry point; Allianz requires its own encryption keys, an approval step, and an audit trail before agents can act. [122:05] [123:08] [123:42]

### Continuum and the defensive security portfolio

- **The response-time argument.** Garman contrasted roughly 18,000 newly logged vulnerabilities in all of 2020 with about that volume per month at the rates AWS now sees. He said an AWS MadPot sensor observed an attempted exploit within 90 seconds of one disclosure. [126:21] [127:23]
- **AWS Continuum.** Garman described the base service as having gone generally available in October. He said it combines restricted-access models, organizational context, and AWS threat signals from a network processing more than 200 billion requests per minute to prioritize findings. He cited a top accuracy result without naming the benchmark in the narration. [127:55] [128:59] [130:03]
- **Continuum code vulnerability discovery.** Introduced earlier in the year, it identifies problems in customer code and returns mergeable remediation pull requests, Garman said. [131:08]
- **Continuum for software supply chain.** Announced in preview. It checks the images and libraries teams pull in, through a package-repository proxy or IDE plugin, and blocks packages flagged as malicious. AWS said its detection engine contributed 82% of the malicious packages in the Open Source Security Foundation dataset. [132:46] [133:19]
- **Continuum for agents.** Announced in preview. It inventories agents across AWS, Azure, and Google Cloud, showing the model, framework, tools, identity, and classification evidence, and flags suspected excess permissions. AWS-hosted agents get additional registry, Greenlight, and governance integrations. [134:53]
- **Continuum for threats.** Announced in preview. AWS said it monitors live applications and provides recommended containment actions in minutes. The keynote did not clearly distinguish recommendations from actions taken automatically. [135:57]
- **Continuum for pen testing.** Garman said AWS was releasing it for continuous assessment of new exposures and to surface fixes to developers. He gave no formal release label or details on customer authorization and operating limits. [136:30]

### OpenAI on Bedrock and the closing outlook

- **OpenAI’s experience as an AWS customer.** Altman said some critical workloads ran unexpectedly faster on Graviton and, separately, that OpenAI could train agents about ten times faster in some cases. He did not specify the training baseline. [139:36]
- **Continuum and OpenAI Daybreak.** Garman described the two companies working to bring Daybreak models into Continuum. Altman argued that the useful part is combining findings with deployment context so security teams know what to fix first. No separate availability or eligibility terms were given for the integration. [140:38]
- **GPT-6 Cyber on Bedrock.** Altman said it was available “starting today” to eligible customers and cited JPMorgan Chase’s use of OpenAI cyber models on Bedrock to find weaknesses in the bank’s software. [141:41]
- **GPT-6.2 Cyber.** OpenAI plans to release it “soon,” with same-day Bedrock availability. Altman said same-day release on OpenAI and Bedrock is the goal for all future OpenAI cyber models. [142:16]
- **Cyber-model credits.** Altman announced up to $25 million in AWS credits for eligible AWS customers to use these models in Bedrock. He directed interested customers to the OpenAI booth and did not specify per-customer amounts. [142:16]
- **Joint forward-deployed engineering.** Garman referred to a newly announced offering in which OpenAI engineers, AWS engineers, and the customer’s team work together to put an application into production in the customer’s AWS account. Altman cited promising early results but gave no metrics or terms. [142:48]
- **2027 outlook and close.** Altman predicted that small teams would be able to attempt scientific and engineering work that previously took years. Garman closed by directing attendees to hands-on sessions and workshops and bringing AWS Heroes on stage. [144:55] [146:59]

## Speakers, Guests and Customers

- **Matt Garman, CEO, AWS.** Made the case for treating agents as high-volume cloud users and introduced the four-part trust model: scope, know, bound, and observe. [02:40]
- **Tony Xu, co-founder and CEO, DoorDash.** Recalled launching the first site in under 45 minutes and receiving $35,000 in early AWS credits. For today’s vehicle operation, he reported cutting regression detection from two weeks to two and a half days and shipping software weekly. [31:40]
- **Hannes Mühleisen, DuckDB co-creator and DuckDB Labs founder.** Reported more than 100 million monthly downloads and announced DuckDB Scales, while saying AWS’s acquisition of the team would not change DuckDB’s open-source status. [46:35]
- **Peter DeSantis, Amazon presenter.** Introduced Ergo, its open weights and per-token pricing, and the limited preview of the 2,200-token-per-second Turbo mode. [70:59]
- **Barbara Karuth-Zelle, COO, Allianz.** Reported 100,000 Quick users after a global launch completed in under four months and described production requirements for encryption keys, approvals, and audit evidence. [116:17]
- **Sam Altman, CEO, OpenAI.** Announced eligible Bedrock access to GPT-6 Cyber, planned same-day availability of GPT-6.2 Cyber, and up to $25 million in AWS credits. [137:32]
- **NATO.** In a recorded segment, described its data-labeling standard and its Protected Business Network for restricted workloads across the 32-nation alliance. [17:54]
- **Supabase.** Garman cited a completed Graviton migration: one engineer, under a week, 28% better performance and 10% lower cost per instance. [22:37]
- **Meta.** Garman said the Muse agent, launched a few months before the keynote, uses tens of millions of Graviton cores. [25:12]
- **NEURA Robotics.** Cited for running compute-heavy robotics simulation and training on AWS alongside its business workloads; no measured outcome was given. [26:19]
- **Prime Video.** Cited for Trainium-hosted custom diffusion models that combine arena camera views for 360-degree NBA replays. [30:02]
- **Amazon internal search.** AWS reported 40% more accurate answers with its internal context graph than without it in an experiment; the graph itself had already been running for more than a year. [63:37]
- **BBVA.** Preview testing for loan-default-risk assessment went from 54% correct to 89% with Context and then up to 97% after specialist corrections. No production accuracy was reported. [64:08]
- **Delta Air Lines.** Working with Greenlight on policy-compliant rebooking. The family itinerary was an illustration of the intended behavior, not a measured deployment outcome. [106:19]
- **ServiceNow.** Integrating Greenlight into Superintelligence Control Tower for more than 500 enterprises, according to Garman; no deployment count was reported. [107:22]
- **Entergy.** The utility serves more than three million electricity customers. It was cited for planned use of ServiceNow and Greenlight in regulated interactions such as outage response. [107:53]
- **Accenture.** Developing Greenlight rule packs from client policies and regulations; no customer outcome was reported. [108:25]
- **Infor.** Named as an early Continuum customer; no customer-specific metric was given. [130:03]
- **Luminate Data (name unclear in transcript).** Named as an early Continuum customer; no customer-specific metric was given. [130:03]
- **IBM.** Named as an early Continuum customer; no customer-specific metric was given. [130:03]
- **JPMorgan Chase.** Altman said the bank’s security team uses OpenAI cyber models on Bedrock to find weaknesses in its own software. He gave no measured result. [138:34]

## Announcements

| Area / Product | Announcement | What it is | Status as stated | Why it matters and what to check |
| --- | --- | --- | --- | --- |
| EC2 isolation | Nitro Sandboxes [16:16] | Hardware isolation for EKS pods, ECS tasks, and EC2 workloads. | “Recently launched” | Check supported runtimes, regions, and cost before replacing an existing sandbox. |
| EC2 networking | Nitro V7 [16:50] | Up to 1.6 Tbps, four times V6, with a 50% higher packet rate and 10 times the message-passing rate. | “Rolling out” | Check which instance types expose the gains and where; no card-level price or region list was given. |
| EC2 compute | Ninth-generation C instances [22:37] | Graviton5 and Nitro V7 with up to 600 Gbps. | “Launching” | Verify exact SKUs, regions, and prices before sizing for burst traffic. |
| EC2 storage | I9g [23:08] | Ninth-generation storage instances with third-generation Nitro SSDs. | “Announcing” | Ask for workload-specific throughput, IOPS, regions, and pricing. |
| EC2 memory | Ninth-generation memory instances, including Z variant [23:39] | Up to 3 TB of memory; the Z variant targets chip design. | “Releasing” | Confirm the family names, size limits, EDA support, regional capacity, and pricing. |
| GPU capacity | Two million more NVIDIA GPUs [26:49] | AWS plans to deploy them over two years. | “Plan to deploy” | This is a fleet target, not a capacity reservation; regional allocations were not stated. |
| EC2 GPU | P7 Vera Rubin UltraServers [27:55] | AWS claims 2.5 times GB300 UltraServer inference performance and nearly twice its training performance. | “Available today” | Check benchmark conditions, cluster capacity, regions, and pricing. |
| EC2 GPU | P7 Rubin instances [27:55] | EC2 P7-series Rubin GPU instances. | “Available today” | Do not apply the UltraServer performance figures to these instances without SKU-specific data; prices and regions were not stated. |
| AWS accelerators | Trainium4 UltraServer production timing [30:34] | Compared with Trainium3, AWS projects 10 times FP4 compute and five times memory bandwidth. | “Start landing in production in the second half of 2027” | Production arrival is not a customer availability date; pricing and regions were not stated. |
| Open-source analytics | DuckDB Scales [52:32] | Distributes one query across machines using the same engine and SQL. | “Ships as part of DuckDB” | Check scheduling, spill behavior, and how compute is billed in each deployment; no version was named. |
| AWS analytics | DuckDB as common engine and dialect [54:36] | AWS plans portfolio-wide engine and SQL integration. | “Over the next year” | Ask which existing SQL dialects and extensions remain supported during migration. |
| Athena | Athena powered by DuckDB [55:38] | AWS reported up to twice the old Athena speed and up to 50% lower cost for queries of at least 100 GB. | not stated | Check opt-in requirements, compatibility, regional availability, and the billing model. |
| EMR | Native DuckDB support [56:43] | DuckDB execution in EMR data-processing clusters. | “Throughout the next year” | Ask which EMR deployment modes and versions get it first; pricing and regions were not stated. |
| Redshift | DuckDB integration [56:43] | DuckDB execution in the warehouse. | “Throughout the next year” | Check SQL compatibility and whether provisioned and serverless deployments get the same support. |
| Glue | Graviton workers [57:16] | AWS claims up to 30% higher performance and 30% lower cost than x86 workers. | not stated | Benchmark native dependencies and actual job costs; supported worker types and regions were not given. |
| Redshift Serverless | SQL within seconds [57:16] | Faster provisioning without customer networking or compute setup. | not stated | Test cold-start percentiles and ask when billing starts; no regional rollout was given. |
| AWS Context | General availability and free graph creation/storage [61:56] | Semantic graph for governed definitions, joins, sources, and corrections. Creation and storage are free across AWS analytics services and S3 Tables. | “General availability” | Ask what indexing, refresh, and query activity costs beyond the stated free scope, and which regions are supported. |
| AWS Context | Snowflake support [63:04] | Natively includes Snowflake data in a Context graph. | “Launching support” | Check what is indexed, how permissions map, and whether Snowflake usage incurs separate charges. |
| AWS Context | Databricks support [63:04] | Natively includes Databricks data in a Context graph. | “Launching support” | Check supported catalogs, refresh behavior, regions, and charges. |
| AWS Context | Additional data sources [63:04] | AWS plans to add more connectors. | “Throughout the rest of 2027” | No sources were named; do not plan a deployment around a presumed connector. |
| AWS Context | Code repository support [65:42] | Graph context for code relationships and application dependencies. | “Coming early next year” | Ask about repository hosts, access boundaries, refresh latency, and pricing. |
| Bedrock | Ergo [71:32] | Agentic reasoning model rated at 400 tokens/sec on Trainium3; $1/M input and $3/M output tokens. | not stated | Compare cost per successful task against your current model; Bedrock regions and quotas were not given. |
| Open weights | Ergo on Hugging Face [83:11] | Downloadable model weights. | “Starting immediately” | Review the license, model size, and serving requirements; the keynote did not specify them. |
| Self-hosting | Ergo vLLM and SGLang containers [83:11] | Containers for running Ergo on your own hardware. | “Available today” | Verify supported accelerators, memory requirements, and achievable throughput. |
| SageMaker | Ergo customization and hosting [83:41] | SageMaker access for customizing and hosting the model. | “Available” | Check supported customization methods, instance types, regional availability, and serving cost. |
| AWS accelerators | Trainium3 SR [80:32] | SRAM-based companion hardware for decode, paired with Trainium3 for prefill. | not stated | Ask whether it will be offered separately and how capacity is allocated; pricing and regions were not given. |
| Bedrock | Ergo Turbo [81:37] | Same Ergo model at a claimed 2,200 tokens/sec using Trainium3 and Trainium3 SR. | “Available today as a limited preview” | Ask about admission, quotas, prompt lengths, regions, and pricing. |
| Trainium3 SR | Optimization for additional models [81:37] | Planned support for Amazon and partner models. | “We’ll also be optimizing other models” | No model list, date, or pricing was stated. |
| Inference governance | Bedrock Gateway [86:51] | Built-in attribution and pre-request dollar-budget enforcement, with Bedrock spend visible within minutes. | “Launching” | Test identity propagation, concurrent requests at the budget limit, and account-wide stops; pricing and regions were not stated. |
| Inference governance | Non-Bedrock Gateway support [87:22] | Coverage for self-hosted AWS and other-cloud models. | “Next year” for managing all inference in one place | Verify what works now and whether external spend can be blocked as well as tracked. |
| Agent identity | AWS IAM for agents [95:47] | Runtime-generated, cryptographically verifiable identities layered on IAM roles and policies. | “Launching” | Check credential lifetime, revocation, supported external services, and regional availability. |
| Agent auditing | CloudTrail with Agent Identity [97:22] | Attributes agent actions to the authorizing identity and records what was authorized. | “Now working with Agent Identity” | Verify coverage for denied calls and external tools, plus any logging charges. |
| Agent policy | AWS Greenlight [104:10] | Uses automated reasoning to check rules and deploys enforcement outside the agent harness. | not stated | Verify which actions it can intercept, what fails closed, enforcement latency, regions, and pricing. |
| Agent isolation | Strands Box [105:45] | Open-source sandbox with an isolated policy enforcement engine for Greenlight rules. | “Released a couple of weeks ago” | Check which runtimes it supports and whether all consequential tool calls cross the policy boundary. |
| Governance partnership | ServiceNow and Greenlight [107:22] | Integration with Superintelligence Control Tower, intended to reach more than 500 enterprises. | “Bringing” | Ask which ServiceNow editions are covered and whether access is pilot-only; dates and pricing were not stated. |
| Rules partnership | Accenture Greenlight services [108:25] | Converts regulations and business procedures into rule packs. | “Developing” | Ask who validates and maintains each pack when rules change; no dates or terms were given. |
| Compliance | AWS Assurance [111:35] | Versions evidence and maps it to more than 15 frameworks plus customer-defined requirements. | not stated | Request the framework list, evidence retention, export options, regions, and pricing. |
| Quick | Native documents [115:15] | Create and collaborate on documents inside Quick. | “Now … included” | Check edition requirements, sharing controls, and export formats. |
| Quick | Native spreadsheets [115:15] | Create and collaborate on spreadsheets inside Quick. | “Now … included” | Test formulas, imports, and permissions before moving recurring work. |
| Quick | Native slides [115:15] | Create and collaborate on presentations inside Quick. | “Now … included” | Check template and export support; no regional or edition details were given. |
| Quick | Six free months for re:Invent attendees [115:45] | Attendees could claim access via QR code. | “Will receive access” | Check the redemption deadline, included edition, and what happens after six months. |
| Continuum | Software supply chain [133:19] | Checks incoming images and libraries and blocks packages flagged as malicious. | “Preview” | Verify registry and IDE coverage, false-positive handling, opt-in terms, regions, and pricing. |
| Continuum | Agents [134:53] | Discovers agents on AWS, Azure, and Google Cloud and flags suspected excess privileges. | “Preview” | Check discovery prerequisites, supported frameworks, and what remediation is AWS-only. |
| Continuum | Threats [135:57] | Monitors live applications and recommends containment in minutes, according to AWS. | “Preview” | Clarify recommendation versus automatic execution, approval controls, regions, and prices. |
| Continuum | Pen testing [136:30] | Continuous assessment of newly introduced exposures, with findings and fixes for developers. | “We release” | Ask about authorization, scope, isolation, and audit records; pricing and regions were not stated. |
| AWS and OpenAI | Continuum and Daybreak integration [140:38] | Pairs OpenAI security models with AWS deployment context to help prioritize fixes. | not stated | Ask which Continuum capabilities include it, whether eligibility is inherited, and which data stays in the account. |
| Bedrock | GPT-6 Cyber [141:41] | OpenAI cyber model on Bedrock, restricted to eligible customers. | “Starting today” | Ask for eligibility, permitted use, regional capacity, and price before making it part of a workflow. |
| Bedrock | GPT-6.2 Cyber [142:16] | Planned same-day release on OpenAI and Bedrock; that is also the stated goal for future cyber models. | “Soon” | Ask whether GPT-6 approvals carry over to 6.2; no exact date, regions, or price were given. |
| AWS credits | Up to $25 million for Bedrock cyber models [142:16] | Credits for eligible AWS customers to use the models in Bedrock. | “Going to offer” | Confirm per-customer caps, covered usage, application criteria, and expiration. |
| AWS and OpenAI | Joint forward-deployed engineering [142:48] | Both vendors work with the customer’s team to deploy in the customer’s AWS account. | “Announced” | Ask about intake, fees, delivery scope, ownership, and who operates the application after handoff. |

*Status is as stated in the video and has not been checked against published release notes.*

## What Was Missing or Unclear

- AWS gave no formal release status for Greenlight or Assurance, and no information about Greenlight’s enforcement latency or what happens when the enforcement service is unavailable.
- Ergo’s task-level speed and cost comparisons came from private Amazon holdback evaluations. The narration did not provide a task breakdown or quality-matched results for each named competitor.
- Ergo Turbo’s 2,200 tokens per second came without prompt sizes, concurrency, time to first token, or price. It is not enough to estimate interactive performance or production cost.
- Athena’s “up to” figures leave open how much of the gain applies to typical query mixes, what compatibility changes to expect, and how the new engine is billed.
- The Context pricing statement covered graph creation and storage on specific AWS sources. It did not establish the total cost of indexing, refresh, retrieval, or third-party connector use.
- The Continuum accuracy claim came without a benchmark name in the narration. The threats preview was described both as stopping attacks and as recommending containment; the boundary between those behaviors was not explained.

## Key Takeaways

- **Load-test the agent, not the average user.** Garman’s 100 Gbps burst example and the dozens of parallel queries he described make peak fan-out, cold-start latency, and downstream throttling better acceptance criteria than average utilization.
- **Use query size to decide where to try DuckDB.** Start with single-node workloads close to the reported 100 MB median. Test the expensive outliers separately before using DuckDB Scales or Athena’s maximum benchmark gains to justify a broad migration.
- **Treat metric definitions as deployable assets.** BBVA’s 54% to 89% preview improvement makes a case for testing Context on a small set of disputed definitions and approved joins, with a held-out question set and a clear correction owner.
- **Measure inference cost per accepted result.** Use Ergo’s $1/$3 per-million-token pricing as an input, not the decision. Include retries, tool calls, human review, and missed quality thresholds; test Turbo separately if decode is the actual bottleneck.
- **Separate agent identity, spend, and permission to act.** IAM for agents, Bedrock Gateway, and Greenlight address different failures. Pilot all three controls on one consequential workflow, including a denied action and a budget exhaustion test.
- **Prove enforcement before expanding autonomy.** Start with constraints as concrete as Delta’s same-flight rule. Require evidence of coverage across success, failure, retries, and alternate tool paths before reducing approvals.
- **Borrow Allianz’s rollout split.** Default access helped Allianz reach 100,000 Quick users, but acting on someone’s behalf still required approval and audit evidence. Expand access to low-risk research separately from write permissions.
- **Keep Continuum previews bounded.** An agent inventory or package-screening pilot gives you something measurable without granting production containment authority. Require named owners, review paths, and clear eligibility before adding live response or restricted models.

## Questions to Follow Up

1. Can Greenlight enforce a rule across every path to an external API, and what evidence can CloudTrail or Assurance export when the action is blocked, retried, or routed through a third-party tool?
2. How does Bedrock Gateway handle concurrent requests near a hard dollar limit, and which budget controls apply to self-hosted and other-cloud models?
3. Will AWS publish Athena’s TPC-DS configuration, query-level timings, compatibility changes, and the pricing assumptions behind the reported 50% savings?
4. How does AWS Context preserve source permissions and version or roll back human corrections across AWS, Snowflake, and Databricks, and what activities fall outside free graph creation and storage?
5. What quality thresholds, prompt lengths, concurrency, and time-to-first-token figures accompany Ergo’s 400 and 2,200 tokens per second, and what quotas and prices apply to Turbo?
6. For Continuum and GPT-6 Cyber, what are the eligibility and data-handling terms, which features can take action without approval, and which actions can customers restrict to recommendations only?

## Notable Quotes

- “So before you or your AI agent writes that first line of code, I encourage you to start by doing the physical work first.” Tony Xu [36:30]
- “The final thing I'd share about building for the physical world is that demos are really easy, and scaling is incredibly hard.” Tony Xu [39:14]
- “We didn't design for agents. We designed for people who were impatient and wanted to get going immediately. And it turns out that describes agents quite well, too.” Hannes Mühleisen [49:19]
- “Now token speed and token cost are interesting sticker stats, but what really matters is the time it takes the model to execute your task and the cost it takes the model to complete your tasks.” Peter DeSantis [75:45]
- “Because a prompt is not a control, but a policy is.” Barbara Karuth-Zelle [123:42]

---

## Podcast Script

**MIKE:** Welcome to Episode 22 of SlackCasts by PodSlacker — where AI does the watching so you can do the listening. If you want a richer experience with today's episode, visit PodSlacker dot com slash SlackCasts — you'll find a written summary, key frame moments from the video, and an interactive AI chat to explore the topic as deep as you like. Now let's get into it.

**MIKE:** AWS CEO Matt Garman organized his re:Invent twenty twenty-six keynote around a claim: agents are becoming the heaviest users of systems built for people. DoorDash CEO Tony Xu and DuckDB co-creator Hannes Mühleisen showed what that means for physical operations and analytics. Amazon’s Peter DeSantis, Allianz chief operating officer Barbara Karuth-Zelle, and OpenAI CEO Sam Altman took on inference, deployment, and security.

**JORDAN:** The thread I’d follow is where the system makes a decision the model can’t overrule. That’s a more useful test of production readiness than whether the model can get through a scripted rebooking.

**MIKE:** That makes AWS Greenlight my pick for the biggest announcement. Garman said it checks proposed business rules for conflicts and deploys them to an enforcement engine outside the agent harness. He did not give it a formal release status.

**JORDAN:** If a stalled deployment needs enforceable business rules, faster inference won’t get it approved. Greenlight gives teams a reason to revisit that deployment, but only if every path to the action goes through enforcement.

**MIKE:** Garman started with what customers say is keeping agents out of production: data privacy, cybersecurity, unpredictable costs, and uncertainty about behavior on mission-critical work. He said some teams won’t deploy at all if they can’t bound spend before launch.

**JORDAN:** And a spending limit doesn’t tell you whether an agent can issue a refund it isn’t allowed to issue. I’d turn Garman’s list into separate acceptance tests rather than roll it into a single readiness score.

**MIKE:** On infrastructure, he contrasted a thirty-second Amazon Elastic Compute Cloud instance launch, which feels fast to a person, with agents expecting compute in milliseconds. AWS sees three times as many agent instances burst above one hundred gigabits per second as instances in its general-purpose fleet, he said.

**JORDAN:** That’s a count comparison from AWS, not a claim that every agent needs triple the bandwidth. I’d replay peak fan-out and measure cold starts and downstream throttling before buying a larger instance.

**MIKE:** Garman said AWS pre-ships, wires, and validates rack components, then sends chips directly from manufacturing to prepared sites. He put the pace at one AI chip installed every fourteen seconds and tens of thousands of servers delivered in a typical week.

**JORDAN:** That explains how AWS can take time out of its assembly process. One chip every fourteen seconds still tells me nothing about the capacity I can reserve in a specific region.

**MIKE:** On isolation, Garman said the AWS Nitro System moves infrastructure functions to dedicated hardware and software and has been standard on new EC2 instances since twenty eighteen. He said AWS can attest that even its own operators can’t access customer data on a Nitro server.

**JORDAN:** I’d ask to see the attestation and draw its boundary. Nitro’s zero operator access claim for the server isn’t a substitute for reviewing what an application logs or what it sends to a tool.

**MIKE:** Garman called Nitro Sandboxes recently launched, with hardware isolation for Amazon Elastic Kubernetes Service pods, Amazon Elastic Container Service tasks, and EC2 workloads. AWS is also rolling out Nitro version seven, rated at up to one point six terabits per second, four times version six bandwidth. AWS claimed a fifty percent higher packet rate and ten times the message-passing rate.

**JORDAN:** The card maximum isn’t the bandwidth every instance exposes, and the sandbox announcement isn’t a compatibility matrix. Before replacing an existing sandbox, I’d check runtimes, instance types, regions, and costs separately.

**MIKE:** A recorded NATO segment showed the governance side of cloud migration. The alliance described binding labels to shared data so its thirty-two members can see how it may be used and where it goes. NATO described its Protected Business Network as a public-cloud environment for restricted workloads.

**JORDAN:** That was an account of an operating environment, not a demo or a performance benchmark. The transferable lesson is the data-labeling standard, not an assumption that Nitro by itself resolves sovereignty.

**MIKE:** Garman said more than one hundred eighty thousand customers use AWS Graviton, including over ninety-eight percent of the top thousand EC2 customers. AWS estimated four point nine billion dollars in savings over twelve months versus running the same workloads on other instances.

**JORDAN:** That savings figure depends on AWS’s counterfactual, and adoption doesn’t tell you what share of each customer’s fleet moved. Was there a workload where they actually described the switch?

**MIKE:** Supabase was the example: one engineer moved PostgreSQL and API server workloads to Graviton in less than a week. Garman reported twenty-eight percent better performance at ten percent lower cost per instance after the completed migration.

**JORDAN:** That’s more useful than the fleet estimate because we know what moved and how much engineering time AWS says it took. I’d still check which performance metric improved and whether ten percent less per instance translates into lower costs for the whole service.

**MIKE:** AWS said it was launching ninth-generation EC2 C instances with Graviton Five and Nitro version seven, rated at up to six hundred gigabits per second. It also announced Amazon EC2 I-nine-G storage instances with third-generation Nitro solid-state drives for databases, data pipelines, and AI training. Garman claimed leading real-time storage price-performance without giving comparison figures in the narration.

**JORDAN:** I’d verify the C instance sizes that actually deliver six hundred gigabits and run a storage test separately. For I-nine-G, the comparison I want is sustained throughput and input-output operations under my access pattern, at the actual regional price.

**MIKE:** AWS also said it was releasing ninth-generation memory instances with up to three terabytes, including a high-end Z variant co-designed with electronic design automation software partners. The family name wasn’t clear in the narration. Garman separately said Meta’s live Muse agent uses tens of millions of Graviton cores for its workflows.

**JORDAN:** The useful part of Muse is the reminder to budget for Python, analytics, and compilation, not just accelerator time. There was no cost or utilization number to tell us what those cores buy, and for the Z variant I’d check the precise SKU and tool support before sizing a chip-design run.

**MIKE:** On accelerators, Garman said AWS plans to deploy two million additional NVIDIA GPUs over two years. He pitched Nitro isolation and the AWS Elastic Fabric Adapter as reasons to run GPU workloads there. He also cited NEURA Robotics running simulation and training alongside existing business workloads on AWS, without a measured result.

**JORDAN:** NEURA Robotics makes a case for keeping simulation near the rest of your data, not for a particular GPU configuration. And two million is a fleet plan, not an allocation a customer can put in a delivery schedule.

**MIKE:** AWS said both Amazon EC2 P-seven Vera Rubin UltraServers and Amazon EC2 P-seven Rubin instances were available that day. Garman attributed two and a half times the inference performance and nearly twice the training performance of the previous G-B three hundred UltraServers to the new UltraServers, which use the Elastic Fabric Adapter from Nitro version seven.

**JORDAN:** Those multiples weren’t separate claims about the P-seven instances. I’d ask for the model, precision, cluster size, workload shape, and price before putting either figure in a capacity plan.

**MIKE:** For AWS Trainium Three, Garman cited SemiAnalysis’s public Inference X benchmark. AWS’s reading was that on G-L-M five point three, with performance and interactivity matched, Trainium Three delivered more than twice the tokens per dollar of G-B three hundred. Garman also said Trainium powers most Amazon Bedrock usage, and eighty percent of Fortune one hundred companies use Trainium-powered models through Bedrock.

**JORDAN:** Inference X gives me a public test to inspect, which is better than a ranking I can’t trace. But G-L-M five point three at that operating point isn’t evidence for every model, and Bedrock usage is not a direct measure of accelerator economics.

**MIKE:** AWS expects Trainium Four UltraServers to start landing in production in the second half of twenty twenty-seven. Versus Trainium Three, AWS projects ten times the F-P four compute, five times the memory bandwidth, twice the memory capacity, and twice the power efficiency. For a present-day Trainium workload, Garman cited Prime Video using custom diffusion models to combine arena camera views for three-hundred-sixty-degree NBA replays.

**JORDAN:** Prime Video was a cited use in service, not a controlled comparison or a Trainium Four preview. And Trainium Four arriving in production doesn’t tell customers when they can order it, at what price, or in which regions.

**MIKE:** Tony Xu brought the keynote back to operations with DoorDash Air and DoorDash Dot. He called out the first and last ten feet: someone has to load the order, the merchant’s systems have to participate, and the vehicle has to reach the exact handoff point. Corporate staff still make deliveries quarterly through WeDash.

**JORDAN:** Quarterly WeDash is a way for the team to encounter failures before it decides what to automate. A navigation demo doesn’t tell you whether a merchant can load an order during the lunch rush or whether the customer can retrieve it.

**MIKE:** Xu said the autonomous delivery platform uses the merchant integrations already in place and decides whether to send an order to Dot, Air, a partner vehicle, or a human Dasher. It’s the dispatch decision that gets shared, rather than asking each merchant to integrate a separate fleet.

**JORDAN:** Keeping dispatch separate from the vehicle is what makes human fallback plausible without a second merchant workflow. I’d want to know which orders actually qualify for Dot or Air and how often dispatch needs to switch back to a Dasher.

**MIKE:** Xu said DoorDash runs five and a half million simulated scenarios against observed data from its autonomous vehicles. He reported that regression detection fell from two weeks to two and a half days and that DoorDash now ships vehicle software weekly.

**JORDAN:** That’s a result about the engineering loop on operating vehicles, not a fleet-wide safety or reliability figure. I’d want to know which failures the simulation reliably catches and which still show up only in service.

**MIKE:** Xu’s list of things a demo can skip included potholes, battery outages, road construction, payment failures, porch steps, and routes shared with people. He said DoorDash was still early in scaling the work.

**JORDAN:** Payment failure is the telling one: the vehicle can do everything right and the delivery can still fail. I’d ask for completed handoffs and exception rates before treating weekly software releases as evidence of commercial scale.

**MIKE:** Garman used the same burst argument for analytics: agents fire dozens of queries in parallel and follow up immediately. He said DuckDB overtook Spark in monthly downloads on the Python Package Index. He also estimated that one server has roughly two hundred times the effective compute it had in twenty ten.

**JORDAN:** Package downloads don’t tell you who issued a query, much less what engine should run it. The case I’d test is narrower: can one node serve those small, bursty requests without paying for distributed coordination?

**MIKE:** Mühleisen said DuckDB two point oh ships with an agent mode that detects agent use and formats output to consume fewer tokens. It also changes progress and cost reporting so an agent can cancel before, say, pulling a terabyte. He pointed to direct querying of Parquet and C-S-V files without a separate load step.

**JORDAN:** The early cost signal may be more valuable than the shorter output when an agent issues dozens of queries. I’d check how soon it can spot a large read and what work has already happened by the time cancellation takes effect.

**MIKE:** Mühleisen announced DuckDB Scales, open-source distributed execution that he said ships as part of DuckDB, without naming a version for Scales. It splits one query across machines running the same engine and combines the results. His case for keeping single-node execution the default was that at least ninety-five percent of real-world queries read under three hundred gigabytes, with a median of one hundred megabytes.

**JORDAN:** The median is a good place to start testing, but the big reads can dominate the bill even if they barely register in the query count. For Scales I’d benchmark those outliers separately and check scheduling, spill behavior, and how a deployment charges for the extra compute.

**MIKE:** Mühleisen said the DuckDB Labs team joined AWS a few months before the keynote and would keep leading the open-source project from Amsterdam. He reported more than one hundred million DuckDB downloads per month and said Scales was neither a fork nor a separate AWS product.

**JORDAN:** Keeping Scales in the open-source engine gives users something concrete to check. It doesn’t mean a managed service will expose every extension or behave exactly like the build on your laptop.

**MIKE:** Garman said AWS plans to integrate DuckDB’s engine and SQL dialect across its analytics portfolio over the next year. The goal is for the query you write on your laptop to run across AWS analytics services, starting with Amazon Athena.

**JORDAN:** I’d treat that as a direction, not a compatibility promise. If I have existing Athena queries or rely on DuckDB extensions locally, I’d test both before choosing a common dialect.

**MIKE:** AWS announced Amazon Athena powered by DuckDB without an explicit release status. On its own T-P-C D-S tests, AWS reported up to twice the previous Athena speed and up to fifty percent lower cost for queries reading one hundred gigabytes or more. Garman also said distributed Athena could process tens of terabytes in seconds.

**JORDAN:** Two separate maxima aren’t a guarantee that one workload gets both. I’d ask for query-level timings, configuration, and the billing assumptions behind that fifty percent before estimating migration savings.

**MIKE:** Native DuckDB support in Amazon EMR was planned throughout the next year for data-processing clusters. Integration into Amazon Redshift was planned on the same broad timetable for warehouse workloads. Garman didn’t give an order for those two rollouts.

**JORDAN:** I’d ask which EMR deployment modes get it first and whether provisioned and serverless Redshift get equivalent support. A shared timeline doesn’t mean the same SQL or extensions will work everywhere on day one.

**MIKE:** AWS also announced Graviton workers for AWS Glue, claiming up to thirty percent faster performance and thirty percent lower costs than x-eighty-six workers. It said Amazon Redshift Serverless would let users run SQL within seconds without configuring networking or compute. Neither announcement had an explicit release status in the narration.

**JORDAN:** For Glue I’d run jobs with the native dependencies we actually ship and compare total job cost. For Redshift Serverless I’d look at cold-start percentiles and ask when billing starts, because provisioning in seconds is only half the question.

**MIKE:** AWS Context did get a general availability label. In Garman’s example, an agent asked for last quarter’s active customers could stop guessing from column names and use an approved metric definition, join keys, source tables, and previously trusted queries. A human correction can go back into the graph for other agents to use.

**JORDAN:** The active-customer example shows why a query can run successfully and still produce the wrong number. I’d want a named owner for the definition and a way to roll back a correction before every agent inherits it.

**MIKE:** Garman said creating and storing Context graphs over AWS analytics services and Amazon S Three Tables is free. AWS said it was launching native support for Snowflake and Databricks, with more unnamed sources planned through twenty twenty-seven. Code repository support for reasoning about code relationships and application dependencies was announced for early next year.

**JORDAN:** The free statement was for graph creation and storage on the named AWS sources, not the total bill for Snowflake or Databricks. I’d check supported catalogs, refresh behavior, and permission mapping, and I wouldn’t plan around a repository host AWS didn’t name.

**MIKE:** At Amazon, an internal version had already been running for more than a year. Garman said the graph had over nine million nodes and more than a million dashboards and datasets. An internal search experiment returned accurate answers forty percent more often with the graph than without it.

**JORDAN:** That’s an experiment on an operating internal graph, not a forty percentage point gain or a prediction for my data. I’d want the baseline and the question mix before using it to forecast an external rollout.

**MIKE:** BBVA was a preview customer testing loan-default-risk assessment, not reporting production accuracy. Garman said it went from fifty-four percent correct with raw data to eighty-nine percent with the bank’s definitions and policies mapped into Context. After specialists fed corrections back, it was testing at up to ninety-seven percent.

**JORDAN:** That’s a case for testing disputed definitions and approved joins, not for automating a lending decision on the strength of ninety-seven percent. I’d keep a held-out question set and check that the corrections improve new cases, not just the ones specialists already saw.

**MIKE:** On Amazon Bedrock, Garman claimed more than three hundred thousand customers and nearly sevenfold year-over-year usage growth among Fortune five hundred companies. He said Bedrock data stays within the customer’s virtual private cloud, model providers don’t see it, and AWS operators can’t access it by default. He named Anthropic and OpenAI alongside open-weight options as part of the model lineup.

**JORDAN:** By default is wording I’d keep in the notes. Before moving a regulated workload onto Bedrock, I’d verify which settings the privacy claim assumes and check logging, retention, and any external model path separately.

**MIKE:** Peter DeSantis introduced Amazon Ergo, an agentic reasoning model optimized for Trainium Three at a stated four hundred tokens per second on Bedrock. He gave the price as one dollar per million input tokens and three dollars per million output tokens, and said that was the actual price, not a promotion. He didn’t give standard Ergo on Bedrock a formal release status.

**JORDAN:** The price is concrete, but it isn’t cost per accepted result. I’d count retries, tool calls, and human review, then compare Ergo with the model that already meets our quality threshold.

**MIKE:** On Amazon’s private holdback tasks, DeSantis said Ergo finished fifty percent faster and at ten percent lower cost than Kimi K three point one Pro. Against Opus five point five, he claimed three and a half times the speed at one-tenth the cost. He said Ergo beat the open-weight models Amazon tested on quality but still trailed the latest closed-weight generation.

**JORDAN:** I like measuring whole tasks rather than just generation speed, but Amazon didn’t publish the task breakdown or show a quality-matched comparison for each rival. The Opus cost ratio is hard to interpret if the models aren’t clearing the same acceptance bar.

**MIKE:** DeSantis did give separate statuses for running Ergo elsewhere. He said the open weights were available immediately on Hugging Face, containers developed with v-L-L-M and S-G-Lang were available that day for customers’ own hardware, and Amazon SageMaker access was available for customization and hosting.

**JORDAN:** Those are three different ways to evaluate it, not three ways to get the quoted Bedrock speed. For self-hosting I’d read the weights license and test supported accelerators and memory requirements, then price SageMaker separately.

**MIKE:** DeSantis also introduced AWS Trainium Three S-R, a specialized static-memory companion for decode. Trainium Three does the compute-heavy prefill, while S-R takes the memory-bandwidth-heavy token generation. They share one Elastic Fabric Adapter network and one software development kit, but AWS gave no standalone release status for S-R.

**JORDAN:** That split is aimed at decode, so I wouldn’t assume prefill or tool latency improves. If prompts are long or the agent spends most of its time waiting on tools, I’d check whether faster generation actually changes end-to-end time.

**MIKE:** Amazon Ergo Turbo is the same model running on that pair of chips, at a claimed two thousand two hundred tokens per second versus four hundred for standard Ergo. AWS said Turbo was available that day as a limited preview with more capacity coming in the new year. It gave no Turbo price and no model list or timing for the other Amazon and partner models it plans to optimize for S-R.

**JORDAN:** At two thousand two hundred tokens per second, I still want time to first token, prompt lengths, concurrency, and preview quotas. I wouldn’t plug standard Ergo’s three-dollar output price into a Turbo estimate.

**MIKE:** Garman said AWS was launching Amazon Bedrock Gateway, built into Bedrock, to attribute requests through AWS Identity and Access Management, Okta, or Microsoft Entra. If the application passes end-user sign-in information, the gateway can attribute usage to the end user as well. AWS said dollar budgets can be enforced before a request reaches the model.

**JORDAN:** Passing through end-user identity is a condition worth testing, especially if a shared service is making all the calls. I’d also send concurrent requests near a hard limit and see whether they share one budget or each pass the check independently.

**MIKE:** Garman said Bedrock spend appears within minutes by model, provider, and identity principal, and budgets can alert or stop spending across accounts. He said the gateway supports self-hosted AWS models and models in other clouds, but described managing all inference together as a capability for next year. He didn’t separate immediate external coverage from the later rollout.

**JORDAN:** Reporting within minutes and enforcing before a request are different claims. I’d ask which outside models get a hard stop rather than attribution alone, and what happens to requests already in flight when a limit is reached.

**MIKE:** On trust, Garman said tens of thousands of customers use Amazon Bedrock AgentCore and deployed twice as many agents in the latest three months as in the previous nine combined. His four layers were scope, know, bound, and observe. He illustrated the problem with a zero point one percent step error rate yielding about a thirty-five percent chance of a clean thousand-step run.

**JORDAN:** That math is an illustration, not a measured AgentCore failure rate. Real steps aren’t necessarily independent and some errors are recoverable, but I’d still design so a bad step can’t authorize its own consequences.

**MIKE:** AWS said it was launching AWS Identity and Access Management for agents, with cryptographically verifiable identities generated at runtime on top of existing roles and policies. Garman said the credentials use industry standards so the same identity can authenticate outside AWS. He said AWS CloudTrail now works with Agent Identity to record who authorized an action and what was authorized.

**JORDAN:** External authentication doesn’t automatically give you a continuous external audit chain. I’d check credential lifetime and revocation, then trace a denied AWS call and a third-party tool call to see what CloudTrail actually records.

**MIKE:** Greenlight handles the bound layer. Garman said it suggests rules from policies, procedures, and traces, uses automated reasoning to identify conflicts, and deploys them outside the agent harness at a gateway or sandbox. Once the system is running, traces can inform recommended refinements.

**JORDAN:** A correct proof about the encoded rules doesn’t show that the rules capture everything your policy team intended. And an engine outside the harness only protects the actions it sees, so I’d verify coverage at the actual point where a change gets committed.

**MIKE:** Garman illustrated that with four family members rebooking: they must stay on the same flight, required seats must be together, and paid bags must transfer. Delta Air Lines is working with Greenlight on rebooking, but the example showed intended behavior, not a measured result. AWS also said its open-source Strands Box sandbox had been released a couple of weeks earlier and can apply Greenlight rules to a separate built-in enforcement engine.

**JORDAN:** I’d start with the same-flight invariant and ask whether it holds across retries, partial failures, and alternate booking tools. Strands Box having shipped doesn’t establish Greenlight’s release status or what happens if enforcement is unavailable.

**MIKE:** ServiceNow is bringing Greenlight into its Superintelligence Control Tower, which Garman said could reach more than five hundred enterprises. He cited Entergy, which serves more than three million electricity customers, for planned use on regulated interactions such as outage response. Accenture is developing Greenlight rule packs from clients’ regulations, policies, and procedures, without a delivery date.

**JORDAN:** Five hundred is potential reach, not a deployment count, and Entergy wasn’t a measured outage result. For Accenture’s packs, I’d ask who signs off on the translation and who updates it when a regulation changes.

**MIKE:** Garman also referred back to Project C Two from the developer keynote, which applies automated reasoning to validate properties of customer codebases. He gave no release status here and didn’t describe it as part of the rebooking workflow.

**JORDAN:** I’d keep Project C Two separate from runtime enforcement until AWS shows how the two connect. Proving a property of code and verifying that a third-party booking action crossed the Greenlight boundary are different jobs.

**MIKE:** For the observe layer, Garman described existing AI observability in Amazon CloudWatch: reasoning traces, tool calls, model interactions, latency, errors, token use, and quality scores across frameworks and environments. He then announced AWS Assurance, which scans AWS environments, versions evidence, and maps it to more than fifteen compliance frameworks plus customer-defined requirements. He gave Assurance no formal release status.

**JORDAN:** Tracing an agent run and proving what controls were in force at the time aren’t the same thing. For Assurance, I’d ask what evidence it exports and retains when someone changes a prompt, model, or tool without a code release.

**MIKE:** On build versus buy, Garman said AWS Marketplace lists more than six thousand agents and tools. He named Amazon Quick, Amazon Connect, AWS Transform, Kiro, and AWS Continuum as AWS’s own application areas, then focused on Quick and Continuum. The Quick pitch was that it draws on work context, including files, chats, and calendars.

**JORDAN:** Six thousand listings don’t tell me which product has the right permissions or a useful audit trail. In Quick, I’d start by checking what happens when a user can see a source document but the colleague they share the output with cannot.

**MIKE:** Garman said Quick now includes native creation and collaboration for documents, spreadsheets, and slides, following announcements the day before. He said re:Invent attendees could claim six free months of Quick by scanning the displayed code. He didn’t name the edition or give a redemption deadline.

**JORDAN:** I’d test document sharing, spreadsheet formulas and imports, and slide templates and exports before moving recurring work. And I’d check the edition and post-trial terms before those six months become part of a rollout budget.

**MIKE:** Barbara Karuth-Zelle said Allianz started its cloud move ten years ago with front ends, then moved customer portals and databases. About eighty percent of Allianz now runs in the cloud, with core insurance platforms on AWS. Its AI Run reached more than one hundred fifty thousand colleagues, and she described a Portugal-based employee cutting a morning of research to a couple of minutes with a Quick agent that a colleague in Brazil was using by Friday.

**JORDAN:** The Portugal-to-Brazil handoff tells me that people could reuse a tool across entities. It’s one research anecdote, though, not an average time saving across the people who took the training.

**MIKE:** Allianz launched its single entry point globally in under four months and reported one hundred thousand Quick users in that live deployment. Amazon Bedrock sits behind the entry point, and Allianz requires its own encryption keys, an approval step, and an audit trail before agents can act. Karuth-Zelle put it this way: “Because a prompt is not a control, but a policy is.”

**JORDAN:** Default access is the part I’d copy for low-risk research, not for write permissions. Allianz’s one hundred thousand users tell us about reach; the separate approval and audit requirements tell us how the insurer limits action.

**MIKE:** Garman’s security argument was about response time. He compared roughly eighteen thousand newly logged vulnerabilities in all of twenty twenty with about that many per month at the rates AWS now sees. He said an AWS MadPot sensor saw an attempted exploit within ninety seconds of one disclosure.

**JORDAN:** Ninety seconds is one observation of an attempt, not a typical time to compromise. It’s enough reason to examine your patch and triage queues, not enough to hand a preview authority over production containment.

**MIKE:** Garman said the base AWS Continuum service went generally available in October. He said it combines restricted-access models, organizational context, and AWS threat signals from a network processing more than two hundred billion requests per minute. He also claimed a top accuracy result without naming the benchmark, and said code vulnerability discovery, introduced earlier in the year, returns mergeable remediation pull requests.

**JORDAN:** The two hundred billion figure describes the signal network, not how accurate Continuum will be for your code. I’d measure which findings developers accept and whether the proposed patches survive ordinary review and testing.

**MIKE:** Continuum for software supply chain was announced in preview. It checks incoming images and libraries through a package-repository proxy or an integrated development environment plugin, and blocks packages flagged as malicious. AWS said its detection engine contributed eighty-two percent of the malicious packages in the Open Source Security Foundation dataset.

**JORDAN:** That eighty-two percent is a contribution share, not a detection rate on an independent test set. In a bounded preview I’d check which registries and developer environments are covered and who can review an erroneous block.

**MIKE:** Continuum for agents was also announced in preview. AWS says it inventories agents across AWS, Microsoft Azure, and Google Cloud, showing their models, frameworks, tools, identities, and classification evidence, and flags suspected excess permissions. AWS-hosted agents get additional integrations with the registry, Greenlight, and governance tools.

**JORDAN:** Cross-cloud discovery doesn’t imply cross-cloud remediation. I’d compare the preview inventory against a known set of agents in each cloud and check what evidence supports an excess-permissions finding before changing a role.

**MIKE:** AWS also announced Continuum for threats in preview, describing live monitoring and recommended containment actions in minutes, but also talking about autonomous response. Garman said AWS was releasing Continuum for penetration testing to assess new exposures continuously and surface fixes to developers, without giving a formal release label or spelling out authorization and operating limits.

**JORDAN:** Those are separate permissions decisions. For threats I’d ask what can execute without approval and whether recommendations-only is enforceable; for the assessment service I’d want explicit authorized scope, isolation, stop controls, and audit records before onboarding.

**MIKE:** Sam Altman spoke as an AWS customer as well as a partner. He said some critical OpenAI workloads ran unexpectedly faster on Graviton and, separately, that OpenAI could train agents about ten times faster in some cases. He didn’t name the training baseline.

**JORDAN:** I wouldn’t combine those into a claim that Graviton made training ten times faster. OpenAI reported a real workload experience, but without a baseline or deployment details it doesn’t give other teams a reproducible comparison.

**MIKE:** Garman described work to bring OpenAI Daybreak models into AWS Continuum, without separate eligibility or availability terms. Altman argued that knowing what’s actually deployed helps a security team prioritize two findings of apparently similar severity. He also said OpenAI GPT-six Cyber was available on Bedrock that day to eligible customers, and cited JPMorgan Chase using OpenAI cyber models on Bedrock to find weaknesses in its own software.

**JORDAN:** JPMorgan Chase was a reported customer use, not a demo, but Altman didn’t specify deployment phase or measurable results. And eligibility for GPT-six Cyber on Bedrock doesn’t establish who can use the Daybreak integration or what deployment data it receives.

**MIKE:** Altman said OpenAI plans to release GPT-six point two Cyber soon, with same-day Bedrock availability, and wants the same timing for future cyber models. He also announced up to twenty-five million dollars in AWS credits for eligible customers using the models on Bedrock. He directed attendees to the OpenAI booth but didn’t give a per-customer amount.

**JORDAN:** Same-day availability is a goal for future models and a plan for six point two, not a date or an approval. I’d ask whether existing approvals carry over, what usage the credits cover, and when they expire.

**MIKE:** AWS and OpenAI also announced a joint forward-deployed engineering offering: both vendors work with the customer’s engineers to get an application into production in the customer’s AWS account. Altman cited early results without metrics or terms. He predicted that small teams would attempt scientific and engineering work in twenty twenty-seven that used to take years, and Garman closed by directing attendees to workshops and bringing AWS Heroes on stage.

**JORDAN:** The twenty twenty-seven prediction isn’t a delivery plan, and the engineering offer doesn’t come with a published handoff model in this keynote. I’d ask who qualifies, what the engagement costs, and who owns and operates the application after the vendor engineers leave.

**MIKE:** Looking back across the guest stories, Xu remembered building the first DoorDash site in under forty-five minutes and receiving thirty-five thousand dollars in early AWS credits. The current result he actually quantified was regression detection and weekly software releases, not fleet-wide economics. Mühleisen’s download count was a measure of distribution, while DeSantis’s Ergo comparisons were internal tests, not customer production outcomes.

**JORDAN:** Those are three different kinds of evidence. DoorDash showed a change in a live engineering process, DuckDB Labs described a project and its release, and Amazon gave a benchmark that customers still have to test against their own work.

**MIKE:** The other customer names are worth sorting the same way. Garman named Infor, IBM, and a company transcribed as Luminate Data as early Continuum customers, without customer-specific metrics or rollout details. Delta and Entergy were work in progress, whereas Allianz gave a user count for a live global rollout.

**JORDAN:** A named early customer isn’t evidence of effectiveness or even of which feature is in service. I’d give more weight to Allianz specifying what’s live and where approval still applies than to a list of Continuum customers with no deployment breakdown.

**MIKE:** The largest release gap was that neither Greenlight nor Assurance got a formal status. AWS didn’t give Greenlight enforcement latency, regional or pricing details, or say what happens when the enforcement service is unavailable. Continuum had an unnamed accuracy benchmark and a threats preview with an unclear line between recommending and executing containment.

**JORDAN:** For Greenlight, the first question is whether a consequential action fails closed when the policy engine is unreachable. For Continuum, it’s whether the security team can keep production response recommendations-only and verify that setting in the audit record.

**MIKE:** The other gaps affect whether the economics travel. AWS didn’t give enough about Athena’s T-P-C D-S setup, compatibility, or billing to project its savings, and Context’s free graph creation and storage didn’t price indexing, refresh, retrieval, or connector use. Amazon’s Ergo holdbacks were private, and Turbo came without prompt sizes, concurrency, time to first token, or price.

**JORDAN:** This is where I’d avoid turning keynote figures into one business case. I’d ask for Athena query-by-query timings and pricing assumptions, a Context cost breakdown for each source, and quality thresholds and quotas for both Ergo serving modes.

**MIKE:** My first practical test would be an analytics workload with reads near DuckDB’s reported one-hundred-megabyte median, then a separate test for the expensive outliers. Put load on it with agent fan-out, not a person’s query cadence. For Context, I’d pick a few disputed definitions and ask AWS to show source permissions and versioning or rollback of corrections across AWS, Snowflake, and Databricks.

**JORDAN:** My inference test would compare Ergo at four hundred tokens per second with the incumbent on cost per accepted result, then try Turbo separately only if decode is limiting the workflow. I’d also test Bedrock Gateway with concurrent requests at a hard dollar limit and verify which budget controls extend to self-hosted and other-cloud models.

**MIKE:** My bigger takeaway is to pilot identity, spend, and permission to act as three separate controls. Take a constraint as concrete as Delta’s same-flight rule, try a denied action and an exhausted budget, and check whether Greenlight sees every path to the external API. Ask what CloudTrail or Assurance can export for blocked actions, retries, and calls routed through third-party tools.

**JORDAN:** I’d borrow Allianz’s distinction: widen low-risk access before widening permission to act. For Continuum, start with a bounded inventory or package-screening pilot, and confirm eligibility, data handling, and approval controls before using GPT-six Cyber or enabling any live response. The thing to take away from Greenlight is not that the agent can be trusted on its own; it’s that the agent shouldn’t be the one deciding whether a rule applies.

**MIKE:** That's a wrap on today's SlackCast. Head over to PodSlacker dot com slash SlackCasts for the written summary, visual key moments, and an AI chat to dive even deeper into today's topic. Until next time — slack off smarter.

