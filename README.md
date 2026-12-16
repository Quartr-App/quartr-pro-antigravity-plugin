# Quartr for Antigravity

Quartr MCP gives Antigravity access to first-party investor relations material from public companies: earnings call transcripts, reports, filings, slide decks, events and standardized financials. Every answer links back to the primary source.

## Requirements

- A [Quartr Pro subscription](https://quartr.com/products/quartr-pro). Student plans are not eligible.
- Quartr MCP is for individual research. To build a product or integration on Quartr data, use the [Quartr API](https://quartr.com/docs).

## Install

From the Antigravity Marketplace:

```sh
agy plugin install quartr@antigravity-plugins-partners
```

Or from this repository:

```sh
agy plugin install https://github.com/Quartr-App/quartr-pro-antigravity-plugin
```

## Sign in

The first time Antigravity uses Quartr, it opens a browser where you approve access and sign in with your Quartr account. There is no API key.

To keep the agent from changing anything in your account, tick **Read-only access** on the consent screen. It can then only use the read tools below.

## Tools

Full reference: [mcp.quartr.com/docs/tools](https://mcp.quartr.com/docs/tools).

| Area | Read | Write |
| --- | --- | --- |
| Companies | `search_companies`, `get_company`, `list_companies`, `list_related_companies`, `list_gics` | |
| Events | `list_events`, `get_event`, `get_event_summary`, `list_event_types`, `list_conferences`, `get_conference` | |
| Documents and transcripts | `search_documents`, `list_documents`, `read_document`, `get_document_summary`, `read_transcript` | |
| Financials | `get_financials` | |
| Watchlists | `list_watchlists`, `get_watchlist` | `create_watchlist`, `rename_watchlist`, `delete_watchlist`, `add_to_watchlist`, `remove_from_watchlist` |
| Keywords | `list_keywords`, `list_keyword_matches` | `create_keyword`, `update_keyword`, `delete_keyword` |
| Saved items | `list_saved_items`, `list_folders` | `save_item`, `remove_saved_item`, `move_saved_items`, `create_folder`, `rename_folder`, `delete_folder` |
| Workspaces | `list_workspaces`, `read_workspace` | `create_workspace`, `write_workspace`, `delete_workspace`, `tag_company_to_workspace`, `untag_company_from_workspace` |
| Search filters | `list_search_filters` | `create_search_filter`, `delete_search_filter` |
| Account | `get_current_user` | |

## Example workflows

- **Earnings recap:** "Summarize Microsoft's latest earnings call. What did management say about AI capex, and how did it change from the previous quarter?"
- **Peer comparison:** "Compare gross margin for Nvidia, AMD and Broadcom over the last eight quarters and link each figure to its report."
- **Calendar prep:** "Which companies on my watchlist report earnings next week? Give me the key questions from their last calls."
- **Theme tracking:** "Find mentions of tariffs in European industrials' earnings calls this quarter."

## Support

- Documentation: [mcp.quartr.com/docs](https://mcp.quartr.com/docs)
- Help: [web-support@quartr.com](mailto:web-support@quartr.com)
