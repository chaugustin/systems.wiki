
# Which System to Use

Research Computing operates a number of different computing systems designed for the varying needs of Princeton faculty and students.  The system names in the descriptions below are links to more detailed configuration information.

**Nobel** and **Adroit** are production systems that are available to any Princeton user.  

**[Nobel](http://www.princeton.edu/researchcomputing/computational-hardware/nobel/)** is mainly used for course work and consists of a pair of large, multi-core servers.  It is a good choice for jobs that need more time or processing power than a personal laptop can provide.  For storage, it uses the OIT home file system (the H: drive). 

**[Adroit](http://www.princeton.edu/researchcomputing/computational-hardware/adroit/)** is a small cluster that is used for development, debugging and small production runs.  It works well for small parallel jobs and as a first step before moving work to one of the bigger clusters.  It has eight computing nodes with more total cores than Nobel, but parallelizing software is needed to use more than one node for a single job.  It has its own file system.

**[Mcmillan](http://www.princeton.edu/researchcomputing/computational-hardware/experimental-systems/mcmillan/)** is a small experimental cluster that provides access to GPUs for testing and software development. Larger numbers of GPU nodes are available on Tiger, but use of Tiger requires a proposal or faculty approval. Because McMillan is an experimental system, no files are ever backed up.  A lost file is gone forever.

Any Princeton user can get access to Nobel, Adroit or Macmillan by filling out an on-line registration form (<a href="http://www.princeton.edu/researchcomputing/computational-hardware/adroit/registration/" target="_blank">Adroit registration</a>, <a href="https://www.princeton.edu/researchcomputing/computational-hardware/nobel/registration/" target="_blank">Nobel registration</a>, <a href="https://www.princeton.edu/researchcomputing/computational-hardware/experimental-systems/mcmillan/registration/" target="_blank">Mcmillan registration</a>).

**[Della](http://www.princeton.edu/researchcomputing/computational-hardware/machine-2/)** and **[Tiger](http://www.princeton.edu/researchcomputing/computational-hardware/tiger/)** are large general purpose clusters with hundreds of nodes. Della performs well for most parallel processing jobs.  Tiger is used by the largest, most demanding parallel codes.  Getting access to either system requires a proposal or approval from a faculty member with an approved proposal.  Della and Tiger share the /tigress file system with Hecate, Orbital and Tigressdata.

**[Hecate](http://www.princeton.edu/researchcomputing/computational-hardware/machine-3/)** is a special purpose computer with a large number of available processors that share a huge memory.  Tasks that need more memory than is available on Della or Tiger may be candidates for Hecate.  Potential users should consult with Research Computing staff before submitting a proposal to use Hecate.

**[Orbital](http://www.princeton.edu/researchcomputing/computational-hardware/machine-5/)** is a large cluster dedicated mostly to Astrophysical Science and Physics.  Getting access requires a proposal and approval of the associated faculty.  Orbital is very near the end of its life.

**[Bd](http://www.princeton.edu/researchcomputing/computational-hardware/hadoop/)** (big data) is a special purpose cluster with a small number of very large nodes running the Hadoop software ecosystem. Getting access requires a proposal and approval of the associated faculty.  bd has its own file system.

**[Tigressdata](http://www.princeton.edu/researchcomputing/computational-hardware/tigressdata/)** is a single computer, with 20 processing cores and 512 G of RAM and two nVidia K20 GPUs that can access the /tigress file system.  The system is intended for developing, debugging, and testing codes, for small production jobs and for post-processing and remote visualization of data produced on the large clusters and stored in /tigress.
