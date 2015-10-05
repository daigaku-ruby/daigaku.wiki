You can create your own Daigaku courses and make them available to the community.  
Visit the ["Get started with Ruby" course](https://github.com/daigaku-ruby/Get_started_with_Ruby) to see a full course example.

* [Course Structure](#course-structure)
* [The task.md File](#the-taskmd-file)
* [Writing Solution Specs](#writing-solution-specs)
* [Provide your course on Github](#provide-your-course-on-github)

## Course Structure

A course has the following folder structure:

```
└── Course_Name
    ├── 1_Chapter_Name
    │   ├── 1_Unit_Name
    │   ├── 2_Unit_Name
    │   └── ...
    ├── 2_Chapter_Name
    │   ├── 1_Unit_Name
    │   ├── 2_Unit_Name
    │   └── ...
    ├── ...
```

* Underscores in the folder names are substituted with spaces when displaying the course/chapter/unit in the Daigaku screen (e.g. `1_Chapter_Name` becomes `1 Chapter Name`). Dashes (`-`) are kept. Chapters and Units are sorted by name in the menus in the Daigaku screen.

Each Unit directory should have a `task.md` file and a `solution_spec.rb` file.

Optionally you can add a `solution.rb` file with the reference solution code. If a `solution.rb` exists, its code is displayed to the user after the successful verification of a solution. This allows the user to see, how the author would have implemented the task. 

Thus, a Unit directory looks like:

```
...
└── 1_Unit_Name
    ├── task.md
    ├── solution_spec.rb
    └── (solution.rb)
```

## The task.md File

The task.md file comprises the task description which is shown in the Daigaku screen.

You can use a simple subset of markdown to format your text in the terminal:

| Markdown syntax        | Formatting in terminal                     |
| ---------------------- | ------------------------------------------ |
| # Heading              | Colored as heading 1 (magenta)             |
| ## Heading             | Colored and underlined as heading 2 (blue) |
| \*some text\*          | Colored as emphasized (blue)               |
| \`code example\`       | Colored as code (red)                      |
| ---                    | vertical line                              |
| (ruby-doc core: ...)   | Link to Ruby core documentation            |
| (ruby-doc stdlib: ...) | Link to Ruby stdlib documentation          |

**How to use the ruby-doc link tag:**

Core doc:
```
(ruby-doc core: Array)
=> http://ruby-doc.org/core-<your ruby version>/Array.html

(ruby-doc core: Array::new)
=> http://ruby-doc.org/core-<your ruby version>/Array.html#method-c-new

(ruby-doc core: Array#<<)
=> http://ruby-doc.org/core-<your ruby version>/Array.html#method-i-3C-3C
```

Std-lib doc:
```
(ruby-doc stdlib: CSV)
=> http://ruby-doc.org/stdlib-<your ruby version>/libdoc/csv/rdoc/CSV.html

(ruby-doc stdlib: CSV::Row::new)
=> http://ruby-doc.org/stdlib-<your ruby version>/libdoc/csv/rdoc/CSV/Row.html#method-c-new

(ruby-doc stdlib: CSV::Row#delete)
=> http://ruby-doc.org/stdlib-<your ruby version>/libdoc/csv/rdoc/CSV/Row.html#method-i-delete
```

`#` is used to point to instance methods, `::` is used to point to class methods. Classes within Modules can be written as `ModuleName::ClassName`.

**Escaping markdown:**

If you want to display `*` or `#` in the text of a task, you can escape them with a backslash, e.g. `\*` and `\#`.

## Writing Solution Specs

Daigaku uses [RSpec](http://rspec.info/) for code validation.

The `solution_spec.rb` file comprises the specs that are run when the user starts validating his/her solution.

You can write Rspec tests by using the usual Rspec syntax.
The user's solution code can be included in your Rspec code by using the `[['solution::code']]` template syntax:

**Example:**

* ***Task:* Print out "Hello World" to the standard output!**

* The user's solution code:
  ```ruby
  puts 'Hello World'
  ```

* RSpec specs (`solution_spec.rb`):
  ```ruby
  require 'rspec'

  describe 'Your code' do
    it 'prints out "Hello World"' do
      expect { [['solution::code']] }.to output('Hello World').to_stdout
    end
  end
  ```

* Final spec that is run on validation:
  ```ruby
  require 'rspec'

  describe 'Your code' do
    it 'prints out "Hello World"' do
      expect { puts 'Hello World' }.to output('Hello World').to_stdout
    end
  end
  ```

It might appear that you want to test certain code snippets that are hard to test with RSpec. 
This is what [code_breaker](https://github.com/daigaku-ruby/code_breaker) was built for (available in daigaku v0.2.0+). You can use code_breaker with a custom RSpec matcher to test whether the user implemented e.g. a summing up of a `Fixnum` and a `Rational` (actual values don't matter, only their types):

```ruby
sum = 12 + Rational(15, 3)
```

 Here is the spec for it:

```ruby
require 'rspec'
require 'rspec/expectations'
require 'code_breaker'

RSpec::Matchers.define :run_number_operation do |expected|
  match do |actual|
    CodeBreaker.parse(actual).include?(expected)
  end

  failure_message do |actual|
    # ... return a custom failure message here
  end
end

describe 'Your code' do
  it 'defines a variable with name "sum"' do
    expect(local_variables.include?(:sum)).to be true
  end

  if local_variables.include?(variable_name)
    it 'calculates the sum of a Fixnum and a Rational' do
      code_lines = %Q{ [['solution::code']] }
      # see the code_breaker Wiki for how things are parsed
      operation = { lvasgn: [:sum, [Rational, :+, Rational]] }
      expect(code_lines).to run_number_operation(operation)
    end
  end
end
```

## Provide your course on Github

If you want to enable users to directly download courses from your Github repo by using
```
$ daigaku courses download -g your-github-account/repo-name
```
you don't need a base directory with the course name in your repository. Just make sure your repository's name is the name of the course.

Daigaku's default course ["Get started with Ruby"](https://github.com/daigaku-ruby/Get_started_with_Ruby) provides a full example of a course as Github repository.