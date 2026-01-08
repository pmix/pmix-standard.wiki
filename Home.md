# Welcome to the PMIx Standard wiki!

* Mailing list(s):
   * PMIx Standard (pmix-forum) Mailing list: https://groups.google.com/forum/#!forum/pmix-forum
   * OpenPMIx Implementation (pmix) Mailing list: https://groups.google.com/g/pmix
* SPI Project Link:
  * [https://www.spi-inc.org/projects/pmix/](https://www.spi-inc.org/projects/pmix/)


## Standardization Process

The PMIx standardization process is defined in the PMIx Governance document:

 * Current version of the [The PMIx Standard Governance Rules](https://github.com/pmix/governance/releases/latest)
 * [Governance Repo](https://github.com/pmix/governance)

## Active Working Groups

Below is a list of the active working groups along with links to more information about their meeting schedules.

The teleconference information is shared via a private link. Contact someone in the working group for the current link.

### Implementation Agnostic Document Working Group

 > This working group is reviewing the PMIx standard and reworking the text that assumes or requires a specific implementation of the PMIx standard. The effort is designed to better enable multiple implementations of the PMIx standard to be explored. The group seeks to also better define a separation between the three dimensions of the standard interface namely: clients, tools, and servers.

 * **Working Group Champion**: David Solt (IBM)
 * **Mailing list**: https://groups.google.com/forum/#!forum/pmix-forum-wg-impl-agnostic
 * **Meeting**: Mondays at 1 pm (US Central)
   * How to join: [https://pmix.org/captcha/](https://pmix.org/captcha/)

### Tools Working Group

 > The large scale and dynamic behaviour of current and post-exascale HPC installations require updates to existing tools and the creation of new ones.  This working group will update and extend the tools API to assist in the development of highly-scalable tools. Tool portability will be enhanced.  The tools interface will be extended with feedback and control mechanisms for both design time and online tools.

 * **Working Group Champion**: Isaías A. Comprés (TUM)
 * **Mailing list**: https://groups.google.com/g/pmix-forum-wg-tools
 * **Meeting**: First Wednesday of the month at 5 pm (Berlin time)
   * How to join: [https://pmix.org/captcha/](https://pmix.org/captcha/)
 * **Repository**: https://github.com/pmix/pmix-wg-tools

### Dynamic Workflows Working Group

 > Dynamic Workflow will focus on defining APIs/attributes by which dynamic applications can interact with the system management stack to request allocation changes, spawn and terminate processes, and other actions associated with workflow control. Initial efforts are expected to target Data Analytic (e.g., Spark) paradigms and then extend to look at typical AI (e.g., TensorFlow) operations. Some capability (e.g., PMIx_Allocate_resources and PMIx_Job_control) already exists, and so one of the WGs tasks will be to promote adoption and identify impedance mismatches between the dynamic workflow community and the existing PMIx definitions.

 * This working group has been combined and meets with the Tools working group (above)

## Working Groups on Hold

### Storage Working Group

 > Storage will investigate APIs/attributes by which applications, schedulers, and other subsystems can interact with storage subsystems. This can include the parallel file system (e.g., Lustre and GPFS) and non-file-based storage (e.g., DAOS), as well as caching mechanisms (e.g., burst buffers and network-near NVRAM caches). Expected areas might include:
        * Given a list of files and a uid/gid (or credential), return their accessibility status
        * Queries on available storage, supported storage strategies, storage subsystem topology, etc.
        * Delete, move files to specified locations
        * Specify storage policy for a given job

 * **(Former) Working Group Champion**: Shane Snyder (Argonne Nat. Lab.)
 * **Mailing list**: https://groups.google.com/forum/#!forum/pmix-forum-wg-storage

### Slicing/Grouping of functionality Working Group

 > Given the size and structure of the PMIx standard document, it can be difficult to find the PMIx components necessary for a given use-case. The goal of this working group is to provide a mechanism for focusing on the aspects of the standard that are of interest to a particular user/use-case.

 * **(Former) Working Group Champion**: Stephen Herbein (LLNL)
 * **Mailing list**: https://groups.google.com/forum/#!forum/pmix-forum-wg-func-slices
 * **Meeting**: Wednesday's at 11 am (Central)


## Use Cases

Use cases help to drive the development of the PMIx API. Below is a list of use cases that the PMIx community has defined thus far.

* [Issue #191](https://github.com/pmix/pmix-standard/issues/191) : Business Card Exchange for Process-to-Process Wire-up
* [Issue #216](https://github.com/pmix/pmix-standard/issues/216) : Debugging with Parallel Debuggers

Note that this list is not yet comprehensive in its coverage of PMIx use cases. Please see the prior [RFCs](https://github.com/pmix/rfcs) and [papers](https://pmix.org/publications/) for more examples.

To propose a new Use Case please file an Issue for discussion and select the "Use Case" Template.
You do not need to know the specific PMIx interfaces that might apply to your use case to open an issue for discussion. A general overview of the use case and its needs is enough to get the conversation going. The PMIx community can help identify existing interfaces/attributes that can be used, and collaborate with you on new interfaces/attributes, where necessary.


## Events

* 2022 Events <a name="events_2020"></a>
  * SC22 BoF: [Charting the PMIx Roadmap](https://sc22.supercomputing.org/presentation/?id=bof120&sess=sess379)
    - [Slides](files/2022-11-SC/2022-11-PMIx-SC-BoF.pdf "Overview Slides")
* 2021 Events <a name="events_2021"></a>
  * **[ECP Community BOF Days](https://www.exascaleproject.org/event/ecp-community-bof-days-2021/): Updates and Roadmap for the PMIx Community**
    - Wednesday, March 31, 2021 from 11-12:30 US Eastern
    - [Slides](files/2021-03-ECP/2021-03-PMIx-ECP-BoF.pdf "Overview Slides")
    - [[2021-03-31|Event-2021-03-31]] ECP Community BoF
* 2020 Events <a name="events_2020"></a>
  * PMIx Year-End 2020 Video
    - [YouTube Link](https://youtu.be/JrGuvnySJlI)
* 2019 Events <a name="events_2019"></a>
  * SC19 BoF: [Charting the PMIx Roadmap](https://sc19.supercomputing.org/session/index-sess=sess292.html)
    - [Slides](files/2019-11-SC/2019-11-PMIx-SC-BoF.pdf "Overview Slides")
  * System Runtime Interface Kick-off Meeting (Co-located with the [MPI Forum](https://www.mpi-forum.org/meetings/2019/03/agenda) )
    - [PMIx Overview Slides](files/2019-03-SRI/PMIx-Brief-Overview.pdf "PMIx Overview")
    - [PMI Overview Slides](files/2019-03-SRI/PMI-Overview.pdf "PMIx Overview")
* 2018 Events <a name="events_2019"></a>
  * SC18 BoF: [PMIx: Enabling Workflow Orchestration](https://sc18.supercomputing.org/?post_type=page&p=3479&id=bof102&sess=sess363)
    - [Slides](files/2018-11-SC/2018-11-PMIx-SC-BoF.pdf "Overview Slides")

## Meeting Information

Monthly PMIx Standard Meeting:
  * https://pmix.org/captcha/
  * Second Thursday of the month at Noon US Eastern / 9am US Pacific 
   \[[Calendar](https://calendar.google.com/calendar/u/0?cid=cG1peC5zdGFuZGFyZEBnbWFpbC5jb20)\]
   \[[iCal Subscription](https://calendar.google.com/calendar/ical/pmix.standard%40gmail.com/public/basic.ics)\]

### Regular Teleconference Meeting Notes

* 2026 Meetings <a name="mtg_2026"></a>
  * Google Docs [link](https://docs.google.com/document/d/1uSa3D3TtATdghK5yqeXtIO6wV1kG7N2GhzztlSqEacQ/edit?usp=sharing)
<!--
  * [[2026-12-10|Meeting 2026-12-10]] Meeting
  * [[2026-11-12|Meeting 2026-11-12]] Meeting
  * [[2026-10-08|Meeting 2026-10-08]] Meeting
  * [[2026-09-13|Meeting 2026-09-13]] Meeting
  * [[2026-08-08|Meeting 2026-08-08]] Meeting
  * [[2026-07-09|Meeting 2026-07-09]] Meeting
  * [[2026-06-11|Meeting 2026-06-11]] Meeting
  * [[2026-05-14|Meeting 2026-05-14]] Meeting
  * [[2026-04-09|Meeting 2026-04-09]] Meeting
  * [[2026-03-12|Meeting 2026-03-12]] Meeting
 -->
  * [[2026-02-12|Meeting 2026-02-12]] Meeting
  * 2026-01-08 - Meeting cancelled

* 2025 Meetings <a name="mtg_2025"></a>
  * Google Docs [link](https://docs.google.com/document/d/1uSa3D3TtATdghK5yqeXtIO6wV1kG7N2GhzztlSqEacQ/edit?usp=sharing)
  * [[2025-12-11|Meeting 2025-12-11]] Meeting
  * ~~[[2025-11-13|Meeting 2025-11-13]]~~ Meeting -- Cancelled monthly meeting
  * 2025-10-09 - Cancelled for ASC 4Q 2025 Meeting
  * [[2025-09-11|Meeting 2025-09-11]] Meeting
  * [[2025-08-14|Meeting 2025-08-14]] Meeting
  * 2025-07-10 - Canceled for ASC 3Q 2025 Meeting
  * [[2025-06-12|Meeting 2025-06-12]] Meeting
  * 2025-05-08 - Canceled for ASC 2Q 2025 Meeting
  * [[2025-04-10|Meeting 2025-04-10]] Meeting
  * [[2025-03-13|Meeting 2025-03-13]] Meeting
  * [[2025-02-13|Meeting 2025-02-13]] Meeting
  * ~~[[2025-01-09|Meeting 2025-01-09]] Meeting~~ - Cancelled for ASC 1Q 2025 Meeting

* 2024 Meetings <a name="mtg_2024"></a>
  * Google Docs [link](https://docs.google.com/document/d/1uSa3D3TtATdghK5yqeXtIO6wV1kG7N2GhzztlSqEacQ/edit?usp=sharing)
  * [[2024-12-12|Meeting 2024-12-12]] Meeting
  * [[2024-11-14|Meeting 2024-11-14]] Meeting
  * 2024-10-10 - Cancelled for ASC 3Q 2024 Meeting
  * [[2024-09-12|Meeting 2024-09-12]] Meeting
  * ~~[[2024-08-08|Meeting 2024-08-08]] - Cancelled monthly Meeting~~
  * 2024-07-11 - Cancelled for ASC 3Q 2024 Meeting
  * [[2024-06-13|Meeting 2024-06-13]] Meeting
  * [[2024-04-11|Meeting 2024-04-11]] Meeting
  * [[2024-03-14|Meeting 2024-03-14]] Meeting
  * [[2024-02-08|Meeting 2024-02-08]] Meeting
  * [[2024-01-11|Meeting 2024-01-11]] Meeting

* 2023 Meetings <a name="mtg_2023"></a>
  * Google Docs [link](https://docs.google.com/document/d/1uSa3D3TtATdghK5yqeXtIO6wV1kG7N2GhzztlSqEacQ/edit?usp=sharing)
  * [[2023-12-14|Meeting 2023-12-14]] Meeting
  * 2023-11-09 - Canceled for SC'23
  * 2023-10-12 - Canceled for ASC 4Q 2023 Meeting
  * [[2023-09-14|Meeting 2023-09-14]] Meeting
  * [[2023-08-10|Meeting 2023-08-10]] Meeting
  * 2023-07-13 - Canceled for ASC 3Q 2023 Meeting
  * [[2023-06-08|Meeting 2023-06-08]] Meeting
  * 2023-05-11 - Canceled for ASC 2Q 2023 Meeting
  * [[2023-04-13|Meeting 2023-04-13]] Meeting
  * [[2023-03-09|Meeting 2023-03-09]] Meeting
  * [[2023-02-09|Meeting 2023-02-09]] Meeting
  * 2023-01-12 - Canceled for ASC 1Q 2023 Meeting
* 2022 Meetings <a name="mtg_2022"></a>
  * Google Docs [link](https://docs.google.com/document/d/1uSa3D3TtATdghK5yqeXtIO6wV1kG7N2GhzztlSqEacQ/edit?usp=sharing)
  * [[2022-12-08|Meeting 2022-12-08]] Meeting
  * [[2022-11-10|Meeting 2022-11-10]] Meeting
  * 2022-10-13 - Canceled for ASC 4Q 2022 meeting
  * [[2022-09-08|Meeting 2022-09-08]] Meeting
  * 2022-08-11 - Canceled for ASC 3Q 2022 meeting
  * [[2022-07-14|Meeting 2022-07-14]] Meeting
  * [[2022-06-09|Meeting 2022-06-09]] Meeting
  * 2022-05-12 - Canceled for ASC 2Q 2022 meeting
  * [[2022-04-14|Meeting 2022-04-14]] Meeting
  * [[2022-03-10|Meeting 2022-03-10]] Meeting
  * 2022-02-10 - Canceled for ASC 1Q 2022 Meeting
  * [[2022-01-13|Meeting 2022-01-13]] Meeting
* 2021 Meetings <a name="mtg_2021"></a>
  * Google Docs [link](https://docs.google.com/document/d/1uSa3D3TtATdghK5yqeXtIO6wV1kG7N2GhzztlSqEacQ/edit?usp=sharing)
  * [[2021-12-09|Meeting 2021-12-09]] Meeting
  * [[2021-11-11|Meeting 2021-11-11]] Meeting
  * 2021-10-14 - Canceled for ASC 4Q 2021 meeting
  * [[2021-09-09|Meeting 2021-09-09]] Meeting
  * 2021-08-12 Meeting - Canceled due to conflicts
  * 2021-07-08 - Canceled for ASC 3Q 2021 meeting
  * [[2021-06-10|Meeting 2021-06-10]] Meeting
  * 2021-05-13 - Canceled for ASC 2Q 2021 meeting
  * [[2021-04-08|Meeting 2021-04-08]] Meeting
  * [[2021-03-11|Meeting 2021-03-11]] Meeting
  * 2021-02-11 - Canceled for ASC 1Q 2021 Meeting
  * [[2021-01-14|Meeting 2021-01-14]] Meeting
* 2020 Meetings <a name="mtg_2020"></a>
  * Google Docs [link](https://docs.google.com/document/d/1uSa3D3TtATdghK5yqeXtIO6wV1kG7N2GhzztlSqEacQ/edit?usp=sharing)
  * [[2020-12-10|Meeting 2020-12-10]] Meeting
  * [[2020-11-12|Meeting 2020-11-12]] Meeting
  * 2020-10-09 (No Meeting due to ASC quarterly meeting)
  * [[2020-09-10|Meeting 2020-09-10]] Meeting
  * [[2020-08-14|Meeting 2020-08-14]] Meeting
  * [[2020-07-10|Meeting 2020-07-10]] Meeting
  * [[2020-06-12|Meeting 2020-06-12]] Meeting
  * [[2020-05-08|Meeting 2020-05-08]] Meeting
  * 2020-04-10 (No Meeting)
  * [[2020-03-13|Meeting 2020-03-13]] Meeting
  * [[2020-02-14|Meeting-2020-02-14]] Meeting
  * [[2020-01-10|Meeting-2020-01-10]] Meeting
* 2019 Meetings <a name="mtg_2019"></a>
  * Google Docs [link](https://docs.google.com/document/d/1uSa3D3TtATdghK5yqeXtIO6wV1kG7N2GhzztlSqEacQ/edit?usp=sharing)
  * [[2019-12-13|Meeting-2019-12-13]] Meeting
  * [[2019-11-08|Meeting-2019-11-08]] Meeting
  * 2019-10-18 : No meeting
  * [[2019-10-11|Meeting-2019-10-11]] Meeting
  * [[2019-10-04|Meeting-2019-10-04]] Meeting
  * 2019-09-27 : No meeting
  * [[2019-09-20|Meeting-2019-09-20]] Meeting
  * [[2019-09-13|Meeting-2019-09-13]] Meeting
  * [[2019-09-06|Meeting-2019-09-06]] Meeting
  * 2019-08-30 : No meeting
  * [[2019-08-23|Meeting-2019-08-23]] Meeting
  * [[2019-08-16|Meeting-2019-08-16]] Meeting
  * [[2019-08-09|Meeting-2019-08-09]] Meeting
  * [[2019-08-02|Meeting-2019-08-02]] Meeting
  * [[2019-07-26|Meeting-2019-07-26]] Meeting
  * [[2019-07-19|Meeting-2019-07-19]] Meeting
  * [[2019-07-12|Meeting-2019-07-12]] Meeting
  * 2019-07-05 : No meeting
  * [[2019-06-28|Meeting-2019-06-28]] Meeting
  * [[2019-06-21|Meeting-2019-06-21]] Meeting
  * [[2019-06-14|Meeting-2019-06-14]] Meeting
  * [[2019-06-07|Meeting-2019-06-07]] Meeting
  * [[2019-05-31|Meeting-2019-05-31]] Meeting
  * [[2019-05-24|Meeting-2019-05-24]] Meeting
  * [[2019-05-17|Meeting-2019-05-17]] Meeting
  * [[2019-05-10|Meeting-2019-05-10]] Meeting
  * [[2019-05-03|Meeting-2019-05-03]] Meeting
  * [[2019-04-26|Meeting-2019-04-26]] Meeting
  * [[2019-04-12|Meeting-2019-04-12]] Meeting
  * [[2019-04-05|Meeting-2019-04-05]] Meeting
  * [[2019-03-29|Meeting-2019-03-29]] Meeting
  * [[2019-03-22|Meeting-2019-03-22]] Meeting
  * [[2019-03-04|Meeting-2019-03-04]] Meeting
* 2018 Meetings <a name="mtg_2018"></a>
  * [[2018-06-06|Meeting-2018-06-06]] Meeting
  * [[2018-05-09|Meeting-2018-05-09]] Meeting

### PMIx Administrative Steering Committee (ASC) Quarterly Meetings
 * [Calendar](https://calendar.google.com/calendar/u/0?cid=cG1peC5zdGFuZGFyZEBnbWFpbC5jb20)
     \[[iCal Subscription](https://calendar.google.com/calendar/ical/pmix.standard%40gmail.com/public/basic.ics)\]

 * **2026** <a name="std_mtg_2026"></a>
   * [[2026 - Q1|ASC-Q1-2026-Meeting]] Meeting - Tues., Jan. 20 & Thurs., Jan. 22 (Virtual) 10am-1pm CT each day
   * [[2026 - Q2|ASC-Q2-2026-Meeting]] Meeting - Tues., May  12 & Thurs., May  14 (Virtual) 10am-1pm CT each day
   * [[2026 - Q3|ASC-Q3-2026-Meeting]] Meeting - Tues., Jul. 14 & Thurs., Jul. 16 (Virtual) 10am-1pm CT each day
   * [[2026 - Q4|ASC-Q4-2026-Meeting]] Meeting - Tues., Oct. 13 & Thurs., Oct. 15 (Virtual) 10am-1pm CT each day

 * **2025** <a name="std_mtg_2025"></a>
   * [[2025 - Q1|ASC-Q1-2025-Meeting]] Meeting - Tues., Jan. 28 & Thurs., Jan. 30 (Virtual) 10am-1pm CT each day
   * [[2025 - Q2|ASC-Q2-2025-Meeting]] Meeting - Tues., May 6 & Thurs., May 8 (Virtual) 10am-1pm CT each day
   * [[2025 - Q3|ASC-Q3-2025-Meeting]] Meeting - Tues., July 15 & Thurs., July 17 (Virtual)  10am-1pm CT each day
   * [[2025 - Q4|ASC-Q4-2025-Meeting]] Meeting - Tues., Oct. 14 & Thurs., Oct. 16 (Virtual)  10am-1pm CT each day

 * **2024** <a name="std_mtg_2024"></a>
   * [[2024 - Q1|ASC-Q1-2024-Meeting]] Meeting - Tues., Jan. 23 & Thurs., Jan. 25 (Virtual) 10am-1pm CT each day
   * [[2024 - Q2|ASC-Q2-2024-Meeting]] Meeting - Tues., May 7 & Thurs., May 9 (Virtual) 10am-1pm CT each day
   * [[2024 - Q3|ASC-Q3-2024-Meeting]] Meeting - Tues., July 16 & Thurs., July 18 (Virtual)  10am-1pm CT each day
   * [[2024 - Q4|ASC-Q4-2024-Meeting]] Meeting - Tues., Oct. 15 & Thurs., Oct. 17 (Virtual)  10am-1pm CT each day

 * **2023** <a name="std_mtg_2023"></a>
   * [[2023 - Q1|ASC-Q1-2023-Meeting]] Meeting - Tues., Jan. 24 & Thurs., Jan. 26 (Virtual) 10am-1pm CT each day
   * [[2023 - Q2|ASC-Q2-2023-Meeting]] Meeting - Tues., May 9 & Thurs., May 11 (Virtual) 10am-1pm CT each day
   * [[2023 - Q3|ASC-Q3-2023-Meeting]] Meeting - Tues., July 18 & Thurs., July 20 (Virtual)  10am-1pm CT each day
   * [[2023 - Q4|ASC-Q4-2023-Meeting]] Meeting - Tues., Oct. 17 & Thurs., Oct. 19 (Virtual)  10am-1pm CT each day

 * **2022** <a name="std_mtg_2022"></a>
   * [[2022 - Q1|ASC-Q1-2022-Meeting]] Meeting - Tues., Feb. 15 & Thurs., Feb. 17 (Virtual) 10am-1pm CT each day
   * [[2022 - Q2|ASC-Q2-2022-Meeting]] Meeting - Tues., May  10 & Thurs., May  12 (Virtual) 10am-1pm CT each day
   * [[2022 - Q3|ASC-Q3-2022-Meeting]] Meeting - Tues., Aug.  9 & Thurs., Aug. 11 (Virtual) 10am-1pm CT each day
   * [[2022 - Q4|ASC-Q4-2022-Meeting]] Meeting - Tues., Oct. 25 & Thurs., Oct. 27 (Virtual) 10am-1pm CT each day

 * **2021** <a name="std_mtg_2021"></a>
   * [[2021 - Q1|ASC-Q1-2021-Meeting]] Meeting - Tues., Feb. 16 & Thurs., Feb. 18 (Virtual) 10am-1pm CT each day
   * [[2021 - Q2|ASC-Q2-2021-Meeting]] Meeting - Tues., May 11 & Thurs., May 13 (Virtual) 10am-1pm CT each day
   * [[2021 - Q3|ASC-Q3-2021-Meeting]] Meeting - Tues., July 20 & Thurs., July 22 (Virtual) 10am-1pm CT each day
   * [[2021 - Q4|ASC-Q4-2021-Meeting]] Meeting - Tues., Oct. 26 & Thurs., Oct. 28 (Virtual) 10am-1pm CT each day

 * **2020** <a name="std_mtg_2020"></a>
   * [[2020 - Q4|ASC-Q4-2020-Meeting]] Meeting - Oct. 1, 2020 (Virtual)
     - This was meant to be a Face-to-Face co-located with MPI Forum in Austin, TX (Texas Advanced Computing Center), but due to COVID-19 the Co-Chairs have decided to move this to a virtual meeting.
   * [[2020 - Q3|ASC-Q3-2020-Meeting]] Meeting - July 22, 2020 (Virtual)
   * [[2020 - Q2|ASC-Q2-2020-Meeting]] Meeting - April 15, 2020 (Virtual)
   * [[2020 - Q1|ASC-Q1-2020-Meeting]] Meeting - Jan. 23, 2020 (Virtual)
 * **2019** <a name="std_mtg_2019"></a>
   * [[2019 - Q4|ASC-Q4-2019-Meeting]] Meeting - Oct. 17, 2019 (Virtual)

## References

* Mailing list(s):
   * PMIx Standard (pmix-forum) Mailing list: https://groups.google.com/forum/#!forum/pmix-forum
* Prior RFC process:
   * https://github.com/pmix/RFCs
* Implementations:
   * PMIx Reference Implementation (PRI):
      * Website: https://openpmix.github.io/
      * Reference implementation: https://github.com/openpmix/openpmix
      * Paper: https://doi.org/10.1016/j.parco.2018.08.002
      * Mailing List: https://groups.google.com/forum/#!forum/pmix
   * PMI-1 / PMI-2
      * Wiki: https://wiki.mpich.org/mpich/index.php/PMI_v2_API
         * https://wiki.mpich.org/mpich/index.php/PMI_v2_Wire_Protocol
      * Paper: http://www.mcs.anl.gov/~thakur/papers/pmi2.pdf
      * Flux spec: https://github.com/flux-framework/rfc/blob/master/spec_13.adoc
