# AI discipline: UCLA's data foundation and framework for saying no

**Source:** https://www.youtube.com/watch?v=nHM9tQUzJDc  
**Video ID:** `nHM9tQUzJDc`

---

## Overview

AWS’s Mary Strain and Aditya Singh joined UCLA Deputy CIO Veronica Garcia for a conference session on building a data foundation for AI and deciding which projects deserve to go into production. Singh showed why an agent needs a map of institutional data, definitions, and permissions rather than just a set of connectors; Strain separated those technical controls from the institutional decision about what to build. Garcia made that distinction concrete with UCLA’s three-tier approach, which lets individuals experiment with approved tools while bringing IT in before a prototype becomes a shared workflow or enterprise service. The most useful rule for practitioners is to make the production decision during the pilot: measure usage, cost, and security alongside whether the tool works, and name the person who will keep it working.

## Highlights

### Why AI pilots stall

- **Spending is not the same as institutional value.** Strain cited $644 billion in what she called sunk costs on AI capabilities in 2025. She pointed to shadow AI, fragmented data, and investments in individual productivity that had not translated into enterprise productivity. [02:12]
- **Use-case selection is a production bottleneck.** Strain said she sees few pilots go into production and asked whether requests originate with the people who own the business problem or are conceived inside IT. Her proposed order was a modern data foundation, a shared AI platform, then use cases chosen for mission and value. [03:15]

### What a campus agent needs to know

- **Transfer credit is a consequential test.** Singh’s hypothetical chatbot tells a student that CS 110 from another college is “probably” a free elective. If that course actually satisfies a degree requirement, the student could pay to repeat it or spend another semester enrolled. [05:23]
- **Four kinds of context.** Singh distinguished structured records such as student information system tables, documents such as catalogs and policies, permissions held in single sign-on and enterprise systems, and the unwritten rules a staff member with 10-plus years of experience knows. He argued that this institutional context is worth preserving even as models change. [07:29]
- **Connectors tell an agent what it can reach, not what to use.** Singh contrasted giving a model MCP servers for every source with giving it a map that identifies authoritative sources and shows how they relate. A model left to infer authority from table names can mistake a version label for proof that a table is current. [09:04]
- **The “at risk” query exposes the cost of guessing.** In Singh’s adviser example, an agent without context lists tables, samples rows, and tries to infer how students join to advisers. It can also invent a definition—say, a 2.5 GPA—when the institution’s rule might instead be based on attendance. Singh described repeated exploration as a token cost but gave no measured savings. [10:39]

### The semantic layer and AWS Context

- **Discovery is separate from querying.** Singh said SQL tables and documents can stay where they are. The semantic layer tells the agent where to look and what columns and terms mean; a graph can express relationships that a catalog or spreadsheet of definitions alone may not make clear. [13:23]
- **The same adviser question, with a map.** In the second walkthrough, the agent first looks for the source for “advisees” and the definitions of “at risk” and “on-time.” Singh said the resulting answer is traceable to the mapped sources and policies rather than inferred from table names and sampled rows. [16:03]
- **AWS Context.** Singh described the service, which he said was announced around the New York Summit in June 2026, as building and maintaining a knowledge graph from inputs such as schemas and unstructured documents. In the transfer-credit example, a graph link between courses in two systems supplies the missing relationship; Singh said the same link can serve more than one use case. [15:32]
- **Use the caller’s identity.** Singh recommended propagating the signed-in user’s identity rather than giving an agent a broadly privileged service or application identity. In the adviser example, the agent should see that adviser’s assigned students, not all student records. [19:40]
- **Start with a question you can grade.** Singh recommended “Is the student in good academic standing?” before attempting a more complex financial-aid decision. If one well-defined SQL query answers the question, he said to use it rather than adding a context layer. [21:48]
- **Write down the rules people carry in their heads.** Singh suggested expressing unwritten definitions and procedures as text skills. He said AWS Context can index those skills so an agent can find institutional terms that do not appear in the underlying SQL schema. [23:22]

### Technical governance versus deciding what to build

- **Amazon Bedrock.** Strain said Bedrock offers more than 100 models and a central place to manage identity, access, guardrails, security, and cost. Her argument was that teams should not recreate those controls for every use case or model change. [26:00]
- **Amazon Bedrock AgentCore.** Strain named AgentCore alongside Bedrock in the shared platform layer. She said applications built on that layer could inherit common controls, but did not break down which controls each service supplies. [27:33]
- **The platform cannot make the institutional decision.** Strain put legality, mission fit, and long-term support on the organizational side of governance. Garcia then framed “no” as a search for the right answer: an existing tool, a query, a different implementation, or no project at all. [27:03]

### Bruin Cloud in a distributed university

- **A shared platform without centralizing every project.** Garcia described UCLA as a federated environment with 12 professional schools and one college. Bruin Cloud is its multicloud collection of architectures, tools, and practices, with AWS as the largest footprint. Central IT built it with cybersecurity so researchers could work in sandboxes with controls appropriate to their data. [32:48]
- **AI intake and platform boundaries.** Garcia said AI platforms sit in front of Bruin Cloud and that cloud intake gave UCLA a place to develop its AI harness and gateway approaches. The platform serves both institution-wide financial and financial-aid transformations and projects run by individual principal investigators or departments. [34:56]
- **Amazon Redshift.** Garcia named Redshift as one component of UCLA’s lakehouse. She described the overall architecture as supporting flexible ingestion and integration for enterprise applications as well as reporting and analytics. [35:26]
- **Amazon S3.** Garcia named S3 as the other lakehouse component. The data estate she described includes enterprise and departmental data, student records, facilities and device data, networks, and FinOps. [35:26]
- **Product operations is part of the architecture.** Garcia said UCLA asks who will maintain a service, how it will be funded, and who will keep its context current. Even for a lightweight effort, the team wants a named person responsible for it. [35:56]
- **First six months.** Garcia reported more than $1 million in Bruin Cloud savings and 30× researcher growth in the first six months after launch. She said the savings did not capture all indirect savings and cost avoidance; she did not give starting or ending researcher counts. [36:26]

### Turning data governance into a working catalog

- **The starting point was siloed definitions and manually built reports.** Garcia said UCLA was approaching two years of data governance work. She singled out student information as more fragmented and harder to agree on than ERP data; the challenge was getting units to agree on authoritative sources while continuing to build locally. [38:05]
- **Faster delivery after the lakehouse work.** Garcia said some requests that previously took six months or a year could now take days or weeks, depending on size. She attributed the change to the cloud architecture and more flexible integration but did not name comparable requests. [40:39]
- **Monthly decisions, then six-week steward pilots.** UCLA brought cross-functional campus leaders together monthly and expected each meeting to produce something concrete. Garcia said UCLA’s AI-enabled tools generate data dictionaries in hours, and stewards worked through the entire financial domain in about six weeks in a pilot. [41:11]
- **UCLA Data Hub.** The interactive catalog lets staff find reports and tables, ask questions through a chatbot, and see classifications such as P3, which Garcia described as “handle with care.” Garcia said the AI-generated definitions were about 80–85% accurate before people edited them. [42:48]

### Three tiers from prototype to enterprise service

- **Readiness has three dimensions.** Garcia distinguished organizational readiness, including governance and compliance, from data readiness and solution readiness. A Claude prototype on a stack UCLA does not support was her illustration of why adding a single sign-on page does not make a tool ready to deploy. [44:25]
- **Tier 1: individual experimentation.** Staff can prototype with UCLA-approved tools, which provides the contract terms and institutional-data protections UCLA requires for this kind of use. [45:31]
- **Tier 2: shared workflows.** UCLA wants IT involved before a prototype expands into a shared workflow, particularly when compliance obligations or sensitive information enter the picture. [45:31]
- **Tier 3: enterprise use.** Garcia described the third tier as fully enterprise. The point of early IT involvement is to catch hardening, support, or migration needs before a team assumes its prototype can be scaled as built. [46:01]
- **Pilot the operating model, not just the feature.** Garcia said UCLA tests actual usage, metering, and security in small pilots. Metering showed that one tool was the wrong fit for a use case and gave UCLA evidence for vendor negotiations; she did not identify the tool. [47:34]

### How UCLA gets to yes, no, or not this way

- **Ask users before selecting the implementation.** Garcia said UCLA brings student, faculty, staff, and alumni input into discovery rather than relying on a stakeholder to speak for them. For AI in instruction and related data use, the team consults the Academic Senate before rollout. [48:36]
- **Bruin Chat.** UCLA expects campus partners using the tool to name a person and set a review cadence for feedback and ongoing maintenance. Garcia said product managers review with partners regularly, in some cases weekly and in others monthly. [49:40]
- **What earns a yes.** Garcia looks for impact at a meaningful scale, sustainable economics, mission fit, and someone able to support the service. If neither IT nor the requesting unit can own it, she treats that as a sustainability problem, not a detail to resolve after launch. [50:43]
- **“AI-ready” may mean appropriate, not just connectable.** A student reviewing the Data Hub asked whether UCLA labels data as AI-ready. Garcia said that prompted a campus governance discussion about whether data is appropriate for AI use, not merely whether a tool can ingest it. She did not describe an adopted labeling policy. [51:14]
- **Reasons to turn a proposal down.** Garcia cited limited impact, no credible sign of value, an architecture UCLA cannot support, or no way to tell if the solution works. For projects that proceed, UCLA looks at adoption, other project metrics, and sentiment. [51:45]

### Five examples that came out of the approach

- **Business-school alumni outreach on Amazon Bedrock.** Garcia said one UCLA business school used Bedrock to personalize outreach at scale and saw a more than 132% increase in dollars raised. She gave no comparison period, starting amount, or comparison group. [52:48]
- **Bruin Cloud in a production of *Xanadu*.** A professor in UCLA’s School of Theater, Film and Television used the platform with students to iterate on and create parts of the production. Garcia did not specify which parts or how the work was evaluated. [53:20]
- **Kiro developer onboarding.** Garcia reported that UCLA had onboarded more than 1,100 developers. She described playbooks, mandatory check-in standards, built-in security controls, a training curriculum, and a continuing community of practice. [53:20]
- **Research computing.** Garcia said UCLA’s Office of Advanced Research Computing was using Amazon Trainium, Inferentia, and SageMaker across 10 funded proposals representing more than $110 million. She presented that as the value of the funded proposals, not as savings or funding generated by the tools. [53:51]
- **Student-built experience platform.** Garcia described a community where students can post projects, offer their skills, and find collaborators. She did not give an adoption count. [54:25]

## Speakers, Guests and Customers

- **Mary Strain, AI and machine learning strategy specialist for U.S. education, AWS.** Framed AI readiness and distinguished platform controls for identity, access, security, guardrails, and cost from institutional decisions about legality, mission, and support. [00:00]
- **Aditya Singh, AI/ML specialist solutions architect for U.S. public sector, AWS.** Used hypothetical transfer-credit and adviser queries to demonstrate how a semantic layer changes what an agent looks up. The walkthrough was not presented as a UCLA deployment or a measured comparison. [00:32]
- **Veronica Garcia, Deputy CIO, UCLA.** Described UCLA’s three-tier intake and its operating results for Bruin Cloud: more than $1 million saved and 30× researcher growth in the first six months, without a starting researcher count. She separately described the roughly six-week financial-domain stewardship pilot. [00:32]

## What Was Missing or Unclear

- The adviser walkthrough showed a different lookup sequence, but AWS gave no before-and-after figures for token use, latency, answer accuracy, or permission failures. AWS Context pricing, regions, and current release status were not stated.
- Bruin Cloud’s first-six-month results lacked a savings calculation, a spending baseline, and starting and ending researcher counts. The session also did not identify equivalent requests behind the shift from months to days or weeks.
- The Data Hub’s 80–85% definition accuracy came without a sample size, a scoring rubric, or examples of errors stewards had to catch.
- Garcia explained the three tiers but did not show an intake form, a tier-boundary checklist, or who makes the final decision when a sponsor and IT disagree.
- The more than 132% fundraising increase came without a campaign timeframe, comparison group, or information about other changes to the campaign.

## Key Takeaways

- **Test a semantic layer against a plain query before adopting it.** Use a gradeable question such as academic standing, and add a graph only if the agent must resolve relationships or policies a straightforward query cannot handle.
- **Test permissions as well as answers.** Run the “at-risk advisees” query as two different advisers and verify that the same definition applies without exposing either adviser’s students to the other.
- **Make stewardship a short, bounded assignment.** Try UCLA’s six-week domain model: generate draft definitions, have named stewards correct them, and publish both the approved meaning and the data classification where people discover the data.
- **Set the handoff point before people prototype.** UCLA’s jump from approved individual tools to IT-reviewed shared workflows is a useful boundary to publish before a request arrives to put single sign-on in front of an unsupported prototype.
- **Agree on pilot exit criteria before the demo.** Use metering, actual usage, and security findings to decide whether to scale, change tools, or stop; a working demo answers only one of those questions.
- **Name the owner before approving production.** Borrow Bruin Chat’s weekly or monthly review pattern and decide who will act on feedback, refresh context, and pay to keep the service running.

## Questions to Follow Up

- **For AWS:** How does AWS Context enforce the caller’s permissions during graph discovery as well as during the final data query, and can customers audit those steps separately?
- **For AWS:** On the same “at-risk advisees” question and model, what were the differences in tool calls, tokens, latency, and answer accuracy with and without the semantic layer?
- **For UCLA:** How did you calculate Bruin Cloud’s first-six-month savings and 30× researcher growth, and what costs were excluded?
- **For UCLA:** Who validates AI-generated glossary definitions, and what would an AI-ready label permit beyond what a UC P-level classification already tells users?
- **For your team:** What event triggers Tier 2 review: the first shared user, the first sensitive record, or the first dependency on the output for an operational decision?

## Notable Quotes

- “The big question is what should we build and why?” Mary Strain [27:03]
- “Is it a query or is it an AI?” Veronica Garcia [46:32]
- “We pilot the usage. We pilot the metering. We pilot even the security in small doses.” Veronica Garcia [47:34]

---

## Podcast Script

**JORDAN:** Welcome to Episode 32 of SlackCasts by PodSlacker — where AI does the watching so you can do the listening. If you want a richer experience with today's episode, visit PodSlacker dot com slash SlackCasts — you'll find a written summary, key frame moments from the video, and an interactive AI chat to explore the topic as deep as you like. Now let's get into it.

**JORDAN:** This was an AWS conference session with Mary Strain, who works on AI strategy for U.S. education, and Aditya Singh, an AI and machine learning solutions architect for U.S. public sector. Their guest was UCLA Deputy CIO Veronica Garcia. The session went from what an agent needs to know about your institution to how the institution decides whether to deploy it.

**MIKE:** I’d keep those two discussions separate. Singh walked through a hypothetical adviser query, not a UCLA deployment. Garcia was describing how UCLA actually handles the handoff from a personal prototype to a shared service.

**JORDAN:** And that handoff was the most consequential part for me. Garcia said UCLA pilots actual usage, metering, and security, not just whether the feature works. In one pilot, metering convinced them they had the wrong tool for the use case.

**MIKE:** That’s a better reason to run a pilot than getting a sponsor to approve a demo. If metering can change the tool choice, it needs to happen while changing tools is still an option.

**JORDAN:** Strain opened with six hundred forty-four billion dollars in what she called sunk costs on AI capabilities in twenty twenty-five. She pointed to shadow AI, fragmented data, and a gap between gains for individual users and gains for the enterprise.

**MIKE:** I wouldn’t read six hundred forty-four billion dollars as a measured total of money wasted. The narrower point is worth keeping: an assistant can save one person time without changing the throughput or quality of the process they work in.

**JORDAN:** Strain said she sees few pilots reach production, and she asked where the requests originate. Are the people who own the business problem asking for a solution, or is IT coming up with one on its own? Her sequence was a modern data foundation, a shared AI platform, and then use cases selected for mission and value.

**MIKE:** I’d want the process owner in the room even before the platform is settled. Otherwise IT can build the shared layer and still not know which workflow needs to improve or what result would justify changing it.

**JORDAN:** Singh made the stakes concrete with transfer credit. A student asks whether CS one ten from another college counts toward a computer science degree, and the hypothetical chatbot says it’s probably a free elective. If the course actually meets a degree requirement, that guess could mean paying to repeat it or staying an extra semester.

**MIKE:** In that example, the chatbot doesn’t just need to find the catalog. It needs to know which source can establish that those two courses are equivalent for that degree. A fluent answer is no help if it comes from the wrong authority.

**JORDAN:** Singh split that institutional context into four kinds: structured records in systems like the student information system, documents like catalogs and policies, permissions in single sign-on and enterprise systems, and the unwritten rules a staff member with more than ten years on the job might know. His point was that those rules and relationships are worth preserving even as the models change.

**MIKE:** That’s where his comparison with Model Context Protocol servers was useful. A connector can tell an agent what it can reach, but it doesn’t tell it that a table with version two in the name has been superseded, or that a particular office owns the official definition.

**JORDAN:** The adviser example showed what happens when the agent has to guess. Asked how many advisees are at risk, it lists tables, samples rows, and tries to infer how students join to advisers. It might also decide that a two point five grade point average is the cutoff when the campus rule is based on attendance.

**MIKE:** Those are two different failure modes. Singh said the repeated exploration burns tokens, but he didn’t measure the cost. Even if the extra calls are cheap, a correct count under an invented definition is still the wrong answer.

**JORDAN:** His proposed fix separates discovery from querying. The SQL tables and documents stay where they are, while the semantic layer tells the agent what terms and columns mean and where to look. A catalog or spreadsheet can carry definitions, but Singh favored a graph for expressing how the sources relate.

**MIKE:** So I wouldn’t start by asking whether we need a graph. I’d start by asking whether our existing catalog can identify the authoritative student table and the adviser assignment relationship clearly enough for this specific task.

**JORDAN:** In the second walkthrough, the agent doesn’t start by listing all the tables. It looks for a source for advisees and definitions for at risk and on-time. Singh said that made the answer traceable to mapped sources and policies rather than inferred from names and sampled rows.

**MIKE:** That showed a different lookup sequence, not a measured improvement. I’d want to see which policy version and source the answer used, then verify that those were the ones the institution intended.

**JORDAN:** The service Singh put behind that approach was AWS Context, which he said was announced around the New York Summit in June twenty twenty-six. He described it as building and maintaining a knowledge graph from inputs such as schemas and unstructured documents. In the transfer-credit example, a link between courses in two systems supplies the missing relationship, and he said the same link can serve more than one use case.

**MIKE:** Reuse is a reason to govern the link, not just generate it. If the course equivalence is wrong or out of date, I’d want to know who can correct it and which other workflows were relying on it.

**JORDAN:** Singh also recommended carrying the signed-in caller’s identity through the system instead of using a service or application identity with broad access. In the adviser example, the agent should see the students assigned to that adviser, not the entire student population.

**MIKE:** I’d test that at two points: what the adviser can discover in the graph and what the final query can return. A correctly filtered result doesn’t by itself show that the discovery step respected the same boundary.

**JORDAN:** Singh’s advice was to start with a question you can grade, like whether a student is in good academic standing, before tackling a financial-aid decision. If a single well-defined SQL query can answer it, use the query. For rules that only staff know, he suggested writing text skills, which he said AWS Context can index even when the terms don’t appear in the schema.

**MIKE:** Good academic standing gives you a baseline with a known answer. If you add a text skill for a rule the schema can’t express, I’d put someone in charge of updating it when the policy changes, just as I would for that course link.

**JORDAN:** Strain then moved up to the shared platform. She said Amazon Bedrock offers more than one hundred models and a central place to manage identity, access, guardrails, security, and cost. She named Amazon Bedrock AgentCore alongside it and argued that applications could inherit common controls rather than rebuilding them for each use case or model change.

**MIKE:** She didn’t break down which controls belong to Bedrock, which belong to AgentCore, and which the application team still has to implement. I’d ask for that division of responsibilities before treating inheritance as evidence that a particular workflow is covered.

**JORDAN:** Strain put legality, mission fit, and long-term support on the institution’s side of the decision. Garcia took that one step further: saying no to a proposed implementation could mean using something UCLA already has, writing a query, building it differently, or deciding not to do the project.

**MIKE:** That distinction matters when the intake request is already framed as an AI build. Bedrock can give you a place to run it, but it can’t tell you whether a query would solve the sponsor’s problem with less to maintain.

**JORDAN:** Garcia described UCLA as a federated environment with twelve professional schools and one college. Bruin Cloud is their multicloud collection of architectures, tools, and practices, with AWS as the largest footprint. Central IT built it with cybersecurity so researchers could work in sandboxes with controls appropriate to their data.

**MIKE:** For a campus organized that way, I’d judge the shared platform by whether a researcher can get a suitable sandbox without having to invent a security process. That’s different from asking central IT to run every research project.

**JORDAN:** Garcia said the AI platforms sit in front of Bruin Cloud, and cloud intake gave UCLA a place to develop its AI harness and gateway approaches. On the data side, she named Amazon Redshift and Amazon Simple Storage Service, or Amazon S three, as components of the lakehouse. She described flexible ingestion and integration for enterprise applications as well as for reporting and analytics.

**MIKE:** Putting the AI platforms in front of Bruin Cloud doesn’t make every dataset behind them suitable for the same use. Garcia’s list ranged from departmental and student records to facilities, device, network, and FinOps data. I’d expect those to call for different decisions about who can use them and why.

**JORDAN:** The platform supports both university-wide financial and financial-aid transformations and projects run by individual principal investigators or departments. And Garcia put product operations on the architecture slide. Even for a lightweight effort, UCLA asks who maintains it, how it gets funded, and who keeps its context current.

**MIKE:** I like the distinction between hosting a principal investigator’s project and taking responsibility for it as an enterprise service. A shared platform can make the project easier to run, but it doesn’t settle who updates the rules or pays to keep it running.

**JORDAN:** For the first six months after launch, Garcia reported more than one million dollars in Bruin Cloud savings and thirtyfold researcher growth. She said UCLA hadn’t captured all indirect savings and cost avoidance.

**MIKE:** Those are UCLA’s figures for an operating platform, not a forecast, but they’re hard to interpret without denominators. Thirtyfold growth means different things at different starting counts, and the million-dollar figure needs a spending baseline and a calculation.

**JORDAN:** Data governance was a separate effort, approaching its second year when Garcia spoke. UCLA started with siloed definitions and manually built reports, and she said student information was harder to reconcile than enterprise resource planning data. The goal was to agree on authoritative sources without preventing units from continuing to build locally.

**MIKE:** The harder decision there is which student information definition the campus will stand behind. A local report can still serve a local purpose, but an agent needs to know when that report is not the institution-wide authority.

**JORDAN:** Garcia credited the lakehouse and more flexible integration with cutting some requests from six months or a year to days or weeks, depending on size. On the governance side, UCLA brought cross-functional campus leaders together monthly and expected something concrete out of each meeting. AI-enabled tools drafted data dictionaries in hours, and stewards worked through the financial domain in a roughly six-week pilot.

**MIKE:** The six-week pilot is the part I’d try to replicate: give named stewards a domain and an end date. I wouldn’t set a delivery target from the months-to-weeks claim, because Garcia didn’t identify comparable requests on either side.

**JORDAN:** The result staff can see is the UCLA Data Hub. It’s an interactive catalog with a chatbot, report and table discovery, and classifications such as P three, which Garcia described as “handle with care.” She put the AI-generated definitions at about eighty to eighty-five percent accurate before people edited them.

**MIKE:** That percentage doesn’t tell a steward what sort of review to do. Garcia didn’t give a sample size, scoring rubric, or examples of errors, so we don’t know whether the drafts mostly needed copy edits or sometimes got the underlying meaning wrong.

**JORDAN:** Garcia separated organizational readiness, including governance and compliance, from data readiness and solution readiness. Her example of the last one was somebody bringing in a Claude prototype built on a stack UCLA doesn’t use and asking IT to put a single sign-on page in front of it. UCLA’s tier one gives individuals room to experiment with approved tools under the institution’s contract terms and data protections.

**MIKE:** Tier one gives people a place to build, not a promise that IT can deploy whatever they build. Single sign-on can tell you who’s logging in, but it doesn’t make an unsupported stack maintainable.

**JORDAN:** Tier two is the move into a shared workflow, where Garcia wants IT involved before rollout, especially when there’s sensitive information or a compliance obligation. Tier three is fully enterprise. The point of getting involved early is to find out whether the prototype needs hardening, a support plan, or a move to a different stack.

**MIKE:** I’d publish the tier two trigger in terms the person building the prototype can recognize. Is it the first shared user, the first sensitive record, or the first time someone relies on the output for an operational decision? Those can happen in a different order from what the sponsor expects.

**JORDAN:** Garcia said UCLA uses small pilots to test actual usage, metering, and security alongside functionality. She didn’t name the tool that turned out to be a poor fit, but said the metering evidence helped UCLA make that call and also gave it something concrete for vendor negotiations.

**MIKE:** I’d make those exit criteria explicit up front. If people use the tool differently from how you modeled it, or the security review finds a blocker, a working feature can still lead to a decision to change tools or stop.

**JORDAN:** Before choosing an implementation, Garcia said UCLA seeks input from students, faculty, staff, and alumni instead of asking a sponsor to speak for them. And for AI in instruction and related uses of data, UCLA consults the Academic Senate before rollout.

**MIKE:** Those conversations serve different purposes. Student feedback can tell you whether the workflow solves the problem students actually have. The Academic Senate discussion can help determine whether the proposed instructional use is appropriate in the first place.

**JORDAN:** Bruin Chat is Garcia’s example of what happens after a campus partner takes on a tool. UCLA expects a named person and a cadence for reviewing feedback and keeping things current. Product managers meet with partners regularly, in some cases weekly and in others monthly.

**MIKE:** I’d ask what that named person can actually do at a Bruin Chat review. If they spot stale context, can they get it corrected, and if usage changes, can they make a funding or support decision?

**JORDAN:** To get a yes, Garcia looks for impact at a meaningful scale, sustainable economics, mission fit, and somebody able to support the service. Limited value, an architecture UCLA can’t support, or no credible way to tell if it works can all lead to a no. For projects that proceed, UCLA tracks adoption, other project metrics, and sentiment.

**MIKE:** There’s a useful distinction there between adoption and evidence of value. A tool can draw users and still have costs the requesting unit can’t sustain. Garcia’s rule is that if neither the unit nor IT can support it, that’s a problem before launch, not after.

**JORDAN:** A student reviewing the Data Hub asked whether UCLA labels data as AI-ready. Garcia said that moved the conversation from whether data can be integrated to whether it’s appropriate for AI use. It’s a campus governance discussion, not an adopted labeling policy.

**MIKE:** I’d ask what decision an AI-ready label would let a staff member make that a UC P-level classification doesn’t already address. P three tells you to handle data with care, but that isn’t the same as permission to use it in a particular AI workflow.

**JORDAN:** Garcia closed with five examples, starting with a UCLA business school using Amazon Bedrock to personalize alumni outreach at scale. She presented it as actual campaign use, not a demo, and reported an increase of more than one hundred thirty-two percent in dollars raised.

**MIKE:** That’s a fundraising result the school reported, not an isolated effect of Bedrock. We didn’t get the starting amount, the comparison period, a comparison group, or what else changed in the campaign.

**JORDAN:** The next example was a professor in UCLA’s School of Theater, Film and Television. The professor and students used Bruin Cloud to iterate on and create parts of a production of Xanadu. Garcia described work on a real show, not a platform demo.

**MIKE:** Real use tells us more than a staged walkthrough, but she didn’t say which parts of Xanadu they made with it or how they judged the results. I’d take it as an example of where the platform was used, not evidence that it improved the production.

**JORDAN:** The third example was Kiro. Garcia reported that UCLA had onboarded more than eleven hundred developers, with playbooks, mandatory check-in standards, built-in security controls, and a training curriculum. A continuing community of practice was part of the rollout.

**MIKE:** Eleven hundred onboarded describes the reach of the rollout, not how many developers use Kiro regularly or what it does to their work. The check-in standards and ongoing training tell me more about how UCLA wants to operate it than the headcount alone.

**JORDAN:** For the fourth example, UCLA’s Office of Advanced Research Computing was using Amazon Trainium, Amazon Inferentia, and Amazon SageMaker across ten funded proposals. Garcia put the value of those proposals at more than one hundred ten million dollars.

**MIKE:** That’s the funded portfolio using the technology, not money the tools brought in or saved. It’s a description of real research use, but she didn’t give a computing performance or cost comparison.

**JORDAN:** The fifth was a student-built experience platform. Students can post projects, offer their skills, and find collaborators. Garcia described a community the students had built, but didn’t give adoption figures or say whether it was a pilot or a broader rollout.

**MIKE:** For that platform, I’d want to know how often a project post turns into a collaboration. Garcia described what students can do there, but didn’t report whether they’re doing it or how often.

**JORDAN:** One other customer-side story explains why Garcia takes that approach. In her previous role at the University of Southern California, she helped build Trojan Check, a low-budget app for bringing campus back during COVID, working alongside the chief health officer. She described it as a real campus project, not a demo, and didn’t give an outcome metric.

**MIKE:** Her lesson from Trojan Check was to work with the person who understands the problem instead of racing to an implementation. That’s also the difference between Strain’s question about who owns a use case and Singh’s walkthrough, which was designed to illustrate a technical mechanism, not report a deployment.

**JORDAN:** On the AWS side, Singh gave us an announcement reference for AWS Context, not its current release status, supported regions, or pricing. The adviser walkthrough showed changed tool calls, but gave no before-and-after figures for tokens, latency, answer accuracy, or permission failures.

**MIKE:** I’d ask AWS to run the same at-risk advisees question with the same model and compare tool calls, tokens, latency, and accuracy. Separately, I’d ask how AWS Context enforces the caller’s permissions during discovery and during the final query, and whether customers can audit those steps separately.

**JORDAN:** On the UCLA side, the three tiers came without an intake form, a boundary checklist, or an explanation of who makes the final call if IT and a sponsor disagree. I’d also ask for the math behind Bruin Cloud’s first six months: the starting and ending researcher counts, the spend baseline, and which costs were excluded.

**MIKE:** And for the Data Hub, I’d ask who signs off on the generated glossary definitions and what an AI-ready label would permit beyond the existing P-level classification. Publishing a definition and authorizing a use of the underlying data are different decisions.

**JORDAN:** My takeaway is to start with a gradeable question like good academic standing and see what a plain SQL query can do before adding a semantic layer. Then test at-risk advisees as two different advisers: the definition should stay the same, and neither should see the other’s students. If the terms need work, I’d try UCLA’s six-week stewardship model and publish the approved definitions alongside the classifications.

**MIKE:** Mine is to write the production decision into the pilot. Pick your tier two trigger before anyone prototypes, agree on what usage, metering, and security evidence would make you scale, switch tools, or stop, and name the owner before approval. Borrow Bruin Chat’s weekly or monthly review cadence, but make sure somebody can act on the feedback, keep the context current, and pay for the service.

**JORDAN:** That's a wrap on today's SlackCast. Head over to PodSlacker dot com slash SlackCasts for the written summary, visual key moments, and an AI chat to dive even deeper into today's topic. Until next time — slack off smarter.

