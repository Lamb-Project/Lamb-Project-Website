---
title: "Install 0.9 or rehearse an upgrade"
description: "Run the native build on a clean host or verify a migration on a restored copy before changing a service."
translationKey: v09-installation
weight: 160
needs: "A host you administer and a place to run a separate test. For a running installation, start with a verified backup."
result: "The verification script reports the intended revision. You can open the sign-in page and recover the original service if needed."
---

This guide covers the [0.9 candidate at `d6c85bdf`](https://github.com/Lamb-Project/lamb/tree/d6c85bdf54a0f55811dae7ba26eebc3315758cd5). Creator, student chat and Supervised Assessment share one public address. You do not need a separate Open WebUI service. **Already running LAMB? Go to [Rehearse the upgrade](#upgrade) first.**

The service has three screens to check. Staff prepare assistants in **Creator**. Students open **Chat** or an assessment through the course. The knowledge base (KB) looks up passages for assistants. The library stores source material.

## Fresh local installation {#fresh}

Use Python 3.9 or later, Git, Bash and Docker Compose V2. In an empty working directory with a new Compose project, run the following. Choose a provider approved by your institution or defer that choice. Setup creates the root `.env`. Protect it and keep a backup.

```sh
git clone https://github.com/Lamb-Project/lamb.git lamb-09-pilot
cd lamb-09-pilot
git checkout --detach d6c85bdf54a0f55811dae7ba26eebc3315758cd5
bash scripts/setup.sh
bash scripts/deploy-native.sh --expected-revision "$(git rev-parse HEAD)"
bash scripts/verify-deployment.sh --expected-revision "$(git rev-parse HEAD)"
```

Open the configured address (default `http://localhost:9099`). Check the revision, the three web applications and the KB and Library services. For a class, follow the [HTTPS and proxy instructions](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/installation/native-09.md#https) with a hostname the LMS and users can reach. Apply the same project, environment and overlays when verifying.

## Rehearse the upgrade {#upgrade}

1. Read the [snapshot, conversion and rollback procedure](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/native-student-chat-upgrade.md). Record the running revision, configuration, volumes, registrations and counts. Stop writes for a consistent backup of both stores and uploaded files. Retain the old service and keys for recovery.
2. Verify and restore the snapshot in isolation. Keep the existing administrator address and configure `LAMB_ADMIN_EMAIL`, `LAMB_ADMIN_NAME` and `LAMB_ADMIN_PASSWORD`. Start the new version on the copy, verify it and stop the writer before importing. Run the chat converter in preview first. Review every held record and mapping.
3. Compare transcripts, attachments, permissions, submissions and grades. Try returning teachers and students on existing links. Rehearse a restore. Repeat the checks at the final cutoff and keep any later changes separately if you roll back.

[Set up the first organization](/en/guides/0.9/first-administration/) · [Choose an LMS link](/en/guides/0.9/lti/) · [Guide for 0.8](/en/guides/0.8/installation/)
