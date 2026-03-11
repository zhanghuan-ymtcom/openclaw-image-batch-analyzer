# openclaw-image-batch-analyzer
OpenClaw image tool cannot analyze local images on mapped drive + imageModel provider/OAuth mismatch
（第1/2条）OpenClaw 官方仓库 Issue 文案（复制粘贴到 GitHub Issue 里）

标题建议：image tool cannot analyze local images on mapped drive + imageModel provider/OAuth mismatch

正文如下（原样粘贴）：

──

I’m trying to build a batch folder image analyzer workflow in OpenClaw:

1. Scan a local folder for images (jpg/png/webp)
2. Call the built-in image tool on each image
3. Output a CSV/Markdown report

In practice, the built-in image tool fails in two ways:

• It refuses to read images located on a mapped network drive (e.g. S:\...) with:
• Local media path is not under an allowed directory
• When switching agents.defaults.imageModel.primary to an OAuth-authenticated provider (Codex), I hit:
• No API key found for provider "openai"... (when imageModel points to openai/* models)
• Image model failed (openai-codex/gpt-5.4): {"detail":"Instructions are required"} (when imageModel points to openai-codex/*)

This makes it hard to implement batch folder image analysis without either:

• copying files into a special allowed directory, or
• using external OCR tooling.

Environment

• OpenClaw: 2026.3.8
• OS: Windows
• Gateway: local loopback
• Auth:
• openai-codex:default via OAuth (works)
• no OpenAI API key configured

Use case

Batch process ~30+ attendance/photos/scanned forms (often handwritten) stored under a mapped network drive folder.

The desired workflow is:

• Analyze <folder> → recursively process images → write _analysis/raw.jsonl, _analysis/images.csv, _analysis/report.md.

Steps to Reproduce

1. Ensure a mapped drive exists, e.g. S: pointing to a network share.
2. Place any .jpg image under a folder such as:

• S:\...\some_folder\image.jpg

3. In OpenClaw, call the built-in image tool with a local path on the mapped drive.

Observed

The tool errors:

Local media path is not under an allowed directory: S:\...\image.jpg

4. Copy the same image to a normal local workspace folder (e.g. D:\...\clawd\inbox\image.jpg).
5. Configure imageModel:

• agents.defaults.imageModel.primary = openai/gpt-4o-mini

Observed

Because only Codex OAuth is configured, image fails with:

No API key found for provider "openai". You are authenticated with OpenAI Codex OAuth.
...

6. Switch imageModel to OAuth provider:

• agents.defaults.imageModel.primary = openai-codex/gpt-5.4

Observed

image fails with:

Image model failed (openai-codex/gpt-5.4): {"detail":"Instructions are required"}

7. Attempt to add instructions under config:

• agents.defaults.imageModel.instructions = "..."

Observed

Config validation fails:

Config validation failed: agents.defaults.imageModel: Invalid input

Expected Behavior

• Either:

1. Provide a documented config option to allow local media paths (e.g. allowlist directories), including mapped drives, OR
2. Make mapped drives work the same as local directories when the process has OS permission.

• For imageModel:
• The documentation should clarify what model providers are supported by the built-in image tool.
• If openai-codex/* is supported, it should not require an undocumented instructions field, or the schema should allow configuring it.

Why this matters

OpenClaw already has a built-in image tool and a separate imageModel config; enabling batch folder image analysis is a very common local automation need (photo libraries, scanned forms, posters, product images).

Right now:

• mapped drives are a co
