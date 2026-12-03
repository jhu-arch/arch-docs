.. _cryosparc tutorial:

CryoSPARC on Skipjack: lab guide
================================

.. contents::
   :local:
   :depth: 2

Online version: https://docs.arch.jhu.edu/en/latest/3_Tutorials/specialized/Tutorial_CryoSPARC.html

Each lab runs its own CryoSPARC: its own account, your database, your license, your project
directories. What is shared is the software: one image per CryoSPARC version in
``/apps/software/cryosparc/``. Everything below is done with one command, ``/apps/helpers/cryosparc.sh``.

.. _cryosparc-quick-start:

Quick start
###########

``<pi>`` is your PI's JHED. Your lab's CryoSPARC runs as the lab's CryoSPARC account,
``ext-<pi>-cryosparc``, and nobody in the lab acts as that account: ARCH runs the commands that need it
(install, start, stop, backup, update, settings). The lab works in CryoSPARC's web interface.

**Getting your lab's master (once):**

1. **ColdFront:** Projects → Create Project, abbreviation ``cryosparc``, with an IO Number; then **Request
   Resource Allocation** on it. Wait for ARCH to approve it.

2. **The lab manager** registers ``ext-<pi>-cryosparc`` at https://portal.arch.jhu.edu/user/jhu/register/,
   with a new e-mail outside the JHU domains, then adds it to the ``cryosparc`` project and its allocation
   (Project Detail → Add Users).

3. **Ticket** on the `helpdesk <https://helpdesk.arch.jhu.edu/tickets/submit/>`__: "I need software installed,
   or a module is missing or broken", asking for a CryoSPARC master (details in
   :ref:`Before you start <cryosparc-before-you-start>`). Never put the license ID in it.

   **Note: the lab's CryoSPARC on Project Storage (optional).** By default the lab's CryoSPARC
   directory (its database, its state and the default ``projects/``) is
   ``/scratch/<affiliation>/<pi>/cryosparc``. If your PI has Project Storage (WekaFS, ``/projects/<pi>``),
   the lab manager can put it there instead, before ARCH installs and only while
   ``/scratch/<affiliation>/<pi>/cryosparc`` does not exist yet:

   .. code-block:: bash

      mkdir /projects/<pi>/cryosparc
      ln -s /projects/<pi>/cryosparc /scratch/<affiliation>/<pi>/cryosparc

   Say so in the ticket: ARCH gives ``/projects/<pi>/cryosparc`` to the lab's account before it installs,
   because CryoSPARC must own its directory. The settings keep the ``/scratch`` path. VAST becomes an
   option the same way once it is available on Skipjack.

4. **License ID**, as yourself (no ``sudo``) on a login node: run ``config``, type your license ID at
   ``LICENSE_ID`` and press Enter at every other line, both ``Keep these ... settings?`` questions included,
   and say in the ticket that you did:

   .. code-block:: bash

      /apps/helpers/cryosparc.sh config     # saves ~/.cryosparc/<pi>.ini in your home, mode 600 (named after the lab, also when the manager runs it)

   ARCH reads the license from that file. Delete it once ARCH has installed your lab. If ``<pi>_cryosparc``
   has a spend cap, ``config`` also prints a note on ``MASTER_TIME`` and offers ``30-00:00:00``: Enter there too
   (:ref:`the note on MASTER_TIME <cryosparc-one-time-setup-done-by-arch>`).

5. ARCH installs the master and sends you the port, the host and the admin password (once).

**Every day:** the master is a Slurm job that keeps running. ARCH starts it, stops it, backs it up and
updates it: ask on a ticket. Anyone can see whether it runs:

.. code-block:: bash

   squeue -u ext-<pi>-cryosparc -n cryosparc-<pi>

**Open it** (everyone in the lab):

- **OnDemand:** Interactive Apps → CryoSPARC, pick your lab, Launch, then **Launch CryoSPARC**.

- **Or an SSH tunnel**, from your workstation: ``ssh -N -L <port>:<host>:<port> <you>@login01.arch.jhu.edu``
  (Schmidt Sciences labs: ``login01.schmidtsciences.jhu.edu``), then open ``http://localhost:<port>``.
  ``<host>`` is the master's node, the NODELIST of the ``squeue`` line above: it can change when the
  master's job starts again.

Log in with your CryoSPARC account (the lab's CryoSPARC admin creates them; see
:ref:`Lab members' accounts <cryosparc-lab-members-accounts>`). Run jobs on the lane ``slurm-<partition>``.

Moving from Rockfish: :ref:`Moving a lab from Rockfish <cryosparc-moving-a-lab-from-rockfish>`. Something fails:
:ref:`When something fails <cryosparc-when-something-fails>`.



|

|

----


.. _cryosparc-before-you-start:

Before you start
################

**ARCH creates your lab's master: you ask for it.** Nothing below works until ARCH has installed it
(see :ref:`One-time setup <cryosparc-one-time-setup-done-by-arch>`). To ask:

1. **Create a project in ColdFront first**, then request its allocation:

   1. Projects → Create Project, with **abbreviation** ``cryosparc`` (the PI creates it, or a manager on
      the PI's behalf), and an IO Number to pay for it. ARCH reviews and activates the project.

   2. On that project, **Request Resource Allocation** for the cluster. When ARCH approves it and a
      spending cap is set, Slurm gets the account ``<pi>_cryosparc`` (PI's username + the abbreviation).

   The master's job and your CryoSPARC jobs run under that account, so ARCH waits for the approval.

2. Open a ticket on the `ARCH helpdesk <https://helpdesk.arch.jhu.edu/tickets/submit/>`__, or e-mail
   ``Arch@jh.edu`` with the same content (Schmidt Sciences labs:
   `their helpdesk <https://helpdesk.schmidtsciences.jhu.edu/tickets/submit/>`__ or ``SSCI@jh.edu``). On the
   form, choose **"I need software installed, or a module is missing or broken"** under "What best
   describes your issue?" and fill in:

   +---------------------------+---------------------------------------------------------------------------------+
   | Field                     | What to write                                                                   |
   +===========================+=================================================================================+
   | What do you need?         | A CryoSPARC master for my lab                                                   |
   +---------------------------+---------------------------------------------------------------------------------+
   | Software name and version | CryoSPARC and the version (``/apps/helpers/cryosparc.sh versions`` lists the    |
   |                           | images), or "latest"                                                            |
   +---------------------------+---------------------------------------------------------------------------------+
   | Website or download link  | https://cryosparc.com                                                           |
   +---------------------------+---------------------------------------------------------------------------------+
   | License                   | academic license from Structura, held by your PI.                               |
   |                           | **Never the license ID itself** (step 3)                                        |
   +---------------------------+---------------------------------------------------------------------------------+
   | What will you use it for? | your project, in a sentence                                                     |
   +---------------------------+---------------------------------------------------------------------------------+
   | Who will use it?          | the PI, the lab manager, which of them is the lab's CryoSPARC admin (with their |
   |                           | e-mail: it becomes the admin's login, ``EMAIL``), and the members (JHED IDs)    |
   +---------------------------+---------------------------------------------------------------------------------+
   | Special requirements      | the GPU partition you need (e.g. ``a100``), where your projects and raw data    |
   |                           | live (they become ``PROJECT_DIRS``), and whether you are moving a lab from      |
   |                           | Rockfish (see                                                                   |
   |                           | :ref:`Moving a lab from Rockfish <cryosparc-moving-a-lab-from-rockfish>`)       |
   +---------------------------+---------------------------------------------------------------------------------+

   **The lab manager creates the lab's CryoSPARC account** (see
   :ref:`The lab's CryoSPARC account <cryosparc-the-labs-cryosparc-account>`) before the ticket, with the portal's
   external-collaborator form, https://portal.arch.jhu.edu/user/jhu/register/:

   +-----------------------+----------------------------------------------------------------------------------+
   | Field                 | What to write                                                                    |
   +=======================+==================================================================================+
   | Username              | ``ext-<pi>-cryosparc`` (your PI's JHED in place of ``<pi>``)                     |
   +-----------------------+----------------------------------------------------------------------------------+
   | First name, Last name | ``CryoSPARC``, your PI's last name                                               |
   +-----------------------+----------------------------------------------------------------------------------+
   | Email                 | a mailbox **outside the JHU domains**, new and for this account only (e.g.       |
   |                       | ``<lab>.cryosparc@gmail.com``), kept by the PI or the manager, never someone's   |
   |                       | own                                                                              |
   +-----------------------+----------------------------------------------------------------------------------+
   | Password              | a strong one, kept by the manager. Nobody logs in with it, and nobody in the lab |
   |                       | acts as the account: only ARCH does                                              |
   +-----------------------+----------------------------------------------------------------------------------+

   The account is the lab's, not a person's: keep ``CryoSPARC`` and the PI's last name as its name, and
   never the manager's own name or personal e-mail (the portal and Keycloak tie that address to this
   account only, and it stays with the lab when people leave).

   Then the PI or the manager adds it to the ``cryosparc`` project and its allocation (Project Detail →
   Add Users), like any member: until then the account stays inactive. In the ticket (still **"I need
   software installed, or a module is missing or broken"**), say that the account exists.

3. Give ARCH the license ID through a settings file in your own home, not the ticket. On a login node,
   as yourself (no ``sudo``), run ``/apps/helpers/cryosparc.sh config``, type the license ID at ``LICENSE_ID``
   and press Enter at every other line, both ``Keep these ... settings?`` questions included. It saves ``~/.cryosparc/<pi>.ini``, mode 600: ARCH reads the license
   there and types the rest of your lab's settings itself. Say in the ticket that you did, and delete
   that file once your lab is installed.

4. ARCH answers with your port and host, installs the master and sends you the admin password once.

You need:

- A CryoSPARC **license ID** for your lab (free for academic use, requested from Structura). CryoSPARC
  does not support one license ID on two running instances, so a lab moving from Rockfish needs a
  **second ID** for this cluster while its Rockfish master still runs (the rehearsal): request one more
  from Structura, like the first.

- Your PI's directory on ``/scratch`` for the install, the database and the SSD cache:
  ``/scratch/<affiliation>/<pi>/cryosparc`` by default. The lab is the PI's. If you are in several PIs'
  groups, name the lab when you run ``config``: ``CS_LAB=<pi> /apps/helpers/cryosparc.sh config``.

- Your lab's **Slurm account for CryoSPARC**, ``<pi>_cryosparc``: it comes from the ColdFront project
  with abbreviation ``cryosparc`` and its approved allocation (step 1 above). Jobs are charged to it.

- Your **port**, assigned by ARCH: CryoSPARC uses ``PORT`` to ``PORT+10``, one range per lab, below the
  kernel's ephemeral range (32768-60999, which CryoSPARC refuses). Ask ARCH if you do not have yours.

- The master's node: any node of the ``cryosparc`` partition (``cryo01`` to ``cryo04``), set aside for
  masters. Slurm picks it each time the master's job starts, so it can change after a restart; the job
  writes it into CryoSPARC's settings. The master runs as a Slurm job of the lab's CryoSPARC account
  (see :ref:`Every day <cryosparc-every-day>`), never on a login node.

.. _cryosparc-the-labs-cryosparc-account:

The lab's CryoSPARC account
---------------------------

Each lab has one cluster account for CryoSPARC, ``ext-<pi>-cryosparc``, created by the lab manager; ARCH
installs the lab's CryoSPARC under it. The master, its database and every job CryoSPARC submits run as this account, not as a person.

+-------------------------+----------------------------------------------------------------------------------+
| Why                     | The cluster limits GPUs **per user** (16 at a time, counted over all of that     |
|                         | user's jobs). On its own account the lab's CryoSPARC has those 16 to itself, so  |
|                         | the PI's and the manager's own jobs never compete with it. The limit of the      |
|                         | Slurm account ``<pi>_cryosparc`` (16 GPUs) still covers everything charged to    |
|                         | it, whoever submits                                                              |
+-------------------------+----------------------------------------------------------------------------------+
| Who creates it          | the lab manager, with the portal's registration form (see                        |
|                         | :ref:`Before you start <cryosparc-before-you-start>`); ARCH then locks its login |
|                         | shell                                                                            |
+-------------------------+----------------------------------------------------------------------------------+
| No login                | Its password exists only because the form requires one: the manager keeps it,    |
|                         | and nobody logs in as the account (it has no login shell, so no SSH session).    |
|                         | Nobody in the lab acts as it either (no ``sudo``): ARCH runs the commands that   |
|                         | need it (install, start, stop, backup, update, settings), on request             |
+-------------------------+----------------------------------------------------------------------------------+
| Files                   | It is a member of the PI's group: the lab's CryoSPARC tree (``DEST``, the        |
|                         | database, the projects) belongs to it, with the PI's group                       |
+-------------------------+----------------------------------------------------------------------------------+
| CryoSPARC admin         | ``EMAIL`` in the settings is the real e-mail of the PI or the manager: it is the |
|                         | CryoSPARC admin's login, not the account's                                       |
+-------------------------+----------------------------------------------------------------------------------+
| In Slurm and in billing | every CryoSPARC job shows the user ``ext-<pi>-cryosparc`` and is charged to      |
|                         | ``<pi>_cryosparc``. Who queued a job is a CryoSPARC record: the job's page in    |
|                         | the web interface (Slurm's job name ``cs_<P>_<J>`` points to it)                 |
+-------------------------+----------------------------------------------------------------------------------+

Where this guide says "the account the master runs as", it means this account: the ``cryosparc.sh``
commands below run as it, so ARCH runs them for you. A lab installed before these accounts existed runs
under the manager's or PI's own account until ARCH moves it; until then that person runs those commands
as themselves.

What ARCH assigns per lab looks like this. Apart from the first row (ARCH's own test lab), the names and
accounts are **examples only**, scientists from history: they are not labs, users or Slurm accounts of
this cluster. The ports show the scheme (one hundred apart), not who has which. Your own values come from
ARCH (``show`` prints them).

+---------------------+-------------------+-----------------------------+----------+
| PI                  | Manager           | Slurm account (``ACCOUNT``) | ``PORT`` |
+=====================+===================+=============================+==========+
| Skipjack lab (ARCH) | R.S. Jacomini     | ``sjadmin``                 | 25000    |
+---------------------+-------------------+-----------------------------+----------+
| Ada Lovelace        | Charles Babbage   | ``alovela1_cryosparc``      | 25100    |
+---------------------+-------------------+-----------------------------+----------+
| Grace Hopper        | Howard Aiken      | ``ghopper1_cryosparc``      | 25200    |
+---------------------+-------------------+-----------------------------+----------+
| Rosalind Franklin   | Raymond Gosling   | ``rfrankl1_cryosparc``      | 25300    |
+---------------------+-------------------+-----------------------------+----------+
| Dorothy Hodgkin     | Max Perutz        | ``dhodgki1_cryosparc``      | 25400    |
+---------------------+-------------------+-----------------------------+----------+
| Barbara McClintock  | Harriet Creighton | ``bmcclin1_cryosparc``      | 25500    |
+---------------------+-------------------+-----------------------------+----------+
| Chien-Shiung Wu     | Luke Yuan         | ``cwu1_cryosparc``          | 25600    |
+---------------------+-------------------+-----------------------------+----------+
| Lise Meitner        | Otto Frisch       | ``lmeitne1_cryosparc``      | 25700    |
+---------------------+-------------------+-----------------------------+----------+
| Emmy Noether        | Hermann Weyl      | ``enoethe1_cryosparc``      | 25800    |
+---------------------+-------------------+-----------------------------+----------+
| Katherine Johnson   | Dorothy Vaughan   | ``kjohnso1_cryosparc``      | 25900    |
+---------------------+-------------------+-----------------------------+----------+
| Mary Anning         | Henry De la Beche | ``mannin1_cryosparc``       | 26000    |
+---------------------+-------------------+-----------------------------+----------+



|

|

----


.. _cryosparc-one-time-setup-done-by-arch:

One-time setup (done by ARCH)
#############################

ARCH creates your lab's master under the lab's CryoSPARC account: it fills the settings
(``~/.cryosparc/<pi>.ini`` in that account's home), installs the version you agreed on and starts it as a
Slurm job of that account on the assigned host. You receive the admin
password once; change it in the web interface (see :ref:`Lab members' accounts <cryosparc-lab-members-accounts>`).
What ARCH needs from you: the license ID (through ``config`` in your own home, see
:ref:`Before you start <cryosparc-before-you-start>`), the project directories, the CryoSPARC admin's e-mail, and the
CryoSPARC version (``/apps/helpers/cryosparc.sh versions`` lists them). ARCH runs ``config`` and ``init`` (on a
compute node, as the lab's account).

Settings in that file (ARCH sends you what ``show`` prints for your lab; a setting changes on a ticket):

+--------------------------------------------------------------+----------------------------------------------------------------------------------+
| Setting                                                      | Value                                                                            |
+==============================================================+==================================================================================+
| ``MODE``                                                     | ``cluster`` (jobs run through Slurm). ``config`` does not ask it, nor            |
|                                                              | ``OVERLAY_MODE``; ``config --detailed`` asks every setting, one by one           |
+--------------------------------------------------------------+----------------------------------------------------------------------------------+
| ``DEST``, ``DBPATH``, ``SSDPATH``                            | under your PI's ``/scratch`` directory                                           |
+--------------------------------------------------------------+----------------------------------------------------------------------------------+
| ``PROJECT_DIRS``                                             | comma-separated directories your projects and data live in (for example          |
|                                                              | ``/projects/<pi>``, ``/scratch/<affiliation>/<pi>``), mounted as they are:       |
|                                                              | CryoSPARC sees ``DEST`` and these, nothing else of ``/scratch``, ``/projects``   |
|                                                              | or the home directories (see the note below). ``init`` creates the default       |
|                                                              | ``projects/`` under ``DEST``; any other directory is yours and must exist        |
|                                                              | (``config`` warns, the master's job does not start without it)                   |
+--------------------------------------------------------------+----------------------------------------------------------------------------------+
| ``RUN_USER``, ``TMP_DIR``                                    | the account the master runs as, which names the master's private ``/tmp``        |
|                                                              | (``TMP_DIR``, default ``/tmp/cryosparc-<pi>-<RUN_USER>``). ``RUN_USER`` defaults |
|                                                              | to the lab's CryoSPARC account (``ext-<pi>-cryosparc``) when it exists, else to  |
|                                                              | whoever runs ``config``. To change it, answer ``n`` at                           |
|                                                              | ``Keep these lane settings?`` (or run ``config --detailed``), type the account   |
|                                                              | at ``RUN_USER``, and ``-`` at ``TMP_DIR``, which ``config`` otherwise keeps      |
|                                                              | under the old name                                                               |
+--------------------------------------------------------------+----------------------------------------------------------------------------------+
| ``RUN_GROUP``                                                | your PI's group: ``init`` gives the lab's directory to it, results readable by   |
|                                                              | the lab, the database and state only by the account the master runs as           |
+--------------------------------------------------------------+----------------------------------------------------------------------------------+
| ``PORT``                                                     | the one ARCH assigned to your lab (below 32768)                                  |
+--------------------------------------------------------------+----------------------------------------------------------------------------------+
| ``MASTER_HOST``                                              | blank: the master's job runs on any node of ``MASTER_PARTITION`` and writes that |
|                                                              | node into CryoSPARC's settings each time it starts. Set (labs installed before   |
|                                                              | the partition): always that host. Never a login node                             |
+--------------------------------------------------------------+----------------------------------------------------------------------------------+
| ``MASTER_PARTITION``, ``MASTER_QOS``, ``MASTER_RESERVATION`` | how the master's own job reaches its nodes: set by ARCH when it installs your    |
|                                                              | lab; leave them as they are                                                      |
+--------------------------------------------------------------+----------------------------------------------------------------------------------+
| ``MASTER_CPUS``, ``MASTER_MEM``, ``MASTER_TIME``             | the master job's size (``4``, ``24G``) and time limit: ``UNLIMITED`` (the        |
|                                                              | default), it runs until it is stopped. Blank leaves the partition's              |
|                                                              | ``DefaultTime``, which on ``cryosparc`` is 12 hours. ``UNLIMITED`` needs         |
|                                                              | **No cap** on the allocation ``<pi>_cryosparc`` (see the note below)             |
+--------------------------------------------------------------+----------------------------------------------------------------------------------+
| ``LICENSE_ID``                                               | your lab's license                                                               |
+--------------------------------------------------------------+----------------------------------------------------------------------------------+
| ``ACCOUNT``, ``PARTITION``, ``RESERVATION``                  | ``<pi>_cryosparc``; GPU partition (e.g. ``a100``); blank, unless ARCH gives your |
|                                                              | lab a reservation for its jobs (a job in a reservation runs only on its nodes,   |
|                                                              | so it must hold nodes of ``PARTITION``)                                          |
+--------------------------------------------------------------+----------------------------------------------------------------------------------+
| ``CPU_PARTITION``                                            | ``med``: where CPU-only jobs (Import Movies, ...) run; GPU partitions refuse a   |
|                                                              | job that asks for no GPU. Blank: everything on ``PARTITION``                     |
+--------------------------------------------------------------+----------------------------------------------------------------------------------+
| ``ACCEPT_COST``                                              | ``yes`` when ``ACCOUNT`` is a paid allocation: the lane's jobs carry             |
|                                                              | ``--comment=accept_cost``, because a submit from CryoSPARC cannot answer the     |
|                                                              | cluster's ``[y/N]`` cost prompt                                                  |
+--------------------------------------------------------------+----------------------------------------------------------------------------------+
| ``SLURM_MODE``                                               | how CryoSPARC's master, inside its container, hands its jobs to Slurm. ``bind``  |
|                                                              | (use this): the node's own Slurm client (``sbatch``, ``squeue``, ``scancel``,    |
|                                                              | the munge socket and the cluster's settings) is mounted into the container by    |
|                                                              | ``/apps/helpers/slurm-apptainer.sh``, so the lane runs ``sbatch`` directly, as   |
|                                                              | the account the master runs as. ``ssh``: the lane runs                           |
|                                                              | ``ssh <SLURM_SUBMIT_HOST> sbatch ...`` instead, which needs an SSH key without a |
|                                                              | passphrase from the master's node to that host; it is for clusters whose nodes   |
|                                                              | cannot mount their Slurm client into a container, and a lab's                    |
|                                                              | ``ext-<pi>-cryosparc`` account (no login shell) cannot use it.                   |
|                                                              | ``SLURM_SUBMIT_HOST`` is read only with ``ssh``                                  |
+--------------------------------------------------------------+----------------------------------------------------------------------------------+
| ``EMAIL``, ``ADMIN_USER``                                    | the CryoSPARC admin login                                                        |
+--------------------------------------------------------------+----------------------------------------------------------------------------------+

**Note:** ``PROJECT_DIRS`` **must list every folder you want to see inside the master.** The master runs in a
container that mounts only ``DEST``, the home of the account it runs as, and the ``PROJECT_DIRS`` entries.
A folder that is not on the list does not exist for CryoSPARC, even though it exists on the node: the
web interface's file browser shows ``Error: Unable to retrieve files``, or only empty parent folders, and
a job reports ``No such file or directory``. Separate the folders with commas, without spaces, and keep
the entries already there:

.. code-block:: text

   PROJECT_DIRS=/scratch/<affiliation>/<pi>/cryosparc/projects,/projects/<pi>,/scratch/<affiliation>/<pi>

- The lab's account reaches each folder through your PI's group: raw data must be readable by it, and
  project folders writable. A subfolder that only its owner can read (mode 700) stays invisible.
- Absolute, real paths only, the same rule for ``DEST``, ``DBPATH`` and ``SSDPATH``: no relative path, no ``~``,
  no symbolic link (such as ``scratch_<pi>`` or ``projects_<pi>`` in a home). The bind mounts each path as
  written: inside the container a link whose target is not mounted is broken, and CryoSPARC records in
  its database the path it was given, so one folder reached through a link and through its real path is
  two different paths to it. ``readlink -f <path>`` prints the real one.
- A home directory works only if the lab's account can read it, and most homes are private.
- The mounts are fixed when the master starts: after a change, ARCH runs ``config``, then ``restart`` (the
  master), then ``lane`` (the jobs, which mount the same list).
- To check from the master's node: ``apptainer exec instance://cryosparc-<pi> ls -ld <folder>``.

**Note:** ``MASTER_TIME=UNLIMITED`` **needs No cap on** ``<pi>_cryosparc``\ **.** The cluster starts a job only if its
time limit x what it uses fits in what is left of its account's spend cap. With no time limit that never
fits, so on an allocation with a spend cap the master's job stays pending with ``AssocGrpBillingMinutes``
however little of the cap is used. The cap is the Spend Cap of the allocation ``<pi>_cryosparc`` (Allocation
Detail in the portal), not something of ``ext-<pi>-cryosparc``. Your lab picks one:

- **No cap** on ``<pi>_cryosparc`` and ``MASTER_TIME=UNLIMITED``: the master runs until it is stopped, and the
  account has no spending ceiling on the cluster, its GPU jobs included.
- **A cap** and a finite ``MASTER_TIME`` (e.g. ``30-00:00:00``): the master ends at that time and ARCH starts
  it again. It uses 33 SU an hour of that cap (about 23,760 SU in 30 days).

``config`` checks this: on an account with a spend cap it says so before the ``MASTER_*`` question and offers
``MASTER_TIME=30-00:00:00`` (Enter keeps it). ``start`` and ``restart`` refuse ``UNLIMITED`` there before they
stop or submit anything, and ``status`` explains a master's job that waits for this reason.

The ``.ini`` holds the license ID: it is mode 600, and the license ID never goes in a ticket.
``config`` asks every setting except ``PHASE``, ``CS_SIF`` and (once installed) ``VERSION``: those record what
is installed and only ``init``, ``update`` and ``migrate`` set them.



|

|

----


.. _cryosparc-every-day:

Every day
#########

The master runs as a Slurm job of the lab's account, on a node of the ``cryosparc`` partition, charged to
``ACCOUNT``, until it is stopped. It needs no daily start: it has no time limit of its own
(``MASTER_TIME=UNLIMITED``, on an allocation with No cap; with a spend cap it runs for the ``MASTER_TIME`` ARCH
set and is started again, see :ref:`the note on MASTER_TIME <cryosparc-one-time-setup-done-by-arch>`), comes back by itself after a node failure (possibly on another node: its address changes with
it), and ARCH brings it back after a maintenance (the
``cryosparc`` partition has no time limit). ARCH starts and stops it, as the lab's account;
ask on a ticket when you need it stopped, restarted or brought back. Everyone in the lab only opens it. To see
whether it runs, and since when:

.. code-block:: bash

   squeue -u ext-<pi>-cryosparc -n cryosparc-<pi>   # state R: running, on <host>; nothing: stopped

**Note: run** ``status``, ``passwd``, ``backup`` **and** ``lane`` **on the master's node.** They talk to CryoSPARC
through a socket on the node the master runs on. Log in to that node first, then run the command there:

.. code-block:: bash

   squeue -u <account> -n cryosparc-<pi> -h -o %N     # the master's node: <host>
   ssh <host>

``<account>`` is the account the master runs as (``ext-<pi>-cryosparc``, or a person's own account for an
older lab). Typed on a login node, they try to reach the master through Slurm and can stop with
``srun: error: ... DNS SRV lookup failed`` and ``srun: fatal: Could not establish a configuration source``.

The node lets you in only because the master's job runs there, and your session becomes part of that
job: it shares the job's CPUs and memory (run nothing heavy there), and it closes when the job ends.
So ``start`` and ``stop`` go on a login node, never from that session.

What ARCH runs for you, as the lab's account (for reference; ``start``, ``stop``, ``restart`` and ``open`` on a
login node, ``status`` on the master's node):

.. code-block:: bash

   /apps/helpers/cryosparc.sh start          # submits the master's job, waits for CryoSPARC
   /apps/helpers/cryosparc.sh status         # the master's job and CryoSPARC's own status
   /apps/helpers/cryosparc.sh stop           # clean stop: CryoSPARC stops its database, then the job ends
   /apps/helpers/cryosparc.sh restart        # stop, then start
   /apps/helpers/cryosparc.sh open           # how to reach the web interface from your workstation

A lab still installed under the manager's or PI's own account runs these itself, as that account; it can
also start the master from OnDemand, **Interactive Apps > CryoSPARC Master** (which runs as the person
logged in), or with ``sbatch $DEST/state/master.sbatch``. The job's log is
``$DEST/state/run/master-<job>.log``.

.. _cryosparc-the-masters-job-file:

The master's job file
---------------------

``$DEST/state/master.sbatch`` is the Slurm job that runs your master: ``sbatch`` takes it, and the
CryoSPARC Master app in OnDemand runs the same file with the same options. ``cryosparc.sh`` writes it
from your lab's settings (``init``, ``config``, ``start``, ``lane``, and any command that tells you to ``sbatch``
it while it does not exist yet), so a change goes through ``config`` (ARCH's, on a ticket): an edit by
hand is lost.

+---------------------------------------------+--------------------------------------------------------------------------------+
| In the file                                 | From the setting                                                               |
+=============================================+================================================================================+
| ``--job-name=cryosparc-<NAME>``             | ``NAME``; ``status`` and ``stop`` find the job by this name                    |
+---------------------------------------------+--------------------------------------------------------------------------------+
| ``--partition``, ``--nodelist``             | ``MASTER_PARTITION``; ``MASTER_HOST``, when set                                |
+---------------------------------------------+--------------------------------------------------------------------------------+
| ``--account``, ``--qos``, ``--reservation`` | ``ACCOUNT``; ``MASTER_QOS`` and ``MASTER_RESERVATION``, when set               |
+---------------------------------------------+--------------------------------------------------------------------------------+
| ``--cpus-per-task``, ``--mem``, ``--time``  | ``MASTER_CPUS``, ``MASTER_MEM``; ``MASTER_TIME``, when set (``UNLIMITED`` by   |
|                                             | default; blank leaves the partition's ``DefaultTime``)                         |
+---------------------------------------------+--------------------------------------------------------------------------------+
| ``--requeue``                               | always: after a node failure the job comes back (on any node of the partition; |
|                                             | on ``MASTER_HOST`` when set)                                                   |
+---------------------------------------------+--------------------------------------------------------------------------------+
| ``--comment=accept_cost``                   | ``ACCEPT_COST=yes``                                                            |
+---------------------------------------------+--------------------------------------------------------------------------------+
| ``--output``                                | ``$DEST/state/run/master-<job>.log``                                           |
+---------------------------------------------+--------------------------------------------------------------------------------+

Its last line runs ``cryosparc.sh master-job``, which starts CryoSPARC and holds the job until it is
stopped.

The web interface listens on ``http://<host>:PORT``, inside the cluster only, ``<host>`` being the node the
master's job runs on (``squeue -u ext-<pi>-cryosparc -n cryosparc-<pi> -h -o %N``). Two ways in, with that
node and the port ARCH sent you:

1. **SSH tunnel**, from your workstation: ``ssh -N -L PORT:<host>:PORT <user>@<login host>``, keep it
   running, then open ``http://localhost:PORT`` in your browser. The login host is
   ``login01.arch.jhu.edu`` (Schmidt Sciences labs: ``login01.schmidtsciences.jhu.edu``). If ssh
   answers ``channel open failed: administratively prohibited``, the login node refused the forward: use
   OnDemand, and tell ARCH the login host and port you used.

2. **OnDemand** (no ssh needed): **Interactive Apps > CryoSPARC**, pick your lab, **Launch**, then
   **Launch CryoSPARC** on the session card. Firefox opens on your lab's master (your usual OnDemand
   login, then your CryoSPARC login); closing Firefox ends the session.

Other lab members are added as CryoSPARC users by the lab's CryoSPARC admin, in the web interface (below).



|

|

----


.. _cryosparc-lab-members-accounts:

Lab members' accounts
#####################

The lab's CryoSPARC admin (the login ``EMAIL``, the PI or the manager) manages the lab's CryoSPARC logins
in the web interface: click your user name, then **Admin > User Management**. There you create a login
for each member (an e-mail, a username, a first password you give them), make another admin, and see
the reset tokens below. See CryoSPARC's
`user management guide <https://guide.cryosparc.com/setup-configuration-and-management/software-system-guides/tutorial-user-management>`__.

**A forgotten or first password.** CryoSPARC never e-mails a reset link or token:

1. On the login page, **Reset Password > I need a reset token**, with the login's e-mail.

2. The lab's CryoSPARC admin, logged in (another browser window for their own password), reads the
   token in **Admin > User Management** and passes it on.

3. On the login page, **Reset Password > I have a reset token**: the e-mail, the token and the new
   password.

Change the admin password ARCH sent you this way. If the lab has no working admin login left, ARCH
resets one from the command line (``cryosparcm user resetpassword``, inside the master's job, as the lab's
account): ask on a ticket.



|

|

----


.. _cryosparc-jobs:

Jobs
####

Jobs are submitted to Slurm by the lane ``init`` created (``$DEST/lanes/<partition>/``), charged to
``ACCOUNT``, as the account the master runs as, whichever CryoSPARC user queued them: jobs that ask for GPUs on ``PARTITION``, CPU-only jobs on ``CPU_PARTITION``
(and both in ``RESERVATION`` when set). In the job builder choose the lane named ``slurm-<partition>``.

``lane`` writes both lane files from your lab's settings, so a change goes through ``config`` and then
``lane``, both ARCH's (ask on a ticket); an edit made by hand in ``$DEST/lanes/`` is lost the next time
``lane`` runs. If a job fails at submit with a ``[BILLING] ... Proceed? [y/N]`` / ``Cancelled`` message, the
cluster is asking for a cost confirmation that a non-interactive submit cannot give: ask ARCH to set
``ACCEPT_COST=yes`` and rewrite the lane.
The lane in ``/apps/software/cryosparc/examples/lane-a100/`` is a reference for what ``lane`` writes.



|

|

----


.. _cryosparc-versions:

Versions
########

.. code-block:: bash

   /apps/helpers/cryosparc.sh versions          # images available (anyone can run it, as yourself)
   /apps/helpers/cryosparc.sh versions --remote # also what CryoSPARC has released

To move your lab to another version, ask ARCH: it takes a ``backup``, then runs ``update <version>`` as the
lab's account (stops the master's job, swaps the image, submits a new one, on the same host and port;
nothing else about your lab changes across versions). Forward only: the first start on a newer version
migrates your database, and an older version will not start on a migrated database.



|

|

----


.. _cryosparc-backup-and-restore:

Backup and restore
##################

``backup`` and ``restore`` run as the account the master runs under, so ARCH runs them for a lab on its
CryoSPARC account: ask on a ticket. (A lab installed under a person's own account runs them as that
account.) ``restore`` must be that account because mongod writes only a ``database/`` that belongs to it.

.. code-block:: bash

   /apps/helpers/cryosparc.sh backup            # database dump (.archive) into $DEST/backups, master running
   /apps/helpers/cryosparc.sh backup /scratch/.../somewhere   # any directory under DEST or a project dir
   /apps/helpers/cryosparc.sh stop
   /apps/helpers/cryosparc.sh restore /scratch/.../cryosparc_backup_....archive   # a short job in the cryosparc partition
   /apps/helpers/cryosparc.sh start

The backup is the database only. Your project directories are your data and are not copied; a
backup matches them as they were when it was taken, so do not restore one older than your projects.

The backup's destination is a directory under ``DEST`` or a ``PROJECT_DIRS`` entry: CryoSPARC writes
``cryosparc_backup_<date>.archive`` inside it. The same backup without ``cryosparc.sh``, as the account the
master runs under, on the master's node with the master running:

.. code-block:: bash

   I=instance://cryosparc-<pi> C=/opt/cryosparc/cryosparc_master/bin/cryosparcm   # the master's Apptainer instance, cryosparcm inside it
   D=<DEST>/backups/<name>                    # DEST as `show` prints it; the real path, not a link in a home (projects_<pi>/...)
   mkdir -p $D
   apptainer exec $I $C database backup -o $D  # $C is cryosparcm: do not repeat it
   ls -l $D                                    # cryosparc_backup_<date>.archive

``cryosparc.sh backup <dir>`` does the same, plus the ``mkdir``, the check that the directory is visible to the
master, and the step onto the master's node.

**The admin login after a restore.** The restore replaces the database's users. ``passwd`` resets one
fixed login: the one whose e-mail is ``EMAIL`` in the lab's settings, the admin created at install. A
database restored from another instance (Rockfish) has only that instance's logins, so ``passwd`` stops
with ``NotFoundException: User <e-mail> not found``. As the account the master runs under, on the master's
node with the master running:

.. code-block:: bash

   grep ^NAME= ~/.cryosparc/*.ini                        # the lab's NAME (the <pi> below)
   squeue -u $(id -un) -n cryosparc-<pi> -h -o %N        # the master's node: run the rest there
   I=instance://cryosparc-<pi> C=/opt/cryosparc/cryosparc_master/bin/cryosparcm   # the master's Apptainer instance, cryosparcm inside it
   apptainer exec $I $C user list                        # the restored logins, Admin column
   apptainer exec $I $C user resetpassword --email <an admin e-mail from the list>   # asks for the password

If the list has no admin that can be used, create a new one:

.. code-block:: bash

   apptainer exec $I $C user create --email <e-mail> --username <unused name> \
       --firstname <first> --lastname <last> --role admin

Without ``--password``, both commands prompt for the password, so it stays out of the shell history.
``I`` and ``C`` exist only in the shell that set them: in a new session, set them again. Then ``config`` sets
``EMAIL`` to that admin's e-mail, so ``passwd`` works again.



|

|

----


.. _cryosparc-moving-a-lab-from-rockfish:

Moving a lab from Rockfish
##########################

ARCH creates your lab here first (see :ref:`One-time setup <cryosparc-one-time-setup-done-by-arch>`) and plans the move
with you. Until the cut-over, Rockfish is only read: the rehearsal backup and the copies change nothing
there. At the cut-over you archive (or detach) your projects on Rockfish, which does change its database:
from then on the way back is to unarchive them there (or attach them again, with new project numbers).
Keep the Rockfish copy until you confirm the one here. Copying the data is yours, as yourself. What acts
on the lab's CryoSPARC (its settings, the database restore, the landing folders) is ARCH's: the lab's
CryoSPARC account owns the database, and nobody in the lab acts as it. A lab still installed under a
person's own account restores as that person.

.. _cryosparc-what-moves-and-how:

What moves, and how
-------------------

+-------------------------------------------------------------+-------------------------------------------------------------+----------------+
| What                                                        | How                                                         | Who            |
+=============================================================+=============================================================+================+
| CryoSPARC accounts, settings, and (when the rehearsal shows | a database backup on Rockfish, restored here; your Rockfish | ARCH, with you |
| it works) your projects as they are                         | login and password keep working                             |                |
+-------------------------------------------------------------+-------------------------------------------------------------+----------------+
| Project directories                                         | Globus, then one ``rsync`` pass for the links (below)       | you            |
+-------------------------------------------------------------+-------------------------------------------------------------+----------------+
| Raw data (movies, gain references)                          | Globus, to a directory under your ``PROJECT_DIRS``          | you            |
+-------------------------------------------------------------+-------------------------------------------------------------+----------------+

Files arrive owned by whoever transfers them, so your Rockfish user and group numbers do not matter.
The lab's CryoSPARC account has no login, so **you** (the PI or the manager) transfer as yourself, into
directories of your PI's group. ``DEST`` belongs to the lab's account and your group cannot write there:
ask ARCH, in the move's ticket, to create the landing folders ``$DEST/backups``, ``$DEST/rawdata`` and
``$DEST/projects/rockfish`` with group write (mode 2770). Then give the group write on what arrived, so
the master can work there:

.. code-block:: bash

   chmod -R g+rwX <sj-path>/<project>        # as yourself: you own the copied files

A lab whose master still runs under a person's own account transfers as that account instead.

.. _cryosparc-rsync-or-globus:

rsync or Globus
---------------

+-----------------------------+--------------------------------------------------------+----------------------------------------------------+
|                             | rsync                                                  | Globus                                             |
+=============================+========================================================+====================================================+
| Links left by Import Movies | ✅ kept                                                | ❌ skipped: the ``imported/`` folders arrive empty |
+-----------------------------+--------------------------------------------------------+----------------------------------------------------+
| Speed on terabytes          | one stream, through a login node                       | many streams, through the transfer nodes           |
+-----------------------------+--------------------------------------------------------+----------------------------------------------------+
| Interrupted                 | rerun it (``--partial``); keep the session open (tmux) | resumes on its own                                 |
+-----------------------------+--------------------------------------------------------+----------------------------------------------------+
| Checked                     | size and date                                          | checksum of every file                             |
+-----------------------------+--------------------------------------------------------+----------------------------------------------------+

So: Globus for the raw data and the bulk of the projects (tick "preserve source file modification times"),
then, for each project, one pass that brings the links:

Run it **on Rockfish**, pushing to this cluster (the way we tested), as yourself:

.. code-block:: bash

   ssh -fNM -S /tmp/sj-ctl <you>@<sj-login>      # one connection to Skipjack, reused by every rsync
   rsync -rlt --partial --info=progress2 -e "ssh -S /tmp/sj-ctl" \
       <rf-path>/<project>/ <you>@<sj-login>:<sj-path>/<project>/
   ssh -S /tmp/sj-ctl -O exit <sj-login>         # when done

``<sj-login>`` is ``login01.arch.jhu.edu`` (Schmidt Sciences labs: ``login01.schmidtsciences.jhu.edu``). ``-rlt`` keeps links and dates and leaves owner, group and
modes to this cluster. Each new connection asks for your password and code, and the login nodes limit how
many sessions you can open: that is why every ``rsync`` goes through the one connection.

.. _cryosparc-the-steps:

The steps
---------

1. **Decide where things go here.** The project folders and the raw data must sit under your lab's ``DEST``
   or a directory listed in ``PROJECT_DIRS`` (both in what ARCH sent you at install): the master sees
   nothing else. The simplest is the landing folders above, ``$DEST/projects/rockfish/<project>`` for the
   projects and ``$DEST/rawdata/`` for the raw data, both visible without any change. A directory elsewhere
   has to be added to ``PROJECT_DIRS`` by ARCH (``config``, then ``restart``): the container's mounts are fixed
   when the master starts.

2. **First copy, while you keep working on Rockfish:** raw data and projects with Globus; ARCH restores a
   rehearsal backup of your database here. The master here runs with your second license ID (see
   :ref:`You need <cryosparc-before-you-start>`), never the one Rockfish is using.

3. **Check the rehearsal** with ARCH: log in with your Rockfish account, open a finished job and its inputs,
   run a small CPU job and one GPU job.

4. **Cut-over day:** on Rockfish, archive (or, if ARCH says so, detach) your projects and stop working
   there; ARCH takes the final backup.

5. **Last sync:** Globus again (only what changed) and the ``rsync`` pass above.

6. ARCH restores the final backup here; you unarchive (or attach, see
   :ref:`Moving one project <cryosparc-moving-one-project-detach-and-attach>`) each project with its new path, then
   re-point its links to the raw data (``project-relink``, see :ref:`What to expect <cryosparc-what-to-expect>`; after
   the unarchive, not before), and check one job again.

7. **Stop using Rockfish** for CryoSPARC; keep the Rockfish copy until you are happy with this one.

Do not run the same lab on both clusters for long: the two instances would write different copies of
the same projects. Each one needs its own license ID.

.. _cryosparc-moving-one-project-detach-and-attach:

Moving one project (detach and attach)
--------------------------------------

The route we have tested, one project at a time. The project gets a new number here; its job numbers stay.

1. **On Rockfish, detach the project:** in the web interface, the project's Actions menu → **Detach**.
   Wait until it finishes: the project folder no longer has a ``cs.lock``.

2. **See where things go here:** ``DEST`` is in what ARCH sent you at install
   (``/scratch/<affiliation>/<pi>/cryosparc`` by default); set it in your shell (``DEST=<that path>``) for
   the commands below. Projects go to the landing folder ``$DEST/projects/rockfish/``, raw data to
   ``$DEST/rawdata/`` (ARCH creates both with group write, see :ref:`What moves, and how <cryosparc-what-moves-and-how>`).

3. **Copy the raw data** with Globus, keeping its folder layout under one directory
   (Rockfish ``<raw path>/...`` → ``$DEST/rawdata/...``).

4. **Copy the project folder:** Globus for the bulk, then the pass that brings the links, on Rockfish
   (with the connection of :ref:`rsync or Globus <cryosparc-rsync-or-globus>`; write the Skipjack ``DEST`` out in full):

   .. code-block:: bash

      rsync -rlt --partial --info=progress2 -e "ssh -S /tmp/sj-ctl" \
          <rf-path>/<project>/ <you>@<sj-login>:<DEST>/projects/rockfish/<project>/

5. **Give the group write**, as yourself (skip this for a lab under your own account):

   .. code-block:: bash

      chmod -R g+rwX $DEST/projects/rockfish/<project> $DEST/rawdata

6. **Attach here:** in the web interface, **Projects → Attach Project**, with the folder that holds
   ``project.json``. Note the new project number.

7. **Re-point the links to the raw data**, as yourself, after the attach. Read what the first command
   reports, then run it again with ``--yes``; at the end ``find`` prints nothing:

   .. code-block:: bash

      /apps/helpers/cryosparc.sh project-relink $DEST/projects/rockfish/<project> <rockfish raw path> $DEST/rawdata
      /apps/helpers/cryosparc.sh project-relink $DEST/projects/rockfish/<project> <rockfish raw path> $DEST/rawdata --yes
      find $DEST/projects/rockfish/<project> -xtype l

8. **Check it:** open a finished job and its inputs, then run one small CPU job and one GPU job.

.. _cryosparc-what-to-expect:

What to expect
--------------

- **Attached projects get a new number** (P3 on Rockfish can become P1 here); job numbers (J1, J2, ...)
  stay. Update notes or scripts that mention project numbers. Unarchived projects keep their number.

- **Deleted jobs stay hidden**, and jobs that were running when you stopped come back as not finished.

- Results and logs are kept, but a job whose inputs pointed at a Rockfish path cannot run again until those
  inputs resolve here. When the raw data's path changed, the links must be rewritten: ``find <project> -xtype l``
  lists the broken ones. Rewrite them for the whole project as yourself (you copied it, so
  the links are yours):

  .. code-block:: bash

     /apps/helpers/cryosparc.sh project-relink <sj-path>/<project> <rockfish raw path> <skipjack raw path>         # shows what it would change
     /apps/helpers/cryosparc.sh project-relink <sj-path>/<project> <rockfish raw path> <skipjack raw path> --yes   # changes it

  The project path is the folder with ``project.json``; the Rockfish path is the one the links show
  (without ``--yes`` it lists where the broken links point). Only the project's links change, never your data.
  Copy the raw data with the same folder layout under one directory, so one old path covers every link.

.. _cryosparc-if-attach-or-unarchive-fails:

If attach or unarchive fails
----------------------------

+--------------------------------------------------------------------------------+------------------------------------------------------------------------------+
| Message or symptom                                                             | Cause, fix                                                                   |
+================================================================================+==============================================================================+
| Attach refused, lock found                                                     | the project is still attached on Rockfish: detach it there first             |
+--------------------------------------------------------------------------------+------------------------------------------------------------------------------+
| Path rejected                                                                  | you gave the parent directory: give the project folder itself (the one with  |
|                                                                                | ``project.json``)                                                            |
+--------------------------------------------------------------------------------+------------------------------------------------------------------------------+
| The file picker shows nothing (ARCH sees "400" in ``$DEST/state/run/api.log``) | leading spaces in the path box: clear it and retype the path                 |
+--------------------------------------------------------------------------------+------------------------------------------------------------------------------+
| Path not found                                                                 | the directory is not under ``PROJECT_DIRS``: ask ARCH to add it (``config``, |
|                                                                                | then ``restart``)                                                            |
+--------------------------------------------------------------------------------+------------------------------------------------------------------------------+

References: CryoSPARC's guides on
`migrating an instance <https://guide.cryosparc.com/setup-configuration-and-management/software-system-guides/tutorial-migrating-your-cryosparc-instance>`__
and `data management <https://guide.cryosparc.com/setup-configuration-and-management/software-system-guides/guide-data-management-in-cryosparc-v4.0>`__
(detach, attach, archive), and the CryoSPARC forum thread
`moving the whole database and data to a new cluster <https://discuss.cryosparc.com/t/moving-the-whole-database-and-data-to-a-new-cluster/25534/6>`__.



|

|

----


.. _cryosparc-when-something-fails:

When something fails
####################

+-------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
| Symptom                                                                       | Cause, fix                                                                       |
+===============================================================================+==================================================================================+
| ``srun: error: ... DNS SRV lookup failed`` and                                | the command ran on a login node: run it on the master's node                     |
| ``srun: fatal: Could not establish a configuration source`` after ``status``, | (:ref:`Every day <cryosparc-every-day>`, the note)                               |
| ``passwd``, ``backup`` or ``lane``                                            |                                                                                  |
+-------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
| ``NotFoundException: User <e-mail> not found`` after ``passwd``               | the database was restored from another instance and has no login with the        |
|                                                                               | settings' ``EMAIL`` (:ref:`Backup and restore <cryosparc-backup-and-restore>`,   |
|                                                                               | the admin login after a restore)                                                 |
+-------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
| ``'<command>' is not yours to run``                                           | your lab runs as ``ext-<pi>-cryosparc``, so ``cryosparc.sh`` runs only           |
|                                                                               | ``config``, ``show``, ``versions`` and ``project-relink`` for you: ask ARCH on a |
|                                                                               | ticket; passwords change in the web interface                                    |
|                                                                               | (:ref:`Lab members' accounts <cryosparc-lab-members-accounts>`)                  |
+-------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
| ``Account 'X' is not available for user ...`` at submit                       | ``ACCOUNT`` is not a Slurm account the lab's account belongs to: open a ticket   |
|                                                                               | (ARCH fixes it with ``config``, then ``lane``)                                   |
+-------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
| The master's job stays pending                                                | ``squeue -u ext-<pi>-cryosparc`` (or ``--me``, for a lab under your own account) |
|                                                                               | shows the reason; its host is busy or down: open a ticket                        |
+-------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
| The master's job pending with ``AssocGrpBillingMinutes``, time limit          | ``<pi>_cryosparc`` has a spend cap: No cap on the allocation, or a finite        |
| ``UNLIMITED``                                                                 | ``MASTER_TIME``                                                                  |
|                                                                               | (:ref:`the note on MASTER_TIME <cryosparc-one-time-setup-done-by-arch>`); open a |
|                                                                               | ticket                                                                           |
+-------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
| OnDemand session shows "nothing answers" or a connection error                | the master is stopped (``squeue -u ext-<pi>-cryosparc -n cryosparc-<pi>`` prints |
|                                                                               | nothing): open a ticket for ARCH to start it, then reload the page in Firefox    |
+-------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
| Your lab is not in the OnDemand list                                          | ARCH adds it: open a ticket                                                      |
+-------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
| SSH tunnel: ``channel open failed: administratively prohibited``              | the login node refused the forward: use OnDemand, and tell ARCH the login host   |
|                                                                               | and port you used                                                                |
+-------------------------------------------------------------------------------+----------------------------------------------------------------------------------+
| Logs                                                                          | the master job's log ``$DEST/state/run/master-<job>.log`` and CryoSPARC's        |
|                                                                               | service logs under ``$DEST/state/run/`` are readable only by the lab's account:  |
|                                                                               | ARCH reads them, open a ticket                                                   |
+-------------------------------------------------------------------------------+----------------------------------------------------------------------------------+

What ARCH sees when it runs ``cryosparc.sh`` as the lab's account (``Invalid qos specification``,
``ports in use``, ``SLURM_MODE=bind needs the host Slurm client``) is ARCH's to fix. Anything else: open a ticket
with ARCH.
