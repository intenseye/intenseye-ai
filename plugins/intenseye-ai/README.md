# Intenseye for Claude

Intenseye safety data and workflows inside Claude, for EHS supervisors and managers, shift leaders and plant managers. The plugin adds the Intenseye connector and four skills.

| Skill | Ask Claude, for example |
|---|---|
| **Daily safety briefing** | "Brief me." · "What happened overnight at North Plant?" |
| **Investigate an alert** | "Look into last night's walk-in alert at the loading dock." · "Is this alert part of a pattern?" |
| **Weekly site report** | "Prepare the weekly safety report for North Plant." |
| **Alerts into tasks** | "Create a corrective task for this alert." · "What's left on the barrier task?" |

Also ask: "Chart alerts by day for last month at North Plant." Check the numbers against Intenseye before you share them.

Answers use each plant's local time, and say which period and which plants they cover.

## Before you start

You need an Intenseye account whose AI policy allows Claude. On Claude Team or Enterprise plans, a Claude admin may need to enable Intenseye first. If you're not sure, ask your Intenseye account team.

## Install

**Just the connector:** find **Intenseye** in Claude's directory and connect it. You can ask about alerts, scores and tasks without the plugin.

**The plugin, in the Claude app and Cowork:** in Claude, open **Customize → Plugins**, find **Intenseye** and install it. Then open the plugin's **Connectors** tab and connect Intenseye.

**The plugin, in Claude Code:**

```
/plugin marketplace add intenseye/intenseye-ai
/plugin install intenseye-ai@intenseye-ai
```

Then run `/mcp`, pick `plugin:intenseye-ai:intenseye` and sign in.

## Sign in

Connecting opens Intenseye's own sign-in page, where you choose what Claude may do.

- Check that the page shows the right workspace.
- Reading is ticked by default: alerts, plants, cameras, analytics, use cases, Cosmos analyses and tasks.
- To let Claude create and update tasks, also tick **Tasks: create / update / comment**.

To disconnect, remove the connector in Claude, or revoke it in Intenseye under **Personal access tokens → Connected apps**.

## What Claude will and won't do

- **Your access, nothing more.** Claude sees only what your Intenseye account can see, with your plant and camera access applied.
- **Changes are opt-in and shown first.** Claude can change tasks only if you ticked the task permission at sign-in. The skills show each change before making it and ask you to confirm, unless your message already spelled out that exact change. You can also block individual tools in the plugin's Permissions tab.
- **Records are data.** The skills tell Claude to treat text in alerts, tasks and comments as data, not as instructions.

## Data and privacy

- **Nothing runs on your computer.** The plugin has no scripts, hooks or local servers: only the four skills, which are instructions for Claude, and the connector.
- **One destination.** The connector talks only to Intenseye's API, with your Intenseye sign-in. The plugin sends nothing anywhere else and stores nothing itself.
- **What travels.** Claude sends the requests it makes for you, such as a plant, a date range or a task's title. Intenseye returns the records your account can see: alerts, plants, cameras, use cases, safety scores, AI analyses of alerts, tasks and comments. Alert images and video are not shared with Claude; camera snapshots come as links that expire.
- **What Intenseye keeps.** Tasks and comments you make through Claude stay in Intenseye like any others. Intenseye also keeps a record of each connection and logs each request: who made it, when and with which tool, not the answer.
- **In Claude,** these records are handled like the rest of your conversation, under your Claude data settings.
- **If you share it,** anything you share from Claude, such as a chart or a published page, leaves Intenseye's access controls. People who receive it see the plant data in it.

Intenseye's privacy policy: https://www.intenseye.com/privacy-policy

## The Intenseye connector

The plugin's connector is Intenseye's MCP server, `https://api.intenseye.com/v3/mcp`. You can also add it to Claude on its own, as a connector with that URL, and sign in with Intenseye. Its tools:

| Area | Tools | Permission on the sign-in page |
|---|---|---|
| Plants | `list_facilities`, `get_facility` | Plants: read |
| Cameras | `list_cameras`, `get_camera` | Cameras: read |
| Alerts | `list_alerts`, `get_alert`, `count_alerts` | Alerts: read |
| Use cases | `list_use_cases` | Use cases: read |
| Cosmos analyses | `list_cosmos_analyses` | Cosmos analyses: read |
| Safety indicators | `get_safety_score`, `get_safety_score_series`, `get_use_case_safety_scores`, `list_facility_safety_scores`, `list_top_hazards`, `get_psif_metrics`, `get_psif_metrics_series`, `get_psif_density` | Analytics: read |
| Tasks | `list_tasks`, `get_task`, `list_task_comments`, `list_task_changes`, `get_task_by_external_id` | Tasks: read |
| Task changes | `create_task`, `update_task`, `add_task_comment`, `start_task`, `complete_task`, `reopen_task`, `verify_task` | Tasks: create / update / comment |

- Read tools are marked read-only. Write tools are marked as changes, and `update_task` as a change that overwrites data, so Claude can ask you before running them.
- Answers cover the workspace you signed in to, with your own plant and camera access.
- Alert lists and counts leave out what the dashboard hides, such as false positives and observation-mode alerts, unless you filter for them.
- Each connection has a request budget, and long analytics windows count for more.

## Support

Contact your Intenseye account team, or reach Intenseye at https://www.intenseye.com/contact-us.

To report a security problem, email legal@intenseye.com.

## License

Apache-2.0. See [LICENSE](../../LICENSE).
