Sending or receiving a webmention can take some time to complete so these processes are handled in tasks which run separately from your main server process.

These tasks may be handled by Celery (recommended), or by running the [`pending_mentions`](./Management-Commands.md) management command.

TODO