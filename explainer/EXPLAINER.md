# Explainer video — published post pack

Explainer video for release-gate — ship nothing you haven't verified (95s). The video file `release-gate-explainer.mp4` sits beside this doc; below is the published post pack for the video, copied verbatim.

**Watch on YouTube:** https://youtube.com/shorts/MCmjWVn0bxc



## YouTube title
release-gate by MINISPRODUCTS: Ship Nothing You Haven't Verified — Fail-Closed Release Checker

## YouTube description
Most release checklists fail open: a step that errors or gets skipped quietly counts as done. This one fails closed.

release-gate is a free, open-source (MIT) tool — one small Python script, standard library only, nothing to install — that decides whether a directory of release artifacts is fit to publish, and refuses, loudly and with an itemized reason, when anything is off. It runs five checks: the directory holds at least one artifact, no artifact is zero bytes, every expected artifact is present, SHA-256 hashes of every artifact are sealed into a SHA256SUMS file, and in verify mode every artifact is re-hashed and compared against the seal. Every run, pass or fail, is appended to a hash-chained ledger, so a PASS is bound to the exact bytes that were checked. There is no override flag — no force, no skip. Exit code 0 means every check ran and passed; exit code 1 means do not publish. This video shows it sealing a release, then catching a single changed byte.

Get it free:
GitHub: https://github.com/elias-hivemind/release-gate
More free software from MINISPRODUCTS: https://minisproducts.com/software.html

Question for you: what's the closest call you've had shipping a broken or corrupted release? Tell us in the comments.

#SoftwareDevelopment #DevTools #OpenSource

## YouTube tags
release-gate, release verification, fail closed, sha256, checksum verification, release checklist, software release, devops tools, python script, open source, mit, nova ops, minisproducts, artifact integrity, hash chained ledger, ship it, developer tools, release management

## TikTok caption
One changed byte is all it takes for a good release to go bad. release-gate is a free, open-source Python script that seals your release artifacts with SHA-256 hashes, keeps a hash-chained ledger of every run, and refuses to pass anything it can't prove is good — no override flag, no skipped checks, exit code 1 means do not publish. This video shows it catch a single changed byte. Get it free through the link in bio.
#DevTools #SoftwareDevelopment #Python #OpenSource #Coding

## Facebook post
Most release checklists fail open — a step that errors quietly counts as done. release-gate fails closed. It's a free, open-source tool: one small Python script that seals a release directory with SHA-256 hashes, appends every run to a hash-chained ledger, and refuses — with an itemized reason — when any artifact is missing, zero bytes, or changed by even one byte. There is no override flag. Our new video shows it sealing a release, then catching a single changed byte on verify. Get it free — link in the Page's links.
