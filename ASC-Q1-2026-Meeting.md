# PMIx Standard Administrative Steering Committee (ASC) 1Q 2026 Meeting

 * **Date**: Jan. ~~20~~ & 22, 2026
   - *Note: Day 1 (20-jan-2026) cancelled.*
 * **Time**: 10 am - 1 pm US Central Daylight Time each day
 * **Location**: Virtual Meeting. [Zoom Info](https://pmix.org/captcha) (link also in the Active notes Google doc below)
 * **Active Notes Link**: [Google Doc](https://docs.google.com/document/d/1uSa3D3TtATdghK5yqeXtIO6wV1kG7N2GhzztlSqEacQ/edit?usp=sharing) - Please add your name and affiliation.

## Quick Links
 * Governance Document [[latest](https://github.com/pmix/governance/releases)]
 * **[TODO-HERE: Voting Link](https://forms.gle/Sqf3tavAL1QKLHjeA)**

## Agenda
<!-- (Finalized xxx. xx, 2026) -->

This meeting has a floating agenda with specific synchronization points to keep us on track. Rough time estimates are provided per agenda item, and the co-chairs plan to cover the topics in the order seen below. However, since some agenda items will take longer/shorter than anticipated, an exact start/end timing is not guaranteed, and some items may float to the second day. If you cannot attend the full meeting and are presenting, please let the co-chairs know, and we can plan accordingly.

<!-- * Meeting [Slides](files/2021-10-ASC/2021-10-ASC-Meeting.pdf "PMIx ASC Meeting Slides PDF") -->

#### ~~Day 1: (10 am - 1 pm US Central Daylight Time)~~ (cancelled day 1)

|Start      | End    | Topic  |
|-----------|--------|--------|
| 10:00 am  | 10:05 am | Gathering (--)
| 10:05 am  | 10:10 am | Roll Call (**We will start roll call promptly at this time**)
| 10:10 am  | 11:30 am | _Discussion of agenda items_
| 11:30 am  | 11:45 am | **_Break_**
| 11:45 am  |  1:00 pm | _Discussion of agenda items_

#### Day 2: (10 am - 1 pm US Central Daylight Time)

|Start      | End    | Topic  |
|-----------|--------|--------|
| 10:00 am  | 10:05 am | Gathering (--)
| 10:05 am  | 11:30 am | _Discussion of agenda items_
| 11:30 am  | 11:50 am | **_Voting and Break_** [Voting Link](https://www.surveymonkey.com/TODO-HERE)
| 11:50 am  | 12:45 am | _Administrative and Working Group agenda items_
| 12:45 am  |  1:00 pm | Closing discussion and wrap up

#### Agenda Items

* Administrative announcement
  * Calendar FY26
    * ASC 26Q2: May 12,14
    * ASC 26Q3: July 14, 16
    * ASC 26Q4: Oct 13, 15
  * Open PMIx ASC position:
    * co-secretary: Open

* **Officer nominations**:
* Working Groups Updates:
  * IAWG
  * Dynamic/Tools
  * Call for new WGs?
* Release planning
* **Governance Votes**
  * None
* **Governance PRs up for a Second Vote**:
  * None
* **Governance PRs up for a Reading and First Vote**:
  * None
* **PMIx Standard PRs up for a Reading (Provisional)**:
  * None
* **PMIx Standard PRs up for a Reading (Errata)**:
  * None
* **PMIx Standard PRs up for a Second Vote**:
  * None
* **PMIx Standard PRs up for a Reading and First Vote**:
  * None
* **[TODO-HERE: Voting Link](https://forms.gle/Sqf3tavAL1QKLHjeA)**

* **Plenary discussion items**
  * Editorial PRs
    -
  * Stalled PRs?
    -
  * New PRs
    -
  * Other/Open discussion

* Discussion on collectives return details
  - Following from [Ralph Castain pmix-forum (20-jan-2026)](https://groups.google.com/g/pmix-forum/c/ye1vzWSRc1s/m/UPy7McKSCgAJ?pli=1)

> Date: Tue, 20 Jan 2026 12:32:37
> Subject: [EXTERNAL] [pmix-forum] Input requested
>
>  ...[snip]...
>
> The current Standard stipulates that collectives such as PMIx_Fence are to:
>
> 1. Return PMIX_OPERATION_SUCCEEDED if the caller is a singleton
>
> 2. Return PMIX_OPERATION_SUCCEEDED if only local procs are involved in the colle
> ctive (i.e., the local PMIx server handles the operation without upcalling the h
> ost)
>
> 3. Return PMIX_SUCCESS if the above two conditions are not met and there is no i
> mmediate error found in the info passed to the API
>
> 4. Return an appropriate error otherwise
>
> The purpose behind returning OPERATING_SUCCEEDED was to indicate that the operation succeeded, but the user’s callback function was not going to be called because it was “atomically” completed.
>
> The question lies in the #2 requirement. Looking at the library, this requirement is not currently supported. IIRC, the change was made because some host environments wanted/needed to see that a fence had been called, even if it was locally completed. In other words, the PMIx server needed to upcall the host, even though the operation did not require any host involvement. In that scenario, the host will be calling the PMIx server’s callback function, and it will return whatever status code the host provides (hopefully SUCCESS).
>
> I’m okay with that behavior, but it does not really comply with the current Standard. The original document was aimed at avoiding a global host operation when one wasn’t truly needed - but perhaps that was an incorrect assumption. So should we change the Standard to remove #2? Or do I need to modify the library (e.g., check for local-only participants and convert SUCCESS to OPERATION_SUCCEEDED when the host calls the server back)?
>
> Need to know in time for the next release, currently planned for end-of-Jan. In the absence of input, I’ll assume we update the Standard and leave the library alone.



# Meeting Notes:

## Attendance

|Person             | Institution       | Day 2  |
|-------------------|-------------------|--------|
| Ralph Castain     | self              |   Y    |
| Isaias Compres    | TUM               |   Y    |
| Thomas Naughton   | ORNL              |   Y    |


# Day 2: Jan. 22, 2026: PMIx ASC 26Q1

## Highlights
- hwloc build issue: CUDA-enabled builds on systems without GPUs can crash (observed across multiple organizations). Brice is investigating; likely triggered when topology is accessed.
- Quarterly meetings were added back to the calendar; a single meeting link is now used via the CAPTCHA page.

## Technical Discussion
- Fence/collective semantics:
  - Current spec allows local-only participants to complete without host involvement; this can hide activity from host tools.
  - Direction: even if all participants are local, the host callback should run so the host sees the operation.
  - Return codes: discussion on when to return `PMIX_OPERATION_SUCCEEDED` vs `PMIX_SUCCESS`, especially for blocking vs non-blocking variants.
  - Ralph will review server/library behavior and adjust spec text to clarify callback/return-code semantics.

## Working Group Updates
- Dynamic processes WG (Isaias):
  - Meets first Wednesday monthly at 5pm Germany time (schedule unchanged).
  - Focus remains coordination and research; no new standard text yet.
  - Ongoing coordination with API Forum on dynamic process support; European projects exploring party/scheduler interactions.

## Action Items
- Thomas: create an issue to discuss idea (pros/cons) of moving standard text into Sphinx documentation with the PMIx library releases (agenda item for next month). (UPDATE: [Issue #529](https://github.com/pmix/pmix-standard/issues/529))
- Isaias: extend/verify the WG Zoom link and confirm the CAPTCHA page times/links are correct.
- Ralph: review fence/server return-code behavior and update spec wording on callback requirements.
- Investigate hwloc/CUDA crash on non-GPU systems (status update pending).

## Next Meetings
- Monthly meeting proceeds only if there are agenda items; otherwise it will be canceled.
- Next quarterly meeting is on the calendar in May 2026.
- OpenPMIx dev calls: first Thursday of each month at 11:00 (per calendar).
- Dynamic processes WG: first Wednesday monthly at 5pm Germany time.


# See also
 * [Meeting Transcript](ASC-Q1-2026-Meeting-transcript.txt)
