# gemini-upload-mcp

MCP server that:
- generates images with Gemini,
- saves them locally,
- uploads image files to an API endpoint using `x-api-key` and/or Bearer token.

## Features

- `generate_image`: prompt -> image file on disk
- `upload_image`: local file -> upload API
- `generate_and_upload`: do both in one call
- Optional static MCP auth via `MCP_STATIC_API_KEY`

## 1) Create upload API with static API key

Your upload API should:
- accept `multipart/form-data` with field `image`
- validate an `x-api-key` header against a server-side secret
- return JSON with uploaded file URL/path

Example validation logic (pseudo):

```ts
const incoming = req.headers["x-api-key"];
if (!incoming || incoming !== process.env.UPLOAD_X_API_KEY) {
  return res.status(401).json({ ok: false, message: "Invalid API key" });
}
```

## 2) Environment setup

Copy env template:

```bash
cp .env.example .env
```

Set required values:
- `GEMINI_API_KEY` (required)
- `UPLOAD_ENDPOINT` (optional if default fits)
- `UPLOAD_X_API_KEY` (recommended)
- `MCP_STATIC_API_KEY` (optional, enables per-tool auth)

When `MCP_STATIC_API_KEY` is set, pass `mcp_api_key` in tool arguments.

## 3) Local development

```bash
npm install
npm run build
npm start
```

## 4) Publish as public npm package

Use a unique package name in `package.json` (often scoped, e.g. `@yourname/gemini-upload-mcp`), then:

```bash
npm login
npm publish --access public
```

If unscoped name is already taken, rename package and publish again.

## 5) MCP configuration examples

### Claude Desktop

Add to Claude MCP config:

```json
{
  "mcpServers": {
    "gemini_upload_mcp": {
      "command": "npx",
      "args": ["-y", "gemini-upload-mcp"],
      "env": {
        "GEMINI_API_KEY": "your_google_ai_studio_key",
        "UPLOAD_ENDPOINT": "https://your-domain.com/api/upload-public",
        "UPLOAD_X_API_KEY": "your_upload_static_api_key",
        "MCP_STATIC_API_KEY": "your_mcp_static_key"
      }
    }
  }
}
```

### Cursor

Add server entry in Cursor MCP settings (same command/env pattern):

```json
{
  "gemini_upload_mcp": {
    "command": "npx",
    "args": ["-y", "gemini-upload-mcp"],
    "env": {
      "GEMINI_API_KEY": "your_google_ai_studio_key",
      "UPLOAD_ENDPOINT": "https://your-domain.com/api/upload-public",
      "UPLOAD_X_API_KEY": "your_upload_static_api_key",
      "MCP_STATIC_API_KEY": "your_mcp_static_key"
    }
  }
}
```

### ChatGPT and other MCP clients

For any MCP-compatible client, use:
- command: `npx`
- args: `["-y", "gemini-upload-mcp"]`
- env: same variables as above

## 6) Tool usage examples

### `generate_image`

```json
{
  "prompt": "A modern office desk with laptop and coffee, realistic lighting",
  "output_path": "/tmp/desk.png",
  "model": "gemini-3.1-flash-image-preview",
  "mcp_api_key": "your_mcp_static_key"
}
```

### `upload_image`

```json
{
  "image_path": "/tmp/desk.png",
  "endpoint": "https://your-domain.com/api/upload-public",
  "x_api_key": "your_upload_static_api_key",
  "mcp_api_key": "your_mcp_static_key"
}
```

### `generate_and_upload`

```json
{
  "prompt": "Marketing banner with blue gradient and abstract waves",
  "output_path": "/tmp/banner.png",
  "endpoint": "https://your-domain.com/api/upload-public",
  "x_api_key": "your_upload_static_api_key",
  "mcp_api_key": "your_mcp_static_key"
}
```

## Notes

- Keep all keys in env, never hardcode in source.
- Use HTTPS endpoints in production.
- Rotate static keys periodically.
