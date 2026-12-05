# Sprint Plan: India Workday Talent Acquisition Migration

Six two-week sprints covering the delivery stretch, from design through
go-live. The wider program ran longer than twelve weeks, but this is the
part where sprint planning did the work: design, build support, testing,
defect fixing, and launch readiness.

Points add up to the 84 in the backlog. Sprint sizes stay between 10 and
18 points, so no sprint is carrying twice the work of another.

## Sprint 1, Weeks 1-2: Find out what India actually needs

**Goal:** agree what has to work on Workday, before anything is designed.

**Stories:** REQ-1, REQ-2, REQ-3, REQ-4 (15 points)

**Why this order:** requirements first, because everything downstream
depends on them. The business-type differences (REQ-3) matter most here:
if two business types hire differently and that is missed, the automation
scope in Sprint 2 is wrong and the fix lands during UAT, when it is
expensive.

**Done when:** the requirements list is signed off by India HR partners,
every requirement has an owner, and the Smartsheet log is the single place
requirements live.

## Sprint 2, Weeks 3-4: Design the future state

**Goal:** agree how hiring will work on Workday, including pay.

**Stories:** DES-1, DES-2, DES-3, AUT-1 (18 points)

**Why this order:** the future-state design and the automation scope
belong together, because automation decisions change the process. The
compensation rules (DES-2) get confirmed with the global compensation
head in this sprint, not later. Pay rules are the hardest thing to fix
late: a wrong salary figure in an offer letter is a defect that touches a
real person and a legal document, so the rule gets settled while design
is still open.

**Done when:** the future-state process map is approved, compensation and
offer-letter rules are confirmed, and the automation scope per business
type is agreed.

## Sprint 3, Weeks 5-6: Templates ready, tests written

**Goal:** have something testable, and have the tests ready before
testing starts.

**Stories:** TMP-1, TMP-2, UAT-1 (10 points)

**Why this order:** templates are built now so testers use the real
thing, not a mock. The 50+ UAT scenarios are written in this sprint, not
during testing, because writing scenarios while testing is how coverage
gaps happen. Each scenario is traced to a requirement in the log, so by
the end of the sprint we can see which requirements have no test and fix
that before anyone runs a test.

**Done when:** templates are reviewed by India HR partners, 50+ scenarios
exist, and every requirement traces to at least one scenario.

## Sprint 4, Weeks 7-8: First full test pass

**Goal:** run every scenario once and find out what is broken.

**Stories:** UAT-2, DEF-1 (10 points)

**Why this order:** UAT-2 is the biggest single story (8 points) because
it is the actual testing: hiring managers and recruiters running realistic
cases end to end. The defect log (DEF-1) runs alongside, not after,
because a defect found on day two and logged on day ten is a defect that
has already cost a week. Testers log as they go; triage happens weekly.

**Done when:** all scenarios have been run once, every defect found is in
the issue log with severity and owner, and the results are logged per
scenario.

## Sprint 5, Weeks 9-10: Fix defects, prove it with a retest

**Goal:** get to a 100% pass rate, and start telling hiring teams what is
coming.

**Stories:** DEF-2, UAT-3, COM-1, ADP-1 (17 points)

**Why this order:** this sprint is deliberately the defect sprint.
Compensation and offer-letter defects go to the global compensation head
and Workday analysts, and that conversation takes time, so it gets a full
sprint rather than being squeezed into the last week. Retesting (UAT-3)
only counts after the fixes are in. Communications and the adoption plan
start here too, while the system is nearly final, so the messages describe
the real process instead of a draft.

**Done when:** every scenario passes on retest, no P0 or P1 defects are
open, communications have started, and the adoption plan is agreed.

## Sprint 6, Weeks 11-12: Ready the teams, hand over, go live

**Goal:** hiring teams can do their jobs on day one, and the support team
can run India hiring after handover.

**Stories:** TRN-1, TRN-2, HND-1, HND-2, HND-3 (14 points)

**Why this order:** training lands last because it has to teach the final
system, not an earlier version of it. The quick-reference guide (TRN-2)
goes out with training so managers have something to keep. Handover
(HND-1) happens before go-live, not after, so the receiving team has
time to ask questions while I am still there. The go-live checklist
(HND-2) is the last gate: all P0 items closed, sign-off recorded.

**Done when:** training delivered and attendance tracked, the handover
pack reviewed with the receiving team, the go-live checklist complete,
and sign-off recorded.

## What would have moved if things slipped

The order above protects the two things that cannot be cut: the UAT
window and the training window. If Sprint 2 ran long, the templates in
Sprint 3 would shrink before testing did. If defects ran long in Sprint
5, the post-go-live review (HND-3, P2) would move first, then adoption
 extras, and only then would go-live itself move. Testing and training
 were never the things to squeeze.
