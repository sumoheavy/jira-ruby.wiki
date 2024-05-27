## Get all issues

```ruby
issues = client.Issue.all

issues.each do |issue|
  puts "#{issue.id} - #{issue.summary}"
end
```

## Get all issues for project

```ruby
project = client.Project.find('TEST')

project.issues.each do |issue|
  puts "#{issue.key} - #{issue.summary}"
end
```

## Get issue

```ruby
issues = client.Issue.all

issues.each do |issue|
  puts "#{issue.key} - #{issue.summary}"
end
```