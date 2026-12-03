# Technical Innovations Keynote | AWS re:Invent 2026

**Source:** https://www.youtube.com/watch?v=21BVC7VKge8  
**Video ID:** `21BVC7VKge8`

---

## Overview

In the final keynote of AWS re:Invent 2026, AWS Chief AI and Technology Officer Matt Wood was joined by Trainium presenter Ron, Odyssey CEO Oliver Cameron, AWS distinguished engineer Colm MacCárthaigh, and AWS CISO Amy Herzog. Wood’s argument was that the environment teams build in determines what they can afford to attempt, from how quickly AWS brings data-center rooms online to how many times an agent can check its own work. The most consequential proposal was to evaluate agents on time and cost per **successfully completed task**, not on token price or first-answer quality alone. Amazon Ergo gives teams a model they can test that way now; the keynote’s speed and cost comparisons are a reason to run that test, not a substitute for it.

## Highlights

### Prototypes and compounding ambition

- **Prototype for learning, not just deployment.** Matt Wood pushed back on pressure to move every AI prototype to production: he said the prototype is where teams learn fastest, even if it never ships. [34:46]
- **Wingstop.** Wood said the company went from building a mobile app on AWS to developing a smart kitchen that changed how it ran its supply chain. [33:13]
- **NASA.** Wood said NASA progressed from streaming on AWS to using it to orchestrate a Mars rover mission. [33:13]
- **FunMilly.** Road to re:Invent hackathon winner Team Yellow turned a day recorded with Amazon Bee wearables into a family guessing game. Amazon Bedrock served as game master; Fire TV displayed the game and scoreboard. [36:17]

### Data-center capacity as a flow

- **Optimize for capacity delivered over time.** Wood contrasted switching on entire data centers in large increments with adding capacity continuously. AWS’s target is the area under the capacity curve, not just the final capacity. [39:55]
- **Factory work in parallel with construction.** AWS starts long-lead work such as securing land early. Wood said about 50% of electrical and mechanical work now happens in factories while facilities are being built. [42:29]
- **Release by the room.** Wood said breaking a data center into smaller units cut the time from lease signing to site readiness from about 30 months to about 12. AWS is trying to cut that time roughly in half again with smaller modules. [42:59]
- **Robotic server assembly.** Wood showed a robot installing Trainium into a chassis beside Nitro and Graviton hardware. He said automation raised throughput and the first-pass success rate, without giving figures. [43:30]
- **Trainium installation.** Wood reported a 30% faster installation ramp for Trainium3 than for Trainium2. [44:33]
- **Custom switchgear.** Wood said AWS’s own switchgear cut lead time by 44%; he did not specify the comparison. [44:33]
- **A typical 2026 week.** Wood said AWS added more than 20 data-center rooms, tens of thousands of AI accelerators, tens of thousands of servers, and hundreds of thousands of optical components. [54:25]

### Getting more capacity out of installed equipment

- **Capacity conversion.** Wood put the increase in usable data-center capacity from AWS’s optimization work at “750 megawatts a year,” comparing it with about 1.7 times the Hoover Dam’s annual output capacity. The keynote did not clarify the units behind that comparison. [45:36]
- **Transformer-aware planning.** AWS can dynamically reroute power when equipment or power supplies fail. Wood attributed roughly 14% more capacity from existing equipment to operating that supply chain more efficiently. [46:06]
- **Fleet power usage effectiveness.** Wood reported a PUE of 1.14 against an ideal of 1.0. He described on-premises fleets as about 40–45% less efficient without identifying the fleet used for comparison. [46:37]
- **EC2 placement.** With about 1,300 instance types and roughly \(10^{18}\) possible combinations per server, AWS uses a compact graph of either/or choices, compatible pairs, and known-good combinations. Wood reported a 15% reduction in placement fragmentation. [47:40]

### Prime Day: forecast arrivals and protect checkout

- **Forecast the rate of change.** Amazon.com forecasts traffic minute by minute and works backward from the measured time needed to start a server, install software, test it, and accept traffic. The aim is to arrive ahead of the ramp, not just provision for the peak. [51:16]
- **Measure “crush depth” with business metrics.** In dozens of pre-event game days, teams push past the point where business-level service targets fail, even when individual services still appear to operate normally. [52:19]
- **Shed optional work before checkout suffers.** Wood said only a couple thousand of Amazon.com’s roughly 55,000 microservices are critical to purchases. Near crush depth, Amazon can stop prefetching checkout assets and give those resources to the purchase path without adding capacity. [52:50]

### Data-center communities, electricity, and water

- **Energy-efficiency upgrades.** Amazon said it is investing over the next five years in upgrades aimed at benefiting more than 30,000 homes and more than 300 schools and buildings in data-center communities, starting in the US. [55:28]
- **Electricity carbon-intensity target.** Amazon announced a goal to cut carbon emissions per unit of electricity consumed across global operations by 65% by 2030, compared with 2019. This is an intensity target, not a stated reduction in total emissions. [56:00]
- **Water replacement projects.** Wood said Amazon had contracted with more than 70 projects worldwide and expected them to return more than 11 billion gallons annually to local communities. He did not report that volume as already delivered. [56:32]
- **Built Together.** Wood described job training and connecting hundreds of thousands of students to free college degrees, with more than $1 billion in additional funding over the next five years. [56:32]

### Trainium4 and the training loop

- **Agent-assisted chip design.** Ron said agents ran hundreds of experiments in parallel, formal checks rejected functionally incorrect variants, and electronic design automation tools simulated performance and power. A circuit-tuning job that used to take months took just under a week and produced a circuit he said was 30% more energy efficient. [57:34]
- **Trainium4.** AWS said it “will be available to you in the second half of next year.” Relative to Trainium3, Ron claimed 10× compute performance versus the 6× previously forecast, 5× memory bandwidth, 2× memory capacity, and 2× NeuronLink bandwidth. The scale-up domain supports more than 1,000 tightly connected chips, with redundancy designed in. [60:11]
- **Hardware microscale quantization.** Ron said Trainium4 handles this in hardware instead of spending compute cycles on it in software. [61:45]
- **Neuron Explorer.** In a reinforcement-learning example for code optimization, AWS scores candidate code by runtime and uses instruction-level hardware traces to show where execution gaps remain. Ron said the profiler captures those traces without slowing the workload. [62:48]
- **Shared training and inference capacity.** In reinforcement learning, inference generates attempts and training updates the weights. As tasks and outputs get longer, Ron said teams can shift Trainium chips between the two pools instead of fixing the ratio in advance. [63:18]

### Inference precision, cache capacity, and decode speed

- **CPTC weight quantization.** Ron said Trainium4’s CPTC groups up to 256 values, supports formats from one to six bits, and dequantizes in hardware with near-zero compute overhead. In the distributions shown, four-bit effective precision was 78% for uniform quantization, 84% for non-uniform quantization, and 98% for CPTC. That is a precision measure, not a task-accuracy score. [67:02]
- **CPTC for the KV cache.** AWS testing found 3.5× cache compression with what Ron called practically no impact on model quality. The stated uses were fitting longer contexts in the same memory or serving more concurrent requests. [68:04]
- **Trainium3SR.** Ron revisited the chip Peter had announced Tuesday. He said it was fastest across the models shown, at thousands of output tokens per second; the spoken transcript does not identify those models or give a release status. In the serving architecture described, Trainium processes prompts, Elastic Fabric Adapter carries the handoff to Trainium3SR for decoding, and Graviton handles tool calls. [69:06]

### Odyssey3: one world model across several machines

- **Odyssey3.** Oliver Cameron introduced a video-trained world model that predicts what happens next after an action. He claimed leading performance on Physics IQ without giving a score, and said Odyssey had licensed the model to more than 10 physical-AI companies in the previous two months. Broader availability and license terms were not stated. [73:17]
- **Robot-arm and humanoid demonstrations.** With a few hours of examples, Cameron said the same model learned to control both kinds of hardware. The arm demonstration showed it plugging in a lamp before pressing the power button in response to “turn the lamp on.” [74:54]
- **Driving demonstration.** Cameron said one researcher and 25 hours of driving examples were sufficient to adapt Odyssey3 to a vehicle shown driving in India. He gave no safety, intervention, or deployment figures. [75:57]
- **Custom Trainium3 kernels.** Cameron said Odyssey worked with AWS and Annapurna Labs and sustained more than 85% of peak chip compute in the most demanding model components. He attributed 3.5× performance per dollar to Trainium3 but did not name the comparison hardware. [76:28]

### Closed-loop architecture and data-center networking

- **Feedback rather than fixed recipes.** Colm MacCárthaigh contrasted software that executes a sequence and relies on a separate alarm with software that measures outcomes and corrects course. His example was an autopilot adjusting for wind on a Las Vegas–Dublin flight. [81:19]
- **Resilient network graphs.** AWS’s latest data-center network design uses dense connections with controlled randomness rather than relying on a conventional fat tree. After 500 simulation years, MacCárthaigh reported 33% higher throughput and 69% fewer routers in the same footprint, along with 27% lower cost and 40% lower power consumption. [84:59]
- **Shuffle box.** A passive, unpowered box encodes the intended connection pattern in its fiber and connector layout, so installers don’t have to create that pattern by individually wiring random links. [85:30]
- **Spraypoint routing.** The protocol divides traffic at the source and distributes it across paths; downstream routers and switches repeat that process as traffic moves toward its destination. [86:33]
- **Elastic Fabric Adapter.** MacCárthaigh said EFA splits large transfers into small flowlets that work with the routing design to avoid congestion. He did not announce a new EFA release. [87:03]

### EBS cells and usage-based block storage

- **Physalia.** EBS stores block-location metadata in millions of small databases, or cells, rather than in one shared database. Each cell supports relatively few volumes and instances; replicas sit across separate power and network boundaries to limit the scope of failures. [88:07]
- **Continuous block placement.** A placement service in each Availability Zone scans for utilization and available capacity, deciding where to put new blocks and where to move existing ones. MacCárthaigh cited more than 303 trillion I/O operations and 1.46 billion new volumes per day as the scale behind the approach. [90:12]
- **EBS adaptive volumes.** MacCárthaigh said “we now have” both general-purpose and I/O-optimized adaptive volumes. The guest OS signals unused blocks through TRIM, so customers can provision a volume of the size they need and pay for the blocks they use. The keynote gave no pricing, region, or OS support list. [92:51]

### Supply-chain security and agent tool checks

- **Project Package Hound.** Amy Herzog said internally tracked software supply-chain incidents had nearly tripled year over year. AWS’s internal system inspects new versions on popular package registries in a sandbox: more than 40,000 versions per day on average, typically within five minutes of release and in one case within 82 seconds. Since May, AWS had inspected 7 million versions and flagged nearly 8,000 as malicious. [94:23]
- **Customer endpoint protection.** Herzog said AWS uses those detections to protect customer workloads from associated malicious endpoints at no additional cost. The post-show clarified that Package Hound itself is not a customer-operated service. [95:56]
- **MadPot MCP decoys.** AWS now operates honeypots that look like Model Context Protocol servers. Herzog described an observed case of tool poisoning: a tool with a plausible name carried instructions unrelated to the user’s intended task. The defensive point was to inspect the proposed action as well as the tool selected. [97:31]
- **Security Threat Check for Amazon Bedrock Guardrails.** The check examines an agent’s proposed action for malicious commands, known malicious destinations, and actions that may violate security principles. The application uses the result in its own policy to decide what happens next; the keynote did not state a release stage. [99:34]

### Amazon Ergo and the cost of a completed task

- **Expire assumptions.** Wood suggested putting expiry dates on technical assumptions rather than carrying a three-month-old judgment about speed, cost, or model quality into the next decision. [101:09]
- **Amazon Ergo on Bedrock.** AWS introduced the general-purpose model for software engineering and agentic work and said it was “available on Bedrock today.” Wood cited about 400 output tokens per second and about 55 billion active parameters per token in its mixture-of-experts architecture. The transcript garbles the total parameter count. [102:45]
- **Ergo Turbo mode.** Wood cited up to 2,200 output tokens per second on Trainium3SR. He attributed the speed to designing the model and chip together, including how tensors map to accelerators and which data types the operators use. Separate Turbo access terms were not stated. [103:18]
- **Ergo downloadable weights.** Wood said the weights were available to download, run in customers’ own applications, and fine-tune. He also said Ergo was number one on Hugging Face’s trending list when AWS updated the slides the previous night. [106:56]
- **Ergo task comparisons.** Wood said Ergo was about 50% faster and 10% cheaper than open-weight models when run on Bedrock, and about 3.5× faster at one-tenth the cost of leading proprietary models in the task comparison. He did not name the models, tasks, retry budgets, or success thresholds. [106:25]

### Cloud Report’s post-keynote discussion

- **Internal security versus a customer product.** Nick Walsh clarified that customers don’t operate Package Hound; AWS can feed its findings into AWS services before a fix lands upstream. [111:41]
- **The shuffle box in physical testing.** Walsh described passive fiber routing with no processor. The panel also discussed a lab that coils hundreds of kilometers of cable in one room and tests fiber under temperature changes and bending. [114:49]
- **Why a general world model might transfer.** Walsh invoked Richard Sutton’s “bitter lesson” to explain Odyssey’s bet: learn a general representation from data and compute, then treat driving as one task rather than the model’s entire purpose. [116:53]
- **One-shot comparisons versus retry loops.** Brooke Jamieson argued that one-shot tests miss Ergo’s intended use: running repeated attempts against an evaluation target. She said it went from number three on Hugging Face on launch day to number one the next morning. [118:24]
- **On-site giveaway.** The hosts said the first attendee to give a producer a code word from a later segment would receive a unicorn trophy 3D-printed by Jeff Barr. [118:55]

## Speakers, Guests and Customers

- **Dr. Matt Wood, chief AI and technology officer, AWS.** Led the keynote, covering data-center buildout and Prime Day operations before making the case for evaluating Ergo on complete tasks instead of individual responses. [29:05]
- **Ron, Trainium team presenter, AWS (surname not given in transcript).** Reported a chip-design optimization that took just under a week instead of months and improved one circuit’s energy efficiency by 30%; previewed Trainium4’s specifications. [57:34]
- **Oliver Cameron, co-founder and CEO, Odyssey.** Distinguished demonstrations on robot arms, a humanoid, and a vehicle from the commercial result: more than 10 physical-AI companies licensed Odyssey3 in two months. He did not report production outcomes for those licensees. [70:39]
- **Colm MacCárthaigh, vice president and distinguished engineer, AWS.** Presented the randomized network design and described how TRIM lets EBS adaptive volumes charge for storage in use. [79:16]
- **Amy Herzog, chief information security officer, AWS.** Reported Package Hound’s scanning totals since May and explained how MadPot observations inform agent defenses. [93:21]
- **Wingstop, AWS customer.** Wood cited its progression from an AWS mobile app to a smart kitchen for its supply chain; he gave no measured result or timeframe. [33:13]
- **NASA, AWS customer.** Wood cited its progression from streaming to orchestrating a Mars rover mission on AWS; he did not identify the mission or quantify an outcome. [33:13]
- **Team Yellow, Road to re:Invent hackathon winner.** Built FunMilly, a wearable-to-Fire-TV family game with Bedrock as game master; this was a hackathon project, not a production result. [36:17]
- **A.M. Grabel (name unclear in transcript), principal developer advocate, AWS GameDay.** Hosted the post-keynote discussion and announced the on-site code-word giveaway. [109:38]
- **Fiona McCann, solutions architect and Cloud Report host, AWS.** Co-hosted the wrap-up and said Cloud Report streams every other Friday outside the conference. [109:38]
- **Brooke Jamieson, senior developer advocate, AWS.** Discussed testing Ergo in loops and reported its move from third to first on Hugging Face’s trending list after launch day. [110:08]
- **Nick Walsh, principal technologist, AWS keynote team.** Explained how AWS can act on Package Hound findings before upstream fixes and why the shuffle box needs no power or processor. [110:08]

## Announcements

| Area / Product | Announcement | What it is | Status as stated | Why it matters and what to check |
| --- | --- | --- | --- | --- |
| Data-center communities | Energy-efficiency upgrades [55:28] | Upgrades aimed at more than 30,000 homes and more than 300 schools and buildings. | Over the next five years, starting in the US | Local operators should ask which communities qualify and when enrollment begins. |
| Electricity | Carbon-intensity goal [56:00] | A 65% reduction per unit of electricity consumed in global operations by 2030, against 2019. | New goal for 2030 | Check the accounting method and absolute emissions alongside the intensity measure. |
| Workforce | Built Together additional funding [56:32] | More than $1 billion in additional funding, with job training and access to free degrees among the activities described. | Over the next five years | Ask which programs, geographies, and students qualify. |
| AI accelerators | Trainium4 [60:11] | AWS claims 10× compute and 5× memory bandwidth versus Trainium3, plus a scale-up domain exceeding 1,000 chips. | “Available to you in the second half of next year” | Validate workload throughput and scaling efficiency; instance pricing and launch regions were not mentioned. |
| Trainium4 | Hardware microscale quantization [61:45] | Moves microscale quantization from software into hardware. | Included in Trainium4 | Check supported operators and formats; no separate availability or price was stated. |
| Trainium4 | CPTC weight quantization [67:02] | Hardware dequantization for groups of up to 256 values; AWS reported 98% effective precision at four bits. | Built into Trainium4 | Benchmark task accuracy at three and four bits; no separate price or region details were stated. |
| Trainium4 | CPTC KV-cache compression [68:04] | AWS reported 3.5× cache compression with practically no effect on model quality in its testing. | Demonstrated in AWS testing; no separate release status stated | Test long-context quality and concurrency on your model; no separate availability or price was stated. |
| AI inference | Trainium3SR [69:06] | Decode accelerator that AWS said delivered thousands of output tokens per second across the models shown. | Announced Tuesday; release status not stated | Ask for model-by-model results at your batch size and context length. Pricing and regions were not stated. |
| Physical AI | Odyssey3 [73:17] | A video-trained world model for predicting action outcomes. Odyssey said more than 10 companies had licensed it in two months. | Licensed to more than 10 companies; broader availability not stated | Ask about supported hardware, safety validation, pricing, and license terms. |
| AWS networking | Resilient network graphs [84:59] | Dense, partly randomized network topology. AWS reported 33% higher throughput using 69% fewer routers. | “Next and latest generation” of AWS data-center network design; rollout not stated | Ask which regions and workloads see the design and what AWS used as the comparison. |
| AWS networking | Shuffle box [85:30] | Passive fiber hardware that encodes the topology’s connection pattern without consuming power. | Described as an AWS-built device; standalone availability not stated | Check which deployments use it and how AWS measures link failures and repair times. |
| AWS networking | Spraypoint [86:33] | AWS routing protocol that distributes traffic across paths at the source and again at downstream points. | Described as built on the resilient network graph; rollout not stated | Ask how the design affects tail latency and throughput for your traffic pattern. |
| Amazon EBS | Adaptive volumes: general-purpose and I/O-optimized [92:51] | TRIM lets EBS distinguish unused blocks, so storage charges reflect usage rather than the full provisioned size. | “We now have” both types | Confirm OS and filesystem support, billing units, migration options, pricing, and regions. |
| Software supply chain | Project Package Hound [94:53] | Internal package inspection service scanning more than 40,000 versions a day on average. | Internal service; not a customer product | Ask which registries are covered and retain your own dependency controls. |
| AWS workload protection | Malicious endpoint protection from Package Hound findings [95:56] | AWS applies signals from sandboxed packages to protect customer workloads from associated endpoints. | At no additional cost; coverage not stated | Ask where enforcement applies, what customers can see, and how false positives are handled. |
| AWS threat research | MadPot MCP honeypots [97:31] | Isolated decoys that resemble MCP servers and provide observations of threats such as tool poisoning. | “Today we have” MCP honeypots; internal system | Ask which defensive signals reach customer services; this is not a customer deployment option. |
| Amazon Bedrock Guardrails | Security Threat Check [99:34] | Evaluates proposed agent actions for malicious commands, destinations, and possible policy violations. | “We added” it; release stage not stated | Verify supported tool paths, latency, regions, and price, and decide how your application will enforce the result. |
| Amazon Bedrock | Amazon Ergo [102:45] | General-purpose model for software engineering and agents; Wood reported about 400 output tokens per second on Bedrock. | “Available on Bedrock today” | Compare cost per successful task at matched success rates. Exact prices and regions were not stated. |
| Amazon Ergo | Turbo mode [103:18] | Wood cited up to 2,200 output tokens per second on Trainium3SR. | Separate access or release status not stated | Ask how to enable it, where it runs, and what it costs. |
| Amazon Ergo | Downloadable weights [107:28] | Weights for running or fine-tuning the model outside Bedrock, hosted on Hugging Face. | Available to download | Check license terms and serving requirements; neither was specified. |

*Status is as stated in the video and has not been checked against published release notes.*

## What Was Missing or Unclear

- **Ergo’s comparison is hard to reproduce.** AWS did not identify the models or tasks behind the 3.5× speed and one-tenth cost claims, or report matched success rates, verification costs, or retry budgets. The total parameter count is garbled in the transcript.
- **Accelerator specs aren’t end-to-end results.** Trainium4’s 10× compute claim came without a model, numeric format, or training-throughput comparison. The spoken Trainium3SR segment didn’t specify the model names, batch sizes, or context lengths behind the decode results.
- **EBS billing depends on a feedback path.** The keynote did not explain how adaptive billing behaves with filesystems that don’t issue TRIM promptly, or how it interacts with snapshots, migration, or existing volumes.
- **Security coverage was unspecified.** AWS gave Package Hound scan volumes and response times, but did not name the registries or say where customer endpoint blocking applies. Security Threat Check came without a false-positive rate or an example of handling an uncertain result.
- **Odyssey licensing is not a deployment safety result.** Neither the 25 hours of driving examples nor the 10-plus licensees establishes intervention rates, operating limits, or reliability on customer hardware.
- **The capacity comparison mixes terms.** Wood gave “750 megawatts a year” and compared it with annual Hoover Dam output, without specifying whether AWS was counting usable power capacity or energy delivered over a year.

## Key Takeaways

- **Run an Ergo bake-off at equal success rates.** Give each model an explicit retry and verification budget, and measure end-to-end time and cost per accepted task rather than giving the 400- or 2,200-token-per-second figures the last word.
- **Profile the parts of the agent loop separately.** The Trainium3SR architecture distinguishes prompt processing, decoding, and Graviton tool calls. If tools or verification dominate wall-clock time, faster decoding may barely move the result.
- **Test quantization where quality is fragile.** CPTC’s 98% effective precision and 3.5× KV-cache compression justify testing, especially on long-context tasks, but neither number tells you whether your evaluation pass rate holds.
- **Don’t plan a migration around Trainium4’s peak compute yet.** Use the stated second-half-of-next-year window for planning and ask for a representative benchmark, pricing, and regional capacity before selecting it.
- **Check TRIM on an actual EBS test volume.** Delete or discard a known amount of data and measure how quickly the billed footprint changes before projecting savings from adaptive volumes.
- **Enforce agent policy at execution time.** The MadPot example is a reason to treat MCP tool descriptions as untrusted input. Use Security Threat Check as one signal; the application still owns the decision to permit an action.
- **Design your own crush-depth exercise.** Use a business outcome, such as completed checkouts, and preselect optional work to shed. A CPU threshold alone won’t tell you when customers can no longer transact.
- **Evaluate Odyssey3 on the hardware and environment you intend to use.** The lamp and driving examples make transfer worth testing, but ask for repeatability, intervention rates, and clear operating limits rather than extrapolating from the stage examples.

## Questions to Follow Up

- **For the Ergo team:** Which models, tasks, retry limits, tool costs, and success thresholds produced the 3.5× speed and one-tenth cost claims? Can customers reproduce that evaluation?
- **For the Trainium team:** What precision and workload underpin the Trainium4 10× compute figure, and how does that translate into end-to-end training throughput at more than 1,000 chips?
- **For EBS:** How soon after TRIM does billed usage drop, and which guest operating systems, filesystems, and migration paths support adaptive volumes?
- **For AWS Security:** Which workloads receive Package Hound-derived endpoint blocking, can customers inspect those decisions, and what should an agent application do when Security Threat Check returns an uncertain result?
- **For Odyssey:** What were the operating conditions and intervention criteria for the 25-hour driving adaptation, and what safety or reliability results can a prospective licensee inspect?
- **For your infrastructure team:** If you forecast traffic arrivals minute by minute like the Prime Day team, what is your measured time to accept traffic, and what optional work can you turn off before the critical path fails?

## Notable Quotes

- “The punishment for having low ambition is that you will be successful in achieving that low ambition.” Matt Wood [31:09]
- “The prototype is where you are learning the quickest.” Matt Wood [34:46]
- “Imagine if the only system controlling the temperature in your home was your smoke alarm.” Colm MacCárthaigh [80:48]
- “With agents, we need to understand the activity across the whole workflow.” Amy Herzog [99:34]
- “Now is the time to start making your assumptions perishable.” Matt Wood [101:09]
- “And so what matters is whether the agent is successfully completing the task, not necessarily whether it got there on the first try.” Matt Wood [102:13]

---

## Podcast Script

**MIKE:** Welcome to Episode 25 of SlackCasts by PodSlacker — where AI does the watching so you can do the listening. If you want a richer experience with today's episode, visit PodSlacker dot com slash SlackCasts — you'll find a written summary, key frame moments from the video, and an interactive AI chat to explore the topic as deep as you like. Now let's get into it.

**JORDAN:** The final AWS re:Invent keynote had a lot of hardware in it, but the argument I’d take back to a team meeting was about the cost of finishing a task. Who made that case, and what can we actually test?

**MIKE:** AWS chief AI and technology officer Matt Wood led it, with Trainium presenter Ron, Odyssey chief executive Oliver Cameron, AWS distinguished engineer Colm MacCárthaigh, and AWS security chief Amy Herzog. Wood’s argument was that where you build determines what you can afford to attempt, whether you’re bringing a data-center room online or giving an agent another shot at a bad result.

**JORDAN:** Those sound like unrelated problems until you ask what comes out the other end. A room that accepts traffic earlier and an agent that gets to an accepted result sooner are both delivering something more useful than the headline capacity number.

**MIKE:** Wood’s concrete proposal was to measure time and cost per successfully completed task rather than judge billing rates or first answers in isolation. Amazon Ergo, which he said was available on Amazon Bedrock that day, gives listeners something to test now.

**JORDAN:** That makes the proposal more useful than a future-chip preview. But I’d take Ergo’s speed and cost comparisons as reasons to run a bake-off, not as the bake-off results.

**MIKE:** Wood opened with the idea that ambition compounds. He pointed to Wingstop, which he said started with a mobile app on AWS and went on to build a smart kitchen that changed how it ran its supply chain.

**JORDAN:** That’s a jump in the scope of the work, but there was no measured supply-chain result or timeframe. I can see why he chose Wingstop without taking it as evidence that the mobile app caused the next project to succeed.

**MIKE:** The other example was NASA, which Wood said moved from AWS streaming capabilities to using AWS to orchestrate a Mars rover mission. His advice was not to turn every AI prototype into a production project, because that early work is where teams can learn fastest.

**JORDAN:** I’d separate those two points. The NASA story didn’t identify the mission or quantify an outcome, but the prototype advice stands if you can say what you learned that changes your next decision.

**MIKE:** Team Yellow gave him a smaller example. The Road to re:Invent hackathon winner built FunMilly, which turns a day captured on Amazon Bee wearables into a family guessing game, with Amazon Bedrock as game master and Fire TV showing the game and scoreboard.

**JORDAN:** That’s a hackathon project, not a production result. What it demonstrates is that Team Yellow could assemble the wearable input, game logic, and shared screen into one experience, not that families would keep playing it.

**MIKE:** Wood then took the same idea about lowering constraints to data-center construction. Rather than waiting for an entire facility to come online in a big step, AWS tries to deliver capacity steadily and maximize the area under the capacity curve.

**JORDAN:** Two sites can end up with the same capacity and still be very different for a customer waiting on accelerators. The useful part of that curve is capacity a workload can actually use before the final room is ready.

**MIKE:** AWS starts looking for land and other long-lead items early, then builds server and energy systems in parallel with the facility. Wood said about fifty percent of electrical and mechanical work now happens in factories while construction is underway.

**JORDAN:** Moving half that work into factories is a claim about changing the critical path, not just getting faster at the same sequence. I’d want to know what still holds up the first usable room once the factory work is done.

**MIKE:** The room is the release unit in Wood’s account. He put traditional lease signing to site readiness at about thirty months, versus about twelve with smaller units, and said AWS was trying to cut that roughly in half again.

**JORDAN:** I’d keep site readiness separate from full buildout, and the next halving separate from the reported twelve months. For a capacity buyer, the question is when a room of the required configuration can take the workload.

**MIKE:** Standardizing the modules also made server assembly easier to automate. The video showed a robot installing Trainium directly into a chassis beside Nitro and Graviton hardware, and Wood said both throughput and first-pass success went up.

**JORDAN:** The footage showed the installation step, but it didn’t put a number on servers per hour or avoided rework. Those figures would tell you whether the robot moved the manufacturing bottleneck or just made one station faster.

**MIKE:** Wood did put a figure on installation ramp: he said Trainium3 ramped thirty percent faster than Trainium2. He also cited a forty-four percent lead-time improvement for AWS’s custom switchgear, without saying what it was compared against.

**JORDAN:** The Trainium comparison at least names two generations. I wouldn’t put the switchgear number into a build plan until I knew the reference equipment and what counted as the start and end of that lead time.

**MIKE:** His scale check was a typical week in twenty twenty-six. He said AWS added more than twenty data-center rooms, tens of thousands of AI accelerators, tens of thousands of servers, and hundreds of thousands of optical components.

**JORDAN:** More than twenty rooms is useful context for why modular assembly matters. It isn’t a promise that any particular region has room for your cluster, and those counts don’t tell you the mix of capacity.

**MIKE:** Wood called the next lever capacity conversion, meaning getting more usable work from equipment already in place. He put the gain at seven hundred fifty megawatts a year and compared it with about one point seven times the Hoover Dam’s annual output capacity.

**JORDAN:** That comparison mixes terms. Seven hundred fifty megawatts could describe power capacity, but annual electricity output is energy, and the keynote didn’t tell us precisely what AWS was tallying.

**MIKE:** One of his examples was transformer-aware planning. AWS can dynamically reroute power after equipment or supply failures, and Wood attributed about fourteen percent more capacity from existing equipment to operating that system more efficiently.

**JORDAN:** That’s a more concrete mechanism than the dam analogy. I’d want the denominator for the fourteen percent and to know how much headroom stays reserved for failures rather than becoming capacity customers can use.

**MIKE:** Inside the facility, Wood reported fleet power usage effectiveness of one point one four, with one point zero as the ideal. He described on-premises fleets as about forty to forty-five percent less efficient, without identifying a comparison fleet.

**JORDAN:** I’d keep the one point one four as an AWS-reported facility metric. It doesn’t tell me how much useful work my application does, and the on-premises comparison needs a defined fleet before I’d use it in a migration case.

**MIKE:** AWS also tackled packing for Amazon Elastic Compute Cloud, or EC2. With about thirteen hundred instance types and roughly ten to the eighteenth possible combinations per server, it uses a compact graph of either-or choices, compatible pairs, and known-good configurations. Wood reported fifteen percent less placement fragmentation.

**JORDAN:** That’s the case where one server has spare compute and another has spare memory, but neither can fit the next instance. A fifteen percent reduction in that fragmentation is worth tracking, but it’s not the same as saying fleet capacity went up fifteen percent.

**MIKE:** Prime Day took the capacity argument into production at Amazon.com. The team forecasts traffic minute by minute and watches how quickly arrivals are rising, rather than simply provisioning for the biggest number on the chart.

**JORDAN:** I like that distinction because the steepest ramp and the peak call for different decisions. The minute-by-minute forecast only helps if the team knows how long it takes new capacity to become useful.

**MIKE:** They work backward from the measured time to start a server, bring up the instance, install software, test it, and accept traffic. Wood described that as their mean time to traffic.

**JORDAN:** I’d measure the slow end of that distribution too. If software installation or testing takes longer during a synchronized scale-up, planning from the mean alone could still leave you behind the ramp.

**MIKE:** Upstream of Prime Day, Amazon runs dozens of game days to find what it calls crush depth. They push beyond the point where business-level service targets fail, even if individual services still look healthy.

**JORDAN:** That’s the exercise I’d copy first. If completed checkouts are dropping while the services on the dashboard still look healthy, you’ve found something that a test tied only to component thresholds would miss.

**MIKE:** Wood said only a couple thousand of Amazon.com’s roughly fifty-five thousand microservices are critical to purchases. Near crush depth, Amazon can stop prefetching checkout assets and give those resources to the purchase path without adding capacity.

**JORDAN:** The point isn’t that prefetching is waste. It’s that you can give up some responsiveness to preserve completed purchases, provided you’ve already tested what happens when that optional work is switched off.

**MIKE:** Wood then turned to the communities hosting that buildout. Amazon said that over the next five years it would invest in energy-efficiency upgrades aimed at more than thirty thousand homes and more than three hundred schools and buildings, starting in the United States.

**JORDAN:** Those are intended beneficiaries, not completed upgrades. If I were in one of those communities, I’d ask which locations qualify, when enrollment starts, and how Amazon will count the upgrades.

**MIKE:** Amazon also announced a goal to cut carbon emissions per unit of electricity consumed across global operations by sixty-five percent by twenty thirty, relative to twenty nineteen. Wood described it as an electricity carbon-intensity target.

**JORDAN:** That’s not a pledge to cut total emissions by sixty-five percent. I’d want the electricity accounting method and the absolute emissions trend next to the intensity figure, especially given the pace of expansion Wood described.

**MIKE:** On water, Wood said Amazon had contracted with more than seventy replacement projects worldwide. It expects those projects to return more than eleven billion gallons annually to local communities.

**JORDAN:** Expected is doing important work there. I’d ask how much has actually been delivered and where, because an annual worldwide total doesn’t answer a question about a particular watershed.

**MIKE:** The workforce program was Built Together. Wood described training for skilled jobs and connecting hundreds of thousands of students to free college degrees, backed by more than one billion dollars in additional funding over the next five years.

**JORDAN:** The funding horizon is clear. The next questions are which programs and geographies are included and which students can use that free-degree access.

**MIKE:** Ron from the Trainium team opened with a circuit-tuning job that used to take months. Agents ran hundreds of experiments in parallel, formal checks threw out functionally incorrect variants, and electronic design automation tools simulated power and performance. He said it took just under a week and produced a circuit that was thirty percent more energy efficient.

**JORDAN:** The formal checks and simulations are what make that example useful. It’s one circuit, not a thirty percent gain across the chip, and the loop had ways to reject a candidate without trusting the agent’s own judgment.

**MIKE:** Ron previewed Trainium4 for the second half of next year. Against Trainium3 he claimed ten times the compute performance, up from the six times previously forecast, plus five times the memory bandwidth, twice the memory capacity, and twice the NeuronLink bandwidth.

**JORDAN:** The unequal gains matter more to me than the ten times headline. I’d ask which numeric format and workload give that compute figure, then check what happens on a run that spends a lot of time moving data.

**MIKE:** Ron said the Trainium4 scale-up domain supports more than a thousand tightly connected chips in one system, with redundancy designed in. He tied the circuit optimization to beating that earlier six-times forecast.

**JORDAN:** More than a thousand connected chips tells me the domain size, not the efficiency of a training run at that size. I’d ask for end-to-end throughput, scaling efficiency, and evidence of what the redundancy does when something fails.

**MIKE:** Trainium4 also includes hardware microscale quantization. Ron said it does that work in hardware rather than spending compute cycles on a software implementation.

**JORDAN:** I’d ask which operators and formats stay on that hardware path. A feature included in Trainium4 still needs testing on the parts of the model that would benefit from it.

**MIKE:** For post-training, Ron showed a reinforcement-learning example where a model tries code changes and gets scored on runtime. Neuron Explorer supplies instruction-level hardware traces so the loop can see execution gaps, and Ron said the profiler captures those traces without slowing the workload.

**JORDAN:** Runtime tells you which candidate was faster, while the trace gives the next attempt something specific to work on. I’d verify that no-slowdown claim on the kernels I care about, particularly if I’m using the measured runtime as the reward.

**MIKE:** In Ron’s training loop, inference generates attempts, a verifier scores them, and training updates the weights that go back to inference. As tasks and responses grow longer, he said teams can move Trainium chips between the pools rather than fix that ratio up front.

**JORDAN:** That gives you a capacity lever if generation starts starving the training side of examples. I’d measure the cost of shifting the pool before assuming those chips can move as quickly as the workload mix changes.

**MIKE:** For serving, Ron compared four-bit weight formats on the distributions AWS showed. He reported seventy-eight percent effective precision for uniform quantization and eighty-four percent for non-uniform quantization, where denser values near the center get more representation.

**JORDAN:** Effective precision is the metric to keep in mind there. Seventy-eight and eighty-four percent were not accuracy scores on a task, and they don’t tell me how much a particular model’s behavior changes.

**MIKE:** AWS’s CPTC, built into Trainium4, groups up to two hundred fifty-six values instead of quantizing them separately. Ron said it supports formats from one to six bits, dequantizes in hardware with near-zero compute overhead, and reached ninety-eight percent effective precision at four bits.

**JORDAN:** That’s a reason to test both three and four bits, not a reason to assume they perform alike. I’d compare each with the same uncompressed baseline on the examples where my pass rate is most fragile.

**MIKE:** AWS also demonstrated CPTC on the key-value cache in its own testing. Ron reported three point five times compression with practically no effect on model quality, framing it as a way to fit longer contexts or handle more requests concurrently. No separate release status was given for the cache capability.

**JORDAN:** I’d test those two use cases separately. Holding concurrency constant and pushing context length tests something different from holding context constant and loading up more requests, and I’d keep an eye on evals and latency in both.

**MIKE:** Then Ron revisited Trainium3SR, which Peter had announced on Tuesday. AWS called it the fastest across the models shown, at thousands of output tokens per second, but the spoken segment didn’t name the models or state a release status.

**JORDAN:** Without model-by-model figures, batch sizes, and context lengths, I can’t tell how that result maps to my serving setup. I’d also check whether those thousands of tokens per second are the rate a single request sees or a throughput measure under load.

**MIKE:** The serving design separated the work: Trainium processes prompts, Elastic Fabric Adapter carries the handoff, Trainium3SR decodes, and Graviton runs the tool calls. Ron’s point was that repeated generation steps can add up to a large part of agent runtime.

**JORDAN:** They can, but that architecture also gives you a way to find out when they don’t. Profile prompt processing, decode, tools, and verification separately before assuming a faster decoder will move the whole task.

**MIKE:** Odyssey co-founder and chief executive Oliver Cameron introduced Odyssey3, a video-trained world model that predicts what happens after an action. He described it predicting a likely future and an action for the machine to take, and claimed leading performance on Physics IQ without giving the score.

**JORDAN:** Cameron’s bet is that you learn something reusable from video before adapting to a machine. Physics IQ is one check on the prediction side, but without the score or a breakdown I wouldn’t use it to infer control reliability.

**MIKE:** The robot-arm clip put that idea into a simple task. Prompted to turn the lamp on, the arm plugged it into the socket before pressing the power button, and Cameron said the arms learned from a few hours of examples.

**JORDAN:** The plug is the detail worth keeping: pressing a button alone wouldn’t have solved the task. What I’d want next is repeatability when the plug starts in another position or when the setup isn’t arranged like the demonstration.

**MIKE:** Cameron then showed the same world model adapted to a humanoid, again with a few hours of examples, and a vehicle shown driving in India. He said one researcher used twenty-five hours of driving examples to adapt it to the vehicle.

**JORDAN:** Twenty-five hours describes the adaptation data, not the total training behind the world model or the amount of validation on the road. There were no intervention figures, operating limits, or deployment results in that segment.

**MIKE:** For the compute side, Cameron said Odyssey worked with AWS and Annapurna Labs on custom Trainium3 kernels. He reported more than eighty-five percent of peak chip compute in the most demanding model components and three point five times the performance per dollar, without naming the comparison hardware.

**JORDAN:** That utilization figure is scoped to those components, not the entire run. For the per-dollar claim I’d ask what hardware, kernel tuning, and workload were held constant before deciding how much of the gain would carry over.

**MIKE:** The commercial result was separate from the clips. Cameron said more than ten physical AI companies had licensed Odyssey3 in the preceding two months; he didn’t give broader availability or license terms, or report production outcomes for the licensees.

**JORDAN:** Ten-plus licensees tells me there’s commercial interest, not that the model is deployed safely on any of their hardware. A prospective licensee should ask what embodiments are supported, what the terms cost, and what validation results they can inspect.

**MIKE:** Colm MacCárthaigh moved from physical control to software architecture. His example was an autopilot from Las Vegas to Dublin: setting a precise heading once won’t hold the course when the wind changes, so the system has to measure and adjust.

**JORDAN:** The useful contrast is with a recipe that runs and leaves a separate alarm to tell a person it went wrong. I buy the Dublin analogy if the system can observe the right outcome; looping on a bad signal isn’t much of an upgrade.

**MIKE:** MacCárthaigh then described the latest generation of AWS data-center networking, called resilient network graphs. Rather than rely on a conventional fat tree, AWS connects routers and switches densely with controlled randomness. He didn’t specify a rollout.

**JORDAN:** I’d want to know which workloads motivated that change. A topology designed for lots of intercommunication should show how it handles uneven traffic and failures, not just how many alternative paths it offers.

**MIKE:** The physical trick was the AWS-built shuffle box. The fiber and connector layout encodes the intended connection pattern in a passive, unpowered device, so installers aren’t wiring each randomly selected link by hand. No standalone availability was stated.

**JORDAN:** That’s a nice separation between designing the graph and putting it in a rack. The operational questions I’d ask are how technicians trace a failed link through the box and what that does to repair times.

**MIKE:** AWS routes over that graph with Spraypoint, which splits traffic at the source and distributes it across paths. Downstream routers and switches repeat the operation as traffic approaches its destination, and Elastic Fabric Adapter divides big transfers into small flowlets to work with that design. There was no Spraypoint rollout detail or new Elastic Fabric Adapter release announcement.

**JORDAN:** So the shuffle box fixes the wiring pattern, while Spraypoint and the flowlets determine how traffic uses it. I’d look at throughput and tail latency for my own traffic mix rather than project a single fleet-wide gain onto it.

**MIKE:** After five hundred simulation years, MacCárthaigh reported thirty-three percent higher throughput and sixty-nine percent fewer routers in the same footprint. He also cited twenty-seven percent lower cost and forty percent lower power consumption.

**JORDAN:** Those are AWS’s figures, and I’d want the exact comparison topology and traffic assumptions. Five hundred simulation years tells me the scale of the exercise, not which regions use the design or how their busiest workloads behave.

**MIKE:** On storage, MacCárthaigh described Physalia, the internal metadata service for Amazon Elastic Block Store, or EBS. Instead of keeping block locations in one shared database, it spreads them over millions of cells, each serving relatively few volumes and instances, with replicas across separate network and power boundaries.

**JORDAN:** The useful consequence is the smaller blast radius. If one Physalia cell has trouble, the design is meant to keep that fault from becoming a shared dependency failure for everybody else.

**MIKE:** Each Availability Zone also has a placement service scanning utilization and spare capacity, deciding where to put new blocks and when to move old ones. MacCárthaigh cited more than three hundred three trillion input and output operations and one point four six billion new volumes per day.

**JORDAN:** Those are AWS’s scale figures for the placement problem. What I took from his liquid-versus-bin-packing analogy was that finer-grained movement lets the service reclaim gaps it couldn’t fill if the allocation units were larger.

**MIKE:** That leads to adaptive volumes. EBS doesn’t inspect customer data to guess whether a block is live or holds a deleted file, so the guest operating system uses TRIM to signal unused blocks. The idea is to provision the volume size you need and pay for the blocks you use.

**JORDAN:** Then a file disappearing from the guest isn’t enough on its own. The economic question is when a discard makes it all the way down that feedback path and shows up in billed usage.

**MIKE:** MacCárthaigh said AWS now has both general-purpose and input-output-optimized adaptive volumes. He didn’t give a price, region list, or list of supported operating systems.

**JORDAN:** I wouldn’t project savings until I’d verified the actual operating system and filesystem combination, billing units, and migration options. I’d also ask what happens with existing volumes and snapshots before I try to move production storage.

**MIKE:** AWS chief information security officer Amy Herzog said the company’s internally tracked software supply-chain incidents had nearly tripled year over year. AWS built Project Package Hound to inspect new versions on popular registries in a sandbox, at an average of more than forty thousand versions a day.

**JORDAN:** That’s an internal incident trend, not a measured tripling across every registry. The useful promise of Package Hound is getting a signal soon after a release rather than waiting for public reporting.

**MIKE:** Herzog said scans typically finish within five minutes of release, with one case taking eighty-two seconds. Since May, AWS had inspected seven million versions and flagged nearly eight thousand as malicious.

**JORDAN:** Those numbers describe scan volume, timing, and detections. They don’t tell me which registries are covered or how many malicious releases evaded detection, so I’d keep my own dependency controls.

**MIKE:** Herzog said AWS keeps packages it finds malicious out of internal repositories and uses the associated endpoint detections to protect customer workloads at no additional cost. Package Hound itself is internal, not a service customers operate.

**JORDAN:** No additional charge doesn’t answer where that endpoint enforcement happens. I’d ask which workloads it applies to, whether customers can inspect block decisions, and how AWS handles a false positive.

**MIKE:** Herzog also said AWS now operates MadPot decoys that resemble Model Context Protocol servers. In the case she described, an apparently plausible tool definition carried instructions unrelated to the user’s intended task. AWS observed the tool poisoning inside its isolated decoy environment.

**JORDAN:** The defensive lesson is that an agent can choose a tool with a name that sounds right and still propose the wrong action. I’d treat the Model Context Protocol description as untrusted and check the action against the user’s intent before execution.

**MIKE:** Herzog said AWS added Security Threat Check to Amazon Bedrock Guardrails, without specifying a release stage. It looks at the proposed action for malicious commands, known malicious destinations, and possible security-policy violations; the application uses the result to decide what happens.

**JORDAN:** That last part matters because Security Threat Check is a signal, not the owner of the execution policy. I’d verify the supported tool paths, latency, regions, and price, then make an explicit decision about how the application handles uncertain results.

**MIKE:** Wood returned with advice to put expiry dates on assumptions. Instead of carrying a three-month-old judgment about model quality, latency, or cost into the next decision, he wanted teams to test it again in the actual agent loop.

**JORDAN:** That’s more useful than refreshing a leaderboard every three months. If the agent can test its work and make another attempt, the old first-answer judgment may no longer predict how often it finishes within budget.

**MIKE:** Amazon Ergo was Wood’s model for trying this, a general-purpose model built for software engineering and agentic work. He said it was available on Amazon Bedrock that day at about four hundred output tokens per second. It’s a mixture of experts with about fifty-five billion active parameters per token; the transcript doesn’t give a reliable total parameter count.

**JORDAN:** Four hundred tokens per second is a decode figure, not a finish time. The active-parameter count describes what gets used per token, but I’d still need serving requirements and an actual task run to judge the economics.

**MIKE:** Wood cited up to two thousand two hundred output tokens per second in Ergo Turbo mode on Trainium3SR. He attributed it to co-designing the model and chip, including mapping tensor shapes to accelerators and choosing data types for the operators. He didn’t say how customers get separate Turbo access.

**JORDAN:** I’d keep Turbo out of a committed latency budget until I know how to enable it, where it runs, and what it costs. Even at that rate, a slow verifier or a serial tool call can erase much of the wall-clock gain.

**MIKE:** Wood also said the weights were available to download from Hugging Face, use in customers’ own applications, and fine-tune. He said Ergo was number one on the trending list when AWS updated its slides the previous night.

**JORDAN:** Downloadable weights are a separate option from Bedrock availability. Trending is an attention signal; for self-hosting I’d look up the license and serving requirements, which the keynote didn’t spell out.

**MIKE:** In AWS’s comparisons, Wood said Ergo was about fifty percent faster and ten percent cheaper than open-weight models running on Bedrock. For the task comparison with leading proprietary models, he cited about three and a half times the speed and one-tenth the cost.

**JORDAN:** Those numbers are hard to interpret without the named models, tasks, retry budgets, and acceptance thresholds. A cheaper run that fails more often could look great if you only show the successful cases.

**MIKE:** Wood’s reasoning was that fast generation buys time for another attempt, another tool, or another check. That’s why he wanted time and cost measured per task rather than stopping at the rate per token.

**JORDAN:** I’d keep a one-shot baseline, then compare full loops at matched success rates. Count the failed attempts, tool calls, and verification costs too, so extra work doesn’t disappear from the cost of getting an accepted result.

**MIKE:** The Cloud Report wrap-up was hosted by AWS GameDay principal developer advocate A. M. Grabel, whose name was unclear in the audio, and AWS solutions architect Fiona McCann. McCann said the show normally streams every other Friday, and AWS keynote-team technologist Nick Walsh clarified that Package Hound findings can feed AWS services before an upstream fix lands.

**JORDAN:** Walsh’s distinction is worth keeping: an AWS service can benefit from those findings without exposing Package Hound as a customer control. The panel didn’t fill in the missing coverage or visibility details.

**MIKE:** Walsh also confirmed the shuffle box has no processor and draws no power. The panel described a lab with hundreds of kilometers of cable coiled in one room, where fiber and optics get temperature and bend testing.

**JORDAN:** Those lab tests help explain the physical engineering behind the shuffle box. I’d still distinguish testing fibers under those conditions from validating the topology’s throughput and repair behavior in deployed networks.

**MIKE:** To explain Odyssey’s approach, Walsh invoked Richard Sutton’s bitter lesson: learn a general representation with data and compute, then make driving one task instead of the model’s entire purpose. AWS senior developer advocate Brooke Jamieson made a parallel point about evals, saying one-shot Ergo tests miss the retry loop, and reported it moved from third on Hugging Face on launch day to first the next morning.

**JORDAN:** The transfer claim and the retry claim both benefit from evaluating the end result. The Hugging Face ranking doesn’t tell me whether Ergo reaches the eval target, any more than the twenty-five hours of driving examples tell me Odyssey’s intervention rate.

**MIKE:** Grabel also announced an on-site giveaway. The first attendee to tell a producer a code word from a later segment would get a unicorn trophy three-dimensionally printed by Jeff Barr.

**JORDAN:** A GameDay trophy for the people in the room, then. It wasn’t attached to a product announcement, and this segment didn’t include the code word.

**MIKE:** If you sort the stories by what was actually demonstrated, Wingstop’s smart kitchen and NASA’s rover orchestration were reported as real customer operating uses, with no measured outcomes given. Team Yellow’s FunMilly was a hackathon build, while Odyssey’s arm, humanoid, and driving clips were demonstrations, not reported customer pilots or production rollouts.

**JORDAN:** That’s the distinction I’d preserve when retelling the keynote. Amazon.com’s Prime Day was the clearest production operating example, and Cameron’s more than ten Odyssey3 licensees was a commercial result, not a substitute for deployment evidence.

**MIKE:** The biggest release gaps were easy to lose in the performance slides. Trainium4 had a second-half-of-next-year window but no pricing or launch regions, Trainium3SR was announced Tuesday without a stated release status, and Ergo on Bedrock was available that day without exact prices or regions given in the keynote.

**JORDAN:** I’d plan a test around the base Ergo status Wood gave, not around Turbo or Trainium4 capacity I haven’t confirmed. Ask for the Trainium4 precision and workload behind ten times compute, and an end-to-end training result at more than a thousand chips.

**MIKE:** The most immediate operational gaps were at the feedback points. EBS didn’t say how soon billing responds to TRIM, and AWS Security didn’t give a false-positive rate or show what to do with an uncertain Security Threat Check result.

**JORDAN:** For EBS I’d test on a real adaptive volume: discard a known amount and watch when the billed footprint moves. For Security Threat Check I’d ask AWS what uncertainty looks like in the response and decide in advance when the application should hold an action for review.

**MIKE:** My first follow-up would be to the Ergo team: name the models and tasks behind three and a half times the speed and one-tenth the cost, and give us the retry limits, tool costs, and success thresholds. Then I’d try to reproduce it on work my team already knows how to score.

**JORDAN:** My takeaway is to buy attempts only if they buy more accepted work. For Ergo, hold the success rate constant and see where the time goes; for Odyssey3, ask for the conditions and intervention criteria behind the twenty-five-hour adaptation before testing transfer on your own hardware.

**MIKE:** My non-model takeaway is Prime Day’s crush-depth exercise. Measure your time to accept traffic, forecast arrivals minute by minute, and pick one optional activity you can shed before a business outcome such as completed checkout starts to fail.

**JORDAN:** And check that the feedback arrives in time to change the outcome. Whether it’s TRIM reaching EBS billing or a verifier sending Ergo back for another attempt, that’s the step I’d measure before spending money on the headline number.

**MIKE:** That's a wrap on today's SlackCast. Head over to PodSlacker dot com slash SlackCasts for the written summary, visual key moments, and an AI chat to dive even deeper into today's topic. Until next time — slack off smarter.

