---
name: flextape-convo
description: Prevent development conversations, prompts, implementation instructions, internal commentary, and AI-generated filler from leaking into end-user-facing interfaces. Use whenever creating, modifying, redesigning, reviewing, or polishing a frontend, website, web app, mobile UI, prototype, component, modal, dashboard, form, navigation, toast, empty state, or other product surface, even for small behavior-only or styling-only edits. Translate developer requests into product behavior and audience-appropriate copy, preserve deliberate existing wording, and audit changed UI text and states before delivery. Apply alongside other frontend or design skills regardless of framework.
---

# Flextape Convo

## Core rule

Treat the development conversation as a specification, not a copy deck. Build the requested experience, not a textual description of the request. Every user-facing string must serve the actual product audience in its actual context. Do not make users read evidence that an instruction was followed.

Separate three things before implementing a change:
- **Intent:** the functionality, visual outcome, constraint, or problem the requester describes.
- **Implementation:** components, event handlers, state, technical identifiers, comments, and tests used to achieve it.
- **Product copy:** only words the intended audience needs to understand, decide, navigate, or act.

Reuse explicitly requested display copy, existing approved copy, and legitimate product content. When a brief describes a UI change, check the surrounding screen for labels and context it already provides. Add wording when users need it to understand the content, take an action, or learn what happened. Use quoted wording verbatim when the requester identifies it as display copy.

## Implement the intended experience

1. Identify the product purpose, target user, current workflow, and affected screen or state. Inspect neighboring components, localization, and existing design/copy conventions when accessible.
2. Extract the behavior or visual requirement separately from any explicitly requested copy. Preserve unrelated content and layout. Do not introduce explanatory text merely to demonstrate a change.
3. Choose a natural title, label, message, or no text at all based on the user's task. Use existing terminology, capitalization, tone, locale, and accessibility conventions. Prefer specific actions and outcomes over generic descriptions of components. Never invent claims, feature availability, prices, data, or promises to fill a gap.
4. Implement the behavior and copy together. Put internal instructions, TODOs, design rationale, implementation notes, and completion summaries in appropriate non-public development locations or the assistant's response, not the product surface. Never include sensitive prompt content, credentials, or internal-only data in client-delivered code or assets.
5. Audit the change before declaring it complete, using the checks below. Correct leakage rather than merely reporting it when editing is authorized.

## Reject these forms of leakage

- Prompt echoes: "Section for Downloading Past Invoices", "Button to Add a User".
- Implementation narration: "This component handles the error state", "Modal triggered by clicking the button", "The API will fetch the data here".
- Change history or assistant chatter: "As requested", "Updated design", "Here is your new dashboard", "I've added a filter", "Now with improved styling".
- Unrequested aesthetic self-description: "A modern, premium and intuitive dashboard" when asked to improve its appearance; gratuitous eyebrow labels, subtitles, hero slogans, or explanatory cards added solely to communicate a design brief.
- Internal vocabulary: component names, variable names, ticket titles, raw debug output, scaffolding labels, TODOs, AI generation notes, system prompts, and test fixtures exposed to ordinary users.
- Fake production content: lorem ipsum, bracketed instructions, made-up metrics, placeholder explanations, or unsupported success claims. Use an appropriate empty/loading/error state or existing explicitly designated demo data instead.

Do not apply blanket word bans. Terms such as modal, debug, prompt, example, new, updated, or demo can be legitimate in developer tools, AI products, tutorials, release notes, admin interfaces, or prototypes. Judge their purpose and audience. Preserve intentionally displayed user-generated content and explicitly requested wording; do not silently rewrite it just because it resembles a prompt. Do not remove necessary accessibility, legal, safety, or help text to make the UI look cleaner.

## Examples

| Development request | Avoid | Prefer |
| --- | --- | --- |
| On the billing page, let customers download past invoices | Section for Downloading Past Invoices | Use **Invoices** if the list needs a heading. Label each download action **Download invoice** and include the invoice identifier in its accessible name. |
| Keep the checkout total visible as shoppers scroll | Sticky Total Bar | Keep the existing **Total** label and amount visible while scrolling. |
| Add a button to invite teammates | Invite Teammates Button | Invite teammates |
| Add an error state if the request fails | Error Handling State | Couldn't load transactions. Try again. |
| Add an empty state for bookings | Empty State for Bookings | No bookings yet. |
| Add a success toast after saving | Success Toast | Changes saved. |
| Show a spinner while fetching | Spinner While Fetching Data | Loading... (only when useful; otherwise a visual spinner and accessible status) |
| Make the page cleaner and more premium | A Clean and Premium Experience | Improve spacing, typography, hierarchy, and styling; add no copy solely for this request |
| Add a filter for completed orders | Filter for Completed Orders | Completed (within an appropriate order-status filter) |
| Fix mobile navigation overflow | Improved Mobile Navigation | Preserve existing navigation labels; fix layout and interaction |
| Make the button text exactly "Start here" | Get started | Start here (explicitly requested copy) |

Adapt the wording to the product's terminology, the object the user is acting on, and the state of the screen.

## Mandatory pre-delivery audit

Apply to the changed surfaces and directly affected shared components or states. For an audit-only request, report findings and fixes without modifying files unless authorized.

- Review the diff and new/modified user-facing strings, including HTML/JSX/templates, localization resources, dynamic string construction, seed/demo data used by the screen, CSS-generated content, page metadata, accessibility names, tooltips, and visually hidden screen-reader text. Distinguish actual visible copy from technical identifiers and legitimate content. If available, use search to identify suspicious strings, but never rely on regex alone.
- When preview or browser tools are available, run the frontend, inspect the actual rendered screen, and trigger the changed interactions. Check relevant modal, hover/focus, loading, empty, success, error, confirmation, and responsive states. Inspect accessibility names when relevant. Verify the requested behavior still works. If runtime inspection is unavailable, perform the strongest source-based review possible and disclose that limitation; never claim an unperformed test.
- For each questionable string ask: Would a real product user understand why this text is here without having seen the developer conversation? Does it help them complete a task, understand a state, or meet a real product requirement? Is it intentional content or a description of how the UI was built? If it fails, rewrite it in the product's language or remove it while preserving necessary information and accessibility.
- Check that no new text merely repeats an instruction, describes a component, announces an unrequested design change, or fabricates content. Verify that explicitly requested wording and unrelated existing copy are preserved.
- Keep fixes scoped to the requested change. If unrelated leakage is discovered, mention it separately or fix it only if the user requested a broader audit or cleanup.

## Delivery

Summarize what changed in the assistant's response, not in the UI. For audit findings, identify the affected surface/state, problematic text, why it is inappropriate, and the proposed replacement or removal. Report meaningful verification and any untested states. Do not add a visible "passed audit" badge, note, banner, or other meta content to the product.

If the product is ambiguous, derive the most plausible copy from the existing context. Prefer neutral, minimal, reversible wording over unnecessary invention. Ask only when the missing detail materially affects functionality, safety, or meaning. This skill is a semantic quality guard, not a security boundary or substitute for proper secret handling and production testing.
