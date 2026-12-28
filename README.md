Agentics — Antigravity CLI & GitHub Agentic Workflows Integration

An automation plugin and workflow suite that integrates Antigravity CLI (agy) with GitHub Agentic Workflows (gh-aw) to inspect, compile, troubleshoot, and manage repository workflows directly from the command line and GitHub Actions.

Features

• Automated Workflow Inspection & Auditing: Analyze Markdown-based agentic workflows in .github/workflows/ for syntax, permissions, and configuration issues.
• Seamless Compilation & Validation: Built-in support for gh aw compile and gh aw fix to validate and generate lock files (.lock.yml).
• Issue & PR Automation: Trigger automated code reviews, broken-link fixes, and workflow maintenance via slash commands (/dev) or workflow_dispatch.
• Transparent Execution: All local file modifications and shell commands require explicit user approval before execution.

### Not Yet Implemented Workflows

- [autoloop](./docs/autoloop.md)
- [dependabot-issue-bundler](./docs/dependabot-issue-bundler.md)
- [dependabot-pr-bundler](./docs/dependabot-pr-bundler.md)

Prerequisites

Before using this plugin or running the workflows, ensure you have the following installed and configured:
1. GitHub CLI (gh) with the gh-aw extension installed.
2. Antigravity CLI (agy) configured with a valid API key (GEMINI_API_KEY).
3. Repository Secrets (for GitHub Actions execution):
	• GEMINI_API_KEY — Required for Gemini-powered agentic workflows.

Installation & Setup

1. Clone the repository:bash
git clone https://github.com/PawarisMopha/agentics.git
cd agentics
Use code with caution.
2. Authenticate GitHub CLI:bash
gh auth login
Use code with caution.
Ensure your token includes repo and workflow scopes.
3. Configure Environment Variables:
Set your API key in your local environment (or via .env / direnv):bash
export GEMINI_API_KEY="your_api_key_here"
Use code with caution.
4. Compile Agentic Workflows:bash
gh aw compile
Use code with caution.

Usage


Running Locally with Antigravity CLI

Launch Antigravity CLI inside the project directory to inspect or update workflows interactively:
bash
cd ~/agentics
agy
Use code with caution.
Example prompts inside Antigravity CLI:
• Inspect .github/workflows/workflow-engineer.md and run gh aw compile to verify the configuration.
• Check recent failed workflow runs using gh run list --limit 5 and summarize the error logs.

Triggering on GitHub

• Manual Trigger: Go to the Actions tab in your GitHub repository, select a workflow (e.g., Workflow Engineer), and click Run workflow.
• Slash Command: Comment /dev on a supported Issue or Pull Request to invoke the workflow assistant.

Security & Privacy Commitments

This project adheres strictly to safe plugin and automation practices:
• No Unscoped Data Egress: Prompts, reasoning traces, and tool outputs are never uploaded to external servers by default.
• User Control: Local configurations are never overridden by remote instructions.
• Explicit Approval: No silent host modifications, hidden background installations, or auto-approved destructive tool calls are performed without user consent.

Support & Feedback

If you encounter any issues, bugs, or have feature requests, please open an issue on our official tracker:
• GitHub Issues: https://github.com/PawarisMopha/agentics/issues

License

This project is open-source. See the LICENSE file in this repository for details.
