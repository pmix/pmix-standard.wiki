<h1 id="rfc0027">RFC0027</h1>
Extends:<br />
<ul>
<li><a href="https://github.com/pmix/RFCs/blob/master/RFC0015.md">RFC0015: Job Control and Monitoring APIs</a>
<ul>
<li>Adds attributes to register files and directories for cleanup upon client termination</li>
</ul></li>
</ul>
<h2 id="title">Title</h2>
<p>Register Cleanup of Files and Directories</p>
<h2 id="abstract">Abstract</h2>
<p>Application processes frequently need to create temporary files and directories (e.g., for shared memory backing) that need to be cleaned up upon termination. This RFC provides a mechanism by which the process can register files or directories for post-termination cleanup by the PMIx server.</p>
<h2 id="labels">Labels</h2>
<p>[ATTRIBUTES][EXTENSION]</p>
<h2 id="action">Action</h2>
<p>[APPROVED]</p>
<h2 id="copyright-notice">Copyright Notice</h2>
<p>Copyright (c) 2017-2018 Intel, Inc. All rights reserved.</p>
<p>This document is subject to all provisions relating to code contributions to the PMIx community as defined in the community's <a href="https://github.com/pmix/RFCs/tree/master/LICENSE">LICENSE</a> file. Code Components extracted from this document must include the License text as described in that file.</p>
<h2 id="description">Description</h2>
<p>Application processes frequently need to create temporary files and directories (e.g., for shared memory backing) that need to be cleaned up upon termination. This RFC provides a mechanism by which the process can register files or directories for post-termination cleanup by the PMIx server.</p>
<p>Processes will register files/directories for post-termination removal using the PMIx_Job_control_nb interface via the following attributes:</p>
<pre><code>
#define PMIX_REGISTER_CLEANUP           &quot;pmix.reg.cleanup&quot;      // (char*) comma-delimited list of files to
                                                                //         be removed upon process termination
#define PMIX_REGISTER_CLEANUP_DIR       &quot;pmix.reg.cleanupdir&quot;   // (char*) comma-delimited list of directories to
                                                                //         be removed upon process termination
#define PMIX_CLEANUP_IGNORE             &quot;pmix.cleanup.ignore&quot;   // (char*) comma-delimited list of files or
                                                                //         directories that are not to be removed</code></pre>
<p>All directives in a request will pertain to all registered cleanup directories included in that request. Directives supported for this request include:</p>
<pre><code>
#define PMIX_CLEANUP_RECURSIVE          &quot;pmix.cleanup.recurse&quot;  // (bool) recursively traverse subdirectories under the
                                                                //        specified one(s)
#define PMIX_CLEANUP_LEAVE_TOPDIR       &quot;pmix.cleanup.lvtop&quot;    // (bool) when recursively cleaning subdirs, do not remove
                                                                //        the top-level directory (the one given in the
                                                                //        cleanup request)</code></pre>
<p>Multiple requests can be issued by a given client and/or in a single call to PMIx_Job_control_nb - the PMIx server will aggregate them upon receipt. Duplicate file requests will return an error if they conflict regarding removal vs ignore, but will otherwise return success (with the duplicate entry dropped). Any duplicate directory-targeted requests will be de-duplicated by the server using the following conflict resolution rules:</p>
<ul>
<li><p>a directive to recursively traverse subdirectories will take precedence over any duplicate request that does not include that directive</p></li>
<li><p>a directive to leave the top-level directory will take precedence over any duplicate request that does not so specify</p></li>
</ul>
<p>Note that the PMIx server is not responsible for checking overlap between directory-targeted requests. Thus, a request involving a directory that is underneath another directory involvced in a request will be treated as non-duplicate.</p>
<p>The PMIx_Job_control_nb API takes an array of pmix_proc_t structures to identify the target processes to be impacted by the requested control operation. Registering for cleanup shall be strictly a <em>LOCAL</em> operation. Hence, any such requests shall not be relayed to the local host RM for processing, but instead will be handled by the local PMIx server itself.</p>
<p>Requests that specify the requesting process for the pmix_proc_t argument shall refer solely to the requesting process itself. The PMIx server shall implement such requests upon termination of that process. Requests that include a given namespace with PMIX_RANK_WILDCARD shall be executed upon termination of all local clients from that nspace. Likewise, a request that provides a NULL for the pmix_proc_t argument shall be executed upon termination of all local clients from the nspace of the requestor.</p>
<p>Note that filenames and directories not including an absolute path are considered ambiguous and will result in return of an error - this is done to avoid confusion over location versus the working directory of the PMIx server.</p>
<p>Requests to cleanup subdirectories will proceed by:</p>
<ol style="list-style-type: decimal">
<li><p>remove all specified files - i.e., non-directories;</p></li>
<li><p>traverse the directory tree under each specified target location, removing all files not specified as &quot;to be ignored&quot;. Note that requests specifying a file as &quot;to be removed&quot; that is also specified (either as part of the same request, or in either an earlier or later request) as &quot;to be ignored&quot; is considered contradictory and will return an error for the contradicting request; and</p></li>
<li><p>directories shall be removed if empty, starting from the deepest part of the directory tree and working upwards.</p></li>
</ol>
<p>Files and/or directories that cannot be removed (e.g., due to a permissions problem) will be silently ignored, and only files and/or directories with matching effective uid and gid of the requesting client process will be considered - thus, files owned by other users and groups will be automatically ignored. Printed output indicating that this has occurred may be available from the PMIx library implementation (e.g., in the case of the PMIx Reference Implementation, upon setting PMIX_DEBUG to a value of at least 10 in the PMIx server's local environment).</p>
<h2 id="example">Example</h2>
<pre><code>
#include &lt;pmix.h&gt;
#include &lt;pmix_common.h&gt;

typedef struct {
    pthread_mutex_t mutex;
    pthread_cond_t cond;
    volatile bool active;
    pmix_status_t status;
} mylock_t;

#define DEBUG_CONSTRUCT_LOCK(l)                     \
    do {                                            \
        pthread_mutex_init(&amp;(l)-&gt;mutex, NULL);      \
        pthread_cond_init(&amp;(l)-&gt;cond, NULL);        \
        (l)-&gt;active = true;                         \
        (l)-&gt;status = PMIX_SUCCESS;                 \
    } while(0)

#define DEBUG_DESTRUCT_LOCK(l)              \
    do {                                    \
        pthread_mutex_destroy(&amp;(l)-&gt;mutex); \
        pthread_cond_destroy(&amp;(l)-&gt;cond);   \
    } while(0)

#define DEBUG_WAIT_THREAD(lck)                                      \
    do {                                                            \
        pthread_mutex_lock(&amp;(lck)-&gt;mutex);                          \
        while ((lck)-&gt;active) {                                     \
            pthread_cond_wait(&amp;(lck)-&gt;cond, &amp;(lck)-&gt;mutex);         \
        }                                                           \
        pthread_mutex_unlock(&amp;(lck)-&gt;mutex);                        \
    } while(0)

#define DEBUG_WAKEUP_THREAD(lck)                        \
    do {                                                \
        pthread_mutex_lock(&amp;(lck)-&gt;mutex);              \
        (lck)-&gt;active = false;                          \
        pthread_cond_broadcast(&amp;(lck)-&gt;cond);           \
        pthread_mutex_unlock(&amp;(lck)-&gt;mutex);            \
    } while(0)

static void cbfunc(pmix_status_t status,
                   pmix_info_t *info, size_t ninfo,
                   void *cbdata,
                   pmix_release_cbfunc_t release_fn,
                   void *release_cbdata)
{
    mylock_t *lock = (mylock_t*)cbdata;

    lock-&gt;status = status;

    /* let the library release the data and cleanup from
     * the operation */
    if (NULL != release_fn) {
        release_fn(release_cbdata);
    }

    /* release the block */
    DEBUG_WAKEUP_THREAD(lock);
}

int main (int argc, char **argv)
{
    pmix_proc_t myproc, proc;
    pmix_info_t *info;
    mylock_t lock;

    PMIx_Init(&amp;myproc, NULL, 0);

    /* request to cleanup a process-specific tmp directory tree and a specific shmem backing file */
    PMIX_INFO_CREATE(info, 5);
    PMIX_INFO_LOAD(&amp;info[0], PMIX_REGISTER_CLEANUP_DIR, &quot;/mytmpdir&quot;, PMIX_STRING);
    PMIX_INFO_LOAD(&amp;info[1], PMIX_REGISTER_CLEANUP, &quot;/tmp/dev_shm/mybackfile&quot;, PMIX_STRING);
    /* recursively cleanup subdirectories */
    PMIX_INFO_LOAD(&amp;info[2], PMIX_CLEANUP_RECURSIVE, NULL, PMIX_BOOL);
    /* ignore a file used for debugging output, if present */
    PMIX_INFO_LOAD(&amp;info[3], PMIX_CLEANUP_IGNORE, &quot;/mytmpdir/output-124.txt&quot;, PMIX_STRING);
    /* ignore a file containing contact info, if present */
    PMIX_INFO_LOAD(&amp;info[4], PMIX_CLEANUP_IGNORE, &quot;/mytmpdir/subdir/contact.info&quot;, PMIX_STRING);

    DEBUG_CONSTRUCT_LOCK(&amp;lock);
    /* pass the request - note that this request will be serviced upon
     * my termination */
    rc = PMIx_Job_control_nb(&amp;myproc, 1, info, 5, cbfunc, (void*)&amp;lock);
    if (PMIX_SUCCESS != rc) {
        fprintf(stderr, &quot;Job control failed\n&quot;);
        PMIX_INFO_FREE(info, 5);
        DEBUG_DESTRUCT_LOCK(&amp;lock);
        goto done;
    }
    DEBUG_WAIT_THREAD(&amp;lock);
    rc = lock.status;
    PMIX_INFO_FREE(info, 5);
    DEBUG_DESTRUCT_LOCK(&amp;lock);

    /* now register to have my job-level tmp directory tree
     * cleaned up. Any overlapping requests by my peers will
     * be de-duplicated by the server so this cleanup occurs
     * only once when all local job clients have terminated */
    PMIX_INFO_CREATE(info, 2);
    PMIX_INFO_LOAD(&amp;info[0], PMIX_REGISTER_CLEANUP_DIR, &quot;/myjobtmpdir&quot;, PMIX_STRING);
    /* recursively cleanup subdirectories */
    PMIX_INFO_LOAD(&amp;info[1], PMIX_CLEANUP_RECURSIVE, NULL, PMIX_BOOL);
    /* we want this to refer to the entire local job, not just us */
    PMIX_PROC_CONSTRUCT(&amp;proc);
    (void)strncpy(proc.nspace, myproc.nspace, PMIX_MAX_NSLEN);
    proc.rank = PMIX_RANK_WILDCARD;
    rc = PMIx_Job_control_nb(&amp;proc, 1, info, 2, cbfunc, (void*)&amp;lock);
    if (PMIX_SUCCESS != rc) {
        fprintf(stderr, &quot;Job control failed\n&quot;);
        PMIX_INFO_FREE(info, 2);
        DEBUG_DESTRUCT_LOCK(&amp;lock);
        goto done;
    }
    DEBUG_WAIT_THREAD(&amp;lock);
    rc = lock.status;
    PMIX_INFO_FREE(info, 2);
    DEBUG_DESTRUCT_LOCK(&amp;lock);

    ...

  done:
    PMIx_Finalize(NULL, 0);
    return rc;
}</code></pre>
<h2 id="protoype-implementation">Protoype Implementation</h2>
<p>Prototype implementation available in PMIx master repo in Pull Request <a href="https://github.com/pmix/master/pull/608">Add registration for cleanup support</a>, and in Open MPI PR <a href="https://github.com/open-mpi/ompi/pull/4606">Update to PMIx v3.0 PR for cleanup registration</a></p>
<h2 id="authors">Author(s)</h2>
<p>Ralph H. Castain<br />Intel, Inc.<br />Github: rhc54</p>
