# MCP vs API: Why traditional APIs are failing AI agents

**Source:** https://www.youtube.com/watch?v=185XGEMefgc  
**Video ID:** `185XGEMefgc`

---

## Overview

An unidentified presenter explains why the Model Context Protocol (MCP) changes how AI agents use tools without replacing the APIs those tools run on. The argument is that an endpoint can be predictable for application code while still leaving a model unsure which function to call, what inputs to supply, or how to chain it with another call. The most consequential change is that tool descriptions and schemas can move out of per-tool prompts and into a shared interface, while some of the decision about what to call moves from application code to the model. For practitioners, that makes MCP worth testing as an integration layer—not as a reason to rewrite a backend or assume authorization is handled.

## Highlights

### Why endpoint contracts aren't enough for agents

- **Predictable requests, less predictable workflows.** The presenter said the endpoint–request–response pattern works well for traditional software, but an agent might need to chain ten endpoints, interpret unstructured data, or ask a follow-up question. Ten endpoints was an illustration, not a measured result. [01:07]
- **Choosing the call is a separate problem.** The presenter compared an API to a cabinet with unlabeled drawers: the model may not know which function to call or which parameters to pass unless a developer hardcodes the choice or explains it in a prompt. [01:37]
- **Machine-readable tool descriptions.** The presenter contrasted documented, versioned endpoints that accept structured requests such as JSON with MCP discovery, where the model-facing interface describes what a tool does and what inputs and outputs to expect. [02:38]

### The support-ticket example

- **Gmail.** In the hypothetical support agent, a developer would otherwise have to teach the model which Gmail payload to use when replying to an email. The presenter listed pagination, auth tokens, errors, and rate limits as work the API integrations would also have to handle. [03:40]
- **Notion.** The presenter named Notion as a third service the support agent could access, alongside its email and ticketing integrations, but did not specify a Notion operation. [03:09]
- **Jira.** Creating a Jira ticket was the example of an action that a long prompt might map to a specific endpoint and set of fields. In the MCP version, the presenter said the agent would discover that capability through an MCP-compatible interface. [03:40]

### What the MCP server exposes

- **Tool selection moves toward the model.** Instead of encoding what to call and when in application code, the presenter proposed exposing structured descriptions and letting the model decide which tool to use. [04:40]
- **Server and schemas.** The presenter described an MCP server as a lightweight process alongside a service or data source that uses JSON schemas to describe exposed functions and supplies metadata about available resources. HTTP and WebSocket were mentioned as interface examples, without a protocol version or implementation walkthrough. [05:44]
- **Metadata guides calls.** The presenter said the metadata tells the model which inputs are required, what fields mean, and what output type to expect, reducing the need to explain schemas in prompts or map payloads separately for every integration. [06:15]

### MCP sits above the backend

- **One interface rather than many adapters.** The presenter contrasted building “100 custom integrations” with exposing one MCP interface for compatible models. That was a design illustration, not a measured reduction in integration work. [06:50]
- **Existing APIs still do the work.** The presenter described the MCP server as a translator over existing APIs. In this framing, MCP changes the middleware a model uses to reach a backend, not the backend itself. [07:20]
- **Context rather than a bigger window.** The presenter argued that structured descriptions, schemas, and examples give a model information it can use to plan and act; a larger context window was not presented as the solution to tool integration. [08:24]

### Adoption, permission, and control

- **Compatibility depends on the ecosystem.** The presenter called adoption the biggest current challenge: servers, clients, and tools have to agree on the same standard before a connector can be reused. [08:56]
- **Write actions need permission boundaries.** The presenter singled out sending an email, deleting a file, and making a large database change as actions a model could take accidentally without clear permissions. Authentication keys and rate limits were cited as existing API controls. [08:56]
- **Capabilities and scopes.** The presenter said the MCP spec defines capabilities, scopes, and authentication methods, but described the work as still early. The corresponding design change is to describe what a system can do, not just list its routes. [09:27]

### The interoperability claim

- **HTTP as the analogy.** The presenter invoked HTTP and contrasted it with FTP, Gopher, and Telnet to explain the hoped-for shift from separate plugin formats to a common protocol for agent tools. [09:59]
- **Build a connector once.** The presenter predicted that one product-side MCP server could serve any compliant model instead of requiring company-specific integrations. No cross-client run was shown to establish that the same connector worked unchanged. [10:30]
- **Different jobs for the two layers.** The closing distinction was between deterministic program-to-program requests and a model reasoning about which capability to use. The presenter put MCP one layer above API routes, not in direct competition with them. [11:01]

## What Was Missing or Unclear

- The Gmail, Notion, and Jira support flow was hypothetical. There was no end-to-end run showing tool discovery, a correctly populated Jira ticket, or how the agent recovered from a bad call.
- The claim that one MCP interface can replace “100 custom integrations” had no baseline, migration estimate, or comparison of how much code remains on each side.
- The presenter said developers would no longer need to handle the bespoke integration work in the example, but did not show where pagination, token handling, retries, or rate limits would be implemented after adding an MCP server.
- The HTTP and WebSocket references came without a protocol version or a breakdown of what the model, client, and server each do. The claim that a connector works across compliant models was not tested in the video.
- The security discussion named scopes and authentication but did not show where a permission is enforced, whether a write can require approval, or what happens when a call is denied.

## Key Takeaways

- Keep the backend API in place and pilot MCP over one existing support capability, such as Jira ticket creation. Compare the endpoint-specific prompts and mapping code before and after.
- Test whether discovery improves actual tool selection. Give the agent both Gmail reply and Jira ticket creation, then check whether it picks the right action, supplies the required fields, and asks for missing information.
- Before exposing write actions such as sending mail or deleting files, verify that permission checks stop an unauthorized call even if the model chooses to make it.
- Treat connector portability as a test criterion, not a given. Run the same server against the clients you intend to support, and count any client-specific adapters or schema changes before committing to reuse.

## Questions to Follow Up

- In our Gmail or Jira connector, which layer owns pagination, token refresh, error handling, and rate limits: the API wrapper, the MCP server, or the client?
- Can our target clients discover and call the same Jira capability unchanged, and which protocol versions and transports does that depend on?
- Can the support agent read email without being allowed to send it, and where is that restriction enforced if it attempts the send anyway?
- Compared with our endpoint-specific prompts, does schema-based discovery reduce wrong-tool calls and invalid arguments on the same set of support tickets?

## Notable Quotes

- “MCP doesn't replace your backend.” Speaker not identified [06:50]

---

## Podcast Script

**JORDAN:** Welcome to Episode 27 of SlackCasts by PodSlacker — where AI does the watching so you can do the listening. If you want a richer experience with today's episode, visit PodSlacker dot com slash SlackCasts — you'll find a written summary, key frame moments from the video, and an interactive AI chat to explore the topic as deep as you like. Now let's get into it.

**JORDAN:** One unidentified presenter makes the case for the Model Context Protocol, or MCP, without arguing that backend APIs should go away. The distinction is between making a predictable request and deciding which request to make in the first place.

**MIKE:** That matters if your agent needs to choose between replying in Gmail and creating a Jira ticket. A reliable endpoint doesn't help much if the agent picks the wrong action.

**JORDAN:** The consequential change is where you put the instructions. Tool descriptions and schemas can move out of per-tool prompts and into a shared interface, while some of the decision about what to call moves from application code to the model.

**MIKE:** I'd test that over an existing Jira endpoint before rewriting anything. The question is whether moving that decision out of code saves maintenance without making tool selection less reliable.

**JORDAN:** The presenter starts with the endpoint, request, response pattern. It works well when application code knows the route, but an agent might have to chain calls across ten endpoints, interpret unstructured data, or ask a follow-up question. Ten was an illustration, not a measured workflow.

**MIKE:** And each of those ten endpoints could behave exactly as documented while the workflow still goes wrong. I'd separate whether the request succeeded from whether it was the right request to make at that point.

**JORDAN:** The presenter compares an API to a cabinet without clear labels: the model doesn't know which drawer to open or which parameters to pass unless someone hardcodes the choice or explains it in a prompt. The contrast is with documented, versioned endpoints accepting structured requests like JSON. MCP discovery gives the model a machine-readable description of what a tool does and what inputs and outputs to expect.

**MIKE:** Those labels are useful, but a JSON schema can't tell you whether the customer needs a reply or an escalation. I'd want to know which decisions the descriptions can guide and which ones still need an explicit workflow rule.

**JORDAN:** The hypothetical support agent makes that concrete. For Gmail, the presenter says you'd otherwise have to teach the model which payload to use to reply to an email. Notion is named as a third service alongside Gmail and Jira, but no Notion operation is specified.

**MIKE:** So I wouldn't count Notion as a tested integration, or even as a worked example. Gmail at least gives you a specific action to evaluate: drafting the right reply is one decision, and sending it is another.

**JORDAN:** For Jira, the old setup in the example is a long prompt that says when to create a ticket, which endpoint to call, and which fields to send. In the MCP version, the agent discovers ticket creation through an MCP-compatible interface. The presenter also lists pagination, authentication tokens, errors, and rate limits as work the direct API integrations would have to handle.

**MIKE:** Removing the Jira endpoint instructions from the prompt is a plausible win. But it doesn't show that the Gmail connector has stopped needing token handling or that someone no longer has to deal with rate limits.

**JORDAN:** The proposed architecture exposes structured descriptions and lets the model decide what to call and when. The presenter describes an MCP server as a lightweight process alongside a service or data source, using JSON schemas to describe exposed functions and providing metadata about available resources.

**MIKE:** I'd keep the model's choice separate from the application's authority. The model might select Jira ticket creation based on the description, but I'd still want the system to decide whether to allow that write.

**JORDAN:** According to the presenter, the metadata identifies required inputs, explains what fields mean, and indicates the expected output type. The idea is to spend less time restating schemas in prompts and mapping payloads separately for each integration. They mention HTTP and WebSocket as interface examples, but give no protocol version or implementation walkthrough.

**MIKE:** Required fields give me something concrete to test: does the agent ask for missing Jira information or guess? And without a version or a clear division of responsibilities between model, client, and server, I wouldn't use the HTTP and WebSocket references as deployment guidance.

**JORDAN:** The presenter contrasts building a hundred custom integrations with exposing one MCP interface for compatible models. That's a design illustration, not a measured saving. In their account, the MCP server translates for the model, and the existing backend APIs still do the work.

**MIKE:** I'd price the work at that boundary, not take a hundred to one as a forecast. Even if one MCP interface serves several clients, I'd count the Jira wrapper code you still maintain and any mappings you have to move into the server.

**JORDAN:** That also explains why the presenter pushes back on the idea that a bigger context window solves tool integration. Their argument is that structured descriptions, schemas, and examples give the model usable information for planning a call, rather than just more room for endpoint instructions.

**MIKE:** I'd compare those two approaches on the same Gmail and Jira tasks. If schema-based discovery gives you a shorter prompt but no reduction in wrong-tool calls or invalid arguments, that's a maintenance gain, not a reliability gain.

**JORDAN:** The presenter calls adoption the biggest current challenge: servers, clients, and tools have to agree on the same standard for reuse to work. Then there's control. They single out accidentally sending an email, deleting a file, or making a large database change, and cite authentication keys and rate limits as existing API controls.

**MIKE:** A rate limit doesn't answer whether the first email should have been sent. For Gmail, I'd want to grant read access without send access, then see what actually happens when the model tries to send anyway.

**JORDAN:** The presenter says the MCP spec defines capabilities, scopes, and authentication methods, while describing the work as still early. They also argue for designing around capabilities, like creating a Jira ticket, instead of just listing routes.

**MIKE:** A capability is a useful way to describe the operation, but it's not proof of enforcement. The video doesn't show which component checks the scope, whether a write can require approval, or how the system handles a denial.

**JORDAN:** For interoperability, the presenter invokes HTTP and contrasts it with FTP, Gopher, and Telnet. The prediction is that a product could build one MCP server for compliant models instead of maintaining company-specific plugins, with Gemini, Claude, and GPT named as examples.

**MIKE:** I'd treat HTTP as the analogy, not the evidence. We don't see the same Jira capability discovered and called unchanged by two clients, so we don't know whether a transport difference or a schema adjustment would get in the way.

**JORDAN:** The presenter closes the argument by separating deterministic program-to-program requests from a model reasoning about which capability to use. That's why they put MCP one layer above the API routes, rather than treating the two as competing ways to implement Jira ticket creation.

**MIKE:** That's also why I'd keep fixed workflows fixed where they already work. If the application already knows a Jira ticket must be created, my read is that model selection adds less value there than when the right action depends on what the customer wrote.

**JORDAN:** There are no guests or customer results to weigh against those claims. The unidentified presenter uses Gmail, Notion, and Jira as a hypothetical support flow, not a production deployment, a pilot, or a live demo.

**MIKE:** Which means we never see discovery lead to a correctly populated Jira ticket. We also don't see recovery from a bad call, which is where I'd look for the difference between a helpful schema and a workflow you can actually operate.

**JORDAN:** The other big gap is ownership of the integration work. There's no baseline or migration estimate behind the hundred-integrations comparison, and the video doesn't show where pagination, token refresh, retries, error handling, and rate limits land after you add the MCP server.

**MIKE:** I'd make the team assign each of those to the API wrapper, the MCP server, or the client before estimating the savings. Then I'd run that same Jira capability on the clients we intend to support, record the protocol versions and transports, and count any adapters or schema changes.

**JORDAN:** My takeaway is to keep the backend and pilot MCP over Jira ticket creation. Compare the endpoint-specific prompts and mapping code before and after, then put Jira creation and Gmail reply in the same evaluation and track wrong-tool calls, invalid arguments, and whether the agent asks for missing information.

**MIKE:** My takeaway is to make permission enforcement and portability pass-or-fail tests. Give the support agent Gmail read access, deliberately have it attempt a send, and verify where the denial happens. If the same Jira capability also works unchanged in your target clients, you've got evidence for reuse that the video didn't provide.

**JORDAN:** That's a wrap on today's SlackCast. Head over to PodSlacker dot com slash SlackCasts for the written summary, visual key moments, and an AI chat to dive even deeper into today's topic. Until next time — slack off smarter.

