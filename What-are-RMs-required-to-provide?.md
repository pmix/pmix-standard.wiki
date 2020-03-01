Launching a new job can be accomplished much more scalably if the host resource manager provides each application process with a set of information required for initial wireup support. This includes:

<h4>Application-level Information</h4>
<ul>
    <li>JobID: unique namespace assigned to identify processes belonging to this job</li>
    <li>Offset: starting global rank of this job. Rarely used, but may be of greater interest in the future.</li>
    <li>Universe size: number of slots allocated to this session</li>
    <li>Job size: number of processes in this specific application</li>
    <li>Local size: number of processes in this application on this node</li>
    <li>Node size: Total number of application processes (spanning all namespaces) on this node</li>
    <li>Max procs: largest number of allowed processes for this application</li>
    <li>ClusterID: string identifier/name of the cluster the job is running on - used when connecting jobs on different clusters</li>
</ul>

<h4>Mapping Information</h4>
<ul>
    <li>List of nodes hosting processes in this job. Typically expressed as a regular expression. For convenience, PMIx provides the PMIx_generate_regex function that will generate a regular expression for this purpose when given an array of node names. Clients can subsequently obtain information from the client library (which will parse the regular expression) using the PMIx_Resolve_nodes function.</li>

    <li>Map of process ranks to nodes. Typically expressed as a regular expression. For convenience, PMIx provides the PMIx_generate_ppn function that will generate the regular expression when given an array of process ranks. Clients can subsequently obtain information from the client library (which will parse the regular expression) using the PMIx_Resolve_peers function</li>
</ul>

<h4>Node-level Information</h4>
<ul>
    <li>Node ID: integer identifier of this node</li>
    <li>Hostname: the name the resource manager is using for this host. Usually is just the output of the hostname command.</li>
    <li>Local peers: comma-delimited list of ranks from this application that share the local node</li>
    <li>Local cpusets: comma-delimited list of cpuset bindings for the local peers</li>
    <li>Local leader: rank of the lowest-ranked peer on this node</li>
    <li>Architecture - integer representation of the datatype architecture</li>
    <li>Node topology - the HWLOC topology of the local node</li>
    <li>Top-level temporary directory assigned to this allocated session on this node</li>
    <li>Temporary directory assigned to this namespace under the top-level session temporary directory</li>
</ul>

<h4>Peer-level Information</h4>
The following list of information should be provided for each peer in the application:
<ul>
    <li>Rank: an integer rank of the process within the application</li>
    <li>Appnum: the number of the application to which this process belongs, starting with zero. Specifically addresses multi-application jobs.</li>
    <li>Application leader: the lowest global rank of a peer in this specific application. Will always be zero except for multi-application jobs</li>
    <li>Global rank: integer rank of the process within the overall job. Will always equal the process' rank except in multi-application jobs</li>
    <li>Application rank: integer rank of the process within its own application</li>
    <li>Local rank: integer rank of the process amongst its peers on the node where it is executing</li>
    <li>Node rank: integer rank of the process across all processes on the node where it is executing</li>
    <li>Node ID: the integer identifier of the node where this process is executing</li>
    <li>URI: contact information for the process</li>
    <li>Cpuset: the cpuset this process to which this process is bound</li>
    <li>Spawned - a boolean flag indicating if this process was launched via a dynamic spawn request</li>
    <li>Temporary directory assigned to this process under the namespace temporary directory</li>
</ul>