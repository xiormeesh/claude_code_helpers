# Purpose

This repo is for educational purpose only trying to figure out how Claude Code works.

# How to get the payload

```
$ brew install mitmproxy
$ mitmweb --mode reverse:https://api.anthropic.com --listen-port 8000
$ ANTHROPIC_BASE_URL=http://localhost:8000/ claude
```

# If running on Vertex AI

or if running Claude Code off Vertex

```
$ANTHROPIC_VERTEX_BASE_URL=http://localhost:8000/ claude
```

Note: after brief investigation I was not able to figure out the endpoint for reverse proxy, some poking around with tcpdump suggests it should be `https://us-east5-aiplatform.googleapis.com ` but that does not seem to work, might revisit it at some point.

https://cloud.google.com/vertex-ai/docs/reference/rest

Hint: 
POST https://us-east5-aiplatform.googleapis.com/projects/[project_id]/locations/us-east5/publishers/anthropic/models/claude-sonnet-4@20250514:rawPredict

while it should be 
POST https://us-east5-aiplatform.googleapis.com/v1/projects/[project_id]/locations/us-east5/publishers/anthropic/models/claude-sonnet-4@20250514:rawPredict

Can't pass `v1` to the proxy, so need to think of something else.