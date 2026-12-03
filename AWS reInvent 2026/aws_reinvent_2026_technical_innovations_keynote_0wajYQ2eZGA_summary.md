# AWS re:Invent 2026 - Technical Innovations Keynote

**Source:** https://www.youtube.com/watch?v=0wajYQ2eZGA  
**Video ID:** `0wajYQ2eZGA`

---

## Overview

AWS chief AI and technology officer Matt Wood closed re:Invent 2026 with a technical keynote on how AWS brings capacity online, gets more work out of existing infrastructure, and builds for agents that can check their work and retry. Ron from the Trainium team, Odyssey CEO Oliver Cameron, AWS distinguished engineer Colm McCarthy, and AWS CISO Amy Herzog covered chips, physical AI, networking and storage, and agent security. The most consequential idea was Wood’s argument to measure **cost and time per successful task**, not just per token: the Amazon Ergo results make that a test worth running now, though AWS did not name the comparison models or give enough benchmark detail to make a buying decision. EBS Adaptive Volumes was the most immediately actionable infrastructure announcement, provided your operating system and workload reliably tell EBS which blocks are no longer in use.

## Highlights

### Prototypes and what infrastructure makes practical

- **Prototype before forcing a production decision.** Wood argued that prototypes are where teams learn fastest, even if those projects never ship. He cited Wingstop’s path from an AWS mobile app to a smart kitchen that changed its supply chain, and NASA’s path from streaming to using AWS to orchestrate a Mars rover mission. [05:07]
- **Road to re:Invent Hackathon.** Winning Team Yellow turned a day captured on a wearable into a family guessing game. Amazon Bedrock acted as game master, and Fire TV displayed the game and scoreboard. The winning project was a prototype, not a product launch. [08:15]

### Capacity flow: Smaller releases, earlier usable capacity

- **Optimize for capacity over time, not the final total.** Wood contrasted waiting for a complete data center to switch on with releasing rooms as they become ready. The two approaches can reach the same peak, but the second gives customers more usable capacity earlier—the area under the capacity curve. [11:56]
- **Build in parallel.** AWS front-loads land and other long-lead work, then builds servers and energy systems while construction is underway. Wood said about 50% of electrical and mechanical work now happens in factories in parallel with site construction. [13:33]
- **Release room by room.** Wood gave about 30 months from lease signing to operation for a traditional build versus about 12 months to ready a site using smaller release units. He said AWS is pushing to cut that time roughly in half again by using smaller modules; he did not say it had already done so. [14:38]
- **Robotic server assembly.** Wood showed a robot installing Trainium into a chassis alongside Nitro and Graviton. He said automation raises both servers built per hour and the first-pass success rate, but did not quantify either gain. [15:39]
- **Trainium 3 installation ramp.** Wood said AWS ramps installation 30% faster for Trainium 3 than for Trainium 2. [16:10]
- **Custom switchgear.** Wood reported a 44% improvement in switchgear lead time. He did not give the starting lead time. [16:10]
- **A typical week in 2026.** Wood said AWS added more than 20 data center rooms, tens of thousands each of AI accelerators and servers, and hundreds of thousands of optical components in a typical week. [26:01]

### Capacity conversion: Power, placement, and Prime Day

- **More work from installed infrastructure.** Wood credited AWS’s efficiency work with increasing usable data center capacity by 750 MW a year, which he compared with about 1.7 times the Hoover Dam’s annual output capacity. He did not break down the contribution of individual changes. [17:43]
- **Transformer-aware planning.** Wood said AWS dynamically reroutes power through the existing distribution system, including when parts of it fail. He attributed about 14% more capacity from equipment already in place to this approach. [18:14]
- **Power usage effectiveness.** Wood put the AWS fleet at a PUE of 1.14, against an ideal of 1.0. He claimed a substantial advantage over on-premises fleets, but the comparison percentage is garbled in the transcript and no comparison fleet was identified. [18:45]
- **EC2 instance placement.** With roughly 1,300 instance types across millions of servers, AWS faced about \(10^{18}\) possible instance combinations per server. Instead of evaluating all combinations, it uses a compact graph with AND/OR operators and stored configurations known to fit. Wood reported a 15% reduction in placement fragmentation. [19:18]
- **Prime Day forecasting.** Amazon.com forecasts the arrival rate of traffic minute by minute, not just peak load. It then works backward from its measured mean time to start, configure, test, and accept traffic on a server. [23:25]
- **Prime Day “crush depth.”** Ahead of the event, dozens of game days push services past the point where they miss business-level service goals, even if they appear technically healthy. Amazon.com has about 55,000 microservices, but Wood said only a couple thousand are critical to purchasing. Near the limit, Amazon can turn off checkout prefetching and give those resources to the purchase path without adding capacity. [23:56]

### Energy, water, and data center communities

- **Community energy-efficiency upgrades.** Amazon plans to invest over the next five years in upgrades aimed at benefiting more than 30,000 homes and more than 300 schools and buildings in data center communities, starting in the US. [27:04]
- **Electricity carbon-intensity goal.** Amazon set a goal to cut the carbon intensity of electricity consumed across global operations by 65% by 2030, compared with 2019. The target is emissions per unit of electricity, not a 65% reduction in total emissions. [27:37]
- **Water replenishment.** Amazon said it had contracted with more than 70 projects worldwide and expects them to return more than 11 billion gallons annually to local communities. That is an expected result, not a measured annual total presented at the keynote. [28:08]
- **Built Together.** Wood described job training and connections to free college degrees and said Amazon would invest more than $1 billion in additional funding over the next five years. [28:42]

### Trainium 4: Chip design, training, and post-training

- **Agent-assisted circuit design.** Ron said a power-tuning job that previously took months finished in just under a week. Agents ran hundreds of experiments in parallel, formal methods rejected functionally incorrect designs, and electronic design automation tools simulated power and performance. AWS reported a 30% energy-efficiency improvement for one key circuit, not the whole chip. [29:44]
- **Trainium 4.** AWS said it “will be available to you in the second half of next year.” Relative to Trainium 3, Ron claimed 10× compute performance, up from the 6× AWS had previously projected, plus 5× memory bandwidth, 2× memory capacity, and 2× NeuronLink bandwidth. He said one system would tightly connect more than 1,000 chips and build in redundancy. [31:53]
- **Hardware microscaling quantization.** Ron said Trainium performs this work entirely in hardware, rather than spending compute cycles on a software implementation. He did not isolate the performance gain from this feature. [33:28]
- **Neuron Explorer.** AWS described using the profiler in a reinforcement-learning loop for kernel optimization: score each attempt by runtime and use the instruction-level trace to see where execution gaps remain. Ron said tracing does not slow execution; no benchmark for that claim was given. [34:30]
- **Shared training and inference capacity.** In AWS’s post-training example, an inference cluster generates attempts, a verifier scores them, and a training cluster updates the weights. As attempts get longer, inference needs a larger share of the chips. Ron argued that using Trainium for both pools lets teams move capacity instead of fixing the split upfront. [33:59]

### Low-bit inference and Trainium 3 SR

- **Computed permutation trellis coding (CPDC, name unclear in transcript).** AWS said the Trainium 4 feature quantizes up to 256 values together in hardware, supports 1–6 bits, and adds near-zero overhead to the compute engines. In AWS’s examples, effective precision at four bits was 78% with uniform quantization, 84% with non-uniform quantization, and 98% with the new method. AWS also reported 3.5× KV-cache compression in its testing with practically no impact on model quality. [38:43]
- **Trainium 3 SR.** Ron revisited the inference system Peter had announced on Tuesday. AWS claimed it was fastest across the models shown, at thousands of output tokens per second; the transcript does not identify the models or give a release status. In the architecture Ron described, Trainium processes prompts, EFA passes work to Trainium 3 SR for token generation, and Graviton runs tool calls. [40:48]

### Odyssey 3: A world model across physical systems

- **Odyssey 3.** Cameron introduced a video-trained world model that predicts what will happen after an action and selects a physical action for the machine to take. He claimed leading performance on the Physics IQ benchmark but did not give a score. Odyssey said it had licensed the model to more than 10 physical AI companies in the preceding two months, with others being onboarded; no broader availability terms were stated. [45:07]
- **Robot-arm and humanoid demonstrations.** Cameron said each setup adapted with a few hours of examples. In the arm demo, the model interpreted “turn the lamp on” as first plugging it in, then pressing the button. A separate demo showed a humanoid performing dexterous tasks. No repeat-run success or intervention rates were supplied. [46:10]
- **Driving example.** Cameron said one researcher and 25 hours of driving examples were enough to adapt Odyssey 3 to autonomous driving on streets in India, including avoiding cows. He did not provide mileage, intervention rates, or evidence of a commercial driving deployment. [47:13]
- **AWS and Annapurna Labs engineering collaboration.** Cameron said the teams wrote custom Trainium 3 kernels and sustained more than 85% of peak chip compute in the model’s most demanding parts. He credited Trainium 3 with 3.5× performance per dollar, without naming the comparison system in the transcript. [48:18]

### Closed-loop software and AWS data center networking

- **Closed-loop architecture.** McCarthy contrasted recipe-style software with systems that measure the current state, act on intent, and use feedback to correct course. His example was a Las Vegas–Dublin autopilot that corrects for wind rather than simply pointing at Dublin once. For agents, he said the resulting flow of context increases demands on networks and storage. [52:09]
- **Resilient Network Graphs.** AWS’s next-generation design connects routers and switches densely with controlled randomness rather than relying on a conventional tree. McCarthy cited 500 simulation years to tune the design. In the same physical footprint, AWS reported 33% higher throughput with 69% fewer routers, 27% lower costs, and 40% lower power consumption. No customer rollout schedule was stated. [56:17]
- **Shuffle Box.** The optical device encodes the network’s intended randomness in its fiber and connector layout. It is entirely passive and uses no power; AWS did not present it as a separately purchasable product. [57:23]
- **Spraypoint.** The routing protocol divides traffic at its source and spreads it across paths; downstream routers and switches repeat the process as they move traffic toward its destination. McCarthy said it works with Elastic Fabric Adapter, which splits large transfers into small units called flits, to avoid congestion. [58:30]

### EBS placement and Adaptive Volumes

- **Physalia.** The internal EBS metadata service stores which SSDs hold data. Rather than one shared database, it uses millions of small cells, each serving a limited number of EBS volumes and EC2 instances, with replicas across separate power and network boundaries to contain failures. [60:07]
- **Feedback-driven EBS placement.** An availability-zone placement service continually scans for utilization and capacity, then decides where to put new blocks or move existing ones. McCarthy cited more than 303 trillion I/O operations and more than 1.46 billion new volumes per day as the scale that makes fine-grained placement practical. [61:39]
- **EBS Adaptive Volumes: General Purpose.** McCarthy said “we now have” a General Purpose option that lets customers provision a volume but pay for what they use. The guest OS uses TRIM to signal unused blocks; EBS does not need to inspect customer data to infer which blocks are live. AWS did not specify a rate, regions, or a formal release label. [64:23]
- **EBS Adaptive Volumes: I/O Optimized.** McCarthy said “we now have” this second type as well. He did not give IOPS or throughput limits, rates, or how its billing differs from General Purpose. [64:53]

### Dependency protection and agent action checks

- **Project Package Hound.** Herzog said AWS’s internal service downloads every new version from the major package registries it monitors, runs it in a sandbox, and blocks malicious packages from internal repositories. AWS said it scans more than 40,000 versions per day, usually within five minutes of release; one case took 82 seconds. Since May, Herzog said, it had scanned 7 million versions and flagged nearly 8,000 as malicious. [66:30]
- **Malicious-endpoint protection.** Herzog said AWS uses the endpoints identified in Package Hound scans to protect customer workloads at no additional cost. She did not specify which services or traffic paths are covered. [67:31]
- **MadPot MCP honeypots.** AWS extended its isolated decoy fleet to resemble Model Context Protocol servers. Herzog described observing an attempt to put malicious instructions in tool descriptions, a technique known as tool poisoning. Her defensive point: a plausible tool name is not evidence that its instructions or the resulting action match the user’s intent. [68:35]
- **Security Threat Check for Amazon Bedrock Guardrails.** Herzog said AWS had “added” a check that inspects proposed agent actions for malicious commands, destinations identified by threat intelligence, and actions that may violate security principles. The application uses that result to enforce its own policy; the check does not make the enforcement decision for it. No formal release label, price, or region list was given. [71:44]

### Amazon Ergo and the economics of task completion

- **Measure the outcome, not the first attempt.** Wood argued that agent retries, tool calls, and verification change the trade-off between model quality and speed. A faster model can spend the saved time making another attempt, so the unit of comparison should be the completed task. He proposed putting an expiry date on assumptions and revisiting them, citing how much can change in three months. [72:46]
- **Amazon Ergo on Bedrock.** Wood described Ergo as a general-purpose model built for software engineering and agentic work and said it was “available on Bedrock today.” AWS reported roughly 400 output tokens per second on Bedrock. It is a 1.1-trillion-parameter mixture-of-experts model with about 55 billion parameters active per token; Wood said AWS co-designed it with Trainium, including a one-to-one mapping between model tensors and chip accelerators. [74:48]
- **Ergo turbo mode.** Wood cited up to 2,200 output tokens per second on Trainium 3 SR in turbo mode. He did not state whether turbo mode was available to every Bedrock customer, how it was priced, or under what load the number was measured. [74:48]
- **Ergo downloadable weights.** Wood said users could download the weights, run the model in their own applications, and fine-tune it. He thanked Hugging Face for hosting and said Ergo had been first on its trending model list when AWS updated the slides the previous night. The keynote did not state the license terms or hardware requirements. [78:55]
- **Ergo comparisons.** Wood said Ergo was about 50% faster and about 10% cheaper than open-weight models when running on Bedrock, and about 3.5× faster at one-tenth the cost of leading proprietary models in the task-level comparison. AWS did not name the models, give absolute prices, or disclose the tasks, scoring rules, and retry budgets behind those figures. [77:53]

## Speakers, Guests and Customers

- **Matt Wood, chief AI and technology officer, AWS.** Opened with the case for prototyping, described AWS’s capacity engineering and Amazon’s infrastructure goals, and closed with Ergo and an argument for measuring cost and time per completed task. His Ergo comparisons were AWS-reported, not customer production results. [00:48]
- **Ron, Trainium team, AWS (surname and title not stated).** Presented the Trainium 4 roadmap and Trainium 3 SR inference architecture. He reported that an internal circuit-tuning job went from months to just under a week and improved the circuit’s energy efficiency by 30%. [29:13]
- **Oliver Cameron, co-founder and CEO, Odyssey.** Presented Odyssey 3 demos and Trainium 3 optimization results. He said the company licensed Odyssey 3 to more than 10 physical AI companies in the previous two months; licensing is distinct from deployment or field reliability. [42:24]
- **Colm McCarthy, vice president and distinguished engineer, AWS.** Presented closed-loop architecture, the internal network design results, EBS placement, and General Purpose and I/O Optimized Adaptive Volumes. His same-footprint networking comparison included 33% more throughput and 69% fewer routers. [51:02]
- **Amy Herzog, chief information security officer, AWS.** Reported operational Package Hound scanning figures, described observations from isolated MadPot decoys, and introduced the Bedrock Guardrails check for proposed agent actions. [65:26]
- **Wingstop, AWS customer cited by Wood.** Started with an AWS mobile app and went on to build a smart kitchen that Wood said changed how the company handled its supply chain. No deployment or outcome metrics were given. [05:07]
- **NASA, AWS customer cited by Wood.** Started with streaming and later used AWS to orchestrate a Mars rover mission, according to Wood. No mission name, date, or measured result was given. [05:37]
- **Amazon.com, Prime Day operator.** Wood used its production architecture to explain forecasting and load prioritization. Ahead of the event, the team uses game days to find business-level failure thresholds; near those thresholds, it can shed checkout prefetching to protect the purchase path. [22:54]
- **Team Yellow, Road to re:Invent Hackathon winner.** Built a prototype that turned a day captured on a wearable into a family guessing game, with Bedrock as game master and Fire TV as the display. [08:15]

## Announcements

| Area / Product | Announcement | What it is | Status as stated | Why it matters and what to check |
| --- | --- | --- | --- | --- |
| Amazon / Community energy | Energy-efficiency upgrades [27:04] | Investments intended to benefit more than 30,000 homes and more than 300 schools and buildings. | Over the next five years, starting in the US | Ask which data center communities and buildings qualify. Funding per site and locations beyond the US were not stated. |
| Amazon / Electricity | Carbon-intensity goal [27:37] | A 65% reduction in the carbon intensity of electricity used across global operations, versus 2019. | Goal by 2030 | Track absolute emissions separately from intensity. No interim milestones or regional targets were stated. |
| Amazon / Workforce | Built Together investment [28:42] | More than $1 billion in additional funding for community work that includes job training and connections to free college degrees. | Over the next five years | Ask for eligible locations, programs, and enrollment criteria; those were not stated. |
| AWS silicon | Trainium 4 [31:53] | AWS claims 10× compute, 5× memory bandwidth, 2× memory capacity, and 2× NeuronLink bandwidth versus Trainium 3. One system supports more than 1,000 tightly connected chips. | “It will be available to you in the second half of next year.” | Worth planning a migration benchmark, not assuming a 10× job speedup. Prices, regions, and instance configurations were not stated. |
| Trainium 4 / Inference | Computed permutation trellis coding (CPDC, name unclear in transcript) [38:43] | Hardware quantization of up to 256 values at a time. AWS reported 98% effective precision at four bits and 3.5× KV-cache compression in its tests. | Built into Trainium 4; no separate release status stated | Test quality on your own models and long contexts. Separate pricing and supported software frameworks were not stated. |
| AWS silicon | Trainium 3 SR [40:48] | New Trainium family member serving thousands of output tokens per second across the models AWS showed. | Announced Tuesday; release status not stated | Ask which models and workloads produced the figures and how to access the system. Price and regions were not stated. |
| Odyssey / World models | Odyssey 3 [45:07] | Video-trained action-prediction model demonstrated on robots and a vehicle. Odyssey reported more than 10 licensees in two months. | Licensed to more than 10 companies; others being onboarded | Ask for deployment evidence, intervention rates, and the cost of adapting to new hardware. Pricing and general availability were not stated. |
| AWS networking | Resilient Network Graphs [56:17] | Densely interconnected design with controlled randomness; AWS reported 33% higher throughput with 69% fewer routers in the same footprint. | Described as AWS’s “next and latest generation”; rollout not stated | Ask which regions, clusters, or instance families use it. No customer pricing was stated. |
| AWS networking | Shuffle Box [57:23] | Passive hardware that encodes the desired interconnections in its fiber layout and uses no power. | Internal device; rollout not stated | Relevant as part of the network design, not as a separate purchase. No separate price or availability was stated. |
| AWS networking | Spraypoint [58:30] | Routing protocol that spreads traffic across paths and works with EFA to reduce congestion. | Described as part of the new network; rollout not stated | Ask whether EFA customers see gains under their own collective communication patterns. No separate price or availability was stated. |
| Amazon EBS | General Purpose Adaptive Volumes [64:23] | Guest OS TRIM signals let EBS bill for used storage instead of the whole provisioned volume. | “We now have”; no formal release label stated | Check guest OS and filesystem support, conversion from existing volumes, minimum charges, rates, and regions. AWS did not specify them. |
| Amazon EBS | I/O Optimized Adaptive Volumes [64:53] | A second Adaptive Volume type for I/O-oriented workloads. AWS did not quantify its performance. | “We now have”; no formal release label stated | Ask for IOPS, throughput, latency, and billing differences versus General Purpose. Rates and regions were not stated. |
| AWS security | MadPot MCP honeypots [68:35] | AWS decoys that resemble MCP servers and let researchers observe attempts to manipulate agent tool use. | AWS says it has MCP honeypots “today”; internal capability | Useful evidence for treating tool descriptions as untrusted. No separate customer product, price, or region rollout was stated. |
| Amazon Bedrock Guardrails | Security Threat Check [71:44] | Checks proposed agent actions for threats or policy concerns before the application decides whether to allow them. | “We added”; no formal release label stated | Check action coverage, latency, error and false-positive rates, and fail-open or fail-closed behavior. Pricing and regions were not stated. |
| Amazon Bedrock | Amazon Ergo [74:48] | General-purpose mixture-of-experts model with 1.1 trillion total parameters and about 55 billion active per token; AWS reported about 400 output tokens per second on Bedrock. | “Available on Bedrock today.” | Benchmark completed tasks against your incumbent. No exact token rates, regions, or quotas were stated. |
| Amazon Ergo / Inference | Turbo mode [74:48] | AWS reported up to 2,200 output tokens per second on Trainium 3 SR. | not stated | Confirm whether you can select it, what concurrency the number assumes, and whether it costs more. Access, pricing, and regions were not stated. |
| Amazon Ergo / Self-hosting | Downloadable weights [78:55] | Hugging Face hosts weights that users can download to run or fine-tune Ergo themselves. | “You can download the weights.” | Check license terms and serving hardware before comparing self-hosting with Bedrock; neither was specified. |

*Status is as stated in the video and has not been checked against published release notes.*

## What Was Missing or Unclear

- AWS did not name Ergo’s comparison models or give task success thresholds, workload mix, retry budgets, concurrency, or absolute prices. The reported 3.5× speed and one-tenth cost are not enough to reproduce the comparison.
- Trainium 4’s 10× compute claim was a chip comparison against Trainium 3, not a measured end-to-end speedup for a named model. Trainium 3 SR had no stated release timing in this keynote.
- Adaptive Volumes got no rate card, examples of which blocks count as billable, or explanation of how quickly a TRIM signal changes the bill. The two types were named without a performance comparison.
- Odyssey showed several embodiments and reported commercial licensing, but gave no success distribution, intervention rate, or safety results from licensees. The driving example’s 25 hours describe the adaptation data, not the amount of validation.
- The Resilient Network Graphs figures came from AWS, with the physical footprint held constant, but the workload and rollout scope were not provided. Customers cannot tell from the keynote whether their existing EFA workloads will see the gain.
- Security Threat Check was described as already added, but AWS did not say which actions it can inspect, how often it misses or incorrectly flags them, or how applications should behave if the check is unavailable.

## Key Takeaways

- **Run an Ergo task benchmark before changing models.** Give Ergo and your incumbent the same tasks, tools, and deadline. Record success rate, elapsed time, retries, tool charges, and cost per successful completion; compare standard and turbo separately if you can access both.
- **Pilot EBS Adaptive Volumes on a workload with real block churn.** Test whether the guest actually issues TRIM and whether deleting data changes billed usage before projecting savings across overprovisioned volumes.
- **Keep Trainium 4 out of near-term capacity assumptions.** Use the stated second-half window to prepare kernel, memory-bandwidth, and distributed-training tests. Evaluate the 10× compute claim against realized throughput per dollar on a complete job.
- **Test quantization against task quality, not just effective precision.** AWS’s 98% figure and 3.5× KV-cache result justify a test on long-context and high-concurrency traffic, but they do not tell you the error rate on your application.
- **Protect agent actions separately from model output.** Treat MCP tool metadata as untrusted, check whether proposed actions match the user’s intent, and define application-side enforcement before adding Security Threat Check to a production path.
- **Plan for rate of arrival and time to readiness.** Borrow Prime Day’s minute-by-minute forecasting and work backward from time to accept traffic. Use game days to identify the first optional work to shed before the purchase path or its equivalent misses its target.
- **For physical AI, ask for repeated trials on your hardware.** Odyssey’s few-hours adaptation examples are a reason to run a pilot, not a substitute for scoring failures, interventions, and recovery on your own embodiment.

## Questions to Follow Up

1. **For the Bedrock team:** Which models, tasks, tool costs, success criteria, and retry budgets produced Ergo’s 3.5× speed and one-tenth-cost comparison? Can we run the same evaluation in standard mode and turbo?
2. **For the EBS team:** What counts as a billable used block, how soon does TRIM affect the bill, and what are the price and performance differences between General Purpose and I/O Optimized?
3. **For the Trainium team:** What precision and workloads produced the 10× Trainium 4 compute comparison, and which instance configurations and regions are planned for the stated availability window?
4. **For the AWS networking team:** Which EFA clusters use Resilient Network Graphs and Spraypoint, and how do the throughput gains change during congestion or a link failure?
5. **For the Guardrails team:** What agent actions can Security Threat Check inspect, what latency does it add, and what result does an application get when the check times out or cannot classify an action?
6. **For Odyssey:** For each embodiment shown, how many runs were attempted, what counted as success, how often was human intervention needed, and what results have licensees reproduced?

## Notable Quotes

- “Embrace the prototype.” Matt Wood [06:41]
- “Our goal is to maximize the area under the line, not just maximize the ultimate capacity.” Matt Wood [13:01]
- “Agents start with context and intent.” Colm McCarthy [53:41]
- “And so what matters is whether the agent is successfully completing the task, not necessarily whether it got there on the first try.” Matt Wood [73:47]

---

## Podcast Script

**MIKE:** Welcome to Episode 26 of SlackCasts by PodSlacker — where AI does the watching so you can do the listening. If you want a richer experience with today's episode, visit PodSlacker dot com slash SlackCasts — you'll find a written summary, key frame moments from the video, and an interactive AI chat to explore the topic as deep as you like. Now let's get into it.

**MIKE:** Matt Wood, the chief AI and technology officer at Amazon Web Services, closed re:Invent twenty twenty-six with a tour of what AWS is engineering underneath its services. Ron from the Trainium team covered silicon, Odyssey chief executive Oliver Cameron brought the robotics demos, and AWS distinguished engineer Colm McCarthy and security chief Amy Herzog covered networking, storage, and agent security.

**JORDAN:** That's a lot of terrain, but Wood had one thread running through it: where you build shapes what you can afford to try. What did he say that would actually change how you'd evaluate a system?

**MIKE:** His strongest case was to measure cost and time per successful task, not per token. With Amazon Ergo, AWS argued that faster generation buys an agent time to verify its work or take another shot before a deadline.

**JORDAN:** That's worth testing even if you never switch to Ergo. AWS didn't identify the comparison models, so I'd take the measurement idea and leave the vendor ranking alone for now.

**MIKE:** Wood started by telling teams not to force every prototype into a production decision. He cited Wingstop going from an AWS mobile app to a smart kitchen that changed how it handled its supply chain, and NASA going from streaming to using AWS to orchestrate a Mars rover mission.

**JORDAN:** I buy the distinction between learning and shipping. But those Wingstop and NASA stories tell us where the teams ended up, not which early experiment changed their minds or what it cost to get there.

**MIKE:** The smaller example was Team Yellow, the Road to re:Invent Hackathon winner. They turned a day captured on a wearable into a family guessing game, with Amazon Bedrock as game master and Fire TV displaying the game and scoreboard.

**JORDAN:** That's a prototype, not a product launch. It answers a useful question about whether the wearable, Bedrock, and Fire TV can form a coherent experience, without pretending to answer whether someone wants to run it every night.

**MIKE:** Wood then applied the same small-release thinking to data centers. Instead of waiting to switch on a whole site, AWS releases rooms as they're ready, so it can reach the same eventual peak while giving customers more usable capacity along the way.

**JORDAN:** The area under the capacity curve is the right comparison there. A room that can take workloads months earlier has value even if the finished site doesn't have a single extra rack.

**MIKE:** To make those earlier releases possible, AWS front-loads land acquisition and other long-lead work. It builds servers and energy systems while sites are under construction, and Wood said about half of the electrical and mechanical work now happens in factories in parallel with the site build.

**JORDAN:** Moving half that work into factories takes it off the on-site sequence, but it doesn't erase the other dependencies. I'd want to know what's still on the critical path when the first room is ready for commissioning.

**MIKE:** Wood put a traditional build at about thirty months from lease signing to operation and said smaller releases get a site ready in about twelve months. AWS is trying to roughly halve that again with smaller modules, but he didn't say it had achieved that.

**JORDAN:** I'd keep the twelve-month figure and the next target separate in any capacity plan. I'd also ask how much capacity is usable at that first milestone, because site readiness isn't the same as having every room online.

**MIKE:** He showed a robot installing Trainium into a server chassis alongside Nitro and Graviton. Wood said robotic assembly lifts both servers built per hour and the first-pass success rate, but he didn't quantify either gain.

**JORDAN:** First-pass yield is the number I'd chase. If the robot saves assembly time but the same chassis still needs rework downstream, that doesn't buy AWS nearly as much time to service.

**MIKE:** Wood did quantify two other steps: Trainium Three installation ramps thirty percent faster than Trainium Two, and AWS reported a forty-four percent improvement in custom switchgear lead time, without giving the starting point. He also said that in a typical week in twenty twenty-six, AWS added more than twenty data center rooms, tens of thousands of AI accelerators, tens of thousands of servers, and hundreds of thousands of optical components.

**JORDAN:** That gives me a sense of the logistics, not a forecast for my account. The switchgear percentage has no baseline, and the room count doesn't tell me where a particular accelerator will be available.

**MIKE:** The next question was how much more work AWS can get from what it already installed. Wood credited efficiency work with increasing usable data center capacity by seven hundred fifty megawatts a year, which he compared with about one point seven times the Hoover Dam's annual output capacity, without breaking down the contribution of each change.

**JORDAN:** I'd read that as AWS's aggregate capacity claim, not as seven hundred fifty megawatts you can assign to a single fix. Did he give a cleaner number for any one mechanism?

**MIKE:** He attributed about fourteen percent more capacity from existing equipment to transformer-aware planning, which can reroute power dynamically, including when parts of the distribution system fail. He also put fleet power usage effectiveness at one point one four against an ideal of one, but the on-premises comparison percentage is garbled and he didn't identify the comparison fleet.

**JORDAN:** I'd keep the one point one four as AWS's reported fleet figure and drop the head-to-head comparison. And that fourteen percent is a claim about getting more out of installed equipment, not a promise that electricity consumption falls by fourteen percent.

**MIKE:** In Amazon Elastic Compute Cloud, or EC Two, Wood said roughly thirteen hundred instance types across millions of servers can yield ten to the eighteenth possible instance combinations per server. AWS uses a compact graph with AND and OR operators and stored configurations known to fit, and Wood reported a fifteen percent reduction in placement fragmentation.

**JORDAN:** The detail worth borrowing is that they don't search every combination for the theoretical best answer. Their graph steers them toward fits that avoid leaving a server with spare compute but too little memory for the next instance, or the reverse.

**MIKE:** Wood took that efficiency argument to Amazon dot com and Prime Day. The team forecasts how fast traffic is arriving minute by minute, then works backward from the measured mean time to start a server, configure it, test it, and have it accept traffic.

**JORDAN:** The endpoint there is accepting traffic, not getting a successful boot. For Prime Day, a peak estimate alone doesn't tell you when to start bringing servers up if demand rises faster than they become ready.

**MIKE:** Ahead of the event, Amazon runs dozens of game days past what it calls crush depth, where the business-level service goal starts failing even if the systems look healthy. Wood said only a couple thousand of roughly fifty-five thousand microservices are critical to buying, so near the limit Amazon can stop prefetching checkout assets and give those resources to the purchase path.

**JORDAN:** That's more useful than a generic instruction to shed load. Amazon identified something specific it can give up, checkout prefetching, and measured the point to do it against whether customers can still buy things.

**MIKE:** On data center communities, Wood said Amazon plans five years of energy-efficiency upgrades, starting in the United States. The aim is to benefit more than thirty thousand homes and more than three hundred schools and buildings.

**JORDAN:** Those are intended beneficiary counts, not completed upgrades. I'd ask which data center communities qualify, how much is funded per site, and what the plan is outside the United States.

**MIKE:** Amazon also set a goal to reduce the carbon intensity of electricity consumed across its global operations by sixty-five percent by twenty thirty, compared with twenty nineteen. Wood described that as fewer emissions per unit of electricity.

**JORDAN:** Which is not a sixty-five percent reduction in absolute emissions. I'd track those separately and ask for interim milestones and regional targets, neither of which Wood laid out.

**MIKE:** Wood said Amazon had contracted with more than seventy water replenishment projects worldwide and expects them to return more than eleven billion gallons annually to local communities. He also said Built Together would get more than one billion dollars in additional funding over five years for work including job training and connections to free college degrees.

**JORDAN:** For water, eleven billion gallons is an expectation, not a measured annual result from the keynote. For Built Together, I'd want eligible locations and enrollment criteria before treating that funding total as access to a particular program.

**MIKE:** Ron from the Trainium team opened with an internal circuit-tuning job that went from months to just under a week. Agents ran hundreds of experiments in parallel, formal methods rejected functionally incorrect designs, and electronic design automation tools simulated power and performance.

**JORDAN:** That's a useful example of a loop with a verifier that isn't just another model making a judgment call. And the reported thirty percent energy-efficiency gain belongs to one key circuit, not the entire chip.

**MIKE:** Ron linked that circuit work to Trainium Four's revised compute claim: ten times Trainium Three, up from the six times AWS had previously projected. He also claimed five times the memory bandwidth, twice the memory capacity, and twice the NeuronLink bandwidth, with more than a thousand tightly connected chips and built-in redundancy in one system.

**JORDAN:** A job with a lot of time in collectives or memory traffic won't necessarily move in lockstep with that ten-times compute number. What did he say about when you can actually get Trainium Four?

**MIKE:** He said it would be available in the second half of next year, meaning twenty twenty-seven in the context of this keynote. He also said Trainium performs microscaling quantization entirely in hardware rather than spending cycles on a software implementation, but AWS didn't isolate the gain from that feature.

**JORDAN:** That sounds like a roadmap window for benchmark prep, not capacity I'd put into a near-term plan. For microscaling, I'd want an end-to-end comparison at equivalent quality rather than assuming the hardware implementation determines job throughput.

**MIKE:** Ron's post-training example had inference workers generate attempts, a verifier score them, and a training cluster update the weights and send them back. In the kernel optimization example, each attempt got a runtime score, and Neuron Explorer provided instruction-level traces that could show where execution was leaving gaps.

**JORDAN:** Runtime tells you which attempt won, and the trace gives you something to act on in the next round. Ron said Neuron Explorer tracing doesn't slow execution, but I'd test that on my own kernels because he didn't give a benchmark for it.

**MIKE:** Ron said the post-training balance shifts as attempts get longer, because inference needs more of the chips. His case for using Trainium on both sides was that you can reassign capacity instead of fixing the training and inference split up front.

**JORDAN:** That's a utilization argument, not a claim that moving the chips is free. I'd measure how quickly I can resize each pool without leaving the verifier or the weight-update step waiting.

**MIKE:** For low-bit inference, Ron described a Trainium Four feature AWS called computed permutation trellis coding, though the exact name is unclear in the transcript. AWS says it quantizes up to two hundred fifty-six values together in hardware, supports one to six bits, and adds near-zero overhead to the compute engines.

**JORDAN:** Grouping values is the part that changes the encoding compared with rounding them independently. Since it's built into Trainium Four, I wouldn't treat it as a separately available feature, and AWS didn't say which software frameworks would expose it.

**MIKE:** At four bits, AWS reported seventy-eight percent effective precision with uniform quantization, eighty-four percent with non-uniform quantization, and ninety-eight percent with the new method. In its own testing it also reported three point five times key-value cache compression with practically no impact on model quality.

**JORDAN:** Ninety-eight percent effective precision isn't ninety-eight percent task accuracy. I'd replay long-context work at the concurrency I actually serve and see whether the cache savings hold up without hurting completions.

**MIKE:** Ron also revisited Trainium Three S R, which Peter had announced on Tuesday. AWS said it was fastest across the models shown, at thousands of output tokens per second, but the transcript doesn't identify the models or give a release status. In the architecture he described, Trainium processes prompts, Elastic Fabric Adapter passes work to Trainium Three S R for generation, and Graviton runs tool calls.

**JORDAN:** Splitting prompt processing, generation, and tool execution makes it especially important to ask what the tokens-per-second figure includes. I'd want the model list, end-to-end timing, and actual access terms before treating that Tuesday announcement as something I can deploy.

**MIKE:** Oliver Cameron, Odyssey's co-founder and chief executive, introduced Odyssey Three as a video-trained world model. Given the state of the world and a task, it predicts what may happen next and selects a physical action, and Cameron claimed leading performance on Physics I Q without giving a score.

**JORDAN:** I want to separate those two abilities. A good Physics I Q result would be relevant to predicting outcomes, but how often the robot actually completes a task is a different question.

**MIKE:** In the arm demo, the instruction to turn on a lamp led the robot to plug it in first and then press the button. Cameron also showed a humanoid doing dexterous tasks and said each setup adapted with just a few hours of examples.

**JORDAN:** The lamp is a good demo because it shows an unstated prerequisite. It doesn't tell me how often the arm seats the plug, how it recovers after a bad attempt, or whether a person had to step in on other runs.

**MIKE:** Cameron said one researcher used twenty-five hours of driving examples to adapt Odyssey Three to driving on streets in India, including avoiding cows. He also said Odyssey had licensed the model to more than ten physical AI companies in the previous two months, with others being onboarded, and gave no broader availability terms.

**JORDAN:** Twenty-five hours is the amount of adaptation data, not validation coverage. And the license count tells us there's commercial interest, not that any licensee has deployed the driving system or reproduced its behavior.

**MIKE:** On the compute side, Cameron said Odyssey worked with AWS and Annapurna Labs to write custom Trainium Three kernels. He reported sustaining more than eighty-five percent of peak chip compute in the model's most demanding parts and credited Trainium Three with three point five times the performance per dollar, without naming the comparison system.

**JORDAN:** I'd ask how much of that result travels with the hardware and how much depends on the custom kernel work. More than eighty-five percent of peak in those parts isn't a utilization figure for the entire workload.

**MIKE:** Colm McCarthy, AWS vice president and distinguished engineer, framed the next section around closed-loop software. His Las Vegas to Dublin autopilot measures drift from the wind and corrects course rather than pointing at Dublin once, and he said agents likewise keep moving context through networks and storage as they act on feedback.

**JORDAN:** The autopilot example works because there's a measurable error signal. With an agent I'd ask what tells it that it's off course, how often it checks, and what all that extra context costs to move and retain.

**MIKE:** McCarthy described Resilient Network Graphs as AWS's latest-generation design, with routers and switches densely connected using controlled randomness instead of a conventional tree. He cited five hundred simulation years of tuning, and AWS reported thirty-three percent higher throughput with sixty-nine percent fewer routers in the same physical footprint, alongside twenty-seven percent lower costs and forty percent lower power consumption.

**JORDAN:** Holding the footprint constant makes that comparison more concrete, but AWS didn't identify the traffic mix or give a customer rollout schedule. Those numbers don't tell me what my existing cluster will do during congestion.

**MIKE:** The Shuffle Box is how AWS turns that intended randomness into a repeatable physical layout. The fiber and connector arrangement encodes the interconnections in a passive box that draws no power, and AWS didn't present it as a separate product or give a rollout date.

**JORDAN:** The passive design makes sense because the Shuffle Box is setting the topology, not deciding where each transfer goes. Something else still has to choose how to spread traffic when a path is busy.

**MIKE:** That's Spraypoint, the routing protocol that splits traffic at the source and spreads it across paths, with downstream routers and switches repeating the process toward the destination. McCarthy said it works with Elastic Fabric Adapter, which divides large transfers into small units called flits, to avoid congestion. AWS didn't specify a rollout for Spraypoint either.

**JORDAN:** Then my question for networking is which Elastic Fabric Adapter clusters actually use both Spraypoint and Resilient Network Graphs. I'd want collective throughput under congestion and during a link failure, not just an aggregate throughput number from the keynote.

**MIKE:** On storage, McCarthy started with Physalia, the internal metadata service for Amazon Elastic Block Store, or E B S. It tracks which solid-state drives hold data using millions of small cells, each serving a limited number of volumes and instances, with replicas on separate power and network boundaries.

**JORDAN:** The point of those Physalia cells is to limit the blast radius, not just to shard a database. A cell problem can affect its own small group of resources without every other volume depending on that same metadata service instance.

**MIKE:** Within each availability zone, the E B S placement service continuously scans for utilization and available space, then decides where to put new blocks or move existing ones. McCarthy cited more than three hundred three trillion input and output operations and more than one point four six billion new volumes per day as the scale that makes fine-grained placement practical.

**JORDAN:** His useful distinction was between placing fixed shapes once and continuously moving smaller units as headroom changes. Those are AWS-reported fleet figures, though, not performance measurements for one volume.

**MIKE:** That brought him to General Purpose Adaptive Volumes. McCarthy said AWS now has an option where you provision a volume but pay for what you use, with the guest operating system sending TRIM signals to identify unused blocks so E B S doesn't have to inspect customer data. He gave no rate, regions, or formal release label.

**JORDAN:** Of the infrastructure announcements, that's the first one I'd try on a workload with real block churn, if I can get access. A file disappearing isn't the measurement I'd stop at: I'd verify that the operating system and filesystem issue TRIM and that billed usage actually drops.

**MIKE:** McCarthy said AWS now has Input and Output Optimized Adaptive Volumes too, again without a formal release label. He didn't give operations per second, throughput, latency, rates, regions, or how that type's billing differs from General Purpose.

**JORDAN:** I'd ask the E B S team what counts as a billable block, how soon TRIM changes the bill, and whether there's a minimum charge. I'd also ask whether existing volumes can convert and what price and performance difference earns the optimized type its name.

**MIKE:** Amy Herzog, the AWS chief information security officer, described Project Package Hound as an internal service that downloads every new version from the major registries it monitors and runs it in a sandbox. AWS says it scans more than forty thousand versions a day, usually within five minutes of release, and blocks malicious packages from its internal repositories.

**JORDAN:** The five-minute figure addresses a real exposure window for teams pulling fresh dependencies. I'd still distinguish coverage of the registries Package Hound monitors from coverage of every dependency a build can pick up.

**MIKE:** Herzog said one scan took eighty-two seconds and that since May the system had inspected seven million versions and flagged nearly eight thousand as malicious. She said AWS also uses the associated malicious endpoints to protect customer workloads at no additional cost, without naming which services or traffic paths are covered.

**JORDAN:** The package blocking and the customer endpoint protection are different controls. I wouldn't assume my traffic is covered just because the internal scan flagged a package and identified a destination.

**MIKE:** Herzog said AWS's isolated MadPot decoys now include servers that resemble Model Context Protocol servers. AWS researchers observed an attempt to put malicious instructions into tool descriptions, which she described as tool poisoning. MadPot is an internal capability, not a separate customer launch.

**JORDAN:** My takeaway is to treat Model Context Protocol tool metadata as untrusted. A plausible tool name doesn't establish that the proposed action matches what the user asked for.

**MIKE:** Herzog said AWS had added Security Threat Check to Amazon Bedrock Guardrails. It inspects proposed actions for malicious commands, destinations flagged by threat intelligence, and possible violations of security principles, but the application uses that result to enforce its own policy. She gave no formal release label, price, or region list.

**JORDAN:** That separation matters: Security Threat Check returns information, while your application decides whether the action can proceed. I'd ask what actions it can inspect, how much latency it adds, and what comes back on a timeout or when it can't classify an action.

**MIKE:** Wood returned with the argument that agents can plan, use tools, verify the result, and retry, so model quality on the first attempt isn't the whole story. He suggested putting expiry dates on operating assumptions and used three months as an example of how quickly they can age.

**JORDAN:** Faster generation helps if it buys another useful attempt before the deadline. If the verifier can't distinguish success from failure, or if the tool calls dominate elapsed time, that same token speed may buy very little.

**MIKE:** Wood said Amazon Ergo was available on Amazon Bedrock that day and reported about four hundred output tokens per second there. He described it as a general-purpose mixture-of-experts model for software engineering and agentic work, with one point one trillion total parameters and about fifty-five billion active per token. AWS co-designed it with Trainium, including a one-to-one mapping from model tensors to chip accelerators.

**JORDAN:** The fifty-five billion active parameters help explain the serving strategy, but they aren't the full model footprint if you're thinking about hosting it. And four hundred output tokens per second still doesn't tell me what happens across a full task with tools and retries.

**MIKE:** For turbo mode on Trainium Three S R, Wood cited up to two thousand two hundred output tokens per second. He didn't say who could select that mode, what load or concurrency the figure assumes, or how turbo is priced.

**JORDAN:** I'd keep turbo out of the standard Bedrock benchmark unless I can select it and verify what I'm being charged. An up-to figure for generation isn't a latency expectation at my concurrency.

**MIKE:** Wood said Ergo was about fifty percent faster and about ten percent cheaper than open-weight models when running on Bedrock. In AWS's task-level comparison with leading proprietary models, he claimed about three point five times the speed at one-tenth the cost.

**JORDAN:** That's the claim that would matter most to a buyer, and it's not reproducible from what we heard. AWS didn't name the models, tasks, success thresholds, tool costs, retry budgets, or absolute prices.

**MIKE:** Wood also said you can download Ergo's weights from Hugging Face, run them in your own application, and fine-tune the model. He said it was first on the trending list when AWS updated the slides the previous night, but didn't give licensing terms or serving hardware requirements.

**JORDAN:** Trending tells me people looked, not what it takes to serve a one point one trillion parameter model. I'd check the license and hardware requirements before comparing self-hosting with Bedrock, where the keynote also left exact rates, regions, and quotas unstated.

**MIKE:** It's worth sorting the field stories by what they actually establish. Wood cited Wingstop's mobile app and smart kitchen and NASA's streaming and Mars rover orchestration as operational customer examples, but he gave no Wingstop rollout or outcome metrics and no NASA mission name, date, or measured result.

**JORDAN:** So those are accounts of what customers did, not documented pilots or measured comparisons. Wingstop reportedly changed its supply chain and NASA reportedly used AWS for mission orchestration, but neither example tells a listener what result to budget for.

**MIKE:** Amazon dot com was the production architecture example: the Prime Day team uses game days as rehearsals and can shed checkout prefetching to protect purchasing. Team Yellow was the other end of the spectrum, a winning Bedrock and Fire TV hackathon prototype with no production launch attached.

**JORDAN:** I can borrow the Prime Day rehearsal method without knowing Amazon's exact checkout threshold. For Team Yellow, the result was a playable family guessing game, not evidence of reliability or demand outside the hackathon.

**MIKE:** The presenter results have their own boundaries. Ron's under-a-week circuit job was internal engineering, McCarthy's same-footprint network numbers were AWS's comparison, and Herzog's Package Hound counts describe an operating internal service. Cameron showed robot and vehicle demos alongside a licensing business, while Wood's Ergo comparison was AWS-reported, not a customer's production result.

**JORDAN:** That's why I'd press Odyssey for runs attempted, success criteria, intervention counts, and results licensees have reproduced for each embodiment. More than ten licensees is a commercial milestone, but it doesn't convert the lamp or driving demo into field validation.

**MIKE:** The gaps most likely to change an infrastructure decision are still open. Adaptive Volumes had no rate card or timing from TRIM to billing, Trainium Four had a second-half window without prices, regions, or instance configurations, and Trainium Three S R had no stated release timing.

**JORDAN:** Those aren't all the same kind of uncertainty. I'd check whether I can pilot General Purpose Adaptive Volumes now, ask the Trainium team what precision and workloads produced the ten-times compute figure, and keep Trainium Three S R out of a deployment plan until access is confirmed.

**MIKE:** And on the agent path, AWS left two things you can't infer from a feature name or a headline number. It didn't give Security Threat Check error rates or failure behavior, and it didn't say whether the three-point-five-times Ergo comparison was reproducible in both standard and turbo modes.

**JORDAN:** For Guardrails I'd test false positives, misses, latency, and the application's fail-open or fail-closed policy before production. For Ergo I'd ask Bedrock for the exact evaluation setup, including which tools and charges were counted, rather than trying to reverse-engineer it from the speed claim.

**MIKE:** My first practical test would be a General Purpose Adaptive Volume with representative creates and deletes, tracking provisioned space, TRIM, and billed usage. My planning takeaway is Prime Day's: forecast arrivals minute by minute, work backward from time to accept traffic, and rehearse what you can shed before the business goal fails.

**JORDAN:** My first model test would give Ergo and the incumbent the same tasks, tools, success criteria, retry budget, and deadline. I'd log completion rate, elapsed time, retries, tool charges, and cost per successful task, then compare standard and turbo separately if both are accessible.

**MIKE:** I'd also use the Trainium Four window to build a full-job benchmark for kernels, memory bandwidth, and distributed training, with throughput per dollar as the result. For its low-bit feature, I'd carry along long-context and high-concurrency quality tests rather than treating ninety-eight percent effective precision as the pass mark.

**JORDAN:** And if Odyssey Three is on your shortlist, run repeated trials on your own hardware and score failures, interventions, and recovery before you talk about deployment. That's where I'd land on Wood's task argument too: define what counts as success before you let any speed, price, or demo number decide for you.

**MIKE:** That's a wrap on today's SlackCast. Head over to PodSlacker dot com slash SlackCasts for the written summary, visual key moments, and an AI chat to dive even deeper into today's topic. Until next time — slack off smarter.

