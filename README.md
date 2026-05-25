<img align="left" width="64" height="64" src="icon.png?raw=true" alt="Logseq task completion tracker plugin logo" />

# [Logseq](https://logseq.com) task completion tracker plugin

- Logseq plugin for tracking when task was done.
- Useful for gathering weekly\monthly\whatever report.
- Look for "Task Completion" in the Marketplace.

## Features

- Adds a `completed` property to tasks when they are marked done
- Removes the property if the task is moved back to an incomplete marker
- Adds slash command `Completed tasks for the past week` which queries blocks with `completed` property equal one of 7 past days
- Optional plain-text date mode for correct sorting in advanced queries (see below)
- Has settings for optionally including completion time as well as a handful of settings to configure the functionality of the plugin (thanks to @gf3!) See https://github.com/DimitryDushkin/logseq-plugin-task-check-date/pull/17.

![demo](demo2.png)

Settings include:

- **Task markers** - Task markers to track (default: `"DONE, NOW, LATER, DOING, TODO, WAITING, CANCELLED"`)
- **Task markers 'complete'** - Markers that trigger property addition (default: `"DONE, CANCELLED"`)
- **Include date?** - Optionally include date (default: `true`)
- **Completed date property** - Property name for the completion date (default: `"completed"`)
- **Include time?** - Optionally include time (default: `false`)
- **Completed time property** - Property name for the completion time (default: `"time"`)
- **Plain text date (no brackets)?** - Write the date as a plain string instead of a page link (default: `false`) — see below
- **Time format** - Time format when including time (default: `HH:mm`)

![image](https://github.com/DimitryDushkin/logseq-plugin-task-check-date/assets/18397/2b4ba7c3-749a-482d-bc8c-14c4f93f4796)

## Plain text date mode

By default the plugin writes the completion date as a Logseq page reference, e.g. `completed:: [[2026-05-24]]`. This links to the journal page for that day but cannot be sorted correctly in advanced queries ([logseq#7083](https://github.com/logseq/logseq/issues/7083)).

Enabling **Plain text date (no brackets)?** strips the brackets and writes the date as a plain string using your Logseq preferred date format, e.g.:

```
completed:: 2026-05-24
```

**This setting works best when your preferred date format is lexically sortable**, such as `yyyy-MM-dd`. Formats like `do MMM yyyy` ("25th May 2026") will not sort correctly as strings. You can check or change your preferred date format in Logseq under Settings → Editor → Preferred date format.

When using a sortable format, advanced queries can sort results correctly by completion date:

```clojure
#+BEGIN_QUERY
{
 :title "All completed tasks"
 :query [:find (pull ?b [*])
         :where
         [?b :block/marker "DONE"]]
 :result-transform (fn [results]
   (reverse (sort-by
     (fn [b] (str (get-in b [:block/properties :completed])))
     results)))
}
#+END_QUERY
```

### Migrating existing tasks

If you have existing tasks with bracketed dates and want consistent sorting, run this against your graph's markdown files (with Logseq closed):

```bash
find /path/to/your/graph/pages -name "*.md" \
  -exec sed -i 's/completed:: \[\[\(.*\)\]\]/completed:: \1/g' {} +
```

## How to release

1. `npm run build`
2. `git commit -am "up build" && git push`
3. Make release in Github.
