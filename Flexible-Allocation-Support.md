<h1 id="rfc0005">RFC0005</h1>
<h2 id="title">Title</h2>
<p>APIs for Flexible Allocation Support</p>
<h2 id="abstract">Abstract</h2>
<p>This RFC adds an API and associated keys to support the request for allocation of additional resources, and the return of currently allocated resources to the scheduler.</p>
<h2 id="labels">Labels</h2>
<p>[EXTENSION][CLIENT-API][RM-INTERFACE]</p>
<h2 id="action">Action</h2>
<p>[ACCEPTED]</p>
<h2 id="copyright-notice">Copyright Notice</h2>
<p>Copyright 2017 Intel, Inc. All rights reserved.</p>
<p>This document is subject to all provisions relating to code contributions to the PMIx community as defined in the community's <a href="https://github.com/pmix/RFCs/tree/master/LICENSE">LICENSE</a> file. Code Components extracted from this document must include the License text as described in that file.</p>
<h2 id="description">Description</h2>
<p>Interest in dynamic resource management has increased as new programming models continue to emerge in the high-performance computing and data analytics areas. Of primary concern is the enablement of application-directed resource changes in partnership with the scheduler. Several broad categories are envisioned, including the ability to:</p>
<ul>
<li><p>request allocation of additional resources, including memory, bandwidth, and compute. This should be accomplished in a non-blocking manner so that the application can continue to progress while waiting for resources to become available. Note that the new allocation will be disjoint from (i.e., not affiliated with) the allocation of the requestor - thus the termination of one allocation will not impact the other.</p></li>
<li><p>extend the reservation on currently allocated resources, subject to scheduling availability and priorities. This includes extending the time limit on current resources, and/or requesting additional resources be allocated to the requesting job. Any additional allocated resources will be considered as part of the current allocation, and thus will be released at the same time.</p></li>
<li><p>release currently allocated resources that are no longer required. This is intended to support partial release of resources since all resources are normally released upon termination of the job. The identified use-cases include resource variations across discrete steps of a workflow, as well as applications that spawn sub-jobs and/or dynamically grow/shrink over time</p></li>
<li><p>&quot;lend&quot; resources back to the scheduler with an expectation of getting them back at some later time in the job. This can be a proactive operation (e.g., to save on computing costs when resources are temporarily not required), or in response to scheduler requests in lieue of preemption. A corresponding ability to &quot;reacquire&quot; resources previously released is included.</p></li>
</ul>
<p>There is one proposed new client-side API, with an accompanying definition of some new directives:</p>
<pre class="sourceCode c"><code class="sourceCode c"><span class="kw">typedef</span> <span class="dt">uint8_t</span> pmix_alloc_directive_t;

<span class="ot">#define PMIX_ALLOC_NEW          1  </span><span class="co">// new allocation is being requested. The resulting allocation will be</span>
                                   <span class="co">// disjoint (i.e., not connected in a job sense) from the requesting allocation</span>
<span class="ot">#define PMIX_ALLOC_EXTEND       2  </span><span class="co">// extend the existing allocation, either in time or as additional resources</span>
<span class="ot">#define PMIX_ALLOC_RELEASE      3  </span><span class="co">// release part of the existing allocation. Attributes in the accompanying</span>
                                   <span class="co">// pmix\_info\_t array may be used to specify permanent release of the</span>
                                   <span class="co">// identified resources, or &quot;lending&quot; of those resources for some period</span>
                                   <span class="co">// of time.</span>
<span class="ot">#define PMIX_ALLOC_REACQUIRE    4  </span><span class="co">// reacquire resources that were previously &quot;lent&quot; back to the scheduler</span>
<span class="ot">#define PMIX_ALLOC_CANCEL       5  </span><span class="co">// cancel an allocation request (as specified by PMIX_ALLOC_ID) that is still in the queue</span>

pmix_status_t PMIx_Allocation_request_nb(pmix_alloc_directive_t directive,
                                         pmix_info_t *info, size_t ninfo,
                                         pmix_info_cbfunc_t cbfunc, <span class="dt">void</span> *cbdata);</code></pre>
<p>The callback function provides a status to indicate whether or not the request was granted, and to provide some information as to the reason for any denial. If successful, details on the results of the request (e.g., the names of nodes allocated per the request, the identifiers of resources that were reclaimed by the scheduler, or how much additional time was granted for the current job) will be provided in the array of <em>pmix_info_t</em> values. If non-NULL, then the specified release_fn must be called when the callback function completes - this will be used to release any provided <em>pmix_info_t</em> array.</p>
<p>Implementers are welcome to add directives in their own environments (starting with the defined <em>PMIX_ALLOC_EXTERNAL</em> value), or to submit new values for inclusion in future releases of the standard. Currently identified attributes (and their associated data type) that can be used to describe resources and/or steer behavior include:</p>
<pre class="sourceCode c"><code class="sourceCode c"><span class="co">/* query attributes */</span>
<span class="ot">#define PMIX_QUERY_ALLOC_STATUS             &quot;pmix.query.alloc&quot;      </span><span class="co">// (char*) string identifier of the allocation whose status</span>
                                                                    <span class="co">//         is being requested</span>
<span class="co">/* status code for notification of allocation events */</span>
<span class="ot">#define PMIX_NOTIFY_ALLOC_COMPLETE          (PMIX_ERR_BASE - 15)</span>

<span class="co">/* attributes for allocation support */</span>
<span class="ot">#define PMIX_ALLOC_ID                       &quot;pmix.alloc.id&quot;         </span><span class="co">// (char*) provide a string identifier for this allocation request</span>
                                                                    <span class="co">//         which can later be used to query status of the request</span>
<span class="ot">#define PMIX_ALLOC_NUM_NODES                &quot;pmix.alloc.nnodes&quot;     </span><span class="co">// (uint64_t) number of nodes</span>
<span class="ot">#define PMIX_ALLOC_NODE_LIST                &quot;pmix.alloc.nlist&quot;      </span><span class="co">// (char*) regex of specific nodes</span>
<span class="ot">#define PMIX_ALLOC_NUM_CPUS                 &quot;pmix.alloc.ncpus&quot;      </span><span class="co">// (uint64_t) number of cpus</span>
<span class="ot">#define PMIX_ALLOC_NUM_CPU_LIST             &quot;pmix.alloc.ncpulist&quot;   </span><span class="co">// (char*) regex of #cpus for each node</span>
<span class="ot">#define PMIX_ALLOC_CPU_LIST                 &quot;pmix.alloc.cpulist&quot;    </span><span class="co">// (char*) regex of specific cpus indicating the cpus involved.</span>
<span class="ot">#define PMIX_ALLOC_MEM_SIZE                 &quot;pmix.alloc.msize&quot;      </span><span class="co">// (float) number of Mbytes</span>
<span class="ot">#define PMIX_ALLOC_NETWORK                  &quot;pmix.alloc.net&quot;        </span><span class="co">// (array) array of pmix_info_t describing network resources. If not</span>
                                                                    <span class="co">//         given as part of an info struct that identifies the</span>
                                                                    <span class="co">//         impacted nodes, then the description will be applied</span>
                                                                    <span class="co">//         across all nodes in the requestor&#39;s allocation</span>
<span class="ot">#define PMIX_ALLOC_NETWORK_ID               &quot;pmix.alloc.netid&quot;      </span><span class="co">// (char*) name of network</span>
<span class="ot">#define PMIX_ALLOC_BANDWIDTH                &quot;pmix.alloc.bw&quot;         </span><span class="co">// (float) Mbits/sec</span>
<span class="ot">#define PMIX_ALLOC_NETWORK_QOS              &quot;pmix.alloc.netqos&quot;     </span><span class="co">// (char*) quality of service level</span>
<span class="ot">#define PMIX_ALLOC_TIME                     &quot;pmix.alloc.time&quot;       </span><span class="co">// (uint32_t) time in seconds</span></code></pre>
<p>Requests can use arrays of attributes to fully describe the request - each info key might contain the following:</p>
<pre><code>PMIX_NETWORK -&gt; value: array
                -&gt; info[0].key = PMIX_NETWORK_ID
                   info[0].value = &quot;eth0&quot;
                -&gt; info[1].key = PMIX_BANDWIDTH
                   info[1].value = 1.386</code></pre>
<p>indicating a request for 1.386Mbits/sec of bandwidth on the eth0 network, or</p>
<pre><code>PMIX_CPUS -&gt; value: array
                -&gt; info[0].key = PMIX_NODE_LIST
                   info[0].value = &quot;node1,node2&quot;
                -&gt; info[1].key = PMIX_NUM_CPU_LIST
                   info[1].value = &quot;5,3&quot;</code></pre>
<p>to request 5 cpus on node1 and 3 cpus on node2, or simply</p>
<pre><code>PMIX_NUM_NODES -&gt; value = 12</code></pre>
<p>along with a directive of <em>PMIX_ALLOC_RELEASE</em> to indicate that 12 nodes are to be released to the scheduler. In this last case, the expectation is that any 12 nodes, excluding the one where the request is originating from, can be recovered by the scheduler as the requestor did not specify a node list.</p>
<p>Each allocation request can specify a user-created &quot;allocation ID&quot; string. This allows the initiator to issue follow-on requests (e.g., for status updates via the PMIx_Query function), or to issue a subsequent PMIx_Allocate_request_nb call to cancel the request. A request to cancel allocation requests that does not specify an allocation ID will result in cancellation of <em>all</em> outstanding requests associated with the requestor.</p>
<p>Note that the &quot;required&quot; flag in the pmix_info_t structures provided in allocation requests can be used to indicate that a request is to be rejected if the specified resources are not available. Likewise, marking the attribute as &quot;not required&quot; indicates that the specification is provisional - i.e., desired, but not required.</p>
<p>Notification requests are complete when the callback function is executed. However, this will only occur in the process that initiated the request. Two methods are provided for other processes to learn when an allocation operation is complete (whether successful or not):</p>
<ol style="list-style-type: decimal">
<li>status of the request can be &quot;polled&quot; using the PMIx_Query_nb function</li>
<li>the process can register for event notification upon completion of the allocation operation using the PMIX_ERR_ALLOC_COMPLETE status</li>
</ol>
<p>In both cases, the process can specify the application request ID in the qualifiers. The lack of a specific ID will result in a status report or event notification for all allocation requests associated with the process.</p>
<p>On the server side, there is also a new callback function that corresponds to the client-side API:</p>
<pre class="sourceCode c"><code class="sourceCode c"><span class="kw">typedef</span> pmix_status_t (*pmix_server_alloc_fn_t)(<span class="dt">const</span> pmix_proc_t *client,
                                                pmix_alloc_directive_t directive,
                                                <span class="dt">const</span> pmix_info_t data[], size_t ndata,
                                                pmix_info_cbfunc_t cbfunc, <span class="dt">void</span> *cbdata);</code></pre>
<p>The client's call to <em>PMIx_Allocation_request</em> is communicated to the local PMIx server, which (if the host RM supplies the callback function) passes the directive and info array to the host. In addition, the server identifies the requestor to the host so that proper authorizations can be evaluated. Note that the host RM is responsible for determining and applying any applicable authorization policies. The PMIx server is required to maintain the info array until the host RM executes the provided callback function.</p>
<h2 id="example">Example</h2>
<p>The following code exercises the new API plus queries and events for the allocation status:</p>
<pre class="sourceCode c"><code class="sourceCode c"><span class="ot">#include &lt;stdbool.h&gt;</span>
<span class="ot">#include &lt;stdio.h&gt;</span>
<span class="ot">#include &lt;stdlib.h&gt;</span>
<span class="ot">#include &lt;unistd.h&gt;</span>
<span class="ot">#include &lt;time.h&gt;</span>

<span class="ot">#include &lt;pmix.h&gt;</span>

<span class="co">/* define a structure for collecting returned</span>
<span class="co"> * info from an allocation request */</span>
<span class="kw">typedef</span> <span class="kw">struct</span> {
    <span class="dt">volatile</span> bool active;
    pmix_info_t *info;
    size_t ninfo;
} mydata_t;

<span class="dt">static</span> <span class="dt">volatile</span> bool waiting_for_allocation = true;

<span class="co">/* this is a callback function for the PMIx_Query and</span>
<span class="co"> * PMIx_Allocate APIs. The query will callback with a status indicating</span>
<span class="co"> * if the request could be fully satisfied, partially</span>
<span class="co"> * satisfied, or completely failed. The info parameter</span>
<span class="co"> * contains an array of the returned data, with the</span>
<span class="co"> * info-&gt;key field being the key that was provided in</span>
<span class="co"> * the query call. Thus, you can correlate the returned</span>
<span class="co"> * data in the info-&gt;value field to the requested key.</span>
<span class="co"> *</span>
<span class="co"> * Once we have dealt with the returned data, we must</span>
<span class="co"> * call the release_fn so that the PMIx library can</span>
<span class="co"> * cleanup */</span>
<span class="dt">static</span> <span class="dt">void</span> infocbfunc(pmix_status_t status,
                       pmix_info_t *info, size_t ninfo,
                       <span class="dt">void</span> *cbdata,
                       pmix_release_cbfunc_t release_fn,
                       <span class="dt">void</span> *release_cbdata)
{
    mydata_t *mq = (mydata_t*)cbdata;
    size_t n;

    fprintf(stderr, <span class="st">&quot;Allocation request returned %s&quot;</span>, PMIx_Error_string(status));

    <span class="co">/* save the returned info - the PMIx library &quot;owns&quot; it</span>
<span class="co">     * and will release it and perform other cleanup actions</span>
<span class="co">     * when release_fn is called */</span>
    <span class="kw">if</span> (<span class="dv">0</span> &lt; ninfo) {
        PMIX_INFO_CREATE(mq-&gt;info, ninfo);
        mq-&gt;ninfo = ninfo;
        <span class="kw">for</span> (n=<span class="dv">0</span>; n &lt; ninfo; n++) {
            fprintf(stderr, <span class="st">&quot;Transferring %s</span><span class="ch">\n</span><span class="st">&quot;</span>, info[n].key);
            PMIX_INFO_XFER(&amp;mq-&gt;info[n], &amp;info[n]);
        }
    }

    <span class="co">/* let the library release the data and cleanup from</span>
<span class="co">     * the operation */</span>
    <span class="kw">if</span> (NULL != release_fn) {
        release_fn(release_cbdata);
    }

    <span class="co">/* release the block */</span>
    mq-&gt;active = false;
}

<span class="co">/* this is an event notification function that we explicitly request</span>
<span class="co"> * be called when the PMIX_ERR_ALLOC_COMPLETE notification is issued.</span>
<span class="co"> * We could catch it in the general event notification function and test</span>
<span class="co"> * the status to see if it was &quot;alloc complete&quot;, but it often is simpler</span>
<span class="co"> * to declare a use-specific notification callback point. In this case,</span>
<span class="co"> * we are asking to know when the allocation request completes */</span>
<span class="dt">static</span> <span class="dt">void</span> release_fn(size_t evhdlr_registration_id,
                       pmix_status_t status,
                       <span class="dt">const</span> pmix_proc_t *source,
                       pmix_info_t info[], size_t ninfo,
                       pmix_info_t results[], size_t nresults,
                       pmix_event_notification_cbfunc_fn_t cbfunc,
                       <span class="dt">void</span> *cbdata)
{
    <span class="co">/* tell the event handler state machine that we are the last step */</span>
    <span class="kw">if</span> (NULL != cbfunc) {
        cbfunc(PMIX_EVENT_ACTION_COMPLETE, NULL, <span class="dv">0</span>, NULL, NULL, cbdata);
    }
    <span class="co">/* flag that the allocation is complete so we can exit */</span>
    waiting_for_allocation = false;
}

<span class="co">/* event handler registration is done asynchronously because it</span>
<span class="co"> * may involve the PMIx server registering with the host RM for</span>
<span class="co"> * external events. So we provide a callback function that returns</span>
<span class="co"> * the status of the request (success or an error), plus a numerical index</span>
<span class="co"> * to the registered event. The index is used later on to deregister</span>
<span class="co"> * an event handler - if we don&#39;t explicitly deregister it, then the</span>
<span class="co"> * PMIx server will do so when it see us exit */</span>
<span class="dt">static</span> <span class="dt">void</span> evhandler_reg_callbk(pmix_status_t status,
                                 size_t evhandler_ref,
                                 <span class="dt">void</span> *cbdata)
{
    <span class="dt">volatile</span> <span class="dt">int</span> *active = (<span class="dt">volatile</span> <span class="dt">int</span>*)cbdata;

    <span class="kw">if</span> (PMIX_SUCCESS != status) {
        fprintf(stderr, <span class="st">&quot;EVENT HANDLER REGISTRATION FAILED WITH STATUS %d, ref=%lu</span><span class="ch">\n</span><span class="st">&quot;</span>,
                status, (<span class="dt">unsigned</span> <span class="dt">long</span>)evhandler_ref);
    }
    *active = status;
}

<span class="dt">int</span> main(<span class="dt">int</span> argc, <span class="dt">char</span> **argv)
{
    pmix_proc_t myproc;
    <span class="dt">int</span> rc;
    pmix_value_t value;
    pmix_value_t *val = &amp;value;
    pmix_proc_t proc;
    <span class="dt">uint32_t</span> nprocs;
    pmix_info_t *info;
    <span class="dt">uint64_t</span> nnodes = <span class="dv">12</span>;
    mydata_t mydata;
    pmix_query_t *query;
    <span class="dt">char</span> *myallocation = <span class="st">&quot;MYALLOCATION&quot;</span>;
    <span class="dt">volatile</span> <span class="dt">int</span> active;
    pmix_status_t code = PMIX_ERR_ALLOC_COMPLETE;

    <span class="co">/* init us */</span>
    <span class="kw">if</span> (PMIX_SUCCESS != (rc = PMIx_Init(&amp;myproc, NULL, <span class="dv">0</span>))) {
        fprintf(stderr, <span class="st">&quot;Client ns %s rank %d: PMIx_Init failed: %d</span><span class="ch">\n</span><span class="st">&quot;</span>, myproc.nspace, myproc.rank, rc);
        exit(<span class="dv">0</span>);
    }
    fprintf(stderr, <span class="st">&quot;Client ns %s rank %d: Running</span><span class="ch">\n</span><span class="st">&quot;</span>, myproc.nspace, myproc.rank);

    <span class="co">/* get our universe size */</span>
    PMIX_PROC_CONSTRUCT(&amp;proc);
    (<span class="dt">void</span>)strncpy(proc.nspace, myproc.nspace, PMIX_MAX_NSLEN);
    proc.rank = PMIX_RANK_WILDCARD;
    <span class="kw">if</span> (PMIX_SUCCESS != (rc = PMIx_Get(&amp;proc, PMIX_UNIV_SIZE, NULL, <span class="dv">0</span>, &amp;val))) {
        fprintf(stderr, <span class="st">&quot;Client ns %s rank %d: PMIx_Get universe size failed: %d</span><span class="ch">\n</span><span class="st">&quot;</span>, myproc.nspace, myproc.rank, rc);
        <span class="kw">goto</span> done;
    }
    nprocs = val-&gt;data.uint32;
    PMIX_VALUE_RELEASE(val);
    fprintf(stderr, <span class="st">&quot;Client %s:%d universe size %d</span><span class="ch">\n</span><span class="st">&quot;</span>, myproc.nspace, myproc.rank, nprocs);

    <span class="co">/* initialize the return info struct */</span>
    mydata.info = NULL;
    mydata.ninfo = <span class="dv">0</span>;

    <span class="kw">if</span> (<span class="dv">0</span> == myproc.rank) {
        <span class="co">/* try to get an allocation */</span>
        mydata.active = true;
        PMIX_INFO_CREATE(info, <span class="dv">2</span>);
        PMIX_INFO_LOAD(&amp;info[<span class="dv">0</span>], PMIX_ALLOC_NUM_NODES, &amp;nnodes, PMIX_UINT64);
        PMIX_INFO_LOAD(&amp;info[<span class="dv">0</span>], PMIX_ALLOC_ID, myallocation, PMIX_STRING);
        <span class="kw">if</span> (PMIX_SUCCESS != (rc = PMIx_Allocation_request_nb(PMIX_ALLOC_NEW, info, <span class="dv">2</span>, infocbfunc, NULL))) {
            fprintf(stderr, <span class="st">&quot;Client ns %s rank %d: PMIx_Allocation_request_nb failed: %d</span><span class="ch">\n</span><span class="st">&quot;</span>, myproc.nspace, myproc.rank, rc);
            <span class="kw">goto</span> done;
        }
        <span class="kw">while</span> (mydata.active) {
            usleep(<span class="dv">10</span>);
        }
        PMIX_INFO_FREE(info, <span class="dv">2</span>);
        <span class="kw">if</span> (NULL != mydata.info) {
            PMIX_INFO_FREE(mydata.info, mydata.ninfo);
        }
    } <span class="kw">else</span> <span class="kw">if</span> (<span class="dv">1</span> == myproc.rank) {
        <span class="co">/* register a handler specifically for when the allocation</span>
<span class="co">         * operation completes */</span>
        PMIX_INFO_CREATE(info, <span class="dv">1</span>);
        PMIX_INFO_LOAD(&amp;info[<span class="dv">0</span>], PMIX_ALLOC_ID, myallocation, PMIX_STRING);
        active = -<span class="dv">1</span>;
        PMIx_Register_event_handler(&amp;code, <span class="dv">1</span>, info, <span class="dv">1</span>,
                                    release_fn, evhandler_reg_callbk, (<span class="dt">void</span>*)&amp;active);
        <span class="kw">while</span> (-<span class="dv">1</span> == active) {
            usleep(<span class="dv">10</span>);
        }
        <span class="kw">if</span> (<span class="dv">0</span> != active) {
            exit(active);
        }
        PMIX_INFO_FREE(info, <span class="dv">1</span>);
        <span class="co">/* now wait to hear that the request is complete */</span>
        <span class="kw">while</span> (waiting_for_allocation) {
            usleep(<span class="dv">10</span>);
        }
    } <span class="kw">else</span> {
        <span class="co">/* I am not the root rank, so let me wait a little while and then</span>
<span class="co">         * query the status of the allocation request */</span>
        usleep(<span class="dv">10</span>);
        PMIX_QUERY_CREATE(query, <span class="dv">1</span>);
        PMIX_ARGV_APPEND(query[<span class="dv">0</span>].keys, PMIX_QUERY_ALLOC_STATUS);
        PMIX_INFO_CREATE(query[<span class="dv">0</span>].qualifiers, <span class="dv">1</span>);
        PMIX_INFO_LOAD(&amp;query[<span class="dv">0</span>].qualifiers[<span class="dv">0</span>], PMIX_ALLOC_ID, myallocation, PMIX_STRING);
        mydata.active = true;
        <span class="kw">if</span> (PMIX_SUCCESS != (rc = PMIx_Query_info_nb(query, <span class="dv">1</span>, infocbfunc, (<span class="dt">void</span>*)&amp;mydata))) {
            fprintf(stderr, <span class="st">&quot;PMIx_Query_info failed: %d</span><span class="ch">\n</span><span class="st">&quot;</span>, rc);
            <span class="kw">goto</span> done;
        }
        <span class="kw">while</span> (mydata.active) {
            usleep(<span class="dv">10</span>);
        }
        PMIX_QUERY_FREE(query, <span class="dv">1</span>);
    }

  done:
    <span class="co">/* finalize us */</span>
    fprintf(stderr, <span class="st">&quot;Client ns %s rank %d: Finalizing</span><span class="ch">\n</span><span class="st">&quot;</span>, myproc.nspace, myproc.rank);
    <span class="kw">if</span> (PMIX_SUCCESS != (rc = PMIx_Finalize(NULL, <span class="dv">0</span>))) {
        fprintf(stderr, <span class="st">&quot;Client ns %s rank %d:PMIx_Finalize failed: %d</span><span class="ch">\n</span><span class="st">&quot;</span>, myproc.nspace, myproc.rank, rc);
    } <span class="kw">else</span> {
        fprintf(stderr, <span class="st">&quot;Client ns %s rank %d:PMIx_Finalize successfully completed</span><span class="ch">\n</span><span class="st">&quot;</span>, myproc.nspace, myproc.rank);
    }
    fflush(stderr);
    <span class="kw">return</span>(<span class="dv">0</span>);
}</code></pre>
<h2 id="protoype-implementation">Protoype Implementation</h2>
<p>The PMIx library implementation is covered in the <a href="https://github.com/pmix/master/pull/314">Implement the PMIx_Allocate_request_nb support</a> pull request. The prototype has been tested in the PMIx Reference Server as part of <a href="https://github.com/rhc54/psrvr/pull/4">this PR</a>.</p>
<h2 id="authors">Author(s)</h2>
<p>Ralph H. Castain<br />Intel, Inc.<br />Github: rhc54</p>
