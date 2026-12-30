---
sidebar_position: 1
---

# API Access

TroupeIT provides an API for developers and integrations.

## Requirements

To use the API you need:
- A paid subscription with API access enabled
- An API key generated from Settings

## Generating an API Key

1. Go to **Settings** → **API Keys**
2. Click **Generate New Key**
3. Copy and securely store your API key
4. The key can be used to obtain JWT tokens for API access

:::warning Security
Keep your API key secret. Never share it publicly or commit it to version control.
:::

## API Capabilities

The API allows you to:

- List events and shows
- Get show details and cue lists
- Track current cue position
- Issue or revoke a show's [OSC remote-control token](../running-a-show/osc-remote-control) (stage manager or higher). The usual place to do this is **Setup → Remote Control / OSC** on the show
- Send chat messages
- Integrate with external systems

## Documentation

Full API documentation is available at https://troupeit.com/api/v1/docs when logged in to TroupeIT.

## Rate Limits

API requests are subject to rate limiting. Contact support if you need higher limits for your integration.
