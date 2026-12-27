# ParcelTrack Incident Review

ParcelTrack is a small Python project for inspecting delivery-update logs and reviewing a recorded incident. This repository includes a log formatter, example events, and draft incident notes.

## Run locally

Use Python 3.9 or later. From the repository root, run the following commands. The project uses the Python standard library, so no packages need to be installed. If your system uses `python` for Python 3, substitute it for `python3`.

```bash
python3 check.py records
python3 check.py trace
python3 check.py review
```

- `records` checks that the formatter emits one JSON object per line with `timestamp`, `level`, `request_id`, and `message`, preserving the source values. It reports a field-name mismatch on an untouched checkout.
- `trace` prints the records for request `r17` and the incident events in UTC. It needs the formatter to pass the records check first.
- `review` displays the configuration change record. It does not validate the written timeline or postmortem.

## Repository files

| File | Purpose |
| --- | --- |
| `formatter.py` | Formats each source event as a JSON record. |
| `fixtures/events.json` | Supplies request logs and recorded incident events. |
| `fixtures/change-record.md` | Describes the configuration change and release checks. |
| `timeline.md` and `postmortem.md` | Hold the draft incident notes. |

Commands read local files. They do not start a service or recreate the incident.
