# PMIx Standard Administrative Steering Committee (ASC) 4Q 2025 Meeting

 * **Date**: October 14 & 16, 2025
    - Note: Full agenda covered on Day 1 - Cancelled Day 2, Oct. 16, 2025.
 * **Time**: 10 am - 1 pm US Central Daylight Time each day
 * **Location**: Virtual Meeting. [Zoom Info](https://pmix.github.io/captcha/) (link also in the Active notes Google doc below)
 * **Active Notes Link**: [Google Doc](https://docs.google.com/document/d/1uSa3D3TtATdghK5yqeXtIO6wV1kG7N2GhzztlSqEacQ/edit?usp=sharing) - Please add your name and affiliation.
 * **Voting Link**: [ASC 25-Q4 Voting](https://docs.google.com/forms/d/e/1FAIpQLSd4VOROF_UQRSbmXkuWvsEoa12mrY5JktkQMmkPiVPv2ekJ7w/viewform?usp=dialog )

## Quick Links
 * Governance Document [[latest](https://github.com/pmix/governance/releases)]

## Agenda

This meeting has a floating agenda with specific synchronization points to keep us on track. Rough time estimates are provided per agenda item, and the co-chairs plan to cover the topics in the order seen below. However, since some agenda items will take longer/shorter than anticipated, an exact start/end timing is not guaranteed, and some items may float to the second day. If you cannot attend the full meeting and are presenting, please let the co-chairs know, and we can plan accordingly.

<!-- * Meeting [Slides](files/2021-10-ASC/2021-10-ASC-Meeting.pdf "PMIx ASC Meeting Slides PDF") -->

#### Day 1: (10 am - 1 pm US Central Daylight Time)

|Start      | End    | Topic  |
|-----------|--------|--------|
| 10:00 am  | 10:05 am | Gathering (--)
| 10:05 am  | 10:10 am | Roll Call 
| 10:10 am  | 11:30 am | _Discussion of agenda items_
| 11:30 am  | 11:45 am | **_Break_**
| 11:45 am  |  1:00 pm | _Discussion of agenda items_


#### Agenda Items

* Administrative announcement

  - Clarification from 25Q3 - voting on PR526 was listed in notes as
    First vote for Provisional, but was actually First vote for Stable
    Corrected on today's voting card.
  - SC25 BoF accepted
  - Calendar
    - Next monthly: Nov. 13, 2025
  - (Candidate) Calendar FY26 quarterly
    - Follows dates used in 2025
    - We will finalize at Nov/Dec monthly meetings
    - ASC 26Q1: Jan 20, 22
    - ASC 26Q2: May 5, 7
    - ASC 26Q3: July 14, 16
    - ASC 26Q4: Oct 13, 15
  - Open PMIx ASC position:
    - co-secretary: Open

* **Officer nominations**:

* Working Groups Updates:
  - IAWG (Ken Raffenetti)
  - Dynamic/Tools (Isaias Compres)
  - Call for new WGs?

* **PMIx Standard PRs for review/voting**:

* Release planning
  - [PMIx v6.0 Standard](https://github.com/pmix/pmix-standard/milestone/10)
  - [PMIx v7 Standard](https://github.com/pmix/pmix-standard/milestone/11)

* **Plenary discussion items**
  - Other/Open discussion

* **PMIx Standard PRs up for a Second Vote (Stable)**:
  - [Elevate provisional and convert macros to APIs #526](https://github.com/pmix/pmix-standard/pull/526) (Ralph)

* **PMIx Standard PRs up for a Reading and First Vote**:
  - Provisional: [Update Group Construct entry #520](https://github.com/pmix/pmix-standard/pull/520) (Ralph)
  - Provisional: [Provide access to resource usage for processes and nodes #521](https://github.com/pmix/pmix-standard/pull/521) (Ralph)
  - Provisional: [Replace the "log" server module fn with a "log2" #522](https://github.com/pmix/pmix-standard/pull/522) (Ralph)

* **Open issues**
 - [non-drift issues](https://github.com/pmix/pmix-standard/issues?q=is%3Aissue%20state%3Aopen%20in%3Atitle%20NOT%20%22drift%22%20in%3Atitle&page=1)

* **Governance Votes**
  -
* **Governance PRs up for a Reading (Errata)**:
  -
* **Governance PRs up for a Second Vote**:
  -
* **Governance PRs up for a Reading and First Vote**:
  -
* **PMIx Standard PRs up for a Reading (Provisional)**:
  -
* **PMIx Standard PRs up for a Reading (Errata)**:
  -



# Attendance

|Person             | Institution       | Day 1  | Day 2 |
|-------------------|-------------------|--------|-------|
| Aurelien Bouteiller | AMD             |   Y    |       |
| Thomas Naughton   | ORNL              |   Y    |       |
| Ken Raffenetti    | ANL               |   Y    |       |
| Isaias Compres    | TUM               |   Y    |       |
| Ralph Castain     | self              |   Y    |       |
| Norbert Eicker    | JSC               |   Y    |       |





# Meeting Notes:

## Day 1: Oct. 14, 2025: PMIx ASC 25Q4
- SC25 BoF planning
  - Plan to give brief update (last BoF 3yrs ago)
  - Next generation of work driven by scheduling aspects (e.g., NERSC, TUM,
    etc.), leverage pmix/prte to solve (main focus being this dynamic
    environment issue). Generate discussion on experiences and any
    gaps/areas for future work.

- Met a quorum for votes
- Need to get 526 moving forward, also will unblock others (520,521,522)
- Current discussion on 520,521,522 have all taken place on ticket and all questions have been resolved
  - Much of the discussion was related to log2 (522) being unusual looking
    due to the patch formatting, but is correct
- Session init times, https://eurompi.org/program
- Review/discuss 520, 521, 522
    - Good discussion on 520 group construct
- Ken will send doodle poll on IAWG possibly adjust meeting time
- Will send voting
  - [ASC 25-Q4 Voting](https://docs.google.com/forms/d/e/1FAIpQLSd4VOROF_UQRSbmXkuWvsEoa12mrY5JktkQMmkPiVPv2ekJ7w/viewform?usp=dialog )

- PMIx Standard PRs for discussion/review:
  - Note: We discussed all of these PRs during 25Q3 meeting.  A few were larger and we decided to hold them out of vote to give more time for review.
- PMIx Standard PRs up for a Second Vote (Stable):
  - Elevate provisional and convert macros to APIs #526 (Ralph)
- PMIx Standard PRs up for a Reading and First Vote:
  - Provisional: Update Group Construct entry #520 (Ralph)
  - Provisional: Provide access to resource usage for processes and nodes #521 (Ralph)
  - Provisional: Replace the "log" server module fn with a "log2" #522


## ~~Day 2: Oct. 16, 2025: PMIx ASC 25Q4~~
- Cancelled Day 2, full agenda covered on Day 1.



Voting Results
--------------
- All 4 votes passed.
  - Stable: PR 526 (Vote 2)
    - Elevate provisional and convert macros to APIs
    - https://github.com/pmix/pmix-standard/pull/526
    - 7 yes, 0 No, 0 Abstain

  - Provisional: PR 520 (Vote 1)
    - Update Group Construct entry
    - https://github.com/pmix/pmix-standard/pull/520
    - 7 yes, 0 No, 0 Abstain

  - Provisional: PR 521 (Vote 1)
    - Provide access to resource usage for processes and nodes
    - https://github.com/pmix/pmix-standard/pull/521
    - 6 yes, 0 No, 1 Abstain

  - Provisional: PR 522 (Vote 1)
    - Replace the "log" server module fn with a "log2"
    - https://github.com/pmix/pmix-standard/pull/522
    - 7 yes, 0 No, 0 Abstain

