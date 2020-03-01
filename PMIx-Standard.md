<img src="https://pmix.org/wp-content/uploads/2017/11/Roles-e1511378294972.png" alt="" width="744" height="430" class="aligncenter size-full wp-image-38" />

<h2>Current PMIx Standard</h2>
The following versions of the PMIx Standard document are available:
<ul>
    <li>Version 2.0 (Sept. 2018)
        <ul>
            <li><a href="https://pmix.org/wp-content/uploads/2018/09/pmix-standard.pdf">Local website</a>
            <li><a href="https://github.com/pmix/pmix-standard/releases/tag/v2.0">Repository release</a></li>
        </ul>
    </li>
    <li>Version 2.1 (Dec 2018)
        <ul>
            <li><a href="https://pmix.org/wp-content/uploads/2018/12/pmix-standard-2.1.pdf">Local website</a></li>
            <li><a href="https://github.com/pmix/pmix-standard/releases/tag/v2.1">Repository release</a></li>
        </ul>
    </li>
    <li>Version 2.2 (Feb. 2019)
        <ul>
            <li><a href="https://pmix.org/wp-content/uploads/2019/02/pmix-standard-2.2.pdf">Local website</a></li>
            <li><a href="https://github.com/pmix/pmix-standard/releases/tag/v2.2">Repository release</a></li>
        </ul>
    </li>
    <li>Version 3.0 (Dec 2018)
        <ul>
            <li><a href="https://pmix.org/wp-content/uploads/2018/12/pmix-standard-3.0.pdf">Local website</a></li>
            <li><a href="https://github.com/pmix/pmix-standard/releases/tag/v3.0">Repository release</a></li>
        </ul>
    </li>
    <li>Version 3.1 (Feb 2019)
        <ul>
            <li><a href="https://pmix.org/wp-content/uploads/2019/02/pmix-standard-3.1.pdf">Local website</a></li>
            <li><a href="https://github.com/pmix/pmix-standard/releases/tag/v3.1">Repository release</a></li>
        </ul>
    </li>
    <li>Version 4.0 (Draft - Release Date TBD)
        <ul>
            <li>A current draft of the v4.0 Standard is provided <a href="https://pmix.org/wp-content/uploads/2019/09/pmix-standard-4.0.pdf">here</a>. Formal release date remains TBD but is expected to be no later than 1Q2020.</li>
        </ul>
    </li>
</ul>

Prior <em>ad hoc</em> versions of the standard were embodied in the header files of the corresponding releases of the PMIx Reference Implementation. These definitions have been superseded by the formal documents. Each version of the Standard includes information on all prior versions (e.g., the Version 2.0 document contains the definitions from Version 1) and clearly marks all additions/changes incorporated since the last release. Note that the PMIx Community chose not to release a Version 1 document due to the delay in getting the formal Standard document completed. 

<h2>PMIx Standards Process</h2>
The PMIx developer community is currently in an early stage - thus, the process for <em>extending</em> the standard is relatively lightweight compared to more mature communities. In contrast, the process for <em>modifying</em> an existing definition in the standard is intentionally made to be very, very hard. This serves both to discourage any breaks in backward compatibility, and to push proposers to scrutinize and scrub their proposed extensions to ensure they have provided adequate flexibility for future uses.

Given the dynamic, fast-moving nature of the community at this time, the current process for <em>extending</em> the standard consists of the following stages:
<ul>
	<li>Create an RFC describing the feature plus any API or attribute additions</li>
	<li>Create a prototype against the PMIx reference library's <em>master</em> branch for review (do not commit)</li>
	<li>Present the RFC/prototype at a weekly developer's teleconference. This is done to give the community an opportunity to consider whether or not the proposed extension is acceptable in principal, and avoids unnecessary expenditure of effort on proposals that are "dead on arrival"
            <ul>
	       <li>If no objection is raised to the concept, then a comment is added to the RFC noting that it has "Concept Approval" and the corresponding GitHub label is set</li>
	       <li>After two presentations without objection, a comment is added to the RFC marking it as "Provisionally Accepted", the corresponding GitHub label is set, and the proposal is free to move to the next stage</li>
	       <li>If there is an objection or modification request, the proposer will change the RFC/prototype and present again the next week. This resets the clock, therefore requiring an additional two meetings before moving ahead</li>
            </ul></li>
	<li>Once the RFC/prototype has been Provisionally Accepted, the proposer is free to merge the prototype into the PMIx reference library's <em>master</em> branch. The RFC itself is held "open" in the Provisionally Accepted state</li>
	<li>As the community works with the new code, proposed modifications to the RFC may be identified. When this occurs, a new commit is made to the RFC with a link to the PR with the proposed prototype modifications. Discussion resumes to determine when the prototype modifications should be merged into the PMIx reference library's master branch</li>
	<li>At release time, all Provisionally Accepted RFCs will be "finalized". At this time, the proposer will close the PR and make sure the necessary changes have been made to the PMIx standard document.</li>
</ul>
Note that the above process relies heavily on the level of collaboration in the current PMIx community. No formal voting process is involved, nor are there "membership" requirements that must be met before someone has a voice in the process. This is likely to change as the community grows and matures. However, the expectation is that the standard will also have matured by that time, and so a slower, more formal process may be more appropriate.

The process for modifying an existing definition in the standard utilizes the same first three steps of the extension process. However, the initial presentation of the RFC/prototype must include:
<ul>
	<li>a detailed justification for the change; and</li>
	<li>an assessment of the impact of the change on the installed community</li>
</ul>
The amount of information provided should reflect the magnitude of the proposed change. For example, a minor modification in behavior associated with an existing attribute would require less explanation than a change to an existing API. In many cases, proposals to modify definitions are changed to attribute extensions (i.e., the adding of new attribute definitions). This reflects the PMIx standard's philosophy of adding sufficient flexibility (via an array of pmix_info_t directives) to each API to accommodate future additional or modified behaviors without perturbing the API itself.

Should the justification prove sufficiently convincing, a Notice of Impending Change (containing a summary of the proposed change and the justification) is sent out to the community's mailing list alerting them to the proposed modification, and inviting comments. This provides an opportunity for users and implementors to voice their concerns and suggest modifications or alternative solutions. Three notices must be sent prior to a final review of the proposal.

Assuming no objections are raised, a final review of the proposal - and its justification - is conducted during a developer's weekly telecon. The proposal can be accepted, rejected, or pushed back for modification at that time. If accepted, the change is made to the standard's document - this will include both a description of the change, and the justification for it.

<h3>What is Standardized, and What is <em>Not</em> Standardized</h3>
No standards body can <em>require</em> an implementor to support something in their standard, and PMIx is no different in that regard. While an implementor of the PMIx library itself must at least include the standard PMIx headers and instantiate each function, they are free to return "not supported" for any function they choose not to implement.

This also applies to the host environments. Resource managers and other system management stack components retain the right to decide on support of a particular function. The PMIx community continues to look at ways to assist SMS implementors in their decisions by highlighting functions that are critical to basic application execution (e.g., PMIx_Get), while leaving flexibility for tailoring a vendor's software for their target market segment.

One area where this can become more complicated is regarding the attributes that provide information to the client process and/or control the behavior of a PMIx standard API. For example, the PMIX_TIMEOUT attribute can be used to specify the time (in seconds) before the requested operation should time out. The intent of this attribute is to allow the client to avoid "hanging" in a request that takes longer than the client wishes to wait, or may never return (e.g., a PMIx_Fence that a blocked participant never enters).

If an application (for example) truly relies on the PMIX_TIMEOUT attribute in a call to PMIx_Fence, it should set the <strong>required</strong> flag in the pmix_info_t for that attribute. This informs the library and its SMS host that it must return an immediate error if this attribute is not supported. By not setting the flag, the library and SMS host are allowed to treat the attribute as <strong>optional</strong>, ignoring it if support is not available.

It is therefore critical that users and application implementors:
<ul>
	<li>consider whether or not a given attribute is required, marking it accordingly; and</li>
	<li>check the return status on <em>all</em> PMIx function calls to ensure support was present and that the request was accepted. Note that for non-blocking APIs, a return of PMIX_SUCCESS only indicates that the request had no obvious errors and is being processed - the eventual callback will return the status of the requested operation itself.</li>
</ul>

While a PMIx library implementor, or an SMS component server, may choose to support a particular PMIx API, they are not <em>required</em> to support every attribute that might apply to it. This would pose a significant barrier to entry for an implementor as there can be a broad range of applicable attributes to a given API, at least some of which may rarely be used. The PMIx community is attempting to help differentiate the attributes by indicating those that are generally used (and therefore, of higher importance to support) vs those that a "complete implementation" would support.

Note that an environment that does not include support for a particular attribute/API pair is not "incomplete" or of lower quality than one that does include that support. Vendors must decide where to invest their time based on the needs of their target markets, and it is perfectly reasonable for them to perform cost/benefit decisions when considering what functions and attributes to support.

The flip side of that statement is also true: Users who find that their current vendor does not support a function or attribute they require may raise that concern to their vendor and request that the implementation be expanded. Alternatively, users may wish to utilize the PMIx Reference Server as a "shim" between their application and the host environment as it might provide the desired support until the vendor can respond. Finally, in the extreme, one can exploit the portability of PMIx-based application to change vendors.

<h2>PMIx Roadmap</h2>
The PMIx Standard is evolving fairly rapidly in response to milestones associated with delivery of next-generation supercomputers. Accordingly, the timeline is focused towards completing a broad array of features by the end of 2019. The standard is currently defined in 3-4 header files in each release, as shown below.

<h4>PMIx v1</h4>
The initial version of the standard, released in late 2015, covers the basic functions required to launch and wireup a parallel application. This includes the following APIs:
<ul>
	<li>Client APIs
           <ul>
	      <li>PMIx_Init, PMIx_Initialized, PMIx_Abort, PMIx_Finalize</li>
	      <li>PMIx_Put, PMIx_Commit, PMIx_Fence, PMIx_Get</li>
	      <li>PMIx_Publish, PMIx_Lookup, PMIx_Unpublish</li>
	      <li>PMIx_Spawn, PMIx_Connect, PMIx_Disconnect</li>
	      <li>PMIx_Resolve_nodes, PMIx_Resolve_peers</li>
           </ul></li>
        <li>Server APIs
           <ul>
	     <li>PMIx_server_init, PMIx_server_finalize</li>
             <li>PMIx_generate_regex, PMIx_generate_ppn</li>
             <li>PMIx_server_register_nspace, PMIx_server_deregister_nspace</li>
             <li>PMIx_server_register_client, PMIx_server_deregister_client</li>
             <li>PMIx_server_setup_fork, PMIx_server_dmodex_request</li>
          </ul></li>
        <li>Common APIs
          <ul>
             <li>PMIx_Get_version, PMIx_Store_internal, PMIx_Error_string</li>
	     <li>PMIx_Register_errhandler, PMIx_Deregister_errhandler, PMIx_Notify_error</li>
          </ul></li>
</ul>
Note that the last set of APIs (focused on error handlers) was subsequently replaced in v2 with a more generalized ability to handle events. In addition, there was a modification made to PMIx_Init and PMIx_Finalize in v2 to extend their flexibility and bring them into alignment with the PMIx standard practice of including attribute arrays to support future modifications of behavior.

<h4>PMIx v2</h4>
The second version of the standard, released in mid 2017, extended the v1 release by adding support for workflow orchestration and tools. 
<ul>
	<li>Client APIs
          <ul>
            <li>PMIx_Query_info_nb, PMIx_Log_nb</li>
            <li>PMIx_Allocation_request_nb, PMIx_Job_control_nb, PMIx_Process_monitor_nb</li>
          </ul></li>
        <li>Server APIs
          <ul>
            <li>PMIx_server_setup_application, PMIx_server_setup_local_support</li>
          </ul></li>
        <li>Tool APIs
          <ul>
            <li>PMIx_tool_init, PMIx_tool_finalize</li>
          </ul></li>
        <li>Common APIs
          <ul>
            <li>PMIx_Register_event_handler, PMIx_Deregister_event_handler, PMIx_Notify_event</li>
            <li>PMIx_Proc_state_string, PMIx_Scope_string, PMIx_Persistence_string</li>
            <li>PMIx_Data_range_string, PMIx_Info_directives_string, PMIx_Data_type_string</li>
            <li>PMIx_Alloc_directive_string</li>
            <li>PMIx_Data_pack, PMIx_Data_unpack, PMIx_Data_copy, PMIx_Data_print, PMIx_Data_copy_payload</li>
          </ul></li>
</ul>
Descriptions of these APIs are provided in the v2 RFCs shown below.

<h4>PMIx v3</h4>
The third version of the standard, released in July 2018, focused on completion of "instant on" support, further support for tools and debuggers, and extension to support fabric and storage manager integration.
<ul>
        <li>Client APIs
          <ul>
            <li>PMIx_Log</li>
            <li>PMIx_Get_credential, PMIx_Validate_credential</li>
	    <li>PMIx_IOF_pull, PMIx_IOF_deregister, PMIx_IOF_push</li>
            <li>PMIx_Allocation_request, PMIx_Job_control, PMIx_Process_monitor</li>
          </ul></li>
        <li>Server APIs
          <ul>
            <li>PMIx_server_IOF_deliver</li>
            <li>PMIx_server_collect_inventory, PMIx_server_deliver_inventory</li>
          </ul></li>
        <li>Tool APIs
          <ul>
            <li>PMIx_tool_connect_to_server</li>
          </ul></li>
        <li>Common APIs
          <ul>
            <li>PMIx_IOF_channel_string</li>
          </ul></li>
</ul>

<h4>PMIx v4</h4>
The fourth version of the standard is currently under development. The full set of new APIs has not yet been defined, but the standard is expected to be extended to provide schedulers with access to point-to-point communication cost information along with providing general access to network topology graphs, completion of debugger tool support, the initial support for storage requests, and support for the new PMIx Groups concept (in collaboration with the MPI Sessions Working Group). In addition, Python bindings for the PMIx APIs will be introduced in this release.

Development of the Standard can be followed in the v4 RFCs, as listed below.

<h2>Roles and Responsibilities</h2>
Provides guidance on the expectations PMIx places on various cluster subsystems, including required as well as desired levels of support.
<ul>
	<li><a href="https://pmix.org/home/pmix-standard/fabric-manager-roles-and-expectations/">Fabric Manager</a></li>
	<li><a href="https://pmix.org/home/pmix-standard/input-output-forwarding-for-tools/">Input/Output Forwarding for Tools</a></li>
	<li><a href="https://pmix.org/pmix-standard/tiered-storage-support/">Tiered Storage Support</a></li>
	<li><a href="https://pmix.org/pmix-standard/logging-with-pmix/">Logging with PMIx</a></li>
        <li><a href="https://pmix.org/pmix-standard/pmix-groups/">PMIx Groups</a></li>
</ul>

<h2>PMIx RFCs</h2>
<ul>
	<li>v2 RFCs
        <ul>
	   <li><a href="https://pmix.org/home/pmix-standard/basic-tool-interaction-mechanism/">Basic Tool Interaction Mechanism</a></li>
	   <li><a href="https://pmix.org/home/pmix-standard/event-notification/">Event Notification</a></li>
	   <li><a href="https://pmix.org/modification-of-pmix_connect-disconnect/">Modification of PMIx_Connect/Disconnect</a></li>
	   <li><a href="https://pmix.org/home/pmix-standard/flexible-allocation-support/">Flexible Allocation Support</a></li>
	   <li><a href="https://pmix.org/home/pmix-standard/modify-behavior-of-pmix_get/">Modify Behavior of PMIx_Get</a></li>
	   <li><a href="https://pmix.org/home/pmix-standard/extended-tool-interaction-support/">Extended Tool Interaction Support</a></li>
	   <li><a href="https://pmix.org/home/pmix-standard/refactor-security-support/">Refactor Security Support</a></li>
	   <li><a href="https://pmix.org/home/pmix-standard/support-for-network-interactions/">Support for Network Interactions</a></li>
	   <li><a href="https://pmix.org/home/pmix-standard/query-time-remaining-in-allocation/">Query Time Remaining in Allocation</a></li>
	   <li><a href="https://pmix.org/home/pmix-standard/job-control-and-monitoring/">Job Control and Monitoring</a></li>
	   <li><a href="https://pmix.org/home/pmix-standard/extend-event-notification/">Extend Event Notification</a></li>
	   <li><a href="https://pmix.org/home/pmix-standard/expose-pmix-buffer-manipulation-functions/">Expose PMIx Buffer Manipulation Functions</a></li>
	<li><a href="https://pmix.org/pmix-standard/acquisition-of-subsystem-launch-information/">Acquisition of Subsystem Launch Information</a></li>
        </ul></li>
        <li>v3 RFCs
        <ul>
  	   <li><a href="https://pmix.org/home/pmix-standard/security-credential-transactions/">Security Credential Transactions</a></li>
	   <li><a href="https://pmix.org/home/pmix-standard/register-cleanup-of-files-and-directories/">Register Cleanup of Files and Directories</a></li>
	   <li><a href="https://pmix.org/pmix-standard/io-forwarding-for-tools-and-debuggers/">IO Forwarding for Tools and Debuggers (provisionally accepted)</a></li>
	<li><a href="https://pmix.org/pmix-standard/envar-directives-for-applications-and-launchers/">Environmental Parameter Directives for Applications and Launchers</a></li>
	<li><a href="https://pmix.org/pmix-standard/coordination-across-programming-models-openmp-mpi/">Coordination Across Programming Models (OpenMP/MPI)</a></li>
	<li><a href="https://pmix.org/pmix-standard/modify-the-pmix-buffer-manipulation-apis/">Modify the PMIx buffer manipulation APIs</a></li>
        <li><a href="https://pmix.org/pmix-standard/extended-debugger-support/">Extended Debugger Support (in progress)</a></li>

        <li><a href="https://pmix.org/pmix-standard/datastore-abstraction-framework/">DataStore Abstraction Framework (in progress)</a></li>
        <li><a href="https://pmix.org/pmix-standard/extension-of-pmix-logging-support/">Extension of PMIx Logging Support</a></li>
        </ul></li>

        <li>v4 RFCs
        <ul>
           <li><a href="https://pmix.org/pmix-standard/pmix-support-for-storage-systems/">PMIx Support for Storage Systems (in progress)</a></li>
           <li><a href="https://pmix.org/pmix-standard/support-for-launching-applications-under-debugger-tools/">Support for Launching Applications under Debugger Tools (in progress)</a></li>
           <li><a href="https://pmix.org/pmix-standard/pmix-groups-2/">PMIx Groups (in progress)</a></li>
        </ul></li>
</ul>

<h2>PMIx Presentations</h2>
<ul>
	<li>Debuggers, Tools, and Next-Gen Fabric  <a href="https://pmix.org/wp-content/uploads/2018/11/PMIxF2F.pdf">PDF</a>   <a href="https://www.slideshare.net/rcastain/pmix-debuggers-and-fabric-support">PPX</a></li>
	<li>SC18 BoF   <a href="https://pmix.org/wp-content/uploads/2018/11/PMIx-BoF-2018.pdf">PDF</a>  <a href="https://www.slideshare.net/rcastain/sc18-bof-presentation">PPX</a></li>
</ul>
