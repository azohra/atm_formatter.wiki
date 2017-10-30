## Installation

Add this line to your application's Gemfile:

```ruby
gem 'atm_formatter'
```

And then execute:

    $ bundle

Or install it yourself as:

    $ gem install atm_formatter

## Usage

#### Configuration

Add result/output formatter, options and adapter in spec_helper
```ruby
ATMFormatter.configure do |c|
  c.base_url    = 'https://localhost'
  c.auth_type   = :basic
  c.project_id  = 'CC'
  c.test_run_id = 'CC-R180'
  c.environment = "".upcase
  c.username    = 'Test'
  c.password    = 'Test'
  c.result_formatter_options      = { run_only_found_tests: false, post_results: false }
  c.create_test_formatter_options = { update_existing_tests: true, 
                                      test_owner: 'Test', 
                                      custom_labels: ['automated'] }
end
```