Our Jenkins CI uses the the `curl` program to query and comment the PRs on github.

# How to get token and setup Jenkins

## Token creation

The token for the usage in `curl` commands is generated in the user's settings page at https://github.com/settings/profile -> _Developer Settings_ -> _Personal access tokens_ (ie. for the `jbosstm-bot` user).

The permission settings that worked for me (_ochaloup_) is depicted on the following image
![Permission settings for the token to get comments, add comments and push to repository](https://github.com/jbosstm/artifacts/raw/master/github_wiki/github-developer-settings-personal-access-tokens.png)

## Jenkins setup

With token created it's necessary to save it in the Jenkins. It's possible to create openly visible environment variable _https://<jenkins_url>/configure_ -> _Global properties_ -> _Environment variables_ but secrets should be stored as credentials.

NOTE: For this to work in jobs where the secret is withdrawn as a env property there is need a plugin _Credentials Binding Plugin_ which binds the secret to the job setup.

Creation of the credentials is at credentials section _https://<jenkins_url/credentials/store/system/_. 