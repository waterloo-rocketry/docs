Minerva Developer Guide
=======================

.. note::

   This guide is based on the original Minerva documentation in Google Docs:

   - `Minerva Developer Reference <https://docs.google.com/document/d/1vz9b3J8ghjsyqJtUuTTT1KHH7F9GhhCrGC5Nmy-X3rQ>`__
   - `Developer Onboarding <https://docs.google.com/document/d/1otYHtmFHzkN8g7089EGQpxi9-7C_iKFhDt2L2tuwxHs>`__

This document is for **developers** who want to hack on the *minerva‑rewrite* Slackbot.  It combines the *Developer Onboarding* and *Developer Reference* PDFs.

.. contents:: Table of Contents
   :depth: 2
   :local:

1. Getting Access
-----------------

Development Slack Workspace
^^^^^^^^^^^^^^^^^^^^^^^^^^^

* URL : ``https://waterloorocketrydev.slack.com``
* Join via the *Development Slack Invite* pinned in **#software** or by DMing a contributor.
* Messages older than **90 days** disappear due to free tier.

Development Google Calendar
^^^^^^^^^^^^^^^^^^^^^^^^^^^

* Calendar ID: ``uwaterloo.rocketry.dev@gmail.com``.
* Request *“Make changes to events”* permission from the Software Lead.
* When Minerva uses a service account (see :ref:`minerva-google-credentials`), it reads the calendar set in
  ``MINERVA_GOOGLE_CALENDAR_ID`` instead. That calendar must be shared with the service account's email.

Oracle Cloud Instance
^^^^^^^^^^^^^^^^^^^^^

* Shape **VM.Standard.A1.Flex** - 4 vCPU, 24 GiB RAM .
* Public IP: ``129.153.48.52``.
* Runs two **PM2** apps: ``minerva`` (prod) and ``minerva-dev`` (dev).
* To grant access, add the developer's SSH public key to ``~/.ssh/authorized_keys``.

Slack Apps
^^^^^^^^^^

* **minerva** - production, **minerva-dev** - development.
* Add collaborators via *Settings → Collaborators*; production access only for trusted devs.

Optional Development Google Account
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Credentials for ``uwaterloo.rocketry.dev@gmail.com`` are available in **#accounts** (ask lead).


2. Local Setup
--------------

Clone and bootstrap :

::

   git clone https://github.com/waterloo-rocketry/minerva-rewrite
   cd minerva-rewrite
   # Install Node ≥ 18 LTS and Yarn or pnpm
   cp .env.example .env  # fill with dev secrets (see below)
   yarn install
   yarn start            # run locally


3. Deployment Workflow
----------------------

Overview
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

* GitHub Actions builds → SSHes into Oracle VM → swaps artefact.
* Branch **development** → auto-deploys to dev workspace.
* Branch **main** → auto-deploys to production after PR merge.

Local Testing 
^^^^^^^^^^^^^

Run ``yarn start`` locally.  Avoid port clashes with the dev bot in Oracle Cloud; ensure your local ``.env`` uses dev tokens.

Deploy to Development
^^^^^^^^^^^^^^^^^^^^^

Force-push to **development** *or* execute::

   yarn deploy-dev

Deploy to Production
^^^^^^^^^^^^^^^^^^^^

Merge PR → Actions run tests → deployment to prod Slack.

Viewing Logs
^^^^^^^^^^^^

::

   ssh ubuntu@129.153.48.52
   pm2 list
   pm2 logs minerva        # production
   pm2 logs minerva-dev    # development


.. _minerva-google-credentials:

4. Google Credentials
---------------------

Minerva uses Google for two jobs: it reads and edits calendar events, and it creates Google Meet links.
Each job has its own credential. Both come from one Google Cloud service account and its JSON key.

Calendar
^^^^^^^^

* If ``MINERVA_GOOGLE_SERVICE_ACCOUNT`` is set, the service account accesses the calendar **as itself**.
  It does not use domain-wide delegation, so a leaked key cannot act as a team member.
* The scope is ``calendar.events``. Minerva needs to edit events because it saves its own Meet link on them.
* Share the calendar with the service account's email and give it *“Make changes to events”*.
* ``MINERVA_GOOGLE_CALENDAR_ID`` is required with a service account. A service account's ``primary``
  calendar is its own empty calendar, so Minerva stops at startup if the ID is missing.
* If ``MINERVA_GOOGLE_SERVICE_ACCOUNT`` is unset or empty, Minerva uses the OAuth refresh token
  (``GOOGLE_ACCOUNT_*``) as before, and the calendar ID defaults to ``primary``.

Google Meet
^^^^^^^^^^^

* Google Meet accepts only user credentials. The service account therefore acts as the Workspace user in
  ``MINERVA_GOOGLE_IMPERSONATED_USER`` through **domain-wide delegation**. That user owns the meetings.
* The only delegated scope is ``meetings.space.created``. Add it to the service account's grant in the
  Google Workspace admin console (*Security → API controls → Domain-wide delegation*).
* Set both ``MINERVA_GOOGLE_SERVICE_ACCOUNT`` and ``MINERVA_GOOGLE_IMPERSONATED_USER``, or neither.
  If only one is set, Minerva stops at startup. If neither is set, Minerva does not create Meet links and
  uses the generated ``meet.waterloorocketry.com`` link instead.
* Meetings are created with open access, so anyone with the link can join without knocking.
  Workspace admin settings can still restrict this.
* Minerva calls the Meet REST API directly because the installed ``googleapis`` version has no Meet client.
  Moving to the typed client needs Node 22 or newer on CI and the servers.

How Minerva picks a meeting link
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

For each reminder, Minerva uses the first link it finds:

1. The link on line 2 of the event description.
2. The video link in Google Calendar's conference field (for example, a Meet or Zoom link added in Calendar).
3. The Meet link Minerva saved on the event earlier.

If none exists and Meet is configured, Minerva creates a Meet link and saves it in a **private extended
property** (``minervaMeetingLink``) on the event, then sends it. Saving it first means every reminder for that
event sends the same link. Minerva does not edit the description and does not email attendees
(``sendUpdates: none``). Some other rules apply:

* Minerva checks again on every reminder, so a link that a person adds later replaces Minerva's link.
* Cancelled events never get a new link, but they keep an existing one.
* If Minerva cannot create or save a link, it sends the reminder without a link and logs the error in
  **#minerva-log**.
* The ``location`` field is never used as a meeting link.

Enabling on an Environment
^^^^^^^^^^^^^^^^^^^^^^^^^^

1. Share the environment's calendar with the service account's email, with *“Make changes to events”*.
2. In the GitHub environment (``development`` or ``production``), add the secret
   ``MINERVA_GOOGLE_SERVICE_ACCOUNT`` as the minified, single-line JSON key. Add the variables
   ``MINERVA_GOOGLE_CALENDAR_ID`` and ``MINERVA_GOOGLE_IMPERSONATED_USER``.
3. Make sure the domain-wide delegation grant includes ``meetings.space.created``.

The deploy workflows write the key to ``.env`` with ``printf`` inside single quotes. This stops the shell and
dotenv from changing the quotes, ``#`` and ``\n`` characters in the JSON. Use single quotes in a local ``.env``
too. Error messages never include the key.

5. Environment Variables
------------------------

Both dev and prod use these variables.

.. list-table:: Environment Variables
   :header-rows: 1
   :widths: 25 75

   * - Variable
     - Where to Get / Notes
   * - ``MINERVA_GOOGLE_SERVICE_ACCOUNT``
     - JSON key of the Google Cloud service account, as one line in single quotes. GitHub secret.
       Optional; see :ref:`minerva-google-credentials`.
   * - ``MINERVA_GOOGLE_CALENDAR_ID``
     - The calendar to read. Required when ``MINERVA_GOOGLE_SERVICE_ACCOUNT`` is set. GitHub variable.
   * - ``MINERVA_GOOGLE_IMPERSONATED_USER``
     - The Workspace user that owns the Meet links, for example ``admin@waterloorocketry.com``.
       Set it together with ``MINERVA_GOOGLE_SERVICE_ACCOUNT`` to enable Meet links. GitHub variable.
   * - ``GOOGLE_ACCOUNT_CLIENT``  
       ``GOOGLE_ACCOUNT_SECRET``
     - Used only when ``MINERVA_GOOGLE_SERVICE_ACCOUNT`` is unset.  
       Google Cloud Console → *Credentials* of  
       • Production: *waterloorocketry-minerva* project.  
       • Dev: *rocketry-minerva* project.
   * - ``GOOGLE_ACCOUNT_TOKEN``
     - Generate new refresh token via Google OAuth  
       Playground; scope ``calendar.events``.
   * - ``GOOGLE_ACCOUNT_OAUTH_REDIRECT``
     - Typically ``https://developers.google.com/oauthplayground/``.
   * - ``SLACK_APP_TOKEN``  
       ``SLACK_OAUTH_TOKEN``  
       ``SLACK_SIGNING_SECRET``
     - Slack API → *Basic Information → App-Level Tokens*  
       Slack API → *OAuth & Permissions*   
       Slack API → *Basic Information → App Credentials*
   * - ``NODE_ENV``
     - ``production`` or ``development`` to toggle runtime  
       settings .
   * - ``DEPLOY_COMMIT_SHA``
     - Auto-injected by GitHub Actions at deploy.

6. SSH Quick Commands
---------------------

::

   # Restart dev bot safely
   pm2 restart minerva-dev

   # Tail last 200 lines
   pm2 logs minerva --lines 200

7. Onboarding Checklist
-----------------------

- Add dev to Development Slack.

- Grant *Make changes to events* on Dev Calendar.

- Add their SSH key to Oracle VM.

- Provide ``.env`` dev secrets (DM or scp from server).

- (Optional) Add as collaborator to **minerva-dev** Slack App.

