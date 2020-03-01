<h1 id="rfc0015">RFC0015</h1>
<h2 id="title">Title</h2>
<p>Job Control and Monitoring APIs</p>
<h2 id="abstract">Abstract</h2>
<p>Provide APIs by which applications and tools can issue job control directives (e.g., pause and signal) to the local PMIx server and host system management stack, and request monitoring for application processes</p>
<h2 id="labels">Labels</h2>
<p>[EXTENSION] [CLIENT-API] [SERVER-API] [RM-INTERFACE]</p>
<h2 id="action">Action</h2>
<p>[ACCEPTED]</p>
<h2 id="copyright-notice">Copyright Notice</h2>
<p>Copyright 2017 Intel, Inc. All rights reserved</p>
<p>This document is subject to all provisions relating to code contributions to the PMIx community as defined in the community's <a href="https://github.com/pmix/RFCs/tree/master/LICENSE">LICENSE</a> file. Code Components extracted from this document must include the License text as described in that file.</p>
<h2 id="description">Description</h2>
<p>As HPC systems grow in size and capability, applications have increasingly needed a mechanism by which they can actively participate in &quot;steering&quot; the overall execution. This RFC deals with one aspect of this requirement by providing the application with the ability to communicate job control and monitoring directives to the host system management stack (SMS). While a few specific directives have been identified, it is expected that this capability will grow &quot;organically&quot; in response to evolving requirements. Thus, care has been taken to make the APIs in this RFC as generic as possible to avoid modifying them going forward.</p>
<h4 id="job-control">Job Control</h4>
<p>As applications take more control over their operation, they will increasingly need an ability to respond to reported changes in application execution and/or their environment. One dimension of the response involves requesting control operations from the host SMS - e.g., to restart a specified set of processes.</p>
<p>There is one proposed new client-side API for this purpose:</p>
<pre class="sourceCode c"><code class="sourceCode c">pmix_status_t PMIx_Job_control_nb(<span class="dt">const</span> pmix_proc_t targets[], size_t ntargets,
                                  <span class="dt">const</span> pmix_info_t directives[], size_t ndirs,
                                  pmix_info_cbfunc_t cbfunc, <span class="dt">void</span> *cbdata);</code></pre>
<p>The <em>targets</em> array identifies the processes to which the requested job control action is to be applied. A NULL value can be used to indicate all processes in the caller's nspace. The use of <em>PMIX_RANK_WILDARD</em> in a target <em>pmix_proc_t</em> can also be used to indicate that all processes in the given nspace are to be included.</p>
<p>The callback function provides a status to indicate whether or not the request was granted, and to provide some information as to the reason for any denial in the <em>pmix_info_cbfunc_t</em> array of <em>pmix_info_t</em> structures.</p>
<p>Currently identified attributes (and their associated data type) that can be used to steer behavior via the directives array include:</p>
<pre class="sourceCode c"><code class="sourceCode c"><span class="co">/* job control attributes */</span>
<span class="ot">#define PMIX_JOB_CTRL_ID                    &quot;pmix.jctrl.id&quot;         </span><span class="co">// (char*) provide a string identifier for this request</span>
<span class="ot">#define PMIX_JOB_CTRL_PAUSE                 &quot;pmix.jctrl.pause&quot;      </span><span class="co">// (bool) pause the specified processes</span>
<span class="ot">#define PMIX_JOB_CTRL_RESUME                &quot;pmix.jctrl.resume&quot;     </span><span class="co">// (bool) &quot;un-pause&quot; the specified processes</span>
<span class="ot">#define PMIX_JOB_CTRL_CANCEL                &quot;pmix.jctrl.cancel&quot;     </span><span class="co">// (char*) cancel the specified request</span>
                                                                    <span class="co">//         (NULL =&gt; cancel all requests from this requestor)</span>
<span class="ot">#define PMIX_JOB_CTRL_KILL                  &quot;pmix.jctrl.kill&quot;       </span><span class="co">// (bool) forcibly terminate the specified processes and cleanup</span>
<span class="ot">#define PMIX_JOB_CTRL_RESTART               &quot;pmix.jctrl.restart&quot;    </span><span class="co">// (char*) restart the specified processes using the given checkpoint ID</span>
<span class="ot">#define PMIX_JOB_CTRL_CHECKPOINT            &quot;pmix.jctrl.ckpt&quot;       </span><span class="co">// (char*) checkpoint the specified processes and assign the given ID to it</span>
<span class="ot">#define PMIX_JOB_CTRL_CHECKPOINT_EVENT      &quot;pmix.jctrl.ckptev&quot;     </span><span class="co">// (pmix_status_t) use given event code to trigger process checkpoint</span>
<span class="ot">#define PMIX_JOB_CTRL_CHECKPOINT_SIGNAL     &quot;pmix.jctrl.ckptsig&quot;    </span><span class="co">// (int) use the given signal to trigger process checkpoint</span>
<span class="ot">#define PMIX_JOB_CTRL_CHECKPOINT_TIMEOUT    &quot;pmix.jctrl.ckptsig&quot;    </span><span class="co">// (int) time in seconds to wait for checkpoint to complete</span>
<span class="ot">#define PMIX_JOB_CTRL_SIGNAL                &quot;pmix.jctrl.sig&quot;        </span><span class="co">// (int) send given signal to specified processes</span>
<span class="ot">#define PMIX_JOB_CTRL_PROVISION             &quot;pmix.jctrl.pvn&quot;        </span><span class="co">// (char*) regex identifying nodes that are to be provisioned</span>
<span class="ot">#define PMIX_JOB_CTRL_PROVISION_IMAGE       &quot;pmix.jctrl.pvnimg&quot;     </span><span class="co">// (char*) name of the image that is to be provisioned</span>
<span class="ot">#define PMIX_JOB_CTRL_PREEMPTIBLE           &quot;pmix.jctrl.preempt&quot;    </span><span class="co">// (bool) declare that job can be pre-empted</span></code></pre>
<p>Requests use arrays of attributes to fully describe the request - e.g., the directives array might contain the following:</p>
<pre><code>pmix_info_t directives[2];
PMIX_INFO_LOAD(&amp;directives[0], PMIX_JOB_CTRL_CHECKPOINT, &quot;mycheckpoint.1&quot;, PMIX_STRING)
PMIX_INFO_LOAD(&amp;directives[1], PMIX_JOB_CTRL_CHECKPOINT_SIGNAL, SIGUSR2, PMIX_INT);</code></pre>
<p>which directs the host RM to checkpoint the specified processes, naming the checkpoint &quot;mycheckpoint.1&quot;, and to send the SIGUSR2 signal to each process to trigger the checkpoint operation.</p>
<p>Each job control request can specify a user-created &quot;request ID&quot; string. This allows the initiator to issue follow-on requests (e.g., for status updates via the PMIx_Query function), or to issue a subsequent PMIx_Job_control call to cancel the request. A request to cancel job control requests that does not specify an ID will result in cancellation of <em>all</em> outstanding requests associated with the requestor.</p>
<p>The server-side callback function is defined as follows:</p>
<pre class="sourceCode c"><code class="sourceCode c"><span class="kw">typedef</span> pmix_status_t (*pmix_server_job_control_fn_t)(<span class="dt">const</span> pmix_proc_t *requestor,
                                                      <span class="dt">const</span> pmix_proc_t targets[], size_t ntargets,
                                                      <span class="dt">const</span> pmix_info_t directives[], size_t ndirs,
                                                      pmix_info_cbfunc_t cbfunc, <span class="dt">void</span> *cbdata);</code></pre>
<p>The local PMIx server essentially passes all information provided by the client, plus the identifier of the requestor, to the host environment for processing. Return of an error status indicates that the host environment is unable to perform the requested operation, with the value of the status indicating the reason for the rejection. In this case, the callback function will not be executed, and the local PMIx server must return the error to the requestor to avoid hanging.</p>
<p>If the host environment accepts the request, then the provided callback function will be executed upon completion. Note that this does <em>not</em> mean that success is guaranteed - it only means that the host environment has at least accepted the request for processing (i.e., there are no immediately obvious errors). The lack of required authorities or other factors may still cause a request to ultimately fail.</p>
<p>In addition to the job control APIs and attributes, several supporting definitions are provided, including the following status codes:</p>
<pre class="sourceCode c"><code class="sourceCode c"><span class="co">/* status code for notification of checkpoint events */</span>
<span class="ot">#define PMIX_JCTRL_CHECKPOINT                 (PMIX_ERR_V2X_BASE - 6)    </span><span class="co">// monitored by client to trigger checkpoint operation</span>
<span class="ot">#define PMIX_JCTRL_CHECKPOINT_COMPLETE        (PMIX_ERR_V2X_BASE - 7)    </span><span class="co">// sent by client and monitored by server to notify that requested</span>
                                                                         <span class="co">//     checkpoint operation has completed</span>
<span class="ot">#define PMIX_JCTRL_PREEMPT_ALERT              (PMIX_ERR_V2X_BASE - 8)    </span><span class="co">// monitored by client to detect RM intends to preempt</span></code></pre>
<p>An application can register for event notifications to receive alerts of intended preemptions, or to see that a checkpoint is being requested. Similarly, the host SMS can register for an event notifying it that the application process has completed its checkpoint operation, and thus is ready to either be terminated or preempted.</p>
<p>Tools, of course, have no way of knowing what method and/or signal an application is using for checkpoint support. Accordingly, this RFC includes an attribute by which an application can register its checkpoint support methods with the local server:</p>
<pre class="sourceCode c"><code class="sourceCode c"><span class="ot">#define PMIX_JOB_CTRL_CHECKPOINT_METHOD     &quot;pmix.jctrl.ckmethod&quot;   </span><span class="co">// (pmix_data_array_t) array of pmix_info_t declaring each</span>
                                                                    <span class="co">//      method and value supported by this application</span></code></pre>
<p>Tools can then simply issue a job control request to PMIX_JOB_CTRL_CHECKPOINT and the server will use the first registered method that it supports. If an application has not registered a checkpoint method, then the server will return an error to the tool as it cannot know if and how the application supports that operation.</p>
<p>Users may also wish to know when job control operations have been requested and/or performed. Accordingly, new log attributes have been added to support user notifications. These include:</p>
<pre class="sourceCode c"><code class="sourceCode c"><span class="co">/* log attributes */</span>
<span class="ot">#define PMIX_LOG_EMAIL                      &quot;pmix.log.email&quot;        </span><span class="co">// (pmix_data_array_t) log via email based on pmix_info_t</span>
                                                                    <span class="co">//       containing directives</span>
<span class="ot">#define PMIX_LOG_EMAIL_ADDR                 &quot;pmix.log.emaddr&quot;       </span><span class="co">// (char*) comma-delimited list of email addresses that are to recv msg</span>
<span class="ot">#define PMIX_LOG_EMAIL_SUBJECT              &quot;pmix.log.emsub&quot;        </span><span class="co">// (char*) subject line for email</span>
<span class="ot">#define PMIX_LOG_EMAIL_MSG                  &quot;pmix.log.emmsg&quot;        </span><span class="co">// (char*) msg to be included in email</span></code></pre>
<h4 id="monitoring">Monitoring</h4>
<p>Parallel applications sometimes deadlock or block indefinitely without making progress. This problem can arise from race conditions in the application code as well as bugs in system software or hardware. Such jobs waste compute resources, especially on large-scale systems.</p>
<p>There is one proposed new client-side API that defines an interface to enable the system to automatically detect and act on such jobs. It is inspired by the development of and experiences with <a href="https://github.com/grondo/io-watchdog">io-watchdog</a> and on prior work that used changes in a &quot;canary&quot; file as a marker of progress. The proposed client-side API is:</p>
<pre class="sourceCode c"><code class="sourceCode c">pmix_status_t PMIx_Process_monitor_nb(<span class="dt">const</span> pmix_info_t *monitor, pmix_status_t error,
                                      <span class="dt">const</span> pmix_info_t directives[], size_t ndirs,
                                      pmix_info_cbfunc_t cbfunc, <span class="dt">void</span> *cbdata);</code></pre>
<p>The <em>monitor</em> parameter declares the type of monitoring being requested (e.g., heartbeat). The <em>error</em> parameter indicates the status code to be used when generating an event notification alerting that the monitor has been triggered. The range of the notification defaults to PMIX_RANGE_NAMESPACE - this can be changed by providing a PMIX_RANGE directive. The <em>directives</em> array characterizes the monitoring request (e.g., monitor file size) and frequency of checking to be done. Finally, the <em>cbfunc</em> provides a status to indicate whether or not the request was granted, and to provide some information as to the reason for any denial in the pmix_info_cbfunc_t array of pmix_info_t structures.</p>
<p>The server-side callback function simply adds the identity of the requesting process so that the host SMS knows which process is to be monitored:</p>
<pre class="sourceCode c"><code class="sourceCode c"><span class="co">/* Request that a client be monitored for activity */</span>
<span class="kw">typedef</span> pmix_status_t (*pmix_server_monitor_fn_t)(<span class="dt">const</span> pmix_proc_t *requestor,
                                                  <span class="dt">const</span> pmix_info_t *monitor, pmix_status_t error,
                                                  <span class="dt">const</span> pmix_info_t directives[], size_t ndirs,
                                                  pmix_info_cbfunc_t cbfunc, <span class="dt">void</span> *cbdata);</code></pre>
<p>Monitoring is a little different than other PMIx features in that PMIx actually contains its own internal (rather limited) monitoring capability. This was provided both as a means of ensuring broad availability of a few key features, and to help offload the SMS (heartbeats, for example, are easily handled by the PMIx client-server messaging system). However, PMIx will defer operations to the host SMS unless requested otherwise by including the PMIX_SERVER_ENABLE_MONITORING attribute to PMIx_server_init. The attributes and status codes defined to support monitoring include:</p>
<pre class="sourceCode c"><code class="sourceCode c"><span class="co">/* server initialization attributes */</span>
<span class="ot">#define PMIX_SERVER_ENABLE_MONITORING       &quot;pmix.srv.monitor&quot;      </span><span class="co">// (bool) Enable PMIx internal monitoring by server</span>

<span class="co">/* monitoring event codes */</span>
<span class="ot">#define PMIX_MONITOR_HEARTBEAT_ALERT        (PMIX_ERR_V2X_BASE -  9)</span>
<span class="ot">#define PMIX_MONITOR_FILE_ALERT             (PMIX_ERR_V2X_BASE - 10)</span>

<span class="co">/* monitoring attributes */</span>
<span class="ot">#define PMIX_MONITOR_ID                     &quot;pmix.monitor.id&quot;       </span><span class="co">// (char*) provide a string identifier for this request</span>
<span class="ot">#define PMIX_MONITOR_CANCEL                 &quot;pmix.monitor.cancel&quot;   </span><span class="co">// (char*) identifier to be canceled (NULL = cancel all</span>
                                                                    <span class="co">//         monitoring for this process</span>
<span class="ot">#define PMIX_MONITOR_APP_CONTROL            &quot;pmix.monitor.appctrl&quot;  </span><span class="co">// (bool) the application desires to control the response to</span>
                                                                    <span class="co">//        a monitoring event</span>
<span class="ot">#define PMIX_MONITOR_HEARTBEAT              &quot;pmix.monitor.mbeat&quot;    </span><span class="co">// (void) register to have the server monitor the requestor for heartbeats</span>
<span class="ot">#define PMIX_SEND_HEARTBEAT                 &quot;pmix.monitor.beat&quot;     </span><span class="co">// (void) send heartbeat to local server</span>
<span class="ot">#define PMIX_MONITOR_HEARTBEAT_TIME         &quot;pmix.monitor.btime&quot;    </span><span class="co">// (uint32_t) time in seconds before declaring heartbeat missed</span>
<span class="ot">#define PMIX_MONITOR_HEARTBEAT_DROPS        &quot;pmix.monitor.bdrop&quot;    </span><span class="co">// (uint32_t) number of heartbeats that can be missed before</span>
                                                                    <span class="co">//            generating the event (defaults to alert on first drop)</span>
<span class="ot">#define PMIX_MONITOR_FILE                   &quot;pmix.monitor.fmon&quot;     </span><span class="co">// (char*) register to monitor file for signs of life</span>
<span class="ot">#define PMIX_MONITOR_FILE_SIZE              &quot;pmix.monitor.fsize&quot;    </span><span class="co">// (bool) monitor size of given file is growing to determine app is running</span>
<span class="ot">#define PMIX_MONITOR_FILE_ACCESS            &quot;pmix.monitor.faccess&quot;  </span><span class="co">// (char*) monitor time since last access of given file to determine app is running</span>
<span class="ot">#define PMIX_MONITOR_FILE_MODIFY            &quot;pmix.monitor.fmod&quot;     </span><span class="co">// (char*) monitor time since last modified of given file to determine app is running</span>
<span class="ot">#define PMIX_MONITOR_FILE_CHECK_TIME        &quot;pmix.monitor.ftime&quot;    </span><span class="co">// (uint32_t) time in seconds between checking file</span>
<span class="ot">#define PMIX_MONITOR_FILE_DROPS             &quot;pmix.monitor.fdrop&quot;    </span><span class="co">// (uint32_t) number of file checks that can be missed before</span>
                                                                    <span class="co">//            generating the event</span></code></pre>
<p>The monitoring event codes can be used by the SMS itself to trigger a defined response. However, application developers may prefer that the application register for these events so that the application can (via the job control API) determine the desired response. In this case, the application will provide the PMIX_MONITOR_APP_CONTROL attribute in the directives to request that the SMS not respond on its own behalf.</p>
<p>Since sending of a heartbeat will be a common operation, a macro is provided to simplify the call:</p>
<pre class="sourceCode c"><code class="sourceCode c"><span class="co">/* define a special macro to simplify sending of a heartbeat */</span>
<span class="ot">#define PMIx_Heartbeat()                                                    \</span>
<span class="ot">    do {                                                                    \</span>
<span class="ot">        pmix_info_t _in;                                                    \</span>
<span class="ot">        PMIX_INFO_CONSTRUCT(&amp;_in);                                          \</span>
<span class="ot">        PMIX_LOAD_INFO(&amp;_in, PMIX_SEND_HEARTBEAT, NULL, PMIX_POINTER);      \</span>
<span class="ot">        PMIx_Process_monitor_nb(&amp;_in, PMIX_SUCCESS, NULL, 0, NULL, NULL);   \</span>
<span class="ot">        PMIX_INFO_DESTRUCT(&amp;_in);                                           \</span>
<span class="ot">    } while(0)</span></code></pre>
<h2 id="example">Example</h2>
<pre class="sourceCode c"><code class="sourceCode c"><span class="ot">#define _GNU_SOURCE</span>
<span class="ot">#include &lt;stdbool.h&gt;</span>
<span class="ot">#include &lt;stdio.h&gt;</span>
<span class="ot">#include &lt;stdlib.h&gt;</span>
<span class="ot">#include &lt;unistd.h&gt;</span>
<span class="ot">#include &lt;time.h&gt;</span>

<span class="ot">#include &lt;pmix.h&gt;</span>

<span class="dt">static</span> pmix_proc_t myproc;

<span class="co">/* this is the event notification function we pass down below</span>
<span class="co"> * when registering for general events - i.e.,, the default</span>
<span class="co"> * handler. We don&#39;t technically need to register one, but it</span>
<span class="co"> * is usually good practice to catch any events that occur */</span>
<span class="dt">static</span> <span class="dt">void</span> notification_fn(size_t evhdlr_registration_id,
                            pmix_status_t status,
                            <span class="dt">const</span> pmix_proc_t *source,
                            pmix_info_t info[], size_t ninfo,
                            pmix_info_t results[], size_t nresults,
                            pmix_event_notification_cbfunc_fn_t cbfunc,
                            <span class="dt">void</span> *cbdata)
{
    <span class="kw">if</span> (NULL != cbfunc) {
        cbfunc(PMIX_EVENT_ACTION_COMPLETE, NULL, <span class="dv">0</span>, NULL, NULL, cbdata);
    }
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
        fprintf(stderr, <span class="st">&quot;Client %s:%d EVENT HANDLER REGISTRATION FAILED WITH STATUS %d, ref=%lu</span><span class="ch">\n</span><span class="st">&quot;</span>,
                   myproc.nspace, myproc.rank, status, (<span class="dt">unsigned</span> <span class="dt">long</span>)evhandler_ref);
    }
    *active = status;
}

<span class="dt">static</span> <span class="dt">void</span> infocbfunc(pmix_status_t status,
                       pmix_info_t *info, size_t ninfo,
                       <span class="dt">void</span> *cbdata,
                       pmix_release_cbfunc_t release_fn,
                       <span class="dt">void</span> *release_cbdata)
{
    <span class="dt">volatile</span> <span class="dt">int</span> *active = (<span class="dt">volatile</span> <span class="dt">int</span>*)cbdata;

    <span class="co">/* release the caller */</span>
    <span class="kw">if</span> (NULL != release_fn) {
        release_fn(release_cbdata);
    }

    *active = status;
}

<span class="dt">int</span> main(<span class="dt">int</span> argc, <span class="dt">char</span> **argv)
{
    <span class="dt">int</span> rc;
    pmix_value_t value;
    pmix_value_t *val = &amp;value;
    pmix_proc_t proc;
    <span class="dt">uint32_t</span> nprocs, n;
    pmix_info_t *info, *iptr;
    bool flag;
    <span class="dt">volatile</span> <span class="dt">int</span> active;
    pmix_data_array_t *dptr;

    <span class="co">/* init us - note that the call to &quot;init&quot; includes the return of</span>
<span class="co">     * any job-related info provided by the RM. */</span>
    <span class="kw">if</span> (PMIX_SUCCESS != (rc = PMIx_Init(&amp;myproc, NULL, <span class="dv">0</span>))) {
        fprintf(stderr, <span class="st">&quot;Client ns %s rank %d: PMIx_Init failed: %d</span><span class="ch">\n</span><span class="st">&quot;</span>, myproc.nspace, myproc.rank, rc);
        exit(<span class="dv">0</span>);
    }
    fprintf(stderr, <span class="st">&quot;Client ns %s rank %d: Running</span><span class="ch">\n</span><span class="st">&quot;</span>, myproc.nspace, myproc.rank);


    <span class="co">/* register our default event handler - again, this isn&#39;t strictly</span>
<span class="co">     * required, but is generally good practice */</span>
    active = -<span class="dv">1</span>;
    PMIx_Register_event_handler(NULL, <span class="dv">0</span>, NULL, <span class="dv">0</span>,
                                notification_fn, evhandler_reg_callbk, (<span class="dt">void</span>*)&amp;active);
    <span class="kw">while</span> (-<span class="dv">1</span> == active) {
        sleep(<span class="dv">1</span>);
    }
    <span class="kw">if</span> (<span class="dv">0</span> != active) {
        fprintf(stderr, <span class="st">&quot;[%s:%d] Default handler registration failed</span><span class="ch">\n</span><span class="st">&quot;</span>, myproc.nspace, myproc.rank);
        exit(active);
    }

    <span class="co">/* job-related info is found in our nspace, assigned to the</span>
<span class="co">     * wildcard rank as it doesn&#39;t relate to a specific rank. Setup</span>
<span class="co">     * a name to retrieve such values */</span>
    PMIX_PROC_CONSTRUCT(&amp;proc);
    (<span class="dt">void</span>)strncpy(proc.nspace, myproc.nspace, PMIX_MAX_NSLEN);
    proc.rank = PMIX_RANK_WILDCARD;

    <span class="co">/* get our universe size */</span>
    <span class="kw">if</span> (PMIX_SUCCESS != (rc = PMIx_Get(&amp;proc, PMIX_UNIV_SIZE, NULL, <span class="dv">0</span>, &amp;val))) {
        fprintf(stderr, <span class="st">&quot;Client ns %s rank %d: PMIx_Get universe size failed: %d</span><span class="ch">\n</span><span class="st">&quot;</span>, myproc.nspace, myproc.rank, rc);
        <span class="kw">goto</span> done;
    }
    nprocs = val-&gt;data.uint32;
    PMIX_VALUE_RELEASE(val);
    fprintf(stderr, <span class="st">&quot;Client %s:%d universe size %d</span><span class="ch">\n</span><span class="st">&quot;</span>, myproc.nspace, myproc.rank, nprocs);

    <span class="co">/* inform the RM that we are preemptible, and that our checkpoint methods are</span>
<span class="co">     * &quot;signal&quot; on SIGUSR2 and event on PMIX_JCTRL_CHECKPOINT */</span>
    PMIX_INFO_CREATE(info, <span class="dv">2</span>);
    flag = true;
    PMIX_INFO_LOAD(&amp;info[<span class="dv">0</span>], PMIX_JOB_CTRL_PREEMPTIBLE, (<span class="dt">void</span>*)&amp;flag, PMIX_BOOL);
    <span class="co">/* can&#39;t use &quot;load&quot; to load a pmix_data_array_t */</span>
    (<span class="dt">void</span>)strncpy(info[<span class="dv">1</span>].key, PMIX_JOB_CTRL_CHECKPOINT_METHOD, PMIX_MAX_KEYLEN);
    info[<span class="dv">1</span>].value.type = PMIX_DATA_ARRAY;
    dptr = (pmix_data_array_t*)malloc(<span class="kw">sizeof</span>(pmix_data_array_t));
    info[<span class="dv">1</span>].value.data.darray = dptr;
    dptr-&gt;type = PMIX_INFO;
    dptr-&gt;size = <span class="dv">2</span>;
    PMIX_INFO_CREATE(dptr-&gt;array, dptr-&gt;size);
    rc = SIGUSR2;
    iptr = (pmix_info_t*)dptr-&gt;array;
    PMIX_INFO_LOAD(&amp;iptr[<span class="dv">0</span>], PMIX_JOB_CTRL_CHECKPOINT_SIGNAL, &amp;rc, PMIX_INT);
    rc = PMIX_JCTRL_CHECKPOINT;
    PMIX_INFO_LOAD(&amp;iptr[<span class="dv">1</span>], PMIX_JOB_CTRL_CHECKPOINT_EVENT, &amp;rc, PMIX_STATUS);

    <span class="co">/* since this is informational and not a requested operation, the target parameter</span>
<span class="co">     * doesn&#39;t mean anything and can be ignored */</span>
    active = -<span class="dv">1</span>;
    <span class="kw">if</span> (PMIX_SUCCESS != (rc = PMIx_Job_control_nb(NULL, <span class="dv">0</span>, info, <span class="dv">2</span>, infocbfunc, (<span class="dt">void</span>*)&amp;active))) {
        fprintf(stderr, <span class="st">&quot;Client ns %s rank %d: PMIx_Job_control_nb failed: %d</span><span class="ch">\n</span><span class="st">&quot;</span>, myproc.nspace, myproc.rank, rc);
        <span class="kw">goto</span> done;
    }
    <span class="kw">while</span> (-<span class="dv">1</span> == active) {
        sleep(<span class="dv">1</span>);
    }
    PMIX_INFO_FREE(info, <span class="dv">2</span>);
    <span class="kw">if</span> (<span class="dv">0</span> != active) {
        fprintf(stderr, <span class="st">&quot;Client ns %s rank %d: PMIx_Job_control_nb failed: %d</span><span class="ch">\n</span><span class="st">&quot;</span>, myproc.nspace, myproc.rank, rc);
        exit(active);
    }

    <span class="co">/* now request that this process be monitored using heartbeats */</span>
    PMIX_INFO_CREATE(iptr, <span class="dv">1</span>);
    PMIX_INFO_LOAD(&amp;iptr[<span class="dv">0</span>], PMIX_MONITOR_HEARTBEAT, NULL, PMIX_POINTER);

    PMIX_INFO_CREATE(info, <span class="dv">3</span>);
    PMIX_INFO_LOAD(&amp;info[<span class="dv">0</span>], PMIX_MONITOR_ID, <span class="st">&quot;MONITOR1&quot;</span>, PMIX_STRING);
    n = <span class="dv">5</span>;  <span class="co">// require a heartbeat every 5 seconds</span>
    PMIX_INFO_LOAD(&amp;info[<span class="dv">1</span>], PMIX_MONITOR_HEARTBEAT_TIME, &amp;n, PMIX_UINT32);
    n = <span class="dv">2</span>;  <span class="co">// two heartbeats can be missed before declaring us &quot;stalled&quot;</span>
    PMIX_INFO_LOAD(&amp;info[<span class="dv">2</span>], PMIX_MONITOR_HEARTBEAT_DROPS, &amp;n, PMIX_UINT32);

    <span class="co">/* make the request */</span>
    active = -<span class="dv">1</span>;
    <span class="kw">if</span> (PMIX_SUCCESS != (rc = PMIx_Process_monitor_nb(iptr, PMIX_MONITOR_HEARTBEAT_ALERT,
                                                      info, <span class="dv">3</span>, infocbfunc, (<span class="dt">void</span>*)&amp;active))) {
        fprintf(stderr, <span class="st">&quot;Client ns %s rank %d: PMIx_Process_monitor_nb failed: %d</span><span class="ch">\n</span><span class="st">&quot;</span>, myproc.nspace, myproc.rank, rc);
        <span class="kw">goto</span> done;
    }
    <span class="kw">while</span> (-<span class="dv">1</span> == active) {
        sleep(<span class="dv">1</span>);
    }
    PMIX_INFO_FREE(iptr, <span class="dv">1</span>);
    PMIX_INFO_FREE(info, <span class="dv">3</span>);
    <span class="kw">if</span> (<span class="dv">0</span> != active) {
        fprintf(stderr, <span class="st">&quot;Client ns %s rank %d: PMIx_Process_monitor_nb failed: %d</span><span class="ch">\n</span><span class="st">&quot;</span>, myproc.nspace, myproc.rank, rc);
        exit(active);
    }

    <span class="co">/* send a heartbeat */</span>
    PMIx_Heartbeat();

    <span class="co">/* call fence to synchronize with our peers - no need to</span>
<span class="co">     * collect any info as we didn&#39;t &quot;put&quot; anything */</span>
    PMIX_INFO_CREATE(info, <span class="dv">1</span>);
    flag = false;
    PMIX_INFO_LOAD(info, PMIX_COLLECT_DATA, &amp;flag, PMIX_BOOL);
    <span class="kw">if</span> (PMIX_SUCCESS != (rc = PMIx_Fence(&amp;proc, <span class="dv">1</span>, info, <span class="dv">1</span>))) {
        fprintf(stderr, <span class="st">&quot;Client ns %s rank %d: PMIx_Fence failed: %d</span><span class="ch">\n</span><span class="st">&quot;</span>, myproc.nspace, myproc.rank, rc);
        <span class="kw">goto</span> done;
    }
    PMIX_INFO_FREE(info, <span class="dv">1</span>);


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
<p>The PMIx library implementation is covered in the <a href="https://github.com/pmix/pmix/pull/334">Implement the PMIx_Job_control_nb support</a> pull request. The prototype was introduced into Open MPI as part of <a href="https://github.com/open-mpi/ompi/pull/3218">this PR</a>.</p>
<h2 id="authors">Author(s)</h2>
<p>Ralph H. Castain<br />Intel, Inc.<br />Github: rhc54</p>
