# Examples

## Automated Processing
1. Upload document to Paperless-ngx
2. Let Paperless-AI analyze it

## Manual Processing
1. Open web interface
2. Select document
3. Click Analyze

## Using AI Chat
1. Navigate to "/chat"
2. Enter queries about document content

## Using Webhooks
1. Setup the workflow in paperless-ngx (Trigger)
    - Triggertype: When document is added

2. Setup the workflow in paperless-ngx (Action)
    - Webhook-URL: http://your-paperless-ai-instance/api/webhook/document
    - Webhook-Parameter: url | {doc_url}
    - Webhook-Head: x-api-key | your paperless-ai api key from settings tab

3. Upload a document to paperless-ngx and it will trigger the webhook for direct processing of the file.