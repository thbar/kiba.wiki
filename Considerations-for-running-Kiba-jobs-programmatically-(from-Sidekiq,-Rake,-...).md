While the original way to use Kiba is to put your ETL jobs in an `.etl` file and call the `kiba` command line (see [[Running Kiba jobs from the command line]]), it's also possible to run them programmatically, as part of a [Sidekiq](https://sidekiq.org) background job, Rake task, etc.

When doing so, a few special considerations must be taken into account.