# 10x or bust: How Amazon's Frontier teams ship with Kiro

**Source:** https://www.youtube.com/watch?v=DITWhh2-k48  
**Video ID:** `DITWhh2-k48`

---

## Overview

At re:Invent 2026, Eva Knight from Amazon’s Next Generation Developer Experience team and McLaren Stanley, a senior principal engineer in Amazon Stores, explained why some teams shipped substantially more with Kiro while others abandoned it. Their argument was that the gains came from changing the software delivery process: standardizing architecture, giving agents explicit requirements, and making tests and deployment pipelines reliable enough to handle more changes. Stanley reported a 4.5× median increase in normalized deployments across about 25 pilot teams, each measured against its own pre-pilot baseline. That is the result worth investigating—not a promise of 10×—because it measures work reaching production rather than just code being written, although the session did not disclose the normalization formula, measurement window, or rollout-wide result.

## Highlights

### What Amazon calls a Frontier team

- **The gap appears after adoption.** Knight said teams that inserted coding agents into an unchanged software development life cycle saw slower gains than teams that redesigned how they worked. She framed the difference as how teams use the tools, not Kiro versus another coding assistant. [03:08]
- **Agent context and protected setup time.** Knight’s first two practices were to capture team conventions in steering files and pattern libraries, then accept a slower start while that work gets done. The goal is to make the agent follow established patterns without being corrected on every task. [04:41]
- **Explicit intent and scoped backlogs.** Knight recommended giving agents the same clear requirements that product, design, and engineering need to agree on, then breaking the work into user stories and tasks agents can execute asynchronously. People stay available for decisions rather than supervising every step. [05:44]
- **Earlier testing.** Knight’s fifth practice was to put checks in place earlier so the higher volume of generated changes can be validated before it reaches the end of the delivery pipeline. [07:23]

### Making a legacy codebase legible to agents

- **Start from the architecture you would build today.** Stanley’s iOS team used Kiro’s spec-driven workflow to work backward from a modular shopping app that could support multiple teams, brands, and experiences. The existing mix of web, React Native, iOS, and Android runtimes had accumulated around team preferences and, he said, caused problems for agents. [12:45]
- **Turn repeated mistakes into a shared rule.** The agent kept writing slightly different logging frameworks for new iOS libraries. Stanley’s team specified and built one shared framework, then added a one-line steering instruction to use it rather than write another. He said the duplication stopped. [15:59]
- **Give agents a design system, not just a screenshot.** Stanley said agents readily reproduced screenshots with hard-coded colors and layouts. Having them use shared design components instead made changes such as dark mode and market- or language-specific font and color adjustments easier to make consistently. [17:33]

### Taking time off the feature treadmill

- **About a month to six weeks of groundwork.** Stanley said teams that paused routine backlog execution to learn the tools and rethink their systems quickly began outpacing teams that kept shipping as before and added AI on top. Some paused feature development; the session did not quantify the initial slowdown or when it was paid back. [20:11]
- **Standardize the path to production.** Stores moved toward supported languages, runtimes, and deployment workflows rather than leaving each team to choose its own. Stanley cited mobile accessibility as a concrete benefit: iOS and Android teams could apply shared practices without each having to develop the same expertise. [21:13]

### Replacing serial handoffs with a shared spec

- **Find the wait before optimizing coding.** In the old workflow, a business requirements document went through product review, design mocks through design review, and an engineering design through principal-engineer review. A missed requirement could send the work back to the beginning. Stanley said much of the elapsed time was spent before engineering started. [23:55]
- **Put product, design, engineering, and QA in the same room.** Some Stores teams worked with a Kiro agent together. Stanley said they could iterate from requirements to a spec, code design, and mocks in a morning, versus many weeks of back-and-forth. The morning comparison covered iteration, not a measured time to production. [27:37]
- **Review the Kiro spec as the source of truth.** Designers and product staff could change the same spec, and agents used it to build iOS and Android versions. Engineers maintained the architecture and libraries that took the spec to production. Stanley later said shared specs also helped keep requirements in sync with Amazon.com. [29:14]
- **Include the people who track and approve the work.** Stanley said managers and technical program managers gained ways to query project progress without asking each contributor. He also used a hypothetical one-engineer-at-10× example to show the downside of uneven adoption: the other five engineers could end up spending their time reviewing that person’s output. [30:18]

### Moving from supervision to feedback loops

- **Feed recurring review comments back into steering.** Stanley illustrated the idea with a hypothetical 297 of 300 commits receiving human review comments: look for recurring patterns and encode the correction once, rather than asking reviewers to make it repeatedly. These were illustrative counts, not pilot data. [35:06]
- **Give asynchronous work a measurable goal.** Stanley used worsening build times as an example of a task an agent could take on with a clear objective and parameters. In the right environment, he said, the agent could work on build performance independently and monitor it as new changes came in. He gave no before-and-after timings. [36:42]

### Making commits safe without relying on manual overrides

- **“Fearless commits” are a test of the delivery system.** Stanley asked how quickly a newly hired mid-level engineer who knows nothing about the codebase could safely commit to production. The same standard applies to agents: a successful build and meaningful tests must give them feedback on whether a patch works or breaks an existing behavior. [37:45]
- **Keep conventional tests and add property-based checks.** The Stores strategy included unit coverage, an execution environment that represents production, and property-based tests that exercise whether an API meets required outcomes across many cases. [38:48]
- **Test customer journeys by intent rather than screen coordinates.** Stanley’s example was a plain-language instruction to search Amazon for Harry Potter, add *Sorcerer’s Stone*—or *Philosopher’s Stone* in the UK—to the cart, and press checkout. The agent used screen snapshots and accessibility handles to find controls even if a button moved. He said this reduced brittleness and filled gaps in automated coverage, but gave no flake-rate figures. [42:00]
- **Keep validation and deployment on a shared mainline.** Stanley said team-specific branches and snapshots made it harder for an agent to work against the current system. Having teams work and deploy from the same tree made pipeline feedback more useful to both agents and people. [43:02]

### What the Stores pilot actually measured

- **Measure deployments, not commits.** Amazon Stores switched to normalized deployments after finding that more commits were not reaching production at the same rate. Each pilot team was compared with its own pre-pilot baseline because deployment patterns for drone software and the website were not directly comparable. [45:06]
- **4.5× median across about 25 selected teams.** Stanley corrected himself from average to median and said some teams reached 17× their deployment speed. He described the Frontier work as taking place in 2025 and 2026, but did not give the measurement window behind the multipliers. Teams applied common practices without being required to run identical pilots. [46:09]

### Scaling the practices without scaling the bottlenecks

- **Broader rollout was still in progress.** Stores was applying the pilot’s standardization and pipeline changes across more teams. Stanley used 3× across the rest of Amazon as an illustration of why a gains-at-scale strategy would matter, not as a reported rollout result. [47:13]
- **Consolidate deployment workflows before increasing change volume.** Stanley argued that faster code generation made the back end of the life cycle worse if teams still could not merge or deploy safely. He used “1,000 different pipelines and 1,000 different deployment strategies” to illustrate what agents struggled to navigate. [48:46]
- **Count manual overrides as defects.** Stores decided to measure manual interventions and overrides rather than treat them as routine—for example, when someone approves a pipeline run despite a flaky test. The objective was to fix the condition that required the override. [49:52]

### How Knight suggested starting a pilot

- **Begin with steering files and one shared planning workflow.** Knight recommended inspecting existing code patterns, deciding which should become standards, and trying spec-driven development with product, design, engineering, and QA together. She also advised feeding test results back into the workflow and looking for points that still require human input. [53:05]
- **Use a small group, then maintain what it produces.** Knight pointed attendees to `kiro.dev` to try Kiro and recommended selecting a few teams comfortable experimenting. To sustain the change, she said organizations need to keep steering files current and make shared decisions about design principles and testing standards. [54:10]

### Other Amazon results and adoption signals

- **Prime Video: roughly 6× in commits, not deployments.** Knight said 10 developers took part in a 10-day sprint and went from about 96 commits per week to 556 in the reported final week. The team credited well-scoped work going to agents, more time for decisions requiring judgment, and quicker answers about the codebase. [55:13]
- **Amazon Bedrock: six engineers delivered in 76 days.** Knight said the system update had originally been scoped at 12–18 months. She reported that the team also went from two commits per week to more than 40 and pointed to a published case study on `kiro.dev`. The original timeline was an estimate, not an observed delivery time. [56:20]
- **Governance is another way to assess adoption.** Knight contrasted ad hoc prompting and requirements conveyed verbally or in tickets with organization-wide steering files and explicit policies. She pointed attendees to Kiro workshops and chalk talks, mentioned that Kiro Crew had been released a few months earlier, and deferred upcoming Kiro announcements to the keynotes. [57:27]

## Speakers, Guests and Customers

- **Eva Knight, worldwide go-to-market specialist, Amazon’s Next Generation Developer Experience team.** Introduced the five Frontier practices and closed with a small-team pilot plan, including steering-file maintenance and shared testing standards. [00:00]
- **McLaren Stanley, senior principal engineer, E-commerce Foundations, Amazon Stores.** Described the iOS team’s architecture and testing changes and reported a 4.5× median increase in normalized deployments across about 25 selected Stores pilot teams, each compared with its own baseline. He did not report an equivalent organization-wide figure. [07:57]
- **Prime Video, Amazon team.** Knight cited a 10-developer, 10-day experiment that went from about 96 to 556 commits per week; no production deployment result was given. [55:13]
- **Amazon Bedrock, Amazon team.** Knight cited a completed system update delivered by six engineers in 76 days against a 12–18 month estimate. She separately reported that commits rose from two per week to more than 40. [56:20]

## What Was Missing or Unclear

- **The 4.5× result is difficult to reproduce.** The session did not define the normalization formula, baseline and follow-up windows, underlying deployment counts, or the distribution beyond the median and the 17× example.
- **The pilot does not isolate Kiro’s contribution.** About 25 selected teams changed architecture, planning, testing, and deployment practices alongside tool use. There was no matched comparison showing what the process changes alone, or the same changes with another agent, would have produced.
- **No organization-wide multiplier was established.** The 3× figure was illustrative, and the month-to-six-week setup period was not paired with a quantified payback point.
- **Safety and quality gains were described, not measured onstage.** The shopping-journey example explained how screen snapshots and accessibility handles could reduce brittle tests, but gave no before-and-after flake rates, escaped defects, rollbacks, or override counts.
- **The headline examples use different measures.** Prime Video counted commits, Stores counted normalized deployments, and Bedrock compared delivery time with an estimate. The session did not establish that those multipliers are comparable or sustained.

## Key Takeaways

- **Baseline production delivery before starting.** Follow the Stores pilot in comparing teams with their own starting points, but define what counts as a deployment and record rollbacks or defects alongside it. Don’t substitute Prime Video’s commit count for a shipping metric.
- **Start with one recurring agent mistake.** Use the logging-framework example as a template: pick a repeated review comment, provide one supported implementation, and put the reuse rule in steering before trying to document the entire codebase.
- **Try one shared spec on a feature with costly handoffs.** Bring product, design, engineering, and QA together, then measure time to approved requirements and time to production separately. Stanley’s morning example supports testing the first, not assuming the second.
- **Protect time to fix the constraint your agent will hit.** Stores teams spent about a month to six weeks rethinking their systems. Before asking for that much time, identify whether your own constraint is runtime variation, review queues, merge delays, or deployment.
- **Match agent autonomy to the quality of feedback.** Start asynchronous work where a task has a measurable outcome and a trustworthy test environment. If a routine pipeline success still depends on someone overriding a flaky check, fix the check before expanding unattended work.
- **Use the pilot to decide what to standardize.** Shared logging, design components, and deployment paths were concrete Stores examples. Scale a pattern when it saves downstream work across teams, not simply because a pilot generated more code.

## Questions to Follow Up

- How did Stores calculate normalized deployments, and what were the baseline and follow-up windows for the 4.5× median?
- How were the roughly 25 teams selected, and which teams, if any, saw flat or negative deployment results after the setup period?
- What happened to rollback rates, escaped defects, and manual overrides as deployment volume increased?
- How are agent-run shopping journeys evaluated when the agent misreads the interface or reports success incorrectly, and which checks remain deterministic?
- In our own delivery process, is the biggest wait in requirements review, code review, merging, or deployment—and which one could a small pilot measurably reduce?

## Notable Quotes

- “Even if you can write code faster, it doesn’t matter if you can’t merge them in because of the complexity of the system.” McLaren Stanley [21:47]
- “We have to now do the systems thinking so the system is holding the bar.” McLaren Stanley [31:57]

---

## Podcast Script

**JORDAN:** Welcome to Episode 31 of SlackCasts by PodSlacker — where AI does the watching so you can do the listening. If you want a richer experience with today's episode, visit PodSlacker dot com slash SlackCasts — you'll find a written summary, key frame moments from the video, and an interactive AI chat to explore the topic as deep as you like. Now let's get into it.

**JORDAN:** At re:Invent twenty twenty-six, Eva Knight from Amazon’s Next Generation Developer Experience team and McLaren Stanley, a senior principal engineer in Amazon Stores, asked why some teams got more out of Kiro while others tried it and went back to their old workflow. Their argument was that the teams getting more out of it changed how they planned, tested, and shipped software.

**MIKE:** That’s a different claim from saying Kiro writes better code than another agent. If Stanley’s teams were already losing time in reviews and deployment, I’d want to know whether they cleared those queues, not how fast they generated the next patch.

**JORDAN:** The result worth digging into is the four point five times median for normalized deployments across roughly twenty-five selected Stores pilot teams. Each team was measured against its own baseline, and the metric counted deployments rather than commits.

**MIKE:** That gets us closer to work reaching customers, which is why I’d pay attention. It’s not a ten times promise, and without knowing what went into the normalization, I wouldn’t use four point five as a forecast either.

**JORDAN:** Knight called teams that reworked the whole delivery process Frontier teams. Her opening chart contrasted a slower rise for teams that added an agent to their existing workflow with compounding gains for teams that changed how they worked. She framed that as a difference in practice, not as Kiro beating another tool.

**MIKE:** I’d read that opening chart as Knight’s explanation of the gap, not as a head-to-head benchmark. What did the teams on the steeper line actually change first?

**JORDAN:** First came agent context: steering files and pattern libraries that capture how the team expects software to be built. Second came protecting time for that work, even if it meant making less progress on existing projects during the first few weeks.

**MIKE:** A pattern library gives the agent something to reuse, and steering tells it when to reuse it. If you only write the steering, you might make the desired behavior clearer without making it any easier to follow.

**JORDAN:** Knight’s third practice was making intent explicit so product, design, engineering, and the agent work from the same requirements. Fourth, turn those requirements into scoped user stories and tasks that agents can take on asynchronously, with people available for decisions. Fifth, move testing earlier so the extra volume of changes doesn’t all hit validation at the end.

**MIKE:** The order matters there. A scoped backlog lets you start more work in parallel, but if the first meaningful test is still at the end of the pipeline, you’ve just created a bigger batch to sort through.

**JORDAN:** Stanley’s iOS team started by asking what architecture they’d choose if they built the shopping app today. They used Kiro’s spec-driven workflow to work backward from a modular app that could support multiple teams, brands, and experiences. Stanley said the mix of web, React Native, iOS, and Android runtimes had grown partly out of developer preferences and was causing problems for agents.

**MIKE:** I’d distinguish working toward a target architecture from rewriting the shopping app. The useful question is whether a new feature has one supported path, or whether the agent has to infer which of the old runtime choices still applies.

**JORDAN:** Logging was the smallest example. The agent kept writing a slightly different logging framework for each new iOS library, so the team specified and built one shared framework. They added one line to steering telling the agent to use it instead of writing another, and Stanley said the duplication stopped.

**MIKE:** The one line is memorable, but the framework is doing part of the work. If reviewers keep asking for the same change, I’d check whether there’s already a supported implementation before I add another instruction.

**JORDAN:** The same distinction came up with design. Stanley said an agent could copy a screenshot by hard-coding colors and layouts, but using shared design components made it easier to handle dark mode and adjust fonts or colors for different markets and languages.

**MIKE:** A screenshot can tell you whether the first render looks right. Dark mode is a better test of whether the agent used the design system or just reproduced one picture.

**JORDAN:** To make room for changes like those, Stanley said some teams stepped off the feature backlog for about a month to six weeks. They used the time to learn the tools and rethink their systems, and some paused feature development altogether. He said those teams soon outpaced teams that kept working as before and added AI on top.

**MIKE:** I’d ask for the cumulative delivery curve before budgeting six weeks. Passing another team’s weekly rate is one thing; making up everything you delayed while you were setting up is another, and Stanley didn’t quantify that second point.

**JORDAN:** Stores also moved toward supported languages, runtimes, and deployment workflows instead of leaving those choices to each team. Stanley used mobile accessibility as a concrete payoff: iOS and Android teams could share practices rather than each having to develop the same expertise.

**MIKE:** That’s a better argument for standardization than just making the agent’s job easier. If shared accessibility practices save work on both mobile platforms, the investment can pay off even on changes a person writes.

**JORDAN:** The next bottleneck was upstream of coding. A business requirements document went through product review, the mocks went through design review, and an engineering design went to a principal engineer. If that last review exposed a missing requirement, the feature could go back to the beginning.

**MIKE:** So engineering could look slow because it owned the deadline, even though the feature spent weeks moving among reviews. If principal-engineer review is the first time someone catches a gap in the requirements, faster implementation doesn’t touch that wait.

**JORDAN:** Some Stores teams put product, design, engineering, and quality assurance in the same room with a Kiro agent. Stanley said they could go from requirements through a spec, a code design, and mocks in a morning instead of spending weeks iterating across handoffs.

**MIKE:** A morning for that iteration is not a morning to production. I’d time the shared session against the old path to an agreed design, then run a separate clock through merge, validation, and deployment.

**JORDAN:** What the group reviewed was the Kiro spec itself. Product and design could edit it directly, agents used it to build the iOS and Android versions, and engineers maintained the libraries and architecture that took those versions to production. Stanley said shared specs also helped keep requirements aligned with Amazon dot com.

**MIKE:** A common spec gives the web and mobile teams somewhere to reconcile intent. I’d still check whether the iOS and Android implementations both satisfy it, because sharing the input doesn’t prove the outputs agree.

**JORDAN:** Stanley said managers and technical program managers also gained ways to query project progress without polling each contributor. He contrasted that team-level change with a hypothetical where one engineer goes ten times faster and the other five spend their time reviewing that person’s output.

**MIKE:** That ten times example isn’t a productivity result. It’s a warning that one person’s throughput can become five people’s queue, which is why I’d include review capacity and project approvals in the pilot.

**JORDAN:** Stanley said his early instinct was to watch the agent work and sometimes fix the code himself. Later he wanted the review process to feed back into steering. His illustration was two hundred ninety-seven out of three hundred commits getting human comments, with the team looking across those comments for a correction it could encode once.

**MIKE:** Those were hypothetical counts, not the pilot’s review rate. The test I’d run is narrower: after updating steering, does that specific comment become less common, without reviewers just giving up on leaving it?

**JORDAN:** He used worsening build times to show what asynchronous work might look like. Give an agent the performance objective and parameters, let it work in an environment where it can measure the build, and have it keep monitoring as changes come in. He didn’t give before-and-after build timings.

**MIKE:** Build performance is a better first assignment than a vague request to clean up a codebase. I’d still give it a fixed workload and a correctness check, so a faster build doesn’t simply mean doing less validation.

**JORDAN:** That brings us to what Stanley called fearless commits. His test was how quickly a newly hired mid-level engineer, unfamiliar with the codebase, could safely commit to production. The same standard would apply to an agent: the build and tests have to tell it whether a patch works and whether existing behavior broke.

**MIKE:** The new-hire test gets at how much safety is trapped in people’s heads. I wouldn’t take it to mean every green build is safe; I’d ask what the pipeline can actually detect without somebody explaining the failure.

**JORDAN:** Stores kept conventional unit coverage and an execution environment that represented production. It also used property-based tests to check whether an application programming interface met required outcomes across many cases, rather than relying only on particular examples.

**MIKE:** Property-based checks give an agent useful feedback when the property is tied to a requirement. I’d want engineers to own that definition of success, especially if the agent can change both the implementation and its tests.

**JORDAN:** The customer-journey example was to search Amazon for Harry Potter, add Sorcerer’s Stone to the cart, or Philosopher’s Stone in the United Kingdom, and press checkout. Instead of following screen coordinates, the agent used screen snapshots and accessibility handles to find the controls, even if the search button moved.

**MIKE:** Finding a moved button is useful, but it’s not the same as proving you added the right edition or reached checkout. I’d want to know which of those outcomes a deterministic check confirms and which ones depend on the agent reading the screen correctly.

**JORDAN:** Stanley said the journey approach reduced brittleness and covered gaps in automated testing. He illustrated the cost of flakiness with a pipeline where intermittent failures teach people to ignore the red signal, until someone overrides a real failure. He didn’t give flake rates for the old or new approach.

**MIKE:** That’s the distinction I’d want to test: did the journey fail less often for harmless layout changes, and did it still fail when checkout really broke? Without both, a greener pipeline isn’t necessarily a safer one.

**JORDAN:** The other part of fearless commits was a shared mainline. Stanley said team-specific branches and snapshots made it hard for agents to work against the current system. Having teams validate and deploy from the same tree gave people and agents feedback on the version they were actually trying to ship.

**MIKE:** Mainline makes that feedback more relevant, but it doesn’t make the queue disappear. If all those teams are feeding the same tree, I’d watch build turnaround and merge wait alongside the deployment count.

**JORDAN:** Stores originally counted commits, then saw that rising commit volume wasn’t reaching production at the same rate. It switched to normalized deployments and used each team’s own pre-pilot baseline because drone software and the website had very different release patterns.

**MIKE:** Comparing a drone team with its own history makes more sense than ranking it against a website team. I’d still want to know what counted as a production deployment for each, and whether the definition stayed fixed through the pilot.

**JORDAN:** Stanley initially said average, then corrected himself to median: four point five times across about twenty-five selected teams, with some reaching seventeen times their former deployment speed. He placed the Frontier work in twenty twenty-five and twenty twenty-six, but didn’t say what measurement windows produced those multipliers.

**MIKE:** Seventeen times is hard to interpret without the underlying counts. And the median tells you where the middle landed, not which teams were flat or down, or whether the pace held after the measurement ended.

**JORDAN:** The teams had leeway in how they ran their pilots. They applied shared practices, but Stores didn’t prescribe one identical combination of architecture, planning, testing, and pipeline changes to all twenty-five or so teams.

**MIKE:** That makes it a useful field pilot of a bundle of changes. It doesn’t isolate Kiro, and it doesn’t tell you whether a similar team making the same process changes with another agent would end up in a different place.

**JORDAN:** Stores was still rolling the practices out more broadly, particularly standardization and pipeline changes. Stanley used three times across the rest of Amazon to illustrate why even a smaller gain at scale would matter. He didn’t report that as a result.

**MIKE:** I wouldn’t put the three times illustration on the same chart as the four point five times pilot median. Teams outside the pilot may need more groundwork or face different bottlenecks, and the talk gave no rollout-wide number.

**JORDAN:** Stanley also used a thousand different pipelines and a thousand different deployment strategies to illustrate the variation agents struggled to navigate. His argument was to consolidate deployment workflows before increasing the volume of generated changes, because more patches don’t help if teams can’t merge or deploy them safely.

**MIKE:** That’s where I’d spend platform engineering time if merge and deploy are already slow. Give teams a supported path that produces useful feedback instead of making each agent learn a different set of pipeline exceptions.

**JORDAN:** Stores also decided to treat manual pipeline interventions and overrides as defects to measure. Stanley’s example was someone approving a run despite a flaky test. The objective was to fix the condition that required the override rather than let the workaround become a normal step.

**MIKE:** I’d separate fixing the flaky test from taking away the ability to intervene. Count the overrides and why they happened, and see whether the routine ones fall as you fix the pipeline.

**JORDAN:** Knight’s advice for starting was to inspect the patterns already in your codebase, choose which ones should become standards, and put them in steering. Then try one shared planning workflow with product, design, engineering, and quality assurance. Feed test results back into that workflow and look at where a person still has to step in.

**MIKE:** I’d try that on one feature with a known handoff problem. The shared spec should reduce the wait for a decision; the test feedback should tell you whether you can safely hand off more of the implementation.

**JORDAN:** Knight said Kiro was available to download and recommended starting with a few teams that were comfortable experimenting. She also talked about keeping steering files current afterward and making shared decisions about design principles and testing standards.

**MIKE:** Comfortable early adopters make sense for a first run, but that selection matters when you generalize the result. Before scaling, I’d name who owns the steering files and who updates the shared standards when a team finds a better pattern.

**JORDAN:** Knight’s first example outside Stores was Prime Video, an internal experiment with ten developers over ten days. She reported about ninety-six commits per week before it and five hundred fifty-six in the final week, roughly six times as many. The team credited handing well-scoped work to agents, getting quicker answers about the codebase, and freeing people for decisions that needed judgment.

**MIKE:** That’s a short experiment with a commit result, not a reported production deployment result. I’d want to follow those five hundred fifty-six commits through review and release before calling that six times the delivery.

**JORDAN:** The Amazon Bedrock story was a completed system update. Knight said six engineers aligned on the work and delivered it in seventy-six days against an original estimate of twelve to eighteen months. She separately said commits went from two a week to more than forty and pointed to a published Kiro case study.

**MIKE:** Seventy-six days is reported elapsed time; twelve to eighteen months was a forecast, not an observed run by another team. I’d check what the estimate covered and whether the completed update covered the same scope. Knight gave a delivery result, but not a separate production deployment series.

**JORDAN:** Knight’s other adoption signal was governance. She contrasted ad hoc prompts and requirements passed verbally or in tickets with organization-wide steering files and explicit policies. She pointed to Kiro workshops and chalk talks, said Kiro Crew had been released a few months earlier, and left upcoming announcements to the keynotes.

**MIKE:** So Kiro Crew was already released, not a preview announced in this session. The keynotes were a pointer, not a release schedule, and Knight didn’t give a price or date for any upcoming announcement.

**JORDAN:** Taken together, Knight gave the pilot playbook and Stanley gave the Stores case, including the production deployment metric and the shopping-journey walkthrough. The journey was an example of how testing worked, not a live benchmark. Prime Video was a short experiment, and Bedrock was a completed update.

**MIKE:** Those are three different kinds of evidence. I wouldn’t put Stores deployments, Prime Video commits, and Bedrock’s comparison with an estimate on one multiplier chart, or assume any of those gains persisted at the reported pace.

**JORDAN:** The biggest reporting gap is still the Stores median. We didn’t get the normalization formula, the baseline and follow-up windows, the raw deployment counts, or the distribution beyond the median and the seventeen times example. And there was no matched comparison to separate the tool from the process changes.

**MIKE:** I’d ask how the roughly twenty-five teams were picked and which, if any, ended up flat or negative after setup. I’d also ask when the month to six weeks of groundwork paid back, because a faster rate afterward doesn’t tell you that by itself.

**JORDAN:** There’s a separate gap on safety. Stanley described how screen snapshots and accessibility handles helped with journey coverage, and he said Stores would measure overrides. He didn’t show before-and-after counts for overrides, escaped defects, or rollbacks.

**MIKE:** I’d ask how they catch a journey agent reporting success incorrectly, and which checkout checks stay deterministic. At the delivery level, I’d want rollback and escaped-defect rates alongside deployment volume, plus the actual override counts, before treating higher throughput as safer throughput.

**JORDAN:** My takeaway is to start as small as the Stores logging example: pick one repeated review comment, give the agent one supported implementation, and put the reuse rule in steering. Before the pilot, define a production deployment and record the baseline alongside rollbacks and defects.

**MIKE:** My first question would be where we actually wait: requirements review, code review, merging, or deployment. If it’s requirements, I’d try Knight’s shared spec and measure time to approval separately from time to production. If it’s deployment, I’d pick the flaky check people routinely override and fix that before asking agents to tee up more changes.

**JORDAN:** The follow-up I’d send to Stores is for the normalization formula, the measurement windows, and the results for teams that didn’t improve, if there were any. Those answers would make the four point five times median a lot more useful as a comparison for a pilot of our own.

**MIKE:** And I’d protect setup time to address one named constraint, not copy the six-week figure because it worked for some Stores teams. Scale the shared logging rule, design components, or deployment path when you can show it saves downstream work, not just when the commit count goes up.

**JORDAN:** That's a wrap on today's SlackCast. Head over to PodSlacker dot com slash SlackCasts for the written summary, visual key moments, and an AI chat to dive even deeper into today's topic. Until next time — slack off smarter.

