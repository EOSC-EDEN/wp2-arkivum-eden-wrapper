# EOSC-EDEN Wrapper | Partner Quick Start Guide

## What is the EDEN Wrapper?

The EDEN Wrapper provides a partner-facing API for submitting files to Arkivum services for automated analysis.

It manages the underlying processing workflow, including submission, monitoring and result collection, so partners do not need to call individual Arkivum services directly.

> **This project is a work in progress.**

The current **File Data Quality** service provides:

- file format identification
- fixity and checksum collection
- virus scanning
- technical metadata extraction

Results are available as **JSON**.

## Summary: Partner workflow

The EDEN Wrapper handles the underlying ingest, service calls, result collection and temporary processing resources. Partners only need to manage their input files, operation IDs and returned results.

A typical partner workflow is:

1. **Request EDEN Wrapper access** and receive your credentials and environment details.
2. **Obtain an access token**.
3. **Upload your file**, or identify its existing ingest path.
4. **Submit a `file-data-quality` request**.
5. Save the returned **`operationId`**.
6. **Poll the status endpoint** until processing is complete.
7. **Retrieve the results** in JSON format.
8. Use the returned fixity, virus-scan, file-format and metadata information as part of your EDEN workflow.

The processing flow, after access and authentication, is:

```text
Upload or identify source file
          |
          v
Submit File Data Quality request
          |
          v
Receive operationId
          |
          v
Poll operation status
          |
          v
Processing completes
          |
          v
Download JSON
```

## Prerequisites
The commands in this document use CURL, which is commonly used to make HTTP calls from a terminal instance.

## 1. Request access

Access to the EDEN Wrapper API is provided using a dedicated service account and client credentials.

Before using the wrapper, sign-up at [https://docs.google.com/forms/d/1kDabnoyT7LsNsdNxCotgrQDlDQqAfmTzhy4WEnIgPxM/edit] to request **EDEN Wrapper API access**. Please provide:

- your name
- your organisation
- the EDEN project or integration you are working on

Once approved, you will receive:

- The wrapper API address.
- Your assigned environment (tenant). This guide uses `eden01` as an example.
- Your authentication credentials (client ID and client secret).

Keep passwords, client secrets and access tokens secure. Consider using a password manager.

Available environments: [eden01, eden02, eden03]

## 2. Authenticate

Wrapper requests must include a Keycloak access token. Open a terminal and set your connection details:

```bash
export TOKEN_URL='https://auth.e06.ie.dev.arkivum.org/auth/realms/[environment_here]/protocol/openid-connect/token'
export API_BASE_URL='https://[environment_here].e06.ie.dev.arkivum.org/api/wrapper'
export CLIENT_ID='svc-[client-id]'
```

Your assigned environment may be `eden01`, `eden02` or `eden03`. Ensure that both `TOKEN_URL` and `API_BASE_URL` correspond to your assigned environment.

Enter your client secret securely:

```bash
read -r -s CLIENT_SECRET
export CLIENT_SECRET
printf '\n'
```

Request an access token:

```bash
export ACCESS_TOKEN="$(
  curl -sS \
    -X POST "$TOKEN_URL" \
    -H 'Content-Type: application/x-www-form-urlencoded' \
    --data-urlencode 'grant_type=client_credentials' \
    --data-urlencode "client_id=$CLIENT_ID" \
    --data-urlencode "client_secret=$CLIENT_SECRET" |
  jq -r '.access_token // empty'
)"
```

Access tokens are short-lived. If a request returns `401 Unauthorized`, obtain a fresh access token and retry. For large directory uploads, a token may expire before the batch finishes.

## 3. Upload a file

If your file is not already available in the configured Arkivum ingest location, you can upload it using the following request:

```bash
curl -X POST \
  "$API_BASE_URL/wrapper-requests/upload" \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -F "file=@demo/eden-example.csv" \
  -F "folder=EDEN/demo" \
  -F "locationId=eden01-ingest"
```

The `folder` parameter specifies where the file will be stored within your tenant's ingest location. You can choose any destination folder name or path that suits your project; it does not need to match a folder on your own computer.

To upload more than one file, repeat the upload request for each file. Use the same `folder` value if you want to assess those files together in Step 4.

A successful upload returns HTTP `200 OK` and information about the file, including its `ingestPath`:

```json
{
  "folder": "EDEN/demo",
  "filename": "metadata-example.csv",
  "size": 123456,
  "ingestPath": "EDEN/demo/demo/eden-example.csv"
}
```

You can also upload an entire directory recursively while preserving its folder structure. This Bash/Zsh-compatible example uploads files from a local `format-corpus` directory:

```bash
find "demo/eden-test-dataset" -type f ! -name '.DS_Store' -print0 |
while IFS= read -r -d '' file; do
  relative="${file#demo/eden-test-dataset/}"
  subfolder="$(dirname "$relative")"
  target="EDEN/demo/eden-test-dataset"

  if [ "$subfolder" != "." ]; then
    target="$target/$subfolder"
  fi

  echo "Uploading: $file"

  curl -sS -X POST \
    "$API_BASE_URL/wrapper-requests/upload" \
    -H "Authorization: Bearer $ACCESS_TOKEN" \
    -F "file=@$file" \
    -F "folder=$target" \
    -F "locationId=eden01-ingest" \
    -w '\nHTTP %{http_code}\n'

  sleep 1
done
```

For a **single-file assessment**, keep the returned `ingestPath` (for example, `EDEN/demo/example.pdf`). For a **multi-file assessment**, use the shared folder path instead (for example, `EDEN/demo`), so the assessment targets the files in that folder. See Step 4 for an example.

For large datasets or bulk uploads, uploading directly to your tenant's S3 ingest bucket using a tool such as Cyberduck may be more efficient. Contact your Arkivum representative for assistance with direct S3 access.

The wrapper upload endpoint has a stated **10 GB per-file limit**. Confirm the applicable limit with Arkivum when planning larger transfers, and ask about alternative upload methods for larger files.

If the file is already in the agreed ingest location, you can skip this step and use its existing ingest path.

**Note:** Uploading a file that already exists at the destination may return an error. Keep the `file=@...` syntax in the multipart form request; it identifies the file to upload.

## 4. Request a Data Quality Assessment

Submit a request to `POST /wrapper-requests`. For example:

```bash
curl -X POST \
  "$API_BASE_URL/wrapper-requests" \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "service": "file-data-quality",
    "source": {
      "ingestPath": "EDEN/demo/eden-example.csv"
    },
    "options": {
      "unpack": false,
      "extractContent": false,
      "isArchive": false
    },
    "output": {
      "format": "JSON"
    }
  }'
```

The example above assesses **one file**. To assess **multiple files uploaded to the same folder**, set `source.ingestPath` to that folder rather than to an individual filename. For example, if you uploaded several files using `folder=EDEN/demo`, use:

```json
{
  "source": {
    "ingestPath": "EDEN/demo"
  }
}
```

The request is asynchronous. If accepted, the wrapper returns HTTP `202 Accepted` and an `operationId`:

```json
{
  "operationId": "ce93b18c-91cf-425d-8fd7-4c8b7b040c59",
  "service": "file-data-quality",
  "status": "WAITING_ON_ARKIVUM"
}
```

Keep the `operationId`; you will use it to check progress and retrieve the results.

For the examples below, set the returned operation ID:

```bash
export OPERATION_ID='ce93b18c-91cf-425d-8fd7-4c8b7b040c59'
```

### Processing options

| Option | Meaning |
|---|---|
| `unpack` | Unpack supported archive content during processing |
| `extractContent` | Extract zips found within the file |
| `isArchive` | Set this to `true` when the source is a single archive file |
| `output.format` | Return results as `JSON` |

## 5. Check progress

Use the `operationId` returned when you submitted the request:

```bash
curl \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  "$API_BASE_URL/wrapper-requests/$OPERATION_ID"
```

Processing is asynchronous, so the result may not be available immediately.

A completed request looks like this:

```json
{
  "operationId": "ce93b18c-91cf-425d-8fd7-4c8b7b040c59",
  "operations": [
    "fixity",
    "virus-scan",
    "metadata"
  ],
  "status": "COMPLETED",
  "resultAvailable": true
}
```

Wait until:

```text
status = COMPLETED
resultAvailable = true
```

before requesting the results.

If you want to poll automatically:

```bash
POLL_INTERVAL="${POLL_INTERVAL:-5}"

while true; do
  RESPONSE=$(curl -sS \
    "$API_BASE_URL/wrapper-requests/$OPERATION_ID" \
    -H "Authorization: Bearer $ACCESS_TOKEN" \
    -H 'Accept: application/json')

  echo "$RESPONSE"

  STATUS=$(echo "$RESPONSE" | jq -r '.status')

  case "$STATUS" in
    COMPLETED|FAILED|CANCELLED)
      break
      ;;
  esac

  sleep "$POLL_INTERVAL"
done
```

## 6. Retrieve the results

When processing has completed:

```bash
curl \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  "$API_BASE_URL/wrapper-requests/$OPERATION_ID/results"
```

Results are returned in the format requested when the operation was submitted.

Instead of printing the result in the terminal, it can be saved directly:

```bash
curl -sS \
  "$API_BASE_URL/wrapper-requests/$OPERATION_ID/results" \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Accept: */*' \
  -o "wrapper-result-${OPERATION_ID}.json"
```

## 7. Result contents

The File Data Quality result includes file format identification, virus-scan results and other relevant metadata.

Where available, the metadata can contain recognised format identifiers such as:

```json
{
  "fileFormat": {
    "identifiers": [
      {
        "scheme": "PRONOM",
        "value": "fmt/...",
        "uri": "..."
      },
      {
        "scheme": "IANA",
        "value": "application/pdf",
        "uri": "..."
      }
    ]
  }
}
```

This allows a partner to determine the detected file format alongside the other data-quality information returned for the file.

Fields with null or empty values may be omitted from the response.

## 8. Common errors

| HTTP status | Meaning |
|---|---|
| `400` | The request is invalid or contains missing or incorrect parameters. |
| `401` | Authentication has failed, or the access token is missing, invalid or expired. |
| `403` | Access has been denied by the application or an upstream security component. |
| `404` | The requested endpoint, operation or resource could not be found. |
| `409` | A request conflicts with the current state of an operation, such as results not yet being available. |
| `5xx` | The wrapper or an underlying service encountered an error. |

If you repeatedly receive `401` or `403`, contact your EDEN or Arkivum project contact and provide the environment and account you are using.

Do not include your password, client secret or bearer token in a support request.

## 9. Contact information

For assistance setting up your organisation or users with the EDEN Wrapper, contact [nicholas.reid@arkivum.com](mailto:nicholas.reid@arkivum.com).

## Appendix A. URLs

The following URLs and API endpoints are used in the examples in this guide.

| Purpose | URL |
|---|---|
| Keycloak token endpoint | `https://auth.e06.ie.dev.arkivum.org/auth/realms/eden01/protocol/openid-connect/token` |
| EDEN Wrapper API base URL | `https://eden01.e06.ie.dev.arkivum.org/api/wrapper` |
| Upload a file | `https://eden01.e06.ie.dev.arkivum.org/api/wrapper/wrapper-requests/upload` |
| Submit a Data Quality Assessment | `https://eden01.e06.ie.dev.arkivum.org/api/wrapper/wrapper-requests` |
| Check operation status | `https://eden01.e06.ie.dev.arkivum.org/api/wrapper/wrapper-requests/{operationId}` |
| Retrieve operation results | `https://eden01.e06.ie.dev.arkivum.org/api/wrapper/wrapper-requests/{operationId}/results` |
| Retrieve OpenAPI documentation | `https://eden01.e06.ie.dev.arkivum.org/api/wrapper/api-docs` |

The URLs above are for the example environment used in this guide. The exact authentication and wrapper URLs may differ depending on the environment or tenant provided during onboarding.

## Appendix B. API Docs

You can retrieve the OpenAPI specification using:

```bash
curl -sS \
  "$API_BASE_URL/api-docs" \
  -H "Authorization: Bearer $ACCESS_TOKEN" | jq .
```
