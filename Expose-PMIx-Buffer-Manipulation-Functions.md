<h1 id="rfc0020">RFC0020</h1>
<h2 id="title">Title</h2>
<p>Expose the PMIx buffer manipulation functions</p>
<h2 id="abstract">Abstract</h2>
<p>Host resource managers (RMs) need to transfer PMIx public data structures between nodes. Many clusters are homogeneous, and so transferring can be done rather simply. However, greater effort is required in heterogeneous environments to ensure binary data is correctly transferred. The PMIx buffer manipulation functions in the convenience library have been developed and validated for this purpose - exposing them to the host environment eases PMIx adoption.</p>
<h2 id="labels">Labels</h2>
<p>[EXTENSION]</p>
<h2 id="action">Action</h2>
<p>[APPROVED]</p>
<h2 id="copyright-notice">Copyright Notice</h2>
<p>Copyright 2017 Intel, Inc. All rights reserved.</p>
<p>This document is subject to all provisions relating to code contributions to the PMIx community as defined in the community's <a href="https://github.com/pmix/RFCs/tree/master/LICENSE">LICENSE</a> file. Code Components extracted from this document must include the License text as described in that file.</p>
<h2 id="description">Description</h2>
<p>The PMIx community has developed and validated several data utilities for supporting heterogeneous environments in their convenience library. While the library stands independently of the PMIx standard, users of the library have requested that the utilities be exposed to ease adoption. Accordingly, this RFC adds five APIs for this purpose.</p>
<p>NOTE: PMIx implementations focused solely on homogeneous environments are unlikely to require such support. The PMIx community, however, requests that all implementations at least provide the data utility APIs as &quot;stubs&quot; that return PMIX_ERR_NOT_SUPPORTED to maximize portability.</p>
<p>The APIs operate on a new data structure defined in pmix_common.h, along with some convenience macros for creating and releasing structures:</p>
<pre class="sourceCode c"><code class="sourceCode c"><span class="kw">typedef</span> <span class="kw">struct</span> pmix_data_buffer {
    <span class="co">/** Start of my memory */</span>
    <span class="dt">char</span> *base_ptr;
    <span class="co">/** Where the next data will be packed to (within the allocated</span>
<span class="co">        memory starting at base_ptr) */</span>
    <span class="dt">char</span> *pack_ptr;
    <span class="co">/** Where the next data will be unpacked from (within the</span>
<span class="co">        allocated memory starting as base_ptr) */</span>
    <span class="dt">char</span> *unpack_ptr;
    <span class="co">/** Number of bytes allocated (starting at base_ptr) */</span>
    size_t bytes_allocated;
    <span class="co">/** Number of bytes used by the buffer (i.e., amount of data --</span>
<span class="co">        including overhead -- packed in the buffer) */</span>
    size_t bytes_used;
} pmix_data_buffer_t;
<span class="ot">#define PMIX_DATA_BUFFER_CREATE(m)                                          \</span>
<span class="ot">    do {                                                                    \</span>
<span class="ot">        (m) = (pmix_data_buffer_t*)calloc(1, sizeof(pmix_data_buffer_t));   \</span>
<span class="ot">    } while (0)</span>
<span class="ot">#define PMIX_DATA_BUFFER_RELEASE(m)             \</span>
<span class="ot">    do {                                        \</span>
<span class="ot">        if (NULL != (m)-&gt;base_ptr) {            \</span>
<span class="ot">            free((m)-&gt;base_ptr);                \</span>
<span class="ot">        }                                       \</span>
<span class="ot">        free((m));                              \</span>
<span class="ot">        (m) = NULL;                             \</span>
<span class="ot">    } while (0)</span>
<span class="ot">#define PMIX_DATA_BUFFER_CONSTRUCT(m)       \</span>
<span class="ot">    memset((m), 0, sizeof(pmix_data_buffer_t))</span>
<span class="ot">#define PMIX_DATA_BUFFER_DESTRUCT(m)        \</span>
<span class="ot">    do {                                    \</span>
<span class="ot">        if (NULL != (m)-&gt;base_ptr) {        \</span>
<span class="ot">            free((m)-&gt;base_ptr);            \</span>
<span class="ot">        }                                   \</span>
<span class="ot">    } while (0)</span></code></pre>
<p>The utilities use the standard C-language functions to convert binary data to/from network and host byte order. The results are packed into a binary array that is automatically expanded as required to accommodate the stored data. Thus, while a provided pmix_data_buffer_t pointer to a data utility API will not be changed, users need to be aware that the internal pointers will be modified when returned.</p>
<p>The provided functions include:</p>
<pre class="sourceCode c"><code class="sourceCode c"><span class="co">/* Pack the provided data into a buffer in preparation for transmission. The resulting</span>
<span class="co"> * data array pointed to by buffer-&gt;base_ptr contains the packed data</span>
<span class="co"> *</span>
<span class="co"> * @param *buffer A pointer to the buffer into which the value is to</span>
<span class="co"> * be packed.</span>
<span class="co"> *</span>
<span class="co"> * @param *src A void* pointer to the data that is to be packed. Note</span>
<span class="co"> * that strings are to be passed as (char **) - i.e., the caller must</span>
<span class="co"> * pass the address of the pointer to the string as the void*. This</span>
<span class="co"> * allows PMIx to use a single pack function, but still allow</span>
<span class="co"> * the caller to pass multiple strings in a single call.</span>
<span class="co"> *</span>
<span class="co"> * @param num_values An int32_t indicating the number of values that are</span>
<span class="co"> * to be packed, beginning at the location pointed to by src. A string</span>
<span class="co"> * value is counted as a single value regardless of length. The values</span>
<span class="co"> * must be contiguous in memory. Arrays of pointers (e.g., string</span>
<span class="co"> * arrays) should be contiguous, although (obviously) the data pointed</span>
<span class="co"> * to need not be contiguous across array entries.</span>
<span class="co"> *</span>
<span class="co"> * @param type The type of the data to be packed - must be one of the</span>
<span class="co"> * PMIX defined data types.</span>
<span class="co"> *</span>
<span class="co"> * @retval PMIX_SUCCESS The data was packed as requested.</span>
<span class="co"> *</span>
<span class="co"> * @retval PMIX_ERROR(s) An appropriate PMIX error code indicating the</span>
<span class="co"> * problem encountered. This error code should be handled</span>
<span class="co"> * appropriately.</span>

<span class="co">pmix_status_t PMIx_Data_pack(pmix_data_buffer_t *buffer,</span>
<span class="co">                             void *src, int32_t num_vals,</span>
<span class="co">                             pmix_data_type_t type);</span>

<span class="co">/* Unpack data.</span>
<span class="co"> *</span>
<span class="co"> * @param *buffer A pointer to the buffer from which the value will be</span>
<span class="co"> * extracted.</span>
<span class="co"> *</span>
<span class="co"> * @param *dest A void* pointer to the memory location into which the</span>
<span class="co"> * data is to be stored. Note that these values will be stored</span>
<span class="co"> * contiguously in memory. For strings, this pointer must be to (char**)</span>
<span class="co"> * to provide a means of supporting multiple string</span>
<span class="co"> * operations. The unpack function will allocate memory for each</span>
<span class="co"> * string in the array - the caller must only provide adequate memory</span>
<span class="co"> * for the array of pointers.</span>
<span class="co"> *</span>
<span class="co"> * @param type The type of the data to be unpacked - must be one of</span>
<span class="co"> * the BFROP defined data types.</span>
<span class="co"> *</span>
<span class="co"> * @retval *max_num_values The number of values actually unpacked. In</span>
<span class="co"> * most cases, this should match the maximum number provided in the</span>
<span class="co"> * parameters - but in no case will it exceed the value of this</span>
<span class="co"> * parameter.  Note that if you unpack fewer values than are actually</span>
<span class="co"> * available, the buffer will be in an unpackable state - the function will</span>
<span class="co"> * return an error code to warn of this condition.</span>
<span class="co"> *</span>
<span class="co"> * @note The unpack function will return the actual number of values</span>
<span class="co"> * unpacked in this location.</span>
<span class="co"> *</span>
<span class="co"> * @retval PMIX_SUCCESS The next item in the buffer was successfully</span>
<span class="co"> * unpacked.</span>
<span class="co"> *</span>
<span class="co"> * @retval PMIX_ERROR(s) The unpack function returns an error code</span>
<span class="co"> * under one of several conditions: (a) the number of values in the</span>
<span class="co"> * item exceeds the max num provided by the caller; (b) the type of</span>
<span class="co"> * the next item in the buffer does not match the type specified by</span>
<span class="co"> * the caller; or (c) the unpack failed due to either an error in the</span>
<span class="co"> * buffer or an attempt to read past the end of the buffer.</span>
<span class="co">*/</span>
pmix_status_t PMIx_Data_unpack(pmix_data_buffer_t *buffer, <span class="dt">void</span> *dest,
                               <span class="dt">int32_t</span> *max_num_values,
                               pmix_data_type_t type);

<span class="co">/* Copy a PMIx data type</span>
<span class="co"> * Since registered data types can be complex structures, the system</span>
<span class="co"> * needs some way to know how to copy the data from one location to</span>
<span class="co"> * another (e.g., for storage in the registry). This function, which</span>
<span class="co"> * can call other copy functions to build up complex data types, defines</span>
<span class="co"> * the method for making a copy of the specified data type.</span>
<span class="co"> *</span>
<span class="co"> * @param **dest The address of a pointer into which the</span>
<span class="co"> * address of the resulting data is to be stored.</span>
<span class="co"> *</span>
<span class="co"> * @param *src A pointer to the memory location from which the</span>
<span class="co"> * data is to be copied.</span>
<span class="co"> *</span>
<span class="co"> * @param type The type of the data to be copied - must be one of</span>
<span class="co"> * the PMIx defined data types.</span>
<span class="co"> *</span>
<span class="co"> * @retval PMIX_SUCCESS The value was successfully copied.</span>
<span class="co"> *</span>
<span class="co"> * @retval PMIX_ERROR(s) An appropriate error code.</span>
<span class="co">*/</span>
pmix_status_t PMIx_Data_copy(<span class="dt">void</span> **dest, <span class="dt">void</span> *src, pmix_data_type_t type);

<span class="co">/* Print a PMIx data type</span>
<span class="co"> * Since registered data types can be complex structures, the system</span>
<span class="co"> * needs some way to know how to print them (i.e., convert them to a string</span>
<span class="co"> * representation). Provided for debug purposes.</span>
<span class="co"> *</span>
<span class="co"> * @retval PMIX_SUCCESS The value was successfully printed.</span>
<span class="co"> *</span>
<span class="co"> * @retval PMIX_ERROR(s) An appropriate error code.</span>
<span class="co">*/</span>
pmix_status_t PMIx_Data_print(<span class="dt">char</span> **output, <span class="dt">char</span> *prefix,
                              <span class="dt">void</span> *src, pmix_data_type_t type);

<span class="co">/* Copy the pmix_data_buffer_t payload from a src struct to a dest</span>
<span class="co"> * This function will append a copy of the payload in one buffer into</span>
<span class="co"> * another buffer.</span>
<span class="co"> * NOTE: This is NOT a destructive procedure - the</span>
<span class="co"> * source buffer&#39;s payload will remain intact, as will any pre-existing</span>
<span class="co"> * payload in the destination&#39;s buffer.</span>
<span class="co">*/</span>
pmix_status_t PMIx_Data_copy_payload(pmix_data_buffer_t *dest,
                                     pmix_data_buffer_t *src);</code></pre>
<p>These are thin wrappers around the internal PMIx convenience library functions to avoid exposing the internal object management system to the standard.</p>
<h2 id="protoype-implementation">Protoype Implementation</h2>
<p>Prototype implementation is available in the PMIx master repo in <a href="https://github.com/pmix/master/pull/379">Pull Request 379</a></p>
<h2 id="authors">Author(s)</h2>
<p>Ralph H. Castain<br />Intel, Inc.<br />Github: rhc54</p>
