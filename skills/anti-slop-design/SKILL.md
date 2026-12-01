---
name: anti-slop-design
description: Design simpler web interfaces and critique generic, wordy, or overbuilt designs. Use for new pages, redesigns, and reviews of existing interfaces, including AI-generated designs.
---

# Anti-slop design

Put the task first. Question what the interface makes people read, interpret, or do before they get what they came for.

## Start with the task

1. Identify who uses the page, what they need to learn or do, and what they need before taking the next step. Put that first.
2. Follow the product's design system. If there isn't one, start with one type family, regular and bold weights, up to four type sizes, and one accent. Add what the content, contrast, or interface states require.
3. Show the product or its output, and label samples that could be mistaken for real data. Don't invent customer quotes, logos, or results.

## Cut what doesn't help

- **Copy:** Name the action or result: "Turn receipts into expense records" instead of "Streamline your workflow," or "Upload a receipt" instead of "Get started." Don't use em dashes in UI copy you write. Split the sentence or cut the aside.
- **Sections:** Give each section a different question to answer. Replace "The experience" with "What happens after upload." If an example explains more than a paragraph, show the example and keep only the text that adds context.
- **Helper text:** Keep text that prevents mistakes or explains recovery. Cut text that repeats the label.
- **Layout:** Use a list to scan, a table to compare fields, or cards when separate boundaries help. Try spacing before adding a divider, but keep borders that identify controls. Use pills for filters or statuses, not decoration.
- **Sample content:** Use roles, records, and tasks that fit the product. Write "Approver" when the role matters and the name doesn't.
- **Color tokens:** Name new semantic tokens by role, such as `--text-primary` for body text or `--action-primary-bg` for a button background. `ink` and `ember` are fine as palette names. Follow the project's Tailwind conventions without adding aliases or rewriting working classes for this rule.

## Question familiar defaults

These patterns warrant a look, not an automatic change. Keep choices that clarify the task, communicate state, or express the brand without getting in the way.

- **Eyebrows:** Read the heading without the line above it. Cut the eyebrow if it adds nothing. Keep context that changes how readers understand the heading, such as a step number.
- **Lucide icons:** Question the icon beside every card title or label. Cut icons that repeat the text, and keep those that help users recognize an action or state. If the product already uses Lucide, don't add a second icon set to avoid it.
- **Inter everywhere:** Keep Inter where the product already uses it. If the product has no type system, compare fonts using actual headings, labels, and data. Swapping Inter for Geist or adding Instrument Serif by habit doesn't solve the problem.
- **Three feature cards:** Don't invent a third feature to fill a row. Replace cards like "Fast," "Smart," and "Simple" with a concrete example. Keep cards when they explain distinct capabilities readers need to compare.
- **Mock dashboards:** Don't fill a hero with generic charts and numbers. For an expense app, show a sample receipt next to the expense record it produces. A labeled mockup is fine if it accurately shows the workflow.
- **Decoration:** Question purple gradients, glowing text, pulsing icons, repeated emoji, and elaborate line art. Keep illustrations that explain something. Use motion for feedback or to explain a change, and respect reduced-motion preferences.

## Challenge the rendered design

1. **Check what gets attention.** At narrow and wide widths, use realistic content to compare what stands out first with what the user needs first. A dense table may serve the task better than a sparse card grid.
2. **Try taking something away.** Ask what users lose without a section, label, or visual treatment. Cut what adds nothing, move useful information that arrives too late, and name what's missing.
3. **Lead with the most consequential finding.** Name the element, what it costs the user, and the smallest change worth trying. For example: "The hero shows a dashboard but doesn't show what an upload produces. Replace it with a labeled receipt and the expense record it creates."
4. **Match the scope and evidence.** For a critique, recommend changes without editing and separate what you can see from what you'd have to test. For a revision, check the result at both widths and use the keyboard to complete the main flow. Check focus, contrast, and relevant loading, empty, and error states.
