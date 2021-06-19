The utility generates a configuration for your Nhost project in `nhost/config.yaml` file in your project folder after initialization. 

This configuration is only meant to be used by your local development environment and is not used for your Nhost projects in production.

This configuration is freshly generated for every Nhost project you initialize in your system and contains fundamental network and host settings for your local Nhost conatiners/services, like port numbers and container images to be used for your Nhost specific services.

For example, if your postgres port 5432 is already busy, then you can change this port from `config.yaml` file for that specific project, and subequently `nhost` or `nhost dev` command will automatically run your postgres container on the new port number, and connect other Nhost services for that project too with postgres launched on new port automatically.

It's format is designed in a human (read: developer) readable YAML format, much alike docker-compose, so that developers can easily figure their way around the configuration should they need to modify some basic/fundamental settings for their local environments.

Following is what a sample `{project_root}/nhost/config.yaml` looks like:

```
metadata_directory: metadata
services:
  api:
    port: 4000
  hasura:
    port: 8080
    console_port: 9695
    version: v1.3.3
    image: fedormelexin/graphql-engine-arm64
    admin_secret: hasura-admin-secret
  hasura_backend_plus:
    port: 9001
    version: v2.4.0
  minio:
    port: 9000
    version: latest
  postgres:
    port: 5432
    version: 12-v0.0.3
    user: postgres
    password: postgres
authentication:
  endpoints:
    provider_failure_redirect: http://localhost:3000/login-fail
    provider_success_redirect: http://localhost:3000
  providers:
    apple:
      client_id: ""
      enable: false
      key_id: ""
      private_key: ""
      scope: name,email
      team_id: ""
    bitbucket:
      client_id: ""
      client_secret: ""
      enable: false
    facebook:
      client_id: ""
      client_secret: ""
      enable: false
      scope: email,photos,displayName
    github:
      client_id: ""
      client_secret: ""
      enable: false
      scope: user:email
      token_url: ""
      user_profile_url: ""
    gitlab:
      base_url: ""
      client_id: ""
      client_secret: ""
      enable: false
      scope: read_user
    google:
      client_id: ""
      client_secret: ""
      enable: false
      scope: email,profile
    linkedin:
      client_id: ""
      client_secret: ""
      enable: false
      scope: r_emailaddress,r_liteprofile
    spotify:
      client_id: ""
      client_secret: ""
      enable: false
      scope: user-read-email,user-read-private
    twitter:
      consumer_key: ""
      consumer_secret: ""
      enable: false
    windows_live:
      client_id: ""
      client_secret: ""
      enable: false
      scope: wl.basic,wl.emails,wl.contacts_emails
version: 2
environment:
  env_file: /Users/wahal/go/src/github.com/mrinalwahal/cli/test/.env.development
  hasura_cli_version: v2.0.0-alpha.11
```

explain provider values, changing of env_file and port and image values