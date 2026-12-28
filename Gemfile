# frozen_string_literal: true

source "https://rubygems.org"

gemspec

gem "mysql2",  "~> 0.5", :platform => :ruby
gem "pg",      "~> 1.0", :platform => :ruby

if RUBY_VERSION.to_f < 3.1
  gem "sqlite3", "< 2"
elsif RUBY_VERSION.to_f < 3.2
  gem "sqlite3", "< 2.9"
elsif RUBY_VERSION.to_f < 3.3
  gem "sqlite3", "< 2.12"
end

gem "activerecord-jdbcmysql-adapter",      ">= 1.3.23", :platform => :jruby
gem "activerecord-jdbcpostgresql-adapter", ">= 1.3.23", :platform => :jruby
gem "activerecord-jdbcsqlite3-adapter",    ">= 1.3.23", :platform => :jruby

gem "activerecord", [">= 5.2"] if RUBY_PLATFORM == "java"

# Required for testing Rails 6.1 on MRI 3.1+
gem "net-smtp" if RUBY_VERSION.to_f > 3.0
# mutex_m is no longer a default gem in MRI 3.4, warnings in 3.3
gem "mutex_m" if RUBY_VERSION.to_f > 3.2
# drb is no longer a default gem in MRI 4.0, warnings in 3.4
gem "drb" if RUBY_VERSION.to_f > 3.3
# benchmark is no longer a default gem in MRI 4.0, warnings in 3.4
gem "benchmark" if RUBY_VERSION.to_f > 3.3
# tsort is no longer a default gem in MRI 4.1
gem "tsort" if RUBY_VERSION.to_f > 4.0
