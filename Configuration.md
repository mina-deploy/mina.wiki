Settings are managed using the `set` and `settings` methods. This convention is
inspired by Sinatra and Vlad.

``` ruby
set :version, "v2.0.5"

settings.version    #=> "v2.0.5"
settings.version?   #=> true
```

You can also retrieve settings without `settings.`.

``` ruby
set :version, "v2.0.5"

version    #=> "v2.0.5"
version?   #=> true
```

You can also give settings using a lambda. When the setting is retrieved, it
will be evaluated.

``` ruby
set :tag, lambda { "release/#{version}" }
set :version, "v2.0.5"

tag    #=> "release/v2.0.5"
```

All of these are accessible inside and outside tasks.

``` ruby
set :admin_email, "johnsmith@gmail.com"

task :email do
  set :message, "Deploy is done"

  system "echo #{message} | mail #{admin_email}"
end
```

If you would like an error to be thrown if a setting is not present, add a bang
at the end.

``` ruby
task :restart do
  queue "#{settings.nginx_path!}/sbin/nginx restart"
end

# $ vh restart
# Error: You must set the :nginx_path setting
```
