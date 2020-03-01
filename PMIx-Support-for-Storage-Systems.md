<h1 id="rfc0021">RFC0021</h1>
<h2 id="title">Title</h2>
<p>PMIx Support for Storage Systems</p>
<h2 id="abstract">Abstract</h2>
<p>Exascale systems expect to access information that resides in an array of storage media, ranging from offline archives to streaming data flows. This &quot;tiered storage&quot; architecture presents a challenge to application developers and system managers striving to achieve high system efficiency and performance. Multiple vendor-specific packages have been developed, each with its own unique API and associated data structures. However, this results in a corresponding loss in application portability and increased cost of customer migration across procurements.</p>
<p>These API and attribute definitions are based on recognition that gaining multi-vendor agreement on common interfaces and data structures is a difficult and long-term objective. Thus, this RFC proposes a more flexible approach that allows vendor independence by defining an abstraction layer for passing storage-related requests and directives based on PMIx APIs and data structures.</p>
<h2 id="labels">Labels</h2>
<p>[EXTENSION][CLIENT-API][SERVER-API][RM-INTERFACE]</p>
<h2 id="action">Action</h2>
<p>[IN PROGRESS]</p>
<h2 id="copyright-notice">Copyright Notice</h2>
<p>Copyright 2017 Intel, Inc. All rights reserved.</p>
<p>This document is subject to all provisions relating to code contributions to the PMIx community as defined in the community's <a href="https://github.com/pmix/RFCs/tree/master/LICENSE">LICENSE</a> file. Code Components extracted from this document must include the License text as described in that file.</p>
<h2 id="description">Description</h2>
<h2 id="protoype-implementation">Protoype Implementation</h2>
<p>Provide a reference link to the accompanying Pull Request (PR) against the PMIx master repository. If the prototype implementation has been tested against an appropriately modified resource manager and/or client program, then references to those prototypes should be provided. Note that approval of any RFC will be far more likely to happen if such validation has been performed!</p>
<h2 id="authors">Author(s)</h2>
<p>Ralph H. Castain<br />Intel, Inc.<br />Github: rhc54</p>
