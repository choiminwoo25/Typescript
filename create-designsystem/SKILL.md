---
name: create-designsystem
description: Build a project design system from at least three moodboard images and three brand references for color, typography, and layout/components; deliver a root DESIGN.md and visual HTML board.
---

# Create a Design System

Create a coherent, project-specific design system from user-provided visual references and three role-based brand references. Keep the workflow conversational: gather and validate inputs first, then synthesize them into rules and a visual review board.

## 1. Gather and validate the moodboard

- Inspect any images or image paths the user already supplied. If fewer than three usable references are available, ask them to provide at least three images before proceeding.
- A usable reference must open successfully and show a visual mood, interface, product, typography, color, material, or layout relevant to the intended design. If an image is unreadable, corrupted, unrelated, or too ambiguous to guide a decision, explain which reference needs replacing and ask for a clearer or more relevant image. Do not silently count unusable images.
- Ask what product, audience, or experience the system is for if that context is not inferable from the project or request. Continue only when the references and project intent give enough direction to make defensible design decisions.

## 2. Gather and validate three brand references

Ask the user to choose one brand for each role:

1. Color palette and color behavior.
2. Typography and visual style.
3. Layout, spacing, and component design.

The roles can use three different brands, or one brand can cover multiple roles if the user explicitly chooses that. Clarify ambiguous names (for example, a product family versus a specific site or era) before treating them as sources. A brand reference is usable when there is an inspectable design guide, design-md, or clear source material that supports the requested role. If a selected source is missing, inaccessible, or too thin for that role, tell the user what is missing and ask them to select a replacement or authorize a source search; do not invent brand rules.

### AWESOME DESIGN discovery and selection

- First inspect the current project and its supplied reference folders for usable awesome-design material. Reuse an existing local copy when available.
- If no usable material is available, follow the user's requested source at `https://github.com/VoltAgent/awesome-design-md.git`: retrieve the repository to a temporary location in or adjacent to the project, then inspect its index and brand design documents. Do not install dependencies or change the application to inspect the repository. If network restrictions prevent retrieval, explain the blocker and ask whether to enable an allowed download method; do not pretend the repository was inspected.
- Present a short, relevant candidate list grouped by the three roles. For each candidate show the brand/source name, the available document path, and a brief evidence-based cue (such as dominant colors, font character, or layout pattern). Keep the list small enough to compare; include alternatives when source coverage is incomplete.
- Explain how to make the selection: choose one candidate in each role (color / typography / layout-components), optionally reuse a brand across roles, and state any quality or mood preference. Offer a concise recommendation grounded in the images and project goal, but leave the final selection to the user unless they ask you to choose.
- If the user sends an ambiguous selection, or the selected reference does not contain usable material for its role, point out the exact gap and ask again with viable choices. Do not proceed until all three roles have usable, identified sources.

## 3. Synthesize the rules

- Compare the visual references with the selected brand sources. Derive a unified system suited to the user's product rather than copying one brand wholesale.
- Resolve conflicts explicitly in favor of the user's moodboard and product needs. Keep decisions traceable: add a short source marker next to each meaningful decision (for example, `from A: PlayStation`, `from B: Nintendo`, `from C: Apple`, or `from moodboard image 2`). When combining sources, list all relevant source markers.
- Define light and dark theme colors with HEX values and semantic roles. Include readable foreground/surface pairings and interaction/status colors appropriate to the design.
- Define typography for the actual writing system(s) in the project. For Korean interfaces, use Korean-capable system fallback stacks and choose sizes, line heights, and wrapping behavior that remain readable at desktop and mobile widths.
- Define spacing, content widths, responsive breakpoints, desktop/mobile layout behavior, and the key components implied by the project. Make responsive decisions for the whole website, not just an isolated hero.
- Separate evidence-based source guidance from project-specific adaptations. Do not claim that an inferred choice is directly specified by a source.

## 4. Deliver the reviewable outputs

- Create or update `DESIGN.md` in the project root. Organize it so a developer can apply color, typography, layout, component, and responsive rules without guessing. Include short source attribution beside each decision.
- Create a self-contained `design-board.html` in the project root that visually summarizes the resulting rules: theme swatches with HEX labels, typography samples using real project copy, desktop and mobile layout examples, and representative component treatments. Use inline CSS and no external libraries so it opens directly in a browser.
- Keep the HTML board consistent with the written `DESIGN.md`; update both when the rules change. Do not modify application code unless the user separately requests implementation.
- Finish by linking both files and briefly naming the input sources used. If the HTML cannot be opened in the current environment, give its full local path so the user can open it in a browser.
