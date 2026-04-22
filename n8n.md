# n8n

## Introduction

### Purpose

Describe how to install, operate and use n8n.

n8n - building automated command flows.

### References

- [n8n](https://n8n.io/)
- [n8n Samples and tutorials](https://docs.slack.dev/samples/)

### Vocabulary

- n8n - nodemation

### Overview

- n8n enables you to create automated process flows using pre-made modules, with and without AI.
- There are a lot of pre-made modules,
  - providing access to a number of services, like slack, gitlab, Jira etc.
  - There are also data handling modules, for transformation, filtering etc.
- It will cost 800,-€ per month, for a self-hosted solutions. see [n8n pricing](https://n8n.io/pricing/)
- For testing; You need to register to get an activation key for you local instance.

### TL;DR

- This seems like a fast way to prototype
  - When there are pre-written nodes(code blocks) it is simply add-and-configure
  - It is easy to connect nodes together to set up work flows.
  - Some of the workflows might be more secure/maintainable if moved to lambda functions.
- It might be possible to write you own nodes.
- The language used in the nodes seems to be javascript.
- It is easy to tie in LLM operations.
- Opportunities
  - AWS: Cert mgr, DynamoDB, ELK, IAM, Lambda, S3, SES, SNS, SQS
  - command shell
  - Elasticsearch
  - GitLab (not full API, but the rest can be done via the generic node: HTTP Request)
  - Google: Analytics,  Calendar, Contacts, Docs, Drive, Sheets, Slides, Tasks
  - Grafana: limited? (TODO investigate what it can do)
  - Jira
  - Kibana
  - Npm
  - Postgres
  - RSS Read
  - SSH
  - UptimeRobot

### Usage of n8n

- Who could benefit from n8n?
  - Generally people with some understanding of coding.
- What could n8n be used for?
  - Slack automation
    - annotation of alerts
    - work as a support bot
    - scraping channels and generate statistics
  - gitlab MR automation
    - test renovate MRs (see below)
    - review MRs
  - e-mail organization
  - Jira automation

### Challenges to using n8n￼

- for some reviewing the UI could be a challenge, since you have to look inside each node to understand what is going on.
- With the 'Business' version you get git version control, so that might alleviate this issue.
- Security needs some effort, to ensure there is still control over who is allowed to do what, and that it is possible to trace who did what.

### Alternative to n8n

- make.io
  - It seems to solve the same sort of issues
  - One youtuber showed that n8n has a lot more adoption and that n8n adoption is growing faster that make.io 

### TODO

- webhooks
  - Investigate if webhook messages are authorized before processesing?
    - run tcpdump
    - try to create and send a fake message on behalf of slack
- commands in slack `/n8n`
  - send it to a single flow that will then call a sub-flow depending on the command given, e.g. `/n8n help`
- get notifications each time an alert comes in on a slack channel
- store postgresql on an ebs that can be backed up
- backup and restore flows
- figure out the danger thingy in chrome
- bedrock integration

#### Subjects to test

- slack access
  - post message
  - respond to requests
  - anotate alerts
- gitlab access
  - test out renovate bot things, to find the MRs that can just be merged.
- elasticsearch access
  - LLM analysis on logs
    - only look at the message to keep the token cost down.
- grafana access
  - ?
  - act on high RDS IOPS
    - run investigations, possibly via an iam role?
      - is vacuum running etc
- cloudwatch access
- run aws commands

## Installing n8n 

### Installing n8n in a Local docker version

- https://www.youtube.com/watch?v=6ET3G7GiqZA
- [Docker | n8n Docs](https://docs.n8n.io/hosting/installation/docker/#prerequisites)

### Installing n8n in aws

TODO how to handle security issues.

### configure access for n8n

- [You NEED to Use n8n RIGHT NOW!! (Free, Local, Private)](https://www.youtube.com/watch?v=ONgECvZNI3o)

Certificates

### configure Access to AWS bedrock

[Securely connect Amazon Bedrock to n8n](https://www.youtube.com/watch?v=AY56Mm6UaAg)

Create an IAM user with access to bedrock

- Create Access key
  - Third party service
  - Copy out the access key and secret key.
  - click done
- Create credential on n8n
  - click Credential tab on the main page.
  - Click ‘Create credential’ button in top right corner
  - Search for AWS(IAM)
  - click create
    - Region: eu-west-1
    - Access Key ID: from above
    - Secret Access Key: from above
    - Click Save
      - it should show ‘Connection tested successfully’ a moment later.
    - click the 'X' to close.

### configure Access to slack

[How to Connect Slack to n8n (2025) (Step-by-Step)](https://www.youtube.com/watch?v=qk5JH6ImK0I)

Create the slack app for n8n(I think this is on slack)

- go to the [Slack api page](https://api.slack.com/apps/)
- Create the app
- Copy the Bot User OAuth Token
 - Access Token: paste the token in that field
- Signature Secret: 
- Auths needed
  - chat:write
    - must be invited to the channel.

#### Create credential for n8n slack

- Configure the slack connection in n8n
  - click the ‘Credential’ tab on the front page
    - or '+' in the upper left, if no workflows have been created.
  - click ‘Create credential’ in the top right corner.
  - Find the ‘Slack API’ and click continue
    - go to the [Slack api page](https://api.slack.com/apps/)
  - Access Token
    - In the desired slack app under 'OAuth & Permissions' find the ‘Bot User OAuth Token' and copy that into the 'Access Token’ field
      - Under Settings -> Install App (in the left column of the slack app page)
        - Bot User OAuth Token
  - Signature Secret
    - from slack: Settings -> Basic Information (in the left column of the slack app page)
      - Signing Secret
  - Click ‘Save’
  - Click 'x' to close the credentials window.

#### Configure slack event subscription

TODO 'Slash Commands'
TODO each slash command has its own URL
  I wonder how that works since only one url can be verified?
TODO how can I verify that it is a valid slack package that is recieved?

- [url_verification event](https://docs.slack.dev/reference/events/url_verification/)
- [Developer changelog](https://api.slack.com/changelog/2021-10-api-ip-address-ranges-updated)

- Allow slack webhooks
  - Slack uses IP ranges managed by Amazon Web Services (AWS), as Slack is hosted on AWS. However, Slack does not publish a dedicated or fixed list of IP addresses for its services. Here’s what you should know:
  - 1. AWS IP ranges: Slack traffic can originate from any of the IP ranges used by AWS. You can find the full list here https://docs.aws.amazon.com/vpc/latest/userguide/aws-ip-ranges.html https://ip-ranges.amazonaws.com/ip-ranges.json
  - 2. AWS documentation: To filter specifically for IPs used in Slack’s regions (e.g. us-east-1, ap-south-1), you can parse the JSON using service: AMAZON or service: CLOUDFRONT.
  - 3. Slack does not support static IP allowlisting: Because we use dynamic cloud infrastructure, IPs can change. So Slack doesn’t support allowlisting or firewall configurations based on fixed IPs.

```bash
cat << 'EOF' > generate_ips.sh
#!/bin/bash

echo 'variable "n8n_slack_src_ips_eu_west_1" {'
echo '  type    = list(string)'
echo '  default = ['

curl -s https://ip-ranges.amazonaws.com/ip-ranges.json | \
  jq -r '.prefixes[] | select(.region == "eu-west-1") | .ip_prefix' | \
  awk '{print "    \"" $1 "\","}'

echo '  ]'
echo '}'
EOF

chmod +x generate_ips.sh
./generate_ips.sh > n8n_slack_src_ips_eu_west_1.tf
```

First you need to configure a webhook on you n8n instance

- Configure your security group for you instance to allow the slack IP addresses
  - https://api.slack.com/docs/slack-ip-ranges
- Create a new workflow
- Add 'Webhook' (not the response)
  - HTTP Method: POST
  - Path: slack-messages
  - Authentication: None
  - Respond: When Last Node Finishes
  - Response Data: All Entries

- Go to the Slack App settings
  - go to the [Slack api page](https://api.slack.com/apps/)
- go to Event Subscriptions, under the 'Features' heading in the left pane.
- Toggle "Enable Events" to On
- In the Request URL field, enter your n8n webhook URL:
  - Format: https://your-n8n-domain.com/webhook/slack-messages
    - This URL needs to be publicly accessible (Slack must be able to reach it)


Under Subscribe to bot events, add these events:

message.channels - for public channels
message.groups - for private channels (if needed)
message.im - for direct messages (if needed)


Click Save Changes


#### Verify slack webhook

See the Slack.md for details

## Projects

### First project - Send messages to slack

#### In Slack
- create the slack “application” for n8n to connect to slack
- Create a channel
  - Click the big '+' above the profile picture in the lower left corner
  - Select channel
  - fill out name
  - etc.
- Invite the n8n app to the channel you want to use for testing
  - /invite @n8n
- Get the Channel id
  - Click the channel name
  - In the pop-up window at the very bottom there is a ‘Channel ID: xxx’ with a copy icon, copy that.

#### In slack api

allow chat:write:bot

- OAuth & Permissions
  - Bot Token Scopes
    - chat:write
- Re-install the app

#### In n8n

- Create a workflow
  - Click the ‘workflows’ tab
  - Click ‘Create workflow’ in the upper right corner.
  - and name it ‘send slack message'
  - add manual trigger
  - add slack
    - click +
    - type in slack in search
    - click slack
    - select ‘Send a message’ under ‘Message actions’
    - Fill out the information:
      - Credentials: Slack account
      - Resource: Message
      - Operation: Send
      - Send Message To: Channel
      - Channel: By ID
        - Paste in the channel ID
      - Message Text: first message
      - Click Execute step in the top right of the pop-up
        - You should see a json dump showing the information has been received by slack.
        - Click ‘Back to canvas’ in the upper left.
- Click Save
- Click the ‘Overview’ icon in the left panel, to return to the overview screen.

### Get RSS feeds and use AWS bedrock to filter the data and send it on to slack

- Go to the main page
- Click ‘Create workflow’ in the top right corner
- Add manual trigger
- add RSS Read
  - URL: https://kubernetes.io/feed.xml
- Add Limit
  - Max Items: 3
- Add Basic LLM Chain
  - Source for Prompt: Defin below
  - Prompt: As a DevOps assistant, examine the following text.
  - If the text describes removal, modification, or changes to Kubernetes components, output the text exactly as provided.
  - If it does not contain any such changes, respond only with the literal string: not-important.
  - Text: {{ $json.contentSnippet }}
    - others tried
      - As a devops if the text contain removal or changes to kubernetes components then pass through the text otherwise show the literal 'not-important': {{ $json.contentSnippet }}
      - If {{ $json.contentSnippet }} contains removal or modification of Kubernetes components, output it exactly. Otherwise output not-important.
      - As a devops if the text contain removal or changes to kubernetes components then show the text otherwise show 'not-important': {{ $json.content }}
    - Click ‘Back to canvas’ in the top left corner
- click the ‘Model*’ ‘+' below the 'Basic LLM Chain’
  - Select: AWS Bedrock Chat Model
    - Credentials to connect with: AWS (IAM) account
    - Model Source: On-Demand Models
    - Model: Titan Text G1 - Express
      - (The ‘lite’ could only take 4k tokens)
    - Click Back to Canvas
- Add If
  - {{ $json.text }}
  - is not equal to
  - not-important
- Add Edit Fields (Set)
  - Drag and drop into individual boxes, from Limit:
    - Title
    - Link
    - pubDate
    - content
  - Click back to canvas
- Add Slack: send a message
  - Credentials to connect with: Slack account
  - Resource: Message
  - Operation: Send
  - Send Message To: Channel
  - Channel:
    - by ID
      - get id from slack channel
  - Message Type: Simple Text Message
  - Message Text: Important kubernetes information:  {{ $json.title }}\n{{ $json.link }}\n{{ $json.pubDate }}\n{{ $json.content }}

### Interacting with gitlab - find renovate MRs that has no infracode changes

Outcome: Send a slack message if the MR causes no plan changes, which means it can be merged.

- create a GitLab Personal Access Token with read_api scope (or a broader api scope)
  - Go to the project
  - Settings → Access tokens
    - Click ‘Add new token’ button
    - Token name: n8n-renovate
    - Token description: for n8n to work with renovate MRs
    - Expiration date: leave default (a month from now)
    - Select role: Developer
    - Select scope: api
    - click ‘Create project access token’
  - Get gitlab project and group id
    - In the left sidebar, click Settings → General
      - At the top of the page (in the "General project settings" section), you will see: Project ID: 123456
    - How to use the gitlab API: https://docs.gitlab.com/api/rest/
      - https://docs.gitlab.com/api/merge_requests/
- Go to n8n main page
- Click create workflow
- Add manual trigger
- Add HTTP Request - get MRs with Terraform in them
  - Method: GET
  - URL: https://gitlab.com/api/v4/projects/GITLAB_GROUP%2FREPO_NAME/merge_requests
    - https://gitlab.com/api/v4/projects/GITLAB_GROUP%2FREPO_NAME/jobs
  - Authentication: Predefined Credential Type
  - Credential Type: Gitlab API
  - Gitlab API: Gitlab account
  - Enable 'Send Query Parameters
  - Specify Query Parameters: Using fields Below
    - state : opened
    - labels : renovate
- Add Filter
  - Conditions
    - {{ $json.title }}
    - contains
    - Terraform
- Add HTTP Request - do atlantis plan
  - Method: POST
  - URL: https://gitlab.com/api/v4/projects/{{ $json.project_id }}/merge_requests/{{ $json.iid }}/notes
  - Authentication: Predefined Credential Type
  - Credential Type: Gitlab API
  - Gitlab API: Gitlab account
  - Enable ‘Send Body’
  - Body Content Type: Form Urlencoded
  - Specify Body: Using fields Below
    - Name: body
    - Value: atlantis plan
- Add HTTP Request - look for the response
  - Method: GET
  - URL: https://gitlab.com/api/v4/projects/{{ $json.project_id }}/merge_requests/{{ $json.noteable_iid }}/notes
  - Authentication: Predefined Credential Type
  - Credential Type: Gitlab API
  - Gitlab API: Gitlab account
- Add Limit
  - 1
- Add If
  - {{ $json.body }}
  - is equal to
  - atlantis plan
- True path
  - add Wait - 1 minutes
  - add Edit fields
    - project_id
    - noteable_iid
- False path
  - add slack send a message
    - Fill out the information:
    - Credentials: Slack account
    - Resource: Message
    - Operation: Send
    - Send Message To: Channel
    - Channel: By ID
      - Paste in the channel ID
    - Message Text: first mesage
    - Click Execute step in the top right of the pop-up
      - You should see a json dump showing the information has been received by slack.
    - Click ‘Back to canvas’ in the upper left.
  - add HTTP Request - atlantis unlock
    - Method: POST
    - URL: https://gitlab.com/api/v4/projects/{{ $json.project_id }}/merge_requests/{{ $json.noteable_iid }}/notes
    - Authentication: Predefined Credential Type
    - Credential Type: Gitlab API
    - Gitlab API: Gitlab account
    - Enable ‘Send Body’
    - Body Content Type: Form Urlencoded
    - Specify Body: Using fields Below
      - Name: body
      - Value: atlantis unlock

### Handeling different types of events

- 'challenge' seems to present in the body, when it is a url challenge.
- 'command' seems to present in the body, when it is a '/command'.
- 'event' seems to be present in the body, when it is a mention

### Handling the url challenge - x-slack-signature

```json
[
  {
    "headers": {
      "x-forwarded-for": "REDACTED",
      "x-forwarded-proto": "https",
      "x-forwarded-port": "443",
      "host": "REDACTED",
      "x-amzn-trace-id": "Root=REDACTED",
      "content-length": "129",
      "user-agent": "Slackbot 1.0 (+https://api.slack.com/robots)",
      "accept": "*/*",
      "accept-encoding": "gzip,deflate",
      "content-type": "application/json",
      "x-slack-signature": "REDACTED_v0=REDACTED",
      "x-slack-request-timestamp": "1772486613"
    },
    "params": {},
    "query": {},
    "body": {
      "token": "REDACTED",
      "challenge": "REDACTED",
      "type": "url_verification"
    },
    "webhookUrl": "https://REDACTED/webhook-test/REDACTED",
    "executionMode": "test"
  }
]
```

env: NODE_FUNCTION_ALLOW_BUILTIN=crypto


- [](https://docs.slack.dev/authentication/verifying-requests-from-slack/)
  - [](https://community.n8n.io/t/feature-proposal-hmac-signature-verification-for-webhook-node/223375)
- [Slack credentials](https://docs.n8n.io/integrations/builtin/credentials/slack/#scopes)
- [Slack webhook - verify signature](https://n8n.io/workflows/2009-slack-webhook-verify-signature/)
- [Validating slack slash command request](https://community.n8n.io/t/validating-slack-slash-command-request/95857)
- [Major Update to n8n-autoscaling build! Step by step guide included for beginners.](https://www.reddit.com/r/n8n/comments/1l9mi6k/major_update_to_n8nautoscaling_build_step_by_step/?share_id=o2EXjQmdtHtc14pgZHkZG&utm_content=1&utm_medium=ios_app&utm_name=ioscss&utm_source=share&utm_term=1)
  - [github n8n-autoscaling](https://github.com/conor-is-my-name/n8n-autoscaling)


#### Verifivation code module - with command support /n8ntest

IMPORTANT: the webhook node has to have the options: 'Raw Body' enabled.

- Webhook node:
  - HTTP Method: POST
  - Path: REPLACE_WITH_YOUR_OWN_PATH
    - eg. handle-message
  - Authentication: None
  - Respond: Using 'Respond to Webhook' Node

Content of the 'Code in JavaScript' node:

```js
const crypto = require('crypto');
const signingSecret = 'REPLACE_ME';

const item      = $input.first().json;
const headers   = item.headers;
const slackSig  = headers['x-slack-signature'];
const timestamp = headers['x-slack-request-timestamp'];

// n8n stores rawBody as base64 when Raw Body is enabled — decode it
let rawBody = item.rawBody
  ? Buffer.from(item.rawBody, 'base64').toString('utf8')
  : null;

// Fallback if rawBody is already a plain string (not base64)
if (rawBody && rawBody.startsWith('{') === false && rawBody.startsWith('v0') === false) {
  // looks like it might already be decoded, use as-is
}

if (!rawBody && item.body) {
  const contentType = headers['content-type'] || '';
  if (contentType.includes('application/x-www-form-urlencoded')) {
    rawBody = Object.entries(item.body)
      .map(([k, v]) => `${encodeURIComponent(k)}=${encodeURIComponent(v)}`)
      .join('&');
  } else {
    rawBody = JSON.stringify(item.body);
  }
}

if (!slackSig || !timestamp || !rawBody) {
  throw new Error(`Missing data — slackSig:${!!slackSig} timestamp:${!!timestamp} rawBody:${!!rawBody}`);
}

// Replay attack prevention
const age = Math.floor(Date.now() / 1000) - Number(timestamp);
if (age > 300 || age < -60) {
  throw new Error(`Timestamp out of range (age: ${age}s)`);
}

const sigBaseString = `v0:${timestamp}:${rawBody}`;
const expectedSig = 'v0=' + crypto
  .createHmac('sha256', signingSecret)
  .update(sigBaseString, 'utf8')
  .digest('hex');

if (expectedSig !== slackSig) {
  throw new Error(`Signature mismatch.\nExpected: ${expectedSig}\nGot:      ${slackSig}`);
}

// Pass the full payload downstream
return [{ json: item }];
```

#### verification code module - only webhook not command

```js
const crypto = require('crypto');

const signingSecret = 'REPLACE_ME'; // 🔑 replace this

const item      = $input.first().json;
const headers   = item.headers;
const slackSig  = headers['x-slack-signature'];
const timestamp = headers['x-slack-request-timestamp'];

// Use rawBody if available, otherwise fall back to re-serialized body.
// NOTE: re-serializing only works reliably if Slack sends compact JSON
// with keys in the same order — for url_verification this is fine.
// For production events, rawBody populated via Raw Body option is preferred.
let rawBody = item.rawBody;
if (!rawBody && item.body) {
  rawBody = JSON.stringify(item.body);
}

if (!slackSig || !timestamp || !rawBody) {
  throw new Error(`Missing data — slackSig:${!!slackSig} timestamp:${!!timestamp} rawBody:${!!rawBody}`);
}

// Replay attack prevention (skip during testing if needed)
const age = Math.floor(Date.now() / 1000) - Number(timestamp);
if (age > 300 || age < -60) {
  throw new Error(`Timestamp out of range (age: ${age}s) — possible replay attack`);
}

const sigBaseString = `v0:${timestamp}:${rawBody}`;

const expectedSig = 'v0=' + crypto
  .createHmac('sha256', signingSecret)
  .update(sigBaseString, 'utf8')
  .digest('hex');

if (expectedSig !== slackSig) {
  throw new Error(`Signature mismatch.\nExpected: ${expectedSig}\nGot:      ${slackSig}`);
}

return $input.all();
```

### Support /n8n command in a channel

- [slack: how to implement slash commands](https://docs.slack.dev/interactivity/implementing-slash-commands/)

- [Event Subscriptions](https://docs.slack.dev/apis/events-api/)

- test Open the node and see the Test URL

- [The Events API](https://docs.slack.dev/apis/events-api/)


https://docs.slack.dev/reference/events/app_mention/


in slack: `/invite n8n`

```json
{
  "token": "REDACTED",
  "team_id": "REDACTED",
  "team_domain": "REDACTED",
  "channel_id": "REDACTED",
  "channel_name": "REDACTED-n8n-testing",
  "user_id": "REDACTED",
  "user_name": "REDACTED",
  "command": "/n8ntest",
  "text": "test4 more",
  "api_app_id": "REDACTED",
  "is_enterprise_install": "false",
  "response_url": "https://hooks.slack.com/commands/REDACTED/REDACTED/REDACTED",
  "trigger_id": "REDACTED"
}
```


Command response body

```json
{
  "response_type": "in_channel",
  "text": "<@{{ $json.body.user_name }}> The request for '{{ $json.body.text }}' has been received from channel: {{ $json.body.channel_name }}"
} 
```


```text
Slack  22:48
/n8ntest failed with the error "operation_timeout"
```
(Seems that time had to pass????)


### support @n8n

text in slack channel: `hello @n8n test`



```json
{
  "token": "REDACTED",
  "team_id": "REDACTED",
  "api_app_id": "REDACTED",
  "event": {
    "type": "app_mention",
    "user": "REDACTED",
    "ts": "1772488955.516069",
    "client_msg_id": "REDACTED",
    "text": "hello <@REDACTED> test",
    "team": "REDACTED",
    "blocks": [
      {
        "type": "rich_text",
        "block_id": "sfXum",
        "elements": [
          {
            "type": "rich_text_section",
            "elements": [
              {
                "type": "text",
                "text": "hello "
              },
              {
                "type": "user",
                "user_id": "REDACTED"
              },
              {
                "type": "text",
                "text": " test"
              }
            ]
          }
        ]
      }
    ],
    "channel": "REDACTED",
    "event_ts": "1772488955.516069"
  },
  "type": "event_callback",
  "event_id": "REDACTED",
  "event_time": 1772488955,
  "authorizations": [
    {
      "enterprise_id": null,
      "team_id": "REDACTED",
      "user_id": "REDACTED",
      "is_bot": true,
      "is_enterprise_install": false
    }
  ],
  "is_ext_shared_channel": false,
  "event_context": "REDACTED"
}
```


## Troubleshooting

#### Problem in node 'Switch' Wrong type

```text
Problem in node ‘Switch‘
Wrong type: '[object Object]' is an object but was expecting a string [condition 0, item 0]
```

Fix:

Fix: Use a safer expression
Replace all three conditions with Object.hasOwn:
ConditionExpressionOperatorchallenge{{ Object.hasOwn($json.body, 'challenge') }}is truecommand{{ Object.hasOwn($json.body, 'command') }}is trueevent{{ Object.hasOwn($json.body, 'event') }}is true



---
Required OAuth Scope
ScopeDescriptionchannels:historyRead messages in public channelsgroups:historyRead messages in private channels

Required Event Subscription
In addition to the scope, you must also enable the event in Event Subscriptions → Subscribe to Bot Events:
EventTriggermessage.channelsEvery message in public channelsmessage.groupsEvery message in private channels
---

#### Where to find the signature secret in slack app

Go to api.slack.com/apps
Click on your app
In the left sidebar → Basic Information
Scroll down to "App Credentials" section
Find "Signing Secret" → click "Show"