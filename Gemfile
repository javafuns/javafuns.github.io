source 'https://rubygems.org'

gem 'jekyll', '~> 4.4'
gem 'jekyll-theme-cayman'
gem 'logger'
gem 'bigdecimal'

# EventMachine 1.2.7 does not compile on Ruby 4.1+ because Data_Wrap_Struct was removed.
# Remove this pin once a release includes the TypedData fix.
gem 'eventmachine', git: 'https://github.com/eventmachine/eventmachine.git', ref: 'e4f55083c576148e97c50cfdb6714b32eff224f6'

group :jekyll_plugins do
  gem 'jekyll-svg-viewer'
  gem 'jekyll-paginate'
  gem 'jekyll-github-metadata'
  gem 'jekyll-sitemap'
  gem 'jekyll-seo-tag'
  gem 'jekyll-optional-front-matter'
end
