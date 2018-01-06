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

### Avoid calling `require` inside Kiba.parse

It is recommended not to call `require` inside the `Kiba.parse` block, especially in multithreaded environments.

(TODO - provide more explanation)

### You can pass variables to the block

It is very common, and definitely allowed, to leverage parameters (such as filenames) or instances (such as Sequel connections) in order to leverage them from the job definition.

For instance, this is a common pattern of use:

```ruby
require 'kiba-pro/destinations/sql_upsert'

module ETL
  module SyncPartners
    module_function

    def setup(source_file, sequel_connection, logger)
      Kiba.parse do
        pre_process do
          logger.info "Starting processing for file #{source_file}"
        end

        source CSVSource, 
          filename: source_file,
          csv_options: { headers: true, col_sep: ',' }

        # SNIP
        
        destination Kiba::Pro::Destination::SQLUpsert,
          table: :partners,
          unique_key: :crm_partner_id,
          database: sequel_connection
      end
    end
  end
end
```

(TODO: provide more explanations)

### Avoid re-use of the job instance

It is not recommended to re-use the output of `Kiba.parse` (variable `job` above) for multiple calls to `Kiba.run`, because you may end up sharing some form of state between runs unknowingly, which will cause unexpected results.

(TODO: provide more explanations)

### Handle resources properly

* Catch failures & close resources if needed

(TODO: provide more explanations)