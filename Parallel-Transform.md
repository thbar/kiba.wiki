:warning: This documentation is in draft mode.

Kiba Pro `ParallelTransform` provides an easy way to process a group of rows at the same time using a pool of threads.

In its current state, it is intended to accelerate ETL transforms doing IO operations such as HTTP requests, by going multithreaded instead of single threaded.

__Currently tested against__: MRI Ruby 2.4-2.7. Not tested strictly speaking against JRuby and TruffleRuby, yet, but will likely work equally (if it does not, get in touch!).

__Requirements__:
* Add `concurrent-ruby` to your `Gemfile` (future implementations may or may not use `concurrent-ruby`).
* Kiba's `StreamingRunner` (the default in v3) must be enabled

## Typical use

```ruby
require 'kiba-pro/transforms/parallel_transform'

job = Kiba.parse do
  extend Kiba::Pro::Transforms::ParallelTransform::DSLExtension

  # SNIP

  parallel_transform(max_threads: 10) do |r|
    # this code will run in its own thread
    extra_data = get_extra_json_hash_from_http!(r.fetch(:extra_data_url))
    r.merge(extra_data: extra_data)
  end
  
  # SNIP
end
```

The `parallel_transform` call is actually a shortcut for:

```ruby
transform Kiba::Pro::Transforms::ParallelTransform,
  max_threads: 10,
  on_row: -> (r) { ... transform code ... }
```

The number of threads (defaulting to `10`) can be adjusted with the `max_threads: xx` option.

### How many threads should I use?

It is recommended to play with different values on your specific workloads and setups, before deciding what to use. The optimal value will vary largely!

For jobs which are running alone, as their own process (e.g. Rake tasks, cron jobs), you can push the envelope a bit further.

For jobs which are part of existing systems (e.g. a Sidekiq background job), you have to keep in mind that each ETL job will use N threads, and that other ETL jobs + regular Sidekiq jobs may run at the same time (see [this thread](https://github.com/mperham/sidekiq/issues/3892) for interesting notes). 

In addition to that, your optimal setting will vary depending on which version of Ruby you are using (MRI Ruby, JRuby, TruffleRuby).

As always: measure, measure, measure!

## Technical notes

### Processing

In its current form, the transform will buffer N rows (up to `concurrency`) then will trigger the processing using N threads. The current implementation relies on the default global thread pool created automatically by `concurrent-ruby`. Future versions of this component may let you override that to use a custom thread pool instead.

### Exception handling

At the moment, exceptions are handled differently if there is a single row leading to an exception vs more than one.

An exception in a given thread does not interrupt the processing for other rows in the same batch. The processing, though, is stopped at the end of the batch, if any row generated an exception.

If an exception is raised in a thread processing a single row (in a given batch), that exception will be caught then re-raised in the thread calling `Kiba.run`, once the processing for all rows is complete.

If more than one exception occur in the processing of a given batch, these exceptions will be caught in each thread, then wrapped into a `Concurrent::MultipleErrors` (see [doc](https://ruby-concurrency.github.io/concurrent-ruby/master/Concurrent/MultipleErrors.html)). That exception will be re-raised in the thread calling `Kiba.run`, once the processing for all rows is complete.

:warning: It must be noted that `Concurrent::MultipleErrors` could at some point contain a non-`StandardError` exception (such as `Exception`), depending on what you achieve. If you `rescue Concurrent::MultipleErrors`, it is currently your responsibility to check out each individual error and make sure to re-raise if such an exception is contained (see [Rescue StandardError, Not Exception](https://thoughtbot.com/blog/rescue-standarderror-not-exception)). Future versions of this component may improve that, but in the meantime be careful about that.

### Handling timeouts

### Handling process termination

### Working with Sidekiq

