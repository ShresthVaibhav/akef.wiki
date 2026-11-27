Same token as everything else, no extra login.

```py
pulls = await client.pulls()                          # everything the server still has
recent = await client.pulls(after=date(2026, 11, 1))  # only from that day on
newer = await client.pulls(since=pulls)               # only what's new, merged in
```

`pulls.operators`, `pulls.weapons` and `pulls.gifts` (dossiers and tokens the history also lists), all oldest
first.

## Pity

```py
for p in pulls.pity():
    print(p.name, f"{p.since_six}/{p.hard}", p.banner)
```

| Banner | 6-star at | Second counter |
| --- | --- | --- |
| limited operators | 80, shared between limited banners | 120 for the featured operator, per banner |
| standard | 80 | 300 pulls for the selector |
| beginner | 50 | |
| each weapon banner | 40 | 80 for the featured weapon |

Free pulls (Urgent Recruitment) don't count toward pity. With `after=` pity only sees what it fetched, so use the
full history when the numbers matter.

## Keep a copy

SKPORT pages five pulls at a time, so a full fetch takes about 15 seconds, and the server can stop listing old
pulls later on. Save it and top it up instead:

```py
from pathlib import Path

file = Path("pulls.json")
pulls = akef.Pulls.load(file) if file.exists() else None
pulls = await client.pulls(since=pulls)    # quick, only fetches what's new
pulls.save(file)                           # .json or .csv, picked from the extension
```

CSV has one row per pull: `uid, group, kind, banner, pool_id, pool_name, name, item_id, rarity, is_free, is_new,
pulled_at, seq_id`. Times are UTC.

Pulls remember whose they are. Passing one UID's history to `since=` while fetching another raises `ValueError`
instead of mixing them.

Want it as a picture? [akef-cards](https://github.com/ShresthVaibhav/akef-cards) has a pull history card.
