# Lead Qualification CRM

**Purpose:** One source of truth for discovering, qualifying, batching and manually contacting new prospects.

**Current ICP:** Independent Algerian trainers and small training academies that sell their own paid courses online, manage course operations themselves or with a small team, and do not use a dedicated LMS/course-community platform.

## How this CRM works

- Every lead-generation run creates a new numbered batch under [batches](./batches/).
- Each batch targets **100 new, fully qualified prospects**. Fewer are saved if fewer pass every gate; qualification standards are never weakened.
- Global Lead IDs are permanent and sequential (L-001, L-002, ...). Never recycle an ID.
- Previous batches, contacted leads, excluded prospects and do-not-contact records are checked before every run.
- New leads start as **Not contacted**. The user performs all outreach manually.
- Reported contact activity must be recorded in the relevant batch tracker and appended to [outreach history](./outreach-history.md).
- Unverified candidates are kept in the [research queue](./research-queue.md), not counted as qualified.
- Confirmed exclusions are kept in [excluded leads](./excluded-leads.md).
- Do not include city/wilaya in lead records.

## Batch index

| Batch | Date | Qualified leads | Lead IDs | Status |
|---|---|---:|---|---|
| [Batch 001](./batches/batch-001/) | 2026-11-08 | 2 | L-001–L-002 | Extended research pass; 23 unverified candidates; 31 excluded; 98 shortfall |

## Global pipeline

| Metric | Count |
|---|---:|
| Qualified leads generated | 2 |
| Unverified candidates in research queue | 29 |
| Not contacted | 2 |
| Contacted — awaiting response | 0 |
| Follow-up due | 0 |
| Replied | 0 |
| Interviews booked | 0 |
| Interviews completed | 0 |
| Not interested / Not a fit | 0 |
| Do not contact | 0 |
| Problem-evidence cases | 0 |
| Paid pilots | 0 |

Update these totals from batch trackers and outreach history on every run. Do not treat a generated lead as contacted. The unverified queue includes twenty-three candidates added/updated during Batch 001 plus six earlier candidate records/individual trainers; it is not a qualified-lead count.

## Existing records and suppression list

These records predate the batch CRM. Preserve their history and never include them as new cold-outreach prospects:

| Person / business | Existing status | Suppression reason |
|---|---|---|
| Amine / @af.coder | Contacted; conversation done | Previously contacted; Telegram payment/access workflow already discussed |
| @yacine.off.dev | Contacted | Previously contacted |
| @zeyd.ferhat | Contacted | Previously contacted; identity is not confirmed to be Zaid |
| @dynamis_sphere | Contacted; follow-up sent; awaiting response | Existing outreach |
| @truecode_space | Contacted; follow-up sent; awaiting response | Existing outreach |
| M.A. Productions / M.A. Academy | Initial message sent; awaiting response | Existing outreach |
| Zaid | Not a fit; uses Mighty Networks | Dedicated platform; exclude, no migration pitch |

**Identity rules:** Amine and @af.coder are the same person. Zaid and @zeyd.ferhat are not confirmed to be the same person. Amine Zeddoun / @amine_zeddoun is a separate person from Amine / @af.coder.

## Qualification definitions

A lead is counted as **Qualified** only when evidence establishes all mandatory gates: Algeria relevance, own paid course, online selling/delivery, small/independent owner-led operation, identified decision-maker, no dedicated LMS/community platform, public business contact route, and current activity.

- **Qualified:** Every mandatory gate passes with source-backed evidence.
- **Unverified:** One or more mandatory gates remain unknown. Not counted in a batch target.
- **Excluded:** A mandatory gate fails or the business is a confirmed duplicate / suppression.
- **Contact statuses:** Not contacted; Contacted — awaiting response; Follow-up due; Replied; Interview booked; Interview completed; Not interested; Not a fit; Do not contact.

A qualified ICP is not automatically a validated problem. Track interviews, workflow evidence, problem evidence and paid pilots separately.

## Run protocol

Before every batch:
1. Read this index, all previous batch records, exclusions, research queue and outreach history.
2. Read the ICP and evidence quality rules.
3. Deduplicate against all old and new records by brand, founder, domain, phone, email and social identities.
4. Suppress all previously contacted/excluded/do-not-contact prospects.
5. Research, verify, and save a new batch without overwriting prior records.

After every batch:
1. Reconcile CSV, qualification audit, sources and outreach tracker.
2. Update this global index and pipeline totals.
3. Append new contact events to outreach history only when the user reports them.
4. Show the user the batch links and manual contact tasks.

## Related files

- [ICP definition](../../01-icp/definition.md)
- [Evidence quality rules](../../14-evidence/quality-rules.md)
- [Excluded leads](./excluded-leads.md)
- [Research queue](./research-queue.md)
- [Outreach history](./outreach-history.md)
- [Batch directory](./batches/)
