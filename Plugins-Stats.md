# Stats Plugin

A Tasku statistics dashboard. Shows a live breakdown of your tasks by status, priority, and project count.

![Stats plugin](images/stats.png)

---

## Installation

```sh
mado plugin install stats
```

Requires [Tasku](https://github.com/tomdringer/tasku) to be installed. Restart Mado to activate the panel.

---

## What it shows

| Metric | Description |
|--------|-------------|
| Total | All tasks across all projects |
| Overdue | Tasks past their due date |
| Projects | Number of active projects |
| Todo | Tasks not yet started |
| In Progress | Tasks actively being worked on |
| Done | Completed tasks |
| Cancelled | Tasks marked cancelled |
| Low / Medium / High / Urgent | Task counts by priority |

---

## FAQ

**The panel is blank.**
Tasku must be installed (`gem install tasku`) and have at least one task. Run `tasku stats` in a terminal to verify it works.

**Stats look out of date.**
The panel refreshes automatically every 30 seconds. It also refreshes when it receives a workspace switch event from Mado.

**There is no config for this plugin.**
Stats has no configuration — it reflects whatever is in your Tasku database.
