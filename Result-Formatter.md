## Intro
`tmj_result_formmater` provides ability to generate test results json which later can be posted to Test Management For JIRA.

## Configuration
### Setup Formatter

Add configuration block to spec_helper
```ruby
TMJFormatter.configure do |c|
  c.base_url    = 'https://localhost'
  c.auth_type   = :basic
  c.project_id  = 'CC'
  c.test_run_id = 'CC-R180'
  c.environment = "".upcase
  c.username    = 'Test'
  c.password    = 'Test'
  c.result_formatter_options      = { run_only_found_tests: false }
end
```

Add this lines to the RSpec.configure block
```ruby
RSpec.configure do |config|
  config.include TMJFormatter::Adaptor # NOTE: this required to be added for steps to work properly
  config.formatter = 'TMJResultFormatter'
end
```


