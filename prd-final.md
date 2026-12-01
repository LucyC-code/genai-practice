# CampusCue: Final Product Requirements Document
**Lucy Crowe | ESTEEM | Final submission: December 3, 2026**

## Product scope and primary user
CampusCue is a campus-event discovery and announcement-extraction prototype for Notre Dame students. Its primary user is a student who wants to find relevant opportunities without checking several calendars and informal announcement channels. Graduate students are an important example: eligibility and availability matter as much as the number of listings. A secondary task lets a student turn an announcement they are permitted to share into a structured draft for the feed.

The intended benefit is less searching and manual transcription, with enough context to check an event before acting on it. The checkpoint evidence supports initial discovery and draft preparation. It does not establish comprehensive campus coverage, increased attendance, or sustained demand. CampusCue is not an authoritative university calendar.

This document describes the revised checkpoint prototype and the evaluation already recorded in the repository. No new feature development or fresh performance evaluation is claimed for the final assignment. The repository README records the merge of the revised Replit code with the earlier GitHub documentation; older synchronization warnings remain historical. The exact currently deployed revision is not independently established here.

## Central user journey
A student opens **Discover**, searches or selects up to four categories, and optionally specifies class year, date, or availability. Categories combine with OR. The app filters individual occurrences before grouping recurring Mass schedules. It displays both occurrence and card counts, and the student can expand a series to see matching times, venues, and source links. An overnight availability window such as 22:00–02:00 includes the following morning under the documented campus-time rules. Partial or invalid windows show an explanation and zero matches.

To contribute an announcement, the student opens **Submit**, pastes authorized text, selects a source label, and optionally supplies the original post time. For example: `Free boba and board games tomorrow at 7pm in Duncan 210.` The service returns an editable draft with a date, time, location, summary, and uncertainty notes. The student compares it with the original text and reference timestamp, supplies any genuinely verified missing core details, and confirms review before publishing. Editing clears that confirmation. Discard removes the draft. Nothing is automatically published after extraction.

The result is either a reviewable event card, a clearly incomplete draft, or a visible validation/error/no-event response. Selecting GroupMe or Instagram labels pasted text; it does not connect to those accounts.

## Features and status
| Capability | Checkpoint status and boundary |
| --- | --- |
| Search, categories, audience, date and availability filters | Functional. Unknown eligibility is not guessed; strict time matching excludes unknown starts. |
| Recurring-event grouping | Functional for explicitly identified Mass schedules. Broader series grouping is planned. |
| Live text extraction | Functional through the configured `gpt-5.4-mini` OpenAI-compatible Replit integration. Outputs require review. |
| Relative dates and summaries | Functional deterministic campus-date checks and absolute-date normalization for supported expressions. Ambiguous language still needs confirmation. |
| Review, editing and publication | Functional. UI and API require title, valid date, start time and review confirmation. This is not organizer verification. |
| Saved structured events | Functional PostgreSQL persistence; the checkpoint browser evaluation observed a synthetic record after reload and recorded its later cleanup. |
| Public-source feed | Manually researched/imported snapshots. No continuous source synchronization. |
| Calendar/export and responsive layout | Implemented; export has unit coverage and a targeted mobile header fix was checked. Comprehensive export integration and accessibility are not established. |
| Privacy and moderation | Partial. Notices, memory-only raw input and reduced logging exist. Automatic redaction and authenticated organizer moderation are not implemented. |
| Simulated behaviour | No simulated successful-AI fallback. The narrow date/time-only path is explicitly rule-based; synthetic test inputs are sample data. |

## AI role and user control
AI operates after text submission and before human review. Inputs are the announcement, source-channel label, and campus-local reference context. Outputs include structured event facts, a short summary, category/tags, missing-field indicators and uncertainty notes; the service can return multiple drafts.

A model is useful because informal announcements vary in phrasing, order, punctuation and completeness. Search helps retrieve existing listings but does not structure a new pasted announcement. Templates would require users to transcribe the information themselves. Rules are preferable for precise date arithmetic, required fields, and availability containment, so those tasks remain deterministic. A narrow fragment such as `tomorrow at 7pm` can produce a labeled rule-based incomplete draft without an AI call.

The model does not establish authenticity, permission to share, or eligibility. Users can inspect the source, edit or discard drafts, and choose whether to publish. Unknown fields remain visibly unconfirmed. A required review confirmation adds friction deliberately, because other students may rely on the published information.

## Implementation overview
A React/Vite interface provides discovery and submission screens. An Express API reads and writes structured events in PostgreSQL. For ordinary extraction requests, the API sends text to the existing external model integration, validates the returned structure, applies supported campus-date rules, and returns drafts to the interface. Raw pasted text and drafts remain in page memory within the app; structured records enter the database only after publication. External provider/platform retention is outside the app's control.

Public-source imports are a separate, reviewed manual process. Source links remain attached to listings, but organizers' later changes do not automatically update the snapshot. The interface and API cooperate on required-field validation; the confirmation field is a user assertion rather than authentication.

## Evidence and product decisions
**Reduce repetition without hiding opportunities.** A peer found that Masses dominated the feed. The checkpoint browser session on November 15 showed 426 matching occurrences as five cards, including 422 Mass occurrences in one expandable series. Filtering before grouping preserved the matching dates and venues. This supports reduced visual repetition, not a measured improvement in task completion time or a guarantee of a diverse source mix.

**Use rules to check model dates.** A peer's October 30 late-night “tomorrow” case shifted by a day. With the original post reference set to October 30 at 21:30 campus time, three recorded boba extractions agreed on October 31 at 19:00 and Duncan 210. A Thursday challenge still produced a wrong model date; deterministic code corrected it. Browser testing also found a contradictory explanation, prompting a separate fix to the review note. Correct structured data and correct explanatory text both matter.

**Require review and preserve missing information.** Five invalid publication requests returned HTTP 400 without insertion, and the browser kept Publish disabled for a missing start time even after review was checked. A complete, clearly labeled synthetic record persisted after reload. These findings support the tested validation and persistence paths. They do not prove that a user actually checked the source or that a plausible false event would be caught.

Evidence: [checkpoint test table](revision.md#actual-evaluation), [anonymized feedback response](revision.md#anonymized-feedback-response), [controlled before-and-after comparison](revision.md#before-and-after-under-controlled-conditions), and [browser results and fixes](evaluation-browser.md). The repository records 31 passing deterministic regression tests; those tests and three model repeats are bounded evidence, not a general reliability percentage.

## Limitations and next priorities
Supported use is browsing sourced opportunities and preparing drafts for review. Limits include stale listings, incomplete audience metadata, inconsistent model notes, ambiguous date language, unverified contributors, and private details surviving in published summaries. Model-service failures and broader accessibility need further evaluation. No claim of automatic private-channel collection or comprehensive event reconciliation is made.

The most valuable next step is stronger source provenance and correction handling, particularly when several event dates or registration deadlines appear in one announcement. Source-backed recurrence identifiers could then extend grouping safely beyond Masses. Optional pre-send detection of private contact details could reduce accidental disclosure, provided users see its false-positive and false-negative limits. These remain future priorities, outside the submitted checkpoint scope.
