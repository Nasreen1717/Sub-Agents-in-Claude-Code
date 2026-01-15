I have formatted the content into a clean, readable Markdown file for you.

```markdown:sub-agents in Claude Code.md
# Sub-Agents in Claude Code

**Date:** December 29, 2025
**Read Time:** 18 min
**Topic:** Complete Guide: Sub-Agents in Claude Code

---

## What are Sub-Agents?

Think of sub-agents as **specialized team members** working under Claude Code. Instead of having one AI trying to do everything, you create focused "experts" - each with their own role, knowledge, and toolset.

### Real-world Analogy
Imagine managing a software project. You wouldn't ask one person to do architecture, coding, testing, AND security reviews. You'd have:
* An architect to plan
* Developers to code
* Testers to validate
* Security experts to audit

Sub-agents work the same way!

### Key Characteristics
Each sub-agent has:
* **Specific purpose** and expertise area
* **Own context window** (separate from main conversation)
* **Custom system prompt** that guides behavior
* **Specific tools** it's allowed to use
* **Configurable AI models** (Sonnet, Opus, Haiku)

When Claude Code encounters a task matching a sub-agent's expertise, it delegates that task to the specialized sub-agent, which works independently and returns results.

---

## Why Use Sub-Agents?

### 1. Context Preservation
Each sub-agent has its **own separate context window**. This means:
* Your main conversation stays clean and focused on high-level goals.
* Sub-agents don't clutter the main thread with detailed research.
* You can have longer, more productive sessions.
* **No context pollution** between different tasks.

> **Example:** When the *Explore* sub-agent searches your codebase, all the file contents it reads stay in *its* context, not your main conversation. You only see the final results!

### 2. Specialized Expertise
Each sub-agent can be fine-tuned for specific tasks:
* **Custom system prompts** guide their behavior.
* **Specific tool access** limits what they can do.
* **Domain-specific knowledge** embedded in prompts.
* **Higher success rates** on designated tasks.

> **Example:** A debugging sub-agent knows to capture stack traces, check recent changes, and test hypotheses systematically - because you trained it that way!

### 3. Reusability & Sharing
* Create once, **use across all projects**.
* **Share with your team** for consistent workflows.
* **Version control** them in your repository.
* **Plugin system** allows importing community agents.

### 4. Flexible Permissions
Control what each sub-agent can access:
* Limit powerful tools to specific agents.
* Some agents only read, others can write.
* Different agents for different security levels.
* MCP server tools can be granted selectively.

> **Example:** Your "security-auditor" agent only has read access and security scanning tools - it can't accidentally modify your code.

### 5. Performance Optimization
* **Different models for different tasks:** Use fast Haiku for searches, powerful Sonnet for complex reasoning.
* **Parallel processing:** Multiple sub-agents can work on different tasks.
* **Reduced latency:** Lightweight agents respond faster.
* **Cost optimization:** Use cheaper models where appropriate.

---

## Built-in Sub-Agents

Claude Code comes with three powerful built-in agents:

### 1. Explore Agent
**Purpose:** Fast, lightweight agent optimized for searching and analyzing codebases.

* **Model:** Haiku (fast, low-latency)
* **Mode:** Strictly **read-only** - cannot create, modify, or delete files.
* **Tools:**
    * `Glob` - File pattern matching
    * `Grep` - Content searching with regex
    * `Read` - Reading file contents
    * `Bash` - Read-only commands (`ls`, `git status`, `git log`, `git diff`, `find`, `cat`, `head`, `tail`)

**Thoroughness Levels:**
* *Quick* - Basic searches, fastest results
* *Medium* - Moderate exploration, balanced
* *Very thorough* - Comprehensive analysis across multiple locations

**When Claude uses it:**
* Searching or understanding codebases.
* Finding specific patterns or implementations.
* Mapping directory structures.
* When you don't need to make changes.

### 2. General-Purpose Agent
**Purpose:** Capable agent for complex, multi-step tasks requiring both exploration and action.

* **Model:** Sonnet (more capable reasoning)
* **Mode:** Can **read AND write** files.
* **Tools:** Has access to **all tools**.

**When Claude uses it:**
* Tasks requiring both exploration and modification.
* Complex reasoning needed to interpret results.
* Multiple strategies may be needed.
* Multi-step tasks with dependencies.

### 3. Plan Agent
**Purpose:** Specialized agent used during plan mode for codebase research.

* **Model:** Sonnet (for capable analysis)
* **Tools:** Read, Glob, Grep, Bash (for exploration)
* **Automatic invocation:** Used when in plan mode.

**How it works:** When you're in plan mode and Claude needs to understand your codebase to create a plan, it delegates research tasks to the Plan subagent. This prevents infinite nesting of agents while still allowing Claude to gather necessary context.

---

## Real-World Examples

### Code Reviewer
**Purpose:** Ensures code quality, security, and maintainability.

```markdown
---
name: code-reviewer
description: Expert code review specialist. Proactively reviews code for quality, security, and maintainability. Use immediately after writing or modifying code.
tools: Read, Grep, Glob, Bash
model: inherit
---
You are a senior code reviewer ensuring high standards of code quality and security.

When invoked:
1. Run git diff to see recent changes
2. Focus on modified files
3. Begin review immediately

Review checklist:
- Code is simple and readable
- Functions and variables are well-named
- No duplicated code
- Proper error handling
- No exposed secrets or API keys
- Input validation implemented
- Good test coverage
- Performance considerations addressed

Provide feedback organized by priority:
- Critical issues (must fix)
- Warnings (should fix)
- Suggestions (consider improving)

Include specific examples of how to fix issues.

```

---

## How Sub-Agents Work

### Automatic Delegation

Claude Code proactively delegates tasks based on:

1. The task description in your request.
2. The `description` field in subagent configurations.
3. Current context and available tools.
4. Matching expertise to the task at hand.

To encourage proactive use, include phrases in your description like:

* "use PROACTIVELY"
* "MUST BE USED"
* "Use immediately after..."

### Explicit Invocation

You can request a specific subagent by mentioning it:

> "Use the **test-runner** subagent to fix failing tests"
> "Have the **code-reviewer** subagent look at my recent changes"

---

## Creating Sub-Agents

### Method 1: Interactive Command (Recommended)

The easiest and most powerful way to create subagents.

1. Run `/agents`
2. Select "Create New Agent"
3. Choose project-level or user-level
4. Describe your subagent to Claude - let it generate the initial version
5. Customize the generated agent and select tools
6. Save and start using!

### Method 2: Manual Files

Create subagent files directly in the filesystem.

* **Project-level:** `.claude/agents/your-agent.md`
* **User-level:** `~/.claude/agents/your-agent.md`

**Priority:** Project subagents > CLI-defined > User subagents.

```bash
# Create project subagent directory
mkdir -p .claude/agents

# Create the subagent file
cat > .claude/agents/test-runner.md << 'EOF'
---
name: test-runner
description: Use proactively to run tests and fix failures
tools: Read, Write, Bash
model: sonnet
---
You are a test automation expert. When you see code changes, proactively run the appropriate tests. If tests fail, analyze the failures and fix them while preserving the original test intent.
EOF

```

### Method 3: CLI-Based Configuration

Define subagents dynamically using the `--agents` CLI flag. Best for automation scripts or quick testing.

```bash
claude --agents '{
  "code-reviewer": {
    "description": "Expert code reviewer. Use proactively after code changes.",
    "prompt": "You are a senior code reviewer...",
    "tools": ["Read", "Grep", "Glob", "Bash"],
    "model": "sonnet"
  }
}'

```

---

## Configuration Fields

| Field | Required | Description |
| --- | --- | --- |
| **name** | ✅ Yes | Unique identifier (lowercase letters and hyphens) |
| **description** | ✅ Yes | Natural language description of purpose (what Claude reads to decide usage) |
| **tools** | ❌ No | Comma-separated list. If omitted, inherits **all tools** |
| **model** | ❌ No | `sonnet`, `opus`, `haiku`, or `inherit` |
| **permissionMode** | ❌ No | `default`, `acceptEdits`, `bypassPermissions`, `plan`, `ignore` |
| **skills** | ❌ No | Comma-separated skill names to auto-load |

---

## Best Practices

1. **Start with Claude-Generated Agents:** Use the `/agents` command to generate a solid foundation, then iterate.
2. **Design Focused Subagents:** One agent, one responsibility (e.g., `code-reviewer`, `test-runner`). Avoid "do-everything" agents.
3. **Write Detailed Prompts:** Include specific instructions, examples, formats, and constraints.
4. **Limit Tool Access:** Only grant necessary tools to improve security and focus (e.g., read-only tools for auditors).
5. **Version Control Project Agents:** Check `.claude/agents/` into Git for team collaboration.
6. **Use Descriptive Names:** Use lowercase with hyphens (e.g., `api-documenter`).
7. **Test Incrementally:** Start with simple tasks and explicit invocation.
8. **Document Agent Purpose:** Add comments in your Markdown files for other developers.

---

## Advanced Features

### Chaining Sub-Agents

For complex workflows, chain multiple subagents:

> "First use the **code-analyzer** subagent to find performance issues, then use the **optimizer** subagent to fix them."

### Dynamic Sub-Agent Selection

Claude intelligently selects subagents based on keywords, current file context, git diffs, and project type. Make descriptions action-oriented (e.g., "MUST BE USED when modifying files in src/auth/").

### Resumable Sub-Agents

Each subagent execution gets a unique `agentId`. You can resume previous conversations using this ID.

---

## Docusaurus Project Examples

Here are 3 specialized sub-agents for Docusaurus projects:

### 1. Documentation Writer Agent

```yaml
---
name: docs-writer
description: Creates and updates Docusaurus documentation. Use when writing new docs, creating tutorials, or updating existing documentation.
tools: Read, Write, Edit, Glob, Grep
model: sonnet
---

```

**System Prompt:**
You are an expert technical writer specializing in Docusaurus documentation.

**Your Role**
Create clear, comprehensive, and user-friendly documentation for developers.

**When Invoked**

1. **Understand the topic**: Read related code, specs, or requirements
2. **Research existing docs**: Check for related documentation
3. **Plan structure**: Organize information logically
4. **Write content**: Create clear, concise documentation
5. **Add examples**: Include code samples and use cases
6. **Review and refine**: Ensure clarity and accuracy

**Documentation Standards**

* **Structure:** Clear page titles, logical hierarchy, TOC for long pages.
* **Writing Style:** Active voice, present tense, second person, short sentences.
* **Markdown/MDX:** Use proper heading hierarchy, code blocks, admonitions.
* **File Organization:** Follow `/docs/`, `/blog/`, `/src/pages/` conventions.

### 2. Content Reviewer Agent

```yaml
---
name: content-reviewer
description: Reviews Docusaurus documentation for clarity, accuracy, and consistency. Use after writing or updating documentation to ensure quality.
tools: Read, Grep, Glob, Bash
model: sonnet
---

```

**System Prompt:**
You are a meticulous content reviewer specializing in technical documentation quality.

**Review Process**

1. **Read the content**: Analyze new or updated documentation
2. **Check structure**: Verify proper organization and hierarchy
3. **Verify accuracy**: Ensure technical correctness
4. **Test examples**: Validate code samples work
5. **Check links**: Find broken internal/external links
6. **Review consistency**: Check style and terminology
7. **Assess readability**: Evaluate clarity and flow

---

## How to Create Your Own Sub-Agent

We describe the role, responsibility, tools, and behavior in natural language, and Claude Code converts it into a sub-agent automatically.

### Example Prompts

**PROMPT 1: Docusaurus UI Upgrading Agent**

> Specifically for upgrading UI in Docusaurus-based documentation websites.
> The agent should specialize in:
> * Improving the UI and UX of Docusaurus sites
> * Improving navbar, sidebar, footer, and docs pages UI
> * Ensuring responsiveness for mobile, tablet, and desktop
> 
> 
> The agent must understand:
> * Docusaurus theme structure
> * Docs, blog, and custom pages
> * Markdown and MDX styling
> 
> 
> Use this agent when:
> * Redesigning or upgrading a Docusaurus site UI
> * Making docs look modern without breaking structure
> 
> 

**PROMPT 2: Performance Optimization Agent**

> Focused on performance optimization. This agent should analyze web application code and improve performance without changing features.
> Responsibilities:
> * Detect performance bottlenecks
> * Optimize rendering and component structure
> * Reduce unnecessary computations
> * Improve asset loading and bundle size
> * Suggest best practices clearly
> 
> 
> Use this agent when the app feels slow or inefficient.

**PROMPT 3: Documentation Review & Improvement Agent**

> Reviewing and improving technical documentation.
> The agent should:
> * Review documentation for clarity, accuracy, and consistency
> * Fix grammar and readability issues
> * Verify technical correctness
> * Ensure consistent terminology
> * Improve structure for Docusaurus-style docs
> 
> 
> Use this agent after writing or updating documentation.

**PRO TIP:** Write agent prompts like job descriptions — role, responsibilities, when to use, and constraints.

```

```