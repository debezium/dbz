# GitHub Issue Viewer

Interactive web-based tool for viewing and managing GitHub issues with project field editing.

## Features

- View issues created or receiving a new comment in the last N days (configurable)
- Filter by state (Open/Closed/All)
- Edit labels, project fields (Iteration, Stable Iteration, Product Iteration, Status)
- Add comments to issues
- Render GitHub-flavored Markdown in descriptions and comments, including tables, task lists, code blocks, and images
- Auto-loads projects and fields

## Quick Start

1. Open `issue-viewer.html` in your browser
2. Enter repository (e.g., `debezium/dbz`)
3. Enter GitHub token with `repo` and `project` write permissions
4. Select project and days lookback
5. Click "Fetch Issues"

## GitHub Token

Create a Personal Access Token with these scopes:
- `repo` (write) - for labels and comments
- `project` (write) - for project fields

Generate at: GitHub Settings → Developer settings → Personal access tokens

## Usage

- Click issue to view details
- Click "✏️ Edit Issue" to modify labels, project fields, or add comments
- Project fields load automatically
- Changes save immediately

That's it!

The **Ignore newly created issues linked to a pull request** option excludes recent issues with a linked closing pull request. It requires a GitHub token. The triage buttons add or remove the `to triage` label on the currently loaded issue list; they require a token with issue write access and an existing repository label. Individual failures are reported in the status bar.

Markdown rendering uses locally bundled Marked 18.4.2 and DOMPurify 3.5.1; their licenses are in `vendor/`.
