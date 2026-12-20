---
id: TASK-1
title: Document ISO 25010 quality requirements and checks for Lecture Polls
status: To Do
assignee: []
created_date: '2026-12-20T16:16:48Z'
labels: []
dependencies: []
references:
  - docs/quality-requirements/QR-001.md
  - >-
    https://github.com/inno-s27-set/debugging-gym/blob/main/docs/quality-requirements/README.md
  - https://github.com/inno-s27-set/course/blob/main/design/topics/quality.md
  - https://github.com/inno-s27-set/course/blob/main/design/topics/testing.md
  - https://www.iso.org/standard/78176.html
documentation:
  - >-
    https://github.com/inno-s27-set/course/blob/main/backlog/docs/doc-1%20-%20SET-competency-and-assessment-work-plan.md#task-23--quality-and-testing-scope
ordinal: 1000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
SET instructors have limited lab time. They need measurable Lecture Polls requirements and examples that show students what automated checks can miss. Continue course TASK-23 using the Debugging Gym QR template and the existing QR-001 analysability pilot. Course TASK-21 established the independent work rules. Staff supply scenarios, thresholds and adaptable examples. Students choose evidence and interpret results independently. Course TASK-16 and TASK-24 use these results.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 For all nine ISO/IEC 25010:2023 characteristics, propose practical, conceptual or deferred coverage with a rationale and teaching time estimate.
- [ ] #2 Index the QRs in docs/quality-requirements/README.md with links, status, characteristic, sub-characteristic and review question matching each record. Preserve QR-001 and its check identifiers.
- [ ] #3 Each practical scenario has a numbered QR following the Debugging Gym template with YAML status, ISO classification, teaching goal and trace links. Its scenario table gives source, stimulus, environment, artifact, response and a measurable pass condition. Mark illustrative thresholds explicitly.
- [ ] #4 Each QR has a reproducible QRT-01 giving the initial state, controls, adaptable procedure, metric, expected evidence and limitations. Number independent checks separately and distinguish proposed checks from verified results.
- [ ] #5 Show why action count alone cannot establish usability and why a latency check can miss lost votes. Pair it with a tally check. Map unit, integration, browser, load, regression and security checks to the scope.
- [ ] #6 A worked example distinguishes line and branch coverage, then shows a requirement missed by a test suite that exercises every branch.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 All acceptance criteria are verified and subtasks completed.
- [ ] #2 Implementation notes briefly explain significant decisions, tradeoffs and rejected alternatives where relevant.
- [ ] #3 Relevant checks pass, results and skipped checks are recorded, and affected documentation and generated files are current.
- [ ] #4 Final summary states what changed and any remaining limitations or follow-ups.
<!-- DOD:END -->
