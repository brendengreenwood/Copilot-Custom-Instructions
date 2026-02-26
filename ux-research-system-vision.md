# Living Research: A Vision for Continuous Design Intelligence

## The Problem

Enterprise UX research typically operates in projects. A study kicks off, interviews happen, a report gets written, a deck gets presented, and the project closes. The findings sit in a SharePoint folder and slowly become irrelevant. Meanwhile, the people we're designing for are still on the floor tomorrow with the same frustrations, and nobody is watching.

This creates a few downstream failures. Research becomes a point-in-time snapshot rather than an evolving understanding. Insights lose context the further they travel from the original observation. Stakeholders consume findings passively — they read a deck, nod, and move on. There is no mechanism for the organization to collectively build on what we've learned over time.

## The Vision

A living research system where observations compound, synthesis is ongoing, and the entire product team can engage with design intelligence as it evolves — not just when a report lands.

This system connects four layers of activity into a single continuous loop.

### Layer 1: Capture

Designers and researchers observe users in their real environment — on the trading floor, at their desks, in their workflows. Raw observations are captured as lightweight markdown files immediately after the session. No ceremony, no templates that slow you down. Just what happened, who was involved, what tool they were using, and what stood out.

These notes are the foundation. Everything downstream traces back to them.

### Layer 2: Synthesis

Raw notes are valuable but messy. The synthesis layer is where patterns emerge, contradictions surface, and vague impressions become articulated insights.

An AI-powered research agent — running locally in VS Code via GitHub Copilot — reads the observation files and initiates a structured questioning session with the researcher. Rather than summarizing (which risks fabrication), the agent asks targeted questions grounded in the actual data: surfacing patterns across observations, probing gaps, identifying contradictions, and pushing the researcher to articulate what they've seen.

The output of each session is a synthesis file — a dated record of the analytical conversation, key insights, open questions, and design implications. These files accumulate alongside the raw observations, creating a growing body of grounded understanding.

The agent never invents. Every insight is traceable back to a specific observation or a direct statement from the researcher. If the data doesn't support a claim, the system says so.

### Layer 3: Publish

Synthesis doesn't matter if nobody sees it. The publish layer is a lightweight React application hosted internally that presents the current state of design intelligence to the broader team.

Personas, journey maps, workflow documentation, and key findings are rendered as clean, browsable pages — not buried in a folder structure. This is a product, not a wiki. It's designed to be visited, not excavated.

The app integrates with SharePoint via the Microsoft Graph API. Authentication is handled through existing Azure AD single sign-on, so there's zero friction for anyone at the organization. Data storage, comments, and user identity all flow through the Microsoft ecosystem that's already in place.

### Layer 4: Feedback

Every published artifact — a persona, a journey map, a documented pain point — supports inline comments from anyone on the team. Product owners, engineers, other designers, and business stakeholders can add context, challenge assumptions, flag things that don't match their experience, or confirm what they've seen independently.

Comments are visible to everyone and actionable by the research team. When feedback has been addressed — incorporated into the research, logged for future investigation, or determined to be unsupported — it gets marked as resolved and moves out of the active view. The page stays clean and current. The resolved comments remain accessible as a record of how the thinking evolved.

This closes the loop. Feedback from the publish layer flows back into the capture and synthesis layers as new data points, and the system gets richer with every cycle.

## How It Works Day-to-Day

A typical week might look like this.

Monday and Tuesday, you spend time on the trading floor. You watch how merchants interact with pricing tools, how they communicate with originators, how they handle exceptions. After each session, you open VS Code and write a quick observation file. Two minutes, raw and honest.

Wednesday morning, you open Copilot agent mode and say "analyze my notes." The agent reads everything in your observations folder, notices you've captured three new sessions since the last synthesis, and starts asking questions. "You've mentioned merchants switching between two screens in your last two observations — is that the same workflow or different contexts?" You talk through it. Twenty minutes later, you've got a synthesis file with three solid insights and two open questions to investigate next week.

Wednesday afternoon, you update the persona page for the merchant role on the internal app. You add a new behavioral detail and a pain point, both cited back to specific observations. You publish.

Thursday, a product owner sees the updated persona page and drops a comment: "This matches what I heard from the desk in Singapore — they have the same issue with the pricing lag." That's a new data point. You capture it.

Friday, an engineer comments on a journey map: "We actually built a workaround for this step last quarter but nobody uses it." Now you know what to look for next time you're on the floor.

The system gets smarter every week without anyone running a formal research project.

## Technical Architecture

The system is intentionally simple. No custom infrastructure. No heavy dependencies. Everything runs on tools the organization already has or that are trivially adoptable.

**Research workspace** — A VS Code project with a defined folder structure: `/observations` for raw field notes, `/synthesis` for analysis session outputs, `/personas` for persona documents, `/journeys` for workflow and journey map documentation. All files are markdown.

**AI research agent** — GitHub Copilot running in VS Code agent mode with a custom instructions file (`.github/copilot-instructions.md`) that defines the analysis behavior. Supports three modes: Research Analysis (structured synthesis sessions), Quick Capture (rapid observation logging from the field), and Persona Update (evolving personas based on new data). The agent reads and writes to the local markdown files.

**Internal application** — A React app hosted on Azure Static Web Apps (or equivalent internal hosting). Renders personas, journey maps, and research findings as clean, browsable pages. Styled and structured for readability — this is a product experience, not a document dump.

**Data and feedback layer** — Microsoft Graph API connects the React app to SharePoint for data storage, comment management, and user authentication via Azure AD. Comments are stored in SharePoint lists, associated with specific artifacts, and support a resolved/unresolved lifecycle.

**AI-assisted exploration (future)** — The Claude API (or equivalent) can be integrated into the app to allow stakeholders to query the research directly. A product owner looking at a persona could ask "what evidence supports this pain point?" and get an answer grounded in the actual observation files, with citations. This keeps the AI honest and makes the research interactive.

## What This Is Not

This is not a replacement for direct user contact. The system is only as good as the observations that feed it. If nobody is on the floor watching, listening, and capturing, the system is empty.

This is not an AI that generates insights from nothing. The agent's role is to help the researcher think, not to think for them. It asks questions. It surfaces patterns. It never fabricates.

This is not a project with a start and end date. It's an operating model. It runs as long as we're building products for people.

## Why This Matters

The organizations that build the best products are the ones with the deepest understanding of their users. Not a one-time understanding — a continuous, evolving, compounding understanding that gets richer every week.

Most design teams don't have this. They have point-in-time snapshots that decay. They have research buried in folders. They have stakeholders who consumed a finding once and never revisited it.

This system changes that. It turns research from a phase into a practice. It makes user understanding a living asset that the whole team contributes to and benefits from. And it does it with markdown files, an AI agent, and a simple web app.

No heavy tooling. No complex infrastructure. Just a better way of paying attention.
