# Contributing

This guide explains how we work together on the code.

## Setup

1. Install Node.js (LTS version), Git and VS Code.
2. Clone the repository and run `npm install`.
3. Ask the Team Lead for the Supabase values and create your own `.env.local` file.
4. Run `npm run dev`.

## Branches

| Branch | Purpose |
|---|---|
| main | Always working. Only the Team Lead merges into it. |
| dev | Where finished features meet and are tested together |
| feature/name | Your own work, for example `feature/scanner` |

Never work directly on `main`.

## Daily commands

```bash
git checkout dev
git pull
git checkout -b feature/scanner

# write and test your code

git add .
git commit -m "Add camera scanner component"
git push -u origin feature/scanner
```

Then open a pull request into `dev` on GitHub.

## Commit messages

- Start with a verb: Add, Fix, Update, Remove.
- Describe the change in one short sentence.
- Good: `Fix expiry check for GS1 dates with day 00`
- Bad: `changes`, `final2`

## Pull requests

1. Keep each pull request small: one feature or fix.
2. Explain what it does and how to test it.
3. Another developer reviews it within 24 hours.
4. The Team Lead merges it after the review.

## Rules that protect the project

- Never commit secrets: `.env.local`, passwords or the Supabase service role key.
- Never commit the `node_modules` folder.
- Do not change the database tables without telling the Team Lead.
- Put all user-visible text in the i18n files, never directly in components.
- Commit at least once a day.

## Definition of done

A task is done when:

- It runs on a real phone, not only on a laptop.
- There are no errors in the browser console.
- The text exists in English and French.
- Another developer reviewed it.
- It is merged and the task card is moved to Done.

## Behavior

We help each other. Ask early when you are stuck, and review code kindly: comment on the code, not on the person.
