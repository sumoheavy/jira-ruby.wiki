## Creating Your API Token

A simple method to connect the gem to your Jira instance is to create an API token.

1. In Jira, click your avatar in the top right corner and choose _Manage account_
2. On the _Profile and visibility_ screen, navigate to the _Security_ tab
3. Under the _API tokens_ heading, choose [Create and manage API tokens](https://id.atlassian.com/manage-profile/security/api-tokens)
4. Click the _Create API token_ button
5. Enter a label to name your token
6. Click the _Create_ button
7. Copy the token presented in the _ Your new API token_ modal and store securely

## Configuring Your Client

```ruby
options = {
  username: '<Email address of the user the token was created against>',
  password: '<API token>',
  site: 'https://<subdomain>.atlassian.net/',
  context_path: '',
  auth_type: :basic
}

client = JIRA::Client.new(options)
```