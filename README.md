# Workday Talent Acquisition Migration: India Program Plan

A retrospective plan for the India workstream of a year-long global
migration from iCMS to Workday Talent Acquisition at General Mills. About
20 country hiring teams moved. I led the India workstream as Program
Manager, Talent Acquisition, from March 2024 to July 2026.

Retrospective means this was written after the fact, to show how the work
was run. Where I no longer have an exact detail, I say so, or I use
relative timing (Week 1-2) instead of making up a date.

## What the program was

India had to get its hiring and compensation rules working on Workday while
the global program moved everyone off iCMS. My part covered requirements,
process mapping, the future-state design, automation scope by business
type, new hiring templates, UAT, defect triage, and training,
communications and adoption before handover.

## What came out of it

- UAT passed 100% across 50+ scenarios before go-live
- Hiring cycle 20% shorter after the Power BI recruitment dashboard went in
- Manual reporting down 40% from the same dashboard
- 15% saved on a $104K recruitment budget, across hiring programs that
  brought in 270+ hires

## What is in this repo

- `backlog.md`: the work, as epics and user stories, with acceptance
  criteria, points and priority
- `sprints.md`: six two-week sprints, with what went into each and how we
  knew it was done
- `risks.md`: the risks that actually mattered, and what we did about them
- `uat-traceability.md`: how every requirement was tested, and what the
  result was

## How the work ran

Four phases: Discover, Design, Build and Validate, Deploy. Discover was
requirements and process mapping. Design was the future state, automation
scope and templates. Build and Validate was configuration support, UAT and
fixing defects. Deploy was training, communications, adoption and handover.

Work was planned in two-week sprints, each with a goal and a clear way to
tell it was done. A weekly issue log tracked every defect and decision
with an owner and a date. Compensation and offer-letter defects went to
the global compensation head and Workday analysts, because those touch pay
and legal documents.

The rule on testing was simple: nothing ships until every scenario passes.
Training and communications were built before go-live, not after, so
hiring teams were ready on day one.

Tools: Workday Talent Acquisition, Smartsheet, Power BI, Excel.
