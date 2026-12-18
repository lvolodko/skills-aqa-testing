# Defect report template

Copy and fill. Remove unused optional blocks. Start with the Description, write
the Summary last.

```markdown
## Identifier
<id assigned by the tracker>

## Summary
<what happened> + <where> + <under what circumstances>

## Severity
Critical | Major | Medium | Minor
(team scale option: Blocker | Critical | Major | Minor | Trivial)

## Priority
ASAP | High | Normal | Low
(team scale option: Highest | High | Medium | Low)

## Symptom
Cosmetic flaw | Data corruption/loss | Documentation issue |
Incorrect operation | Installation problem | Localization issue |
Missing feature | Scalability problem | Low performance | System crash |
Unexpected behavior | Unfriendly behavior | Variance from specs | Enhancement

## Environment
- Stage / URL:
- Version / commit / mesh:
- Client (browser / API client / service):
- OS / hardware / device:
- Account / role:
- Date-time (with timezone):

## Preconditions
- …
- …

## Steps to reproduce
1. …
2. …
3. …
N. <the last step states the observed defect>

## Description
<what the defect is, its nature and impact>

- **Act** (actual result): …
- **Exp** (expected result): …
- **Req** (requirement): … (link to requirement / API method / contract)

## Reproducibility
Always | Sometimes (if “sometimes” — what was already investigated)

## Evidence
- Problem artefacts (files the application mishandles):
- Screenshot / video (window only, problem marked):
- Logs / trace_id / request-id:
- Request / response, HAR, gRPC dump, SQL result:
- Test / Allure link:
(if none — say explicitly: “no logs”, “reproduced once”)

## Workaround
None | <short description>

## Comments
<only information that does not fit the fields above>
```

## Short form

```text
Summary: …
Env: …
Preconditions: …
Steps: 1) … 2) … 3) …
Act: …
Exp: …
Req: …
Reproducibility: Always | Sometimes
Severity / Priority: … / …
Symptoms: …
Evidence: …
Workaround: …
```

## Reminders

- One defect per report; a new defect gets a new report.
- Search for duplicates before creating a report.
- If a detail may matter for reproduction, include it.
- Never host attachments on third-party services.
