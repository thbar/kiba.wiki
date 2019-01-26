Kiba is a lightweight ETL framework, making it easy to write reliable, concise, well-tested & maintainable data-processing code in Ruby. Read for more info:

## Kiba

* [[How do you define ETL jobs with Kiba?]]
* [[Running Kiba jobs from the command line]].
* [[Considerations for running Kiba jobs programmatically (from Sidekiq, Faktory, Rake, ...)]].
* [[Implementing ETL sources]].
* [[Implementing ETL transforms]].
* [[How to yield more than one output row per input row in a transform?]]
* [[Implementing ETL destinations]].
* [[Implementing pre and post-processors]].
* [[Can Kiba handle multiple sources and destinations?]]
* [[Can Kiba handle an "all-or-nothing" ETL operation?]]
* [[How to extend the Kiba DSL?]]

## Kiba Common

[Kiba Common](https://github.com/thbar/kiba-common) is an OSS companion gem to Kiba, bringing commonly used features to Kiba:

* [Enumerable Source](https://github.com/thbar/kiba-common#kibacommonsourcesenumerable) (turn any enumerable into a stream of rows)
* [Enumerable Exploder](https://github.com/thbar/kiba-common#kibacommontransformsenumerableexploder) (explodes an enumerable row into a sequence of output rows)
* [Source Transform Adapter](https://github.com/thbar/kiba-common/blob/master/README.md#kibacommontransformssourcetransformadapter) (dynamical sources using input rows as instantiation parameters)
* [CSV Destination](https://github.com/thbar/kiba-common#kibacommondestinationscsv)
* [[How to add logging to Kiba?]]
* [[How to pretty-color-print rows in Kiba?]]

## Kiba Pro

Kiba Pro provides commercially supported extensions to Kiba:

* [[SQL Source]]
* [[SQL Upsert Destination]]
* [[SQL Bulk Insert Destination]]
* Generic Paginating HTTP source (incubated)
* Data profiling tools (incubated)
* S3 components (incubated)
* CPU & memory profiler (soon)
* Sources & destinations for CRM such as BMC Remedy AR System (custom work)
* [Changelog](https://github.com/thbar/kiba/blob/master/Pro-Changes.md)
* [[Commercial FAQ]]

Subscribing to Kiba Pro also helps me developing Kiba and Kiba Common!

[Get in touch](mailto:thibaut.barrere+kiba@gmail.com) for more info on the pricing & licensing.