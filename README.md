# Valor Ganado

**Enterprise software & AI engineering**  
Bogotá, Colombia · [Website](https://valorganado.com) · [Engineering contact](mailto:rodrigo@valorganado.com)

We build software for people who need to make decisions and act on changing information. Our work ranges from tracking legislation across Europe to helping project teams plan cash flow and sales teams decide when to contact a prospect.

A question connects these systems. **When new information arrives, what should the software do, and which decisions belong to a person?**

## Agentic enterprise systems

Consider an agent preparing a message for a prospective customer. It can find a relevant business event, retrieve the account history and draft a response. Should it be able to send that message?

On our platform, the answer depends on the tools available to that agent and the review policy for the workflow. Here’s one way we configure it.

```mermaid
flowchart TD
    A[New business event] --> B[Retrieve account history and source material]
    B --> C[Draft a message]
    C --> D{Review outcome}
    D -->|Approved| E[Send through an authorized tool]
    D -->|Needs judgment| F[Hand off to a person]
    D -->|Unsuitable| G[Block delivery]
```

The run history records the agent’s steps, tool calls and timing. If a message never reaches the customer, an operator can investigate whether a review blocked it, a tool failed or the run timed out.

### Inside the platform

We reuse three components across business applications.

| Component | Responsibility |
| --- | --- |
| **Data engine** | Collects documents and events, extracts structured information and combines keyword and semantic search. |
| **Agent engine** | Assembles context, runs agents and enforces limits on steps, time and spending. |
| **Shared application platform** | Manages identity and tenant access. Exposes business operations to agents through the Model Context Protocol (MCP). |

Our platform offers **500+ tools organized by business domain**. Each agent gets a specific set of tools for its task. For example, an agent that researches an account can read its history without permission to contact the customer.

## Selected work

### Policy monitoring · European public affairs

Analysts need to follow a policy issue as it moves between government announcements, parliamentary proceedings and news coverage. We built a system that collects those publications, extracts key facts and makes the material searchable through a conversational interface. When AI proposes how to collect content from a new source, a person validates the configuration.

### Financial planning · Forelix

A project can be on budget and still run short of cash. We built Forelix to help teams plan when money will come in and when payments will fall due. The application spans web, iOS and Android.

### Geospatial AI · Research prototype

What does *“here”* mean when someone asks a question while looking at a map? We combined the visible map area with conversation history and semantic search. Users can explore an area through conversation and move the map as their questions evolve.

## Engineering at Valor Ganado

Founded in 2011 by [Rodrigo Buzeta](https://github.com/rbuzeta), Valor Ganado brings together software engineering, enterprise architecture and project delivery. Our client work includes digital health platforms, airline investment planning and enterprise project management.

We build primarily with **Python, TypeScript, Node.js and PostgreSQL**. Our AI systems use **pgvector** for semantic retrieval and **MCP** for tool integration. We operate applications on **Google Cloud, AWS and DigitalOcean**.

Most client and product code lives in private repositories. For a public example of our founder’s engineering approach, explore his independent [support agent prototype](https://github.com/rbuzeta/opentext-support-agent), including its [architecture decisions](https://github.com/rbuzeta/opentext-support-agent/tree/main/docs/adr) and [evaluation cases](https://github.com/rbuzeta/opentext-support-agent/tree/main/eval).

---

**Working on a similar problem?** [Tell us about it](mailto:rodrigo@valorganado.com) · [Visit Valor Ganado](https://valorganado.com)
