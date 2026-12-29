# AI Resources

A growing collection of useful AI tools, practical workflows, prompts and learning material for building better software. The goal is a reference library, not an exhaustive directory: each resource should explain what it is useful for and where to start.

## Contents
- [Good AI design](#good-ai-design)

## Good AI design

**Design first, implement second.** AI is useful for exploring many possibilities cheaply; the human still chooses what solves the problem well.

Source: [Your Average Tech Bro — My AI Design Workflow To Make Beautiful Apps (And I Respect Your Time)](https://www.youtube.com/watch?v=ZQuQWn6B2DM), published 28 December 2026. The notes below paraphrase the creator's workflow; the prompt and checklist are practical additions.

### Workflow

1. **Collect references.** Before asking an AI to design a screen, look at real interfaces and flows that solve a similar problem. Note why specific interactions, layout, hierarchy and navigation work. [1:00](https://www.youtube.com/watch?v=ZQuQWn6B2DM&t=60s). Use [Mobbin](https://mobbin.com/) or your own collection of products you admire; treat them as pattern references rather than copying branding, assets or exact layouts.
2. **Choose a visual prototyping tool.** Use a dedicated AI design canvas or Claude Artifacts to explore UI independently of production implementation. [2:01](https://www.youtube.com/watch?v=ZQuQWn6B2DM&t=121s). Bring the relevant existing design system and constraints.
3. **Explore at least three different UX approaches.** Ask for each on desktop and mobile. Make the alternatives genuinely different ways of completing the task, not just palette changes. The creator illustrates this using a clarifying-question interaction in Glendy. [4:04](https://www.youtube.com/watch?v=ZQuQWn6B2DM&t=244s).
4. **Combine the strongest ideas.** Choose useful elements across concepts, produce a coherent new version, then iterate. If useful, compare variants from different models. [5:05](https://www.youtube.com/watch?v=ZQuQWn6B2DM&t=305s).
5. **Approve the UX and technical contract before implementation.** Capture the final high-fidelity screens, responsive behavior and system constraints. Only then hand the specification to the coding agent or software factory. [6:32](https://www.youtube.com/watch?v=ZQuQWn6B2DM&t=392s).

The Glendy example compares presenting clarification questions in the chat, docking the interaction above the composer, or asking one question at a time. The purpose of exploring them is to expose different interaction costs, not to generate more screenshots for their own sake.

### Resources featured in the video

| Resource | Purpose | Where to start |
| --- | --- | --- |
| [Mobbin](https://mobbin.com/) | Discover shipped mobile and web UI patterns and flows. | Search for the interaction you need; shortlist relevant examples. [Video 1:00](https://www.youtube.com/watch?v=ZQuQWn6B2DM&t=60s) |
| [MagicPath](https://www.magicpath.ai/) | Collaborative visual prototyping with agents; supports external agent integration. | [Documentation](https://www.magicpath.ai/documentation); create a canvas with side-by-side options. [Video 2:25](https://www.youtube.com/watch?v=ZQuQWn6B2DM&t=145s) |
| [Paper](https://paper.design/) | Design canvas using web standards, with agent access via MCP (Model Context Protocol). | [MCP setup](https://paper.design/docs/mcp); connect your chosen agent to a scoped design file. [Video 2:49](https://www.youtube.com/watch?v=ZQuQWn6B2DM&t=169s) |
| [Magic Patterns](https://www.magicpatterns.com/) | Visual UX exploration and interactive prototyping. | Generate alternatives against your existing design system. [Video 3:14](https://www.youtube.com/watch?v=ZQuQWn6B2DM&t=194s) |
| [Claude](https://claude.ai/) | Generate and iterate interactive UI mockups using Artifacts. | The creator was using Opus 5.5 in December 2026; treat this as a dated preference rather than a permanent ranking. [Video 3:23](https://www.youtube.com/watch?v=ZQuQWn6B2DM&t=203s) |

**Other links in the video:** [Glendy](https://glendy.ai/) is the creator's application used as the example, not a design tool. [Warp Factories](https://docs.warp.dev/factories/) is the sponsored implementation-stage product for coordinating agents and verification; the design workflow does not depend on it. [Sponsor segment](https://www.youtube.com/watch?v=ZQuQWn6B2DM&t=423s).

The links above use direct destinations instead of referral or tracking links. Tool capabilities, pricing and integrations can change; consult the respective documentation. Links and references are not blanket endorsements.

### Reusable prompt: design exploration

```text
Act as a product designer. Explore the UX for [feature] in [product].
The user needs to [goal]. Existing constraints: [design system, platform,
accessibility, data, interaction and technical constraints].
References: [links or permitted screenshots], with notes on what works.

Stay in design mode. Do not modify production code yet.
Create at least three genuinely different interaction approaches.
Show desktop and mobile for each, with realistic example content.
Explain trade-offs: discoverability, friction, information hierarchy,
keyboard and touch behavior, and consistency with existing components.
Include loading, empty, error, and success states where applicable.

Compare the alternatives and ask which elements to keep.
Combine the selected elements into one coherent design.
Stop at the approved prototype and handoff specification.
```

### Design handoff checklist

Before giving a coding agent the implementation task:

- [ ] User goal and primary task flow are clear.
- [ ] At least three distinct concepts explored on desktop and mobile.
- [ ] Selected design and rationale are recorded.
- [ ] Components, tokens, breakpoints, content and relevant edge states specified.
- [ ] Keyboard navigation, focus, readable contrast and usable touch targets considered.
- [ ] API/data requirements, permissions and error behavior agreed.
- [ ] Final prototype or screenshots linked; scope and acceptance criteria explicit.
- [ ] Implementation is checked in a real browser against the approved design and representative states.

## Maintaining this collection

Add new topic sections as useful resources are discovered. Prefer canonical links, cite original creators and recording timestamps where applicable, explain when to use a tool, and distinguish personal experiments from verified results. Avoid storing credentials, private screenshots, or proprietary work in this public repository.
