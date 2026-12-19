# AI Blog & Multi-Channel Social Media Automation (n8n)

An automated content generation and multi-platform publishing pipeline built in n8n. This system fetches content topics and dynamic prompts from Google Sheets, generates full-length SEO-formatted blog articles via LLM agents, reformats the content for social channels (X/Twitter, LinkedIn, Facebook, and YouTube), and prepares drafts for publication.

---

## The Problem
Content creators, solopreneurs, and marketing teams spend hours manually reformatting a single topic or article into platform-specific formats (long-form blog posts, Twitter threads, LinkedIn narratives, and video scripts), creating a bottleneck in consistent content output.

---

## How It Works

```text
[Google Sheets Trigger / Manual Execution]
                  │
                  ▼
         [Fetch Pending Topic]
                  │
                  ▼
      [Fetch Dynamic AI Prompts]
                  │
                  ▼
[Inject Topic & Dynamic Variables via Code]
                  │
                  ▼
       [If Platform == 'WordPress']
         ├── True  ──► [AI Agent: Long-form HTML Blog]
         │                    │
         │                    ▼
         │             [Clean HTML Tags]
         │                    │
         │                    ├──► [WordPress: Create Draft Post]
         │                    └──► [Merge with Social Context]
         │
         └── False ──► [Merge Directly]
                              │
                              ▼
            [AI Agent 1: Multi-Channel Repurposer]
                              │
                              ▼
                      [Platform Switch]
         ┌───────────────┬──────────────┬───────────────┐
         ▼               ▼              ▼               ▼
     [Twitter]      [LinkedIn]     [Facebook]       [YouTube]
   (Create Tweet) (Create Post)  (Fetch Token &   (Save Script
                                   Graph API)      to Drive)
```

1. **Trigger & Data Ingestion**: The workflow triggers either on a scheduled hourly Google Sheets polling event (detecting rows with `status = "Pending"`) or via manual execution.
2. **Dynamic Prompt Assembly**: Retrieves platform-specific system and user prompts from a dedicated Google Sheet tab, dynamically injecting the target topic and parameters using JavaScript regex.
3. **Long-Form Article Generation**: Routes WordPress-bound content to an AI Agent powered by `openai/gpt-4o-mini` (via OpenRouter) to write a complete, structured HTML article.
4. **HTML Sanitization**: Cleans markdown code fences and extracts title tags.
5. **Multi-Channel Social Repurposing**: A second AI Agent ingests the generated article context and converts it into channel-optimized formats:
   - **X / Twitter**: Multi-tweet thread formatted with emojis and hashtags.
   - **LinkedIn**: Professional narrative post with hook, body points, and engagement question.
   - **Facebook**: Carousel captions and post updates routed through the Facebook Graph API.
   - **YouTube**: Video script outline with timecodes, hook, and call-to-action saved directly as a text document in Google Drive.
6. **Publishing / Staging**: Posts are created as drafts or saved to their respective destination platforms.

***

## Tools & Nodes Used
- **Triggers**: `Google Sheets Trigger` (Polling), `Manual Trigger`
- **Data Ingestion & Storage**: `Google Sheets`, `Google Drive`
- **AI & Reasoning**: `@n8n/n8n-nodes-langchain.agent`, `OpenRouter Chat Model (gpt-4o-mini)`
- **Data Transformation & Routing**: `Code` (JavaScript variable injection & token extraction), `Set`, `If`, `Switch`, `Merge`
- **Distribution Channels**: `WordPress`, `Twitter / X`, `LinkedIn`, `Facebook Graph API`, `HTTP Request`

***

## Repository Structure

```text
02-content-repurposing-agent/
├── README.md                          # Workflow architecture and setup guide
├── workflow.json                      # Exported n8n workflow (sanitized)
├── sample-input.json                  # Sample topic and prompt data schema
└── screenshots/
    └── workflow-canvas.png            # n8n canvas screenshot
```

***

## How to Import & Run

### 1. Prerequisites
Ensure you have active accounts / credentials for:
- Google Sheets & Google Drive (OAuth2)
- OpenRouter API (or standard OpenAI API key)
- WordPress, Twitter, LinkedIn, and Meta for Developers (for Facebook Graph API)

### 2. Import Workflow
1. Open your n8n workspace.
2. Click **Workflows** → **Add Workflow** → **Import from File**.
3. Select `workflow.json`.

### 3. Google Sheets Setup
Create a Google Sheet with two sheets (tabs):
- **Tab 1: `Content generation topics`**  
  Columns: `topic`, `status` (set to `Pending`), `keywords`, `target_audience`
- **Tab 2: `AI-Prompts`**  
  Columns: `Content Platform`, `System Prompt`, `User Prompt`

### 4. Configuration Placeholders
Open the following nodes and replace placeholders with your own IDs:
- **Google Sheets nodes**: Select your newly created Google Sheet and respective tab names.
- **Google Drive node**: Choose your target Drive folder destination.
- **Code in JavaScript (Facebook)**: Replace `'YOUR_FACEBOOK_PAGE_ID'` with your actual Facebook Page ID.
- **AI Model**: Connect your OpenRouter credential.

***

## Sample Data & Test Disclaimer
This workflow has been tested using synthetic sample topics (e.g., *"Top 5 AI Tools for Solopreneurs"*). 
- All live OAuth tokens, spreadsheet IDs, and API keys have been stripped and replaced with standard placeholders (`YOUR_GOOGLE_SHEET_ID`, `AI-MODEL-API-ID`).
- WordPress posts are saved in `draft` status to guarantee editorial review before going live.

***

## Limitations & Future Roadmap
- **Image Generation**: Currently automates text generation; adding an image model (e.g., DALL-E or Flux) for automated social banners is planned.
- **Token Handling**: Facebook Graph API token extraction can be migrated to persistent OAuth refresh flows for enterprise stability.
- **Analytics Loop**: Next iteration will track post engagement metrics back into Google Sheets.