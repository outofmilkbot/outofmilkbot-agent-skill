---
name: reminder
description: Set, list, move, snooze and delete Telegram reminders through @outofmilkbot, in the user's own chat or a group's. Use when the user says "remind me", "set a reminder", "don't let me forget", "ping me", asks what reminders they have, or wants to move or cancel one, when they want to be reminded at a random or surprise time, and when a deadline, meeting or follow-up comes up in the work that they'd want a nudge for. Reminders arrive in Telegram at their time, with snooze buttons.
---

# Reminders through @outofmilkbot

[@outofmilkbot](https://t.me/outofmilkbot) is a Telegram reminder bot that reads plain sentences in English and Persian. Each chat with it can have a private URL; this skill uses that URL to manage the chat's reminders.

Called as `/reminder` with a request after it, do that request. Called alone, list the upcoming reminders.

## The URL

The URL is a password: anyone with it can read and change that chat's reminders. Read it into a variable in the same command that uses it, and never print it, echo it, log it or write it anywhere else.

- `~/.config/outofmilkbot/url`: the user's own chat. Use this one unless they name a group.
- `~/.config/outofmilkbot/groups/<name>`: a group's chat, one file per group. List the folder to see which groups there are.

Every shell call starts fresh, so each command reads the file again:

```bash
U=$(cat ~/.config/outofmilkbot/url); curl -sS "$U"
```

If the file is missing, or a request answers `410`, tell the user: send `/api` to @outofmilkbot in Telegram, tap **Create URL** (or **New URL**), and run the line it shows to save the URL. In a group, an admin sends `/api` there and continues in private chat.

`GET "$U"` describes the chat: its time zone, local time, default time for dates without one, and whether the bot can reach it.

## Set a reminder

Send the user's own words as plain text. The bot knows their time zone, default time and habits, and understands repeats, Persian and the Jalali calendar, so don't rewrite the time yourself.

```bash
U=$(cat ~/.config/outofmilkbot/url); curl -sS "$U" -d 'call mom tomorrow at 5pm'
U=$(cat ~/.config/outofmilkbot/url); curl -sS "$U" -d 'standup every weekday at 9:30'
U=$(cat ~/.config/outofmilkbot/url); curl -sS "$U" -d 'pay rent on the last day of every month'
U=$(cat ~/.config/outofmilkbot/url); curl -sS "$U" -d 'sync with Sam friday 3pm London time'
```

Every answer is JSON. Tell the user what was set, from `summary`. If `alt` isn't null, the bot had to choose between two readings (am or pm, this Friday or next, which zone "IST" means): say which one it took and offer the other.

### Random times

The bot can pick the time itself and keep it secret. Send the words as they are, and never pick a random time yourself:

```bash
U=$(cat ~/.config/outofmilkbot/url); curl -sS "$U" -d 'stretch at a random time tomorrow between 9 and 17'
U=$(cat ~/.config/outofmilkbot/url); curl -sS "$U" -d '3 random times a day drink water'
U=$(cat ~/.config/outofmilkbot/url); curl -sS "$U" -d 'call grandma on a random day next week at 5pm'
U=$(cat ~/.config/outofmilkbot/url); curl -sS "$U" -d 'every 1 to 3 hours check my posture'
```

Vague words count as random too ("sometime tomorrow", "at some point this week", "یه وقتی"), and "around 5pm" is somewhere from 16:30 to 17:30. Without hours it stays between 9:00 and 22:00, and without a day it's in the next 7 days. When the user wants an exact time, send one.

For these, `at` and `at_ms` are null and `random` has the range: `{"from": ..., "to": ..., "hours": ["09:00", "22:00"]}`, where `hours` is set only when the range covers several days. That isn't an error, and the reminder is set. Tell the user the range, from `summary`. The picked time can't be read anywhere, so don't guess it or look for it. For other reminders `random` is null.

### Exact fields

Prefer sentences. Send exact fields only when the time comes from data rather than from the user's words, like a calendar event or a deploy time:

```bash
U=$(cat ~/.config/outofmilkbot/url); curl -sS "$U" -H 'content-type: application/json' -d '{
  "text": "Prep for design review",
  "at": "2026-12-23T14:30:00+01:00",
  "url": "https://calendar.example.com/event/123"
}'
```

JSON fields, all optional except one of `text` or `at`:

- `text`: the sentence. With `at` or `every`, it's only the title and isn't searched for a time.
- `at`: ISO 8601. With an offset it's exact; without one it's the chat's local time. A phrase like "tomorrow 9am" or "sometime tomorrow" works too.
- `every`: a repeat, as a phrase ("every Monday at 10", "every day at a random time between 10 and 20") or an RRULE ("FREQ=WEEKLY;BYDAY=MO;BYHOUR=10"). RRULE ordinals like 1MO aren't supported; use a phrase for those. A random `at` can't go with `every`: put the random part in `every`.
- `url`: a link (the email thread, the PR, the meeting) shown as a button on the reminder. Add one whenever there's a source.
- `silent`: true to deliver it without a sound.

Add `?dry=1` to the URL to see how something would be read, without saving it.

## Find, change, delete

```bash
U=$(cat ~/.config/outofmilkbot/url); curl -sS "$U/reminders"            # upcoming and paused, soonest first (random ones by their range)
U=$(cat ~/.config/outofmilkbot/url); curl -sS "$U/reminders/ID"
U=$(cat ~/.config/outofmilkbot/url); curl -sS -X PATCH "$U/reminders/ID" -H 'content-type: application/json' -d '{"text": "call mom friday 6pm"}'
U=$(cat ~/.config/outofmilkbot/url); curl -sS -X PATCH "$U/reminders/ID" -H 'content-type: application/json' -d '{"title": "Call mom and dad"}'
U=$(cat ~/.config/outofmilkbot/url); curl -sS -X PATCH "$U/reminders/ID" -H 'content-type: application/json' -d '{"status": "paused"}'
U=$(cat ~/.config/outofmilkbot/url); curl -sS -X POST "$U/reminders/ID/snooze" -d 'in 2 hours'
U=$(cat ~/.config/outofmilkbot/url); curl -sS -X DELETE "$U/reminders/ID"
```

`/reminders` takes `?status=` (any of active, paused, stalled, done, comma separated), `?limit=` (up to 200) and `?cursor=` (from `next_cursor`).

`PATCH` with `text` reads the whole sentence again and replaces both the title and the schedule. `title` only renames. `at`, `every`, `url` and `silent` work as they do when creating. `status` is `paused` or `active`, for repeats only. To take the other reading from `alt`, send `{"at": alt.at}` for a one-off, or `{"text": ...}` with the time spelled out ("7am") for a repeat. When `alt.at` is null the other reading is random too: send `{"text": ...}` with it spelled out ("around 5am").

Ask the user before deleting, and before changing a reminder they didn't mention.

## Errors

- `422 no_time`: the sentence had no time in it. Ask the user when, then send it again.
- `422 past`: the time has passed. `suggestion` has the same time on the next day; offer it.
- `422` with another `error`: `message` says what was wrong with the request.
- `404`: no such reminder in this chat.
- `410 rotated`: the URL was replaced or revoked. Tell the user how to get a new one (see "The URL").
- `429 daily_limit`: the chat made too many reminders today. Stop and tell the user.

Don't retry a request that succeeded. The same request again within 10 minutes returns the reminder already made, with `"duplicate": true`.

A reminder with `"reachable": false` is saved, but the bot can't write to that chat (the user blocked it, or it left the group). It goes out once the chat is back.
