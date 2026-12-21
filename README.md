# SWYNEX · Candidate Workflow Studio

**Task 1 — Design candidate workflow**

A local full-stack recruitment workflow simulation with candidate, recruiter and viewer perspectives, explicit transition permissions, SQLite persistence and an activity log.

![Workflow validation result](workflow-result.png)

## Run the project

1. Download [SWYNEX-Task-1-Source.zip](SWYNEX-Task-1-Source.zip) and extract it.
2. Open a terminal in the extracted folder.
3. Run `python -B server.py` using Python 3.10 or later.
4. Open http://127.0.0.1:8000.

No third-party Python packages are required. Open [preview.html](preview.html) after downloading it for a standalone offline simulation.

## Demonstration

Select APPLICATION-0001 as Recruiter, then start screening, schedule an interview and issue an offer. Switch to Candidate to accept the offer. Return to Recruiter to confirm the hire. The activity log records the transitions.

## Validation

The supplied 24 synthetic records were projected. All 12 automated tests and 3 input validation cases passed. The 24 source dates are placeholders and remain unverified.

The source archive contains the server, interface, schemas, policy, supplied synthetic data, tests, validation evidence, workflow decisions and submission materials. The original reference PDFs and screenshots are excluded from this public repository pending redistribution review.

## Profiles

[GitHub · Nikhil072345](https://github.com/Nikhil072345) · [LinkedIn · Nikhil Kumar](https://www.linkedin.com/in/nikhil-kumar-4138672b3)

## Limitations

This is a local teaching simulation. The perspective selector has no real authentication. Production use would require authenticated identities and authorization for every read and write.
