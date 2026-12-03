Software Development Lifecycle Recommendations

Practical baseline for embedded Linux, virtualized, and communications software teams

This guide connects Jira planning, Git branching, merge request (MR) review, verification, and release evidence. Standards are references, not proof of compliance. Contracts, customer requirements, safety/security classification, and the approved quality system take precedence.

Standards to align with

|Standard                                                               |Recommended use                                                                                                                        |
|-----------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------|
|[ISO/IEC/IEEE 12207:2026](https://www.iso.org/standard/90219.html)     |Overall software lifecycle, from requirements and implementation through verification, transition, operation, and maintenance.         |
|[ISO/IEC/IEEE 15288:2023](https://standards.ieee.org/ieee/15288/10424/)|System lifecycle around software: architecture, integration, validation, and transition; useful for hardware/software products.        |
|[ISO/IEC/IEEE 29148:2018](https://www.iso.org/standard/72089.html)     |Requirements engineering: clear, testable, managed, traceable requirements. ISO lists this edition as current, although under revision.|
|[ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html)          |Quality model for performance, reliability, security, maintainability, compatibility, and related product qualities.                   |
|[IEEE 1012-2024](https://standards.ieee.org/ieee/1012/7324/)           |Verification and validation across systems, software, hardware, and interfaces; relevant to embedded and HIL testing.                  |

Lifecycle flow

1. Capture a customer, operational, system, or defect need.
2. Refine the work: define scope, acceptance criteria, dependencies, risks, and verification.
3. Plan it; move it to Ready when understood and estimable.
4. Implement on a short-lived branch linked to Jira.
5. Open an MR; CI runs; independent reviewers inspect the change.
6. Verify with required unit, component, integration, security, performance, target-hardware, or HIL tests.
7. Merge into protected main; link Jira, MR, commit, and test evidence.
8. Release from a known commit; tag source, retain artifact/configuration, record verification.
9. Use defects and escaped issues to improve requirements, tests, and review rules.

Jira workflow and tickets

Suggested statuses:

Backlog → Refinement → Ready → In Progress → Code Review → Verification → Done

Use a Blocked flag/status if needed. For defects, record severity and link the failed test, requirement, or affected release.

Issue hierarchy: optional initiative/program objective → epic → story/task/defect → optional subtasks. Use a story for a user outcome and a task for internal engineering work. Split oversized work instead of hiding it in subtasks.

Story/task template

• Title: specific and outcome-oriented.
• Need/context: who needs this and why?
• Scope: what changes and what is excluded?
• Acceptance criteria: observable, testable conditions.
• Requirement links: parent requirement IDs, interface-control documents, or system issue.
• Verification approach: unit, component, integration, HIL, performance, security, or manual.
• Affected products/configurations: board, VM, image, hardware revision, supported versions.
• Dependencies and risks: hardware, interfaces, migration, cybersecurity, backward compatibility.
• Estimate and priority.

Example task — Verify measured-boot event reporting

When a boot image measurement differs from the approved value, the system records the result and reports a defined failure state to the management service.

Acceptance criteria:

• Approved measurements produce the expected success event.
• A changed boot component produces the expected failure event.
• The event includes component identifier and result code.
• Automated tests cover both cases; integration evidence identifies image and board/VM configuration.

Definition of Ready: purpose, scope, acceptance criteria, dependencies, and verification approach are understood. Split work that cannot reasonably be completed and verified in one iteration.

Definition of Done: acceptance criteria and required automated tests pass; relevant integration/HIL tests have evidence or an authorized documented deferral; Jira links the MR and verification result; affected docs/configuration/release notes are updated; no unresolved review comments or in-scope known defects remain.

Keep traceability proportionate: link agile work in Jira and preserve formal requirement IDs and verification records wherever required.

Branching

Use short-lived feature branches from main, merged through MRs. Keep main protected and continuously buildable.

feature/COMM-1842-measured-boot-event
bugfix/COMM-1901-dhcp-renewal
hotfix/COMM-2010-startup-crash

Rules:

• Branch from current main; keep branches small and merge frequently.
• Include Jira key in branch, commit, and MR title.
• Prohibit direct pushes to main; delete feature branches after merge.
• Create a release branch only when stabilizing or maintaining a specific release. Patch under review and forward-port fixes to main.
• Tag releases and retain links to source commit, artifact, configuration, and tests.

Merge requests and gates

Each MR includes Jira link, summary/reason, design/interface impacts, test evidence (what ran, target/configuration, result), risks and recovery/rollout notes, documentation impact, and tests not run with the reason.

Automate gates where possible:

• Build and static checks pass.
• Unit/component tests pass.
• Relevant integration, security, or HIL checks pass, or an authorized owner records an approved, time-bounded exception.
• No unresolved discussions; required approvals are present.
• Apply the project’s target-branch freshness policy.

Approver count

Start with one independent approver for ordinary changes and two for high-impact changes. The author does not count. A second reviewer should add a distinct perspective.

|Change type                                                                                                 |Suggested approvals                                                                                           |
|------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------:|
|Routine localized change with passing tests                                                                 |1 peer                                                                                                        |
|Shared middleware, API, common library, cross-product behavior                                              |2: component owner and another reviewer                                                                       |
|Boot flow, secure/measured boot, cryptography, key handling, safety behavior, critical release configuration|2: domain reviewer and independent reviewer; add security/systems/QA when rules require                       |
|Emergency hotfix                                                                                            |1 qualified reviewer before merge when feasible; document exception and complete follow-up review/verification|

Use Code Owners or equivalent rules for critical paths. Protect main from direct pushes. Adjust approvals to risk classification and contract.

Operating rules

• Keep one authoritative Jira issue for each independently verifiable change.
• Link ticket, branch, MR, commit, test results, and release record.
• Preserve configuration and test-environment identifiers for embedded/HIL results.
• Record deviations and deferred tests with an owner and due date.
• Review bottlenecks and escaped defects; ticket volume and approval count are not quality measures.

References

• ISO/IEC/IEEE 12207:2026
• ISO/IEC/IEEE 15288
• ISO/IEC/IEEE 29148:2018
• ISO/IEC 25010:2023
• IEEE 1012-2024
• GitLab branching strategies
• GitLab MR workflows
• GitLab MR approval rules
• Atlassian Jira issue types
• Atlassian user stories
