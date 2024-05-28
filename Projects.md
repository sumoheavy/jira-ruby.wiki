See [API documentation](https://developer.atlassian.com/cloud/jira/platform/rest/v2/api-group-projects/#api-group-projects) for available fields.

## Create a project

```ruby
project = client.Project.build
project.save({ key: 'SAMPLEPROJECT',
               name: 'Sample Project',
               projectTypeKey: 'business',
               leadAccountId: '5e17314b0af0d70e911d3917' })
```

## Find a specific project by key

```ruby
project = client.Project.find('SAMPLEPROJECT')
puts project
```

## Get all projects

```ruby
projects = client.Project.all

projects.each do |project|
  puts "Project -> key: #{project.key}, name: #{project.name}"
end
```

## Move a project to the trash

```ruby
project = client.Project.find('SAMPLEPROJECT')
project.delete
```

## Update a project

```ruby
project = client.Project.find('SAMPLEPROJECT')
project.save({ name: 'Sample Project (Updated)' })
```