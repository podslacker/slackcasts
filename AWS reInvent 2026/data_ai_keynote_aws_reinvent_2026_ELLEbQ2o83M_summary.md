# AWS re:Invent 2026 - Data & AI Keynote

**Source:** https://www.youtube.com/watch?v=z8R2Bu9C7y8  
**Video ID:** `z8R2Bu9C7y8`

---

## Overview

AWS’s re:Invent 2026 Data & AI Keynote made the case that getting agents into production is a data infrastructure problem, not just a model or harness problem. Swami Sivasubramanian organized the keynote around databases, analytics, and business context; Andy Warfield and DuckDB creator Hannes Mühleisen went deeper on analytics, while Brittany Doncaster, Francesca Vazquez, and Marianne Johnson brought examples from Delta, AWS customer engagements, and Cox Automotive. The most consequential proposal was AWS Context: a shared place to define what business terms mean, resolve conflicting rules, and give agents cited answers without giving them broader data access. For practitioners, the useful test is whether it can keep definitions, permissions, and evidence consistent across real workflows—not whether it can reproduce the keynote’s invoice demo.

## Highlights

### Why agents stall between demo and production

- **Production is harder than the launch posts suggest.** Sivasubramanian cited a Gartner survey of more than 2,000 CIOs and executives: organizations had roughly quadrupled their AI use cases, but success rates had not moved. He pointed to two common failure points: demos that stop working on real data and deployments that stall in security review because the trust model is unresolved. [02:25]
- **Customer results were presented as exceptions, not typical outcomes.** Sivasubramanian said NTT DOCOMO deploys 5G networks 80% faster with agents. [01:19]
- **PGA Tour.** Sivasubramanian said it writes tournament coverage up to 10× faster. [01:53]
- **UC San Diego Health.** Sivasubramanian said agents answering patient calls save up to 630 staff hours a week. [01:53]
- **Amazon Stores’ internal agent.** An agent that started with recurring work such as ticket triage and morning sprint recaps spread to more than 2,700 teams, according to Sivasubramanian. [03:29]
- **AWS Quick usage.** Sivasubramanian said users delegated more than 140 million tasks to Quick in 2026 alone. [04:01]
- **AWS Transform usage.** Sivasubramanian said the modernization service had saved customers the equivalent of 1,674 years; he did not explain the calculation. [04:01]
- **Kiro usage.** Sivasubramanian said Kiro had handled nearly 8 billion model requests. [04:34]

### Aurora: branches, small databases, and lake integration

Sivasubramanian recalled a 2009 six-pager with Raju Gulabani that informed DynamoDB, Aurora, and ElastiCache. This time, his example was an internal team averaging about 112 commits an hour: at that pace, waiting for a DBA to copy and scrub a database can dictate how fast the team experiments.

- **Database Branching for Aurora PostgreSQL.** Announced in **preview**. Each agent gets an isolated branch of current production data and schema. A branch inherits cluster and network settings, applies dynamic data masking without moving the data, and scales compute with test activity. Sivasubramanian described creating and deleting branches with pull requests through GitHub Actions or AWS CodePipeline. [13:12]
- **Data Groups for Amazon Aurora.** Announced in **preview**. AWS says one cluster can hold thousands of data groups, each with its own encryption key and independent backup and restore. Sivasubramanian said a group can typically move to another cluster in seconds when it outgrows shared capacity. [15:19]
- **Aurora PostgreSQL integration with S3 Tables.** Announced in **preview**. Aurora continuously replicates selected data into Apache Iceberg tables, which AWS says become queryable within minutes by Athena, EMR, Redshift, or another compatible engine. The mechanism described was Aurora-to-S3 replication; the presentation did not explain a reverse write path. [17:01]

### Catalog completeness, system tables, and throughput

- **Automatic catalog registration.** Warfield said AWS had worked across 16 services over the past year to register 57 kinds of data assets automatically, so agents can see newly created assets without waiting for someone to register them. [26:08]
- **System tables.** Warfield said AWS extended the S3 Metadata pattern to more than 100 system tables across 20 services this year. Operational metadata lands as open Iceberg tables in the customer’s account. His example joined the catalog’s table list, query histories from Athena, Redshift, and EMR, and S3 inventory to find about a petabyte nobody had queried since August. [26:39]
- **Catalog rearchitecture.** Warfield cited WarpStream, turbopuffer, SlateDB, and Supabase as examples of the S3 write-ahead-log pattern. AWS rebuilt the catalog around snapshots and a low-latency log and, he said, the team saw about 10× higher transactions per second. He also said the metadata should remain usable without the AWS catalog. [28:14]

### DuckDB on a laptop: what the demo actually measured

- **Vectorized execution.** Mühleisen contrasted PostgreSQL’s tuple-at-a-time execution with DuckDB’s cache-sized batches, pipelined reads, and parallel execution. He characterized the former as often getting 5–10% CPU utilization and said DuckDB’s approach can get close to 100%; no controlled comparison was shown. [31:56]
- **CSV inspection.** The live dataset was about 300 GB across 365 daily ship-tracking CSVs. DuckDB inferred the schema without a manually configured CSV dialect; a `COUNT(*)` on one day returned about 9 million rows. [32:59]
- **Single-pass profiling.** Mühleisen used DuckDB’s summary command to get minima, maxima, quantiles, and null percentages in one pass, then grouped by vessel name. The most frequent name in the one-day file was null. [34:38]
- **Parquet conversion and aggregation.** Mühleisen converted one month of CSVs to Parquet live. The full year had already been converted before the demo; the string-column aggregation over about 3 billion rows then ran in two seconds on his MacBook. That timing did not include the full-year conversion. [35:43]
- **Geographic join.** A join against U.S. port bounding boxes, with filters for movement and vessel length and a distinct ship count by port and day, finished in 13 seconds after an initial estimate of 2.5 minutes. [37:22]
- **Window query.** A day-over-day comparison on the resulting port table took 0.03 seconds. Mühleisen pointed to a New York dip that he attributed to a blizzard. [38:25]
- **Claude and DuckDB.** Mühleisen showed an interactive site made from a one-shot request to find fast, sustained boat trips in U.S. waters using the full year of data. He showed the result, not a measured evaluation of the agent. [38:56]

### DuckDB Scales and Athena

- **DuckDB Scales.** The distributed version of DuckDB was announced in the previous day’s keynote. Warfield described Spark-like task scheduling with native DuckDB workers and a shared fleet that can expand for a scan and give capacity back as a query contracts. DuckDB Labs plans to release the code into open source when the new Athena version goes GA **early next year**. [41:01]
- **DuckDB-powered Amazon Athena.** The new version was **available in public preview** as of the previous day, with GA planned for **early next year**. Warfield said over 95% of queries can run on one host, but the remaining under 5% account for most of the bytes processed in services such as Athena. The idea is to use the same engine locally and at cloud scale without sizing a cluster for the largest scan. [40:30]

### Data Grants and storage-level enforcement

- **Data Grants.** Warfield said the feature is **still in development**. In his example, a grant issued from DuckDB is stored at the S3 data, not in DuckDB. A whole-object grant lets S3 serve the Parquet file directly. For a one-column grant, S3 denies the direct read and returns a policy-defined list of trusted engines; DuckDB can route the query to Athena, which reads the file and returns only the permitted column. Warfield said the trusted filter could also be customer code in Lambda or an external engine. [47:18]
- **Open-source policy language.** AWS plans to open-source the Data Grants policy language **as a reference early next year**, then gradually roll grants into its services. Warfield framed this as separating where a policy is stored and enforced from which engine interprets it. [50:30]

### Delta’s production checklist

- **Data readiness comes first.** Chief Architect Brittany Doncaster compared Delta’s agent release process with roughly 5,000 daily flight check routines and 15 distinct preflight checklists. Delta starts with consistent data and a semantic layer; otherwise, she said, an agent just applies inconsistent rules faster. [52:08]
- **Delegated identity and supervision.** Delta uses on-behalf-of token exchange to carry the human’s identity through every agent and tool. A downstream booking system authorizes the person who requested the change, and the audit log identifies them. Doncaster said Delta’s agents currently run with a human in the loop. [54:22]
- **One gateway and registry.** Every Delta agent, MCP tool, and knowledge base is reached through a gateway that only allows access approved in the enterprise registry. Agents and MCP servers use one centrally defined path to production. [54:53]
- **Build gates and AWS Greenlight.** Builds stop if required evidence—tests, code coverage, evaluations, observability, or security scans—fails. Doncaster said Delta uses AI as a judge in evaluations and is introducing AWS Greenlight for deterministic checks. Teams cannot override a gate. [55:56]
- **Runtime scoring and rollback.** Delta traces requests from the user to the tool and back, can replay sessions, and continuously scores a sample of production traffic for correctness, grounding, and tool choice. New versions go out as canaries and roll back automatically if quality drops. [56:27]
- **Gateway kill switch.** Delta built its own two-threshold system: one threshold warns an operator; the other blocks traffic to the agent within seconds. Operators can also stop a single tool, an agent, or the entire gateway manually. [57:31]
- **Rollout and delivery.** Architects and AI champions proved the approach on real work before coaching peers. Delta’s developer platform provisions agents and MCP servers with tracing, evaluations, and the kill switch already in place. Doncaster said Delta took its first agent from plan to production in two months. [58:34]

### AWS Context: the invoice comparison

- **AWS Context.** Sivasubramanian presented it as a shared layer that connects tables, documents, and SaaS tools to the definitions agents need, carries forward approved expert corrections, and traces answers to sources. He did not state an overall release status. His example of the problem: an agent can find the right customer table and still use the wrong definition of “active.” [62:54]
- **Same question, model, and data.** In the stage comparison, the agent with AWS Context found the billing page, table, and columns in one API call and cited the five-day overdue cutoff, giving the expected count of nine November invoices. The other agent took 18 calls, chose a conflicting 14-day retry rule from Jira, and returned eight. Sivasubramanian said the Context run used less than half the tool calls overall and less than 25% of the tokens. [63:58]

### How Context builds, retrieves, updates, and governs meaning

- **Context graph.** AWS starts from structure in the Glue Data Catalog and infers relationships from documents and business apps. Sivasubramanian used the billing wiki and Jira ticket to illustrate how the graph can flag competing rules for a human to resolve. [68:19]
- **Built-in retriever.** Agents call the retrieval API or MCP instead of implementing per-source logic. In the “active customers last quarter” example, Context finds the definition in a knowledge base, customer records in Aurora, and purchases in S3 Tables, then returns a cited answer. [68:50]
- **Meaning drift checks.** Context scans for duplicates, conflicts, stale definitions, and ambiguous terms, then proposes fixes for team approval. [69:56]
- **Reusable skills.** With opt-in, Context can turn a successful approach into a reusable skill. A team must approve it before later agents use it; expert corrections carry forward as well. [70:28]
- **Ontology options.** Teams can start with AWS’s ontology, bring their own graph, or have Context draft one for approval. Sivasubramanian illustrated changing the definition of “active” from 30 to 90 days once and propagating the approved definition to agents. [71:03]
- **Source-level permission checks and replay.** Context shows agents only what the requesting person can see, rechecks access at the source, and records the sources, rules, and path used to produce an answer. AWS said the business knowledge stays in the customer’s account, is encrypted at rest and in transit, and is not used to improve models. [72:06]
- **Agent integrations.** Sivasubramanian said Context supports MCP from day one and named agents running on Bedrock, AgentCore, Strands, Claude Code, Kiro, and AWS Quick. [73:07]

### AWS Quick: industry data, live documents, and proactive work

- **Quick’s knowledge graph.** Sivasubramanian traced Context back to QuickSight’s need to resolve questions such as which revenue measure a user meant in a quarter-over-quarter comparison. He said Quick handled tens of billions of requests in 2026 alone, a separate metric from the 140 million delegated tasks cited earlier. [73:41]
- **AWS Quick for Industries.** Described as added **this week**, with no formal release label stated. The first expert package is life sciences: it connects researchers to more than 500 datasets in the AWS open-data registry and brings partner capabilities into a governed workspace. [74:48]
- **Quick Docs.** **Quick administrators can start signing up for preview access today, with availability starting in December.** Sivasubramanian introduced Docs as part of Quick’s Context-connected productivity tools. [76:23]
- **Quick Sheets.** **Will follow in early 2027.** The demo showed spreadsheet updates from email and Slack and columns pulled directly from Redshift. AWS did not label the early-2027 milestone as preview or GA. [76:55]
- **Quick Slides.** **Will follow in early 2027.** Sivasubramanian described Quick researching an unresolved internal Slack discussion overnight and sending him a slide he could share, followed by relevant reports daily. He did not give a separate release status for proactive reporting. [76:55]

### AWS Ops Agent and free Context graph creation and storage

- **AWS DevOps Agent adoption.** Sivasubramanian said thousands of customers use the predecessor in production and cited complete disaster recovery in less than 40 minutes, without naming a customer or giving the previous recovery time. [79:03]
- **AWS Ops Agent.** The successor is **now generally available**. It reviews changes before production, investigates issues and proposes fixes users can approve, and shares context and tool connections across specialists instead of making teams connect the same tool repeatedly. [80:39]
- **AI workload specialist.** Sivasubramanian named AI workload expertise as part of Ops Agent’s deeper coverage. He did not give it a separate release label. [80:39]
- **Architecture specialist.** Architecture expertise was also named as part of Ops Agent, without a separate release label. [80:39]
- **Networking specialist.** Explicitly **in preview** within Ops Agent, despite the parent product being GA. [80:39]
- **FinOps specialist.** Also explicitly **in preview** within Ops Agent. [80:39]
- **Free Context graph creation and storage.** AWS said it is making graph creation and storage **free** across supported AWS databases and analytics services. The statement did not extend the free offer to retrieval, connectors, or underlying queries. [81:09]

### Customer work from AWS’s field engineering team

- **Scale of the field work.** Francesca Vazquez said her Frontier AI Engineering and Services team averages more than 5,500 customer engagements a year in over 90 countries. She offered forward-deployed engineers to work alongside customer teams and said the resulting patterns, context, and skills stay with the customer. [82:18]
- **Rio Tinto: map before changing.** Vazquez said agents mapped the dependencies and business rules of a 30-year-old mine-to-ship estate in weeks. Manual mapping had taken months and was still incomplete. The estate included more than 5,000 tables, 80 schemas, and over 140 applications; the resulting map is reusable for modernization projects. [83:20]
- **NBA: define correctness with domain experts.** Vazquez said AWS engineers and the league applied basketball logic to live tracking data and achieved over 97% accuracy on all shots. She did not provide the scoring definition, baseline, or evaluation period. [84:25]
- **Marsh: build the audit into the first release.** Vazquez said Marsh included audit controls from the start, reached production on its first use case about two months after work began, and has continued extending it on its own. [84:59]

### Cox Automotive: scale the platform, not just the number of agents

- **Data groundwork.** EVP and Chief Product Officer Marianne Johnson said Cox began unifying data about a decade ago, moved all-in on AWS in 2018, and decided to pursue agentic AI two years before the keynote. She put the scope at 29,000 employees, 13 major brands, and 17 billion vehicle valuations a year. [87:37]
- **Engineering went first.** Johnson distinguished the **20× speed goal** from results she said Cox has seen: its 8,000-person engineering team was moving 40% faster, with a comparable throughput gain and close to a 50% quality gain. The first wave built controls inherited by later waves; humans remain accountable for production code. [89:09]
- **Virtual contact assistant.** Cox has more than 100 AI-powered customer solutions in market, Johnson said. She reported that the contact assistant reached more than 1,000 dealers, was 25× faster, and lifted engagement by 10%. She did not define the speed baseline or measurement period. [89:41]
- **Pause before company-wide rollout.** Cox stopped scaling temporarily to put identity, connections, and controls into a shared platform. Johnson cited an existing trust relationship with AWS, model choice through Amazon Bedrock, integrated security, and work with AWS Quick as reasons for the platform decision. [90:45]
- **AWS Quick in finance.** Johnson said teams across functions deployed over 173 AI-powered processes and saved more than 20,000 hours that year. In FP&A, she said Quick cut preparation of a CFO deck from more than three days to one hour. [93:20]
- **Access without an API.** Johnson said another team used the new approach to ask longstanding questions of a homegrown system that lacked an API. She described AWS Context and DuckDB as products Cox is **exploring**, not as production deployments, and set a goal for agentic AI to reach every part of the business in 2027. [93:51]

### The closing architecture

- **Where each layer fits.** Sivasubramanian put Aurora and analytics beside cloud and AI infrastructure, AWS Context above the data to supply business meaning, and agent execution above that through AgentCore or other arrangements. He placed Greenlight in the trust layer and treated governance and security as foundations rather than final review steps. [97:01]

## Speakers, Guests and Customers

- **Dr. Swami Sivasubramanian, VP of Agentic AI and Emerging Technologies, AWS.** Led the keynote, argued for data infrastructure designed around agents, announced the Aurora previews and Ops Agent, and presented the AWS Context comparison. [00:45]
- **Andy Warfield, AWS analytics presenter and former UBC professor.** Covered catalog registration and system tables, the roughly 10× catalog throughput result reported by his team, DuckDB-powered Athena, and the design for Data Grants. His AWS title was not stated. [18:38]
- **Hannes Mühleisen, co-founder of DuckDB Labs and creator of DuckDB.** Ran the live laptop demo: two seconds for an aggregation over roughly 3 billion rows in prepared Parquet, 13 seconds for the geographic join, and 0.03 seconds for a window query on the result. [30:55]
- **Brittany Doncaster, Chief Architect, Delta Air Lines.** Described supervised agents, delegated identity, shared release gates, canary rollback, and Delta’s own gateway kill switch. She reported two months from plan to production for Delta’s first agent. [51:37]
- **Francesca Vazquez, VP of Frontier AI Engineering and Services, AWS.** Presented field work with Rio Tinto, the NBA, and Marsh, then interviewed Cox Automotive’s Marianne Johnson. [82:18]
- **Marianne Johnson, EVP and Chief Product Officer, Cox Automotive.** Reported engineering gains and company-wide workflow savings, explained why Cox paused its rollout, and distinguished production use of AWS Quick from exploration of AWS Context and DuckDB. [86:34]
- **NTT DOCOMO.** Sivasubramanian cited 80% faster 5G deployment using agents; he did not specify a timeframe. [01:19]
- **PGA Tour.** Sivasubramanian cited tournament coverage written up to 10× faster; he did not specify a timeframe. [01:53]
- **UC San Diego Health.** Sivasubramanian cited up to 630 staff hours saved per week by using agents to answer patient calls. [01:53]
- **Amazon Stores.** Sivasubramanian said an internal agent for ticket triage and sprint recaps was adopted by more than 2,700 teams across Amazon. [03:29]
- **Rio Tinto.** Vazquez reported a completed mapping project that took weeks versus months for incomplete manual work. She did not say the underlying estate had been modernized. [83:20]
- **National Basketball Association.** Vazquez reported over 97% accuracy on all shots using basketball logic and live tracking data. She did not establish whether this was a pilot or production metric. [84:25]
- **Marsh.** Vazquez said its first use case reached production in about two months with audit controls built in from the start. [84:59]

## Announcements

| Area / Product | Announcement | What it is | Status as stated | Why it matters and what to check |
| --- | --- | --- | --- | --- |
| Aurora PostgreSQL | Database Branching [13:12] | Isolated branches of production data and schema with inherited settings, dynamic masking, and compute that scales with test activity. | Preview | Useful for pull-request tests against realistic data. Check masking coverage, branch cleanup, and idle billing. Pricing, regions, and eligibility were not mentioned. |
| Amazon Aurora | Data Groups [15:19] | Thousands of groups can share a cluster, with separate keys, backup and restore, and group moves AWS says typically take seconds. | Preview | Could avoid one cluster per small app. Ask about noisy neighbors, quotas, move downtime, and supported configurations. Pricing and regions were not mentioned. |
| Aurora PostgreSQL / S3 Tables | Aurora PostgreSQL integration with S3 Tables [17:01] | Continuous replication of selected Aurora data to Iceberg tables, queryable within minutes according to AWS. | Preview | Test lag, schema changes, and deletes before retiring existing pipelines. Pricing, regions, and supported versions were not mentioned. |
| AWS catalog | Automatic asset registration expansion [26:08] | AWS reported automatic registration for 57 asset types across 16 services. | Work reported over the past year; no formal release status stated | Check whether it covers your asset types and account boundaries. The full list, regions, and pricing were not mentioned. |
| AWS analytics metadata | System tables expansion [26:39] | More than 100 operational metadata tables across 20 services, exposed as Iceberg tables in customer accounts. | Extended “this year”; no formal release status stated | Useful for joining query history and storage inventory. Check service coverage, retention, refresh lag, and cost; regions and pricing were not mentioned. |
| DuckDB Labs | DuckDB Scales [41:01] | Distributed DuckDB with native workers and elastic task scheduling. | Open-source code release planned alongside Athena GA “early next year” | If you want to run it outside Athena, check which components and deployment tooling will be released. Licensing and standalone pricing were not discussed. |
| Amazon Athena | DuckDB-powered Athena [42:35] | A new Athena version using DuckDB Scales for distributed execution. | Available in public preview as of the previous day; GA planned “early next year” | Compare SQL compatibility, concurrency, and cost on existing workloads before migrating. Pricing and regions were not mentioned. |
| S3 / data access | Data Grants [47:18] | Policy at the data controls direct reads; a trusted engine can enforce finer filters when storage denies direct access. | Still in development | Promising if different engines must honor one policy. Ask how trusted engines are verified and how revocation works. No service release date, pricing, or regions were given. |
| Data Grants | Open-source policy language reference [50:30] | AWS plans to publish a reference language before gradually adding grants to services. | Planned “early next year” | Check which semantics will be portable and which services will implement them first. Rollout timing and coverage were not specified. |
| AWS Context | AWS Context [62:54] | A graph and retriever for business definitions, cross-source queries, citations, approvals, and source-level access checks. | Not stated | Trial it on conflicting definitions and restricted data. Overall availability, regions, and pricing beyond the graph offer were not stated. |
| AWS Quick | Quick for Industries [74:48] | Industry expert packages starting with life sciences, which connects to more than 500 datasets in the AWS open-data registry. | Added “this week”; no formal release status stated | Check which sources and partner capabilities are included versus separately licensed. Pricing, regions, and other industry schedules were not mentioned. |
| AWS Quick | Quick Docs [76:55] | Documents in Quick that draw on AWS Context. | Quick administrators can sign up for preview access “today,” with availability “starting in December” | Check eligibility, admin controls, and when enrolled users actually get access. Pricing and regions were not mentioned. |
| AWS Quick | Quick Sheets [76:55] | Context-connected sheets; the demo used email, Slack, and Redshift. | “Will follow in early 2027” | Test provenance, edit approval, and what happens when sources conflict. AWS did not specify preview versus GA, pricing, or regions. |
| AWS Quick | Quick Slides [76:55] | Slides in Quick; Sivasubramanian described Quick generating a research slide from an internal Slack discussion. | “Will follow in early 2027” | Ask whether proactive slide creation is included at release and how sharing follows source permissions. Preview versus GA, pricing, and regions were not stated. |
| AWS operations | AWS Ops Agent [80:39] | Successor to DevOps Agent, with pre-production change review, shared tool connections, and fixes users can approve. | Now generally available | Check the migration path, approval boundaries, connector permissions, and audit logs. Pricing and regions were not mentioned. |
| AWS Ops Agent | AI workload specialist [80:39] | Domain expertise for AI workloads in Ops Agent. | No separate status stated; Ops Agent is generally available | Verify which AI services and diagnostics are supported. Specialist pricing and regions were not stated. |
| AWS Ops Agent | Architecture specialist [80:39] | Architecture expertise in Ops Agent. | No separate status stated; Ops Agent is generally available | Ask which checks it runs and whether it can apply changes. Specialist pricing and regions were not stated. |
| AWS Ops Agent | Networking specialist [80:39] | Networking expertise sharing Ops Agent’s context and connected tools. | In preview | Check supported network services and whether the agent can write or only recommend. Preview eligibility, pricing, and regions were not stated. |
| AWS Ops Agent | FinOps specialist [80:39] | Cost-management expertise sharing Ops Agent’s context and connected tools. | In preview | Check billing data access, supported recommendations, and approval controls. Preview eligibility, pricing, and regions were not stated. |
| AWS Context | Free graph creation and storage [81:09] | AWS said graph creation and storage are free across supported AWS databases and analytics services. | AWS said it is “making it free”; no start date stated | Price retrieval, connectors, and source queries separately before budgeting. The supported-service list and regions were not stated. |

*Status is as stated in the video and has not been checked against published release notes.*

## What Was Missing or Unclear

- **Context’s overall release and costs.** The free offer covered graph creation and storage, but the keynote did not establish the service’s release status, supported regions, or what customers pay for retrieval, external connectors, and underlying queries.
- **Context’s evidence was one staged comparison.** The nine-versus-eight invoice result did not test multiple definitions that are legitimately valid for different teams, changes in source permissions, or the behavior when no authoritative rule exists.
- **Aurora’s “both directions” wording was unexplained.** The keynote described selected Aurora data replicating to Iceberg in minutes, but did not show reverse writes, a freshness target, or how schema changes and deletes are handled.
- **DuckDB’s timings were live demo results, not a benchmark.** The full-year Parquet conversion happened beforehand. The transcript did not give the MacBook configuration, cache state, or repeat-run variance. The catalog’s roughly 10× throughput claim likewise had no absolute TPS or workload profile.
- **Data Grants still needs enforcement details.** The one-column example explained denial and routing, but not how external engines are verified, how revocation propagates, or how derived results are governed.
- **Customer metrics used different or unstated baselines.** Cox did not define its near-50% quality gain or 25× assistant speed result; the NBA’s 97% accuracy lacked a scoring definition; and the under-40-minute recovery example did not include a starting point or recovery scope.

## Key Takeaways

- **Choose a Context pilot where the agent can find the right data and still get the answer wrong.** Use conflicting rules like the five-day cutoff and 14-day retry window. Score answer correctness, cited evidence, permission handling, tool calls, and token cost against your current setup.
- **Test Aurora branches in pull-request CI before treating them as a test-data replacement.** Verify masking on fields and joins agents actually use, and make sure canceled or abandoned runs clean up their branches.
- **Treat Data Groups and S3 replication as separate decisions.** Independent keys and restores address isolation and lifecycle; Iceberg replication addresses analytical access. Test for noisy neighbors in one case and acceptable lag in the other.
- **Profile queries by bytes, not just count.** Warfield’s under-5% tail may dominate spend even if most queries fit on a laptop or one worker. Compare local DuckDB and Athena with your own Parquet, joins, concurrency, and biggest scans.
- **Use system tables for a bounded first project.** Join query history and storage inventory to identify unused datasets, as in Warfield’s 90-day example. Validate coverage and ownership before anyone deletes data.
- **Copy Delta’s release controls before removing supervision.** Preserve the human’s identity across tools, trace and replay sessions, evaluate canaries, and rehearse a gateway-level stop. Delta built its own kill switch; don’t assume the platform ships one.
- **Map a legacy system before allowing agents to change it.** Use Rio Tinto’s sequence: inventory dependencies and hidden rules first, have system owners validate the map, and make it reusable across modernization projects.
- **Separate available products, pilots, and goals in the rollout plan.** Ops Agent is GA, but networking and FinOps are in preview; Data Grants is still in development; and Cox’s 20× ambition is not the reported 40% engineering speed gain.

## Questions to Follow Up

- **For AWS Context:** How are conflicting finance and sales definitions scoped and versioned, what happens when a source permission is revoked, and which parts of retrieval or connector usage are billed?
- **For the Aurora team:** Which versions and regions support the three previews, and what are the documented limits for branch masking, data-group moves, and Iceberg replication lag?
- **For Athena and DuckDB Labs:** Which SQL features, connectors, and workload controls differ from existing Athena, and which distributed components will become open source at GA?
- **For the Data Grants team:** How does S3 verify an external engine is still trusted, and what happens to cached or derived data after a column-level grant is revoked?
- **For the Ops Agent team:** Which actions can the GA agent take without approval, how are DevOps Agent connections migrated, and can specialist permissions be isolated or revoked individually?
- **For your platform team:** Can you trace a production write to the requesting person, replay it, and stop just the responsible tool or agent within seconds, as Delta described?

## Notable Quotes

- “If your data infrastructure can't keep up, it becomes the bottleneck for everything you build with agents.” Swami Sivasubramanian [06:40]
- “Everything in the catalog, we believe, should be available to you without the catalog.” Andy Warfield [29:49]
- “We designed how to stop an agent before we ever let one start.” Brittany Doncaster [57:31]
- “Context is now a fundamental building block of your stack.” Swami Sivasubramanian [61:49]
- “If your agent has to pass an audit, build the audit into it on day one.” Francesca Vazquez [85:31]

---

## Podcast Script

**MIKE:** Welcome to Episode 23 of SlackCasts by PodSlacker — where AI does the watching so you can do the listening. If you want a richer experience with today's episode, visit PodSlacker dot com slash SlackCasts — you'll find a written summary, key frame moments from the video, and an interactive AI chat to explore the topic as deep as you like. Now let's get into it.

**JORDAN:** The question I brought to the re:Invent Data and AI keynote was whether AWS could explain why an agent works onstage but fails in production. Did Swami Sivasubramanian have an answer beyond swapping out the model or the harness?

**MIKE:** Sivasubramanian, AWS’s vice president of Agentic AI and Emerging Technologies, made the case that it’s a data infrastructure problem. He organized the keynote around databases, analytics, and business context, with Andy Warfield and DuckDB creator Hannes Mühleisen taking the analytics segment.

**JORDAN:** Of those three layers, business context is the one I’d put under the most pressure. You can find the right customer table and still get the answer wrong because you used the wrong definition of active.

**MIKE:** That’s the problem AWS Context is meant to solve, and it was the most consequential proposal of the keynote. Delta’s Brittany Doncaster and Cox Automotive’s Marianne Johnson gave the production perspective, while AWS’s Francesca Vazquez brought examples from field engineering.

**JORDAN:** My test for AWS Context is whether two teams can keep their own valid definitions, get answers with citations, and not inherit each other’s permissions. An invoice demo can show why that matters without proving it works across an enterprise.

**MIKE:** Sivasubramanian opened with a Gartner survey of more than two thousand CIOs and executives. He said organizations had roughly quadrupled their AI use cases without moving success rates, and he pointed to demos that broke on real data and deployments that stalled in security review.

**JORDAN:** That’s a useful distinction: failing on real data and failing security review are different problems. The Gartner result as presented doesn’t tell us how much either one contributed, or which projects the survey counted as successes.

**MIKE:** He put three better outcomes beside that survey and called them atypical. He said NTT DOCOMO deploys five G networks eighty percent faster with agents, the PGA Tour writes tournament coverage up to ten times faster, and UC San Diego Health saves up to six hundred thirty staff hours a week by using agents to answer patient calls.

**JORDAN:** Those were presented as customer use, not stage demos, but he didn’t spell out rollout scope or a measurement period. And the PGA Tour’s up to ten times faster is a ceiling, not a typical turnaround.

**MIKE:** Inside Amazon Stores, one team built an agent for recurring work like ticket triage and morning sprint recaps. Sivasubramanian said more than twenty-seven hundred teams across Amazon started adopting it.

**JORDAN:** That’s an internal adoption story, not a pilot on a slide. It tells me triage and recaps repeat across teams, but it doesn’t tell me how much work those teams handed off or still had to check.

**MIKE:** He also said users delegated more than a hundred forty million tasks to AWS Quick in twenty twenty-six, and Kiro handled nearly eight billion model requests. For AWS Transform, the modernization service, he claimed the equivalent of one thousand six hundred seventy-four years saved without explaining the calculation.

**JORDAN:** A Kiro model request, a delegated Quick task, and a year supposedly saved by Transform are three different units. The first two tell you about activity, and I wouldn’t put the third into a business case without seeing the math.

**MIKE:** For the database section, Sivasubramanian went back to a two thousand nine six-pager he wrote with Raju Gulabani and colleagues that informed DynamoDB, Amazon Aurora, and Amazon ElastiCache. Then he pointed to a team of his averaging about a hundred twelve commits an hour and asked how that team was supposed to wait for a DBA to copy and scrub a database.

**JORDAN:** A hundred twelve commits an hour doesn’t mean a hundred twelve databases an hour. But for the changes that do need realistic schema and data, a manual copy-and-scrub queue can set the pace for the whole test cycle.

**MIKE:** Database Branching for Aurora PostgreSQL was announced in preview. AWS says each agent can get an isolated branch of current production data and schema, inherit cluster and network settings, apply dynamic masking without moving the data, and scale compute with test activity.

**JORDAN:** Inherited network settings aren’t evidence that masking covers every query a test might run. I’d check sensitive fields in joins and derived outputs, and I’d ask what that scaled-down compute costs when a branch sits idle.

**MIKE:** The workflow he described ties branch creation and deletion to pull requests through GitHub Actions or AWS CodePipeline. Open a pull request and test with its own database branch, then delete the branch when the work is done.

**JORDAN:** The happy path is merge and delete. I’d use that preview to test a canceled job, an abandoned pull request, and a failed cleanup, because those are the branches that could be left holding realistic data.

**MIKE:** Data Groups for Amazon Aurora is a separate preview. AWS says one cluster can hold thousands of groups, each with its own encryption key and independent backup and restore, and a group can typically move to another cluster in seconds.

**JORDAN:** Separate keys and restores solve lifecycle problems, not necessarily noisy neighbors. For that seconds claim, I’d ask how much of the move interrupts traffic, which configurations support it, and where the quotas bite.

**MIKE:** The third preview was Aurora PostgreSQL integration with Amazon S3 Tables. AWS says it continuously replicates selected Aurora data to Apache Iceberg, where Amazon Athena, Amazon EMR, Amazon Redshift, or another compatible engine can query it within minutes.

**JORDAN:** Sivasubramanian said connected in both directions, but the mechanism he described only went from Aurora to S3 Tables. I wouldn’t retire a pipeline until I’d tested lag, schema changes, and deletes, and I wouldn’t infer a reverse write path.

**MIKE:** Warfield picked up with discovery, comparing the catalog’s role to DNS. He said AWS had worked across sixteen services over the past year to register fifty-seven kinds of assets automatically, so new assets show up without someone entering them by hand. He didn’t give the expansion a formal release label.

**JORDAN:** Fifty-seven types is not the same as coverage of your estate. I’d create a representative asset in another account and check what a user can discover, as distinct from what that user can read.

**MIKE:** Warfield said AWS also extended the Amazon S3 Metadata pattern this year to more than a hundred system tables across twenty services, again without a formal release label. The operational metadata lands as open Iceberg tables in the customer’s account.

**JORDAN:** That’s useful because the system tables can be joined to other metadata instead of inspected service by service. But before calling the resulting picture complete, I’d check the tables’ retention and refresh lag.

**MIKE:** His example asked which tables hadn’t been queried in more than ninety days and how much storage they used. It joined the catalog’s table list to query histories from Athena, Redshift, and EMR and to S3 inventory, finding about a petabyte nobody had queried since August.

**JORDAN:** I’d use the petabyte example to generate a review queue, not a delete list. No query in those three histories doesn’t mean no consumer, and I’d want an owner to validate each candidate.

**MIKE:** AWS also rebuilt the catalog core around snapshots and a low-latency write-ahead log, drawing on patterns Warfield sees at WarpStream, turbopuffer, SlateDB, and Supabase. His team reported about ten times the transactions per second, and he said the metadata should be usable without the AWS catalog.

**JORDAN:** I’d evaluate those two claims separately. Reading the Iceberg metadata without the catalog is something I can try directly, whereas ten times the throughput tells me very little without absolute transaction rates and the workload mix.

**MIKE:** To show what one machine could do with that data, Warfield brought out Hannes Mühleisen, co-founder of DuckDB Labs and creator of DuckDB. Mühleisen contrasted PostgreSQL’s tuple-at-a-time execution with DuckDB’s cache-sized batches, pipelined reads, and parallel execution.

**JORDAN:** He characterized PostgreSQL-style execution as often getting five to ten percent CPU utilization and said DuckDB can get close to a hundred percent. That was an explanation of the design, not a controlled comparison, and utilization alone isn’t a latency result.

**MIKE:** The live dataset was about three hundred gigabytes across three hundred sixty-five daily ship-tracking CSV files. He pointed DuckDB at one file without manually setting the CSV dialect, showed the inferred schema, and got about nine million rows from a count.

**JORDAN:** That first step shows how quickly he could inspect an unfamiliar file. I’d still check the inferred types across all three hundred sixty-five days before trusting the yearly output.

**MIKE:** He used DuckDB’s summary command to get minima, maxima, quantiles, and null percentages in one pass. Then he grouped the one-day file by vessel name, and the most frequent name was null.

**JORDAN:** Null winning that group-by was worth keeping in the demo. If I asked an agent for the most common vessel name, I’d want it to distinguish missing data from an actual name rather than just read back the top row.

**MIKE:** Mühleisen started the same query on a month of CSVs, then switched to converting that month to Parquet live. The full year was already converted, and the string-column aggregation over about three billion rows took two seconds on his MacBook.

**JORDAN:** Two seconds was a query over prepared Parquet, not three hundred gigabytes of CSV ingested and analyzed in two seconds. We didn’t get the MacBook configuration, cache state, or repeated timings.

**MIKE:** Next he joined the tracking data to bounding boxes for United States ports. He filtered by movement and vessel length and counted distinct ships by port and day, finishing in thirteen seconds after an initial estimate of two and a half minutes.

**JORDAN:** That was a more involved query than the vessel-name aggregation. I’d still want to see how sensitive those thirteen seconds are to the selectivity of the movement filter and the geometry of the port boxes.

**MIKE:** Once the port-by-day table existed, he ran a window query comparing one day with the next in zero point zero three seconds. He pointed out a dip in New York and attributed it to a blizzard.

**JORDAN:** That timing belongs to the much smaller result table, not another pass over three billion tracking rows. And the New York dip is something the query surfaced, not evidence by itself that the blizzard caused it.

**MIKE:** Mühleisen finished with an interactive site made from one request to Claude using DuckDB and the full year of data. He asked for fast, sustained boat trips in United States waters and showed the resulting site, not an evaluation of the agent.

**JORDAN:** So we saw what an analyst did live in DuckDB and what Claude produced in one example. I’d want labeled trips before I treated that site as evidence that the agent consistently interpreted fast and sustained correctly.

**MIKE:** Warfield’s argument for distributed execution was that more than ninety-five percent of queries can run on one host. According to him, the remaining less than five percent account for most of the bytes processed in services such as Athena.

**JORDAN:** That’s why I’d profile by bytes as well as query count. A workload can look laptop-sized by the number of queries and still be dominated by a handful of big scans.

**MIKE:** DuckDB Scales, announced the previous day, is the distributed version. Warfield described Spark-like task scheduling with native DuckDB workers on a shared fleet, so a query can fan out for a scan and give capacity back when it contracts.

**JORDAN:** That design lets you avoid sizing a dedicated cluster for the biggest scan, at least in principle. The fleet’s ability to fan out doesn’t tell us what happens to latency or cost under contention.

**MIKE:** DuckDB-powered Amazon Athena had been available in public preview since the previous day. General availability was planned for early next year, and DuckDB Labs plans to release the DuckDB Scales code into open source at the same time.

**JORDAN:** I’d use the public preview to run the same Parquet workload locally and in Athena, with joins, concurrent users, and the biggest scans represented. Same engine is the pitch, but I’d check SQL compatibility, workload controls, and which deployment components actually come with the open-source release.

**MIKE:** Warfield then turned to Data Grants, which he said is still in development. His example starts in DuckDB, but the grant lives at the data in Amazon S3, and a whole-object grant lets S3 serve the Parquet file directly.

**JORDAN:** The whole-file case is the easy one because S3 can enforce it without understanding Parquet columns. What happens when the user has permission for one column but not the object?

**MIKE:** In that case, S3 denies the direct read and returns the policy-defined list of trusted engines. DuckDB can route the query to Athena, which reads the file and returns only that column, though Warfield said the trusted filter could also be customer code in AWS Lambda or an external engine.

**JORDAN:** That keeps the direct read closed, but shifts fine-grained enforcement to the trusted engine. I want to know how S3 verifies that engine is still trusted and what happens to cached or derived results if the column grant is revoked.

**MIKE:** AWS plans to open-source the Data Grants policy language as a reference early next year, then gradually roll grants into its services. Warfield’s distinction was that storage can hold and enforce the policy boundary without having to interpret every fine-grained rule itself.

**JORDAN:** A reference language is not a service release or proof that two engines enforce the same semantics. I’d ask which services implement it first and what they do when they can’t interpret a rule.

**MIKE:** Delta Air Lines chief architect Brittany Doncaster brought that trust question down to a release checklist. She compared it to roughly five thousand daily flight check routines and fifteen distinct preflight checklists, and put consistent data and a semantic layer first for agents.

**JORDAN:** Starting with the semantic layer matters because supervision doesn’t make an inconsistent rule consistent. And Delta’s booking example made the next question concrete: if the agent changes a booking, whose authority does it use?

**MIKE:** Doncaster said Delta uses on-behalf-of token exchange so the person’s identity travels through every agent and tool. The downstream booking system authorizes the person who asked for the change, the audit log identifies them, and Delta’s agents currently have a human in the loop.

**JORDAN:** That’s a stronger control than logging the person at the front end while a shared service identity makes the write. I’d test Delta’s pattern by asking the downstream tool to deny a change that the requester isn’t allowed to make.

**MIKE:** Doncaster said Delta reaches every agent, Model Context Protocol tool, and knowledge base through one gateway. The gateway allows only access approved in the enterprise registry, and agents and Model Context Protocol servers take one centrally defined path to production.

**JORDAN:** A registry is useful here because the gateway is an enforcement point, not just a list of approved tools. I’d check whether a team can reach the same tool outside that gateway, because that would change what the central policy actually covers.

**MIKE:** Delta’s builds stop if required tests, code coverage, evaluations, observability checks, or security scans fail. Doncaster said teams can’t override a gate, and Delta uses AI as a judge while introducing AWS Greenlight for deterministic checks.

**JORDAN:** I’d keep those two kinds of evidence separate. An AI judge can grade a response, but for a required property like identity propagation, I’d want a deterministic check and a build that really stops.

**MIKE:** At runtime, Delta traces requests from the user to the tool and back and can replay sessions. It samples production traffic for correctness, grounding, and tool choice, and canary versions roll back automatically if quality drops.

**JORDAN:** That’s more actionable than a single aggregate quality score. If a canary starts selecting the wrong booking tool, I’d want the replay to show which call changed and the evaluation to catch it before wider rollout.

**MIKE:** Delta built its own gateway kill switch with two thresholds: one warns an operator, the other blocks traffic to the agent within seconds. Operators can also manually stop a tool, an agent, or the entire gateway. Doncaster said architects and AI champions proved the approach on real work before coaching peers, and the developer platform now provisions agents and servers with tracing, evaluations, and the kill switch built in.

**JORDAN:** Doncaster reported two months from plan to production for Delta’s first agent, and that was supervised production. The result I’d copy is the shared release path, not the calendar estimate, and I wouldn’t assume that kill switch comes with Greenlight.

**MIKE:** Sivasubramanian then returned to the problem of finding the right data but using the wrong rule. He presented AWS Context as a shared layer connecting tables, documents, and software-as-a-service tools to business definitions, with approved expert corrections that carry forward and answers that trace back to sources. He didn’t state an overall release status.

**JORDAN:** A shared definition can be better than copying the same instruction into every prompt. But legitimate disagreement between sales and finance is different from a stale definition, and I wanted to see whether the demo could tell those apart.

**MIKE:** The stage comparison gave two agents the same model, data, and question about November invoices. The Context run found the billing page, table, and columns in one API call and cited the five-day overdue cutoff for the expected answer of nine. The other run made eighteen calls, chose a fourteen-day retry rule from Jira, and returned eight. AWS said the Context run used less than half the tool calls overall and less than a quarter of the tokens.

**JORDAN:** The useful part is that the other agent saw both rules and still picked the wrong one. The token result is for that staged comparison, though, and it doesn’t tell us what happens if no authoritative rule exists or both rules are valid in different contexts.

**MIKE:** The graph starts with structure from the AWS Glue Data Catalog and infers relationships from documents and business apps. In the invoice example, it can connect the billing wiki and the Jira ticket and flag the conflict for a person to resolve.

**JORDAN:** Flagging a conflict is different from deciding which rule wins. I’d want the owner’s approval and the chosen rule’s scope recorded, so the five-day cutoff doesn’t get applied to the fourteen-day retry workflow.

**MIKE:** Agents can use the built-in retriever through an API or Model Context Protocol rather than implementing retrieval for each source. For active customers last quarter, AWS showed the design finding the definition in a knowledge base, customer records in Aurora, and purchases in S3 Tables, then returning a cited answer.

**JORDAN:** I’d want citations to distinguish the definition from the inputs to the count. A link to the Aurora table can tell you where the customer records came from without showing that the right activity window was applied.

**MIKE:** Sivasubramanian said Context scans for duplicates, conflicts, stale definitions, and ambiguous terms, then proposes fixes for approval. With opt-in, it can also turn a successful approach into a reusable skill after a team approves it, and carry forward expert corrections.

**JORDAN:** That approval matters as much for a skill as it does for a definition. If an approved skill follows the old billing path, I’d want to know whether a change in the rule invalidates the skill or just changes what retrieval returns.

**MIKE:** For the ontology, a team can start with AWS’s, bring its own graph, or have Context draft one for approval. Sivasubramanian showed finance changing active from thirty days to ninety, with an approved edit then propagating to agents.

**JORDAN:** The example made propagation look simple because everyone was supposed to adopt ninety days. I’d ask how we preserve a valid thirty-day sales metric and still replay a finance answer issued before the change.

**MIKE:** AWS said Context checks the requester’s permissions again at the source and records the path, rules, and sources for replay. It says business knowledge stays in the customer’s account, encrypted at rest and in transit, and isn’t used to improve models. Sivasubramanian said it supports Model Context Protocol from day one and named Amazon Bedrock, Amazon Bedrock AgentCore, Strands, Claude Code, Kiro, and AWS Quick.

**JORDAN:** That integration list makes permission consistency more important, not less. I’d revoke source access and test two different clients against both a new retrieval and an old citation or replay.

**MIKE:** Sivasubramanian said the idea grew out of what Amazon QuickSight had to do when someone asked about quarter-over-quarter revenue without saying which revenue measure. He also said AWS Quick handled tens of billions of requests in twenty twenty-six, separate from the hundred forty million delegated tasks.

**JORDAN:** The revenue example is a better illustration of the need than either usage total. One Quick task might result in multiple requests, but the keynote didn’t define the relationship, so I wouldn’t compare those counts directly.

**MIKE:** AWS Quick for Industries was described as added that week, with no formal release label. Its first expert package is life sciences, connecting researchers to more than five hundred datasets in the AWS open-data registry and bringing partner capabilities into a governed workspace.

**JORDAN:** I’d verify which of those datasets are indexed and ready to use versus simply reachable. And I’d ask which partner capabilities are included in the package, which are licensed separately, and what appears in the workspace audit trail.

**MIKE:** Quick administrators could start signing up for Quick Docs preview access that day, with availability starting in December. Quick Sheets will follow in early twenty twenty-seven, with no preview or general availability label for that milestone. The Sheets demo showed updates from email and Slack and columns pulled directly from Redshift.

**JORDAN:** The Docs announcement is administrator signup, not instant access for every user. For Sheets, I’d want to know which source wins if Slack and Redshift disagree, whether the edit needs approval, and whether the original cell value can be recovered.

**MIKE:** Quick Slides will also follow in early twenty twenty-seven, again without a preview or general availability label. Sivasubramanian said Quick researched an unresolved internal Slack discussion overnight, sent him a slide he could share, and then started sending relevant reports daily. He gave no separate release status for proactive reporting.

**JORDAN:** That’s an internal anecdote, not a promise that proactive slide creation ships with Quick Slides. Before sharing a generated slide, I’d check whether its audience can see the Slack material it draws on and whether the sender has a review step.

**MIKE:** Sivasubramanian then said thousands of customers use AWS DevOps Agent in production and cited complete disaster recovery in less than forty minutes. He didn’t name the customer, say what was recovered, or give the previous recovery time.

**JORDAN:** Under forty minutes could be meaningful against a defined recovery objective. Without the scope or starting point, I can’t use it to estimate what the successor would do for my estate.

**MIKE:** That successor, AWS Ops Agent, is now generally available. AWS says it reviews changes before production, investigates issues, proposes fixes users can approve, and lets specialists share context and tool connections rather than wiring the same tool up repeatedly.

**JORDAN:** A common connection can save work, but it also raises the question of who inherits its permissions. I’d want to know how DevOps Agent connections migrate, what Ops Agent can do without approval, and what a fix looks like in the audit log.

**MIKE:** AWS named AI workload expertise and architecture expertise, with no separate release status for either specialist. The networking specialist and the FinOps specialist were both explicitly in preview, even though AWS Ops Agent itself is generally available.

**JORDAN:** I’d ask the AI workload specialist team which diagnostics are supported and the architecture team whether it only recommends changes. For the two previews, I’d check network write permissions and access to billing data, then see whether each specialist’s permissions can be revoked independently.

**MIKE:** AWS also said it was making AWS Context graph creation and storage free across supported AWS databases and analytics services. It didn’t give a start date or extend that statement to retrieval, connectors, or underlying queries.

**JORDAN:** Free graph storage is not free answers. To price one workflow, I’d account for retrieval, any connector charges, and source queries separately from the graph itself.

**MIKE:** Francesca Vazquez, AWS’s vice president of Frontier AI Engineering and Services, said her team averages more than fifty-five hundred customer engagements a year across over ninety countries. She offered forward-deployed engineers and said the patterns, context, and skills they build stay with the customer.

**JORDAN:** I’d read fifty-five hundred as engagements, not fifty-five hundred production deployments. The useful handoff test is whether a customer team can maintain those patterns without the engineers who built the first version.

**MIKE:** At Rio Tinto, Vazquez said agents mapped a thirty-year-old mine-to-ship estate with more than five thousand tables, eighty schemas, and over a hundred forty applications. She said agents mapped the dependencies and business rules in weeks, whereas months of manual work had left the map incomplete.

**JORDAN:** That’s a completed mapping project, not a completed modernization. I’d have the system owners validate the hidden dependencies, then keep the map reusable before giving an agent any role in changing the estate.

**MIKE:** At the National Basketball Association, AWS engineers worked with league experts to apply basketball logic to live tracking data. Vazquez reported over ninety-seven percent accuracy on all shots but didn’t establish whether it was a pilot or production metric.

**JORDAN:** Live tracking data doesn’t settle deployment status, and ninety-seven percent is hard to judge without the scoring definition, baseline, and evaluation period. I’d keep the advice to define correctness with league experts and treat the number as unverified.

**MIKE:** Marsh put audit controls into its first use case from the start. Vazquez said it reached production about two months after work began and Marsh has kept extending it on its own.

**JORDAN:** Marsh is the clearest production result of those three field examples. It also addresses that handoff question, though I’d still ask which audit evidence was generated automatically and which controls Marsh had to maintain itself.

**MIKE:** Vazquez then interviewed Cox Automotive executive vice president and chief product officer Marianne Johnson. Johnson said Cox began unifying data about a decade ago, went all-in on AWS in twenty eighteen, and decided to pursue agentic AI two years before the keynote. She put the scope at twenty-nine thousand employees, thirteen major brands, and seventeen billion vehicle valuations a year.

**JORDAN:** That decade of data work matters when you compare Cox with a company starting from fragmented systems. Seventeen billion valuations give a sense of scale, but they aren’t a measure of agent adoption.

**MIKE:** Engineering went first, so its controls could carry over to later waves. Johnson called twenty times faster the goal and reported that Cox’s eight-thousand-person engineering team was moving forty percent faster, with a comparable throughput gain and close to a fifty percent quality gain. Humans remain accountable for production code.

**JORDAN:** Twenty times was the aspiration, not the result. For the reported near-fifty-percent quality gain, I’d ask what quality meant and whether it was measured on the same work as the throughput gain.

**MIKE:** Johnson said Cox has more than a hundred AI-powered customer solutions in market. She singled out the virtual contact assistant, which had reached more than a thousand dealers and was, by her account, twenty-five times faster with a ten percent lift in engagement.

**JORDAN:** That’s an in-market example, not a pilot, but she didn’t define faster or give the measurement period. I’d want to know what the assistant was timed against and how Cox defined engagement before using either figure as a target.

**MIKE:** Even with those results, Cox paused scaling to put identity, connections, and controls into a shared platform. Johnson cited its existing trust relationship with AWS, model choice through Bedrock, integrated security, and joint work on AWS Quick.

**JORDAN:** That’s similar to Delta’s choice to make the approved path the easiest one. But Cox’s reasons for choosing AWS reflect its relationship dating back to twenty eighteen, not a head-to-head platform evaluation presented onstage.

**MIKE:** Johnson said teams across functions deployed more than a hundred seventy-three AI-powered processes and saved more than twenty thousand hours that year. In financial planning and analysis, she said AWS Quick cut preparation of a deck for the chief financial officer from more than three days to one hour. Another team could finally ask longstanding questions of a homegrown system with no API.

**JORDAN:** The Quick finance workflow was in use, but the no-API example didn’t establish how access was provided. Johnson said Cox is exploring AWS Context and DuckDB, not running them in production, and reaching every part of the business in twenty twenty-seven is a goal.

**MIKE:** Sivasubramanian finished with cloud and AI infrastructure at the base, Aurora and analytics alongside it, and AWS Context above the data to supply business meaning. Agent execution sits above that with AgentCore or other arrangements, Greenlight sits in the trust layer, and governance and security underpin the stack.

**JORDAN:** I’d read that diagram as a proposed architecture, not a statement that all layers are shipping together. Delta’s own kill switch shows why a trust layer on an AWS slide isn’t the same as having an operational control you can throw.

**MIKE:** The people onstage gave us several different kinds of evidence. Mühleisen ran the laptop queries live, Doncaster described supervised production at Delta, Johnson separated Quick in use from Cox’s exploration of Context and DuckDB, and Vazquez distinguished Rio Tinto’s mapping work from Marsh’s production launch.

**JORDAN:** Keeping those categories straight avoids a lot of false comparisons. A live thirteen-second join can tell me what ran on that laptop, while two months to production at Marsh tells me about one release with audit controls already in scope.

**MIKE:** The biggest commercial gap was Context: no overall availability, supported regions, or price for retrieval and external connectors. The three Aurora previews also came without pricing, regions, or a supported-version list, and minutes to Iceberg was a description rather than a documented freshness target.

**JORDAN:** Those gaps are enough to change a deployment decision. I’d want idle branch billing, Data Groups move limits, and the replication behavior on deletes nailed down before I put any of the three Aurora previews on a migration timeline.

**MIKE:** There were evidence gaps, too: no absolute transaction rates for the catalog’s tenfold gain, no repeat-run variance for DuckDB, and no scoring definition for the NBA’s accuracy figure. And Data Grants explained denial and routing, not how revocation propagates through trusted engines.

**JORDAN:** The missing detail in each case is what lets you reproduce the result or trust it under changed conditions. The Context demo didn’t vary permissions or try two legitimate definitions, and Data Grants didn’t show what happens to data already returned before a grant is revoked.

**MIKE:** My first experiment would be a pull-request run against an Aurora branch, with masking tests and a deliberately canceled job to verify cleanup. I’d ask AWS which versions and regions support all three previews, plus documented limits for masking, group moves, and Iceberg lag. On the analytics side, I’d start with the ninety-day system-table inventory and compare local DuckDB with Athena by bytes scanned, then ask which SQL features, connectors, workload controls, and distributed components differ or will be released.

**JORDAN:** My first Context pilot would put the five-day cutoff and fourteen-day retry window beside two definitions that really are valid for different teams. I’d score correctness, citations, permissions, tool calls, and token cost against our current setup. Before budgeting, I’d ask AWS how scope and versioning work, how revocation affects replay, and what retrieval and connectors cost.

**MIKE:** For Ops Agent, I’d ask which actions the generally available product can take without approval, how to migrate DevOps Agent connections, and whether I can cut off one specialist without breaking the others. I’d keep networking and FinOps on a preview track and ask the Data Grants team how it verifies an external engine and handles cached results after revocation.

**JORDAN:** For my platform team, I’d turn Delta’s booking example into a drill: trace a production write to the requesting person, replay it, and stop just the responsible tool or agent within seconds. Until that works, I’d keep the human in the loop, regardless of how well a canary scores.

**MIKE:** I’d also take Rio Tinto’s sequence seriously: map the dependencies and get system owners to validate them before an agent changes anything. And I’d report a pilot the way Johnson separated Cox’s forty percent engineering speed gain from its twenty-times goal, with the measured result and the ambition on different lines.

**JORDAN:** My takeaway is to pick the workflow where the agent already finds the right data and still gets the answer wrong. If Context can handle rule scope, citations, and a permission change there, you’ve learned something you couldn’t get from the nine-versus-eight invoice demo alone.

**MIKE:** That's a wrap on today's SlackCast. Head over to PodSlacker dot com slash SlackCasts for the written summary, visual key moments, and an AI chat to dive even deeper into today's topic. Until next time — slack off smarter.

