# Obsidian Plugin API Documentation

## Overview
This page documents a mock REST API for the Obsidian Vault system. This API allows developers to programmatically interact with notes in an Obsidian vault.

**Note**: This is a conceptual API created for documentation purposes. It demonstrates how Obsidian could expose its functionality through a REST API.

## Access the Full API Documentation

The complete, interactive API documentation is available on SwaggerHub:

**👉 [View Interactive API Documentation](https://app.swaggerhub.com/apis/student-664-5d5/obsidian-vault-api/1.0.0#/)**

## API Endpoints

This API currently documents two core endpoints:

### 1. GET /vault/notes/{noteId}
**Purpose**: Retrieve a specific note by its unique identifier.

**Parameters**:
- `noteId` (path, required): The unique ID of the note
- `includeBacklinks` (query, optional): Whether to include backlinks in the response

**Response**: Returns the complete note object including title, content, tags, timestamps, and optionally backlinks.

**Use Cases**:
- Fetching note content for display in a custom application
- Retrieving metadata for analysis
- Building integrations with other tools

### 2. POST /vault/notes
**Purpose**: Create a new note in the vault.

**Request Body**:
```json
{
  "title": "My New Note",
  "content": "# My New Note\n\nThis is the content.",
  "tags": ["example", "api"],
  "folder": "Projects/2025
"
}