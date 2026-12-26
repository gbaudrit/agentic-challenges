# Demonstration walkthrough

Use the repository's real GitHub issues and actual commits. This is a proposed recording sequence, not a pre-completed demo.

## 1. Frame the initiative

Give the planning agent the [product brief](product-brief.md). Create a native Epic titled `Bookmark collections` and its mandatory architecture/planning and integration preparation Stages plus direct delivery Review Task. Create/reuse known Features; let planning identify additional genuine Features. Capture the hierarchy, the native relationship from each implementation Feature to the planning Stage, and Backlog versus Todo. Ask the maintainer to validate the plan before execution.

## 2. Establish independent delivery

A possible decomposition (confirm with planning):

```text
Bookmark collections (Epic)
├── Bookmark collections architecture and planning (Stage)
├── Collection management (Feature)
│   ├── Collection management implementation (Stage)
│   ├── Collection management security review (Stage)
│   ├── Collection management UX review (Stage)
│   └── Validate collection management delivery (Review Task)
├── Bookmark management (Feature)
│   ├── Bookmark management implementation (Stage)
│   ├── Bookmark management security review (Stage)
│   ├── Bookmark management UX review (Stage)
│   └── Validate bookmark management delivery (Review Task)
├── Bookmark collections integration preparation (Stage)
└── Validate bookmark collections delivery (Review Task)
```

Search may be a Task of Bookmark management or another Feature only if independently deliverable. Model the actual prerequisite at its smallest level, e.g. a collection contract Task before a bookmark persistence Task. An optional Task Group is justified only by a shared delegable outcome.

## 3. Implement and qualify

One responsible agent per Stage coordinates real Tasks and optional bounded delegation. Show Task completion on the designated implementation branch and the associated PR/test evidence. After the implementation Stage is Done, show security and UX Stage readiness; dispatch independent reviews in parallel, selecting only relevant specialized Review Tasks. Capture explicit human UX acceptance.

## 4. Handle real findings

If a review discovers a genuine in-scope defect, create the Remediation Stage, put the Bug beneath it and make that Bug natively block the affected Review Task. Show that unrelated review work can continue and already valid implementation history stays intact. Close the Bug only after verified correction in the candidate; re-review affected evidence. If no defect is found, show the successful path rather than invent one.

## 5. Finish delivery

Show the direct Feature delivery Review Task and the distinction between candidate readiness and actual qualified integration. Integrate the Feature into its designated target; close it only after verification. Prepare the consolidated Epic candidate; validate aggregate acceptance and current baseline, complete the Epic delivery gate, then integrate into main through the approved PR flow. Show final native statuses, not merely a percentage. A release milestone is separate and assigned only if actually planned.

## 6. Optional deferred automated UX coverage

If a new reusable automated journey is deferred, track it in a standalone UX coverage Feature with its own scenario Task and one-way native dependency on the implementation issue. Demonstrate that this does not hold a completed implementation Feature open, while required tests and actual UX acceptance remain mandatory.
