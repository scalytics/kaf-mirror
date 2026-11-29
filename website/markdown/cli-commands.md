# CLI Command Reference - kaf-mirror

> Generated command reference for the kaf-mirror management CLI, mirror-cli.

Canonical page: {{SITE}}cli-commands.html

This page is the markdown copy of [cli-commands.html](cli-commands.html), generated from the same `mirror-cli docs generate` source as `docs/cli-commands.md`. The [shell completion](https://github.com/scalytics/kaf-mirror/blob/main/docs/shell-completion.md) guide is in the repository.

# mirror-cli

A CLI for managing kaf-mirror.

## Description

mirror-cli is a command-line tool for managing kaf-mirror.
It interacts with the kaf-mirror API to perform various tasks.

A command that fails exits with status 1. That includes an unknown subcommand, such as `clusters delete`. `--help` and a group command with no extra arguments exit with status 0. The group command prints its help.

## Shell completion

Both `mirror-cli` and `admin-cli` support `completion bash|zsh|fish|powershell`. Generation works offline without login, configuration, or a database. Put both binaries on your `PATH` first (for a local build, `export PATH="$PWD/bin:$PATH"`).

For Bash, install the `bash-completion` package, version 2 or later. The scripts do not work with the macOS system Bash 3.2. On macOS use Zsh, or install a current Bash and `bash-completion@2` with Homebrew. Then run:

```bash
mkdir -p "$HOME/.local/share/bash-completion/completions"
mirror-cli completion bash > "$HOME/.local/share/bash-completion/completions/mirror-cli"
admin-cli completion bash > "$HOME/.local/share/bash-completion/completions/admin-cli"
source "$HOME/.local/share/bash-completion/completions/mirror-cli"
source "$HOME/.local/share/bash-completion/completions/admin-cli"
```

The files are loaded automatically in new sessions by `bash-completion`.

For Zsh, run:

```zsh
mkdir -p "$HOME/.zsh/completions"
mirror-cli completion zsh > "$HOME/.zsh/completions/_mirror-cli"
admin-cli completion zsh > "$HOME/.zsh/completions/_admin-cli"
```

Add these lines to `~/.zshrc`, placing the `fpath` line before any existing `compinit` call (only one `compinit` call is needed), then start a new shell:

```zsh
fpath=("$HOME/.zsh/completions" $fpath)
autoload -Uz compinit
compinit
```

## Global Options

```
      --mirror-url string   URL of the kaf-mirror backend. (default "http://localhost:8080")
  -v, --version   Print the version and exit
```

## Available Commands

### mirror-cli clusters

**Manage clusters.**

The clusters command allows you to list, add, remove, and purge clusters.

### Usage

```
mirror-cli clusters
```

### Available Subcommands

- **add** - Add a new cluster.
- **edit** - Edit an existing cluster (including role: other, prod, or dr).
- **list** - List all clusters.
- **purge** - Purge archived clusters.
- **remove** - Mark a cluster for deletion.
- **restore** - Restore an inactive cluster.
- **test** - Test connection to a cluster.

#### mirror-cli clusters add

**Add a new cluster.**

Adds a Kafka cluster (name, provider, brokers, and role: other, prod, or dr).

### Usage

```
mirror-cli clusters add
```

#### mirror-cli clusters edit

**Edit an existing cluster (including role: other, prod, or dr).**

This command allows you to edit the name and brokers of an existing Kafka cluster.

### Usage

```
mirror-cli clusters edit [name]
```

#### mirror-cli clusters list

**List all clusters.**

This command lists all configured Kafka clusters.

### Usage

```
mirror-cli clusters list
```

#### mirror-cli clusters purge

**Purge archived clusters.**

This command permanently deletes all archived Kafka clusters.

### Usage

```
mirror-cli clusters purge
```

#### mirror-cli clusters remove

**Mark a cluster for deletion.**

This command marks a cluster as inactive. It will be archived after 72 hours and then can be purged.

### Usage

```
mirror-cli clusters remove [name] [flags]
```

### Options

```
      --yes   Confirm without a prompt, for scripts and runs without a terminal
```

#### mirror-cli clusters restore

**Restore an inactive cluster.**

This command restores an inactive cluster. Its status is unknown until the next connection check sets it to active or unreachable.

### Usage

```
mirror-cli clusters restore [name]
```

#### mirror-cli clusters test

**Test connection to a cluster.**

This command tests the connection to a specified Kafka cluster and provides detailed diagnostics.

### Usage

```
mirror-cli clusters test [name]
```

### mirror-cli completion

**Generate the autocompletion script for the specified shell**

Generate the autocompletion script for mirror-cli for the specified shell.
See each sub-command's help for details on how to use the generated script.


### Usage

```
mirror-cli completion
```

### Available Subcommands

- **bash** - Generate the autocompletion script for bash
- **fish** - Generate the autocompletion script for fish
- **powershell** - Generate the autocompletion script for powershell
- **zsh** - Generate the autocompletion script for zsh

#### mirror-cli completion bash

**Generate the autocompletion script for bash**

Generate the autocompletion script for the bash shell.

This script depends on the 'bash-completion' package.
If it is not installed already, you can install it via your OS's package manager.

To load completions in your current shell session:

	source <(mirror-cli completion bash)

To load completions for every new session, execute once:

**Linux:**

	mirror-cli completion bash > /etc/bash_completion.d/mirror-cli

**macOS:**

	mirror-cli completion bash > $(brew --prefix)/etc/bash_completion.d/mirror-cli

You will need to start a new shell for this setup to take effect.


### Usage

```
mirror-cli completion bash [flags]
```

### Options

```
      --no-descriptions   disable completion descriptions
```

#### mirror-cli completion fish

**Generate the autocompletion script for fish**

Generate the autocompletion script for the fish shell.

To load completions in your current shell session:

	mirror-cli completion fish | source

To load completions for every new session, execute once:

	mirror-cli completion fish > ~/.config/fish/completions/mirror-cli.fish

You will need to start a new shell for this setup to take effect.


### Usage

```
mirror-cli completion fish [flags]
```

### Options

```
      --no-descriptions   disable completion descriptions
```

#### mirror-cli completion powershell

**Generate the autocompletion script for powershell**

Generate the autocompletion script for powershell.

To load completions in your current shell session:

	mirror-cli completion powershell | Out-String | Invoke-Expression

To load completions for every new session, add the output of the above command
to your powershell profile.


### Usage

```
mirror-cli completion powershell [flags]
```

### Options

```
      --no-descriptions   disable completion descriptions
```

#### mirror-cli completion zsh

**Generate the autocompletion script for zsh**

Generate the autocompletion script for the zsh shell.

If shell completion is not already enabled in your environment you will need
to enable it.  You can execute the following once:

	echo "autoload -U compinit; compinit" >> ~/.zshrc

To load completions in your current shell session:

	source <(mirror-cli completion zsh)

To load completions for every new session, execute once:

**Linux:**

	mirror-cli completion zsh > "${fpath[1]}/_mirror-cli"

**macOS:**

	mirror-cli completion zsh > $(brew --prefix)/share/zsh/site-functions/_mirror-cli

You will need to start a new shell for this setup to take effect.


### Usage

```
mirror-cli completion zsh [flags]
```

### Options

```
      --no-descriptions   disable completion descriptions
```

### mirror-cli config

**Manage application configuration**

Configure and manage kaf-mirror settings

### Usage

```
mirror-cli config
```

### Available Subcommands

- **edit** - Edit configuration parameters
- **get** - Display current configuration
- **save** - Save configuration from YAML file to server
- **system** - Initial system configuration wizard

#### mirror-cli config edit

**Edit configuration parameters**

Hierarchical configuration editing with validation

### Usage

```
mirror-cli config edit
```

### Available Subcommands

- **ai** - Configure AI settings
- **compliance** - Configure compliance reporting schedule
- **monitoring** - Configure monitoring settings
- **replication** - Configure replication settings
- **server** - Configure server settings

##### mirror-cli config edit ai

**Configure AI settings**

Configure AI provider, model, and features

### Usage

```
mirror-cli config edit ai
```

### Available Subcommands

- **features** - Enable/disable AI features
- **manage** - Manage AI configuration interactively
- **model** - Set AI model
- **provider** - Set AI provider and configure endpoints
- **self-healing** - Configure AI self-healing features
- **test-and-enable** - Test AI connection and automatically enable all features

###### mirror-cli config edit ai features

**Enable/disable AI features**

Configure which AI features are enabled: anomaly_detection, performance_optimization, incident_analysis

### Usage

```
mirror-cli config edit ai features
```

###### mirror-cli config edit ai manage

**Manage AI configuration interactively**

View current AI configuration and modify settings interactively

### Usage

```
mirror-cli config edit ai manage
```

###### mirror-cli config edit ai model

**Set AI model**

### Usage

```
mirror-cli config edit ai model [model]
```

###### mirror-cli config edit ai provider

**Set AI provider and configure endpoints**

### Usage

```
mirror-cli config edit ai provider [provider]
```

###### mirror-cli config edit ai self-healing

**Configure AI self-healing features**

Enable or disable automated remediation and dynamic throttling.

### Usage

```
mirror-cli config edit ai self-healing
```

###### mirror-cli config edit ai test-and-enable

**Test AI connection and automatically enable all features**

Test the configured AI provider and automatically enable all AI features if connection is successful

### Usage

```
mirror-cli config edit ai test-and-enable
```

##### mirror-cli config edit compliance

**Configure compliance reporting schedule**

Configure automated compliance report scheduling

### Usage

```
mirror-cli config edit compliance
```

### Available Subcommands

- **daily** - Enable or disable daily compliance reports
- **enabled** - Enable or disable compliance scheduling
- **manage** - Manage compliance scheduling interactively
- **monthly** - Enable or disable monthly compliance reports (1st of month)
- **run-hour** - Set report run hour (0-23 local time)
- **weekly** - Enable or disable weekly compliance reports (Monday)

###### mirror-cli config edit compliance daily

**Enable or disable daily compliance reports**

### Usage

```
mirror-cli config edit compliance daily [value]
```

###### mirror-cli config edit compliance enabled

**Enable or disable compliance scheduling**

### Usage

```
mirror-cli config edit compliance enabled [value]
```

###### mirror-cli config edit compliance manage

**Manage compliance scheduling interactively**

### Usage

```
mirror-cli config edit compliance manage
```

###### mirror-cli config edit compliance monthly

**Enable or disable monthly compliance reports (1st of month)**

### Usage

```
mirror-cli config edit compliance monthly [value]
```

###### mirror-cli config edit compliance run-hour

**Set report run hour (0-23 local time)**

### Usage

```
mirror-cli config edit compliance run-hour [hour]
```

###### mirror-cli config edit compliance weekly

**Enable or disable weekly compliance reports (Monday)**

### Usage

```
mirror-cli config edit compliance weekly [value]
```

##### mirror-cli config edit monitoring

**Configure monitoring settings**

Configure monitoring platform and endpoints

### Usage

```
mirror-cli config edit monitoring
```

### Available Subcommands

- **enabled** - Enable or disable monitoring
- **manage** - Manage monitoring configuration interactively
- **platform** - Set monitoring platform

###### mirror-cli config edit monitoring enabled

**Enable or disable monitoring**

### Usage

```
mirror-cli config edit monitoring enabled [value]
```

###### mirror-cli config edit monitoring manage

**Manage monitoring configuration interactively**

View current monitoring configuration and modify settings interactively

### Usage

```
mirror-cli config edit monitoring manage
```

###### mirror-cli config edit monitoring platform

**Set monitoring platform**

### Usage

```
mirror-cli config edit monitoring platform [platform]
```

##### mirror-cli config edit replication

**Configure replication settings**

Configure topic discovery interval. batch_size and compression are job settings, not config file keys.

### Usage

```
mirror-cli config edit replication
```

### Available Subcommands

- **batch-size** - batch_size is a job setting, not a config file key
- **compression** - Set compression algorithm
- **discovery-interval** - Set topic discovery interval

###### mirror-cli config edit replication batch-size

**batch_size is a job setting, not a config file key**

kaf-mirror does not read replication.batch_size from the config file. Set the job batch_size, in KB, with mirror-cli jobs add or PUT /api/v1/jobs/{id}.

### Usage

```
mirror-cli config edit replication batch-size [size]
```

###### mirror-cli config edit replication compression

**Set compression algorithm**

### Usage

```
mirror-cli config edit replication compression [type]
```

###### mirror-cli config edit replication discovery-interval

**Set topic discovery interval**

### Usage

```
mirror-cli config edit replication discovery-interval [duration]
```

##### mirror-cli config edit server

**Configure server settings**

Configure server host, port, mode, TLS, and CORS settings

### Usage

```
mirror-cli config edit server
```

### Available Subcommands

- **cors** - Configure CORS allowed origins
- **host** - Set server host address
- **manage** - Manage server configuration interactively
- **mode** - Set server mode
- **port** - Set server port
- **tls** - Configure server TLS/HTTPS settings

###### mirror-cli config edit server cors

**Configure CORS allowed origins**

### Usage

```
mirror-cli config edit server cors [origins]
```

###### mirror-cli config edit server host

**Set server host address**

### Usage

```
mirror-cli config edit server host [address]
```

###### mirror-cli config edit server manage

**Manage server configuration interactively**

View current server configuration and modify settings interactively

### Usage

```
mirror-cli config edit server manage
```

###### mirror-cli config edit server mode

**Set server mode**

### Usage

```
mirror-cli config edit server mode [mode]
```

###### mirror-cli config edit server port

**Set server port**

### Usage

```
mirror-cli config edit server port [port]
```

###### mirror-cli config edit server tls

**Configure server TLS/HTTPS settings**

### Usage

```
mirror-cli config edit server tls [enabled]
```

#### mirror-cli config get

**Display current configuration**

Show the current configuration from the server

### Usage

```
mirror-cli config get
```

#### mirror-cli config save

**Save configuration from YAML file to server**

Load and apply configuration from a YAML file, replacing server configuration

### Usage

```
mirror-cli config save [file]
```

#### mirror-cli config system

**Initial system configuration wizard**

Run the initial configuration wizard to set up kaf-mirror

### Usage

```
mirror-cli config system
```

### mirror-cli dashboard

**Show a live monitoring dashboard.**

### Usage

```
mirror-cli dashboard
```

### mirror-cli docs

**Generate CLI documentation**

Generate CLI documentation in various formats using Cobra's built-in documentation generation

### Usage

```
mirror-cli docs
```

### Available Subcommands

- **generate** - Generate single comprehensive Markdown documentation file

#### mirror-cli docs generate

**Generate single comprehensive Markdown documentation file**

Generate a single comprehensive Markdown file with all CLI commands and subcommands

### Usage

```
mirror-cli docs generate [flags]
```

### Options

```
      --file string   Output file for documentation (default "docs/cli-commands.md")
```

### mirror-cli jobs

**Manage replication jobs**

Create, start, stop, and manage Kafka replication jobs

### Usage

```
mirror-cli jobs
```

### Available Subcommands

- **add** - Create a new replication job
- **analyze** - Trigger historical AI analysis for a job
- **delete** - Delete a replication job
- **force-restart** - Forcefully restart a replication job
- **healthcheck** - Perform health checks on clusters associated with a job
- **list** - List all replication jobs
- **pause** - Pause a replication job
- **restart** - Restart a replication job
- **start** - Start a replication job
- **status** - Show detailed job status and metrics
- **stop** - Stop a replication job

#### mirror-cli jobs add

**Create a new replication job**

Create a new replication job with interactive configuration

### Usage

```
mirror-cli jobs add
```

#### mirror-cli jobs analyze

**Trigger historical AI analysis for a job**

Trigger a long-term historical AI analysis for a replication job

### Usage

```
mirror-cli jobs analyze [job-id] [flags]
```

### Options

```
      --period string   Analysis period (e.g., 7d, 30d) (default "7d")
```

#### mirror-cli jobs delete

**Delete a replication job**

Permanently delete a replication job (admin only)

### Usage

```
mirror-cli jobs delete [job-id] [flags]
```

### Options

```
      --yes   Confirm without a prompt, for scripts and runs without a terminal
```

#### mirror-cli jobs force-restart

**Forcefully restart a replication job**

Forcefully restarts a job, performing pre-flight checks to ensure a clean start.

### Usage

```
mirror-cli jobs force-restart [job-id]
```

#### mirror-cli jobs healthcheck

**Perform health checks on clusters associated with a job**

Performs health checks on the source and target clusters for a specific job or all jobs.

### Usage

```
mirror-cli jobs healthcheck [job-id]
```

#### mirror-cli jobs list

**List all replication jobs**

Display all configured replication jobs with their status

### Usage

```
mirror-cli jobs list
```

#### mirror-cli jobs pause

**Pause a replication job**

Pause a running replication job (can be resumed later)

### Usage

```
mirror-cli jobs pause [job-id]
```

#### mirror-cli jobs restart

**Restart a replication job**

Restart a replication job (stop and start it)

### Usage

```
mirror-cli jobs restart [job-id]
```

#### mirror-cli jobs start

**Start a replication job**

Start a paused or stopped replication job

### Usage

```
mirror-cli jobs start [job-id]
```

#### mirror-cli jobs status

**Show detailed job status and metrics**

Display detailed status and performance metrics for a replication job

### Usage

```
mirror-cli jobs status
```

### Available Subcommands

- **full** - Show full mirror state for a job
- **metrics** - Show detailed job status and metrics

##### mirror-cli jobs status full

**Show full mirror state for a job**

Display the full mirror state for a replication job, including progress, gaps, and resume points.

### Usage

```
mirror-cli jobs status full [job-id]
```

##### mirror-cli jobs status metrics

**Show detailed job status and metrics**

Display detailed status and performance metrics for a replication job

### Usage

```
mirror-cli jobs status metrics [job-id]
```

#### mirror-cli jobs stop

**Stop a replication job**

Stop a running replication job

### Usage

```
mirror-cli jobs stop [job-id]
```

### mirror-cli login

**Login to the kaf-mirror backend**

### Usage

```
mirror-cli login [username]
```

### mirror-cli logout

**Logout from the kaf-mirror backend.**

### Usage

```
mirror-cli logout
```

### mirror-cli protection

**Replication halt (experimental, admin)**

Kill-switch for kaf-mirror. Off until an admin runs `mirror-cli protection enable` (must be logged in). See [docs/protection.md](https://github.com/scalytics/kaf-mirror/blob/main/docs/protection.md).

### Usage

```
mirror-cli protection
```

### Available Subcommands

- **disable** - Turn the kill-switch off (admin)
- **enable** - Turn the kill-switch on (admin)
- **halt** - Pause every running job (admin)
- **resume** - Clear a CLI/API halt. Does not restart jobs.
- **status** - Show whether halt is enabled or active

#### mirror-cli protection disable

**Turn the kill-switch off (admin)**

### Usage

```
mirror-cli protection disable
```

#### mirror-cli protection enable

**Turn the kill-switch on (admin)**

### Usage

```
mirror-cli protection enable
```

#### mirror-cli protection halt

**Pause every running job (admin)**

### Usage

```
mirror-cli protection halt [reason]
```

#### mirror-cli protection resume

**Clear a CLI/API halt. Does not restart jobs.**

### Usage

```
mirror-cli protection resume
```

#### mirror-cli protection status

**Show whether halt is enabled or active**

### Usage

```
mirror-cli protection status
```

### mirror-cli tls

**Manage TLS certificates and secure communication**

Generate certificates and configure secure TLS communication between CLI and server

### Usage

```
mirror-cli tls
```

### Available Subcommands

- **configure-client** - Configure CLI client for TLS communication
- **generate-certs** - Generate TLS certificates for server and client
- **import-cert** - Import custom TLS certificate and key
- **verify** - Verify TLS connection to server

#### mirror-cli tls configure-client

**Configure CLI client for TLS communication**

Configure the CLI to use client certificates for secure communication

### Usage

```
mirror-cli tls configure-client
```

#### mirror-cli tls generate-certs

**Generate TLS certificates for server and client**

Generate self-signed TLS certificates for secure CLI-to-server communication

### Usage

```
mirror-cli tls generate-certs
```

#### mirror-cli tls import-cert

**Import custom TLS certificate and key**

Import your own TLS certificate and private key for the server

### Usage

```
mirror-cli tls import-cert
```

#### mirror-cli tls verify

**Verify TLS connection to server**

Test the TLS connection and certificate validation

### Usage

```
mirror-cli tls verify
```

### mirror-cli users

**Manage users.**

The users command allows you to list, add, and manage users.

### Usage

```
mirror-cli users
```

### Available Subcommands

- **add** - Add a new user.
- **change-password** - Change the current user's password.
- **delete** - Delete a user.
- **list** - List all users.
- **reset-password** - Reset a user's password (admin only).
- **reset-token** - Reset your API token.
- **set-role** - Set a user's role.

#### mirror-cli users add

**Add a new user.**

This command adds a new user with the specified username and password.

### Usage

```
mirror-cli users add
```

#### mirror-cli users change-password

**Change the current user's password.**

### Usage

```
mirror-cli users change-password
```

#### mirror-cli users delete

**Delete a user.**

This command deletes a user from the database.

### Usage

```
mirror-cli users delete [username]
```

#### mirror-cli users list

**List all users.**

This command lists all users.

### Usage

```
mirror-cli users list
```

#### mirror-cli users reset-password

**Reset a user's password (admin only).**

This command allows admins to reset any user's password and generates a new random password.

### Usage

```
mirror-cli users reset-password [username] [flags]
```

### Options

```
      --password-file string   File for the new password, created with mode 0600. Default: a new file in the temp directory
      --yes   Confirm without a prompt, for scripts and runs without a terminal
```

#### mirror-cli users reset-token

**Reset your API token.**

This command revokes all of your existing API tokens and generates a new one.

### Usage

```
mirror-cli users reset-token
```

#### mirror-cli users set-role

**Set a user's role.**

This command sets the role for the specified user.

### Usage

```
mirror-cli users set-role [username] [role]
```

### mirror-cli whoami

**Display the current user's information.**

### Usage

```
mirror-cli whoami
```

---

*Auto generated by spf13/cobra*
