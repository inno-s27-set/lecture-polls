# Lecture Polls

A small application for first-year SET students to investigate how a vote travels from a browser to persistent storage.
This repository contains the pilot specification.
There is no runnable application yet.

## Poll rules

The teacher who owns a poll can open and close voting.
Only the owner can manage the poll.
Students can vote and change their choice while voting is open.
Each student contributes one vote to the result, using their latest choice.
After the owner closes voting, students can see the results and votes can no longer change.

## Pilot scope

Start with Python functions for the voting rules.
Add SQL storage and an HTTP interface as students learn to inspect them.
Use seeded accounts and refresh the page to see changes.
Leave registration, live updates and external integrations for later.

The [analysability pilot](docs/quality-requirements/QR-001.md) checks whether students can explain a changed vote using evidence from the running system.
