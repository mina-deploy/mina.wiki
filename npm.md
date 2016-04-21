

Adds settings and tasks for managing Node packages.

~~~ ruby
require 'mina/npm'
~~~

## Settings
Any and all of these settings can be overriden in your `deploy.rb`.

### npm_bin
Sets the npm binary.

### bower_bin
Sets the bower binary.

### grunt_bin
Sets the grunt binary.

### npm_options
Sets the options for installing modules via npm.

### bower_options
Sets the options for installing modules via bower.

### grunt_options
Sets the options for grunt.

### grunt_task
Sets the task parameters for grunt.

## Deploy tasks
These tasks are meant to be invoked inside deploy scripts, not invoked on
their own.

### npm:install
Installs node modules. Takes into account if executed `in_directory` and namespaces the installed modules in the shared folder.

### bower:install
Installs bower modules. Takes into account if executed `in_directory` and namespaces the installed modules in the shared folder.

### grunt:install
Launch a task with grunt. Set the grunt_task (defaults to \"build\") variable before calling this.

# Modules: Whenever
Adds settings and tasks for managing projects with [whenever].

[whenever]: http://rubygems.org/gems/whenever

## Common usage
~~~ ruby
require 'mina/whenever'
task :deploy => :environment do
  deploy do
    ...
  to :launch do
    invoke :'whenever:update'
  end
end
~~~