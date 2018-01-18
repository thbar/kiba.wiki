This is a somewhat frequent question. The answer is yes, but please read along to understand how things work in that area.

### Multiple sources behaviour

If you declare multiple sources, like this:

```ruby
source MySource, some_param: xxx
source MySource, some_param: yyy
source MyOtherSource, some_other_param: zzz
```

then at runtime, each source will be read sequentially by Kiba.

This means that your first transform will get the first row yield by the first source, then the second row yield by the first source, etc, then the first row yield by the second source, etc etc.

### Dealing with different source output formats

While this can be convenient, this also means that your pipeline may have to deal with rows that are initially formatted differently, and you may have to reformat the rows dynamically, based on which source they are coming from, e.g: 

```ruby
# assuming that your sources are passing some meta-data to determine which source a row comes from
transform do |row|
  if row.fetch(:meta_source) == MySource
    { ... }
  else
    { ... }
  end
end
```