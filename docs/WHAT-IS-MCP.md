# What Is MCP (Model Context Protocol)?

> A plain-language guide for engineers evaluating MCP for their applications.

---

## Part 1 — MCP in Simple Terms

### One-Sentence Summary

**MCP is a USB-C port for AI** — a standard way for AI assistants (Claude, Gemini, Cursor) to plug into your tools, data, and apps.

### The Problem It Solves

Without MCP, every AI + tool integration is custom:

```
Claude  ──custom code──►  Slack
Claude  ──custom code──►  GitHub
Claude  ──custom code──►  Your Database
Gemini  ──custom code──►  Slack      (rebuild again!)
```

With MCP, you build **one adapter** and every AI can use it:

```
Claude  ─┐                ┌──►  Slack MCP Server
Gemini  ─┼── MCP Protocol ──┼──►  GitHub MCP Server
Cursor  ─┘                └──►  Your App MCP Server
```

### The 3 Things an MCP Server Exposes

| Concept | What it is | DEP Morpher Example |
|---------|-----------|-------------------|
| **Tools** | Actions the AI can **do** | `run_morph_job`, `check_mesh_quality` |
| **Resources** | Data the AI can **read** | `model://summary`, `results://latest` |
| **Prompts** | Templates the AI can **use** | "Analyze crash performance for {{component}}" |

### How It Works (5 Seconds)

```
You ask:  "Check mesh quality of the B-pillar"
    │
    ▼
AI Host (Claude) thinks: "I need the check_mesh_quality tool"
    │
    ▼
AI sends JSON-RPC message ──► MCP Server ──► Your App (Morpher)
    │
    ▼
Result comes back ──► AI formats it ──► You see the answer
```

MCP is just a **standardized way for AI to call functions in your software** using JSON messages.

---

## Part 2 — MCP vs Regular APIs: What's the Difference?

### The Core Question

> "We already build functions and APIs and integrate them into apps. In MCP you also create functions. How is MCP different? Does AI need MCP to connect to your app?"

### Both Approaches Build Functions — The Difference Is WHO Calls Them

| Approach | You write... | Then what? |
|----------|-------------|-----------|
| **Regular API** | Flask routes, REST endpoints | **You** write the UI/code that calls them |
| **MCP Server** | Tools (functions) | **The AI decides** when and how to call them |

The functions themselves look very similar. The **difference is who the client is and how calls are orchestrated**.

### Without MCP: Human → Your App → Your API

```
Engineer clicks in YOUR UI:  [Check Mesh Quality] button
         │
         ▼
Your frontend code:  fetch("/api/check_mesh", {part: "B-pillar"})
         │
         ▼
Your backend:  def check_mesh(part): ...
         │
         ▼
Result shown in YOUR dashboard
```

**You** hardcoded when `check_mesh` gets called (on button click). **You** built the UI. **You** wire everything together.

### With MCP: Human → AI → MCP → Your App

```
Engineer types in CLAUDE:  "Is the B-pillar mesh good enough for crash?"
         │
         ▼
AI THINKS: "I need to check mesh quality. I have a tool for that."
         │
AI DECIDES to call: check_mesh_quality(part="B-pillar")    ← AI chose this!
         │
         ▼
MCP Server runs the function, returns result
         │
         ▼
AI INTERPRETS: "The mesh has 3 failed elements with warpage > 60°.
                This will cause inaccurate crash results. Here's how to fix it..."
```

**The AI** decided which function to call. **The AI** interpreted the result. **You didn't build a UI** — Claude IS the UI.

### Why Not Just Give AI a REST API Directly?

You could! But MCP provides three things raw APIs don't:

#### 1. Discovery — AI Knows What's Available

```
Without MCP:  You must hardcode "call this URL with these params" 
              into every AI prompt. If you add a new endpoint, 
              you update every prompt.

With MCP:     AI asks the server: "What tools do you have?"
              Server replies: "Here are 12 tools with descriptions."
              AI automatically knows what's available.
```

#### 2. Standard Protocol — Works Everywhere

```
Without MCP:  Build a Slack bot        → custom code
              Build a Claude plugin    → different custom code
              Build a Cursor extension → yet another custom code

With MCP:     Build ONE MCP server → works in Claude, Cursor, 
              Gemini, VS Code, Windsurf, any MCP host. Instantly.
```

#### 3. AI Chains Multiple Tools Automatically

```
You say: "Prepare the B-pillar for crash optimization"

AI automatically chains:
  1. get_model_summary("crash_model.bdf")     ← picked by AI
  2. check_mesh_quality(part="B-pillar")       ← picked by AI
  3. list_parameters(component="B-pillar")     ← picked by AI
  4. suggest_parameters(goal="weight_reduce")  ← picked by AI

Then gives you a complete answer combining all 4 results.
```

With a regular API, **you'd** have to write the code that chains these 4 calls together. With MCP, the **AI figures out the chain** on its own.

### When to Use MCP vs Regular APIs

| Use MCP When | Stick with Regular APIs When |
|---|---|
| You want **AI to reason** about your data | You have a **fixed UI** with buttons |
| Users ask **unpredictable questions** | Users do the **same workflow** every time |
| You want it to work in **Claude, Cursor, etc.** | You only need it in **your own app** |
| You want AI to **chain multiple actions** | The flow is **linear and known** |

### Bottom Line

> **MCP doesn't replace your APIs. It makes your APIs callable by AI in a standard way.**

Think of it like this:
- **REST API** = a vending machine (push specific button → get specific thing)
- **MCP** = a waiter (you describe what you want → they figure out which buttons to push)

For DEP Morpher, the value is: an engineer says *"Is this model ready for crash simulation?"* and the AI automatically calls `check_mesh_quality`, `get_connections`, `check_targets` — things that would normally take the engineer 30 minutes of manual clicking across multiple screens.

---

*Last updated: 2026-05-25*
