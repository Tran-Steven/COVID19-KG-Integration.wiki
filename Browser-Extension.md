# Browser Extension

COVID19-KG-Integration includes a Chrome extension that connects the local knowledge-graph backend with ChatGPT.

The current extension focuses primarily on **pre-generation prompt grounding** and inspection of retrieved knowledge-graph context.

The more complete post-generation response-verification pipeline exists in the backend API but is not yet fully surfaced in the extension UI.

## Current Capabilities

The extension currently supports:

- detecting the ChatGPT prompt composer
- retrieving knowledge-graph context for user messages
- displaying linked entities and relationships
- displaying grounding context
- augmenting the current ChatGPT prompt with KG evidence
- restoring the original prompt after augmentation
- communicating with the local FastAPI backend

The extension does **not currently** automatically annotate each factual claim in ChatGPT's generated response with verification labels.

Post-generation verification is available separately through:

```text
POST /kg/verify-response
```

## Architecture

```text
ChatGPT
   |
   v
contentScript.js
   |
   | Chrome runtime messages
   v
background.js
   |
   | HTTP
   v
FastAPI
localhost:8000
   |
   v
Neo4j Knowledge Graph
```

Two main backend routes are used by the extension:

```text
/kg/context
/kg/augment
```

## Installation

First start the project:

```bash
./run.sh
```

The backend should become available at:

```text
http://localhost:8000
```

Then install the extension.

### Chrome

1. Open:

```text
chrome://extensions
```

2. Enable **Developer mode**

3. Select **Load unpacked**

4. Select the root directory of the repository:

```text
COVID19-KG-Integration/
```

5. Open ChatGPT.

The extension supports:

```text
https://chatgpt.com/*
https://chat.openai.com/*
```

## Extension Interface

When the extension loads on ChatGPT, it creates a small floating:

```text
KG
```

button near the bottom-right corner of the page.

Selecting the button opens the **COVID-19 Knowledge Graph** panel.

The panel includes:

```text
Ground current prompt
Restore original

Status
Query
Entities
Relation
Grounding context
```

## Grounding the Current Prompt

Enter a normal prompt into ChatGPT.

For example:

```text
Does remdesivir treat COVID-19?
```

Before submitting it, open the KG panel and select:

```text
Ground current prompt
```

The extension sends the prompt to:

```text
POST /kg/augment
```

The backend:

1. interprets the query
2. retrieves relevant graph evidence
3. verifies the proposition where possible
4. constructs grounding context
5. produces an augmented prompt

The extension then replaces the text currently in the ChatGPT composer with the augmented version.

## Augmented Prompt

The generated prompt contains the original user query together with knowledge-graph context.

The extension recognizes markers such as:

```text
=== ORIGINAL USER QUERY ===
```

and:

```text
=== KNOWLEDGE GRAPH CONTEXT ===
```

These markers allow it to distinguish the user's original question from the added grounding material.

The augmented prompt is then sent to ChatGPT normally by the user.

The extension does not directly modify the language model itself.

Instead, it supplies additional external evidence through the prompt.

## Restore Original

After grounding a prompt, the panel enables:

```text
Restore original
```

Selecting this restores the prompt that existed before KG augmentation.

This allows the user to inspect or compare the augmented prompt without permanently replacing their draft.

## Grounding Panel

After a knowledge-graph request, the panel can display several pieces of information.

### Query

The original query being analyzed.

Example:

```text
Query: Does remdesivir treat COVID-19?
```

### Entities

The panel displays the highest-ranked linked knowledge-graph candidate for each recognized entity.

An entry may look conceptually like:

```text
Remdesivir (CHEMBL4065616)
COVID-19 (MONDO:0100096)
```

### Relation

If a graph relationship is resolved, the panel displays the highest-ranked relationship.

Otherwise it displays:

```text
Relation: unresolved
```

### Grounding Context

The expandable **Grounding context** section exposes the context returned from the backend.

This may include:

```text
verification information
source-backed graph evidence
historical evidence
WHO evidence
entity and relationship context
```

This view is mainly useful for understanding what evidence is being supplied to ChatGPT.

## Automatic User-Message Inspection

The content script also watches the ChatGPT page for new user messages.

When the latest user message changes, the extension can automatically send the user query to:

```text
POST /kg/context
```

The returned evidence is displayed in the floating KG panel.

This means the panel can inspect the knowledge-graph context associated with the user's submitted question even when the user did not manually ground the prompt first.

## Avoiding Duplicate Augmentation

The extension checks whether the current composer already contains the KG augmentation markers.

If the prompt is already grounded, the extension does not ground it again.

Instead, the panel reports:

```text
The current prompt is already grounded
```

This prevents repeatedly nesting knowledge-graph context inside the same prompt.

## Backend Communication

The extension content script does not directly call the local backend.

Instead, it sends Chrome runtime messages to:

```text
background.js
```

The service worker maps two message types:

```text
GET_KG_CONTEXT
    ->
/kg/context
```

and:

```text
GET_KG_AUGMENTATION
    ->
/kg/augment
```

The backend URL is currently:

```text
http://localhost:8000
```

The background service then returns the backend response to the content script.

## Manifest

The extension uses:

```text
Manifest V3
```

The current manifest declares access to:

```text
http://localhost:8000/*
http://127.0.0.1:8000/*
https://chatgpt.com/*
https://chat.openai.com/*
```

The extension consists primarily of:

```text
manifest.json
background.js
contentScript.js
popup/
images/
```

## Browser Action Popup

Selecting the extension icon in the Chrome toolbar opens a small popup.

The popup currently provides basic project identification and a link to the GitHub repository.

Most interactive KG functionality is provided by the floating panel injected directly into ChatGPT rather than by this toolbar popup.

## Current Prompt-Grounding Flow

```text
User types prompt
       |
       v
Extension reads composer
       |
       v
GET_KG_AUGMENTATION
       |
       v
background.js
       |
       v
POST /kg/augment
       |
       v
FastAPI retrieves KG evidence
       |
       v
Augmented prompt returned
       |
       v
Extension replaces composer text
       |
       v
User submits grounded prompt
       |
       v
ChatGPT generates response
```

## Current Context-Inspection Flow

```text
User submits message
       |
       v
MutationObserver detects latest
user message
       |
       v
GET_KG_CONTEXT
       |
       v
POST /kg/context
       |
       v
KG evidence retrieved
       |
       v
Floating panel displays
entities / relation / context
```

## Post-Generation Verification

The backend also implements a more complete response-verification endpoint:

```text
POST /kg/verify-response
```

This endpoint can:

- extract factual claims from an LLM response
- verify each claim independently
- use the original question as context when appropriate
- return evidence and confidence
- aggregate claim-level results

However, the current browser extension does not automatically send ChatGPT assistant responses to this endpoint.

The current extension therefore should be described as providing:

```text
prompt grounding
+
query evidence inspection
```

rather than as a finished inline fact-checking interface for generated responses.

## Intended Future Integration

A future extension interface could connect ChatGPT responses directly to:

```text
/kg/verify-response
```

and display claim-level results such as:

```text
SUPPORTED
CONTRADICTED
INSUFFICIENT_EVIDENCE
NOT_VERIFIABLE_WITH_CURRENT_KG
```

directly alongside the corresponding response text.

Possible future UI features include:

- claim-level verification badges
- expandable source evidence
- provenance links
- confidence details
- highlighting claims requiring attention
- response-level grounding summaries

These features are future interface work; they should not be interpreted as functionality already present in the current extension.

## Troubleshooting

### Knowledge Graph Unavailable

If the panel shows:

```text
Knowledge graph unavailable
```

verify that the backend is running:

```bash
curl -s http://localhost:8000/health
```

Expected:

```json
{"status":"ok"}
```

If needed, restart the project:

```bash
./run.sh
```

### Prompt Editor Not Found

If the extension reports:

```text
ChatGPT prompt editor was not found
```

reload the ChatGPT page.

The extension locates the composer using several selectors because the ChatGPT interface may use either textarea or content-editable elements.

### No Matching KG Evidence

A message such as:

```text
No matching KG evidence
```

does not mean that the user's claim is false.

It means that the current graph retrieval did not return matching evidence for that query.

The project's verification pipeline intentionally distinguishes absence of evidence from contradiction.

## Development Notes

The extension is tightly coupled to the ChatGPT web interface.

Changes to ChatGPT's DOM structure may therefore require updates to:

```text
contentScript.js
```

The content script currently searches for prompt elements using several possible selectors and watches the page through a `MutationObserver`.

The backend interface is less dependent on ChatGPT and can also be used independently through FastAPI.

## Related Wiki Pages

- [System Architecture](System-Architecture)
- [Knowledge Graph Construction](Knowledge-Graph-Construction)
- [Verification Pipeline](Verification-Pipeline)
- [API Reference](API-Reference)
- [Reproducibility](Reproducibility)
- [Limitations and Future Work](Limitations-and-Future-Work)