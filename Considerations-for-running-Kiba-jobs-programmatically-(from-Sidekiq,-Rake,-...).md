While the original way to use Kiba is to put your ETL jobs in an `.etl` file and call the `kiba` command line (see [[Running Kiba jobs from the command line]]), it's also possible to run them programmatically, as part of a [Sidekiq](https://sidekiq.org) background job, Rake task, etc.

To call a Kiba job programmatically, you can use the block form of its public API:

```ruby
job = Kiba.parse do
  source MySource
  transform MyFirstTransform
  transform { |r| r.merge(extra_field: 10) }
  destination MyDestination
end

Kiba.run(job)
```

When doing so, a few special considerations must be taken into account.