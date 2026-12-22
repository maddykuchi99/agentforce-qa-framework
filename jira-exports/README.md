# jira-exports/

Place locally downloaded JIRA CSV exports in this folder.

This folder is excluded from git (see `.gitignore`), so CSV files
will never be committed to the repo.

## How to get the CSV
1. Go to your JIRA board
2. Filter by the relevant label (e.g. `email-agent`, `chat-agent`)
3. Export to CSV
4. Save the file here with a clear name (e.g. `my-project-stories.csv`)

## Using it
Set `jira_csv_path` on the agent's entry in `.claude/agents-registry.yml`
(e.g. `jira_csv_path: jira-exports/my-project-stories.csv`), then run:

    Use the ac-test-builder for <agent-name>
