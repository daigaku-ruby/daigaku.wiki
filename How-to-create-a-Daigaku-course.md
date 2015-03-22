You can create your own Daigaku courses and make them available to the community.

* [Course Structure](#course-structure)
* [The task.md File](#the-taskmd-file)
* [Writing Solution Specs](#writing-solution-specs)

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

| Markdown syntax  | Formatting in terminal                     |
| ---------------- | ------------------------------------------ |
| # Heading        | Colored as heading 1 (magenta)             |
| ## Heading       | Colored and underlined as heading 2 (blue) |
| \*some text\*    | Colored as emphasized (blue)               |
| \`code example\` | Colored as code (red)                      |
| ---              | vertical line                              |

## Writing Solution Specs

Daigaku uses [RSpec](http://rspec.info/) for code validation.

The `solution_spec.rb` file comprises the specs that are run when the user starts validating his/her solution.

You can write Rspec tests by using the usual Rspec syntax.
The user's solution code can be included in your Rspec code by using the `[['solution::code']]` template syntax:

**Example:**

* ***Task:* Print out "Hello World" to the standard output!**

* The user's solution code:
  ```
  puts 'Hello World'
  ```

* RSpec specs (`solution_spec.rb`):
  ```
  require 'rspec'

  describe 'Your code' do
    it 'prints out "Hello World"' do
      expect { [['solution::code']] }.to output('Hello World').to_stdout
    end
  end
  ```

* Final spec that is run on validation:
  ```
  require 'rspec'

  describe 'Your code' do
    it 'prints out "Hello World"' do
      expect { puts 'Hello World' }.to output('Hello World').to_stdout
    end
  end
  ```
