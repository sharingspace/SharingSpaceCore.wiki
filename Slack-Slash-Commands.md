Slack slash commands are different than the Slack bot settings. A Slack bot is just a Slack webhook that can post to a particular slack channel when a new item is created. 

## Available Commands
#### List Members
`/members <hub subdomain>`
will list the members in a hub.

#### Add Want/Have
`/want <qty> <example text> in:<hub subdomain>`

`/have <qty> <example text> in:<hub subdomain>`

The `<qty>` is optional, and if it's missing, it will default to one.

`/have <example text> in:<hub subdomain>`

is the same as 

`/have 1 <example text> in:<hub subdomain>`

New entries added through the slash command will have all of the exchange types available for that hub selected. (Adding those as an additional parameter would make the commands start to get really unwieldy.)

## Server Setup

Slack users have to be mapped to the Anyshare user (so we know that slack user @rob is Anyshare user community@massmosaic.com), which we currently do manually, but should build an interface for hub admins to use. We probably don't want users to edit their own slack username settings, since that could allow people to post as someone else using the slash commands.

This slack username field is stored on the `community_users` pivot table, because it is specific to the relationship between the community and the user. We don't store it in the user's primary `users` table record because some users will have different slack usernames across multiple slack teams.


## Setup (Slack room admin + hub admin)
### Set up the Slash Commands in Slack

In your Slack team's integrations section, go to Browse Apps > Custom Integrations > Slash Commands and create THREE new slash commands: one for `/want`, one for `/have` and one for `/members`.

### Staging

| Command  | URL  |
|---|---|
| `/want`  |  `https://anyshare-dev.com/api/v1/slack/entry/want` |
| `/have`  |  `https://anyshare-dev.com/api/v1/slack/entry/have` |
| `/members` | `https://anyshare-dev.com/api/v1/slack/members`|

### Production

| Command  | URL  |
|---|---|
| `/want`  |  `https://anysha.re/api/v1/slack/entry/want` |
| `/have`  |  `https://anysha.re/api/v1/slack/entry/have` |
| `/members` | `https://anysha.re/api/v1/slack/members`|

Users will need to grab the tokens Slack creates for each of the slash commands and enter them into the Advanced Hub Settings.