# CalDAV plugin for Stavrobot

Manage calendars, events, and todos on any CalDAV server.

## Installation

Ask Stavrobot:

> Install the plugin at https://github.com/stavrobot/plugin-caldav.git

Then configure it with your CalDAV server credentials:

- **server_url**: Your CalDAV server base URL (e.g. `https://caldav.example.com`)
- **username**: Username for authentication
- **password**: Password for authentication
- **default_timezone** (optional): IANA timezone name (e.g. `Europe/Athens`) used
  for datetimes passed without an offset. Defaults to `UTC`.
- **freebusy_excluded_calendars** (optional): comma-separated calendar names
  ignored by `free_busy` (case-insensitive). Defaults to `Birthdays,Namedays`;
  set it to an empty string to exclude no calendars by name.

## Timezones

Event and todo times are stored with an explicit timezone whenever possible:

- A datetime with an offset (`2026-09-28T21:00:00+03:00`) is converted to the
  target zone, preserving the instant.
- A bare datetime (`2026-09-28T21:00:00`) is interpreted as wall-clock time in
  the target zone: the tool's `timezone` parameter if given, otherwise
  `default_timezone`, otherwise `UTC`.
- A date-only value (`2026-09-28`) is an all-day event or due date.

Events and todos read back are reported with an ISO 8601 offset (zoned, UTC,
or legacy fixed-offset times), as a bare time when floating, or as a date when
all-day, together with a `timezone` field describing the zone.

## Development

Tests use iCal text fixtures and never contact a CalDAV server. Run them with:

```sh
uv run --with pytest --with caldav --with icalendar --with tzdata --with recurring-ical-events pytest
```

## Tools

### Calendars

| Tool | Description |
|---|---|
| `list_calendars` | List all calendars on the server |
| `create_calendar` | Create a new calendar |
| `delete_calendar` | Delete a calendar by name |

### Events

| Tool | Description |
|---|---|
| `list_events` | List events in a calendar, optionally filtered by date range |
| `free_busy` | List busy time blocks across all event calendars, without event details |
| `get_event` | Get a single event by UID |
| `create_event` | Create an event |
| `update_event` | Update an existing event's fields |
| `delete_event` | Delete an event by UID |

### Todos

| Tool | Description |
|---|---|
| `list_todos` | List todos in a calendar, optionally filtered by status |
| `create_todo` | Create a todo |
| `update_todo` | Update an existing todo's fields |
| `complete_todo` | Mark a todo as completed |
| `delete_todo` | Delete a todo by UID |

## Approvals

On a Stavrobot version that supports tool approvals, `delete_calendar`, `delete_event` and `delete_todo` need your approval for every call. Deleting a calendar also deletes the events and todos in it. When the agent makes a call, nothing is deleted until you approve, and Stavrobot sends you an approval request. You can approve that one call, or allow the tool as a whole for 1 hour, for 1 day, or always. You can see and revoke approvals on the `/approvals` page of the web interface.

Each of the three tools has its own approvals: allowing one does not allow the other two. The other tools need no approval.

Older Stavrobot versions ignore this setting and delete calendars, events and todos without asking.

## License

AGPL-3.0. See [LICENSE](LICENSE).
