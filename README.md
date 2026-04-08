# Meeting Transcript Analyzer

An AI-powered meeting transcript analyzer that automatically converts meeting recordings into structured, actionable notes and routes them to the appropriate Notion database.

## Features

- **Automatic Meeting Type Detection**: Identifies whether meetings are with advisors, clients, or private team sessions
- **Structured Note Generation**: Extracts discussion points, decisions, action items, and deadlines
- **Notion Integration**: Automatically creates pages in the correct Notion database
- **Speaker Identification**: Attributes statements to speakers when possible
- **Smart Extraction**: Identifies commitments, deadlines, and follow-up items
- **Length Control**: Keeps notes concise (max 1.5 pages / ~750 words)

## Meeting Types & Routing

The agent automatically routes notes to different Notion databases:

- **Advisor Meetings** → Bodwin Meeting Notes database
  - Indicators: mentions of advisor, academic topics, thesis discussions
- **Client Meetings** → NVIDIA Weekly Meetings Notes database
  - Indicators: mentions of NVIDIA, client, cross-team collaboration
- **Private Team Meetings** → Private Group Notes database
  - Indicators: internal team discussions only

## Setup

### Prerequisites

- [Kiro IDE](https://kiro.ai) installed
- Node.js and npm installed
- Notion account with integration access
- GitHub account (for code management)

### 1. Configure Notion Integration

Create a Notion integration and get your API token:

1. Go to [Notion Integrations](https://www.notion.so/my-integrations)
2. Click "New integration"
3. Give it a name (e.g., "Meeting Notes")
4. Copy the "Internal Integration Token"
5. Share your Notion databases with the integration

### 2. Set Up MCP Configuration

Create `.kiro/settings/mcp.json` with your tokens:

```json
{
  "mcpServers": {
    "notion": {
      "command": "npx",
      "args": ["-y", "@n24q02m/better-notion-mcp"],
      "env": {
        "NOTION_TOKEN": "your_notion_token_here"
      },
      "disabled": false,
      "autoApprove": []
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "your_github_token_here"
      },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

### 3. Configure Database IDs

Update `.kiro/agents/meeting-transcript.md` with your Notion database IDs:

```markdown
- **Advisor meetings** → Database ID: `your_advisor_db_id`
- **Client meetings** → Database ID: `your_client_db_id`
- **Private team meetings** → Database ID: `your_private_db_id`
```

To find database IDs:
1. Open the database in Notion
2. Copy the URL
3. Extract the ID from the URL (the 32-character hex string)

## Usage

### Using the Agent

1. Place your meeting transcript (`.vtt` or `.txt` file) in the `transcripts/` folder
2. In Kiro, invoke the agent:
   ```
   /meeting-transcript #transcripts/your-transcript-file.vtt
   ```
3. The agent will:
   - Analyze the transcript
   - Detect the meeting type
   - Generate structured notes
   - Create a Notion page in the appropriate database
   - Save a local copy in `meeting-notes/`

### Transcript Format

The agent supports:
- VTT files (`.vtt`) from Zoom, Teams, etc.
- Plain text transcripts (`.txt`)
- Direct text paste in chat

## Output Structure

Generated notes include:

- **Meeting Overview**: Type, date, participants
- **Discussion Points**: Key topics organized by theme
- **Decisions Made**: Clear summary of conclusions
- **Action Items**: Tasks with owners and deadlines
- **Next Steps**: Follow-up activities
- **Deadlines & Dates**: Timeline commitments
- **Questions & Follow-ups**: Items needing clarification

## File Structure

```
.
├── .kiro/
│   ├── agents/
│   │   └── meeting-transcript.md    # Agent definition
│   └── settings/
│       └── mcp.json                  # MCP configuration (not in git)
├── transcripts/                      # Meeting recordings (not in git)
├── meeting-notes/                    # Generated notes (not in git)
├── .gitignore                        # Excludes sensitive files
└── README.md                         # This file
```

## Security Notes

The following files are excluded from version control (`.gitignore`):
- `.kiro/settings/mcp.json` - Contains API tokens
- `transcripts/` - Private meeting recordings
- `meeting-notes/` - Private meeting notes

**Never commit these files to public repositories.**

## Customization

### Adjusting Note Length

The agent is configured for max 1.5 pages (~750 words). To adjust, modify the "Length Constraint" section in `.kiro/agents/meeting-transcript.md`.

### Changing Meeting Type Detection

Update the "Meeting Type Detection" section in the agent file to adjust keywords and indicators for your specific use case.

### Adding More Meeting Types

1. Create a new Notion database
2. Share it with your integration
3. Add the database ID to the agent configuration
4. Update the detection logic with new indicators

## Troubleshooting

### MCP Connection Issues

If Notion MCP fails to connect:
1. Verify your token is correct in `mcp.json`
2. Check that databases are shared with the integration
3. Restart Kiro or reconnect the MCP server

### Notes Not Creating in Notion

1. Verify database IDs are correct (32-character hex strings)
2. Ensure databases are shared with your integration
3. Check the Kiro logs for specific error messages

### Agent Not Detecting Meeting Type

If detection is ambiguous, you can manually specify:
- Mention the meeting type in your prompt
- Update detection keywords in the agent file

## License

MIT

## Contributing

Feel free to fork and customize for your team's needs!
