---
title: "Django PR previews in a single HTML file"
date: 2026-12-16T12:00:00Z
slug: django-pr-previews-in-the-browser
---

Yesterday GitHub [announced pull request artifacts](https://github.blog/changelog/2026-12-15-pull-request-artifacts-public-preview/) and I got very excited about one small detail. You can attach an HTML file to a pull request and GitHub will render it right there in the PR!

You can run Python in the browser with [Pyodide](https://pyodide.org/) and it even works with Django! You can also run SQLite in the browser or, if you prefer Postgres, there's [PGlite](https://pglite.dev/docs/about).

So I figured if I could package my Django app into a single HTML file and attach it to every PR, I'd have free preview environments for all my Django projects.

I got [Fedidevs](https://fedidevs.com/) running locally in the browser without much hassle (OK, Astra did that), but there was a gotcha with GitHub artifacts that I hadn't anticipated. More on that later.

If you want to see how this works you can [try out the preview for PR #264](https://anze3db.github.io/fedidevs/pr-264/). You'll be logged in as Mira and you can create and publish a starter pack. All the accounts are made up and publishing a starter pack won't actually post anything to Mastodon.

## Running Django in the browser

The [build script](https://github.com/anze3db/fedidevs/blob/c70a64ea209e86360acf6104fcb96bfbea02f1e7/preview/build.py) bundles Pyodide, Django, the bits of Fedidevs I want to preview, templates, CSS and images into a single HTML file. The resulting file is ~16 MB which I think is pretty reasonable considering it also includes a Python interpreter!

When you open the HTML file, Pyodide runs Python using WebAssembly. I went with SQLite for Fedidevs so on startup we create an in-memory database and populate it with 12 accounts, 6 starter packs and a conference.

How do you make a request to Django if you don't have a web server running? Turns out you can just use [Django's test client](https://github.com/anze3db/fedidevs/blob/c70a64ea209e86360acf6104fcb96bfbea02f1e7/preview/runtime.py#L191-L201)! This also made it trivial to log in as one of the users without having to go through the whole Mastodon OAuth flow.

```python
client = Client(headers={"host": "testserver", "accept": "text/html"})
client.force_login(users[0])
```

If you click on a link to `/python/`, a bit of JavaScript intercepts the click, calls `client.get("/python/")` and replaces the contents of the page with the HTML returned by the Django view. Submitting a form works the same way with `client.post()`.

Simon Willison [got ASGI apps running in the browser](https://simonwillison.net/2026/May/30/pyodide-asgi-browser/) using a service worker which would be interesting to try instead of intercepting clicks and form submissions.

## GitHub PR artifacts

I uploaded the HTML file to the PR, opened it and got a blank page.

I initially thought GitHub didn't allow you to run JavaScript in HTML artifacts. GitHub didn't seem to be executing the code inside the `<script>` tag but [someone had figured out](https://github.com/community/community/discussions/214960#discussioncomment-20444859) that JavaScript inside an `onclick` handler still worked!

We moved the code that starts Pyodide into the `onclick` handler of a [Start Django button](https://github.com/anze3db/fedidevs/pull/264/artifacts/3). Clicking the button now ran the JavaScript but unfortunately GitHub's Content Security Policy also prevented us from compiling WebAssembly.

Here's the error I got reproducing this locally in WebKit with WebAssembly blocked by the Content Security Policy.

```text
CompileError: Refused to create a WebAssembly object because 'unsafe-eval' or 'wasm-unsafe-eval' is not an allowed source of script in the following Content Security Policy directive: "script-src 'unsafe-inline'".
 (evaluating 'WebAssembly.compile(new Uint8Array([0,97,115,109,1,0,0,0]))')
```

Pyodide needs WebAssembly to run Python so I was kinda stuck at this point. If you open the artifact now you'll see a message explaining that you need JavaScript and WebAssembly instead of staring at a blank page like I did.

## GitHub Pages

I wasn't using GitHub Pages for Fedidevs so I figured I could just create a directory for each PR and serve the HTML files from there.

I set the source for GitHub Pages to GitHub Actions in the repo settings and added [this workflow](https://github.com/anze3db/fedidevs/blob/c70a64ea209e86360acf6104fcb96bfbea02f1e7/.github/workflows/preview.yml) in [PR #264](https://github.com/anze3db/fedidevs/pull/264). It took 50 seconds to build and deploy the preview on the last successful run I checked. Opening it in the browser took another 4 seconds for Django to start up.

Once I merge the PR, opening or reopening a PR or pushing a new commit will trigger a build, even for draft PRs and PRs from forks. The build uses the PR's merge commit so you get to try out the changes together with whatever is on the target branch.

Building PRs from forks means I'm running other people's code in GitHub Actions, which could be a security problem. In this case the build runs on a GitHub-hosted runner with read-only access to the repo and I don't pass it any secrets. The blast radius is limited enough that I'm OK with it.

For PRs from branches in the Fedidevs repo the workflow commits the resulting HTML file to the `gh-pages` branch and deploys it to GitHub Pages. That's how `pr-264/index.html` ends up at [https://anze3db.github.io/fedidevs/pr-264/](https://anze3db.github.io/fedidevs/pr-264/).

The reason for committing the file to a separate branch is that every time you deploy to GitHub Pages you replace the entire site. If I only uploaded the HTML file for the latest PR I'd lose all the other previews. So the workflow checks out `gh-pages`, updates the directory for the current PR and deploys the whole branch. Deployments are queued up so two PRs can't overwrite each other's changes. Closing a PR deletes its directory.

I didn't particularly like the idea of letting anyone with a GitHub account run arbitrary JavaScript on `anze3db.github.io` by opening a PR. So for forks and Dependabot PRs the workflow stops after the build.

You can still try out those PRs. Open the **Browser preview** workflow run, click **Download preview** in the summary, unzip the archive and open `index.html` in your browser. This is a regular GitHub Actions artifact and is available for 7 days. All PRs get one, including the ones deployed to Pages.

Keep in mind that anyone who downloads the HTML file also gets all the Python code bundled up in it. The Fedidevs build doesn't read my production settings, database or `.env` file.

## Fin

I'm still a bit disappointed that I couldn't get Django to run directly in a GitHub PR artifact. I would have loved to be able to review a PR and try out the changes without leaving GitHub.

If you did create a starter pack earlier, try opening the preview in a second tab. The starter pack will still be there in the first tab but won't show up in the second one because each tab gets its own database. To reset the database you just refresh the page. I wish it was this easy to reset my local development database!
