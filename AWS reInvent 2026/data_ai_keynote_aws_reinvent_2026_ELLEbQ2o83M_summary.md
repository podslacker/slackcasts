# Data & AI Keynote | AWS re:Invent 2026

**Source:** https://www.youtube.com/watch?v=ELLEbQ2o83M  
**Video ID:** `ELLEbQ2o83M`

---

## Overview

In the AWS re:Invent 2026 Data & AI keynote, Swami Sivasubramanian, Andy Warfield and Franchesca Vasquez argued that getting agents into production is as much a data infrastructure problem as a model problem. Hannes Mühleisen demonstrated DuckDB on a laptop, while Delta’s Britney Doncaster and Cox Automotive’s Marianne Johnson explained why they put common controls in place before expanding agent use. The most consequential proposal was AWS Context: a shared layer for business definitions, source selection and access checks, rather than teaching every agent the same rules in its prompt. The invoice demo made the case for testing that approach, but it was a single comparison; Delta’s identity, evaluation and shutdown controls were the more immediately reusable example.

## Highlights

### Why agent demos don’t become production systems

- **Customer results were the exception, not the baseline.** Swami cited NTT DOCOMO deploying 5G networks 80% faster, the PGA Tour writing tournament coverage up to 10 times faster, and UC San Diego Health saving up to 630 staff hours a week by using agents to answer patient calls. He cautioned that those results were not typical. [31:22]
- **More use cases did not mean higher success rates.** Swami said Gartner surveyed more than 2,000 CIOs and executives: their companies had roughly quadrupled AI use cases, but success rates had not moved. He pointed to real data breaking demos and unresolved trust models holding up security reviews. [32:56]
- **Amazon’s internal agent spread to more than 2,700 teams.** An Amazon Stores team built it for recurring work such as triaging tickets and posting morning sprint recaps; Swami said other teams adopted it. [33:27]
- **AWS Quick task volume.** Swami said users delegated more than 140 million tasks to Quick in 2026 alone. [33:59]
- **Kiro request volume.** Swami said Kiro had handled nearly 8 billion model requests. [33:59]
- **The database precedent.** Swami recalled a 2009 strategy memo that questioned single-server assumptions and led first to DynamoDB, which he said now scales up to a billion requests per second. He used that history to frame the keynote’s three areas: databases, analytics and context. [37:10]

### Aurora for parallel development and analytics

- **Database branching for Aurora PostgreSQL — preview.** Each agent can test against an isolated branch of current production data and schema. The branch inherits cluster and network settings and applies dynamic data masking without moving the data. AWS showed a pull-request workflow using GitHub Actions or AWS CodePipeline, with compute scaling down when idle and branch deletion when the work ends. Swami framed this against a team averaging about 112 commits an hour. [42:56]
- **Data groups for Amazon Aurora — preview.** Swami said one cluster can hold thousands of data groups, each with its own encryption key and independent backup and restore. A group that outgrows the shared cluster can move to another cluster, he said, typically in seconds. [45:07]
- **Aurora PostgreSQL integration with S3 Tables — preview.** Aurora continuously replicates selected data into Apache Iceberg tables. Swami said it is queryable within minutes from Athena, EMR, Redshift or another compatible engine, without building a separate pipeline for that feed. [47:14]

### The catalog as an agent discovery layer

- **Automatic asset registration.** Warfield said AWS had worked across 16 services over the past year to register 57 types of data assets automatically, instead of depending on people to add them to the catalog. [56:01]
- **System tables.** AWS extended the S3 Metadata pattern to more than 100 system tables across 20 services, with the metadata landing as open Iceberg tables in the customer’s account. In Warfield’s example, joining Athena, Redshift and EMR query histories with S3 inventory surfaced about a petabyte in tables nobody had queried since August. [56:33]
- **Catalog throughput.** Warfield said the team saw about 10 times the previous transactions per second after moving catalog state to S3 snapshots with a write-ahead log. He also argued that customers should be able to read their metadata without going through the AWS catalog. [59:10]

### DuckDB on a laptop

- **Vectorized execution.** Mühleisen contrasted PostgreSQL’s tuple-at-a-time model with DuckDB’s parallel, cache-sized batches and pipelined reads. He said the former might use 5–10% of CPU in the comparison he described, while the latter can approach 100%; he did not give benchmark conditions for those figures. [61:47]
- **Inspect the raw CSVs first.** On about 300 GB of vessel data split into 365 daily files, Mühleisen pointed DuckDB at one CSV without configuring its dialect, inspected the inferred schema, and ran `COUNT(*)` to get about 9 million rows for one day. He then used `SUMMARIZE` for min, max, quantiles and null percentages in one pass. [62:51]
- **Convert repeat workloads to Parquet.** He grouped one day’s records by vessel name, then converted a month of CSVs to Parquet and reran the aggregation. For the full year he used data converted in advance; the live string aggregation over about 3 billion rows took two seconds on his MacBook, he reported. [64:57]
- **Join before summarizing.** Mühleisen joined about 3 billion vessel records against US port bounding boxes, filtered for moving vessels meeting a length condition, and counted distinct ships by port and day. He reported 13 seconds for the join and aggregation, versus the terminal’s initial 2.5-minute estimate. [67:06]
- **Use a window function on the resulting table.** The day-over-day comparison ran in a reported 0.03 seconds and surfaced a drop in New York ship movements that Mühleisen attributed to a blizzard. [68:39]
- **Claude and DuckDB worked together in a separate demo.** Mühleisen showed an interactive site that he said Claude produced in one prompt using the full year’s data to find the fastest sustained boat trips in US waters. [69:11]

### DuckDB at Athena scale

- **DuckDB Scales.** Warfield said more than 95% of queries can run on one host, but the remaining queries account for most bytes processed in services such as Athena. DuckDB Scales uses native DuckDB workers and distributed task scheduling, with a shared fleet that can add compute during a scan and release it as the query contracts. [70:44]
- **DuckDB-powered Athena — public preview as of the prior day.** Warfield said the new Athena version was expected to reach general availability “early next year.” His argument was that the same DuckDB analytics code could run in a notebook, an application or Athena, rather than requiring a rewrite to move between them. [72:49]
- **DuckDB Scales source release — planned alongside Athena GA.** Warfield said DuckDB Labs would release the code into open source at the same time the new Athena version reaches GA, “early next year.” [72:49]

### Data grants at the storage boundary

- **Grants, or data permissions — still in development.** Warfield showed a proposal in which an S3 grant stays with a Parquet file rather than in DuckDB. S3 can allow a full-object read directly. For a one-column grant, S3 refuses the raw read and returns the list of trusted engines; DuckDB can route the query to Athena, which reads the file and returns only the allowed column. The trusted filter could instead be customer code in Lambda or an external engine. [77:30]
- **Grants policy language — planned open-source reference.** Warfield said AWS would open-source the language “early next year” and then gradually roll grants into its services. He did not name a first service or a rollout date. [81:07]

### Delta’s production checklist

- **Agentic Foundations starts with data readiness.** Chief architect Britney Doncaster compared the platform to Delta’s flight checks: a captain runs through 15 checklists, and Delta repeats the preflight ritual about 5,000 times a day. For agents, the checklist starts with the data and semantic layer so the agent does not automate existing inconsistencies. [82:15]
- **Carry the human identity through every hop.** Delta uses on-behalf-of token exchange so the downstream booking system authorizes the requesting human and the audit log records who asked for the change. Doncaster said Delta’s agents currently run with human supervision. [84:50]
- **Put access and deployment behind common controls.** Every agent, MCP tool and knowledge base is reached through Delta’s gateway, which allows only access approved in the enterprise registry. Agents and MCP servers follow one deployment pipeline; tests, coverage, evaluations, observability and security scans are required, and teams cannot override a gate. [85:21]
- **AWS Greenlight.** Doncaster said Delta was introducing Greenlight alongside AI-as-judge evaluations for deterministic checks. She did not give a release status or specify which checks Greenlight would perform for Delta. [86:22]
- **Trace, replay and roll back.** Delta traces each session from user to tool and back, replays suspect sessions, and scores a sample of production traffic for correctness, grounding and tool selection. Doncaster said new versions roll out as canaries and traffic rolls back automatically if quality drops. [86:53]
- **Design the stop path before launch.** Delta built its own gateway kill switch, which Doncaster said can block traffic within seconds. Live evaluations have separate warning and shutdown thresholds; operators can also intervene manually at the tool, agent or gateway level. [87:55]
- **Make the controls part of provisioning.** Delta’s developer platform provisions agents and MCP servers with tracing, evaluations and the kill switch already in place. Doncaster said Delta took its first agent from plan to production in two months after building those foundations. [88:55]

### AWS Context and the invoice comparison

- **AWS Context.** Swami described a shared layer that connects tables, documents and SaaS applications, keeps definitions current using usage and expert corrections, and limits what an agent can see to the requesting person’s access. He did not state a release status for the service. [93:37]
- **Same question, model and data; different business rule.** In the November invoice demo, the Context-equipped agent found the billing page, table and columns in one API call. It used the correct five-day cutoff and returned nine invoices with a source. The other agent chose a 14-day retry window from Jira and returned eight invoices after 18 tool calls. Swami said the Context run used less than half as many tool calls and less than 25% as many tokens. [94:11]

### How Context builds, retrieves and governs meaning

- **Context graph.** It starts with structure in the AWS Glue Data Catalog and infers relationships from documents and business apps. The example linked a billing wiki page to a Jira ticket and flagged their conflicting overdue rules for review. [98:52]
- **Built-in retriever.** An agent can query through the agent retrieval API or MCP after sources are connected once. The example combined the definition of “active” from a knowledge base, customer records from Aurora and purchases from S3 Tables into a cited answer. [99:23]
- **Drift checks.** Context scans for duplicate, conflicting, stale or ambiguous definitions and proposes changes for a team to approve. [100:27]
- **Reusable skills.** If the customer opts in, Context can turn a successful retrieval path into a reusable skill after team approval. Swami said expert corrections carry forward as well. [100:58]
- **Customer ontologies.** Teams can bring their own ontology graph or have Context draft one for approval. Swami illustrated a finance owner changing the “active” window from 30 to 90 days, with the approved definition then used by agents across teams. [102:01]
- **Source-level authorization and replay.** Context checks access again at the source before returning data. Swami said teams can replay the path, rules, definitions and sources used for an answer, and that each access is recorded. [102:31]
- **Account ownership and agent integration.** Swami said business knowledge stays in the customer account, encrypted at rest and in transit, and is not used to improve models. He named Bedrock AgentCore, Strands and Quick among the integrations and said agents could connect through MCP from day one. [103:35]

### Quick’s industry and productivity applications

- **Quick’s existing knowledge graph.** Swami said the QuickSight team began building a graph to disambiguate questions such as “which revenue?” He said Quick handled tens of billions of requests in 2026; that was a separate figure from the 140 million delegated tasks cited earlier. [104:08]
- **AWS Quick for Industries.** AWS introduced industry expert packages beginning with life sciences, layered under a company’s own definitions. Swami said the life sciences package connects researchers to more than 500 datasets in the AWS Registry of Open Data in one governed workspace. He did not give a formal release status. [105:43]
- **Quick Docs — preview sign-up open to Quick administrators.** Swami said admins could sign up that day, with preview availability starting in December. [107:17]
- **Quick Sheets — to follow in early 2027.** In the demo, a sheet pulled columns from Redshift and incorporated information from email and Slack. Swami contrasted it with Amazon finance working from exports that were typically about two days old. [106:45]
- **Quick Slides — to follow in early 2027.** Swami did not give a separate feature list or eligibility details for Slides. [107:49]
- **Proactive Quick reports.** Swami recounted Quick sending him a research slide after a late Slack debate about model-specific versus model-neutral agent harnesses, then sending relevant reports daily. It was his own example, not a separate release announcement or a measured customer outcome. [108:20]

### AWS Ops Agent and Context pricing

- **AWS DevOps Agent in production.** Swami said thousands of customers were using the earlier DevOps Agent in production and cited a customer completing disaster recovery in under 40 minutes. He did not give the customer’s prior recovery time. [109:22]
- **AWS Ops Agent — generally available.** AWS introduced it as the next version of DevOps Agent. It reviews changes before production, proposes fixes for approval and brings networking, architecture, AI workload and FinOps specialists onto shared context, so teams connect their tools once rather than configure each agent independently. [110:56]
- **Free Context graph creation and storage.** Swami said creating and storing context graphs is free across supported AWS database and analytics services. He did not say that retrieval, source queries or other usage would be free. [111:58]

### What AWS’s field teams learned from customers

- **Map a legacy system before changing it.** Franchesca Vasquez said Rio Tinto used agents to map a 30-year-old mine-to-ship system spanning more than 5,000 tables, 80 schemas and 140 applications. The agent-assisted map took weeks, versus months for a manual map that was still incomplete. Rio Tinto now reuses the map in modernization projects. [113:35]
- **Define correctness with domain experts.** Vasquez said AWS engineers and the NBA applied basketball logic to live tracking data and reached over 97% accuracy “on all shots.” She did not give the previous accuracy or explain how the result was assessed. [114:38]
- **Put audit controls in the first build.** Vasquez said Marsh included those controls from the start, reached production on its first use case about two months after work began, and has since extended the work on its own. [115:41]
- **Forward-deployed engineering.** Vasquez said her AWS team averages more than 5,500 customer engagements a year across over 90 countries. She offered to have engineers build alongside customer teams and leave the resulting patterns, context and skills with them; she did not give terms or eligibility. [113:04]

### Cox Automotive’s pause before wider rollout

- **Unifying data came first.** Marianne Johnson said Cox Automotive began connecting its data about a decade earlier, went all-in on AWS in 2018, and decided to go all-in on agentic AI after re:Invent two years earlier. She put the footprint at 29,000 employees, 13 major brands and 17 billion vehicle valuations a year. [117:48]
- **Twenty times faster was the goal, not the result.** Johnson said Cox’s 8,000-person engineering team was moving 40% faster, with a similar throughput gain and close to a 50% quality gain. She did not define the metrics or measurement period. Human accountability for production code remained mandatory. [118:52]
- **Virtual Contact Assistant.** Johnson said it was one of more than 100 AI-powered solutions Cox had in market. More than 1,000 dealers were using it, and she reported a 25-fold speed improvement and a 10% engagement lift, without defining the speed metric or measurement period. [120:25]
- **Pause to standardize identity and controls.** Cox stopped scaling to build common identity, connections and guardrails. Johnson said Bedrock’s model choice, built-in security and an existing relationship with AWS influenced the decision to expand on AWS Quick. [121:27]
- **Measure business workflows separately from engineering.** Johnson said Cox teams deployed more than 173 AI-powered processes in 2026 and saved over 20,000 hours. In FP&A, she said AWS Quick reduced preparation of a CFO deck from more than three days to one hour. [123:30]
- **Context and DuckDB are being explored, not claimed as production wins.** Johnson said Cox was exploring AWS Context and looking at DuckDB. Her 2027 goal was for agentic AI to reach every part of the business. [124:30]

### Closing architecture and expo-floor recap

- **AWS’s proposed stack.** Swami put cloud and AI infrastructure beneath databases and analytics, with Context supplying business meaning and agents running above it on services such as AgentCore. He cited Greenlight as part of the trust layer, not as a separately dated launch in this excerpt. [127:40]
- **Expo-floor interpretation.** AWS principal technologist Nick Walsh returned to Aurora branching, DuckDB in Athena, and Aurora-to-S3 Tables replication as ways to remove provisioning and ETL work. The panel used Cox to explain why query performance alone is not enough: applications also need a shared account of what the data means. It gave no new release dates. [131:06]

## Speakers, Guests and Customers

- **Dr. Swami Sivasubramanian, VP of Agentic AI and Emerging Technologies, AWS.** Led the keynote, announced the three Aurora previews and generally available Ops Agent, and presented the AWS Context invoice comparison. The invoice result was a demo, not a production benchmark. [30:50]
- **Andy Warfield, AWS analytics presenter.** Covered catalog discovery, DuckDB-powered Athena and the proposed storage-level grants design; attributed roughly 10 times the previous catalog throughput to a write-ahead log on S3. [48:17]
- **Hannes Mühleisen, co-founder of DuckDB Labs and creator of DuckDB.** Ran the vessel-data demo live on a MacBook, reporting two seconds for the prepared Parquet aggregation and 13 seconds for the join and distinct count. [60:46]
- **Britney Doncaster, chief architect, Delta Air Lines.** Presented Delta’s supervised-agent platform, including delegated identity, a gateway and a kill switch it built itself. She said the first agent went from plan to production in two months. [81:38]
- **Franchesca Vasquez, VP of Frontier AI Engineering and Services, AWS.** Presented the Rio Tinto, NBA and Marsh cases, described AWS’s field engineering work and interviewed Cox Automotive. [112:29]
- **Marianne Johnson, EVP and chief product officer, Cox Automotive.** Reported production adoption across engineering and business teams, including more than 20,000 hours saved in 2026; identified AWS Context and DuckDB as areas of exploration. [117:17]
- **Fiona McCann, solutions architect and livestream host, AWS.** Opened the expo-floor discussion and asked the panel to connect the launches to the Cox and Delta examples. [130:06]
- **AM Grobelny, principal developer advocate, AWS GameDay.** Co-hosted the expo-floor discussion of Aurora branching, DuckDB and customer adoption. [130:06]
- **Brooke (name unclear in transcript), senior developer advocate, AWS.** Joined the expo-floor panel and said her work spans agentic AI and automated reasoning. [130:06]
- **Nick Walsh, principal technologist, AWS keynote team.** Explained why Aurora branching and native Aurora-to-S3 Tables replication matter for provisioning and ETL; did not announce a new release on the panel. [130:36]
- **NTT DOCOMO.** Swami cited 80% faster 5G deployment with agents; he did not give the previous deployment duration or measurement period. [31:22]
- **PGA Tour.** Swami cited up to 10 times faster writing of tournament coverage; he did not give the prior turnaround or measurement period. [31:22]
- **UC San Diego Health.** Swami cited up to 630 staff hours saved per week from agents answering patient calls; he did not give the prior staffing baseline. [31:22]
- **Amazon Stores.** Swami said an internal agent built for recurring jobs such as ticket triage and sprint recaps spread to more than 2,700 teams. [33:27]
- **Rio Tinto.** Vasquez said it mapped its legacy supply-chain estate in weeks with agents, versus months for incomplete manual mapping, and now reuses the map in modernization work. [113:35]
- **National Basketball Association.** Vasquez reported over 97% accuracy on shots after experts and AWS engineers applied basketball logic to live tracking data; she did not give a baseline. [114:38]
- **Marsh.** Vasquez said it reached production on its first use case about two months after starting, with audit controls built in, and has extended the work itself. [115:41]

## Announcements

| Area / Product | Announcement | What it is | Status as stated | Why it matters and what to check |
| --- | --- | --- | --- | --- |
| Aurora PostgreSQL | Database branching [42:56] | Isolated production-data branches with dynamic masking and pull-request automation. | Preview | Useful for concurrent schema work. Check masking coverage, branch isolation and idle charges; pricing, regions and preview eligibility were not stated. |
| Amazon Aurora | Data groups [45:07] | Thousands of groups can share a cluster, with separate keys and independent backup, restore and moves. | Preview | Compare density with your recovery and isolation requirements; pricing, regions and preview eligibility were not stated. |
| Aurora PostgreSQL / S3 Tables | Native integration [47:14] | Continuously replicates selected data to Iceberg, queryable within minutes according to AWS. | Preview | Test lag and schema changes before retiring ETL; pricing, regions and preview eligibility were not stated. |
| AWS catalog | Automatic asset registration [56:01] | Automatically registers 57 asset types across 16 services. | Not stated | Ask for the supported asset list and how discovery interacts with permissions; pricing and regional availability were not stated. |
| AWS catalog | System tables [56:33] | More than 100 tables across 20 services publish metadata as Iceberg in the customer account. | Not stated | Check which services expose the operational history you need, and the retention and query costs; pricing and regions were not stated. |
| DuckDB Labs | DuckDB Scales [71:16] | A distributed DuckDB version that executes queries across a shared fleet of native workers. | Not stated for standalone use | Check which SQL and connectors behave the same at laptop and fleet scale; standalone availability, pricing and regions were not stated. |
| Amazon Athena | DuckDB-powered Athena [72:49] | New Athena version backed by DuckDB Scales. | Public preview as of the prior day; GA “early next year” | Replay both routine and scan-heavy queries; pricing, regions and an exact GA date were not stated. |
| DuckDB Labs | DuckDB Scales open-source release [72:49] | DuckDB Labs plans to publish the code when the new Athena version reaches GA. | Planned for “early next year,” alongside Athena GA | Check the license, what parts of the fleet implementation are included, and whether it can be run independently. |
| S3 / data permissions | Data grants [77:30] | Grants stay with the data; storage can deny a raw read and direct a client to a trusted engine for filtering. | Still in development | Review how trusted engines are chosen and audited before counting on portability; no service schedule, pricing or regions were stated. |
| Data grants | Open-source policy language [81:07] | AWS plans to publish the policy language as a reference before gradually rolling grants into services. | Planned for “early next year” | Ask which engines will implement the reference and how conformance will be tested; no first service or exact date was stated. |
| AWS Greenlight | Introduction into Delta’s build checks [86:22] | Delta said it was adding Greenlight alongside AI-as-judge evaluations for deterministic checks. | Not stated | This was a customer adoption statement, not a dated launch; ask which checks are supported. Pricing and regions were not stated. |
| AWS Context | Shared business context layer [93:37] | A graph, retriever and approval workflow for definitions and sources, with source access checks and answer replay. | Not stated | Test conflicting definitions, permission changes and reviewer workload; general availability and regions were not stated. |
| AWS Quick | Quick for Industries [105:43] | Industry expert packages start with life sciences and connect to more than 500 AWS Registry of Open Data datasets. | “This week”; no formal release status stated | Compare the supplied definitions and datasets with the ones your teams actually use; pricing, eligibility and regions were not stated. |
| AWS Quick | Quick Docs [107:17] | Context-linked documents in Quick. | Preview sign-up open to Quick administrators; availability starting in December | Check which sources are supported and whether sign-up guarantees access; pricing and regions were not stated. |
| AWS Quick | Quick Sheets [107:49] | Context-connected spreadsheets; the demo pulled from Redshift, email and Slack. | To follow in early 2027 | Test refresh timing and who can read synchronized data; release type, exact date, pricing and regions were not stated. |
| AWS Quick | Quick Slides [107:49] | Slides join Quick’s productivity apps. | To follow in early 2027 | Ask which Context and refresh features carry over from Docs and Sheets; release type, pricing and regions were not stated. |
| AWS operations | AWS Ops Agent [110:56] | Successor to DevOps Agent, with pre-production change review, fixes users can approve and shared context across specialists. | Generally available | Check the DevOps Agent transition, integrations and approval boundaries; pricing and regions were not stated. |
| AWS Context | Free graph creation and storage [111:58] | Graph creation and storage are free across supported AWS databases and analytics services. | “Free to create and store”; no rollout date stated | Confirm the supported sources and what retrieval, connector activity and source queries cost; regions were not stated. |

*Status is as stated in the video and has not been checked against published release notes.*

## What Was Missing or Unclear

- The supplied transcript starts at [30:50] and ends at [135:27], although the listed video runtime is 104m 46s. The recap uses the supplied markers; there is no transcript for any material before the opening marker.
- The Aurora previews did not come with regional lists or prices. For the S3 Tables integration, AWS said data would be ready within minutes but did not specify a lag guarantee or how replication handles deletes and schema changes.
- The DuckDB numbers came from one live run on one MacBook. The year’s data had already been converted to Parquet, and the transcript did not give cache conditions, hardware specifications or end-to-end conversion time for the year.
- The Context comparison was one invoice question. AWS did not show results over a suite of tasks, what happens when definitions conflict across teams by design, or the cost of keeping the graph current.
- The Context graph pricing statement covered creation and storage, not a full workload bill. The supported-service list, retrieval charges and regional availability were not given.
- Cox’s 40% speed gain and nearly 50% quality gain, and the NBA’s over 97% accuracy, came without metric definitions or evaluation periods. They’re useful leads for follow-up, not planning baselines.

## Key Takeaways

- **Test Aurora branching on a real schema pull request.** Verify which fields are masked and which network settings are inherited, then measure setup and teardown time against your copy-and-restore process.
- **Use data groups only after testing tenant-level operations.** Restore one group, rotate its key and move it under load before assuming thousands of groups can safely share a cluster.
- **Split analytics tests by workload size.** Benchmark the same Parquet work locally and in the Athena public preview; use your own queue and bytes scanned, not the keynote’s 95% claim, to decide where distributed execution pays off.
- **Try system tables on a decision you already need to make.** The 90-day inactivity query is a useful starting point, but verify history coverage before using it to delete or tier data.
- **Borrow Delta’s stop path now.** Define who an agent acts for, how to replay a session and how to block one tool or agent at the gateway before letting it change a booking, record or production system.
- **Give a Context pilot an intentionally conflicting rule.** Start with a ticket and a policy page that disagree, as in the five-day versus 14-day invoice demo. Score answers, citations, permissions, tool calls and review effort.
- **Treat free graph storage as one line item.** Model retrieval, source-query and any connector or third-party charges separately before making Context part of every agent request.
- **Follow Rio Tinto’s order for modernization.** Use agents to map dependencies and hidden rules before granting write access to a legacy estate; validate that map with system owners before using it to guide a migration.

## Questions to Follow Up

1. For Aurora branching, which roles can bypass dynamic masking, what state is inherited from production, and what is billed when a branch sits idle?
2. For Aurora-to-S3 Tables replication, how are deletes, schema changes, backfills and replication interruptions handled, and how can operators measure lag?
3. What SQL, connector, security and cost differences should an Athena team expect between the current engine and the DuckDB-powered public preview?
4. For data grants, how will S3 and a trusted external engine prove that the right filter was applied and record that proof for audit?
5. For AWS Context, what happens when finance and sales intentionally use different definitions of “active,” how quickly do source permission changes take effect, and what is charged outside graph creation and storage?
6. Which Ops Agent actions always require approval, and what carries over for a team already running DevOps Agent in production?

## Notable Quotes

- “Agents always do what people do. Except one big difference. They do it at machine speed.” Swami Sivasubramanian [36:38]
- “Everything in the catalog, we believe, should be available to you without the catalog.” Andy Warfield [59:41]
- “The checklist is how we go fast.” Britney Doncaster [82:46]
- “We designed how to stop an agent before we ever let one start.” Britney Doncaster [87:55]
- “Agents don’t fail for lack of data. They fail for lack of meaning.” Swami Sivasubramanian [93:07]
- “The lesson, define right with the people who already do the work before you build for speed.” Franchesca Vasquez [115:10]

---

## Podcast Script

**MIKE:** Welcome to Episode 23 of SlackCasts by PodSlacker — where AI does the watching so you can do the listening. If you want a richer experience with today's episode, visit PodSlacker dot com slash SlackCasts — you'll find a written summary, key frame moments from the video, and an interactive AI chat to explore the topic as deep as you like. Now let's get into it.

**MIKE:** At the AWS re:Invent twenty twenty-six Data and AI keynote, Swami Sivasubramanian led with databases, Andy Warfield took analytics, and Franchesca Vasquez brought in customer stories. Their argument was that a better model won't rescue an agent whose data breaks the demo or whose identity breaks the security review.

**JORDAN:** That distinction matters if your team can already get an agent to answer questions. Getting it to change a Delta booking under the requesting employee's authority is a different test from getting the wording right in a demo.

**MIKE:** The biggest proposal was AWS Context, a shared layer for business definitions, source selection, and access checks. The pitch was that you shouldn't have to teach every agent, in a separate prompt, which overdue rule the billing team actually uses.

**JORDAN:** That's the proposal I'd test, but Delta's gateway is the piece I'd borrow first. AWS Context got one side-by-side invoice demo, while Delta described controls it uses to run supervised agents in production.

**MIKE:** Swami opened with three customer figures. He said NTT DOCOMO deployed five G networks eighty percent faster, the PGA Tour wrote tournament coverage up to ten times faster, and UC San Diego Health saved up to six hundred thirty staff hours a week by using agents to answer patient calls.

**JORDAN:** He also said those outcomes weren't typical. Without the old deployment cycle at NTT DOCOMO, the coverage turnaround at the PGA Tour, or the staffing baseline at UC San Diego Health, I wouldn't put any of those figures in a forecast.

**MIKE:** His counterweight was a Gartner survey of more than two thousand CIOs and executives. As he told it, their companies had roughly quadrupled their AI use cases without moving the success rate.

**JORDAN:** That's the tension I'd take back to a portfolio review. If real data breaks one demo and an unsettled trust model stalls another in security review, adding more use cases doesn't address either bottleneck.

**MIKE:** Amazon's own example started with one Stores team building an agent to triage tickets and post morning sprint recaps. Swami said more than twenty-seven hundred teams adopted it. Separately, he said users delegated more than a hundred forty million tasks to AWS Quick in twenty twenty-six and that Kiro had handled nearly eight billion model requests.

**JORDAN:** The Stores example tells me which recurring jobs people found worth handing off. The Quick task count and the Kiro request count tell me about volume, not whether the results were accepted or whether the work would have taken longer without the agent.

**MIKE:** Swami went back to a two thousand nine strategy memo that questioned why cloud databases should inherit single-server assumptions. DynamoDB was the first project out of that memo, he said, and it now scales up to a billion requests per second. He used that precedent to set up databases, analytics, and context as the three things AWS wants to rethink for agents.

**JORDAN:** The precedent for questioning the architecture is useful. The billion-request DynamoDB figure isn't evidence that the three Aurora features he presented are ready for the same kind of workload.

**MIKE:** The first of those was database branching for Amazon Aurora PostgreSQL, in preview. Swami said one of his teams averages about a hundred twelve commits an hour, and that an agent testing a schema change could get an isolated branch of current production data and schema instead of waiting on a copy-and-restore ticket.

**JORDAN:** I'd try it on a schema pull request that already gives your team trouble. If two branches can test incompatible migrations independently, that's a clearer win than making a clean test database a little faster to provision.

**MIKE:** The branching workflow linked a pull request to a database branch through GitHub Actions or AWS CodePipeline. AWS said the branch inherits parent cluster and network settings, applies dynamic data masking without moving the data, scales compute down when idle, and can be deleted when the work ends.

**JORDAN:** Scaling down isn't the same as costing nothing. I'd check which roles can bypass masking, which network and cluster settings actually carry over, and what happens to the branch if the normal pull-request cleanup doesn't run.

**MIKE:** The second preview was data groups for Amazon Aurora. Swami said one cluster can hold thousands of groups, each with a separate encryption key and independent backup and restore. He said a group that outgrows the shared cluster can typically move to another cluster in seconds.

**JORDAN:** I'd make the test about tenant operations, not the number of groups on a slide. Restore one group without disturbing a neighbor, rotate its key, and move it while both groups are serving traffic before you count on that density.

**MIKE:** The third preview was the Amazon Aurora PostgreSQL integration with Amazon S3 Tables. It continuously replicates selected data into Apache Iceberg tables. AWS said Athena, Amazon EMR, Amazon Redshift, or another compatible engine could query it within minutes without a separate pipeline for that feed.

**JORDAN:** The part I'd underline is selected data. Replacing a feed into Iceberg can be valuable, but I'd want operators to measure lag and see what happens to deletes, schema changes, and backfills before turning off the old pipeline.

**MIKE:** Swami described all three as ways to remove tickets from the development loop. But branching, data groups, and the S3 Tables integration were all previews, and the keynote gave no price, regional list, or preview eligibility for any of them.

**JORDAN:** I'd put them on different scorecards. Branching has to beat copy and restore on setup and teardown, data groups have to pass recovery and isolation tests, and the S3 Tables feed has to survive falling behind and catching up.

**MIKE:** Warfield shifted to what agents can discover before they run a query. He said AWS had worked across sixteen services over the past year to register fifty-seven types of data assets automatically, rather than waiting for someone to add them to the catalog. He didn't give a release status for that work.

**JORDAN:** I'd ask for the list of fifty-seven types and compare it with the estate your agents actually touch. I also want to know what an agent can see in discovery when the person behind it can't read the underlying asset.

**MIKE:** Warfield said AWS extended the S3 Metadata pattern to more than a hundred system tables across twenty services, publishing open Iceberg metadata in the customer's account. In his example, a ninety-day inactivity query joined the catalog, query histories from Athena, Redshift, and EMR, and S3 inventory. It surfaced about a petabyte in tables nobody had queried since August.

**JORDAN:** That's a useful candidate list for a storage review, not a deletion list. If the system tables miss a query engine or don't retain enough history, ninety days of apparent inactivity might just be ninety days of incomplete evidence.

**MIKE:** Warfield also said AWS moved catalog state to snapshots in S3 with a write-ahead log and saw about ten times its old transaction throughput. The other point, in his words, was, “Everything in the catalog, we believe, should be available to you without the catalog.”

**JORDAN:** I'd separate those claims. The tenfold gain was an internal result without a workload breakdown, but whether you can read and use the Iceberg metadata independently is something you can check for yourself.

**MIKE:** Hannes Mühleisen, who created DuckDB and co-founded DuckDB Labs, made the case for doing more analytics on one machine. He contrasted PostgreSQL's tuple-at-a-time execution with DuckDB's parallel, cache-sized batches and pipelined reads. He put CPU utilization at five to ten percent on one side and near a hundred percent on the other, without giving benchmark conditions.

**JORDAN:** The execution mechanisms explain what he wanted the demo to show. The utilization percentages don't establish a general comparison with PostgreSQL, and a busy CPU isn't itself a measure of how quickly the query finishes.

**MIKE:** He had about three hundred gigabytes of vessel tracking data in three hundred sixty-five daily CSV files. He pointed DuckDB at one file without setting the CSV dialect, inspected the inferred schema, and ran a count that came back at about nine million rows for that day.

**JORDAN:** I'd keep that schema inspection in the workflow. A clean inference on one CSV gets you started, but with three hundred sixty-five files I'd check whether the inferred types and null handling stay consistent across the year.

**MIKE:** He used DuckDB's summarize command for minimums, maximums, quantiles, and null percentages in one pass. Then he grouped the day's records by vessel name and found that the most common name was null. When the same aggregation over a month of CSVs took longer than he wanted to wait, he converted the month to Parquet and reran it.

**JORDAN:** The null result is a good reason to profile before you interpret the ranking. And the switch to Parquet was the turning point: he was trading up-front conversion work for a faster format on repeat queries, not claiming the raw CSVs were just as quick.

**MIKE:** For the full year, he used Parquet he'd prepared ahead of time. The live string aggregation over about three billion rows took two seconds on his MacBook, he reported.

**JORDAN:** So the headline is two seconds for that aggregation on prepared Parquet. It doesn't include a year's conversion time, and we didn't get the MacBook specs or the cache conditions.

**MIKE:** His second big query joined those roughly three billion vessel records to bounding boxes for United States ports. He filtered for moving vessels that met a length condition, then counted distinct ships by port and day. The terminal initially estimated two and a half minutes, but he reported a finish in thirteen seconds.

**JORDAN:** That tells me more than the string aggregation because he introduced a join, a filter, and a distinct count. I'd still test a representative join of my own and log the file layout and cache state rather than treating thirteen seconds as a planning number.

**MIKE:** Then he ran a window function over the port-by-day result and got a day-over-day comparison in a reported three hundredths of a second. It surfaced a drop in New York ship movements that he attributed to a blizzard. In a separate demo, he showed an interactive site he said Claude made in one prompt from the year's data to find the fastest sustained boat trips in United States waters.

**JORDAN:** The window timing was on the already summarized table, not on three billion raw records. And the Claude site showed a way to explore the dataset, but not how he validated the rankings or defined sustained speed.

**MIKE:** Warfield said more than ninety-five percent of queries can run on one host, but the remainder account for most bytes processed in services such as Amazon Athena. DuckDB Scales puts native DuckDB workers behind distributed task scheduling, on a shared fleet that can add workers for a wide scan and release capacity as the query contracts.

**JORDAN:** That argues for two test suites. Run the routine queries that might be cheaper to leave local, then run the scan-heavy tail where the shared fleet might actually earn its keep.

**MIKE:** DuckDB-powered Athena had entered public preview the day before the keynote. Warfield said he expected general availability early the following year. His pitch was that the DuckDB analytics code you write in a notebook or application could run in Athena without a rewrite.

**JORDAN:** I'd take the same Parquet workload into that public preview, but test more than whether the SQL parses. I'd compare connectors, security behavior, queue time, bytes scanned, and cost with the Athena engine the team already uses.

**MIKE:** DuckDB Labs plans to release the DuckDB Scales code as open source alongside Athena general availability, also described as early the following year. Warfield didn't state a standalone release status for DuckDB Scales or spell out what's included in the source release.

**JORDAN:** That's a separate milestone from the public preview. Until DuckDB Labs publishes the license and code, I wouldn't assume the full fleet implementation can run independently.

**MIKE:** Warfield's next proposal was data grants, also called data permissions, and he said they're still in development. In the design he showed, a grant stays with a Parquet file in Amazon S3 rather than living in DuckDB. If someone is allowed to read the full object, S3 serves it directly and DuckDB processes it locally.

**JORDAN:** That separates the place where you store the policy from the engine you happen to use. The harder case is a one-column grant, where handing back the raw Parquet file would expose more than the policy allows.

**MIKE:** For that one-column grant, the proposed S3 behavior is to refuse the raw read and return a list of trusted engines. DuckDB routes the query to Athena in the example, and Athena reads the file and returns only the allowed column. Warfield said the filter could instead run as customer code in AWS Lambda or in a trusted external engine.

**JORDAN:** S3 refusing the direct read is only half the enforcement story. I'd want an auditor to be able to tell which engine handled the request, which policy version it used, and how it proved it applied the right filter.

**MIKE:** AWS plans to open-source the grants policy language as a reference early the following year, then roll grants into its services gradually. Warfield didn't name a first service or give a rollout date.

**JORDAN:** A reference policy language doesn't give you portable enforcement by itself. I'd ask which engines will implement it and how AWS plans to test whether they interpret the same grant the same way.

**MIKE:** Delta chief architect Britney Doncaster started with the captain's fifteen preflight checklists, a ritual she said Delta repeats about five thousand times a day. Delta calls its equivalent platform Agentic Foundations. The first check is data readiness, including the semantic layer, so an agent doesn't automate inconsistencies the business already has.

**JORDAN:** That's a useful ordering, especially because the Delta agents she described can do more than answer questions. If a tool can change a booking, an inconsistent definition becomes an action someone has to account for.

**MIKE:** Delta uses on-behalf-of token exchange to carry the requesting human's identity through every agent and tool in the chain. Doncaster said the downstream booking system authorizes the human and the audit log records who asked for the change. Delta's agents currently run with human supervision.

**JORDAN:** That means I'd test the downstream authorization, not just the name on the initial request. The booking system should still deny a change the requesting human isn't allowed to make, even if the agent has done that same operation for someone else.

**MIKE:** Delta routes every agent, Model Context Protocol tool, and knowledge base through its gateway. The gateway allows only access approved in the enterprise registry. Agents and Model Context Protocol servers also go through one central deployment pipeline.

**JORDAN:** The registry and the pipeline do different jobs. The registry determines what can be reached through the gateway, while the pipeline is where I'd expect Delta to stop a change that doesn't meet its release requirements.

**MIKE:** Doncaster named tests, code coverage, evaluations, observability, and security scans as required evidence, with no team override. Alongside AI-as-judge evaluations, Delta said it was introducing AWS Greenlight for deterministic checks. She didn't identify the checks or give Greenlight a release status.

**JORDAN:** I'd ask Delta which failures go to a deterministic check and which still go to a judge model. The value of a gate you can't bypass depends on whether it catches failures that would actually matter on a booking workflow.

**MIKE:** At runtime, Delta traces a session from the user to the tool and back, then replays sessions when something looks wrong. It scores a sample of production traffic for correctness, grounding, and tool selection. New versions start as canaries, and traffic rolls back automatically if quality drops.

**JORDAN:** I like that tool selection gets its own score. An answer can look correct even after the agent called the wrong tool, and the trace gives the team a way to see the difference before promoting the canary.

**MIKE:** Delta also built its own kill switch at the gateway, which Doncaster said can block traffic within seconds. Live evaluations have a warning threshold and a shutdown threshold, and operators can intervene manually at the tool, agent, or gateway level.

**JORDAN:** I'd rehearse all three scopes. Blocking one tool can leave the rest of the agent useful, but I'd also test what happens to a booking change that's already in flight when the gateway stops new traffic.

**MIKE:** Delta's developer platform provisions agents and Model Context Protocol servers with tracing, evaluations, and the kill switch already in place. Doncaster said the first agent went from plan to supervised production in two months after the foundations were built.

**JORDAN:** So two months isn't the time to build the entire platform. What Delta reported is that once the common controls were in place, the first team could ship without building its own trace, evaluation, and stop path.

**MIKE:** Swami then introduced AWS Context as a shared layer across tables, documents, and software-as-a-service applications. He said it uses agent activity and expert corrections to keep definitions current and limits what an agent can see to what the requesting person may access. He didn't state a release status.

**JORDAN:** The useful part is putting a business rule somewhere other than an agent prompt. But I wouldn't infer that AWS Context is generally available from the level of detail on the slides or from seeing it in an invoice demo.

**MIKE:** In that demo, two agents got the same November invoice question, model, and data. The Context agent got the billing page, table, and columns in one application programming interface call, used the five-day overdue cutoff, and returned nine invoices with a source. The other agent saw both rules but chose a fourteen-day retry window from Jira and returned eight invoices after eighteen tool calls.

**JORDAN:** The failure wasn't that the second agent couldn't find the policy. It found both rules and picked the wrong one, so I'd compare Context against an agent that's already been told how to rank a billing policy against a Jira ticket.

**MIKE:** Swami said the Context run used less than half as many tool calls and less than a quarter of the tokens. The one call he showed located the page, table, and columns. The other agent spent calls looking for the billing page and later reading emails.

**JORDAN:** The token result is worth measuring, but it's one comparison, not a production benchmark or an invoice for the service. I'd track answer quality and source citations alongside calls, tokens, source queries, and the human work of maintaining the rules.

**MIKE:** Under the hood, the context graph starts with structure in the AWS Glue Data Catalog and infers relationships from documents and business applications. Swami's example linked a billing wiki page and a Jira ticket about the same overdue cutoff and flagged the conflict for review.

**JORDAN:** Flagging that conflict is different from knowing which rule wins. The graph can bring the right people to the decision, but I'd want to see how it records which rule has authority and where that rule applies.

**MIKE:** The built-in retriever is meant to let you connect sources once and query them through the agent retrieval interface or Model Context Protocol. For a question about active customers last quarter, Swami showed it combining a knowledge-base definition with customer records in Aurora and purchases in S3 Tables, with citations.

**JORDAN:** That's a more useful integration test than a lookup in one table. I'd rerun the active-customer question with Aurora available but the purchases source unavailable, and check whether the answer clearly says what's missing.

**MIKE:** Swami said Context continuously looks for duplicate, conflicting, stale, or ambiguous definitions and proposes changes for the team to approve. Separately, if a customer opts in, it can turn a successful retrieval path into a reusable skill after team approval, and carry expert corrections forward.

**JORDAN:** I'd count those proposed changes as work, not assume automation makes them free. For each approved skill, I want someone who can tell me what invalidates that retrieval path if the source changes or the definition is superseded.

**MIKE:** Teams can bring their own ontology graph or have Context draft one for approval. Swami illustrated a finance owner changing the active window from thirty to ninety days, with an approved change then picked up by agents across teams.

**JORDAN:** That's convenient if they all mean the same thing by active. If sales and finance intentionally use different windows, I'd want both definitions scoped and named, rather than having a finance approval silently change the sales answer.

**MIKE:** Swami said Context checks access again at the source before returning data and records every access. He also said teams can replay the path an answer took, including the definitions, rules, and sources it used.

**JORDAN:** I'd run the same query before and after revoking a source permission and measure when the change takes effect. Then I'd check the replay to see what an investigator can learn without exposing the restricted content to the wrong person.

**MIKE:** AWS said the business knowledge stays in the customer account, encrypted at rest and in transit, and isn't used to improve models. Swami named Amazon Bedrock AgentCore, Strands, and AWS Quick as integrations and said agents could connect through Model Context Protocol from day one.

**JORDAN:** Day one is an integration claim, not a date. I'd verify that identity and audit behavior match when an agent connects through Model Context Protocol versus one of the named AWS integrations.

**MIKE:** Swami said the QuickSight team started building a knowledge graph because even a question about revenue growth first required the system to work out which revenue the person meant. He said AWS Quick handled tens of billions of requests in twenty twenty-six, a different measure from the hundred forty million delegated tasks he cited earlier.

**JORDAN:** I'd keep those numbers separate. A request count doesn't tell you how many workflows someone delegated to Quick, and neither figure shows how often the graph resolved an ambiguous metric correctly.

**MIKE:** AWS introduced AWS Quick for Industries, with industry expert packages underneath a customer's own definitions. The first was for life sciences. Swami said it connects researchers to more than five hundred datasets in the AWS Registry of Open Data in one governed workspace, but he gave no formal release status.

**JORDAN:** I'd check how many of those five hundred datasets a team actually needs and how the package handles a term your company defines differently from the industry default. He also didn't say who is eligible or what the package costs.

**MIKE:** For AWS Quick Docs, Swami said Quick administrators could sign up for preview access that day, with availability starting in December. AWS Quick Sheets and AWS Quick Slides were to follow in early twenty twenty-seven. The Sheets demo pulled columns from Redshift, brought in email and Slack updates, and contrasted that with Amazon finance working from exports that were typically two days old.

**JORDAN:** Docs sign-up isn't the same as guaranteed preview access, and the Sheets demo doesn't tell me what Slides will do. For Sheets I'd test refresh timing and who can read the synchronized Redshift, email, and Slack data once it's in the sheet.

**MIKE:** Swami also told a personal story about a late Slack debate over model-specific versus model-neutral agent harnesses. He said Quick sent him a research slide the next morning and then sent relevant reports daily. He didn't announce that as a separate release or give a measured outcome.

**JORDAN:** The Slack thread makes it a concrete example of proactive work. I'd want to see where Quick is allowed to look for a report like that, how the suggestions are grounded, and who controls whether they keep arriving every day.

**MIKE:** On operations, Swami said thousands of customers were using AWS DevOps Agent in production. He cited one customer completing disaster recovery in under forty minutes, but didn't give the customer's prior recovery time.

**JORDAN:** Under forty minutes is a duration, not a reduction. I'd ask what was restored, which work the DevOps Agent did, and what the team had already rehearsed before treating that as a comparable recovery result.

**MIKE:** The successor, AWS Ops Agent, was announced as generally available. AWS said it reviews changes before production and proposes fixes that users can approve. It also puts networking, architecture, AI workload, and FinOps specialists on shared context so teams connect their tools once.

**JORDAN:** Fewer integrations to configure is useful, but I want the approval boundary in writing. If a team already runs DevOps Agent, I'd also check which connections, permissions, and procedures carry over to Ops Agent.

**MIKE:** Swami said creating and storing context graphs is free across supported AWS database and analytics services. He didn't give the supported-service list or a rollout date for that pricing statement, and he didn't say retrieval or source queries were free.

**JORDAN:** I'd put a zero on the graph creation and storage line where the offer applies, not on the whole workload. A cost estimate still has to account for retrieval, connector activity, source queries, and any third-party charges.

**MIKE:** Franchesca Vasquez, AWS's vice president of Frontier AI Engineering and Services, described Rio Tinto using agents to map a thirty-year-old mine-to-ship system. It spanned more than five thousand tables, eighty schemas, and about a hundred forty applications. She said the agent-assisted map took weeks, versus months for an incomplete manual map, and Rio Tinto now reuses it in modernization projects.

**JORDAN:** That's a deployed mapping workflow with a reusable output, not a claim that agents migrated the mine-to-ship system. I'd validate the dependency map with the system owners before giving an agent permission to change any of those applications.

**MIKE:** Vasquez said AWS engineers and the National Basketball Association applied basketball logic to live tracking data and reached over ninety-seven percent accuracy on shots. She didn't specify whether that was a production deployment or an evaluation, and she didn't give a previous accuracy figure.

**JORDAN:** I'd ask what counted as a correct shot result and who labeled the reference set. The useful lesson is to define correctness with basketball experts, not to treat ninety-seven percent as a benchmark for a different tracking task.

**MIKE:** At Marsh, Vasquez said audit controls went into the first build rather than being added for review. She said its first use case reached production about two months after work began and Marsh has since extended it on its own.

**JORDAN:** That's an explicit production claim, unlike the status of the NBA work. I'd ask which audit evidence Marsh captured from the start and what the first use case was, so I know whether that two-month timeline has any bearing on my project.

**MIKE:** Vasquez said her AWS team averages more than fifty-five hundred customer engagements a year across over ninety countries. She offered forward-deployed engineers who would build alongside customers and leave behind the patterns, context, and skills, without giving eligibility or terms.

**JORDAN:** I'd ask exactly what gets handed over and who owns maintenance after AWS leaves. Marsh extending its own work is the outcome I'd want to confirm, rather than using the engagement count as a proxy for it.

**MIKE:** Vasquez then interviewed Marianne Johnson, Cox Automotive's executive vice president and chief product officer. Johnson said Cox started unifying data about a decade earlier, went all-in on AWS in twenty eighteen, and decided to go all-in on agentic AI after re:Invent two years earlier. She put Cox at twenty-nine thousand employees, thirteen major brands, and seventeen billion vehicle valuations a year.

**JORDAN:** That history changes how I'd read Cox's rollout. A company that spent a decade connecting data for thirteen brands didn't start this agent program by connecting its first data sources.

**MIKE:** Johnson said twenty times faster was a goal, not a result. For the eight-thousand-person engineering team, she reported forty percent faster work, a comparable throughput gain, and close to a fifty percent quality gain. She also said human accountability for production code remained mandatory.

**JORDAN:** I want definitions and a measurement period before comparing those gains with another engineering team. And I'd ask whether the forty percent includes the human review Cox still requires before code goes into production.

**MIKE:** Johnson said the Virtual Contact Assistant was one of more than a hundred AI-powered Cox products already in market. More than a thousand dealers were using it, and she reported a twenty-five-fold speed improvement and a ten percent lift in engagement.

**JORDAN:** A thousand dealers makes it clear this wasn't just a demo. It doesn't tell me what got twenty-five times faster, though, or which engagement measure rose ten percent over what period.

**MIKE:** Despite those early results, Cox paused wider rollout to standardize identity, connections, and guardrails. Johnson said model choice through Amazon Bedrock, built-in security, and the existing AWS relationship influenced Cox's decision to expand on AWS Quick.

**JORDAN:** The pause is the operational lesson I'd take from Cox. It reminds me of Delta's decision to put the gateway and deployment controls in first, but Cox's choice of Quick also reflects an existing vendor relationship that another company might not have.

**MIKE:** For business workflows, Johnson said Cox deployed more than a hundred seventy-three AI-powered processes in twenty twenty-six and saved more than twenty thousand hours. In financial planning and analysis, she said Quick took a CFO deck from more than three days of preparation to one hour. She put AWS Context and DuckDB in the exploration category, with a goal for agentic AI to reach every part of Cox in twenty twenty-seven.

**JORDAN:** The CFO deck is a concrete production workflow to ask about, separate from the engineering metrics. It isn't a production win for AWS Context or DuckDB, and the twenty twenty-seven goal isn't a report that the rollout is done.

**MIKE:** Swami closed with cloud and AI infrastructure at the bottom, databases and analytics above that, then Context supplying business meaning and agents running above it on services such as Bedrock AgentCore. He included Greenlight in the trust layer without giving it a separate launch date.

**JORDAN:** I'd read the stack as AWS's proposed architecture, not as an all-or-nothing purchase. Delta's supervised production controls included a stop switch it built itself, and you don't have to wait on Greenlight or Context to define how to stop your own agent.

**MIKE:** On the expo floor, AWS solutions architect Fiona McCann and AWS GameDay principal developer advocate AM Grobelny hosted Brooke, a senior developer advocate in agentic AI and automated reasoning, and Nick Walsh, a principal technologist on the keynote team. Walsh returned to Aurora branching, DuckDB in Athena, and Aurora-to-S3 Tables replication as ways to reduce provisioning and pipeline work.

**JORDAN:** The panel used Cox to explain why faster queries don't settle what the data means. It didn't give a new release date, and I'd temper the idea that native replication removes the implementation work: the Aurora preview still has to meet your recovery and data-quality requirements.

**MIKE:** So on the guest evidence, Mühleisen's MacBook timings and Swami's invoices were demos. Doncaster described supervised production at Delta, and Johnson described in-market dealer adoption and deployed business workflows at Cox. McCann's expo panel recapped the announcements rather than adding another customer result.

**JORDAN:** And the customer cases Vasquez brought didn't all establish the same thing. Marsh explicitly reached production, Rio Tinto was reusing an agent-built map, and the NBA accuracy claim came without a deployment status. Swami's NTT DOCOMO, PGA Tour, and UC San Diego Health figures were selected customer examples, not a representative success rate.

**MIKE:** One scope note: the supplied transcript starts with Swami's introduction and ends after the expo-floor discussion, so there's no basis here to recap material before that introduction. The release statuses are as spoken, not checked against release notes. That leaves basic gaps on price, regions, and eligibility for the Aurora previews, and on regions and general availability for Context.

**JORDAN:** The evidence gaps are just as important. The MacBook run lacked cache and hardware details, the invoice demo lacked a task suite and an estimate of review effort, and the Cox and NBA figures lacked definitions or evaluation periods. Each gives you a question to investigate, not a baseline to carry into planning.

**MIKE:** My first test would be a real Aurora schema pull request: measure setup and teardown against copy and restore, check which roles can bypass masking, and ask what an idle branch costs. For Aurora-to-S3 Tables, I'd make the preview handle deletes, a schema change, a backfill, and an interruption, then verify how operators measure lag.

**JORDAN:** I'd take one routine Parquet workload and one scan-heavy workload into the DuckDB-powered Athena public preview, then compare SQL, connectors, security, and cost with the current engine. And I'd try the system tables on a real storage decision, checking history coverage before tiering anything the ninety-day query flags.

**MIKE:** The Context test I'd run is the five-day policy against the fourteen-day ticket, plus a case where finance and sales intentionally disagree. Score the answer, citations, calls, and reviewer effort, then revoke a source permission and see how fast the result changes. Ask for the full workload bill rather than assuming graph storage covers it.

**JORDAN:** For any agent that acts, my takeaway is Delta's sequence: carry the human identity, trace a real request, and rehearse stopping one tool at the gateway before launch. For the proposed S3 grants, ask how an external engine proves it applied the filter and where that proof appears in the audit record. For Ops Agent, ask which actions always need approval and what actually carries over from a production DevOps Agent setup.

**MIKE:** That's a wrap on today's SlackCast. Head over to PodSlacker dot com slash SlackCasts for the written summary, visual key moments, and an AI chat to dive even deeper into today's topic. Until next time — slack off smarter.

