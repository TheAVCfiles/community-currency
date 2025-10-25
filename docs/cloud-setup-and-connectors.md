# Cloud Environment Setup and MCP Connector Notes

## Google Cloud Platform Instance Setup

To configure `gcloud` to use the `coherent-span-464519-i9` project and provision a GPU-enabled Compute Engine instance named `emergency-sprint`, run the following commands:

```bash
gcloud config set project coherent-span-464519-i9

gcloud compute instances create emergency-sprint \
  --zone=us-central1-a \
  --machine-type=n1-standard-16 \
  --accelerator=type=nvidia-tesla-v100,count=1 \
  --image-family=pytorch-latest-gpu \
  --image-project=deeplearning-platform-release \
  --boot-disk-size=500GB \
  --boot-disk-type=pd-ssd \
  --preemptible
```

The configuration above selects a preemptible VM with a Tesla V100 GPU and a 500 GB SSD boot disk. Ensure that the quota for GPUs in the specified zone is sufficient before provisioning the instance.

## Using Connectors and Remote MCP Servers

OpenAI models can be extended with additional capabilities via connectors and remote MCP servers. These tools are configured through the Responses API using the built-in `mcp` tool type.

### Remote MCP Servers

Remote MCP servers require a `server_url` and may also require an OAuth access token provided in the `authorization` field. Example usage with the Responses API:

```bash
curl https://api.openai.com/v1/responses \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -d '{
    "model": "gpt-5",
    "tools": [
      {
        "type": "mcp",
        "server_label": "dmcp",
        "server_description": "A Dungeons and Dragons MCP server to assist with dice rolling.",
        "server_url": "https://dmcp-server.deno.dev/sse",
        "require_approval": "never"
      }
    ],
    "input": "Roll 2d4+1"
  }'
```

### Connectors

Connectors use a `connector_id` instead of `server_url` and also accept an OAuth access token via the `authorization` field. Example with the Dropbox connector:

```bash
curl https://api.openai.com/v1/responses \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -d '{
    "model": "gpt-5",
    "tools": [
      {
        "type": "mcp",
        "server_label": "Dropbox",
        "connector_id": "connector_dropbox",
        "authorization": "<oauth access token>",
        "require_approval": "never"
      }
    ],
    "input": "Summarize the Q2 earnings report."
  }'
```

Review approval requirements carefully when enabling MCP tools, especially for actions that may handle sensitive data. Approval policies can be enforced using the `require_approval` parameter to maintain oversight of data shared with third-party services.
