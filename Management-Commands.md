## `mentions_pending`

`python manage.py mentions_pending`

Batch-process any incoming or outgoing webmentions.

You can ignore this if you use Celery.

Otherwise, uou will need to run this command regularly to allow webmentions to be sent and received. You may want to schedule it with `cron` or similar:

```cron
# Run every hour at 27 minutes past.
27 * * * * /path/to/python /path/to/project/manage.py mentions_pending
```