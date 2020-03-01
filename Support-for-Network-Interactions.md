<h1 id="rfc0012">RFC0012</h1>
<h2 id="title">Title</h2>
<p>Add APIs and internal support for RM-network library interactions</p>
<h2 id="abstract">Abstract</h2>
<p>Add a network support framework and appropriate APIs so that the RM can:</p>
<pre><code>* precondition an application (e.g., adding a security token to the
  app&#39;s environment) prior to launch

* setup the local network driver to support an application (e.g., for
  &quot;instant on&quot; address resolution) prior to spawning the local processes

* pass directives in the environment of client processes prior to forking

* cleanup after each child process terminates

* cleanup after all local children for a given application have
  terminated</code></pre>
<h2 id="labels">Labels</h2>
<p>[EXTENSION][SERVER-API]</p>
<h2 id="action">Action</h2>
<p>[APPROVED]</p>
<h2 id="copyright-notice">Copyright Notice</h2>
<p>Copyright 2016 Intel, Inc. All rights reserved.</p>
<p>This document is subject to all provisions relating to code contributions to the PMIx community as defined in the community's <a href="https://github.com/pmix/RFCs/tree/master/LICENSE">LICENSE</a> file. Code Components extracted from this document must include the License text as described in that file.</p>
<h2 id="description">Description</h2>
<p>Part of the &quot;Instant On&quot; initiative relies on establishing a partnership between the resource manager (RM) and the networking library that allows the combination to fully setup the messaging environment prior to spawn of an application's processes. Completing this procedure enables applications to communicate without discovery and exchange of network endpoint information.</p>
<p>There are two new APIs required to enable this support:</p>
<ol style="list-style-type: decimal">
<li>Preconditioning the application for network operations. This typically involves obtaining a security token that must be used by each application process when communicating to another process in the same job. Some network libraries generate this token algorithmically, while others may need to obtain a token from a central server. Precondition values are typically passed to application processes as environmental variables that are recognized by the network library when initialized by the process. Thus, the <em>PMIx_server_setup_application</em> API takes the application's nspace (plus whatever pmix_info_t directives the RM chooses to provide), and returns an array of <em>pmix_info_t</em> structures. The return is done via a callback function so the API will not block should the library need to obtain the token from a remote server.</li>
</ol>
<p>The structures may consist of any combination of key-value pairs, and the RM shall:</p>
<ul>
<li><p>if the key consists of <em>PMIX_SET_ENVAR</em>, then the provided string shall be included in the environment of each spawned application process in this nspace. Each environmental variable shall be provided in a separate <em>pmix_info_t</em> structure.</p></li>
<li><p>if the key consists of <em>PMIX_UNSET_ENVAR</em>, then the environment of the application shall be searched, and the provided envar removed if present. Each environmental variable shall be provided in a separate <em>pmix_info_t</em> structure.</p></li>
<li><p>all other key-values shall be included in the job-level info proved at process start.</p></li>
</ul>
<p>Note: this API is not network-specific. Thus, as other precondition data is identified in the future, internal support can be extended to ensure all precondition data is included without changing this API.</p>
<p>The expected flow of operation is that the workload manager will call <em>PMIx_server_setup_application</em> from its head node (or system management node) once for each job to be launched. The returned information will then be included in the launch message containing the job description sent to each compute node. The compute node PMIx server will subsequently include the information in its call to <em>PMIx</em>Server_register_nspace_ so that the local client processes will receive it.</p>
<ol style="list-style-type: decimal">
<li>Preparing the local network driver to support an application's processes that are being spawned on that node. The &quot;Instant On&quot; initiative requires that a process know how to communicate to each other at startup. One method of accomplishing this is to &quot;preload&quot; the local network library with the location of all processes in that application, thus allowing the library to compute the required address information for any process. The <em>PMIx_server_setup_local_support</em> API is called by the RM prior to fork/exec of any local process from the given application. This is defined as a non-blocking call to allow for operations that might not immediately complete. The RM is not allowed to fork/exec any local process from the specified application until the provided callback function has been executed.</li>
</ol>
<p>Note: some components executed by the <em>PMIx_server_setup_local_support</em> call may require elevated (e.g., <em>root</em>) privileges.</p>
<p>Note: this API is not network-specific. Thus, as other setup operations are identified in the future, internal support can be extended to ensure all setup is accomplished without changing this API.</p>
<p>Several other operations are also required by this RFC, but are not done as part of exposed APIs - i.e., they are simple additions to internal procedures. These include:</p>
<ul>
<li><p>Passing network-specific environmental variables to the process at startup. A call into the <em>PNET</em> framework has been added to the <em>PMIx_server_setup_fork</em> function for this purpose.</p></li>
<li><p>Cleanup of network library information at child process termination. A call into the <em>PNET</em> framework has been added to the PMIx server library upon detection of termination.</p></li>
<li><p>Cleanup of network library information upon termination of all local child processes from a given application. A call into the <em>PNET</em> framework has been added to the PMIx server library for this purpose.</p></li>
</ul>
<h2 id="protoype-implementation">Protoype Implementation</h2>
<p>The PMIx library implementation is covered in the <a href="https://github.com/pmix/master/pull/222">Add network support APIs</a> pull request.</p>
<h2 id="authors">Author(s)</h2>
<p>Ralph H. Castain<br />Intel, Inc.<br />Github: rhc54</p>
