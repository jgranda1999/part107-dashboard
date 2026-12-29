# Part 107 Study Dashboard

A study plan and progress tracker for the FAA Part 107 remote pilot exam.

Live site: https://jgranda1999.github.io/part107-dashboard/

The dashboard lives in `index.html`. Pushing changes to `main` redeploys the site through GitHub Pages.

Visitors get a read-only view. Only the repository owner can edit progress after signing in with a GitHub token under **Owner sign in** at the bottom of the page. Use a fine-grained token limited to this repository with **Contents: Read and write**.

Progress is stored in `progress.json` on the `data` branch. Editing commits to that branch, which keeps the site's `main` history free of routine updates. That file is public.
