## Intro
`tmj_create_test_formatter` provides ability to post locally created specs to
Test Management For JIRA.

## Configuration
### Setup Formatter
NOTE: Do not run with `tmj_result_formatter`.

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
  c.create_test_formatter_options = { update_existing_tests: true, 
                                      test_owner: 'Test', 
                                      custom_labels: ['automated'] }
end
```

#### Options
By default all of the options are set to false/nil.

`update_existing_tests:` - will update update all existing tests when set to true.

`test_owner:` - sets owner for a test case. Test owner will be set to unassigned if the key not provided.

`custom_labels:` - provides ability to set custom label for a test case. Multiple labels can be specified(ex. `custom_labels: ['automated','smoke']`). 

### Setup Rake Task
Add this require to the Rakefile
```ruby
require_relative 'lib/tmj_formatter/tasks/test_manipulation_tasks'
```
#### Tasks
NOTE: The tasks will run with dry run.

`bundle exec rake tmj:create[path]` - Create test cases on Test Management For JIRA

`bundle exec rake tmj:create_with_steps[path]` - Create test cases with steps on Test Managment For JIRA

`bundle exec rake tmj:update[path]` - Update test cases on Test Management For JIRA

`bundle exec rake tmj:update_with_steps[path]` - Update test cases with steps on Test Managment For JIRA

 ## Example Spec With Steps
 ```ruby
 require "spec_helper"

PRECONDITION = 'PROVIDE SOME DATA HERE' # Will set text in the precondition field
OBJECTIVE    = 'JUST A TEST' # Will set text in the objective field

describe 'Some Feature' do
  it 'Test Example From Local', precondition: PRECONDITION, objective: OBJECTIVE, folder: '/Web', test_id: '' do |e|
    e.step 'Do something' do
    # Some code
    end

    e.step 'Do something else' do
    # Some code
    end
  end

```

## Example Spec Without Steps
 ```ruby
 require "spec_helper"

PRECONDITION = 'PROVIDE SOME DATA HERE' # Will set text in the precondition field
OBJECTIVE    = 'JUST A TEST' # Will set text in the objective field

describe 'Some Feature' do
  it 'Test Example From Local', precondition: PRECONDITION, objective: OBJECTIVE, folder: '/Web', test_id: '' do |e|
    # Some code
  end

 ```




