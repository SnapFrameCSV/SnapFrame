# Gate 03 — Create the VS Code Marketplace publisher and let CI publish for it

- [ ] **Cleared** (ticked by the run once the reply below is in and the secret/policy is confirmed by a dry-run of `publish.yml`)

**Time:** 10–15 minutes · **What you'll reply with:** `gate 03 done — publisher <id> — trusted publishing` · **No token or secret is involved**

## What this is

The extension is built and tested; nothing is published. To publish, the VS Code Marketplace needs a **publisher** (a named account that owns the listing) and a way for GitHub Actions to publish on its behalf. You create the publisher once. The publish itself is done by a workflow in the repository — never by me, never from a chat.

## Why now

Everything after this (the listing, the "Buy Pro" link, the go-live gate) needs the publisher ID to exist. It is the only marketplace step that requires a human.

## Step A — Sign in to the publisher portal (2 minutes)

1. Open **https://marketplace.visualstudio.com/manage** and sign in with a **Microsoft account**. Any personal Microsoft account works (Outlook/Hotmail/Xbox); if you don't have one, the sign-in page offers "Create one" — a free email-based account, no card.
2. If it asks you to create an **Azure DevOps organization** first, accept the defaults (any name). This is free and only exists to hold the publisher.

## Step B — Create the publisher (3 minutes)

1. Click **Create publisher**.
2. **ID:** `snapframe` (lower-case, permanent — it becomes part of the extension's identity). If the portal says the ID is taken, use `framecode`; if that is taken too, `snipframe`. Note which one you got.
3. **Name:** `Snapframe`.
4. Leave the rest blank (the listing's description, links and logo come from the extension package itself). Click **Create**.

## Step C — Let GitHub Actions publish (5–10 minutes)

This uses "trusted publishing": the Marketplace trusts the GitHub repository directly, so there is no token to create or store. (The older token route that used to be described here was removed on 23 December 2026, because those tokens are being retired.)

1. On the publisher page, open **Trusted publishing** (it may be worded "Trusted publishers" or "Trusted publishing policies"), and add a policy for **GitHub**.
2. Repository owner `SnapFrameCSV`, repository `snapframe`, workflow file `publish.yml`, environment blank. Save.
3. Open **https://github.com/SnapFrameCSV/snapframe/settings/variables/actions** → **New repository variable** → Name `VSCE_TRUSTED_PUBLISHING` → Value `true` → **Add variable**. This is an on/off setting, not a secret. It tells the publish workflow to use trusted publishing.

**If you can't find trusted publishing on the publisher page:** stop there and reply `gate 03 — publisher <id> — no trusted publishing option`. Don't create a token.

## Step D — Reply

> gate 03 done — publisher `snapframe` — trusted publishing

(with the publisher ID you actually got.)

## What happens next

The next run puts the publisher ID into the extension manifest, runs `publish.yml` in **dry-run mode** (it packages and checks credentials but publishes nothing), and ticks this gate if that is green. Nothing goes live until gate 07.

## If you say no

The extension can still be built, but it can never be installed by anyone. There is no other distribution channel worth having (Open VSX alone reaches Cursor/VSCodium users but not the VS Code majority). I'd report that the stream cannot launch.
