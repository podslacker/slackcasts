# Beyond code generation: accelerating the entire SDLC on AWS

**Source:** https://www.youtube.com/watch?v=6U9lfMqU3U4  
**Video ID:** `6U9lfMqU3U4`

---

## Overview

In this AWS re:Invent session, Kiro business lead Adnan Bilwani argued that AI can get developers from idea to pull request faster without speeding up architecture decisions, reviews, compliance handoffs, or releases. AWS specialist solutions architect Ryan Bachman demonstrated a Kiro Crew software factory that assigned different approval and rollout rules to individual changes, while Transamerica principal enterprise architect Tony Patino explained how his team tests whether shared skills and policies actually work across codebases. The most consequential idea was to treat autonomy as a decision about a particular change at a particular stage, not as a team-wide maturity score. The demo had not confirmed a completed release by the handoff, so the strongest starting point was Bilwani’s closing advice: shadow-run one workload and use evidence to decide which decision to delegate next.

## Highlights

### Faster coding moves the bottleneck

- **From lines of code to outcomes.** Bilwani framed 2024 as the era of AI assistants, with developers still authoring changes one line at a time. He described 2025 as a shift toward agents taking whole tasks and developers reviewing or steering their work. In his 2026 framing, agents run for hours or in parallel, break goals into tasks, and leave people responsible for designing and maintaining the system. [02:08]
- **The outer loop.** Bilwani said local idea-to-PR work was already fast for many developers, but PR review, architecture decisions, and cross-team compliance and governance handoffs still required people. He said he had heard from teams willing to let agents reach a commit but not release or deploy it because they did not yet trust the process. [03:42]
- **Automation is not autonomy.** Bilwani distinguished a fully automated CI/CD pipeline from an agent making decisions. His scale starts with human-led work and AI assistance, then moves to agent pairing: a person assigns a task through the CLI, IDE, or chat and steers the agent. [05:20]

### Autonomy by SDLC stage, not by team score

- **AI orchestration.** Bilwani defined this as letting an agent choose what to pick up next under priorities or policies, with people approving at defined points. He said that requires triggers, queues, well-defined specs, and an independent verifier. [06:20]
- **Bounded autonomy.** In Bilwani’s model, the next step is allowing an agent to deploy, but only after rollout policies, A/B testing, and rollback mechanisms are in place. [07:28]
- **Outcome-driven work.** At the highest level, Bilwani said agents would use business goals and incoming signals to choose work, then learn from the results and adjust what they prioritize. He presented this as his model, not as a requirement for every team. [07:58]
- **An SDLC matrix.** Bilwani proposed scoring autonomy separately for each phase. In planning, the low end is a person triaging the backlog with AI-generated summaries; in agent pairing, the person picks the ticket; in orchestration, the agent picks it and the person may approve only the spec. [08:29]
- **Signals before tickets.** At L4, Bilwani suggested pulling from Slack or Teams, Jira, support conversations, and meeting notes to identify and rank work before it becomes a backlog item. The adaptive version would use results to reprioritize those signals. [10:03]

### The agent handoff from planning to operations

- **Sense, frame, build.** Bilwani’s proposed sense agent wakes on new signals and extracts intent. A frame or design agent turns approved intent into prototypes and specs, with a possible human review gate. The build agent implements the spec and opens the pull request. [11:37]
- **Independent proof.** Bilwani suggested testing with a different model from the one that built the change, or using more formal checks. What moves forward to deployment is the evidence, not just the pull request. [12:40]
- **AWS Greenlight.** Bilwani cited the recently announced project as an option for more scientific testing. Bachman later referred to it as the Greenlight project in the verification stage. Neither gave a release status. [13:13]
- **Deployment and operations.** The proposed deploy agent would stage a rollout using canaries, A/B tests, and rollback information. An operate agent would watch alarms and could feed them back to the sense agent as new work signals. [13:44]

### Kiro Crew: setting up the factory

- **Kiro Crew.** Bachman described it as a workspace for managing concurrent agent tasks. He said AWS had seen some developers go from managing one to three tasks to 10, 20, 50, or 100, and argued that an IDE or CLI alone was not the right interface at that scale. He did not give a release status. [14:48]
- **Kiro Crew apps.** Bachman showed how teams could put their own interface, rules, and workflow on top of the Crew harness. The software factory was an example of such an app; he did not state a release status for the app capability. [15:52]
- **CareFit demo target.** Bachman used a live but deliberately simple fitness app whose profile supported metric units only. The goal was to add a choice between metric and imperial units and try to get the change out in roughly 20 minutes. [16:54]
- **Repository and workspace.** In a throwaway project called `foo`, Bachman linked an existing GitHub repository, then added a workspace in a separate clone folder so it would not conflict with his existing work. [18:28]
- **GitHub Issues intake.** He added the same repository as the issue source so the project would import its GitHub issues. He used this as the familiar starting point before discussing work sourced from outside the backlog. [19:31]
- **Pull request as the initial endpoint.** The new project was set to stop at a PR. Bachman said teams could start with a Jira-to-PR workflow rather than first replacing their existing release process. [20:02]
- **AWS Continuum.** Bachman named Continuum as an optional security verification service and later mentioned it as a potential integration in the proof stage. He did not show a Continuum result for the CareFit change. [20:34]
- **Prebuilt signal index.** Bachman estimated that building the index would take 20–30 minutes, so he switched to a prepared environment. He described normalizing input from sources such as Jira, Slack, email, and public forums into an index that humans and agents can use to judge whether a signal warrants work. [21:05]

### Per-change rules and evidence in the CareFit demo

- **Risk controls on the unit of work.** On promoting the metric-only signal, the factory considered what parts of the application it might touch, including whether it affected authentication or just data and UI. The demo classified it as low risk and used `notify` instead of requiring approvals at each step. Bachman’s point was that autonomy can vary by change, even inside one project. [22:43]
- **Mandatory outcome field.** The factory would not advance the unit until Bachman entered an outcome. He typed “reduce trouble tickets related to metrics” as an example, then showed the work moving from sense to frame. He did not set a numeric target or show the outcome being measured. [24:16]
- **Higher-risk framing.** For an exercise-planner feature, Bachman showed a different path: the frame agent offered three options with wireframes and drafted acceptance criteria, giving a person a decision to make and a record of why. [34:51]
- **Risk-based rollout.** In a prepared instance of the same CareFit change, the unit was already staged for release. Bachman showed the agent selecting a blue-green deployment for what it classified as a low-risk change, rather than sending every change through the same number of rollout waves. [36:28]
- **Acceptance criteria as the test map.** In the proof view, Bachman said the factory aimed to map a check to every acceptance criterion. The agent could choose how to verify the change within the available tools. [37:30]
- **The release did not finish on screen.** The original run had reached build when Bachman checked it. The prepared run showed a release in progress, but he did not confirm success or show the updated profile UI before moving on. [39:05]
- **A reference app, not an enterprise rollout.** Bachman called the factory an “art of the possible” example and offered to work with customers on it. For enterprise use, he described additional layers for governance, agent policies, an AI gateway, and shared context, naming AWS Context as an example of the latter. [39:36]

### Operating the factory without losing control

- **Review the system, not just the diff.** Bachman said the Kiro site had 10 frontier engineering principles and covered four. He used a 60,000-line PR to ask what line-by-line review can establish at that scale, arguing that teams need evidence about how the resulting system behaves. [25:20]
- **Invest in agent inputs.** He recommended treating steering files, skills, and MCP servers as prerequisites to maintain and evaluate, rather than assuming a more capable coding model will compensate for missing context. [26:53]
- **AgentCore Evaluations.** Bachman suggested using evaluations when building agent workflows and A/B testing a new model against the current one for a specific use case. He advised against upgrading just because a newer model is available. [27:23]
- **Kiro governance.** Bachman advocated deterministic boundaries around agent discretion. Examples included refusing to start a unit without an outcome and using credit budgets, loop limits, or time leases to stop or escalate work. His example of 500 loops was illustrative, not a recommended default. [27:56]
- **Kiro OpenTelemetry.** Bachman said Kiro had just released OpenTelemetry. He described correlating agent activity with correlation or transaction IDs and exporting it to a BI tool or CloudWatch. He suggested looking at errors that escape checks and how often agents escalate to people before granting more autonomy. [28:28]
- **Kiro Crew memory and skill generation.** Bachman said Crew has built-in memory and skill-generation services that use feedback given during work with agents. Separately, he recommended using escaped errors and rollbacks as evidence for deliberate edits to skills, prompts, and tools. [29:32]
- **Separate the maker from the verifier.** Bachman recommended different agents, permissions, and tools for framing, building, and proving a change. In some cases, he would also use a different model family for review. He said the workflow owner remains accountable for the checks and rollback. [30:02]
- **Treat incoming signals as data.** Asked about prompt injection in expanded intake sources, Bachman said to subject those inputs to review and deterministic checks. For legacy repos without adequate tests and automation, he advised building those foundations before raising autonomy. [31:06]

### Transamerica: make enterprise context reusable

- **The context gap beyond L1–L2.** Patino said Transamerica already had momentum with Kiro and Amazon Q, but as it moved past early AI-assisted engineering, agents needed security policies and audit requirements—not just repo structure and product docs. The company provides insurance, investment, and retirement services in the U.S. and Canada. [41:11]
- **Give architects the same authoring tools.** Instead of creating a separate “context engineer” role, Transamerica brought people such as architects into the coding workspace to turn ambiguous guidance into reusable skills, hooks, and powers. The next problem was that good workspace setups remained trapped in individual teams. [42:48]
- **Community of practice and inner source.** Transamerica created an AI-assisted engineering community that identifies recurring needs, generates skills, and shares them through inner source. Other teams contribute expertise before a skill is promoted, with adoption and quality measured. Patino said the target was undocumented day-to-day work, not facts already in the model or Jira data an MCP server could retrieve. [44:22]
- **Workspace inconsistency.** Patino cited a design-system power that worked with React but not Angular, and steering that applied to only some expected activities. Progressive disclosure, sub-agent isolation, and lifecycle hooks helped manage context, he said, but did not show whether the harness had done all the work across different setups. [45:57]

### Transamerica: evaluate skills while they run and as they age

- **Policy as code for early feedback.** Patino said this was about self-evaluation, not enforcing enterprise policy inside each skill. At authoring time, a skill-builder skill checks qualities such as progressive disclosure, whether the description helps Kiro load the skill appropriately, and whether scripts handle deterministic work. At runtime, authors encode what is negotiable and non-negotiable so the harness can see what it has missed. [47:02]
- **Why hooks and model judges were not enough.** Transamerica still uses both, but Patino said feedback from hooks or an LLM judge can arrive minutes or hours later, after the context has moved on. The earlier checks are meant to let the harness finish the skill author’s intended work while it is still doing the task. [48:09]
- **Separate workflows, MCP servers, and skills.** Patino said Transamerica applies separation of concerns and bounded contexts to these artifacts instead of making one construct do everything. He reported generally better agent focus and adherence to skills, powers, and specs, without giving a numerical comparison. [49:13]
- **A/B test suspected drift.** Patino said skills can bloat or become obsolete as models, codebases, prompts, and frameworks change. Transamerica uses AgentCore, model cards, guidance, and previous runs to form a hypothesis, then A/B tests that hypothesis before changing the setup. [50:21]
- **A “harness factory” for real scenarios.** Transamerica adapted a tool it already used for multi-application research, FinOps, and technical-debt analysis. It reproduces a developer setup, toggles governance policies, skills, or MCP servers, runs scenarios on actual codebases, and compares token use, credit use, and the resulting code change. Patino said the aim was to test across AI backends and coding harnesses, inside and outside Kiro. [52:05]
- **Transamerica’s next step.** Patino said the company is exploring a unified experience using Kiro apps so that enterprise standards, decisions, and evidence follow an application through its lifecycle. He cited recently announced AWS Context and AWS Assurance as products to explore, not as integrations Transamerica already had in place. [54:09]

### Where AWS suggested starting

- **One workload in shadow mode.** Bilwani advised choosing one workload, identifying whether the friction is missing context or a human handoff, and building the context first. Run the workflow in shadow mode before letting it ship anything; promote it only if the results support doing so. [55:47]
- **Software-factory workshops.** Bilwani said AWS had “started looking at setting up some workshops” around the kind of factory Bachman demonstrated. He did not give dates, eligibility, or a registration path. [56:50]
- **External agents are an option.** Bilwani said teams need not build every component themselves. He named the DevOps agent and Continuum as possible additions and said teams might integrate third-party agents for security or testing. [56:50]

## Speakers, Guests and Customers

- **Adnan Bilwani, Kiro business lead, AWS.** Presented an autonomy matrix by SDLC phase and recommended starting with one team, one workload, and a shadow run. The matrix was his proposed framework, not a measured productivity result. [00:33]
- **Ryan Bachman, specialist solutions architect for agentic AI and SDLC on the Kiro go-to-market team, AWS.** Demonstrated a Kiro Crew factory using CareFit. He used a prepared signal index and staged release example; the session did not confirm a completed deployment. [14:48]
- **Tony Patino, principal enterprise architect, Transamerica.** Described the company’s existing inner-source skill process, policy-as-code feedback, and evaluation harness. He reported qualitative improvements in agent focus and adherence, with no baseline or timeframe, and separated that work from plans for a unified Kiro apps experience. [40:40]

## Announcements

| Area / Product | Announcement | What it is | Status as stated | Why it matters and what to check |
| --- | --- | --- | --- | --- |
| Verification | AWS Greenlight [13:13] | Project cited for more scientific testing and for collecting evidence before a change is deployed. | “Recently announced”; release status not stated | Ask what evidence it produces and how it maps to acceptance criteria. Pricing, access, and regions were not stated. |
| Agent workspace | Kiro Crew [14:48] | Workspace introduced for managing parallel agent development tasks. Bachman cited developers managing 10, 20, 50, or 100 tasks as the reason for an interface beyond the IDE or CLI. | not stated | Ask about concurrency and isolation limits for your workloads. Pricing, availability, and regions were not stated. |
| Workflow customization | Kiro Crew apps [15:52] | A way to put a custom UI and rules on the Crew harness; the factory app demonstrated risk-based approvals for individual changes. | not stated | Ask who maintains custom apps and which integrations are supported. Pricing, availability, and regions were not stated. |
| Observability | Kiro OpenTelemetry [28:28] | Kiro telemetry with correlation or transaction IDs, which Bachman suggested exporting to a BI tool or CloudWatch. | “Just had Kiro releasing OpenTelemetry”; no further status stated | Ask which events are emitted and whether IDs persist across agent handoffs. Pricing, availability, and regions were not stated. |
| Shared enterprise context | AWS Context [40:09] | Named as a shared context layer at enterprise scale and later cited by Patino among recent AWS announcements. | Cited among “new product announcements”; release status not stated | Ask how it carries access restrictions and tracks the source of shared context. Pricing, access, and regions were not stated. |
| Enterprise assurance | AWS Assurance [55:15] | Patino named it as a recent AWS announcement that Transamerica wants to explore; he did not demonstrate it or describe its mechanics. | Cited among “new product announcements”; release status not stated | Ask which of the checks or evidence workflows discussed it actually covers. Pricing, access, and regions were not stated. |
| Training | Software-factory workshops [56:50] | AWS is considering workshops based on the kind of factory shown in the Kiro Crew demo. | “Started looking at setting up some workshops” | Ask for dates, prerequisites, eligibility, and whether the demo app is included. Pricing and locations were not stated. |

*Status is as stated in the video and has not been checked against published release notes.*

## What Was Missing or Unclear

- **No timed end-to-end result.** The 20-minute CareFit objective was not demonstrated as a clean run: index creation was skipped, the original unit was still in build at the last check shown, and the prepared release did not finish on screen.
- **No measured outer-loop improvement.** The talk did not provide before-and-after PR wait time, release lead time, or compliance turnaround. Bachman’s 20×, 30×, and 50× references were prospective capacity figures, not measured SDLC gains.
- **No evidence that the risk classifier catches mistakes.** The demo showed `notify` for the units change and human choice for the exercise planner, but not what happens when a consequential change is incorrectly classified as low risk.
- **No failure-path demo.** AWS discussed rollback, human escalation, credit budgets, loop limits, and time leases, but did not show the factory stopping a bad change or automatically reverting one.
- **No quantitative Transamerica results.** Patino named token use, credits, adherence, adoption, and code quality as things to inspect, but gave no sample size, baseline, thresholds, or measured change in outcomes.
- **No clear buying or rollout details.** The talk did not establish availability or pricing for Kiro Crew and Crew apps, nor did it explain how Greenlight, Context, and Assurance would fit together in a deployed environment.

## Key Takeaways

- **Measure the wait before buying more coding capacity.** Compare idea-to-PR time with PR-to-release time on one workload. If the latter is dominated by architecture, review, or compliance handoffs, start there.
- **Set autonomy per change and per stage.** Use the CareFit split as a template: a low-risk UI change might qualify for `notify`, while a new feature with a larger blast radius still needs a person to pick the design and approve release.
- **Make evidence a release prerequisite.** Require a measurable outcome, checks tied to each acceptance criterion, and a verifier with separate permissions from the builder. Decide in advance what evidence is sufficient to proceed.
- **Treat skills like maintained software.** Promote working patterns through inner source, then replay scenarios across the repositories, frameworks, and harness configurations that will use them. A React result does not settle the Angular case.
- **Set a stop condition before running in parallel.** Configure credit, loop, or time limits, and use correlation IDs to trace handoffs. Monitor escaped errors and human escalations before increasing concurrency.
- **Shadow-run the decision you want to hand off.** Let the agent recommend a rollout while people retain deployment authority. Compare the recommendation and its evidence with the human decision before letting the factory act on it.

## Questions to Follow Up

- **For AWS:** Which Kiro Crew and Crew apps capabilities can customers use now, and which pieces of the CareFit factory are custom app logic rather than product functionality?
- **For AWS:** Can a customer require human approval for authentication changes regardless of agent risk classification, and can a misclassified unit be audited across sense, build, proof, and release?
- **For AWS:** What evidence do Greenlight and Assurance produce, and can an existing CI/CD gate consume that evidence without adopting the full Crew workflow?
- **For Transamerica:** Which adherence and code-change metrics decide whether a skill is promoted or retired, and can you share a baseline and an A/B result across two different codebases?
- **For your team:** Which single handoff would you shadow first, and what threshold for errors that escape checks, human escalations, or incorrect rollout recommendations would keep it human-led?

## Notable Quotes

- “Your unit of work was lines of code and practically you were the author.” Adnan Bilwani [02:08]
- “So now levels of autonomy isn't necessarily an attribute of the factory. It's not an attribute of the project, but it is an attribute of the unit.” Ryan Bachman [23:46]
- “We then create a hypothesis to test, not implement, but to test.” Tony Patino [51:29]
- “It is how are we discovering which decisions we can safely delegate to agents to do autonomous work and how do we prove it at scale.” Tony Patino [54:43]

---

## Podcast Script

**JORDAN:** Welcome to Episode 33 of SlackCasts by PodSlacker — where AI does the watching so you can do the listening. If you want a richer experience with today's episode, visit PodSlacker dot com slash SlackCasts — you'll find a written summary, key frame moments from the video, and an interactive AI chat to explore the topic as deep as you like. Now let's get into it.

**JORDAN:** At AWS re:Invent, Kiro business lead Adnan Bilwani argued that getting from an idea to a pull request faster doesn't necessarily get software into production faster. AWS specialist solutions architect Ryan Bachman showed a Kiro Crew software factory, and Transamerica principal enterprise architect Tony Patino explained how his team tests the skills and policies that agents rely on.

**MIKE:** I'd start by asking where the work actually waits. If a pull request is ready before lunch but still needs architecture sign-off and a compliance review, more coding capacity might just give those reviewers a longer queue.

**JORDAN:** The demo's most consequential idea was that you grant autonomy to a particular change at a particular stage. In CareFit, a fitness app, Bachman let a units preference advance with notifications, but had the agent present design options to a person for a new exercise planner.

**MIKE:** That's a more useful distinction than telling me a team is at level four. But seeing the two changes take different paths tells me the workflow can branch, not that it knows when it's safe to do so.

**JORDAN:** Bilwani framed twenty twenty-four as the assistant era, when developers still authored changes line by line. In his telling, twenty twenty-five put agents in charge of whole tasks, and twenty twenty-six shifted the unit of work toward outcomes, with agents running for hours or in parallel and people designing and maintaining the system around them.

**MIKE:** That's his framing, not a productivity curve. The more concrete signal was that some teams told him they'd let an agent get to a commit but wouldn't trust it to release or deploy. That leaves the pull request review, architecture decision, and governance handoff in what he called the outer loop.

**JORDAN:** That's why his scale separates automation from autonomy. A fully automated continuous integration and delivery pipeline can still execute rules people wrote, while agent pairing means a person assigns a task through the command line, the editor, or chat and then steers the work. One is about executing a process, the other starts to ask who gets to make a decision.

**MIKE:** And you might want a fully automated pipeline without ever letting the agent decide whether a release goes out. What does Bilwani count as the first meaningful decision the agent takes over?

**JORDAN:** In what he called AI orchestration, the agent chooses what to pick up next, constrained by priorities or policies, and people approve at defined points. He said that requires triggers, queues, clear specs, and an independent verifier. Bounded autonomy adds the authority to deploy, but only with rollout policies, A B testing, and rollback in place.

**MIKE:** Picking a ticket and picking a rollout aren't the same delegation. I'd want the verifier involved before you hand over either, but the evidence that a ticket matches a priority is different from the evidence that a release is safe.

**JORDAN:** Bilwani's matrix lets you score those phases separately. In planning, a person might triage the backlog with AI-generated summaries, pick a ticket and pair with an agent, or let an orchestrator pick the ticket and approve only the spec. He wasn't asking every team to move every phase up together.

**MIKE:** Approving only the spec works for me if I can still see why that ticket beat the others. Once the agent is choosing the work, the reasoning behind the choice is something I'd want to audit, not just the spec it wrote afterward.

**JORDAN:** At level four, Bilwani went upstream of the ticket, with Slack or Teams, Jira, support conversations, and meeting notes feeding a list of signals to rank. In his highest, outcome-driven version, the agent uses business goals to choose work and learns from results to reprioritize those signals. That was his proposed model, not a requirement.

**MIKE:** I'd ask what counts as a result. If support conversations are one input, I'd want to know whether the agent learns from a change in support demand or just from the fact that it completed a ticket.

**JORDAN:** Bilwani mapped those handoffs to agents. A sense agent wakes on new signals and extracts intent, a frame or design agent turns approved intent into prototypes and specs, and a build agent implements the spec and opens the pull request. A human can still review the design before it goes to build.

**MIKE:** That design gate is where I'd check whether the spec actually answers the support signal. A build agent can implement the approved spec correctly and still deliver the wrong thing if the frame agent misunderstood the request.

**JORDAN:** After build, Bilwani proposed proving the change with a different model or with more formal checks. He cited AWS Greenlight, a recently announced project, as an option for more scientific testing, and Bachman put it in that same proof stage. Neither stated its release status, and what Bilwani wanted handed to deployment was the evidence, not just the pull request.

**MIKE:** A different model can give you a second opinion, but it doesn't tell you whether the check is strong enough to block a release. For Greenlight, I'd want to see an actual evidence artifact and which acceptance criterion it supports.

**JORDAN:** In that proposed workflow, a deploy agent uses the evidence and stages the rollout with canaries, A B tests, and rollback information. An operate agent watches alarms and can feed them back into the sense stage as new signals.

**MIKE:** I'd keep the alarm-to-work handoff separate from the alarm-to-action decision. An alarm can justify investigating a change without being enough evidence to authorize a rollback.

**JORDAN:** Bachman's demo moved to Kiro Crew, a workspace for managing concurrent agent tasks. He said AWS had seen some developers go from one to three simultaneous tasks to ten, twenty, fifty, or a hundred. His argument was that an editor or command line alone wasn't the right interface at that scale.

**MIKE:** Those counts explain why he wanted a different interface. They aren't published concurrency limits, and they don't tell me how many tasks can run against the same repository without colliding or sharing more context than they should.

**JORDAN:** Kiro Crew apps let a team put its own interface, rules, and workflow on top of the Crew harness, as Bachman did with the factory. He gave no release status for Crew or Crew apps. The target was a live but deliberately simple fitness app, CareFit, and the goal was to add an imperial or metric preference in roughly twenty minutes.

**MIKE:** Starting with a missing profile preference makes the workflow easy to follow. But before I treat that as a product demo I can reproduce, I want to know which decisions came from Crew itself and which were rules Bachman wrote for this app.

**JORDAN:** He showed the setup in a throwaway project called foo. He linked the existing GitHub repository, made a workspace in a separate clone folder to avoid interfering with his work, and added that same repository as the GitHub Issues source. He set the project to stop at a pull request and suggested that teams could start with Jira to pull request without replacing their release process.

**MIKE:** That's the part I'd try before touching deployment authority. The GitHub Issues example has a clear starting point and a clear endpoint, and you can see whether it reduces handoff time without giving the factory any release authority.

**JORDAN:** He also named AWS Continuum as an optional security verification service, but didn't show a Continuum result for CareFit. And he skipped building the signal index live, estimating that it would take twenty to thirty minutes. Instead, he switched to a prepared index and described how it could normalize inputs from Jira, Slack, email, and public forums for people and agents to inspect.

**MIKE:** So the index alone could take as long as the intended CareFit run. Prebuilding it makes sense for the demo, but I'd separate index preparation from per-change lead time before using that twenty-minute target to plan anything.

**JORDAN:** Once he promoted the metric-only signal, the factory looked at what the change might touch, including authentication versus data and user interface. It classified the units change as low risk and set it to notify rather than require approval at each step. The project didn't have to use that same setting for every change.

**MIKE:** Notify is a meaningful decision because nobody has to respond before the work advances. I'd want a rule that can require approval when authentication is involved, even if the agent labels the unit low risk.

**JORDAN:** The factory did enforce one prerequisite: Bachman couldn't advance the unit without filling in an outcome. He typed “reduce trouble tickets related to metrics,” and the unit moved from sense to frame. He didn't specify a target or show a measurement.

**MIKE:** That's a check for a populated field, not a check for a measurable outcome. For those metrics tickets, I'd want a baseline and a window for measuring them before I treated a drop as evidence that the change worked.

**JORDAN:** The exercise planner took a different path in the frame stage. Bachman showed three options with wireframes and drafted acceptance criteria, so a person could pick a design and record why. He used a thirty-day or sixty-day plan as the sort of feature CareFit didn't already have.

**MIKE:** That's a better use of review time than asking someone to click approve on a plan that's already been implemented. But I'd still want to see whether rejecting all three options sends the unit back to framing or stalls it.

**JORDAN:** Back on the units change, the original run had reached build. Bachman switched to a prepared instance of the same change that was already staged, and there the agent selected a blue-green deployment for what it classified as low risk. In the proof view, the agent could choose checks from its available tools, and the factory aimed to map a check to each acceptance criterion.

**MIKE:** The mapping is useful, but a check next to every criterion doesn't tell me whether the checks would catch the failure I care about. I'd want to distinguish testing that the selector appears from testing that choosing imperial units actually changes the displayed measurements correctly.

**JORDAN:** At the handoff, the prepared release was still in progress, and Bachman didn't show the updated profile or confirm deployment success. He called the factory an “art of the possible” example and offered to work with customers on it. For enterprise use, he described additional governance, agent policies, an AI gateway, and shared context, naming AWS Context without stating its release status.

**MIKE:** So this was a reference app on a live demo target, not an enterprise rollout or a completed twenty-minute run. For AWS Context in particular, I'd want to see how permissions and provenance follow shared information before I'd make it a dependency for the agents.

**JORDAN:** Bachman used the build time to cover four of the ten frontier engineering principles on the Kiro site. He used a sixty-thousand-line pull request to argue for evidence about how the resulting system behaves, and said teams should maintain and evaluate steering files, skills, and MCP servers as prerequisites for agent work.

**MIKE:** A sixty-thousand-line diff is also a reason to ask why the change is that large. Behavioral evidence matters, but I'd want it alongside smaller reviewable changes where that's feasible, not as permission to stop looking at code.

**JORDAN:** For the prerequisites, Bachman recommended AgentCore Evaluations to compare a new model with the current one on a specific use case, rather than upgrading by default. He also argued for deterministic boundaries in Kiro governance, from required outcome fields to credit budgets, loop limits, and time leases. Five hundred loops was an illustration of when an agent might escalate, not a default he recommended.

**MIKE:** Those limits catch different problems. A credit budget caps spending, a loop limit bounds repeated attempts, and a time lease can stop a unit from sitting in one stage while the signal it was based on goes stale. I'd decide who gets the escalation before running fifty agents.

**JORDAN:** Bachman said Kiro had just released OpenTelemetry and gave no further release detail. He described correlation or transaction IDs and suggested exporting the data to a business intelligence tool or CloudWatch. The measures he pointed to were errors that escape checks and how often an agent escalates to a person.

**MIKE:** I'd ask what events Kiro emits and whether the same ID survives the handoff from frame to build to proof. And I wouldn't read fewer escalations as a win unless escaped errors are stable too. It might just mean the agents are asking for help less often.

**JORDAN:** Bachman said Kiro Crew has built-in memory and skill-generation services that use the feedback people give while working with agents. Separately, he recommended treating escaped errors and rollbacks as evidence for deliberate changes to skills, prompts, and tools. The feedback loop and the maintenance decision weren't the same thing.

**MIKE:** I'd keep edits prompted by a rollback reviewable and run them against previous scenarios. Feedback that fixes one CareFit run shouldn't silently become a rule every workspace inherits.

**JORDAN:** He also wanted separate agents, permissions, and tools for framing, building, and proving a change, sometimes using a different model family to verify it. He put accountability for checks and rollback on the workflow owner. For prompt injection in expanded intake, he said to treat incoming signals as data subject to review and deterministic checks, and for legacy repositories, he said to build up testing and automation before raising autonomy.

**MIKE:** Separate permissions matter more to me than giving the verifier a different name. If the builder can change the checks that authorize release, a separate proof agent doesn't buy much independence. And a legacy repository with weak tests isn't ready just because you added another model.

**JORDAN:** Transamerica had a different starting point. Patino said the insurer and investment and retirement services provider, which operates in the United States and Canada, already had momentum with Kiro and Amazon Q. As it moved beyond early AI assistance, repository structure and product docs weren't enough. Agents needed security policies and audit requirements too.

**MIKE:** That's the enterprise version of the missing-context problem. The model can find its way around a repository without knowing what evidence an auditor will expect or which security rules shaped the design.

**JORDAN:** Rather than create a separate context engineer role, Transamerica brought architects into the coding workspace to turn ambiguous guidance into reusable skills, hooks, and powers. When useful setups stayed trapped within teams, it formed a community of practice. Teams identify recurring needs, generate skills, contribute expertise through inner source, and measure quality and adoption as skills are promoted.

**MIKE:** I'd use that process for the undocumented steps people actually take to get work done, which is what Patino was after. There's less reason to bake Jira data into a skill if an MCP server can retrieve it when needed.

**JORDAN:** Reuse exposed inconsistencies. One design-system power worked with React but not Angular, and steering in another workspace applied to only some of the activities that were supposed to trigger it. Patino said progressive disclosure, sub-agent isolation, and lifecycle hooks helped manage context but didn't show that the harness had completed the expected work.

**MIKE:** That React result is evidence about one setup, not a release criterion for the Angular workspace. I'd want to know whether the power failed to load, loaded at the wrong moment, or loaded and still wasn't followed.

**JORDAN:** To get earlier feedback, Transamerica uses policy as code for self-evaluation, not to enforce enterprise governance inside each skill. At authoring time, a skill-builder skill checks progressive disclosure, whether the description helps Kiro load it appropriately, and whether scripts handle deterministic work. At runtime, authors encode what's negotiable and non-negotiable so the harness can see what's missing.

**MIKE:** I like that distinction because the runtime check is there to help finish the task, not to replace an enterprise policy gate. The useful result is that the harness can see which requirement it hasn't met while it still has the context to do something about it.

**JORDAN:** Patino said Transamerica still uses hooks and large language model judges, but feedback from those can arrive minutes or even hours after the context has moved on. The team also separates workflows, MCP servers, and skills into bounded contexts rather than making one artifact do everything. He reported better focus and adherence to skills, powers, and specs, without a numerical comparison.

**MIKE:** That suggests two useful checks at different times: feedback during the task to help the harness finish it, and a later evaluation to judge the result. I wouldn't infer from the reported adherence improvement that either one has been measured against a baseline we can see.

**JORDAN:** Patino said skills also bloat, drift, or become obsolete as models, repositories, prompts, and frameworks change. His team uses AgentCore, model cards, guidance, and previous runs to form a hypothesis, then A B tests it before changing the setup. He stressed that the hypothesis was something to test, not something to implement on sight.

**MIKE:** I'd include a run with the skill turned off. If a skill once helped but now repeats instructions the model handles on its own, the right maintenance decision might be to retire it instead of rewriting it.

**JORDAN:** To run those comparisons, Transamerica adapted an existing tool used for multi-application research, FinOps, and technical-debt analysis. Its harness factory reproduces a developer setup, toggles governance policies, skills, or MCP servers, and runs scenarios on actual codebases. The team compares token use, credits, and the resulting changes, with the aim of testing across AI backends and coding harnesses inside and outside Kiro.

**MIKE:** Comparing the code change is the part I'd keep even if cost were the immediate concern. A setup that uses fewer tokens or credits isn't an improvement if the code no longer satisfies the task. I'd ask which result wins when the cost and adherence metrics disagree.

**JORDAN:** The next step Patino described is still exploratory: a unified experience using Kiro apps so standards, decisions, and evidence follow an application through its lifecycle. He named AWS Context and AWS Assurance as recent announcements Transamerica wants to explore, not integrations it already has. He didn't describe how Assurance works or give a release status for either product.

**MIKE:** So I'd separate the harness Transamerica uses today from the assurance workflow it wants to build. For AWS Assurance I'd ask which checks it covers and what evidence it returns, rather than assume the name means it can enforce the runtime rules Patino described.

**JORDAN:** Bilwani's closing advice was to pick one workload with one team and find where the friction is, whether that's missing context or a human handoff. Build the context first, then run the workflow in shadow mode, with people still in charge of shipping. Promote it only if the results support that decision.

**MIKE:** I'd shadow the rollout choice rather than the entire factory. Let the agent recommend blue-green or a staged rollout and explain why, then compare that recommendation with what the release owner actually does.

**JORDAN:** Bilwani said AWS had “started looking at setting up some workshops” around the software factory, with no dates, eligibility, or registration path given. He also said teams needn't build every piece themselves, naming the DevOps agent and Continuum as possible additions, alongside third-party security or testing agents.

**MIKE:** I'd ask whether a workshop includes the actual CareFit app and what prerequisites it assumes. For an outside testing agent, my first question is whether it can return evidence to the release gate you already have, rather than requiring you to move the whole workflow.

**JORDAN:** On the evidence from the people in the session, Bilwani offered a proposed decision framework, not a measured productivity study. Bachman showed a reference demo with a staged release, not a production rollout. Patino described an existing inner-source skill process and evaluation practice at Transamerica, with qualitative improvements, but didn't establish a production rollout for the unified Kiro apps experience.

**MIKE:** I'd give the Transamerica story more weight for deciding what to try now. The React and Angular mismatch is a concrete reason to replay a skill across repositories, even though Patino gave no baseline or timeframe for the better adherence he reported.

**JORDAN:** The CareFit demo showed no failure path. We saw notify for the preference and human choice for the planner, but not a consequential change misclassified as low risk, a budget stopping a run, an escalation, or an automatic revert.

**MIKE:** That's the demo I'd ask AWS for next. Can a customer force human approval on authentication changes regardless of the classifier, and can an auditor trace a misclassified unit across sense, build, proof, and release?

**JORDAN:** There were no before-and-after figures for pull request wait, release lead time, or compliance turnaround. Bachman's twentyfold, thirtyfold, and fiftyfold figures were prospective coding capacity, not measured lifecycle gains. Transamerica gave no sample size or thresholds, and AWS didn't give prices or regions for the products discussed, or explain how Greenlight, Context, and Assurance fit together in a deployed environment.

**MIKE:** My buying questions start with which Kiro Crew and Crew apps capabilities customers can use now, what's custom CareFit logic, and who maintains it. Then I'd ask whether Greenlight and Assurance can produce evidence an existing continuous delivery gate can consume without adopting the full Crew workflow.

**JORDAN:** My takeaway is to measure idea-to-pull-request time against pull-request-to-release time for one workload. Pick the handoff that's creating the wait, define a measurable outcome, and tie each acceptance criterion to evidence a verifier with separate permissions can produce. I'd also ask Transamerica for the adherence and code-change metrics it uses to promote or retire a skill, plus a baseline and an A B result across two codebases.

**MIKE:** My takeaway is to set the stop conditions before you add concurrency. For a shadow rollout, I'd set a credit or time limit, trace the handoffs with correlation IDs, and decide in advance how many escaped errors, escalations, or incorrect rollout recommendations would keep the decision human-led. If the evidence doesn't clear that bar, leave the authority where it is.

**JORDAN:** That's a wrap on today's SlackCast. Head over to PodSlacker dot com slash SlackCasts for the written summary, visual key moments, and an AI chat to dive even deeper into today's topic. Until next time — slack off smarter.

