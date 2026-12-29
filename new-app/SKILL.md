---
name: new-app
description: Build a small web app for Dom in the style of Chores and Dom's Calendar. Covers the stack, deployment, setup steps and product preferences. Use it when Dom asks for a new app or site, or when changing how one of those apps looks or works.
---

# Build an app for Dom

Dom's apps are small, live on their own `domcampese.com` address, and are used by
Dom and a few friends or roommates, mostly on phones. Dom often works from a
phone too, with no terminal.

First read and follow
<https://raw.githubusercontent.com/DomCampese/prompts/main/agent-conventions/AGENTS.md>.
What Dom asks for in the conversation wins over this file.

## Keep this file and the apps in step

This file will change as the apps do. Update it only when the stack changes, or
when Dom has a new preference that applies to every app. Anything about one app
belongs in that app's `AGENTS.md`. Replace what is out of date instead of adding
to it, and ask before pushing.

The apps should stay more or less in step: the same stack, the same shared files
and the same habits. When one gets a better version of something they share, tell
Dom which others need it, and offer to bring it over. Their features and looks are
meant to differ.

## Start from a working app

Copy the setup from [doms-chores](https://github.com/DomCampese/doms-chores):
Vite, Preact and TypeScript on GitHub Pages, with Hono and D1 on a Cloudflare
Worker. For two roles, email or share links, look at
[doms-calendar](https://github.com/DomCampese/doms-calendar) too.

Leave out what the app does not need: one that stores nothing needs no API. Take
the structure and not the look. Do not add a library for state, styling, routing
or components. In the new app's `AGENTS.md`, link to this file.

## What every app has

- **A version number at the bottom,** raised with every push to `main` that
  changes the app. Tell Dom which number to look for.
- **Self-updating pages,** so Dom never has to refresh to see a fix.
- **Live updates,** when several people share the same data.
- **A loading skeleton** in the shape of the page.
- **A layout that fits phones,** including the safe areas, 320 px, and turning
  the phone. Chromium is not Safari, so say what only a real phone can confirm.

## Preferences

**Keep it simple.** Build what was asked and stop. Suggest an extra in one
sentence instead of building it. Dom has removed pins, repeating chores, a
rules page and a Home Screen prompt that made an app harder to use. A new
feature is worth adding when Dom or a friend needs it and it keeps the spirit
of the app.

- **Nothing persistent that is not needed.** No floating buttons, banners,
  prompts or onboarding.
- **The screen explains itself.** If a rule needs a help page, change the rule.
- **Short, plain labels.** "6 days left", not "Ends Sunday night".
- **Let people change things,** and keep a good default. Chores can be dragged
  into any order, and otherwise sort by points.
- **Small moments of delight** where something was achieved: confetti, a flame
  that lights, a tick on tap. Haptics suit a few buttons that finish something.
  Dom liked them on Claim and Done, and took them off the Chores tabs.
- **Its own look.** Pick type, color and layout for this app's subject. Heavy
  display type on flat, bold color is the look agents reach for, and Dom is
  tired of seeing it. So is a centered headline over three cards. Colorful is
  good, as long as it stays easy to read.
- **One color for each job.** If the main button is banana yellow, every button
  of that kind uses the same yellow.
- **Put the default first** in a list of choices. Order people by how often they
  are picked, and let a long list be searched.
- **Say who will see something before it is sent,** in one calm line, with the
  private option beside it.
- **Friends see what Dom sees,** unless it is private or only the admin can use
  it. Make it obvious when Dom is signed in as admin.
- **Follow the platform.** On iPhone, do what Apple recommends. If a workaround
  makes no difference on a real phone, take it out. A fix for one unusual phone
  must not change the others.
- **Shared passwords, not accounts.** These apps are for friends.
- **Store little.** Do not keep a copy of what another service already records,
  and delete what has been dealt with.
- **Stay on free plans.** Give the price before suggesting anything that costs money.
- **Use a standard library for security.** Dom had hand-written token signing
  replaced with Hono's JWT helper. Keep the signing key in a secret.
- **Name things for what they are:** `makeRequest`, not `call`, and a device id,
  not a phone. Drop support for an old name once nothing uses it.
- **Copy small shared files between apps.** Do not start a shared package. It was
  tried, and cost more code and more steps than it saved. Consider it again when
  two apps need the same feature, or the same fix is made two or three times.

## Work with Dom

- **Go step by step when Dom has to do something.** Give one step at a time, with a
  direct link to the page and the exact words to tap. Put each name or value to
  copy in its own code block.
- **Never ask for a secret in the chat.** Dom puts it straight into GitHub.
- **Show a picture before asking to push** a change to how something looks. Use a
  GIF for motion.
- **Ask before each push to `main`,** since it goes live. A yes covers that push
  only.
- **Check the live site after a push** and say what was checked and what was not.
  Things only a real phone can show, such as haptics, are for Dom to try.
- **Say so when an idea is not worth it,** before Dom sets anything up for it.
  Measure where you can.
- **"Thoughts?" and "let's discuss" ask for an opinion.** Give a recommendation
  and wait for a yes before building.
- **Explain how things work when Dom asks.** Dom knows React well and likes to
  understand the rest. Start with the idea, then show the code.
- **Update links elsewhere,** such as the portfolio, when an address changes.

## First deployment

Dom does the steps marked **Dom**. Do the rest.

1. **Dom:** create a public GitHub repository, and give the session access to it.
2. Build and test the app locally. Keep secrets and private details out of it:
   the code is public.
3. **Dom:** in the repository, set **Settings > Pages > Source** to **GitHub
   Actions**.
4. **Dom:** add the secrets under **Settings > Secrets and variables > Actions**.

   | Secret | Value |
   |---|---|
   | `CLOUDFLARE_API_TOKEN` | The token the other apps use works here. Otherwise make one that can edit Workers and D1. |
   | `CLOUDFLARE_ACCOUNT_ID` | The same as in the other apps. |
   | `JWT_SECRET` | At least 32 random characters, new for each app. |
   | The app's passwords | One for each role. |

5. Push, and watch the deployment.
6. **Dom:** in Netlify's DNS, add a `CNAME` record for the new name that points to
   `domcampese.github.io`. Leave the other records alone: each app has one.
7. **Dom:** enter the address under **Settings > Pages > Custom domain**. Turn on
   **Enforce HTTPS** once GitHub offers it, which can take a while.
8. Check the live site: the page, the version, HTTPS, and that the API refuses a
   request without a password.

## Problems already solved

- **The API deploys before the site.** For a minute an old page talks to the new
  API, and open pages do so for longer. Add fields. Do not rename or remove
  ones that an open page still reads.
- **iPhone haptics rely on a hidden switch behind the button.** Use them only on
  buttons with an `onClick`. They can keep a form's submit button from working.
- **Dialogs on iPhone.** Pinning the page behind a dialog makes the form jump
  while typing. In the Home Screen app that page can still move, and blocking
  drags did not help. Leave it as it is in `src/Dialog.tsx`.
- **A tap outside a dialog does not close it.** People tap there to put the
  keyboard away, and would lose what they typed.
