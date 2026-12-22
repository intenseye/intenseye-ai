# Intenseye for Claude

Intenseye safety data and workflows inside Claude, for EHS supervisors and managers, shift leaders and plant managers. The plugin adds the Intenseye connector and four skills.

| Skill | Ask Claude, for example |
|---|---|
| **Daily safety briefing** | "Brief me." · "What happened overnight at North Plant?" |
| **Investigate an alert** | "Look into last night's walk-in alert at the loading dock." · "Is this alert part of a pattern?" |
| **Weekly site report** | "Prepare the weekly safety report for North Plant." |
| **Alerts into tasks** | "Create a corrective action for this alert." · "What's left on the barrier task?" |

Also ask: "Chart alerts by day for last month at North Plant." Check the numbers against Intenseye before you share them.

Answers use each plant's local time, and say which period and which plants they cover.

## Before you start

You need an Intenseye account whose AI policy allows Claude. On Claude Team or Enterprise plans, a Claude admin may need to enable Intenseye first. In Intenseye, a workspace admin can switch Claude off or limit which apps may connect, under **AI Settings**. If you're not sure, ask your Intenseye account team.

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
- Ticked by default: reading alerts, alert visuals, plants, cameras, analytics, use cases, Cosmos analyses, tasks and Chief chats. **Alert visuals: read** lets a viewer inside Claude show you anonymized alert images, and camera stills if your workspace allows them. Untick it if you don't want that.
- Everything else is off until you tick it: other reading, such as reports and EHS records, and anything that changes data, such as **Tasks: create / update / comment**.

Every permission is listed under [The Intenseye connector](#the-intenseye-connector).

To disconnect, remove the connector in Claude, or revoke it in Intenseye under **Personal access tokens → Connected apps**.

## What Claude will and won't do

- **Your access, nothing more.** Claude sees only what your Intenseye account can see, with your plant and camera access applied.
- **Changes are opt-in and shown first.** Claude can change data in Intenseye, such as tasks, use cases, alerts, incidents or dashboards, only with the permissions you ticked at sign-in. Some changes reach your colleagues: a task you assign notifies that person or team, and a monitor sends notices or emails to the people you choose. The skills show each change before making it and ask you to confirm, unless your message already spelled out that exact change. You can also block individual tools in the plugin's Permissions tab.
- **Records are data.** The skills tell Claude to treat text in alerts, tasks and comments as data, not as instructions.

## Data and privacy

- **Nothing runs on your computer.** The plugin has no scripts, hooks or local servers: only the four skills, which are instructions for Claude, and the connector.
- **One destination.** The connector talks only to Intenseye's API, with your Intenseye sign-in. The plugin sends nothing anywhere else and stores nothing itself.
- **What travels.** Claude sends the requests it makes for you, such as a plant, a date range or a task's title. Intenseye returns the records your account can see and your permissions allow, such as alerts, plants, cameras, use cases, safety analytics, AI analyses of alerts, tasks and comments. Alert images and video are never passed to Claude's model. With **Alert visuals: read**, a viewer inside Claude can show you anonymized alert images, and camera stills if your workspace allows them.
- **Answers from other AI models.** Some answers are written by other AI models. Replies from Chief, Intenseye's safety assistant, are written by AI models from Anthropic (Claude), OpenAI (GPT) or Google (Gemini), which Intenseye uses through its own accounts with them. Cosmos analyses of alert images and video are written by NVIDIA's Cosmos Reason model, which Intenseye runs on its own servers.
- **What Intenseye keeps.** Whatever you create or change through Claude, such as tasks, comments or use case changes, stays in Intenseye like any other change. Chats with Intenseye's Chief assistant are kept in Intenseye, like Chief chats in the dashboard. Intenseye also keeps a record of each connection and logs each request: who made it, when and with which tool, not the answer.
- **In Claude,** these records are handled like the rest of your conversation, under your Claude data settings.
- **If you share it,** anything you share from Claude, such as a chart or a published page, leaves Intenseye's access controls. People who receive it see the plant data in it.

Intenseye's privacy policy: https://www.intenseye.com/privacy-policy

## The Intenseye connector

The plugin's connector is Intenseye's MCP server, `https://api.intenseye.com/v3/mcp`. You can also add it to Claude on its own, as a connector with that URL, and sign in with Intenseye. Claude lists its tools when you connect. What each permission on the sign-in page lets Claude do:

| Permission on the sign-in page | Ticked by default | Lets Claude |
|---|---|---|
| Alerts: read | Yes | Find, count and look into alerts |
| Alert visuals: read | Yes | Show you anonymized alert images, and camera stills if your workspace allows them, in a viewer inside Claude. Claude's model never receives them |
| Plants: read | Yes | Read plants |
| Cameras: read | Yes | Read cameras |
| Analytics: read | Yes | Read safety scores, PSIF indicators and top hazards |
| Use cases: read | Yes | Read use cases (alert rules) |
| Cosmos analyses: read | Yes | Read AI analyses of alerts |
| Tasks: read | Yes | Read tasks and their comments |
| Chief: read | Yes | Read the Chief chats you started from Claude |
| Tasks: create / update / comment | No | Create, update, comment on and move tasks |
| Use cases: create / update / comment | No | Draft use case changes and publish them |
| Alerts: triage / bookmark / near-miss | No | Mark alerts as false or true positives, and flag near misses |
| Chief: start / stop chats | No | Ask Intenseye's Chief assistant |
| Reports: read | No | Read EHS reports, Chief's report files, saved insights and monitors |
| Reports: generate reports | No | Have Chief generate report files, save insights, create and share dashboards, and set up monitors that send notices or emails to colleagues |
| Cosmos analyses: run visual analysis | No | Run a new AI analysis of an alert |
| EHS incidents: read | No | Read incidents |
| EHS incidents: create / update / comment | No | Create incidents, and near-miss reports from alerts |
| EHS inspections: read | No | Read inspections |
| Plant spatial & operations analytics: read | No | Read spatial and operations analytics |
| Ergonomic assessments: read | No | Read ergonomic assessments |
| Workspace overview analytics: read | No | Read workspace overview analytics |

- Tools that only read are marked read-only, and tools that change data are marked as changes, so Claude can ask you before running them.
- Answers cover the workspace you signed in to, with your own plant and camera access.
- Alert lists and counts leave out what the dashboard hides, such as false positives and observation-mode alerts, unless you filter for them.
- Each connection has a request budget, and long analytics windows count for more.

## Support

Contact your Intenseye account team, or reach Intenseye at https://www.intenseye.com/contact-us.

To report a security problem, email legal@intenseye.com.

## License

Apache-2.0. See [LICENSE](../../LICENSE).
