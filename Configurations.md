You can enable/disable some features using the `Configuration` object.

To do so, add an initializer to your application:

```ruby
# config/initializers/rails_graph.rb

RailsGraph.configure do |config|
  # Configure extra classes that are not loaded automatically
  config.include_classes = [ActsAsTaggableOn::Tag, ActsAsTaggableOn::Tagging]

  # Configure Columns parsing, default: false
  config.columns = true

  # Configure Class Hierarchy parsing, default: true
  config.inheritance = false

  # Create Database and Tables entities, default: true
  config.databases = false

  # Create Packwerk packages, default: false
  config.include_packwerk = true

  # Create Gems, default: false
  config.gems = true
end
```