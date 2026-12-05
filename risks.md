# Risk Register: India Workday Talent Acquisition Migration

Seven risks, ranked by what would have hurt most. Likelihood and impact
are judged as low, medium or high. Each risk has one owner and one
concrete mitigation, not a list of good intentions.

## 1. India's compensation rules do not fit Workday's standard setup

- **Likelihood:** High. India pay structures (components, allowances,
  tax treatment) rarely match a global template out of the box, and this
  program covered about 20 countries on one design.
- **Impact:** High. A wrong compensation figure in an offer letter is a
  defect that touches a real person and a legal document.
- **What we did:** confirmed the compensation rules with the global
  compensation head during design (Sprint 2), before anything was built,
  and kept a rule-by-rule checklist against the requirements log.
- **Owner:** Program Manager, with the global compensation head.

## 2. Offer-letter defects are found late

- **Likelihood:** Medium. Offer letters sit at the end of the hiring
  flow, so they are usually tested last, and their rules are the most
  local.
- **Impact:** High. A wrong letter delays a hire and damages trust with
  the candidate.
- **What we did:** tested offer-letter generation in the first UAT round,
  not the last, and routed those defects straight to the global
  compensation head and Workday analysts for joint triage.
- **Owner:** Program Manager.

## 3. Data coming out of iCMS is incomplete or inconsistent

- **Likelihood:** Medium. A system being retired usually holds years of
  records entered in different ways, and India hiring data spanned
  several business types.
- **Impact:** High. Bad data means wrong requisitions, lost hiring
  history, and rework after go-live.
- **What we did:** checked data quality before migration, with sample
  checks by business type, and logged every data gap as a defect with
  an owner rather than fixing it quietly.
- **Owner:** Program Manager, with Workday analysts.

## 4. The global timeline slips and India gets squeezed

- **Likelihood:** Medium. A program across about 20 countries has many
  chances to slip, and the countries at the end of the queue feel it.
- **Impact:** High. The first thing a squeezed schedule cuts is usually
  testing time.
- **What we did:** protected the UAT window explicitly. The sprint plan
  says what moves first if time runs short: the post-go-live review,
  then adoption extras, and only then go-live itself. Testing was never
  the thing to cut.
- **Owner:** Program Manager, with global program leadership.

## 5. Defect triage stalls between India and the global team

- **Likelihood:** Medium. India defects often needed the global team to
  fix, which meant time zones, queues and competing priorities.
- **Impact:** Medium. Defects age, the retest slips, and go-live starts
  to look risky even when the system is nearly ready.
- **What we did:** ran a weekly issue log with severity, owner and target
  date for every defect, and kept a standing triage slot so nothing waited
  for a meeting to be scheduled.
- **Owner:** Program Manager.

## 6. Hiring teams do not adopt the new process

- **Likelihood:** Medium. People who have hired the same way for years
  will work around a new system if it feels slower than the old one.
- **Impact:** Medium. Workarounds bring back the manual reporting the
  migration was meant to remove.
- **What we did:** trained teams before go-live, published a short
  quick-reference guide for hiring managers, arranged first-week support,
  and set adoption measures so we could see whether the new process was
  actually being used.
- **Owner:** Program Manager, with India HR partners.

## 7. A local rule or approval is missed

- **Likelihood:** Low to medium. India-specific hiring rules are easy to
  miss when the design is global and the detail lives with local HR
  partners.
- **Impact:** High. A missed approval or compliance step can block a hire
  or create a compliance problem.
- **What we did:** had India HR partners review the requirements and the
  templates, and put a compliance check on the go-live checklist so
  sign-off required it explicitly.
- **Owner:** Program Manager, with India HR partners.

## What the ranking says

The top two risks are both about pay and offer letters, and that is
deliberate. In a hiring system, the things that touch money and legal
documents are the things that cannot be wrong, so they got the earliest
attention (design, Sprint 2) and the earliest testing (first UAT round,
Sprint 4). The schedule risk ranks fourth because it is really a threat
to the other risks: a slipped timeline does not create defects, it
removes the time to find them.
