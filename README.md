# git-recap

Agent skill that audits git history and GitHub PR context for work attributed to one or more authors over a time range, producing both monthly raw outputs and a merged narrative summary.

I initially built this skill as a way to help me track my own shipments over time at my internship, but it's also been useful for generating a quick summary of my work for reporting.

## Usage

Invoke the skill with a prompt like:

> Summarize my contributions in this repo from January 2025 to March 2026.

The skill will split the time range into months, run parallel extraction per month, and merge results into themed narratives.
