This is meant for WST only, but instructions can be publicly visible

# Manual Run

_Note_: There is no point in running the cron if you just updated frontend or backend. They will update automatically, without running the cron, after the merge. You should use the cron in case of new statistics, new database function, new table, etc.

Sometimes it is necessary to trigger an additional run. We already have 1 run scheduled to run once a week, but if you added some stat, it can be necessary to make it available right away.

- Locate the [AWS lambda function](https://us-west-2.console.aws.amazon.com/lambda/home?region=us-west-2#/functions) responsible for triggering the statistics. It is the one with `statistics`, `cron`, and `prod` in the name.
- Go into `test`
- Submit a new event with the following configuration

      {
        "job_name": "statistics-cron",
        "job_definition": "statistics-cron-job-definition",
        "job_queue": "statistics-cron-job-queue"
      }

This lambda is configured in our IAC project.