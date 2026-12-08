.. _skipjack user guide:

Skipjack User Guide
===================

.. _Arch Portal: https://portal.arch.jhu.edu


.. contents::
   :local:
   :depth: 2



All Users
#########

**Welcome to Skipjack!**

.. admonition:: Skipjack Rollout Phase and Access Notice
   :class: warning

   At this time, all members of the Johns Hopkins academic community are invited to migrate or create an account on Skipjack!

   At this time we ask for patience from our non-DSAI users as we onboard teams
   in phases to ensure system stability.


.. _Schmidt (SSCI):

.. admonition:: Schmidt Sciences Users
   :class: warning

   Schmidt Sciences users should reach out to Schmidt Sciences rather than refer to the
   guides below.


Requirements
------------

+----------------------------+-------------------------------------------------------+
| Item                       | Notes                                                 |
+============================+=======================================================+
| JHED Login ID              | *or* Email (External collaborators only)              |
+----------------------------+-------------------------------------------------------+
| OTP Authenticator App      | Required for Multi-Factor Authentication (MFA)        |
+----------------------------+-------------------------------------------------------+
| SSH client                 | **macOS/Linux**: built-in                             |
|                            | **Windows**: *OpenSSH* or *PuTTY*                     |
+----------------------------+-------------------------------------------------------+

|
|

----

Create or Activate an Account
-----------------------------

Navigate to the Arch Portal at https://portal.arch.jhu.edu

.. image:: images/portal-landing.png

Select Affiliation and Use Case
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. _affiliation:

As a multi-architecture system with a diverse user base, Skipjack requires users to determine
their access method based on both their affiliation and their specific purpose. To find the
correct procedure, please refer to the table below.

+------------------+-----------+-----------------------+-------------+-----------------------------------------+-----------------------+
| Affiliation      | Class Use | Authentication Method | MFA         | Username Prefix                         | Email Domain          |
+==================+===========+=======================+=============+=========================================+=======================+
| JHED ID          | No        | `JHU SSO`_            | Use JHU SSO | N/A                                     | jh.edu, jhu.edu, etc. |
+------------------+-----------+-----------------------+-------------+-----------------------------------------+-----------------------+
| Schmidt Sciences | No        | `Schmidt (SSCI)`_     | OTP Code    | ``ssci-``                               | A non-JHU email\*     |
+------------------+-----------+-----------------------+-------------+-----------------------------------------+-----------------------+
| External User    | No        | `Local Account`_      | OTP Code    | ``ext-``                                | A non-JHU email\*     |
+------------------+-----------+-----------------------+-------------+-----------------------------------------+-----------------------+
| JHED ID          | Yes       | `Local Account`_      | OTP Code    | ``<class-prefix>-``, e.g. ``class123-`` | A non-JHU email\*     |
+------------------+-----------+-----------------------+-------------+-----------------------------------------+-----------------------+
| External User    | Yes       | `Local Account`_      | OTP Code    | ``<class-prefix>-``, e.g. ``class123-`` | A non-JHU email\*     |
+------------------+-----------+-----------------------+-------------+-----------------------------------------+-----------------------+

\*A **non-JHU email** refers to an email address outside the JHU domain, such as ``univ.edu``, ``gmail.com``, ``hotmail.com`` etc.

.. _JHU SSO:

Log in via JHED Login ID
^^^^^^^^^^^^^^^^^^^^^^^^

Click the **JHED Login ID** button and follow the prompts.

.. image:: images/jhed-login2.png

Users will be prompted with the JHED login sequence.

.. image:: images/jhed-login-msid.png

Upon first login, users will be asked to accept the Terms of Service.

.. _Local Account:

Log in via Local Account
^^^^^^^^^^^^^^^^^^^^^^^^

.. warning::

   This method is for **Schmidt Sciences, External and Class-Use users only**. JHU faculty, staff, and students
   should sign in with the JHED Login ID described above.

Schmidt Sciences users and external collaborators can create an account and log in with their email. This option
is not permitted for users with a JHED Login ID.


First Time Account Activation
"""""""""""""""""""""""""""""

Click the **Register** link, and fill out the information to create a new account.

.. image:: images/register2.png

.. admonition:: Username Prefixes

   | **Schmidt Sciences** users should prepend ``ssci-`` to their username.
   | **External** users should prepend ``ext-``
   | **Class** users should prepend their class code ``<class-code>-`` for example ``class123-``

.. image:: images/register-form.png

When complete, you will be returned to the login screen. Log in with
the credentials you just created.

Upon first login, users will be asked to accept the Terms of Service.


Set Up Multi-Factor Authentication
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

JHED-ID Users do not need to set up a separate One-Time Password (OTP)
authenticator app, but should use their JHED ID to log in after setting
up their account in the Arch Portal (see `Create or Activate an Account`_). Conversely,
non JHED-ID users must set up an OTP authenticator app to connect to Skipjack.
To set up an OTP authenticator app for your account, follow these steps:

1. Navigate to My Profile.

   Click the dropdown menu next to the user icon and select "My Profile."

   .. image:: images/2fa-myprofile.png

2. Under **Two-Factor Auth (2FA)**, click the "Set up 2FA" button.

   .. image:: images/2fa-setup.png

.. note:: 

   - **More than one 2FA codes can be set up, but only the first one will work for SSH conections. All will work for portal login.**

3. On the next screen, find the "Set up Authenticator application" link in
   the bottom right.

   Click the **Set up Authenticator application** link.

   .. image:: images/2fa-setup-link.png

4. On the Mobile Authenticator Setup page, follow the steps to set up a
   One-Time Password (OTP) device.

   .. image:: images/2fa-mobileauth.png

   **Install one of the following:**

   **Microsoft Authenticator**

   .. image:: images/appstore.svg
      :width: 15%
      :target: https://apps.apple.com/us/app/microsoft-authenticator/id983156458
      :alt: Download it on the App Store

   .. image:: images/playstore.svg
      :width: 15%
      :target: https://play.google.com/store/apps/details?id=com.azure.authenticator
      :alt: Get it on Google Play

   |

   **FreeOTP**

   .. image:: images/appstore.svg
      :width: 15%
      :target: https://apps.apple.com/us/app/freeotp-authenticator/id872559395
      :alt: Download it on the App Store

   .. image:: images/playstore.svg
      :width: 15%
      :target: https://play.google.com/store/apps/details?id=org.fedorahosted.freeotp
      :alt: Get it on Google Play

   |

   **Google Authenticator**

   .. image:: images/appstore.svg
      :width: 15%
      :target: https://apps.apple.com/us/app/google-authenticator/id388497605
      :alt: Download it on the App Store

   .. image:: images/playstore.svg
      :width: 15%
      :target: https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2
      :alt: Get it on Google Play

   |

   Using your chosen authenticator app, scan the barcode. Enter the 6-digit code in the
   box to confirm synchronization.

   Optionally, you can give the device a name for easier record-keeping.

   Click **Submit** before the 6-digit code expires to validate the setup.


|
|

----

Reset Password
--------------

JHED ID Users
^^^^^^^^^^^^^

JHED ID users should manage passwords through `my.jh.edu <https://my.jh.edu>`_.
You can reset your password by clicking the link in top right of the MyJHU webpage.


Schmidt Sciences and External Users
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

If you forgot your password and cannot log in to the ARCH Portal, you can
send yourself a password reset email.

.. warning::

   Users added as part of a class cannot reset their password using this method. Instead,
   please reach out to `arch@jhu.edu <mailto:arch@jhu.edu>`_.


1. From the login screen, click the "Forgot Password" link.

   .. image:: images/frgpw-link.png

2. Enter the email address you used to register your account.

   Click **Send Reset Email**.

   .. image:: images/frgpw-email.png

A confirmation screen will appear, indicating that a password reset email has been sent.

.. image:: images/frgpw-sent.png


|
|

----

Connect to the Skipjack Cluster
-------------------------------


**Schmidt Sciences Users** connect through ``login.schmidtsciences.jhu.edu``:

.. code-block:: bash

   ssh <YourUserID>@login.schmidtsciences.jhu.edu

**JHED ID and External Users** connect through ``login.arch.jhu.edu``, which places you on one of
Skipjack's three login nodes:

.. code-block:: bash

   ssh <YourUserID>@login.arch.jhu.edu

.. note::

   Multi-Factor Authentication is required to log in to Skipjack.



Select the process for connecting to the system based on your affiliation and purpose.

+------------------+-----------+-----------------------+----------------+-----------------------------------------+-----------------------+
| Affiliation      | Class Use | Authentication Method | MFA            | Username Prefix                         | Email Domain          |
+==================+===========+=======================+================+=========================================+=======================+
| JHED ID          | No        | JHU SSO               | `Use JHU SSO`_ | N/A                                     | jh.edu, jhu.edu, etc. |
+------------------+-----------+-----------------------+----------------+-----------------------------------------+-----------------------+
| Schmidt Sciences | No        | Schmidt (SSCI)        | `OTP Code`_    | ``ssci-``                               | A non-JHU email\*     |
+------------------+-----------+-----------------------+----------------+-----------------------------------------+-----------------------+
| External User    | No        | Local Account         | `OTP Code`_    | ``ext-``                                | A non-JHU email\*     |
+------------------+-----------+-----------------------+----------------+-----------------------------------------+-----------------------+
| JHED ID          | Yes       | Local Account         | `OTP Code`_    | ``<class-prefix>-``, e.g. ``class123-`` | A non-JHU email\*     |
+------------------+-----------+-----------------------+----------------+-----------------------------------------+-----------------------+
| External User    | Yes       | Local Account         | `OTP Code`_    | ``<class-prefix>-``, e.g. ``class123-`` | A non-JHU email\*     |
+------------------+-----------+-----------------------+----------------+-----------------------------------------+-----------------------+

\*A **non-JHU email** refers to an email address outside the JHU domain, such as ``univ.edu``, ``gmail.com``, ``hotmail.com`` etc.


.. _Use JHU SSO:

JHED ID Users
^^^^^^^^^^^^^

Users with JHED ID will be prompted to approve the login via web browser with JHU SSO. Follow the
provided hyperlink to review the request. After authenticating in the browser
return to the terminal command line and press ``Enter`` to proceed.


.. _OTP Code:

Schmidt Sciences, External and Class-Use Users
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

After entering your password, you will be prompted for
your OTP code (see `Set Up Multi-Factor Authentication`_ for more information).
Enter the code from your OTP app that corresponds to your Skipjack account.

.. note::

   If it is your first time connecting, you'll be asked to verify the host key.
   Once verified, type **yes** at the prompt, then enter your Skipjack password.

|
|

----

.. _data transfer with globus:

Data Transfer with Globus
-------------------------

We recommend using Globus to transfer large amounts of data to and from the Skipjack
cluster. Globus reliably manages transfers in the background, handling restarts
if interruptions occur.

The directions below explain how to transfer files from an external endpoint to
the Skipjack cluster scratch storage. Transferring files from Skipjack to an external endpoint
can be done by reversing the endpoints or changing the transfer direction.

.. _id-not-match:

.. admonition:: Transferring Data from Rockfish?
   :class: warning

   To access your Rockfish files through the Globus portal, **your Rockfish username must exactly match
   your JHED ID**.

   If they do not match, please take the following steps:

   1. Create a new Rockfish account that matches your JHED ID. (See, :ref:`Creating a User Account <creating-a-user-account>`.)

   2. Ask your PI to add your new username to the project. (See, :ref:`Adding Users <adding-users>`.)

   3. Contact us at arch@jhu.edu.
      We will make your files accessible so that you can copy them to your new user and complete the transfer.

   Please note: External users on Rockfish cannot access the Globus endpoint.


.. note::

   **Endpoints** can be other HPC systems registered on Globus, or personal computers and laptops set up
   with a `Globus Connect Personal Instance <https://www.globus.org/globus-connect-personal>`_.



1. Connect to Globus
^^^^^^^^^^^^^^^^^^^^

Using your web browser, navigate to `<https://www.globus.org>`_ and click **Log in**.

.. image:: images/globus-nav.png

2. Select an Organizational Login
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Select **Johns Hopkins** from the dropdown menu to log in as a JHED ID user.
Other users may want to select another organizational login.

.. image:: images/globus-jhu-login.png

3. Log in to Globus
^^^^^^^^^^^^^^^^^^^

Authenticate via the Johns Hopkins SSO using your JHED ID or other appropriate login.

.. image:: images/globus-jhu-id.png


4. Set the Source Endpoint Files
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

After logging in, select **File Manager** on the left. Use the search bar to find your
desired endpoint, then select the folders or files you wish to transfer.

.. image:: images/globus-endpt-file-sel.png

This example uses a publicly available test data set from ESNet.

Rockfish users migrating their data to Skipjack
"""""""""""""""""""""""""""""""""""""""""""""""

For Rockfish users migrating their data to Skipjack, search **Rockfish dtn** in the
collection search bar.

.. image:: images/globus-search-rf.png

Use either data transfer node (DTN) endpoint for the data transfer from Rockfish.

.. image:: images/globus-select-rf-end.png


.. note::

   You may need to authenticate the endpoint to grant Globus permission to access your files.

.. note::

   Access to Rockfish directories such as **scratch4**, **scratch16**, and **data** can be gained by
   following the symbolic links in your home directory:

   .. table::
      :align: center

      +---------------+---------------------+
      | Location      | Symlink Name        |
      +===============+=====================+
      | ``data``      | ``data-<PI Name>``  |
      +---------------+---------------------+
      | ``scratch4``  | ``scr4-<PI Name>``  |
      +---------------+---------------------+
      | ``scratch16`` | ``scr16-<PI Name>`` |
      +---------------+---------------------+

   where ``<PI Name>`` is the PI/Project name.

5. Set the Skipjack Destination Endpoint
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Click the two-panel icon in the top right of the **File Manager** to split the view.
In the new search bar on the second panel, search for **Skipjack**.

.. image:: images/globus-twopane.png

There are several Skipjack endpoints available. Select the endpoint that matches how you log in
(see `affiliation`_): the **JHED** endpoints are for users who log in with a JHED ID; the others are for local
(non-JHED) accounts.

   +----------------------------------+------------------------------------------------------------+
   | How you log in                   | Globus Endpoints                                           |
   +==================================+============================================================+
   | JHED ID                          | **Skipjack JHU JHED Homes**, **Skipjack JHU JHED Scratch** |
   +----------------------------------+------------------------------------------------------------+
   | Local account (external, class)  | **Skipjack JHU Homes**, **Skipjack JHU Scratch**           |
   +----------------------------------+------------------------------------------------------------+
   | Schmidt Sciences                 | **Skipjack JHU Homes**, **Skipjack SSCI Scratch**          |
   +----------------------------------+------------------------------------------------------------+

.. image:: images/globus-sj-endpts.png


Click the name hyperlink of the desired Skipjack endpoint to set it as your transfer destination.

.. note::

   **Project Storage** does not have its own endpoint. Select the **Homes** endpoint for your affiliation and
   open the ``projects_<PI>`` folder in your home directory; it links to your group's Project Storage directory.

|

**Authenticate to Allow Access**

Globus will ask for consent to access data on the Skipjack endpoint. At the prompt, click **Continue**.

.. image:: images/globus-consent-cont.png


Click the link to continue the authentication process. JHED ID users should not need to reauthenticate.

.. image:: images/globus-consent-link.png

**Allow Globus Web App**

Click **Allow** to allow the Globus Web App to manage your data on Skipjack.

.. image:: images/globus-consent-allow.png

For subsequent file transfers, your permission will be stored.

.. note::

   **Schmidt Sciences** and **External Users** will be prompted to enter their Skipjack username and password
   (the same SSH credentials used to `Connect to the Skipjack Cluster`_).

   .. image:: images/globus-consent-creds.png

|

After allowing access, you will return to the **File Manager** view. Confirm the endpoints,
target directories, and selected files before proceeding.

.. image:: images/globus-confirm.png

6. Start File Transfer
^^^^^^^^^^^^^^^^^^^^^^

To transfer files from the endpoint on the left panel, to the endpoint on the right panel, click
the **Start** button in the left panel with the right-pointing arrow.

.. image:: images/globus-start-transfer.png

.. note::

   You can transfer files in the opposite direction by selecting files on the right
   and clicking the **Start** button in the right panel with the left-pointing arrow.

|

You can monitor, manage and confirm transfer activity under the **Activity** tab.

.. image:: images/globus-activity.png

.. note::

   For more file transfer behavior options, click **Transfer & Sync Options** located in the middle column
   between the two **File Manager** panels.

|
|

----

Running VSCode on Skipjack
--------------------------

For details on responsibly running VSCode on the Skipjack cluster, please see
:doc:`vscode`.

|
|

----

Interactive Desktop with Open OnDemand
--------------------------------------

For details on launching interactive desktop apps and features with Open OnDemand, please see
:doc:`ood`.

|
|

----

Support
-------

For support, Schmidt Sciences users should email ssci@jh.edu.

All other users, please email `arch@jhu.edu <mailto:arch@jhu.edu>`_.

|
|

----





Principal Investigators
#######################

In the Skipjack Portal a Principal Investigator (PI) manages the
access they and their group have to the system. They can add or remove users, request new allocations,
renew expiring allocations, and report publication and grant data.
Because an active project and allocation assignment is required to access Skipjack,
users cannot log into the system until a PI or `Proxy Account Manager`_ adds them.

|
|

----

Request Account Upgrade to PI
-----------------------------

.. note::

   .. rst-class:: spaced

   - **This section is for Principal Investigators actively conducting research
     with Skipjack.**

   - **Requests are reviewed by staff.**
                                                                 
                                

When an account is upgraded from **User** to **PI**:

  - A default project is automatically created with limited compute allocation for testing purposes.
  - 1 TB of scratch storage is provisioned to the PI [#f1]_. This directory is for use across all the PI's current and future projects.

.. image:: images/pi-flowchart.png

.. [#f1] If your group needs more scratch space, email `arch@jhu.edu <mailto:arch@jhu.edu>`_ with a justification.
   For large amounts of data, request `Project Storage <Request Project Storage_>`_.

Steps for requesting account upgrade to PI
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

1. In the Arch Portal, click on the dropdown menu in the upper right next to the username and icon. Select
   **My Profile**.

   .. image:: images/pi-upgrade-myprof.png

2. Click on the grey **Upgrade Account** button.

   .. image:: images/pi-upgrade-upgrade-button.png

3. Select a department from the dropdown menu and click **Submit Upgrade Request**.
   If your department is not listed, please contact `arch@jhu.edu <mailto:arch@jhu.edu>`_
   to have it added.

   .. image:: images/pi-upgrade-department.png

4. Once the request is submitted, a confirmation banner will appear at the top of the page.

   .. image:: images/pi-upgrade-banner.png

When a request is made, a notification is sent to staff to review. Your request
will remain in the pending state until it is approved.

|
|

----

Add a Cost Center
-----------------

.. note:: 

   .. rst-class:: spaced

   - **Regarding Cost**
     
     **Moving to Skipjack does not trigger any immediate billing changes. Free compute access will remain available for now. Please be assured that there will be no billing without substantial prior communication, and there will never be any form of retroactive billing to users.**

   - **Only PIs can add a cost center.**


PIs who want to add additional projects and allocations can do so by following the steps below.

.. _flowchart of pi adding projects:

.. image:: images/pi-add-project-flowchart.png



Steps for adding a cost center
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


1. In the left navigation pane, select **Cost Centers**.

   .. image:: images/cost-center-nav.png

2. Fill out the required information and click "+ Add."

   .. image:: images/cost-center-info.png

   A confirmation banner will appear.

   .. image:: images/cost-center-conf.png

|
|

----


Create Additional Projects
--------------------------

.. note::

   .. rst-class:: spaced

   - PIs are automatically assigned a default project and allocation when their account status is upgraded from user to PI. **This section is for creating additional projects.**
                                                        
   - **Only PIs can create a project.**
                                                

Steps for creating a project
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Before starting, if you are creating a JHU-affiliated project, you need
to first create a Cost Center (see `Add a Cost Center`_ above).

1. In the left navigation pane, select Projects -> My Projects

   .. image:: images/sel-add-proj.png

   To start the process, click **+ Add a project**.

2. Fill in the required information.

   .. image:: images/new-proj-fill1.png

3. Click **Save** to submit the project.

   .. image:: images/new-proj-fill2.png

4. Once the new project is created, you will be prompted to review the project.

   Click the link to initiate the review.

   .. image:: images/review-proj.png

   Once your review is complete, check the acknowledgement box and click **Submit**.

   .. image:: images/review-proj-sub.png

Once complete, a "Project reviewed successfully" banner will appear.

.. image:: images/review-proj-success.png

At this point, the project needs to be reviewed and approved by a staff user before
an allocation can be requested.

|
|

----


Request a Project Compute Allocation
------------------------------------

.. note::

   .. rst-class:: spaced

   - **This section is for PIs with an approved project.**

   - **A compute allocation is required to run computational workloads on Skipjack. PIs must request and obtain approval for a compute allocation before requesting paid project storage.** 

Once a project is approved, a compute allocation for time on the cluster can be requested.

Steps for requesting compute allocation
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

1. From the Arch Portal home screen, navigate to the desired project.
   You can follow Projects -> My Projects. Then select the project from the table by clicking
   on the number hyperlink.

   .. image:: images/allow-nav-to-proj.png

2. Once on the Project page, scroll down and click **+ Request Resource Allocation**.

   .. image:: images/allow-scrolldown.png

   .. image:: images/allow-request-button.png

3. Fill out the required information and click **Submit**.

   .. image:: images/allow-form.png

A banner at the top of the page will confirm your request has been sent.

.. image:: images/allow-successbanner.png

|
|

----

.. _request project storage:

Request Project Storage
-----------------------

.. note::

   .. rst-class:: spaced

   - **This section is for PIs with an approved project.**

   - **Skipjack is a high-performance computing (HPC) environment, not a long-term storage service. Project Storage supports the data and workloads of computational work on the cluster.**

   - **A compute allocation is required for Project Storage. You may request the allocation first and the storage later, or both at the same time; storage is approved only after the allocation is approved. Storage-only projects, without a compute allocation, are not supported.**

Skipjack has two kinds of group storage for a PI:

- **Scratch (free):** when a user is upgraded to PI they get a scratch directory with a **1 TB** quota. If your
  group needs more scratch space, email `arch@jhu.edu <mailto:arch@jhu.edu>`_ with a justification.
- **Project Storage (paid):** space for when the group needs more than its scratch allocation, requested from the
  project page as a storage allocation (steps below). A valid IO is required. *It is not intended to be archival
  or backup storage.*

Both are associated with the PI, not with a project: a PI has one scratch directory and one **Project Storage**
directory, however many projects they have. Project members reach the Project Storage directory through the
``~/projects_<PI>`` link in their home directory, or directly at ``/projects/<PI>``.

Steps for requesting additional storage
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

1. From the Arch Portal home screen, navigate to the desired project.
   You can follow Projects -> My Projects. Then select the project from the table by clicking
   on the number hyperlink.

   .. image:: images/stor-nav-to-proj.png

2. Once on the Project page, scroll down and click **+ Request Storage Change**.

   .. image:: images/stor-scrolldown.png

   .. image:: images/stor-request-button.png

3. Select the desired amount of **Project Storage** and **Cache** in TB, and click **Submit Request**.

   .. image:: images/stor-form.png

   **Project Storage** refers to the **total** capacity being requested, in whole terabytes. It is one
   directory shared across all of the PI's projects.

   **Cache** refers to the SSD capacity that serves as a high-speed cache for the **Project Storage** directory.
   **Cache** allocations must be at least 1 TB, in whole-terabyte increments, and can't be larger than the
   **Project Storage** total. A PI's cache across all of their projects is limited to 10 TB; a request above that
   needs a justification and staff approval.

   **Project Storage** is provisioned as a Weka file system. Put simply, it functions like a hybrid
   drive: frequently accessed data is written to and read from the **Cache**, while less frequently
   accessed data resides on Dell ECS object storage. Because all data is routed through the **Cache**,
   choosing a cache size large enough to hold active working data for your jobs is recommended.
   However, many workflows can still maintain high performance with smaller **Cache** allocations.

   The diagram below provides a visual representation of how the **Cache** and object store work
   together to provide a single **Project Storage** filesystem accessible from the Skipjack nodes.

   .. image:: images/proj-storage-diag.png


   If you
   have questions or wish to discuss your specific requirements, please contact us at
   `arch@jhu.edu <mailto:arch@jhu.edu>`_.


A banner at the top of the page will confirm your request has been sent.

.. image:: images/stor-successbanner.png

Please note, **Project storage** requests are fulfilled by an external team and typically take 1–3
business days to provision.

|
|

----


Add Users to a Project or Allocation
------------------------------------

.. note::

   - **Only the PIs and the assigned proxy managers can add users.**


Steps for adding users to project
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

1. Navigate to the project.

   Select the project you wish to add users to by clicking on the name hyperlink.

   .. image:: images/add-user-sel-proj.png

2. Press the green **Add Users** button under Manage Project.

   .. image:: images/add-user-button.png

3. Enter the username in the Search String field.

   .. image:: images/add-user-search-add.png

   Click the green *Search* button to populate the found matches list.
   When the user is found, click the checkbox next to their username.
   Then click **Add Selected Users to Project** to add the user to the project.

The banner at the top will confirm the user has been added.

.. image:: images/add-user-conf.png


|
|

----

.. _proxy account manager:

.. _assign proxy account managers:

Assign Proxy Account Managers
-----------------------------

A Proxy Account Manager is an individual appointed by the project Principal Investigator (PI).
Users with this role can add or remove users from projects and resource allocations.

.. note::

   - **Only PIs can assign a user to manage a project they own.**

Steps for assigning proxy managers
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

1. From the project page locate the Users table.

2. Select the user whose role you want to change and click the person icon under **Actions**.

   .. image:: images/proj-user-role-action.png

3. On the Project User Detail page, select the Manager role from the dropdown menu.

   .. image:: images/proj-user-role-dropdown.png

4. Click the **Update** button and note the green banner at the top of the screen confirming the
change.

   .. image:: images/proj-user-role-confirm.png

|
|

----


.. _set gpu cap per user:

Set GPU Cap For A User  
----------------------

PIs now have the ability to set a GPU number limit per user and per allocation.

   .. image:: images/gpu-cap-ex1.png

If the student tries to submit more GPUs than the limit number being set, the job will be held in queue with **AssocGrpGRES**.

   .. image:: images/gpu-cap-ex2.png


|
|

----

.. _request and manage classes:

Request and Manage Classes
--------------------------

PIs can request a class in the Skipjack Portal, register students, assign Teaching Assistant (TA) Managers, and manage student registration.

Submit a New Class Request
^^^^^^^^^^^^^^^^^^^^^^^^^^

After logging into the `Arch Portal`_, navigate to **Projects → My Classes**.

1. Open **Projects**.
2. Select **My Classes**.
3. Click **+ Class Request**.
4. Complete the Class Request form.
5. Click **Submit Class Request**.

**Completing the Class Request Form**

.. only:: html

   .. video:: images/class-request-form.mp4
      :width: 1000
      :alt: Completing the class request form


**After submission, a new page displays the class information and its current status.**

.. image:: images/class-pending-review.png
   :alt: Class request pending review

.. note::

   **Pending Review:** Your class request is awaiting review by a member of the Research Computing team. The request must be approved before the class can be used.

Class Approval and Student Registration
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Once your class request is approved, return to **Projects → My Classes** and select your newly approved class.

.. image:: images/class-approved.png
   :alt: Approved class in the My Classes list

The class page opens and displays the class information and its registered students.

.. image:: images/class-details.png
   :alt: Class details page with registered students

**What happens to registered students?**

Each student receives an email at their registered external email address. The email contains a link to complete their registration.

.. image:: images/class-student-email.png
   :alt: Student registration email

.. important::

   **24-hour expiration:** The registration link expires after 24 hours. Students must use the link
   before it expires.

**Completing Student Registration**

Students must complete the following steps:

1. Open the registration link received by email.
2. Set a password.
3. Configure MFA authentication.
4. Accept the Terms of Service (ToS).

.. only:: html

   .. video:: images/class-student-registration.mp4
      :width: 800
      :alt: Completing student registration

.. only:: latex

   A video walkthrough of student registration is available in the online version of this guide.

.. important::

   Although the student account is activated when the class is approved, the student cannot access
   the cluster until registration is completed and the Terms of Service are accepted.

Add TA Managers
^^^^^^^^^^^^^^^

PIs can assign one or more Teaching Assistant (TA) Managers to help manage their class.

1. Open the class page.
2. Locate the **Who can manage this class** section.
3. Enter the JHED ID of the person you want to add.
4. Click **Add**.

.. image:: images/class-add-ta-managers.png
   :alt: Adding a TA Manager to a class

.. important::

   Only users with JHED accounts can be added as TA Managers. External accounts cannot be assigned
   this role.

Request Additional Students
^^^^^^^^^^^^^^^^^^^^^^^^^^^

PIs and TA Managers can request additional students for an existing class.

1. Open the class page.
2. Click **+ Request New Students**.
3. Enter the student information in the displayed text field, one student per line, using the
   following format:

   .. code-block:: text

      Full Name, JHED ID, External Email

   Example:

   .. code-block:: text

      John Doyle, jdoyl1, johndoyle.test@gmail.com
      Sarah Mitchell, smitch2, sarah.mitchell.test@gmail.com
      Michael Carter, mcarte3, michael.carter.test@gmail.com

   .. image:: images/class-request-students.png
      :alt: Request New Students form

4. Review the student information.
5. Click **Submit to Approval**.

A Research Computing team member will review your request.

.. note::

   If a request is denied, a justification explaining the reason for the denial will be provided.

Resend Student Registration Links
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

If a student loses their registration email or does not use the link within 24 hours, the PI or
TA Manager can request a new registration link.

1. Open the class page.
2. Locate the student list.
3. Select the student or students who need a new link.
4. Click **Resend Reset Link**.

.. image:: images/class-resend-link.png
   :alt: Resending a registration link to selected students

.. tip::

   **New registration email sent.** The selected students will receive a new registration email at
   their registered external email addresses.

|
|

----

Non-PI Users
############

After account activation, non-PI users must be added to a project *and* an allocation
by a PI or proxy account manager to gain system access.

.. image:: images/user-flowchart.png

|
|

----


Frequently Asked Questions
##########################

Please see :doc:`migration-to-skipjack` for frequently asked questions regarding the migration
to Skipjack
