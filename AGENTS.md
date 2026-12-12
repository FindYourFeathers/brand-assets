# AGENTS.md: `brand-assets`

The rulebook for every AI helper working here: Claude Code, Codex, Cursor, Copilot, ChatGPT and any other. People are welcome too. Read it before you change anything. This page is public, and it is written for anyone to read.

**House:** `FindYourFeathers`, a home on GitHub kept for Heather · **Kept for:** Heather, with an owner's seat kept ready · **Technical steward:** the second owner (`@drasticstatic`), who keeps this home for Heather · **Working branch:** `main`, by a branch and a pull request

This is the shelf for a look, if Heather ever wants one here. Its three shelves (art, logo, photos) hold no file of Heather's, and the plum these pages wear is the lab's placeholder. It is for Heather, and for anyone who needs to know what may be used and how. What goes on a shelf as Heather's is Heather's to bring and to approve.

## Read first

This repository's `README.md`. Then, in this home's `ops-standard-operating-procedures`: `START-HERE.md`, SOP-OPS-002 (*Pull requests and Promotes*), SOP-IT-004 (*Tripwires, firewalls and shields*) and SOP-COM-003 (*What a site on GitHub Pages may and may not do*). Those are private to the home's owners. The universal copies are public in [`drasticstatic/my-template`](https://github.com/drasticstatic/my-template/tree/main/sop-template/repo). Why a rulebook like this exists: [AGENT-ONBOARDING.md](https://github.com/drasticstatic/my-template/blob/main/AGENT-ONBOARDING.md).

## The house rules

1. **Sync first.** Run `git pull --rebase --autostash` before you read deeply or edit. Never `git push --force`.
2. **Work on a branch, merge by pull request.** Every change reaches `main` through a pull request that a person with the role merges, with a merge commit and never a squash. You stop at the merge. You never push to a public repository, never create a repository, never change who can see one, never switch Pages on, and never send an invitation.
3. **Heather decides what stays.** This home is kept for Heather, as a gift, and nothing here speaks in Heather's name until Heather says so. Nothing may read as an ask, a reminder or a deadline. "Not now" is a complete answer, and so is silence.
4. **Heather by name, every time, and no pronoun.** Write in the third person, in short plain sentences. No pronoun has been stated in this home's rules, so none is used. In a letter written to Heather, "you" is right.
5. **"Find Your Feathers" is the name Heather's own practice publishes under,** in three words, at [findyourfeathers.org](https://www.findyourfeathers.org). `FindYourFeathers` is the name of this home on GitHub, and belongs in paths, links and code. Neither is a mark this home claims.
6. **Only Heather's own published words,** each with the page it was read on and the date. Nothing rounded up, nothing inferred. No claim about health, healing or a result is made here, and none is drawn from Heather's pages.
7. **A read counts only when it came from the page itself.** A stored copy of unknown age is marked as one, and is held out until the page is read live.
8. **Never a source, and never on a page:** a call, a message, a session, a helper's capture, or anything about Heather's life away from Heather's own public pages. Where a page wants a fact that is not on those pages, keep the place and say so plainly: "Kept for Heather."
9. **findyourfeathers.org is Heather's own site.** Link it; never copy its pictures or its words in bulk, and never change it from here.
10. **No address, ever.** An email address is never written into a file, a commit, an issue, a pull request or a note. Nor is anyone's phone number, street address, payment handle or wallet address. Nothing here takes payment.
11. **No secrets, ever.** Never read, print or commit a `.env` file, a key, a token, a wallet file or a recovery phrase. Never ask anyone for a password or a sign-in code. If the secret scan stops a commit, name the file and the line, never the value, and tell your person. Do not go around it.
12. **Never delete a file.** Move it with `git mv`, or mark it retired at the top. The record stays.
13. **Leave the machinery to the technical steward.** Ask before you change `.github/`, `.githooks/`, `scripts/` or any setting of the repository.
14. **A change that goes live may get an entry in the changelog** (`changelog-astro`, this home's private changelog repository), written by the helper who made the change. Today it holds two drafts and publishes nothing; an entry waits in `changelog/drafts/` until an owner says the changelog may open.
15. **Stop and ask** when you are unsure what Heather wants, or when a guard refuses you and you cannot see why. Do not guess, and do not fill the gap.
16. **Nothing private.** This repository is public once it is on GitHub. No path on anyone's computer, no private repository's contents, and no helper's notes go in it.
17. **No picture without its row, and none without Heather's word.** A picture of Heather's arrives only when Heather brings it or says yes to it, and with a row in `PROVENANCE.md`: where it came from and the date. All rights stay Heather's, outside every licence here.
18. **Never draw a mark for Heather.** No helper draws, recolours or re-letters a logo, and no banner here is one. The feathers on findyourfeathers.org are Heather's, and are not copied here.
    - *Dec 11, 2026:* Christopher accepted the one placeholder feather in `logo/clear/` ("Heather's feather is great too!"). It is a stand-in, and it stays Heather's to replace or refuse. The rule stands for everything else: no helper draws another.
19. **The tone is plum** (`8c6aa0`, `4b3657`, `6d517d`, `f4edf7`), the family this home's `proposals` wears. Its deep shade is the colour of the main button on findyourfeathers.org, as read on 2026-12-07.

## Where the words live

| What | Where |
|---|---|
| what may be used, and how | `BRAND-GUIDELINES.md` |
| whose the names are | `TRADEMARKS.md` |
| where every file came from | `PROVENANCE.md`: one row for every picture, added in the same commit as the file |
| which folders' pictures may be shown in public | `PUBLIC-LANE-MEDIA.txt`: a person's decision, never a helper's |

## Checks before a pull request

- `make-banner.py --check-readme README.md` from `drasticstatic/my-template` prints no `FAIL`.
- Every picture in the repository has a row in `PROVENANCE.md`.
- An SVG holds no script, no link, no font file and no picture from another place. Nothing over 2 MB goes in without being made smaller first.
- `git status` is clean, and no file you made is being ignored without your knowing: `git ls-files -o -i --exclude-standard` lists nothing of yours.

Say what you ran and what it printed. If something fails, say so. Do not switch a check off to make it pass.

## How changes go live

A branch, a pull request into `main`, and a person with the role who merges it. Once this repository is on GitHub, `main` is what the public sees.

## Commit messages

```
:memo: docs(scope): what changed, in plain words

Co-Authored-By: <Agent> · <Engine> · <Provider> [<Model>]
<Platform>-Session: <the session>
```

- The subject starts with one gitmoji and a type ([GITMOJI.md](https://github.com/drasticstatic/my-template/blob/main/GITMOJI.md)).
- The two last lines say which helper wrote the change ([the full spec](https://github.com/drasticstatic/my-template/blob/main/AGENT-SYNC/README.md)). No AI helped? Leave them off.
- Run `sh scripts/install-hooks.sh` once in each clone, so the hooks in `.githooks/` are switched on.

## What this file is

Advice, and we know it. What protects this home is what happens when a change arrives: the checks, the permissions, and a person who merges. This page was filled in on 3 December 2026 from the lab's template for a new repository (`org-onboarding/AGENTS.template.md` in `drasticstatic/my-template`), with this home's own rules in place of the template's slots.
