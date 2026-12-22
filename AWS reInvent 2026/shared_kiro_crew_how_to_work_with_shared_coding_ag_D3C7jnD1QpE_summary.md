# Shared Kiro Crew: how to work with shared coding agents on your team

**Source:** https://www.youtube.com/watch?v=D3C7jnD1QpE  
**Video ID:** `D3C7jnD1QpE`

---

## Overview

AWS product manager Kyle and Kiro principal designer Molly Adair explain how Kiro Crew went from a personal coding workspace to an always-on environment that engineering, product, and design can use together. Kyle shows how the team handles identity, issue triage, reviews, and releases; Adair shows how designers use working prototypes and shared sessions to replace some handoffs. The most consequential detail is the access model: people sign in as themselves, but everyone admitted to a Crew can access everything in it, while the Crew can act under its own identity. That makes an on-call rotation a good first use case, but it also makes the gateway—not the individual session—the boundary to design around.

## Highlights

### From the Kiro IDE to an agent workspace

- **Kiro IDE.** Kyle dated Kiro’s launch to August 2025. The IDE started with spec-driven development, hooks, steering files, and inline completion, then added agent sessions alongside the editor. [01:02]
- **Kiro CLI.** Kyle said the terminal client launched in November of the prior year. It lets developers start sessions quickly, run them in CI, and script around the agent loop. [02:05]
- **Kiro Web.** Kyle said the web client launched earlier in the year with cloud sandboxes large enough to run Docker and do development work. [02:05]
- **Kiro Crew.** The open-source workspace puts sessions on the left, chat in the middle, and work such as pull requests on the right. It grew out of an Amazon project that used Agent Client Protocol (ACP) to build on the Kiro CLI. Kyle said it reached 40,000 Amazon developers within two months and was at about 90,000 internal daily users by the time of the talk. [02:38]

### Remote gateways, clients, and memory

- **Memory and skills.** Crew remembers instructions across turns and can generate or update skills as workflows change. It can also write a script instead of repeatedly invoking an agent. Kyle said the payoff can take several turns to show up, which makes onboarding harder. [04:15]
- **Remote deployment.** Kyle described connecting to a remote Crew over AWS Systems Manager or SSH and installing it with a `curl` command on EC2 or EKS. The point is to keep jobs running when a laptop shuts down and move builds and tests off the laptop. [04:45]
- **Clients and harnesses.** Crew separates sessions, memory, and skills from the underlying agent harness. Kyle listed desktop clients for Mac, Windows, and Linux, browser access to remote Crew, and integrations with Slack, Discord, WeChat, and WhatsApp; he later also mentioned Teams. [05:16]
- **Gateway boundary.** Memories stay inside each gateway. The team runs separate gateways for personal and project work, with people carrying context between them rather than Crew sharing it automatically. [05:49]

### Crew Bots for recurring work

- **Crew Bots.** Kyle said Bots launched a few weeks before the talk. A bot owns a long-running goal, works on a schedule, and has its own workspace, memory, notepad, workers, and dashboard. His developer bot tracked an RFC to expand OpenTelemetry trace coverage after a customer call. [07:22]
- **Issue Radar bot.** Kyle uses a separate bot to watch what he said were thousands of incoming issues a week. Its dashboard updates a couple of times a day, and it prepares reports for customer and leadership reviews using its own task-specific memory. [08:24]

### Conductor mode for bounded parallel work

- **Conductor mode.** Kyle said it had launched recently and that his team was running 20 to 70 sessions in parallel. Instead of supervising each one, a developer gives a top-level agent a goal; the conductor owns the plan, checks results, and asks for input. Unlike a recurring bot, this is work the developer might close out at the end of the day. [09:29]
- **Discord–Slack gap demo.** Kyle saved a comparison as a Crew artifact, then selected Conductor mode and asked it to use that artifact. The conductor wrote to a ledger and started a separate planning session—not a subagent—with instructions, tools, and a time budget. Kyle said the work would fan out into five parallel sessions and that the conductor would manage their PRs through merge; the top-level agent and workers could run different models. [10:00]

### Crew Apps and internal distribution

- **Crew Apps.** Apps run inside the workspace and can include skills, MCP tools, and a UI. A UI that only calls APIs need not consume model tokens. Teams can publish apps through a private GitHub or GitLab registry and distribute them to people who already have repository access. [12:34]
- **Issue Radar app.** Distinct from Kyle’s personal bot, this built-in, installable app works with GitHub, GitLab, and Azure DevOps. The demo rendered the full GitHub issue alongside an AI summary; its **Investigate** action handed a custom prompt to an agent to decide whether the report described a bug and whether to proceed. [13:05]

### Shared Crew access, identity, and audit

- **Why share a gateway.** On-call handoffs exposed the problem: triage history and agent memory stayed with the outgoing person’s Crew. Kyle said customers were already sharing deployments on EC2 or EKS; an unnamed mapping company used one for work from bug intake through feature development. Plain SSH made different users look the same. [14:41]
- **Systems Manager and Tailscale attribution.** Kyle said support for identifying users over these connections launched a couple of weeks earlier. His example was a friend joining a Tailnet and appearing as a distinct user on a Crew hosted on a Mac Mini. [15:46]
- **Shared Crew.** Announced Monday night and described as launched, it gives a team one set of sessions, memories, and skills on compute it chooses. Everyone signs in as themselves, but everyone with access can see everything in that Crew. Kyle said finer managed controls would come over time. Chats show who made requests or approved actions, and Crew logs can be exported. [17:23]
- **Kiro login and tunnels.** Kiro login can create the connection tunnel automatically; teams can still use Systems Manager or Tailscale. Kyle named U.S. and European tunnel options and said teams can pin the open-source version and choose where to run it. [18:58]
- **AWS IAM for Agents.** Kyle said it launched that week with AgentCore Runtime and EKS. His EKS example assigned an identity to a pod at runtime rather than storing a long-lived credential on it. He said teams can write IAM policies for the identity, see activity in CloudTrail, and use the identity with integrations such as GitHub, GitLab, and Jira. [19:30]
- **Crew-level identity and budget.** Kyle described two identity paths: a Crew API key or AWS IAM. With its own identity, a Crew can have a monthly credit budget and access to specified resources, then use that identity for scheduled work while retaining attribution for actions a person requested. He gave no numeric budget. [17:56]

### Coding from Slack

- **Custom Slack apps.** A team can create a separate Slack app for each Crew. Kyle said a managed version would come eventually; he gave no date. [21:35]
- **Slack Code channels.** In the demo, asking the bot to add dark mode to a small to-do app started a dedicated code channel. It ran in Conductor mode by default, showed workers in a Slack canvas, and let Kyle ask for status without interrupting the main work. [22:07]
- **PR evidence in Slack.** Crew posted light- and dark-mode UI artifacts back into the thread and opened the PR under its agent identity, not the identity of the person who asked. The person still needed access to the Shared Crew. Kyle noted that this was a small codebase and said the demo was filmed in real time. [23:09]

### The team’s on-call, review, and release workflow

- **Crew Captain.** Kyle estimated the team handles about 2,000 PRs a week and said stability had become a concern. Its Shared Crew runs scheduled jobs such as assignment balancing and nightly checks. The current on-call uses the shared workspace; engineers still do individual development in their own Crews. [24:10]
- **LTS version.** Kyle said the team had announced an off-by-default, governed LTS version while keeping the community version available for experimentation. He did not give a release date or support terms. [24:43]
- **Auto Builder app and T1–T4 triage.** T1 is a bug an agent can handle; T2 is a feature request it can probably handle; T3 needs an engineer’s decision; T4 needs a team decision. Crew triages continuously, assigns work above T2, and picks up tickets classified as safe. Urgent issues go to a person regardless of tier. [25:44]
- **Merge gates.** Kyle said humans still ultimately merge most PRs. A T1 can auto-merge if all tests pass and none of the reviewers have feedback. The team uses checks including UX and quality review, looks for misses on Mondays, and reviews the roadmap and T4s on Thursdays. [28:18]
- **Release bot.** Crew gets a nightly build and a weekly Insider build; the Insider build becomes stable the following week. The bot watches the pipeline, prepares the release and notes, and asks the on-call to verify before publication. [26:47]
- **Crew Captain app.** The app shows the on-call who has been assigned work and where intervention is needed, without requiring a login to the remote host for routine checks. The team also sends a build digest and moved replies in an internal Slack channel with 30,000 developers back to humans, with the agent pointing out where to respond. [27:17]
- **Issue-first work for a PM.** Kyle estimated he had about 500 merged Crew PRs but now often files issues instead. He reported a two-day mean time to merge to main in his newer workflow, without a prior baseline, and cited a customer whose Monday issue was fixed in Wednesday’s nightly. [30:51]

### Designers working in code without skipping design

- **Small fixes go straight to PRs.** Adair estimated that designers and researchers merged roughly 130–150 PRs over the preceding couple of months, including work by designers who had not known what PR stood for when they joined. She pointed to confusing copy and clear UI defects as good candidates, with CI, tests, and Crew Captain as checks. [32:25]
- **Research keeps the human interviews.** Adair described the earlier process as direct user research followed by days of manual synthesis. She said agents can synthesize transcripts in a few hours; using synthetic personas to walk the UI and surface possible friction is still an experiment. [34:32]
- **Prototypes use real branches.** Adair said building directly from the code lets the team discuss working behavior and edge cases before implementation, instead of waiting for engineers to interpret static Figma mockups. Prototype code can be discarded when its job was to settle a design question rather than ship. [38:39]
- **Issue handoffs and UX checks.** Designers are experimenting with richer issues that carry prototypes and mockups to an agent or an engineer. Adair said an automated UX check caught a contrast issue she had missed. She put the old cycle at about two weeks for a small-to-moderate feature, sometimes months for larger work, versus a few days or, in some cases, hours with the new process. [39:42]

### A shared session as the handoff

- **How they made the talk.** Kyle started with a brief in his personal Crew. The pair moved that context, their call transcript, and its action items into one Shared Crew session, then edited asynchronously. Adair could ask what Kyle had changed and work from the latest deck. She said the process saved many hours on the talk; savings on large software features were an expectation, not a measured result. [43:25]
- **Start with one always-on job.** Kyle suggested starting with an agent watching a Slack or Teams channel for feedback or doing review work, then seeing how long it can run unattended before expanding its remit. He said the workflow shown took six months and was still evolving, and cited a customer with 2,200 repositories as an example of where access limits become a practical bottleneck. [47:39]

## Speakers, Guests and Customers

- **Kyle, product manager, AWS.** Presented Crew’s architecture, launch, and the team’s live operations. He distinguished the five-session Conductor example and Slack dark-mode demo from the team’s day-to-day triage and release work. His surname was not stated. [00:00]
- **Molly Adair, principal designer, Kiro and Crew.** Described designers and researchers merging roughly 130–150 PRs in a couple of months and reported shorter design cycles. She presented synthetic personas as an experiment and the shared talk preparation as a completed example, not a large-feature result. [00:00]
- **Unnamed mapping company, Shared Crew customer.** Kyle said the company uses an always-on shared deployment for work from bug intake to feature development. No volume, timeframe, or measured outcome was given. [15:46]

## Announcements

| Area / Product | Announcement | What it is | Status as stated | Why it matters and what to check |
| --- | --- | --- | --- | --- |
| Kiro IDE | Kiro launch [01:02] | IDE client with spec-driven development, hooks, and steering files. | Launched August 2025 | Useful for developers who want to stay in the editor. Pricing and regions were not mentioned. |
| Kiro CLI | Terminal client [02:05] | Scriptable agent sessions for terminal and CI use. | Launched in November of the prior year | Check CI authentication and budget controls. Pricing and regions were not mentioned. |
| Kiro Web | Cloud sessions [02:05] | Browser-driven sessions in a sandbox that can run Docker. | Launched earlier in the year | Check sandbox limits against your builds. Pricing and regions were not mentioned. |
| Kiro Crew | Open-source workspace [02:38] | Agent-first workspace for parallel sessions, artifacts, and PRs. | Open-sourced earlier in the year | Check what your team must host and maintain. Hosting costs and supported regions were not stated. |
| Crew Bots | Scheduled bots [07:22] | Persistent agents with a goal, separate memory, workers, and dashboards. | Launched a few weeks earlier | Check scheduling and budget limits before running them continuously; neither was quantified. |
| Conductor mode | Parallel session orchestration [09:29] | A coordinating session delegates work, tracks it in a ledger, and checks results. The demo described five parallel sessions. | Launched “pretty recently” | Check how worker models are selected and billed. No pricing or concurrency cap was stated. |
| Kiro Crew | Systems Manager and Tailscale user identification [15:46] | Distinguishes users connecting to the same gateway. | Launched a couple of weeks earlier | Useful when moving away from indistinguishable SSH users. Eligibility and pricing were not stated. |
| Shared Crew | Shared gateway and Kiro login [17:23] | One shared set of sessions, memories, and skills, with individual login and attribution. Kiro login can create a tunnel. | Announced Monday night; “has launched” | Confirm gateway admission rules and tunnel data handling. U.S. and European tunnels were named; pricing was not. |
| Shared Crew | More managed capabilities [16:18] | Future controls beyond the current model where everyone admitted has access to everything. | “Over time” | Do not assume finer-grained roles today. Scope, timing, and pricing were not stated. |
| AWS IAM for Agents | Runtime agent identity [19:30] | Agent identities were described for AgentCore Runtime and EKS, with policies and CloudTrail visibility. | “Launched this week” | Check which actions can be traced to both the agent and the requesting person. Pricing and regions were not stated. |
| Slack integration | Shared Crew with Slack Code [21:35] | A custom app per Crew can use dedicated code channels, Conductor mode, and artifacts in Slack. | Demonstrated; separate release status not stated | Confirm which Slack workspaces can use Code channels. Eligibility, pricing, and regions were not stated. |
| Slack integration | Managed Slack app [21:35] | A managed alternative to creating a custom Slack app per Crew. | “Eventually” | If app administration is a blocker, ask what the managed app will handle. No date or pricing was given. |
| Kiro Crew | LTS version [24:43] | An off-by-default, governed version alongside the community version. | Announced; availability not stated | Ask what is supported, for how long, and at what cost. No date or pricing was given. |

*Status is as stated in the video and has not been checked against published release notes.*

## What Was Missing or Unclear

- The all-access gateway model was explicit, but the talk did not explain memory retention, deletion, or export, or what happens to past sessions when someone leaves the team.
- Kyle mentioned a monthly credit budget for each Crew, but gave no credit prices, typical consumption, or way to estimate the cost of 20–70 parallel sessions.
- The dark-mode demo used a small app. It showed the Slack workflow, not how it performs across multiple repositories or under stricter approval rules.
- The reported 2,000 PRs per week and two-day mean to merge came without a breakdown of auto-merges, rollbacks, escaped defects, or a prior merge-time baseline.
- Adair’s comparison of roughly two weeks with days or hours did not include a sample size or matched examples of similar complexity.

## Key Takeaways

- **Start with an on-call gateway, not a company-wide one.** Put shared triage history where the next on-call can find it, and keep personal or sensitive work in separate gateways under the current all-access model.
- **Separate who asks from what acts.** Give the Crew a narrowly scoped identity and check that an exported log can reconstruct a request, approval, and resulting PR before granting write access.
- **Automate intake before merges.** Try the T1–T4 rubric with tagging and draft PRs first; consider auto-merge only for T1s that pass tests and receive no reviewer feedback, with a regular review of misses.
- **Match the agent to the job.** Use a scheduled Bot for recurring work like issue trends or release preparation; use a Conductor session for a bounded change with parallel tasks and a clear end.
- **Let designers prototype on branches without promising to ship that code.** Use the prototype to settle edge cases early, then carry the agreed behavior into issues and automated checks, including contrast checks.
- **Measure the pilot before expanding it.** Use the team’s six-month rollout as a reason to start with one channel or queue. Track handoff time, review load, defects, and credits per completed item—not just PR volume.

## Questions to Follow Up

- Can a gateway admin restrict access to individual sessions, memories, apps, or tools today, and what happens to that content when a member is removed?
- Can Crew logs, CloudTrail, and the Slack or GitHub action record be joined to show who requested, approved, and executed an action?
- What happens when a Crew hits its monthly credit budget during a five-session Conductor run or a scheduled release?
- Of the team’s roughly 2,000 weekly PRs, how many are auto-merged T1s, and how often are those reverted or found defective after release?
- What support window, update cadence, and migration path come with the announced LTS version?

## Notable Quotes

- “And so instead of me having to babysit every one of these sessions, I now work at kind of the conductor level where I'm talking through it.” Kyle [12:03]
- “It may be code that we're willing to throw away because we know it's for alignment rather than for merging.” Molly Adair [39:42]

---

## Podcast Script

**JORDAN:** Welcome to Episode 28 of SlackCasts by PodSlacker — where AI does the watching so you can do the listening. If you want a richer experience with today's episode, visit PodSlacker dot com slash SlackCasts — you'll find a written summary, key frame moments from the video, and an interactive AI chat to explore the topic as deep as you like. Now let's get into it.

**JORDAN:** Kyle, an AWS product manager, and Molly Adair, principal designer on Kiro and Crew, made the case for moving agent work out of personal workspaces and into an always-on team environment. Kyle showed how the Kiro Crew team handles triage and releases, and Adair showed what changes when designers can work from real branches instead of handing off static mockups.

**MIKE:** The on-call rotation is the strongest argument for that shift. If triage history lives in the outgoing engineer's Crew, the incoming engineer is picking up the queue without the context that explains it.

**JORDAN:** The consequential detail is what you get when you fix that handoff. In Shared Crew, people sign in as themselves and the Crew can act under its own identity, but everyone admitted to that gateway can access everything in it.

**MIKE:** So there are two separate questions: who can see the work, and what identity can take action. I'd design around the gateway, not assume that individual sign-in gives me private sessions.

**JORDAN:** To see how they got there, start with the Kiro IDE, which Kyle dated to August twenty twenty-five. It started with spec-driven development, hooks, steering files, and inline completion, then added agent sessions alongside the editor.

**MIKE:** The editor was still the center of gravity there. Kyle said it remains one of their most popular clients, so I wouldn't take this talk as evidence that everyone wants to manage work through an agent dashboard.

**JORDAN:** Next was the Kiro command-line interface, which Kyle said launched in November of the prior year. It lets developers start sessions quickly, run them in continuous integration, and write scripts around the agent loop.

**MIKE:** Continuous integration is where I'd ask whose credentials the session gets and what budget it runs against. Kyle explained why you'd script the command-line client into a job, but didn't give pricing or regional availability.

**JORDAN:** Kiro Web launched earlier in the year, Kyle said, with browser-driven sessions in cloud sandboxes big enough to run Docker. He pitched it as somewhere you could do development work, not just prompt an agent and read the answer.

**MIKE:** Running Docker is a useful threshold, not a test of whether my build fits. I'd bring a representative build and check the sandbox limits before moving a workflow there. He didn't give pricing or regions for Kiro Web either.

**JORDAN:** Kiro Crew was open-sourced earlier in the year. It puts sessions on the left, chat in the middle, and work such as pull requests on the right. The Amazon project behind it used Agent Client Protocol to build on the Kiro command-line client, and Kyle said it reached forty thousand Amazon developers in two months and roughly ninety thousand internal daily users by the talk.

**MIKE:** Those are Kyle's internal adoption figures, not a productivity benchmark. And open source tells me I can inspect the code, not what I'll spend hosting it or what my team will have to maintain.

**JORDAN:** Crew's memory carries instructions across turns, and Kyle said it can generate skills and update them when a workflow changes. It can also write a script instead of invoking an agent every time. He acknowledged the onboarding problem: the benefit may not be apparent until something like the fifth turn.

**MIKE:** I'd look at what it writes into a skill before using that skill for recurring work. And if a script can do the repeatable part, I'd rather evaluate that script than pay for an agent to make the same decision every run.

**JORDAN:** Kyle described installing a remote Crew with a curl command on Amazon Elastic Compute Cloud or Amazon Elastic Kubernetes Service, then connecting over AWS Systems Manager or secure shell. It keeps jobs running when a laptop closes and moves builds and tests off the local machine.

**MIKE:** For Kyle, the bigger problem wasn't just losing a session when he shut down. He said builds and tests were already maxing out his laptop, so remote compute solved a capacity problem as well as an uptime problem.

**JORDAN:** Crew separates sessions, memory, and skills from the underlying agent harness. Kyle listed desktop clients for Mac, Windows, and Linux, browser access to remote Crew, and integrations with Slack, Discord, WeChat, and WhatsApp; he later mentioned Teams. Memory stays inside each gateway, and on his team people carry context between personal and project gateways themselves.

**MIKE:** That's a useful separation: opening a gateway through Slack rather than the desktop doesn't make it a different workspace. If a personal Crew contains sensitive notes, I'd decide what to carry over before putting any of that context into a project gateway.

**JORDAN:** Crew Bots launched a few weeks before the talk, according to Kyle. A bot owns a long-running goal, works on a schedule, and has its own workspace, memory, notepad, workers, and dashboard. Kyle's developer bot was tracking a request for comments to expand OpenTelemetry trace coverage after a customer call.

**MIKE:** The trace coverage example explains why you'd want the bot to persist: it can track the work and show where Kyle needs to step in. Before leaving one on, I'd ask what schedules are supported and how its budget is enforced. Neither limit was quantified.

**JORDAN:** Kyle's separate Issue Radar bot watches what he called thousands of incoming issues a week. It updates a dashboard a couple of times a day and uses memory specific to that job to prepare reports for customer and leadership reviews.

**MIKE:** That's the recurring job I'd pilot first: it produces something I can check without giving it merge authority. I'd compare the Issue Radar report with the raw queue and see whether it misses severe issues that don't show up as a volume trend.

**JORDAN:** Conductor mode, which Kyle said had launched recently, is for bounded work you might close out that day. You give a top-level agent the goal, and it owns the plan, checks results, and asks for input. Kyle said his team was running twenty to seventy sessions in parallel.

**MIKE:** That's observed use on their team, not a published concurrency cap. I'd use a scheduled Bot for a queue that never closes and Conductor for a change with parallel tasks and a clear stopping point.

**JORDAN:** In the Conductor demo, Kyle pulled up a Crew artifact from an earlier comparison of the Discord and Slack integrations. He selected Conductor mode and asked it to use that artifact. It wrote into a ledger and started a separate planning session, not a subagent, with instructions, tools, and a time budget.

**MIKE:** The ledger was the part I'd want to inspect during a real run. Starting a separate planning session shows how the work is delegated, but I'd want to know how the conductor handles conflicting plans or two workers trying to change the same code.

**JORDAN:** Kyle said the plan would fan out into five parallel sessions and the conductor would manage the pull requests through merge. He also said the top-level agent and the workers could use different models. The demo showed the planning handoff, not five completed merges.

**MIKE:** So five sessions is the described fan-out, not a measured end-to-end result. I'd check how the worker models are selected and billed, because the talk didn't give Conductor pricing or a concurrency cap.

**JORDAN:** Crew Apps run inside the workspace and can package skills, Model Context Protocol tools, and a user interface. Kyle said an interface that only calls application programming interfaces doesn't need model tokens. Teams can distribute apps through a private GitHub or GitLab registry to people who already have access to the repository.

**MIKE:** That gives the team a distribution path, but repository access and runtime tool permissions are different questions. I'd review what an installed app can read or do, especially when it includes tools rather than just rendering a dashboard.

**JORDAN:** One built-in, installable app is Issue Radar, distinct from Kyle's personal bot of the same name. It supports GitHub, GitLab, and Azure DevOps, and the demo showed the full GitHub issue next to an AI summary. The Investigate action gave an agent a custom prompt to determine whether the report described a bug and whether to proceed.

**MIKE:** Keeping the full GitHub issue visible lets a reviewer check what the summary dropped. Kyle said he skipped ahead about two minutes in the investigation, so I wouldn't use the edited sequence as a response-time measurement.

**JORDAN:** Shared access came out of a problem the team already had: the outgoing on-call took the triage history and agent memory with them. Customers were already sharing Crew deployments on Amazon Elastic Compute Cloud or Elastic Kubernetes Service, and Kyle's example of eight people connecting over plain secure shell showed the attribution problem. To Crew, they all looked the same.

**MIKE:** Losing the triage history and losing track of who approved something are two different failures. A shared gateway solves the first, but that eight-user example is why a shared host alone doesn't solve the second.

**JORDAN:** Kyle said user identification over AWS Systems Manager and Tailscale had launched a couple of weeks earlier. His example was a friend joining a Tailscale Tailnet and appearing as a distinct user on a Crew running on a Mac Mini.

**MIKE:** That shows attribution for two people on one gateway, not separate privileges for each person. I'd check which users and deployments qualify for those connection options, since eligibility and pricing weren't given.

**JORDAN:** Shared Crew itself was announced Monday night and described as launched. The team picks the compute and shares one set of sessions, memories, and skills. Chats identify who made requests or approved actions, Crew logs can be exported, and Kyle was explicit that everyone admitted can see everything in that Crew.

**MIKE:** More managed controls were promised over time, with no scope or date given. For now I'd build an on-call gateway for the people entitled to see the whole queue, not put company-wide work in one gateway and count on per-session roles later.

**JORDAN:** Kiro login can create the tunnel automatically, or teams can keep using Systems Manager or Tailscale. Kyle named United States and European tunnel options and said teams can pin the open-source version and choose where it runs.

**MIKE:** I'd verify what crosses that tunnel and how the data is handled before routing sensitive work through it. Being able to pin a version and choose the host doesn't answer those questions, and Kyle didn't give tunnel pricing.

**JORDAN:** Kyle said AWS Identity and Access Management for Agents launched that week with Amazon Bedrock AgentCore Runtime and Amazon Elastic Kubernetes Service. In his Kubernetes example, a pod gets an identity at runtime rather than carrying a long-lived credential. Teams can write policies for that identity, see activity in AWS CloudTrail, and use it with integrations such as GitHub, GitLab, and Jira. Kyle described two paths for Crew identity, an application programming interface key or AWS identity management, and said a Crew can have its own resource access and monthly credit budget for scheduled work.

**MIKE:** That's where the distinction between who asks and what acts matters. Before granting write access, I'd try joining the Crew log, CloudTrail, and the GitHub or Slack record to reconstruct one request, its approval, and the resulting action. Kyle didn't show that end-to-end join or put a number on the credit budget.

**JORDAN:** For Slack, Kyle said a team can create a separate custom app for each Crew. In the Slack Code demo, asking for dark mode on a small to-do app opened a dedicated code channel. It ran in Conductor mode by default, showed the worker in a Slack canvas, and let Kyle ask for status without interrupting the work.

**MIKE:** The custom app is the route Kyle described; the managed Slack app was for eventually, with no date or pricing. And the code channel was demonstrated, but Kyle didn't give a separate release status or say which Slack workspaces were eligible.

**JORDAN:** Crew posted light-mode and dark-mode UI artifacts back into the Slack thread and opened the pull request under the agent's identity, not Kyle's. The requester still needed access to the Shared Crew. Kyle said the demo was filmed in real time and pointed out that it was a small codebase.

**MIKE:** It demonstrated that you could inspect the UI evidence and see the Crew open a pull request without leaving Slack. It didn't show how that works across multiple repositories or under stricter approval rules, which is what I'd test before treating Slack like a release control surface.

**JORDAN:** Kyle estimated his team handles about two thousand pull requests a week and said keeping the product stable had become a concern. Their shared gateway, Crew Captain, runs scheduled jobs for assignment balancing and nightly checks. The on-call works there while engineers still do individual development in their own Crews.

**MIKE:** That split is the deployment pattern I'd borrow. He also announced an off-by-default, governed long-term support version alongside the community version, but didn't say it was available or give a date, price, or support terms.

**JORDAN:** The Auto Builder app uses four tiers. Tier one is a bug an agent can handle, tier two is a feature request it can probably handle, tier three needs an engineer's decision, and tier four needs a team decision. Crew triages continuously, picks up work deemed safe, and assigns work above tier two. Urgent issues go to a person regardless of tier.

**MIKE:** The urgent override matters more to me than whether a feature is tier two or tier three. I'd start with tagging and draft pull requests, then review the disagreements before letting the bot act on its own classification.

**JORDAN:** Kyle said humans still ultimately merge most pull requests. A tier-one change can auto-merge if all tests pass and none of the reviewers have feedback, with user experience and quality among the checks. The team looks for misses on Mondays and reviews the roadmap and tier-four work on Thursdays.

**MIKE:** No reviewer feedback is a useful gate only if the reviews catch the kinds of changes that can go wrong. At roughly two thousand pull requests a week, I'd want the number of auto-merged tier ones and how many were reverted or caught after release, not just the throughput.

**JORDAN:** The release bot watches the pipeline, prepares releases and notes, and asks the on-call to verify before publication. Crew gets a nightly build and a weekly Insider build, which becomes stable the following week. The Crew Captain app shows assignments and where intervention is needed without a routine login to the remote host, and the team sends a build digest.

**MIKE:** The on-call still owns verification even though the bot prepares the release. They drew a similar line in their internal Slack channel with thirty thousand developers: Kyle said they moved replies back to people and now have the agent point the on-call to where a response is needed.

**JORDAN:** Kyle estimated he had about five hundred merged Crew pull requests, but now often files issues instead. He reported a two-day mean time to merge to main in that newer workflow. One customer told him an issue filed on Monday was fixed in Wednesday's nightly.

**MIKE:** The Monday-to-Wednesday fix is a concrete customer experience, but the two-day mean is Kyle's, with no prior baseline. I can't tell from that whether issue-first sped up comparable work or whether the mix of work changed.

**JORDAN:** Molly Adair estimated that designers and researchers merged roughly one hundred thirty to one hundred fifty pull requests in the preceding couple of months. Some of the designers hadn't known what a pull request was when they joined. She pointed to confusing copy and clear UI defects as suitable fixes, with continuous integration, tests, and Crew Captain as checks.

**MIKE:** That makes sense where the intended result is already clear, as with a copy fix. For a larger feature, Adair still wanted the team to slow down and make the design decisions, rather than treating access to a branch as approval to ship.

**JORDAN:** In research, Adair kept the direct user interviews. She said agents could synthesize interview transcripts in a few hours instead of days of manual synthesis. The team was also experimenting with synthetic personas that walk the interface and flag possible friction.

**MIKE:** I'd keep those outputs separate. A synthesis of interview transcripts can be checked against what users actually said, whereas a synthetic persona gives you a hypothesis about where a user might get stuck, not another user observation.

**JORDAN:** Adair's bigger change was to prototype on branches of the actual codebase. Instead of waiting for engineers to interpret static Figma mockups, the team can discuss working behavior and edge cases earlier. She said they may throw away prototype code once it's settled the design question.

**MIKE:** I'd make that distinction explicit on the branch: this is working behavior for review, not code we're agreeing to merge. What I'd carry forward is the edge case the team settled, so it doesn't get lost when implementation starts again.

**JORDAN:** Adair said designers are experimenting with richer issues that carry mockups and prototypes to an agent or an engineer. One automated user experience check caught a contrast issue she had missed. She put the old cycle at about two weeks for a small-to-moderate feature, sometimes months for larger work, versus days or occasionally hours with the new process.

**MIKE:** The contrast catch is a specific result. The cycle-time comparison is less conclusive: she didn't give a sample size or matched features, so I'd track both elapsed time and review load on comparable changes before claiming that speedup.

**JORDAN:** The pair used a Shared Crew session to make the talk itself. Kyle started with a brief in his personal Crew, then they moved that context, the call transcript, and the action items into one session. They edited asynchronously, and Adair could ask what Kyle had changed and work from the latest deck.

**MIKE:** That's a completed example, and Adair said it saved them many hours. The benefit she actually reported was avoiding some status checks and deck-version chasing; savings on a big software feature were something she expected, not something this example measured.

**JORDAN:** Kyle suggested starting with one always-on review job or an agent watching a Slack or Teams channel for feedback. See how long it can run unattended before expanding its remit. He said the setup they showed took six months and was still evolving, and mentioned a customer with two thousand two hundred repositories where access limits were already a bottleneck.

**MIKE:** I'd give that first job one queue and a clear escalation path. The customer with two thousand two hundred repositories is a reminder that the right answer isn't necessarily to grant the agent broader access; it may be to narrow the job to what it can actually see.

**JORDAN:** On the people and evidence, Kyle's Crew Captain triage and releases were day-to-day operations, while his five-session Conductor walkthrough and Slack dark-mode run were demos. Adair's merged design fixes were real work, the synthetic personas were an experiment, and the talk was a completed shared-session example. There was no guest from the unnamed mapping company, but Kyle described its always-on deployment as operational, covering bug intake through feature development.

**MIKE:** The mapping company is evidence that a customer was using a shared setup for ongoing work, not a measured outcome. Kyle gave no volumes, timeframe, or result for that deployment, and the customer who got the Wednesday nightly fix was a separate anecdote.

**JORDAN:** The biggest unanswered governance question is what happens to data after it's shared. Kyle said you can export Crew logs, but didn't explain memory retention, deletion, or export, or what happens to past sessions when someone leaves.

**MIKE:** I'd ask an admin to show exactly what can be restricted today: a session, a memory, an app, or a tool. Then I'd remove a test member and check what access goes away and what content stays behind, because the stated model was all-access for admitted members.

**JORDAN:** The biggest unanswered cost question is the monthly Crew budget. Kyle gave no credit prices, typical consumption, or way to estimate the cost of twenty to seventy parallel sessions. He also didn't say what happens to in-flight work when the budget runs out.

**MIKE:** I'd test that on a five-session Conductor run and ask the same question about a scheduled release. Does the work pause, can it resume, and does the on-call get told? Those are questions for a pilot, not behavior the talk established.

**JORDAN:** My takeaway is to run one on-call gateway, keep personal and sensitive work elsewhere, and start with tier-one through tier-four tagging and draft pull requests. I'd measure handoff time, review load, defects, and credits per completed item. I'd also ask for the long-term support version's support window, update cadence, and migration path before planning around it.

**MIKE:** My first check would be whether I can reconstruct who asked, who approved, and what identity opened the pull request before I give that Crew write access. Then I'd ask the team for auto-merge, revert, and escaped-defect counts out of those roughly two thousand weekly pull requests. If the evidence holds up, expand one workflow at a time: a Bot for recurring work, a Conductor for a bounded change, and a design branch to settle behavior without promising to ship the prototype.

**JORDAN:** That's a wrap on today's SlackCast. Head over to PodSlacker dot com slash SlackCasts for the written summary, visual key moments, and an AI chat to dive even deeper into today's topic. Until next time — slack off smarter.

