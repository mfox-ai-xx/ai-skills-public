---
name: verified_tool_comparison
description: Compare AI tools, apps and subscriptions on verified current terms and same-task evidence before recommending one.
---

# Compare Tools on Verified Terms

## Fix the comparison frame first

- Name the exact job the tools are being compared for before ranking them. A tool that wins at one job can lose at the job the user actually has.

- Check what the user already has connected or installed on each side of the comparison. Never assume a capability belongs to only one tool or one assistant without checking the current inventory.

- Ask what the user already uses when the inventory is unclear and the answer would change the ranking. One short question beats a ranking built on a stale picture of their stack.

- State the criteria and their rough weight before scoring. Cost, limits, quality on the real task and switching effort usually matter more than feature count.

## Verify current terms from primary sources

- Read the provider pricing, limits and terms pages for every option before comparing. Search snippets and third party roundups are leads, not evidence.

- Record the limits that actually bind in use, such as monthly caps behind a daily allowance, model or tier restrictions on free credits, refresh timing and its timezone, and eligibility rules for student or trial offers.

- Date every volatile figure in the report. Prices, caps and free tiers change, and an undated number hardens into a false fact.

- Mark any term you could not verify on a primary source as unconfirmed. Never fill a gap in one option with an assumption while holding the other option to verified facts.

## Compare on the same task, or say it is unmeasured

- Run the same representative task or query through each option when quality is the claim. Compare the outputs side by side on accuracy, sources, speed and cost per use.

- Label a quality claim as unmeasured when no same-task test was run. Never call a native feature strongest or a tool best from intuition about how it is built.

- Separate verified facts, measured results and judgement in the report. A recommendation may rest on judgement, but the user should see which part is which.

- Recompute any total the comparison depends on, such as credits per month or cost per year. A daily figure multiplied out can hide a monthly cap that changes the verdict.

## Recommend with the full lifecycle cost

- State what happens when a free period, student discount or trial ends, including the price after it and how hard it is to leave. A free core tool that becomes a paid dependency is a different offer from a permanently free one.

- Prefer a permanently free or already paid home for core infrastructure when the paid successor adds cost without adding capability. Suggest delaying redemption of a one time free period when starting it now wastes it.

- Present a third party skill, connector or service before installing or connecting it. Cover what it does, what it costs, the risks and how it differs from what is installed, then wait for the user go ahead.

- End with the concrete next step the evidence supports, such as a bounded trial on one real task, a watch for a price change or no action. Name what result would change the recommendation.

## Available connectors

- [Parallel](~/workspace/custom-connectors/custom.parallel/CONNECTOR.md) for searching the web and fetching provider pages when verifying current pricing and limits.

- [Exa](~/workspace/custom-connectors/custom.exa/CONNECTOR.md) for a second search and fetch route when one source is thin or one sided.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Trial the leading option on one real task with a fixed budget of time or credits before adopting it. A small measured trial settles quality claims that feature lists cannot.

- Keep the current tool and revisit the comparison when a price, cap or model changes. A skip based on verified terms today should not harden into a permanent verdict.

- Split the job across tools when each wins a different part. Routing heavy work to the tool with spare capacity often beats crowning one winner.
