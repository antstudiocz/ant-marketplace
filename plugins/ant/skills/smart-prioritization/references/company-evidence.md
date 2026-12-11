# Company goals and supporting evidence

## Verify the agreed company goal

Use these sources when the missing evidence could change the choice. If a different fact must be settled first, follow [SMART’s clarification guidance](../SKILL.md#choose-the-next-question) and defer setup or fallback requests for sources that cannot resolve it.

When a decision depends on Ant’s company goal, reuse verified wording that still applies. If the user explicitly gives the current agreed wording, either up front or later, use it and attribute it to them when explaining the decision. Their confirmation suffices without a record URL, a lookup or a connection offer. Treat a tentative recollection as unconfirmed. When the current agreed wording is still unclear, look it up before comparing priorities.

1. For the company goal, resolve the company knowledge base profile named or slugged `ant` with `knowledge_base_find_projects`, unless its ID is already known for this connection. The current client or project and the product “Ant brain” have separate scopes. For project-specific evidence, resolve that project's profile separately. Clarify an ambiguous match before searching.
2. Run `knowledge_base_search` in the resolved scope `{type: "knowledge_base_profile", id: <profile id>}`. For the company goal, search for the agreed goal in the relevant period. Open the relevant result with `knowledge_base_get_document` using its numeric document ID and the same scope. Check whose goal it is, whether it was agreed by the responsible owner, and whether it still applies.
3. Cite the goal alongside the decision using the record’s actual link or, if absent, its title and traceable document ID, section or date. A proposed target or meeting note needs confirmation against the owner or authoritative record. If sources conflict or only a draft turns up, say what remains unconfirmed. If the search finds no matching record, report that result and leave open whether the goal has been agreed.

When the goal remains unknown, invite the user to paste the wording if agreed, identify its authoritative record, or confirm that the decision is still pending. Until then, help provisionally using known commitments, deadlines and dependencies. Leave any judgment about which option better serves the company goal open.

## Missing evidence or connections

Keep setup offers brief and in the user’s language. Name the missing source, give the relevant link and one way to continue immediately. Include provisional advice only if the known facts support a concrete next step.

- If the needed Ant Brain MCP tools are missing, lead with a recommendation to connect Ant Brain once, so the team can check the current agreed goal in future decisions. Include the server address and a clickable setup guide for the actual host. Then give one fallback for today: paste the agreed wording or relevant excerpt (the project facts for a project-specific question). A record link suffices only when you can open it and read the evidence with the available tools.
- For example, in Codex: „Doporučuji připojit Ant Brain, abych mohl při rozhodování týmu vždy ověřit aktuální firemní cíl. V [návodu pro připojení MCP v Codexu](https://developers.openai.com/codex/mcp/) použij adresu serveru `https://ant-brain-api.antstudio.app/mcp`. Pro dnešek sem stačí vložit dohodnuté znění cíle.“ For other hosts substitute the [Claude chat connector guide](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) or [Claude Code MCP guide](https://code.claude.com/docs/en/mcp).
- If an existing connection needs sign-in, suggest signing in again. If the intended profile is inaccessible, explain which access is missing. In either case, offer to use the company wording or project facts the user supplies. A successful search with insufficient evidence calls for the source or wording.
- If task status, dependencies or deadlines matter and the relevant Asana read tools are missing, offer to connect Asana with the [Asana MCP setup guide](https://developers.asana.com/docs/mcp-clients) or use the task details the user supplies.
- Skip setup offers for routine work or when available facts answer the question. If the user declines a connection, continue from the available evidence and leave further setup to them.
