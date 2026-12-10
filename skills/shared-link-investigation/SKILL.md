---
name: shared-link-investigation
description: Investigate links and posts the user shares by reading the full content first and verifying claims against primary sources.
---

# Investigate Shared Links

## Read what was actually shared

- Treat a bare link or post the user sends as an investigation request, not as an adoption question. Curiosity is the reason it was sent, so find out what it contains before judging it.

- Fetch the full content of every shared item before reporting on it. Follow the thread, the quoted post, the linked document and the article body rather than stopping at a headline or a preview.

- Read image posts as content, not as decoration. Fetch the attached images and read screenshots, diagrams and summary cards before describing what they show.

- Mark anything you could not fetch as unread in the report itself. Never describe, summarize or dismiss content that no fetch actually returned.

- Name the route that produced each item when it matters, such as a connector fetch, a search result or a browser read. A search snippet is a lead, not the content.

## Verify claims before judging

- Check the load bearing claims against primary or official sources. Pricing, limits, licensing, data handling and eligibility claims need the provider page, the repository or the official document, not another post repeating them.

- Separate what the source claims, what you verified and what remains unconfirmed. Keep those three apart in the report instead of blending them into one verdict.

- Check whether the thing duplicates, replaces or extends what is already installed or connected. Say which existing tool it overlaps and where it genuinely differs.

- Note cost, account requirements and data handling when a tool or service is involved. Flag anything that sends user data to a third party or needs a paid key.

- Run independent items in parallel when several links arrive together. Give each item the same treatment so one unread item does not hide behind the others.

## Report contents before evaluation

- Lead with what each item actually says and what you verified. Put the findings first and keep speculation out of the summary.

- Give an adopt or skip recommendation only when the user asks for one. When they do ask, ground it in the verified findings and the overlap with existing tools.

- Present a third party skill, connector or service before installing it. Cover what it does, what it costs, the risks and how it differs from what is installed, then wait for the user go ahead.

- End with the concrete next step the findings support, such as a trial, a watch or no action. Leave unconfirmed items named as unconfirmed rather than quietly dropping them.

## Available connectors

- [X Thread (no browser)](~/workspace/custom-connectors/custom.x_thread/CONNECTOR.md) for reading the full text, thread, quotes and article body of a shared X post, including its attached images.

- [Parallel](~/workspace/custom-connectors/custom.parallel/CONNECTOR.md) for searching the web and fetching pages when checking a claim against its primary source.

- [Exa](~/workspace/custom-connectors/custom.exa/CONNECTOR.md) for a second search and fetch route when one source is thin, rate limited or one sided.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user what caught their eye when a link arrives with no context and the content supports several readings. One short question beats a guessed intent.

- Save verified source material into the place the user already keeps research when the topic will recur. A later question then starts from the sources instead of a fresh search.

- Revisit a skipped item when its price, limits or maintenance change. A skip based on stale facts should not harden into a permanent verdict.
