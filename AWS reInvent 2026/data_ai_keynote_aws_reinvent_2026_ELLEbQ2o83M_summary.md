# AWS re:Invent 2026 - Data & AI Keynote

**Source:** https://www.youtube.com/watch?v=z8R2Bu9C7y8  
**Video ID:** `ELLEbQ2o83M`

---

## Overview

At the AWS re:Invent 2026 Data & AI Keynote, Swami Sivasubramanian, Andy Warfield, and Francesca Vazquez argued that getting agents into production is less a model problem than a data infrastructure problem. They organized the keynote around three changes: databases that can keep up with agent-driven development, analytics that can run where the work happens, and shared context that tells agents what business data means. Hannes Mühleisen demonstrated DuckDB on a laptop, while Delta’s Brittany Doncaster and Cox Automotive’s Marianne Johnson explained why their companies paused to put controls in place before expanding agent use. The most consequential proposal is AWS Context: if it can make business definitions reusable without widening access, teams can stop encoding the same rules in every agent, but the keynote’s invoice demo is a reason to test that proposition, not proof that it holds in production.

## Highlights

### Why agent demos stall in production

- **The production gap.** Sivasubramanian cited a Gartner survey of more than 2,000 CIOs and executives: their companies had roughly quadrupled AI use cases, but success rates had not moved. He contrasted that with demos that break on real data or get stuck in security review because the trust model is unresolved. [02:55]
- **Amazon Stores’ internal agent.** Sivasubramanian said more than 2,700 Amazon teams adopted an agent that one Stores team built for recurring work such as ticket triage and morning sprint recaps. [04:01]
- **AWS Quick usage.** Sivasubramanian said users delegated more than 140 million tasks to Quick in 2026 alone. Later, he separately cited tens of billions of Quick requests in 2026; requests and delegated tasks were presented as different measures. [04:01]
- **AWS Transform.** Sivasubramanian said the modernization service had saved customers the equivalent of 1,674 years. He did not give the measurement period or calculation. [04:01]
- **Kiro.** Sivasubramanian said Kiro had handled nearly 8 billion model requests, without specifying the measurement period. [04:34]
- **The DynamoDB precedent.** Sivasubramanian recalled a 2009 cloud database strategy exercise with Raju Gulabani that produced a six-pager behind DynamoDB, Aurora, and ElastiCache. He said DynamoDB, the first project out of that exercise, now scales to a billion requests per second. [07:11]

### Aurora for agent-driven development

- **The workload AWS designed for.** Sivasubramanian said one of his teams averaged about 112 commits an hour. At that pace, he argued, waiting for a DBA to copy, restore, and scrub a database forces a choice between testing late with realistic data and breaking other people’s work in a shared test database. [10:53]
- **Database Branching for Aurora PostgreSQL.** Announced in **preview**, it gives each agent an isolated branch of current production data and schema. A branch inherits cluster and network settings, applies dynamic data masking, and scales compute with test activity. Sivasubramanian described wiring branches into GitHub Actions or AWS CodePipeline so a pull request creates a branch and completion deletes it. [13:02]
- **Data Groups for Amazon Aurora.** Announced in **preview**, the feature puts thousands of data groups in one cluster while retaining a separate encryption key and independent backup and restore for each. Sivasubramanian said a group that outgrows the shared cluster can typically move to another in seconds. [15:37]
- **Aurora PostgreSQL integration with S3 Tables.** Announced in **preview**, the integration continuously replicates selected Aurora data into Apache Iceberg tables in S3. Sivasubramanian said the data is ready within minutes for Athena, EMR, Redshift, or another compatible engine. He described the connection as working in both directions but explained only the Aurora-to-S3 replication mechanism. [17:19]

### Catalog discovery and operational metadata

- **Automatic catalog registration.** Warfield said AWS had spent the past year making 57 kinds of data assets across 16 services show up automatically when created. His point was that an agent can only work with assets it can discover; it cannot wait for someone to register them. [26:11]
- **System tables.** Warfield said AWS extended the S3 Metadata pattern to more than 100 system tables across 20 services, with operational metadata landing as open Iceberg tables in the customer’s account. In his example, an agent joined the catalog with Athena, Redshift, and EMR query histories and S3 inventory to find about a petabyte of tables nobody had queried since August. [26:43]
- **Catalog write-ahead log on S3.** Warfield said AWS took a pattern it had seen at WarpStream, Turbopuffer, SlateDB, and Supabase: keep a snapshot in S3, stream changes to a low-latency write-ahead log, and use S3 for recovery. AWS saw about a 10× increase in catalog transactions per second after reworking the catalog, he said. Keeping the state in Iceberg also lets customers read it without using the AWS catalog. [28:17]

### DuckDB on a laptop

- **Vectorized execution.** Mühleisen contrasted row-at-a-time processing with DuckDB’s parallel, pipelined batches sized to fit CPU cache. He said the former might get 5–10% CPU utilization and the latter can approach 100%; he did not present a controlled comparison for those figures. [31:50]
- **Inspect the input before converting it.** Mühleisen started with about 300 GB of vessel data in 365 CSV files. He pointed DuckDB at a single file, inferred the schema without configuring a CSV dialect, counted about 9 million rows for the day, then used a single-pass summary to inspect statistics including quantiles and null percentages. [32:52]
- **Change the format, then rerun the query.** He grouped by vessel name on one day, then tried a month of CSVs and converted that month to Parquet live. The annual Parquet conversion was done before the demo; on that prepared dataset, the same string aggregation ran over 3 billion rows in two seconds on his MacBook. [34:58]
- **Join and aggregate the full year.** He joined vessel positions to geographic bounding boxes for U.S. ports, filtered for moving vessels of a specified length, and counted distinct ships by day and port. The initial estimate was 2.5 minutes; the demonstrated run finished in 13 seconds. [37:07]
- **Run a window function over the result.** The day-over-day comparison ran in 0.03 seconds on the derived port table, not the original 3 billion rows. Mühleisen used it to find a dip in New York vessel movements that he attributed to a blizzard. [38:39]
- **Claude and DuckDB demo.** Mühleisen showed an interactive site that Claude produced from a single request to find fast, sustained boat trips in U.S. waters using the year’s data. He presented it as one example, not a measured success rate. [39:11]

### DuckDB Scales and Athena

- **Why distribute at all.** Warfield relayed Mühleisen’s estimate that more than 95% of queries can run on one host, then noted that the remaining less than 5% account for the majority of bytes processed in services such as Athena. [40:44]
- **DuckDB Scales.** The distributed version, announced in the prior day’s keynote, borrows task-scheduling ideas from Spark and runs DuckDB as the worker engine. Warfield described a shared fleet that assigns workers as a scan fans out and returns them as the query contracts. DuckDB Labs plans to release the code into open source when the new Athena version goes generally available **early next year**. [41:14]
- **DuckDB-powered Athena.** Warfield said the new Athena version had been in **public preview** since the prior day, with general availability planned for **early next year**. The development model he described was to use the same DuckDB query code on a laptop and at Athena scale. [42:19]

### Data permissions at the storage boundary

- **Data grants.** In Warfield’s design walkthrough, a grant for a Parquet object lives at the data, not inside DuckDB. S3 can allow a whole-object GET directly. For a grant scoped to one column, S3 refuses the raw GET and returns the policy’s list of trusted engines; DuckDB can then route the query to Athena, a customer-written Lambda filter, or an external engine to enforce the restriction. Data grants are **still in development**. [47:29]
- **Open-source grants policy language.** AWS plans to open source the policy language **as a reference early next year**, then gradually roll grants into its services. Warfield did not say which services would get them first. [50:35]

### Delta’s preflight checklist for agents

- **Data readiness and delegated identity.** Doncaster said Delta starts by checking the data and semantic layer, then uses on-behalf-of token exchange so the human’s identity follows every agent and tool call. If an agent changes a booking, the downstream system authorizes the human requester and the audit log names that person. Delta’s agents run supervised today. [54:12]
- **Gateway and enterprise registry.** Every Delta agent, MCP tool, and knowledge base is reached through one gateway, which only allows access approved in the enterprise registry. [55:15]
- **One path to production.** Delta requires agents and MCP servers to use a centrally defined pipeline. Tests, code coverage, evaluations, observability evidence, and security scans must pass; teams cannot override the gates. [55:47]
- **AWS Greenlight.** Doncaster said Delta was introducing AWS Greenlight alongside AI-as-judge evaluations to add deterministic checks. The closing AWS stack diagram also put Greenlight in the trust layer, but the keynote did not detail its checks or give a release status. [56:17]
- **Replay, canary, and rollback.** Delta captures end-to-end traces and replays sessions when something looks wrong. It scores a sample of production sessions for correctness, grounding, and tool choice, and rolls back canary traffic automatically if quality drops. [56:51]
- **Delta’s own kill switch.** Doncaster said the gateway can block traffic within seconds. One live evaluation threshold warns operators and another trips the switch; operators can also stop a single tool, an agent, or the whole gateway by hand. Delta built this itself. [57:22]
- **First production rollout.** Delta trained architects and AI champions first, adopted spec-driven development, and made tracing, evaluations, and the kill switch part of its developer platform. Doncaster said the first agent went from plan to production in two months. [58:22]

### AWS Context: a shared layer for business meaning

- **AWS Context.** Sivasubramanian described a shared layer that connects business meaning across tables, documents, and SaaS apps, updates it as people correct agents, and returns answers with source provenance under the requester’s permissions. The keynote did not give AWS Context an explicit overall release status. [63:07]
- **Invoice comparison.** With the same question, data, and model, the Context-backed agent found the correct five-day cutoff and returned nine November invoices with its source. The other agent chose a 14-day retry window from Jira and returned eight invoices after 18 calls. AWS said the Context-backed run used less than half the tool calls and less than 25% of the tokens; the keynote showed one comparison. [64:11]
- **Context graph.** It starts with structure from the AWS Glue Data Catalog, then infers connections across documents and applications. The example was recognizing that a billing wiki and a Jira ticket describe the same cutoff and flagging their conflicting definitions for resolution. [68:28]
- **Built-in retriever.** Agents can use the retrieval API or MCP after the sources have been connected once. In the active-customer example, the retriever found the definition in a knowledge base, customer records in Aurora, and purchase data in S3 Tables, then returned a cited answer. [69:00]
- **Drift review.** Context scans for duplicate, conflicting, stale, or ambiguous definitions and proposes fixes for the team to approve. [70:01]
- **Reusable skills.** With customer opt-in and team approval, Context can turn a successful retrieval path into a skill for later agents. Sivasubramanian said expert corrections also carry forward. [70:31]
- **Custom ontologies.** Teams can start with AWS’s ontology, bring their own, or have Context draft one for approval. Sivasubramanian’s example changed the definition of an active customer from 30 days to 90 days, with a reviewer approving the change before agents picked it up. [71:34]
- **Authorization and replay.** Sivasubramanian said Context checks access again at the source and records the path, definitions, rules, and sources used so an answer can be replayed. [72:06]
- **Ownership and integrations.** Sivasubramanian said context data stays in the customer account, encrypted at rest and in transit, and is not used to improve models. He named MCP support “from day one” and listed Bedrock, AgentCore, Strands, Claude Code, Kiro, and Quick as ways to work with Context. [73:07]

### AWS Quick: industry packages and live work files

- **AWS Quick’s starting point.** Sivasubramanian traced Context back to QuickSight’s need to distinguish among different definitions of revenue when answering natural-language questions. He said Quick had handled tens of billions of requests in 2026. [73:37]
- **AWS Quick for Industries.** Sivasubramanian said AWS added industry meaning to Quick “this week,” through expert packages that customers can build on with their own business definitions. He did not give a formal release status. [74:44]
- **Life sciences package.** The first Quick for Industries package connects researchers to more than 500 life sciences datasets in the AWS Registry of Open Data and to partner resources in a governed workspace. The keynote did not state separate availability for the package. [75:14]
- **Quick Docs.** Quick administrators could **start signing up for preview access today**, with **availability starting in December**, Sivasubramanian said. Docs were presented as drawing on shared Context rather than relying solely on exported data. [76:18]
- **Quick Sheets.** Sheets will **follow in early 2027**. In the demo, a sheet pulled in email, Slack updates, and Redshift columns; Amazon Finance’s previous workflow was described as starting with exports that were typically two days old. [76:49]
- **Quick Slides.** Slides will **follow in early 2027**. Sivasubramanian also recounted that Quick had proactively researched an overnight Slack debate and sent him a slide before the team reconvened. That was an internal anecdote, not an announcement that proactive slide creation was available to customers. [77:21]

### AWS Ops Agent and Context pricing

- **AWS DevOps Agent in production.** Sivasubramanian said thousands of customers used the predecessor in production and cited complete disaster recovery in less than 40 minutes. He did not identify the customer, scenario, or previous recovery time. [78:52]
- **AWS Ops Agent.** The successor to DevOps Agent is **now generally available**. Sivasubramanian said it reviews changes before production and proposes fixes that an operator can approve. It uses shared context so teams can connect tools once rather than give each specialist a separate integration. [80:26]
- **AI workload and architecture expertise.** These were named as domains Ops Agent goes deeper on; the keynote gave no separate release status or performance data for either. [80:58]
- **Ops Agent networking.** Networking specialist capabilities were identified as **in preview**. [80:58]
- **Ops Agent FinOps.** FinOps specialist capabilities were also identified as **in preview**. [80:58]
- **Free Context graph creation and storage.** AWS said it was making it free to create and store context graphs **across supported AWS databases and analytics services**. The statement did not cover retrieval, use of third-party sources, or other usage charges. [81:31]

### Field lessons from Rio Tinto, the NBA, and Marsh

- **Rio Tinto mapped before modernizing.** Vazquez said the mine-to-ship supply chain ran on a 30-year-old estate with more than 5,000 tables, 80 schemas, and over 140 applications. Manual mapping took months and remained incomplete; she said agents mapped the estate and its hidden dependencies and rules within weeks, producing context that later modernization projects could reuse. [83:05]
- **The NBA defined correctness with domain experts.** Vazquez said engineers applied basketball logic to live tracking data and achieved over 97% accuracy on all shots. She did not give the prior accuracy, the evaluation period, or a more precise definition of the metric. [84:09]
- **Marsh built audit controls first.** Vazquez said Marsh reached production on its first use case about two months after work began, without having to retrofit audit controls before review. Marsh then continued extending the work independently. [85:13]
- **Forward-deployed engineering.** Vazquez said her team averages more than 5,500 customer engagements a year across over 90 countries. She offered engineering help alongside customer teams and said customers retain the patterns, context, and skills developed with them. [82:33]

### Cox Automotive: prove it in engineering, then pause before scaling

- **The starting point.** Johnson said Cox began unifying data about a decade earlier, decided in 2018 to go all in on AWS, and chose to go all in on agentic AI after re:Invent two years before this keynote. She put the scale at 29,000 employees, 13 major brands, and 17 billion vehicle valuations a year. [87:19]
- **Engineering results, not the target.** Johnson distinguished the goal of moving 20× faster from the results reported so far: the 8,000-person engineering team was moving 40% faster, with a comparable throughput gain and close to a 50% quality gain. She did not define the underlying metrics or time window. People remained accountable for code going into production. [88:26]
- **Virtual Contact Assistant.** Johnson said Cox had more than 100 AI-powered solutions in market and that more than 1,000 dealers used the assistant for AI-powered engagement. She reported 25× faster performance and a 10% lift in engagement, without specifying the timing baseline or measurement period. [89:29]
- **The pause before company-wide rollout.** After engineering proved value, Cox paused to build shared identity, connections, and guardrails so other teams could act on live data safely. Johnson cited model choice through Amazon Bedrock, built-in security, and an existing relationship as reasons Cox chose AWS for the wider rollout and built on AWS Quick. [90:34]
- **Cross-functional production results.** Johnson said teams across the company deployed more than 173 AI-powered processes and saved more than 20,000 hours that year. FP&A used Quick to cut preparation of a CFO deck from more than three days to an hour; another team used it to ask questions of a homegrown system with no API. [93:09]
- **Exploration and plans.** Cox was exploring AWS Context and looking at DuckDB, not reporting a deployment of either. Johnson said she expected agentic AI to reach every part of Cox’s business in 2027. [94:13]

### How AWS put the stack together

- **Infrastructure, context, and trust.** The closing diagram placed cloud and AI infrastructure alongside connected databases and analytics, with Context above the data and agents running on AgentCore or across data and models. The keynote put trust, governance, and security under the whole stack and named Greenlight as part of the trust layer. [97:19]

## Speakers, Guests and Customers

- **Swami Sivasubramanian, VP of Agentic AI and Emerging Technologies, AWS.** Led the keynote, introduced the three Aurora previews, demonstrated AWS Context with the November invoice comparison, and announced AWS Ops Agent’s general availability. [00:45]
- **Andy Warfield, analytics presenter, AWS.** Described the catalog rewrite and its reported 10× TPS increase, outlined the DuckDB-powered Athena preview, and walked through the proposed S3 data grants design. [18:20]
- **Hannes Mühleisen, co-founder of DuckDB Labs and creator of DuckDB.** Demonstrated a two-second aggregation and a 13-second geographic join with a distinct aggregate on 3 billion rows on a MacBook. The full-year data had already been converted to Parquet. [30:49]
- **Brittany Doncaster, Chief Architect, Delta Air Lines.** Presented Delta’s production controls and reported two months from plan to production for its first agent. The gateway kill switch was built by Delta, not supplied out of the box. [51:37]
- **Francesca Vazquez, VP of Frontier AI Engineering and Services, AWS.** Presented the Rio Tinto, NBA, and Marsh field examples and interviewed Cox Automotive’s Marianne Johnson. She said her team averaged more than 5,500 customer engagements a year. [82:03]
- **Marianne Johnson, EVP and Chief Product Officer, Cox Automotive.** Reported the engineering and company-wide rollout results, including more than 173 AI-powered processes and 20,000 hours saved that year. She described AWS Context and DuckDB as explorations, not production results. [86:49]
- **NTT DoCoMo, telecom customer.** Sivasubramanian said it used agents to deploy 5G networks 80% faster; he gave no prior duration or timeframe. [01:19]
- **PGA Tour, sports customer.** Sivasubramanian said it wrote tournament coverage up to 10× faster, with no absolute timings stated. [01:53]
- **UC San Diego Health, healthcare customer.** Sivasubramanian said patient-call agents saved up to 630 staff hours per week. He did not provide the call volume or previous staffing baseline. [01:53]
- **Amazon Stores, internal adopter.** A team built an agent for recurring tasks; Sivasubramanian said more than 2,700 teams across Amazon started adopting it. [03:29]
- **Rio Tinto, modernization customer.** Vazquez cited a completed mapping exercise: weeks with agents versus months and incomplete coverage by hand. She did not say the underlying estate had already been modernized. [83:05]
- **National Basketball Association, live tracking customer.** Vazquez credited work with league experts for over 97% accuracy on all shots. The keynote did not specify whether the result came from production or a narrower evaluation. [84:09]
- **Marsh, enterprise customer.** Vazquez said Marsh reached production on its first use case in about two months by building audit controls in from the start, then extended the work on its own. [85:13]

## Announcements

| Area / Product | Announcement | What it is | Status as stated | Why it matters and what to check |
| --- | --- | --- | --- | --- |
| Amazon Aurora | Database Branching for Aurora PostgreSQL [13:02] | Isolated branches inherit parent cluster and network settings, apply dynamic masking, and can follow a pull request’s lifecycle. | Preview | Useful for testing schema changes on realistic data. Verify masking coverage, branch deletion behavior, pricing, and supported versions and regions; none were specified. |
| Amazon Aurora | Data Groups for Amazon Aurora [15:37] | Thousands of groups can share a cluster while retaining separate encryption keys and backup and restore. AWS said a group can typically move between clusters in seconds. | Preview | Test isolation under load and measure downtime on a move. Pricing, regions, and eligibility were not stated. |
| Aurora / S3 Tables | Aurora PostgreSQL integration with S3 Tables [17:19] | Continuously replicates selected data to Apache Iceberg tables that AWS said become queryable within minutes. | Preview | Can remove a replication pipeline. Check schema changes, deletes, lag, and what “connected in both directions” means. Pricing, regions, and eligibility were not stated. |
| AWS catalog | Automatic asset registration [26:11] | AWS said 57 asset types across 16 services are registered automatically when created. | Not stated; described as work done over the past year | Compare the supported asset list with what agents actually need to find, including across accounts. Pricing and regional coverage were not stated. |
| AWS operational metadata | System tables [26:43] | More than 100 system tables across 20 services put metadata in open Iceberg tables in the customer account. | Not stated; described as extended “this year” | Check retention, freshness, cross-account visibility, and storage and scan charges. Pricing and regions were not stated. |
| DuckDB Labs | DuckDB Scales [41:14] | Distributed execution uses DuckDB workers and a shared fleet that can grow and shrink within a query. | Code release into open source planned when the new Athena goes GA “early next year” | Check deployment requirements and feature parity with local DuckDB. The license, exact date, and separate hosted availability or pricing were not stated. |
| Amazon Athena | DuckDB-powered Athena [42:19] | New Athena version running on DuckDB Scales. | “Available in public preview” as of the prior day; GA planned “early next year” | Run representative SQL in both engines before migrating. Preview regions, pricing, and compatibility limits were not stated. |
| S3 data permissions | Data grants [47:29] | Whole-object requests can be served by S3; approved engines can apply finer filtering when S3 denies a raw request. | “Still in development” | Promising if policy can follow data across engines. Check how trusted engines are approved and audited. Service rollout dates, regions, and pricing were not stated. |
| S3 data permissions | Open-source grants policy language [50:35] | AWS plans to publish the policy language as a reference before rolling grants into services. | “Early next year” for the reference | Useful for reviewing policy semantics before adopting the design. The license and exact date were not stated, and reference publication is not service availability. |
| AWS Context | AWS Context [63:07] | Shared business context graph and retrieval layer for structured and unstructured sources, with source-level access checks and replay. | Not stated | Pilot on definitions that actually conflict across teams. Connector coverage, overall availability, regions, and pricing beyond graph creation and storage were not stated. |
| AWS Quick | AWS Quick for Industries [74:44] | Adds industry-specific expert packages that customers can extend with their own business meaning. | Not stated; AWS said it added the industry layer “this week” | Ask what is reusable out of the box versus what the customer has to curate. Pricing, availability terms, and regions were not stated. |
| AWS Quick for Industries | Life sciences package [75:14] | First industry package; connects to more than 500 life sciences datasets and partner resources in a governed workspace. | Not stated | Check the dataset and partner catalog, provenance, and any separate terms. Pricing and regions were not stated. |
| AWS Quick | Quick Docs [76:18] | Documents that draw on shared AWS Context. | Quick administrators can “start signing up for preview access … today,” with “availability starting in December” | Administrators can request access; verify whether connected updates require approval and how sharing permissions work. Pricing and regions were not stated. |
| AWS Quick | Quick Sheets [76:49] | Spreadsheet demo pulled updates from email and Slack and columns from Redshift. | “Will follow in early 2027” | Test provenance and whether updates are reviewable before they change a live sheet. Release stage, exact date, pricing, and regions were not stated. |
| AWS Quick | Quick Slides [77:21] | Slides are the presentation component of Quick’s productivity tools. | “Will follow in early 2027” | Check whether the proactive slide workflow in the internal anecdote will be included. Release stage, exact date, pricing, and regions were not stated. |
| AWS operations | AWS Ops Agent [80:26] | Successor to DevOps Agent; reviews changes, proposes fixes for human approval, and shares connected tools across specialists. | “Now generally available” | Ask how existing DevOps Agent configurations migrate and where approvals are enforced. Pricing and regions were not stated. |
| AWS Ops Agent | Networking expertise [80:58] | Networking specialist capability within Ops Agent. | “In preview” | Ask what topology data and tools it supports and whether it recommends or can make changes. Pricing, regions, and enrollment limits were not stated. |
| AWS Ops Agent | FinOps expertise [80:58] | FinOps specialist capability within Ops Agent. | “In preview” | Ask which cost sources and account boundaries it understands. Pricing, regions, and enrollment limits were not stated. |
| AWS Context | Free graph creation and storage [81:31] | Free to create and store context graphs across supported AWS databases and analytics services. | “Making it free” across supported services; no rollout date stated | Ask for the supported-service list and separate rates for retrieval, external connectors, queries, or model calls. Regions and quotas were not stated. |

*Status is as stated in the video and has not been checked against published release notes.*

## What Was Missing or Unclear

- **AWS Context’s availability and full cost.** The keynote gave neither an overall release status nor a price for retrieval. Free graph creation and storage was scoped to supported AWS databases and analytics services, while the demo and architecture discussion also relied on sources such as Jira, SharePoint, and Salesforce.
- **The Aurora previews left operational questions open.** AWS did not specify supported versions or regions, masking limits, recovery objectives for Data Groups, or an end-to-end replication lag distribution. The “both directions” claim for Aurora and S3 Tables was not explained in the same detail as outbound replication.
- **The DuckDB demo was not a migration benchmark.** The two-second result used preconverted Parquet and came from one live run. The keynote did not give the full-year conversion time, laptop configuration, cache conditions, or a like-for-like Athena comparison.
- **Policy portability is still a design, not a service rollout.** AWS explained how S3 would redirect a column-restricted request to a trusted engine, but not how engines would be certified, how cached data would be handled after revocation, or where grants would ship first.
- **Several customer metrics lack definitions or baselines.** Cox’s nearly 50% quality gain, the NBA’s over 97% shot accuracy, and the under-40-minute disaster recovery example do not have enough measurement detail to use as planning assumptions.
- **Greenlight’s role was clearer than its capabilities.** Delta described deterministic evaluation alongside AI judges, and AWS placed Greenlight in the trust layer. Neither specified what checks it runs, how they are authored, or its release status.

## Key Takeaways

- **Gate database previews on your security requirements.** Try Aurora Branching on a schema-changing pull request, but prove that production-derived sensitive fields remain masked and that a closed pull request leaves no branch behind.
- **Test two different Aurora problems separately.** Use Data Groups to evaluate isolation and individual restores for many small workloads; use the S3 Tables integration to measure replication lag and verify which transformation pipelines it would actually replace.
- **Split analytics evaluation by workload size.** Reproduce your common queries locally in DuckDB and use the Athena preview for the outliers that dominate bytes processed. Include raw-data conversion and cold-cache runs instead of comparing only the prepared Parquet query.
- **Keep your own copy of the evidence.** Use the Iceberg-backed catalog metadata and system tables to test a cross-engine question, such as which tables have gone unqueried for 90 days, and verify that the answer is reproducible without the catalog.
- **Pilot Context where a rule is disputed.** Pick a case like the five-day billing cutoff versus the 14-day retry window. Score correctness, source citations, permission failures, tool calls, and tokens across repeated runs, not a single successful answer.
- **Build Delta’s stop path before granting write access.** Carry user identity through tool calls, test replay and canary rollback, and show that an operator can stop one tool without shutting down every agent behind the gateway.
- **Separate what you can buy from what you can only test.** Ops Agent was described as generally available, networking and FinOps as previews, and Quick Sheets and Slides as following in early 2027. Evaluate the available path without assuming the adjuncts are ready.
- **Follow Cox’s rollout sequence, not its 20× target.** Start with one engineering workflow, define quality before measuring speed, then pause before broad rollout to make identity and guardrails reusable across functions.

## Questions to Follow Up

- **For the Aurora team:** Which PostgreSQL versions and regions support each preview, what does a branch cost at idle, and how are masking rules tested and enforced when agents change a schema?
- **For the Athena and DuckDB Labs teams:** Which SQL, connectors, and permissions behave differently between local DuckDB and the Athena preview, and how does billing account for burst capacity on the shared fleet?
- **For the AWS Context team:** If Finance and Sales legitimately use different definitions of “active,” can both be governed without a global override? How quickly do definition changes and revoked source permissions reach cached results and approved skills?
- **For the S3 data grants team:** What will a customer-written Lambda or external engine have to prove before it can filter a restricted object, and how will enforcement and revocation be audited?
- **For the Ops Agent team:** What migrates from DevOps Agent, which fixes require human approval, and which connectors and permissions are shared with networking and FinOps while those capabilities are in preview?
- **For your platform team:** Can you demonstrate Delta’s warning threshold, automatic rollback, and per-tool kill switch on an agent that changes production state, with the requester’s identity visible all the way through the replay?

## Notable Quotes

- “I attribute it to what you see is the Instagram version of AI.” Swami Sivasubramanian [02:25]
- “Everything in the catalog, we believe, should be available to you without the catalog.” Andy Warfield [29:47]
- “The checklist is how we go fast.” Brittany Doncaster [52:40]
- “We designed how to stop an agent before we ever let one start, and that is something that we built ourselves at Delta.” Brittany Doncaster [57:22]
- “We paused scaling to get the foundation right before we unleashed it across the entire company.” Marianne Johnson [91:05]

---

## Podcast Script

**MIKE:** Welcome to Episode 23 of SlackCasts by PodSlacker — where AI does the watching so you can do the listening. If you want a richer experience with today's episode, visit PodSlacker dot com slash SlackCasts — you'll find a written summary, key frame moments from the video, and an interactive AI chat to explore the topic as deep as you like. Now let's get into it.

**JORDAN:** At the twenty twenty-six AWS re:Invent Data and AI keynote, the pitch wasn't that a better model gets your agent into production. It was that the agent needs data it can find, interpret, and use under the right permissions.

**MIKE:** Swami Sivasubramanian led the keynote, Andy Warfield took analytics, and Francesca Vazquez brought in the field examples. They made the case in three parts: databases for agent-driven development, analytics where the work happens, and a shared layer for business meaning called AWS Context.

**JORDAN:** Context is the part I'd pay closest attention to. If it can keep the five-day invoice cutoff out of a dozen separate prompts without widening who can see the invoices, that's useful, but the keynote showed one comparison, not a production track record.

**MIKE:** Sivasubramanian set up the problem with a Gartner survey of more than two thousand CIOs and executives. Their companies had roughly quadrupled their AI use cases, he said, but success rates hadn't moved, and he pointed to demos that broke on real data or got stuck in security review.

**JORDAN:** The flat success rate is a useful counterpoint to the volume of launches. It doesn't tell me whether data quality or the unresolved trust model sank any given project, but those are two very different things to fix before approving a rollout.

**MIKE:** Inside Amazon, he said one Stores team built an agent for recurring work, including ticket triage and morning sprint recaps. More than twenty-seven hundred teams across Amazon had started adopting it, according to Sivasubramanian.

**JORDAN:** That's internal adoption, not just a stage demo. But twenty-seven hundred teams starting to use it is a reach metric; I'd want to know how many still depend on it and whether the recurring work actually went away.

**MIKE:** He said users delegated more than a hundred and forty million tasks to AWS Quick in twenty twenty-six. He also cited nearly eight billion model requests for Kiro without a measurement period, and said AWS Transform saved customers the equivalent of one thousand six hundred and seventy-four years without saying how AWS calculated that or over what period.

**JORDAN:** I wouldn't put delegated tasks, model requests, and years saved on the same adoption chart. In particular, the Transform number needs a counterfactual: what would the same modernization work have taken without it?

**MIKE:** His precedent for changing the architecture was a six-pager he and Raju Gulabani worked on in two thousand nine. He said it laid the groundwork for Amazon DynamoDB, Amazon Aurora, and Amazon ElastiCache, and that DynamoDB, the first project out of it, now scales to a billion requests per second.

**JORDAN:** The analogy is that the cloud broke the single-box assumption, and agents are now breaking assumptions about how often humans ask for things. But a billion DynamoDB requests per second doesn't tell you what happens to a relational test environment when dozens of schema changes land together.

**MIKE:** The workload Sivasubramanian used to frame Aurora was one of his teams averaging about a hundred and twelve commits an hour. At that pace, he said, waiting for a DBA to copy, restore, and scrub data means testing late, while sharing a test database means one schema change can disrupt everybody else.

**JORDAN:** I'd separate commit rate from concurrency before sizing anything. A hundred and twelve commits an hour makes the case for automating provisioning, but the actual test is how many production-like environments you need at once and for how long.

**MIKE:** Database Branching for Aurora PostgreSQL was announced in preview. The idea is to give each agent an isolated branch of current production data and schema, with inherited cluster and network settings, dynamic data masking, and compute that scales with test activity.

**JORDAN:** Inherited network settings are useful, but masking is where I'd put the preview through its paces. I'd want to see what happens to sensitive fields when a schema-changing pull request renames them or moves them into a new table.

**MIKE:** Sivasubramanian described wiring the branch lifecycle into GitHub Actions or AWS CodePipeline. Opening a pull request would create the branch, and finishing the work would delete it.

**JORDAN:** I'd test the unhappy path too: a cancelled job, an abandoned pull request, or a teardown that doesn't finish. The keynote gave the intended lifecycle, not a guarantee about orphaned branches or what they cost at idle.

**MIKE:** Data Groups for Amazon Aurora was the second preview. AWS said thousands of groups could share a cluster, each with its own encryption key and independent backup and restore, and that a group could typically move to another cluster in seconds.

**JORDAN:** Separate keys and restores don't answer how two busy groups affect each other. I'd test one group's restore under load and measure the application-visible interruption on a move, not just how long the control-plane operation takes.

**MIKE:** The third preview was the Aurora PostgreSQL integration with Amazon S3 Tables. It continuously replicates selected Aurora data into Apache Iceberg tables that AWS said would be queryable within minutes by Amazon Athena, Amazon EMR, Amazon Redshift, or another compatible engine.

**JORDAN:** That could replace a replication pipeline, but not necessarily its transformations. Sivasubramanian described the connection as working both ways, yet only explained the Aurora-to-S3 path, so I wouldn't design around a reverse path or treat within minutes as a lag guarantee.

**MIKE:** Warfield argued that agents can't wait for someone to register data by hand. He said AWS had spent the past year making fifty-seven kinds of assets across sixteen services appear in the catalog when created, but didn't give that work a formal release status.

**JORDAN:** I'd compare those fifty-seven asset types with the ones an agent actually needs to discover, especially across accounts. A catalog can look complete from the account that owns it and still leave the caller with a very different picture.

**MIKE:** Warfield said AWS had extended the Amazon S3 Metadata pattern to more than a hundred system tables across twenty services that year, without specifying a formal release status. The operational metadata lands in open Iceberg tables in the customer's account.

**JORDAN:** That gives a platform team evidence it can query independently. Before relying on those system tables for an audit or cleanup, I'd check retention, freshness, cross-account visibility, and what it costs to store and scan them.

**MIKE:** His example was an agent joining the catalog's table list with Athena, Redshift, and EMR query histories and S3 inventory. It found about a petabyte of tables nobody had queried since August, according to Warfield.

**JORDAN:** That's a candidate list, not a deletion list. I'd reproduce the ninety-day check directly from the Iceberg metadata and see which engines and accounts the query histories actually cover before calling anything unused.

**MIKE:** AWS also rewrote the catalog using a pattern Warfield credited to WarpStream, Turbopuffer, SlateDB, and Supabase. Keep a snapshot in S3, stream changes to a low-latency write-ahead log, and recover from S3; AWS reported about ten times the catalog transactions per second after the change.

**JORDAN:** That's AWS's own transaction-rate result, and it's not the same as ten times faster discovery for an agent. The detail I'd verify is the Iceberg state Warfield said you can read without going through the AWS catalog at all.

**MIKE:** Hannes Mühleisen, co-founder of DuckDB Labs and creator of DuckDB, took over with a MacBook demo. He contrasted row-at-a-time execution with DuckDB's parallel, pipelined batches sized to fit CPU cache, saying utilization might go from five or ten percent to close to a hundred percent.

**JORDAN:** He didn't show a controlled CPU utilization comparison. I'd take the cache-sized batches and pipelining as an explanation of the design, and judge the performance claim on a workload I can rerun.

**MIKE:** He started with roughly three hundred gigabytes of vessel data in three hundred and sixty-five CSV files. DuckDB inferred the schema from one file without a configured CSV dialect, counted about nine million rows for that day, and produced quantiles and null percentages in a single pass.

**JORDAN:** The nine-million-row inspection is worth more than a throwaway setup step. If you're profiling an unfamiliar CSV before committing to a conversion, the inferred schema and null rates tell you what to check while you're still looking at the original input.

**MIKE:** He grouped one day's rows by vessel name and found null was the most common value. He then tried a month of CSVs, converted the month to Parquet live, and reran the query on the new format.

**JORDAN:** That's the part to copy if you're evaluating this yourself: keep the SQL fixed and change the file format. But charge the CSV-to-Parquet conversion to the workflow, especially if you aren't going to reuse the result many times.

**MIKE:** The annual Parquet conversion had already been done before he went onstage. On that prepared dataset, the same string aggregation ran over three billion rows in two seconds on his MacBook.

**JORDAN:** Two seconds is what the prepared query took in that run, not what it took to turn a year's worth of CSVs into an answer. We didn't get the annual conversion time, the MacBook configuration, cache conditions, or a like-for-like Athena run.

**MIKE:** Then he joined the year's vessel positions to geographic bounding boxes for U.S. ports. He filtered for moving vessels of a specified length and counted distinct ships by day and port; the initial estimate was two and a half minutes, and it finished in thirteen seconds.

**JORDAN:** That thirteen-second run tells me more about the shown join and distinct aggregation than the completion estimate did. I'd still repeat it with my own join shape and data distribution before moving a workload off a cluster.

**MIKE:** His day-over-day window function took zero point zero three seconds on the derived port table, not on the three billion source rows. He used it to find a New York dip he attributed to a blizzard, then showed a site Claude built from one request to find fast, sustained boat trips in U.S. waters.

**JORDAN:** That's two different demonstrations: fast iteration on the port rollup, and a single Claude-generated application using the year's data. For the latter I'd check whether the trips match the intended definitions of fast and sustained; we didn't see a measured success rate.

**MIKE:** Back onstage, Warfield relayed Mühleisen's estimate that more than ninety-five percent of queries can run on one host. He said the remaining less than five percent account for most of the bytes processed in services such as Athena.

**JORDAN:** That makes query count a poor proxy for how much distributed capacity you need. I'd benchmark the frequent requests locally and then pull out the small set of queries that dominate bytes scanned.

**MIKE:** DuckDB Scales, announced in the prior day's keynote, takes scheduling ideas from Spark but runs DuckDB as the worker engine. Warfield described a shared fleet that hands a query more workers during a wide scan and takes them back as the query narrows.

**JORDAN:** Burst capacity is the practical pitch, but the shared fleet raises a billing question. I'd ask how usage is metered while a query fans out and what limits apply when other tenants want the same capacity.

**MIKE:** The DuckDB-powered version of Amazon Athena had been in public preview since the prior day, with general availability planned for early next year. DuckDB Labs plans to release the DuckDB Scales code into open source at that point, and Warfield pitched using the same DuckDB query code on a laptop and at Athena scale.

**JORDAN:** Same query code is a claim I'd test, not a migration guarantee. I'd run representative SQL in both places, compare connectors and permissions, and keep the planned Scales code release separate from anything you can deploy yourself today.

**MIKE:** Warfield then turned to where access policy lives. In his proposed S3 data grants design, a grant for a Parquet object is stored at the data rather than inside DuckDB, and S3 can serve a whole-object GET directly if the grant allows it.

**JORDAN:** That covers the case where S3 understands enough to make the decision itself. The harder design constraint is to make a column-level grant follow the data without letting the requesting agent see the raw object.

**MIKE:** In the one-column example, S3 refuses the raw GET and returns the policy's list of trusted engines. DuckDB can route the query to Athena, a customer-written AWS Lambda filter, or an external engine, which reads the object and returns only the permitted column.

**JORDAN:** In that design, the trusted engine gets access the caller doesn't have, so engine approval is part of the security boundary. I'd ask what a customer-written Lambda has to prove, what gets audited, and what happens to its cached results after revocation.

**MIKE:** Data grants are still in development. AWS plans to open source the policy language as a reference early next year and gradually roll grants into services after that, without naming which ones would get them first.

**JORDAN:** A reference language lets you inspect the policy semantics; it doesn't put enforcement on an S3 object you use today. I wouldn't put a grants dependency on a roadmap until the supported services and trusted-engine requirements are named.

**MIKE:** Delta Air Lines chief architect Brittany Doncaster gave the production counterpart to that design discussion. Delta checks the data and semantic layer first, uses on-behalf-of token exchange to carry the human's identity through agent and tool calls, and runs its agents supervised today.

**JORDAN:** Her booking example makes the distinction concrete. The downstream system authorizes the human requester and logs that person, so the agent isn't borrowing a general-purpose identity that loses the trail of who asked for the change.

**MIKE:** Doncaster said every Delta agent, MCP tool, and knowledge base is reached through one gateway. The gateway only allows access approved in Delta's enterprise registry.

**JORDAN:** That makes the gateway a place to enforce policy, not just publish endpoints. I'd want to see that a newly provisioned MCP tool is inaccessible until the registry approves it and that an alternate route doesn't skip the control.

**MIKE:** There's also one centrally defined production pipeline for agents and MCP servers, with non-overridable gates for tests, code coverage, evaluations, observability evidence, and security scans. Delta was introducing AWS Greenlight for deterministic checks alongside its AI-as-judge evaluations.

**JORDAN:** Doncaster was clear about why Delta wants a deterministic check in the pipeline. She didn't specify what Greenlight checks, how teams author those checks, or its release status, so I wouldn't credit it with the rest of Delta's controls.

**MIKE:** Delta captures end-to-end traces and replays a session when something looks wrong. It scores a sample of production sessions for correctness, grounding, and tool choice, and automatically rolls back canary traffic when quality drops.

**JORDAN:** The canary gives the live evaluations a consequence. I'd test whether the trace lets an operator distinguish a bad answer from a bad tool choice, especially if the tool already changed production state before traffic rolled back.

**MIKE:** Delta built a separate kill switch at the gateway that Doncaster said can block traffic within seconds. One live evaluation threshold warns operators, another trips the switch, and an operator can manually stop one tool, one agent, or the whole gateway.

**JORDAN:** The per-tool stop is what I'd ask a platform team to demonstrate. If one tool starts misbehaving, you want to cut off that action without having to take every agent behind Delta's equivalent of the gateway offline.

**MIKE:** Delta trained architects and a cohort of AI champions first, adopted spec-driven development, and embedded tracing, evaluations, and the kill switch in the developer platform. Doncaster said the first agent went from plan to production in two months.

**JORDAN:** That's a reported production rollout, not a two-month estimate for installing an AWS product. The part I'd copy is making those controls show up before a team writes agent code, so a team doesn't have to design a stop path for every release.

**MIKE:** Sivasubramanian came back to show AWS Context as a shared layer linking business definitions across tables, documents, and software-as-a-service apps. AWS said corrections can carry forward and answers cite their sources under the requester's permissions, but didn't give Context an overall release status.

**JORDAN:** That makes the proposal broader than finding the right table in a catalog. A model can land on the right customer table and still count the wrong customers if it doesn't know which business definition of active applies.

**MIKE:** The invoice demo used the same November question, data, and model for both agents. The Context-backed agent got the billing page, table, and columns in one retrieval call, used the five-day cutoff, and returned nine invoices with its source.

**JORDAN:** The important part is that it got the rule right, not that it returned nine instead of eight. I'd want to know how the graph established the billing rule as authoritative before the agent went looking for the cutoff.

**MIKE:** The other agent saw both rules and chose the fourteen-day retry window from Jira, returning eight invoices after eighteen calls. AWS said the Context run used less than half the tool calls and less than a quarter of the tokens.

**JORDAN:** That's one comparison against the unassisted agent AWS chose, not a savings ratio I'd put in a budget. I'd rerun it against an agent given a curated billing definition and track correctness, citations, tool calls, and tokens together.

**MIKE:** The graph starts with structure from the AWS Glue Data Catalog and infers relationships across documents and applications. Sivasubramanian's example was linking a billing wiki and Jira ticket to the same cutoff and flagging the conflicting definitions for someone to resolve.

**JORDAN:** Flagging is the right distinction there. I'd test whether it can tell a contradiction from two valid rules for different events, because a retry window and an overdue cutoff may only look like competing answers.

**MIKE:** The built-in retriever takes calls through a retrieval API or MCP after the sources are connected once. For an active-customer question, it found the definition in a knowledge base, customer records in Aurora, and purchases in S3 Tables, then produced a cited answer.

**JORDAN:** I'd check whether that citation shows both where the number came from and why that definition was chosen. If the requester can't access the purchase records, I'd also want to see how the retriever handles a partial answer or a refusal.

**MIKE:** AWS said Context scans for duplicate, conflicting, stale, or ambiguous definitions and proposes fixes for team approval. With customer opt-in and team approval, it can save a successful retrieval path as a reusable skill, and expert corrections can carry forward too.

**JORDAN:** That can save another agent from rediscovering the same path, but a skill is another place for an old assumption to persist. I'd ask how an approved skill is invalidated when a definition changes or access to a source is revoked.

**MIKE:** Teams can start with AWS's ontology, bring their own, or ask Context to draft one for approval. His example changed the active-customer window from thirty to ninety days, with a reviewer approving it before agents picked it up.

**JORDAN:** A single update is useful if everybody really means the same thing. If Finance legitimately uses ninety days and Sales uses thirty, I'd ask whether both can be governed by scope rather than letting one approved change override the other.

**MIKE:** Sivasubramanian said Context checks access again at the source before presenting data and records the path, definitions, rules, and sources for replay. He said context data stays in the customer's account, is encrypted at rest and in transit, and is not used to improve models.

**JORDAN:** I'd turn the source recheck into an acceptance test. Revoke access after a successful answer, rerun it, and check what happens in the answer, the approved skill, and the replay evidence instead of assuming they all update together.

**MIKE:** AWS named MCP support from day one and listed Amazon Bedrock, Amazon Bedrock AgentCore, Strands, Claude Code, Kiro, and Quick as ways to work with Context. Sivasubramanian traced the idea back to Amazon QuickSight having to work out which definition of revenue a dashboard question meant.

**JORDAN:** The QuickSight example explains why AWS built this, but the list of integrations isn't a release schedule. I'd ask which combinations actually support the same source permissions and replay behavior.

**MIKE:** Sivasubramanian said AWS Quick handled tens of billions of requests in twenty twenty-six, separate from the more than a hundred and forty million delegated tasks he cited earlier. He also said AWS added AWS Quick for Industries that week, with expert packages customers can extend with their own business definitions, but gave no formal release status.

**JORDAN:** Requests and delegated tasks aren't interchangeable, and neither tells me what an industry package saves. I'd ask what comes curated in the package and what still needs a customer to reconcile it with their own definitions.

**MIKE:** The first Quick for Industries package is for life sciences. AWS said it connects researchers to more than five hundred datasets in the AWS Registry of Open Data and to partner resources in a governed workspace, without stating separate availability for the package.

**JORDAN:** Five hundred is a catalog count, not a provenance result. I'd check the actual dataset and partner catalog, the source terms, and which access controls apply in the workspace.

**MIKE:** For Quick Docs, AWS said Quick administrators could start signing up for preview access that day, with availability starting in December. The documents were presented as drawing from shared Context rather than relying solely on exports.

**JORDAN:** Administrator signup isn't the same as broad availability. For Docs I'd ask whether a connected update needs approval and what a recipient sees if the document references a source they can't open.

**MIKE:** Quick Sheets will follow in early twenty twenty-seven. The demo pulled information from email, Slack updates, and Redshift columns into a sheet, against an Amazon Finance workflow Sivasubramanian said typically started with exports already two days old.

**JORDAN:** Fresher data helps, but I'd want to know whether each email, Slack, and Redshift update is attributable and reviewable before it changes a working sheet. The early twenty twenty-seven timing didn't specify a release stage.

**MIKE:** Quick Slides will also follow in early twenty twenty-seven. Sivasubramanian told an internal story about Quick researching an overnight Slack debate and sending him a slide before the team reconvened.

**JORDAN:** That anecdote shows what happened to Sivasubramanian, not what Quick Slides customers will get. I'd ask whether proactive slide creation is part of the planned release and whether a user can control what triggers it.

**MIKE:** On operations, Sivasubramanian said thousands of customers were using AWS DevOps Agent in production. He cited complete disaster recovery in less than forty minutes, without naming the customer, the scenario, or how long recovery had taken before.

**JORDAN:** The recovery anecdote isn't enough to set a recovery objective. I'd need to know what was restored and what counted as complete before comparing it to one of our incidents.

**MIKE:** AWS Ops Agent, the successor, was announced as now generally available. AWS said it reviews changes before production and proposes fixes an operator can approve, with shared context so teams can connect tools once across specialists.

**JORDAN:** That's the available path I'd evaluate first, but shared connections don't tell me where approval is enforced. For an existing DevOps Agent deployment, I'd ask which configurations migrate and which proposed fixes always require human approval.

**MIKE:** AWS named AI workloads and architecture as areas where Ops Agent goes deeper, with no separate status or performance data. Its networking specialist capabilities are in preview, and so are its FinOps specialist capabilities.

**JORDAN:** I'd keep both previews out of the base Ops Agent evaluation. For networking I'd ask which topology sources it supports and whether it can make changes; for FinOps I'd ask which cost sources and account boundaries it understands.

**MIKE:** Sivasubramanian said AWS was making it free to create and store context graphs across supported AWS databases and analytics services. He didn't give a rollout date or extend that statement to retrieval or third-party sources.

**JORDAN:** Free graph storage doesn't tell me the cost of answering a question that touches Jira, SharePoint, or Salesforce. I'd ask for the supported-service list and separate charges for external connectors, retrieval, source queries, and model calls.

**MIKE:** Francesca Vazquez, AWS vice president of Frontier AI Engineering and Services, opened her field segment with Rio Tinto. She said the mine-to-ship supply chain ran on a thirty-year-old estate with more than five thousand tables, eighty schemas, and over a hundred and forty applications.

**JORDAN:** That's a case where I'd want a dependency map before I'd let an agent propose a change. The application count alone makes it hard to infer what a table does from its name or schema.

**MIKE:** Vazquez said manual mapping took months and was still incomplete, while agents mapped the estate and its hidden dependencies and rules within weeks. She described a completed mapping exercise that could inform future modernization, not a completed migration.

**JORDAN:** I'd want a Rio Tinto system owner to validate the dependencies before relying on that map for a cutover. Weeks versus months measures the mapping exercise; it doesn't measure the cost or risk of changing the estate.

**MIKE:** For the National Basketball Association, Vazquez said engineers worked with league experts to apply basketball logic to live tracking data. She reported over ninety-seven percent accuracy on all shots, without saying whether it was a production result or a narrower evaluation.

**JORDAN:** Live input doesn't settle where the evaluation happened. I'd ask what counted as an accurate shot result, the prior accuracy, and which games or time window the ninety-seven percent covered.

**MIKE:** Vazquez said Marsh built audit controls in at the start and reached production on its first use case in about two months, with nothing to retrofit before review. She said Marsh kept extending the work independently, and that her forward-deployed team averages more than fifty-five hundred customer engagements a year across over ninety countries.

**JORDAN:** Marsh is a production example, though we didn't get enough detail to price a similar rollout. Vazquez said customers keep the patterns, context, and skills developed alongside her engineers; I'd ask how that handoff worked and what Marsh could operate on its own.

**MIKE:** Vazquez then interviewed Marianne Johnson, executive vice president and chief product officer at Cox Automotive. Johnson said Cox had spent about a decade unifying data, went all in on AWS in twenty eighteen, and made its agentic AI decision after re:Invent two years before this keynote.

**JORDAN:** That's a material head start for a company Johnson put at twenty-nine thousand employees, thirteen major brands, and seventeen billion vehicle valuations a year. I wouldn't tell a company with fragmented data to expect the same rollout just because it bought the same tools.

**MIKE:** Johnson distinguished Cox's twenty-times-faster goal from the reported results of its eight-thousand-person engineering team. She said it was moving forty percent faster, with a comparable throughput gain and close to a fifty percent quality gain, while humans remained accountable for code going to production.

**JORDAN:** The human accountability is an operating choice I can copy. The nearly fifty percent quality gain isn't a planning input until Cox defines quality, the baseline, and the measurement window.

**MIKE:** Johnson said Cox had more than a hundred AI-powered solutions in market and that over a thousand dealers used its Virtual Contact Assistant. She reported twenty-five times faster performance and a ten percent engagement lift for the assistant.

**JORDAN:** That's an in-market deployment rather than a concept demo, but twenty-five times faster needs a denominator. We didn't hear what was timed, what the old timing was, or how long they measured that engagement lift.

**MIKE:** After engineering showed value, Cox paused to build shared identity, connections, and guardrails for other teams acting on live data. Johnson cited model choice through Amazon Bedrock, built-in security, and the existing AWS relationship as reasons it chose AWS for the wider rollout and built on Quick.

**JORDAN:** That pause is more portable than Cox's choice of vendor. If other teams inherit engineering's identity and connections, I'd check that the guardrails carry over when the workflow changes records rather than just answering questions.

**MIKE:** Johnson said teams deployed more than a hundred and seventy-three AI-powered processes and saved more than twenty thousand hours that year. She said financial planning and analysis cut prep for a CFO deck from more than three days to an hour using Quick, and another team could ask questions of a homegrown system with no API.

**JORDAN:** The CFO deck gives the aggregate hours claim a concrete example to inspect. I'd ask how much of that remaining hour is review, and for the no-API system I'd ask how access and provenance were enforced.

**MIKE:** Johnson said Cox was exploring AWS Context and looking at DuckDB. She expected agentic AI to reach every part of the business in twenty twenty-seven, but did not report production deployments of either Context or DuckDB.

**JORDAN:** So the deployed processes and the CFO deck belong in the rollout evidence, and Context and DuckDB belong in the evaluation column. The fact that Cox appeared in the keynote doesn't turn its twenty twenty-seven expectation into a result.

**MIKE:** In the closing diagram, cloud and AI infrastructure sat alongside connected databases and analytics, with AWS Context above the data and agents running on AgentCore or across data and models. AWS put trust, governance, and security under the whole stack and named Greenlight in that layer.

**JORDAN:** I'd read the diagram as an architecture, not a bill of materials you can buy today. It puts Greenlight in the trust layer, but Delta's account of registry gates and its home-built kill switch was far more specific about what actually ran.

**MIKE:** The opening customer stories deserve that same distinction. Sivasubramanian said NTT DoCoMo used agents to deploy five G networks eighty percent faster, and the PGA Tour wrote tournament coverage up to ten times faster, with no absolute timings for either.

**JORDAN:** Both were described as real use, but the keynote didn't spell out rollout scope or measurement periods. I'd ask which parts of the network deployment or coverage workflow were timed before using either number as a benchmark.

**MIKE:** He also said UC San Diego Health used patient-call agents to save up to six hundred and thirty staff hours a week. That was presented as a customer result rather than an onstage demo, but he gave no call volume, previous staffing baseline, or rollout scope.

**JORDAN:** The words up to matter if you're planning staff capacity. I'd ask what share of calls the agent handles and how much human follow-up is included in those six hundred and thirty hours.

**MIKE:** The main operational blanks are still with the Aurora previews: AWS didn't give supported PostgreSQL versions or regions, masking limits, or Data Groups recovery objectives. It also gave no replication lag distribution for S3 Tables and didn't explain what the reverse direction does.

**JORDAN:** I'd turn those blanks into three separate tests. Open and close a schema-changing branch and look for exposed fields or leftover resources, restore one Data Group while its neighbors are active, and measure S3 Tables lag and behavior on deletes and schema changes.

**MIKE:** For Athena, the public preview was explicit, but AWS didn't specify preview regions, pricing, or compatibility limits, and didn't give a like-for-like comparison with the MacBook. For Context, AWS didn't give overall availability, connector coverage, or a retrieval price.

**JORDAN:** Those are different buying decisions. I'd run an Athena preview comparison cold and include raw-data conversion, but for Context I'd first ask which connectors I can test under real source permissions and how cached results behave when those permissions change.

**MIKE:** Two of the trust stories also need different follow-ups. S3 data grants are still in development with a reference language planned for early next year, while Greenlight was named by Delta and shown in the stack without defined capabilities or release status.

**JORDAN:** For grants I'd ask how a trusted engine is approved and how revocation is audited. For Greenlight I'd ask to see a deterministic check authored, run, and made to fail a deployment gate, rather than inferring that capability from its place on a slide.

**MIKE:** My first practical step would be to pick one Aurora pull request and one set of analytics queries. Ask what a branch costs at idle and which versions and regions support it, then run common SQL locally in DuckDB and use the Athena preview for the outliers that dominate bytes scanned.

**JORDAN:** Mine would be to pilot Context on a disputed rule like the five-day cutoff versus the fourteen-day retry window. Repeat the runs, score correctness and citations, and test whether Finance and Sales can retain different definitions and whether revocation reaches cached results and approved skills.

**MIKE:** For an operations trial, I'd start with the generally available AWS Ops Agent, not assume the networking or FinOps previews are part of the same deployment. Ask what migrates from DevOps Agent, which fixes need approval, and what connectors and permissions the specialists actually share.

**JORDAN:** And before I give an agent write access, I'd ask the platform team to demonstrate Delta's warning threshold, automatic canary rollback, and per-tool kill switch on an agent that changes production state, with the requester visible all the way through replay. Then I'd follow Cox's sequence: prove one engineering workflow against a quality measure you defined up front, and pause before scaling if those controls aren't reusable.

**MIKE:** That's a wrap on today's SlackCast. Head over to PodSlacker dot com slash SlackCasts for the written summary, visual key moments, and an AI chat to dive even deeper into today's topic. Until next time — slack off smarter.

