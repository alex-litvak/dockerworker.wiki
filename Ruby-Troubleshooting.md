
## Gem Build Errors

If you get a gem build error, please try the following tips. If it still doesn't work, ask on [StackOverflow](http://stackoverflow.com) or support@iron.io .

### Nokogiri

If you get a Nokogiri build error, try this:

```
docker run --rm -v "$PWD":/worker -w /worker iron/ruby:dev sh -c 'bundle config --local build.nokogiri --use-system-libraries && bundle install --standalone --clean'
```
