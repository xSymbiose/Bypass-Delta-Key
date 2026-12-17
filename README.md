# Delta Key Bypass

**How it works and how to reproduce it**

## 1. The ticket

The Delta link looks like:

```text
https://auth.platorelay.com/a?d=TICKET
```

That `d` value is your session ticket (33+ characters). Everything is derived from it.

## 2. The core flaw

To pass a checkpoint, Platoboost wants two AES-128-CTR encrypted blobs: `meta` and `stream`.

The problem is the encryption keys aren't secret. They're just slices of the public ticket.

| Blob | Key | IV |
|---|---|---|
| `meta` | `ticket[0:16]` | `ticket[16:32]` |
| `stream` | `ticket[1:17]` | `ticket[17:33]` |

The keys and IVs are the raw ASCII bytes of those slices.

## 3. What you encrypt

You encrypt fake browser proof:

**Meta**

```json
{
  "browserInfo": [
    {
      "screen": "390x844",
      "ua": "MOBILE_UA",
      "time": "TIMESTAMP"
    }
  ]
}
```

**Stream**

```json
{
  "events": [
    {
      "event": 1,
      "data": {
        "time": "TIMESTAMP"
      }
    }
  ]
}
```

Encrypt each with its own key/IV and output it as hex. That's your "I completed the step" proof.

## 4. The flow

Repeat for each checkpoint.

**First, get the checkpoint metadata**

```http
GET /api/session/metadata?ticket=
```

This gives you the checkpoint count and the service ID (it's in `activeRevenueProfile.service`).

**Then, submit the checkpoint**

```http
PUT /api/session/step?ticket=&service=
```

With the body:

```json
{
  "captcha": null,
  "meta": "ENCRYPTED_META",
  "stream": "ENCRYPTED_STREAM",
  "resolved": true
}
```

And the headers:

```http
x-client-name: platoboost webclient
x-client-version: CURRENT_VERSION
```

The response hands you the next URL. If it's a shortener link, you base64-decode its `r` param to get the next ticket.

Then you do the same thing again for each ad checkpoint.

## 5. Hand the key link to the user

Don't grab the key on your server.

Once you've skipped the ad checkpoints, you land on the ticket right before the key. Stop there and just give the user that Platoboost link:

```text
https://auth.platorelay.com/a?d=TICKET
```

They open it in their own browser and their key shows up right there (`FREE_...`).

The reason is simple. That last step is the one Platoboost locks on datacenter IPs. It starts asking the account to log in with Google or Discord, but from the user's own browser it's a normal residential IP so it never gets locked.

It works even on flagged accounts and the key stays tied to their session.

On your side it's instant, like 0.2s. No polling, no waiting.

## Notes to keep it stable

- Space your steps out a bit (~2s gap). Platoboost rate-limits a single IP and hits harder when there's more than one checkpoint.
- If a step gets rate-limited, don't skip it. Just retry the same step and wait a little longer each try until it goes through.
- Look at the checkpoint count from the metadata to know when to stop. You do one ad-skip step per checkpoint, then the next ticket is already the key ticket, so you just return it without touching it yourself.
- Randomize the mobile user agent, and scrape the live `x-client-version` from Platorelay's JS bundle so it always matches theirs.

## TL;DR

The checkpoint proof is encrypted with a key anyone can pull straight out of the public ticket, so you forge it and skip the ads on your server, then you hand the last link to the user so the key gets claimed from their own browser.

No datacenter lock. Works every time.

**Bypass by Opus 5.5**

**Website:** https://deltabypass.com/

My site using that method if you wanna check it out.
