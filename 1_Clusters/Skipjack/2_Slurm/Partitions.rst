Available Partitions
####################

Slurm divides resources into **partitions**, sometimes called **queues**. Each partition targets specific hardware or workloads.

.. list-table:: **Skipjack Partition Summary**
   :header-rows: 1
   :widths: 12 10 12 14 12 12 38

   * - **Partition**
     - **# Nodes**
     - **CPU cores / node**
     - **Memory / core (MB)**
     - **GPUs / node**
     - **Time limit (hh:mm:ss)**
     - **Key features**
   * - ``interactive_cpu``
     - 3
     - 216 (hyperthreads)
     - 2 000
     - (N/A)
     - 4:00:00
     - Intel Xeon Platinum 8480+ (56-core) dual-socket nodes
   * - ``interactive_gpu``
     - 2
     - 88
     - 2 000
     - 16 × A100 MIG ``3g.40gb`` slices (40 GB each)
     - 4:00:00
     - AMD EPYC 7443 (24-core); 8 × A100 80 GB per node, each split into 2 MIG slices
   * - ``agentic``
     - 3
     - 216 (hyperthreads)
     - 2 000
     - (N/A)
     - 7-00:00:00
     - Intel Xeon Platinum 8480+ (56-core) dual-socket nodes
   * - ``low``
     - 672
     - 48
     - 4 000
     - (N/A)
     - 72:00:00
     - Intel Xeon Gold 6248R (24-core) dual-socket nodes, 192 GB
   * - ``med``
     - 121
     - 108 (74 nodes) or 64 (47 nodes)
     - 4 000
     - (N/A)
     - 72:00:00
     - Intel Xeon Platinum 8480+ (56-core) or Intel Xeon Gold 6448Y (32-core) dual-socket nodes
   * - ``high``
     - 25
     - 128
     - 4 000
     - (N/A)
     - 72:00:00
     - Intel Xeon Platinum 8592+ (64-core) dual-socket nodes, 512 GB
   * - ``midmem``
     - 18
     - 48
     - 8 000
     - (N/A)
     - 72:00:00
     - Intel Xeon Cascade Lake (24-core) dual-socket nodes, 384 GB
   * - ``highmem``
     - 40
     - 48
     - 16 000
     - (N/A)
     - 72:00:00
     - Intel Xeon Cascade Lake (24-core) dual-socket nodes, 768 GB
   * - ``bigmem``
     - 12
     - 48
     - 34 000
     - (N/A)
     - 72:00:00
     - Intel Xeon Cascade Lake (24-core) dual-socket nodes, 1.5 TB
   * - ``cryosparc``
     - 4
     - 44
     - 4 000
     - (N/A)
     - No limit
     - Intel Xeon Gold 6248R (24-core) dual-socket nodes, 192 GB; only for CryoSPARC masters
   * - ``l40s``
     - 8
     - 124
     - 6 000
     - 8 × NVIDIA L40S 48 GB
     - 72:00:00
     - AMD EPYC 9534 (64-core) + high-mem L40S GPUs
   * - ``l40s_rf``
     - 4
     - 60
     - 16 000
     - 8 × NVIDIA L40S 48 GB
     - 72:00:00
     - 32-core dual-socket nodes, 1 TB
   * - ``a100``
     - 41
     - 88, 64 or 48 (by node type)
     - 4 000 default, 6 000 max
     - 8 × A100 80 GB, 4 × A100 80 GB, or 4 × A100 40 GB
     - 72:00:00
     - Three node types; choose one with ``--constraint`` (see :ref:`a100 <partition-a100>`)
   * - ``h100``
     - 32
     - 124
     - 12 000
     - 4 × NVIDIA H100 SXM 80 GB or 4 × NVIDIA H100 NVL 94 GB
     - 72:00:00
     - AMD EPYC 9534 (64-core) with half H100 SXM GPUs and other half H100 NVL GPUs
   * - ``h200``
     - 6
     - 124
     - 12 000
     - 4 × NVIDIA H200 NVL 141 GB
     - 72:00:00
     - AMD EPYC 9555 (64-core) with H200 GPUs
   * - ``b200``
     - 16
     - 124
     - 12 000
     - 8 × NVIDIA B200 180 GB
     - 72:00:00
     - Intel Xeon Platinum 8592+ (64-core) with B200 GPUs
   * - ``b300``
     - 17
     - 124
     - 12 000
     - 8 × NVIDIA B300 288 GB
     - 72:00:00
     - Intel Xeon 6767P (64-core) with B300 GPUs
   * - ``rtx6000``
     - 3
     - 124
     - 8 000
     - 2 nodes with 8 x NVIDIA RTX PRO 6000 96GB
       1 node with 4 x NVIDIA RTX PRO 6000 96GB
     - 72:00:00
     - Intel(R) Xeon(R) 6767P (64-core) with NVIDIA RTX PRO 6000 Blackwell GPUs


Partition Descriptions
------------------------

interactive_cpu
~~~~~~~~~~~~~~~

* **No GPUs** – ideal for CPU only jobs.

interactive_gpu
~~~~~~~~~~~~~~~

* **8 × NVIDIA A100 80 GB** per node, split into 16 MIG slices of 40 GB each (2 per GPU) - ideal for short GPU jobs and development.
* Request one slice with ``--partition=interactive_gpu --gres=gpu:3g.40gb:1``.

agentic
~~~~~~~

* **No GPUs** – ideal for development while using agentic AI tools.
* Agentic and IDE tools are not allowed on the login nodes; run them here instead. See :ref:`login-node-agents`.

low
~~~

* **No GPUs** – the largest CPU partition: 672 nodes with 48 usable cores and 4 GB per core. Good for
  many-node or many-job CPU work. Formerly Rockfish ``parallel``.

med
~~~

* **No GPUs** – general CPU partition for batch jobs.
* Two node types: 74 nodes with 108 usable cores (Platinum 8480+) and 47 nodes with 64 usable cores
  (Gold 6448Y). Jobs that need more than 64 cores on one node land on the larger nodes.

high
~~~~

* **No GPUs** – 128 usable cores and 4 GB per core (about 510 GB) per node, for jobs that need many cores on
  one node.

midmem, highmem, bigmem
~~~~~~~~~~~~~~~~~~~~~~~

* **No GPUs** – large-memory CPU nodes with 48 usable cores each.
* ``midmem``: 8 GB per core (about 385 GB per node). ``highmem``: 16 GB per core (about 770 GB per node).
  ``bigmem``: 34 GB per core (about 1.5 TB per node).
* Choose the smallest one that fits your job: memory is billed, and the larger nodes are fewer.

cryosparc
~~~~~~~~~

* **No GPUs** – set aside for the CryoSPARC master of each lab that ARCH has set up; it can't be used for other jobs.
* CryoSPARC's compute jobs run on the regular partitions. See :ref:`CryoSPARC on Skipjack <cryosparc tutorial>`.

l40s
~~~~

* **8 × L40S 48 GB** per node. Each GPU comes with 14 cores and 84 GB of memory by default.

l40s_rf
~~~~~~~

* **8 × L40S 48 GB** per node (the former Rockfish L40S nodes). Each GPU comes with 7 cores and 112 GB of
  memory by default.

.. _partition-a100:

a100
~~~~

The ``a100`` partition has three node types:

.. list-table::
   :header-rows: 1
   :widths: 10 28 12 14 36

   * - **Nodes**
     - **GPUs / node**
     - **Usable cores**
     - **Max memory per job**
     - **Select with**
   * - 13
     - 8 × A100 80 GB (SXM)
     - 88
     - about 530 GB
     - ``--constraint=a100_sxm``
   * - 10
     - 4 × A100 80 GB
     - 64
     - about 256 GB
     - ``--constraint=a100_80``
   * - 18
     - 4 × A100 40 GB
     - 48
     - about 192 GB
     - ``--constraint=a100_40``

* Without a constraint your job can run on any of them; Slurm fills the 40 GB nodes first.
* ``--constraint=<type>`` **requires** a type; ``--prefer=<type>`` asks for it but accepts any other.
* Each GPU comes with **10 cores and 40 GB of memory** (4 GB per core) by default. Ask for more with
  ``--mem-per-cpu`` (up to 6 GB per core) or ``--mem-per-gpu``, as long as it fits on the node type.

.. code-block:: bash

   #SBATCH --partition=a100
   #SBATCH --gres=gpu:a100:1
   #SBATCH --constraint=a100_80

h100
~~~~

* **4 × H100 SXM 80 GB** per node for gh101-gh116.
* **4 × H100 NVL 94 GB** per node for gh117-gh132.

For jobs where there is a preference for SXM or NVL, use the following slurm option: ``--prefer=h100_sxm`` or ``--prefer=h100_nvl`` respectively.

For jobs where there is a requirement for SXM or NVL, use the following slurm option: ``--constraint=h100_sxm`` or ``--constraint=h100_nvl`` respectively.

h200
~~~~

* **4 × NVIDIA H200 NVL 141 GB** per node.

b200
~~~~

* **8 × NVIDIA B200 180 GB** per node.

b300
~~~~

* **8 × NVIDIA B300 288 GB** per node.

rtx6000
~~~~~~~

* **8 x NVIDIA RTX PRO 6000 96GB** per node for gr101 and gr103.
* **4 x NVIDIA RTX PRO 6000 96GB** for gr102.

GPU core-billing ratios
-----------------------
Current values are placeholders.

Only request the GPUs you truly need—extra GPUs multiply your billed
core-hours and may increase queue time.

Viewing Partition Configuration
--------------------------------

You can view details about any partition with the `scontrol` command. This is helpful to check limits, available nodes, default memory settings, and which QoS values are allowed or denied.

- Use `scontrol show partition` without any arguments to see **all** partitions.
- To find which QoS values are allowed or blocked in a partition, look at `QoS=` and `DenyQos=`.

Example:

.. code-block:: console

   scontrol show partition=h100

Sample Output:

.. code-block:: console

   PartitionName=h100
      AllowGroups=ALL AllowAccounts=jhu DenyQos=class
      AllocNodes=ALL Default=NO QoS=N/A
      DefaultTime=12:00:00 DisableRootJobs=NO ExclusiveUser=NO ExclusiveTopo=NO GraceTime=0 Hidden=NO
      MaxNodes=UNLIMITED MaxTime=3-00:00:00 MinNodes=0 LLN=NO MaxCPUsPerNode=124 MaxCPUsPerSocket=UNLIMITED
      NodeSets=h100
      Nodes=gh[101-132]
      PriorityJobFactor=1 PriorityTier=5 RootOnly=NO ReqResv=NO OverSubscribe=YES:4
      OverTimeLimit=NONE PreemptMode=OFF
      State=UP TotalCPUs=4096 TotalNodes=32 SelectTypeParameters=NONE
      JobDefaults=DefCpuPerGPU=30
      DefMemPerCPU=12000 MaxMemPerCPU=12000
      TRES=cpu=3968,mem=49504000M,node=32,billing=256091,gres/gpu=128,gres/gpu:h100=128
      TRESBillingWeights=CPU=62.5,Mem=5.2973G,GRES/gpu=1876

Key Fields to Note
------------------

- **MaxTime**: The maximum wall-clock time allowed for jobs in this partition.
- **DefMemPerCPU**: The default memory available per core (can be overridden with `--mem` or `--mem-per-cpu`).
- **Nodes**: The physical nodes available for this partition.
- **OverSubscribe**: Indicates if jobs can share nodes.
- **DenyQos**: QOS values that are explicitly blocked from this partition.
- **TRES**: Total Resources (CPUs, memory, nodes) assigned to this partition.

Helpful Tips
-------------

- You can view the current load on each partition with:

  .. code-block:: console

    $ sinfo -s

    PARTITION       AVAIL  TIMELIMIT   NODES(A/I/O/T) NODELIST
    interactive_cpu    up    4:00:00          1/2/0/3 csr[048-050]
    agentic            up 7-00:00:00          2/1/0/3 csr[051-053]
    interactive_gpu    up    4:00:00          1/0/1/2 ga[129-130]
    low                up 3-00:00:00   200/442/30/672 ccl[001-672]
    med                up 3-00:00:00      114/1/6/121 csr[001-047,054-127]
    high               up 3-00:00:00        0/23/2/25 cer[001-025]
    midmem             up 3-00:00:00         4/9/5/18 mcl[001-018]
    highmem            up 3-00:00:00       15/24/1/40 hcl[001-040]
    bigmem             up 3-00:00:00         3/3/6/12 bcl[001-012]
    cryosparc          up   infinite          2/2/0/4 cryo[01-04]
    a100               up 3-00:00:00        37/0/4/41 ga[101-128,131-143]
    b200               up 3-00:00:00        12/4/0/16 gb[201-216]
    b300               up 3-00:00:00        16/0/1/17 gb[301-317]
    h100               up 3-00:00:00        30/0/2/32 gh[101-132]
    h200               up 3-00:00:00          5/0/1/6 gh[201-206]
    rtx6000            up 3-00:00:00          3/0/0/3 gr[101-103]
    l40s               up 3-00:00:00          7/0/1/8 gl[105-112]
    l40s_rf            up 3-00:00:00          1/3/0/4 gl[101-104]

  This provides a summary view of each partition’s usage and availability.

- To see the list of available partitions and their state:

  .. code-block:: console

     sinfo -o "%P %.5D %.10t %.10l %.6c %.10m"

  This will output:
  
  - Partition name
  - Node count
  - State (idle/alloc/mix)
  - Max time
  - CPUs per node
  - Memory

Partition Best Practices
-------------------------

- Use `\-\-partition=` to explicitly request a partition in your batch script.
- Avoid defaulting to GPU partitions unless required — this helps ensure fair usage.
- Read memory policies carefully (e.g. memory per core).
- Always pair GPU partitions with the appropriate QOS and allocation account.
