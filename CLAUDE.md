# CLAUDE.md - Repository Guide for Claude Code

## Overview

This repository, **claude-code-is-programmable**, is an educational demonstration project showcasing how to use Claude Code as a programmable, scriptable tool for next-generation agentic engineering. It serves as a comprehensive reference implementation for integrating Claude Code into various workflows, languages, and contexts.

**Creator:** [IndyDevDan](https://www.youtube.com/@indydevdan)
**Key Philosophy:** Principled AI Coding - treating AI coding tools as programmable Unix-style utilities

## Repository Purpose

The primary goals of this repository are to:

1. **Demonstrate Programmability** - Show that Claude Code can be scripted and automated, unlike traditional chat-based AI tools
2. **Multi-Language Support** - Provide examples in Shell, Python, JavaScript/Bun to show flexibility
3. **Progressive Complexity** - Start with simple examples and build to advanced integrations
4. **Real-World Integration** - Show practical use cases like Notion API integration, voice interfaces, and testing frameworks
5. **Educational Resource** - Help developers understand the power of programmable agentic coding

## Core Concept: Why This Matters

Unlike traditional AI coding assistants that require manual interaction, Claude Code can be:
- Called programmatically from scripts
- Integrated into CI/CD pipelines
- Combined with other tools and APIs
- Controlled with specific tool permissions
- Used as a Unix-style utility in complex workflows

**The Big Differentiator:** With Claude Code, you can call ANY TOOL IN ANY ORDER IN NATURAL LANGUAGE, providing unprecedented flexibility compared to alternatives like Aider (which is limited to AI coding tasks).

## Project Structure

```
claude-code-is-programmable/
├── README.md                                    # Main documentation
├── CLAUDE.md                                    # This file - AI-readable guide
├── .claude/
│   └── commands/
│       └── prime.md                             # Custom slash command for context
├── ai_docs/                                     # Reference documentation
│   ├── anthropic_web_search_tool.md
│   ├── claude-code-tutorials.md
│   ├── claude_code_best_practices.md
│   ├── claude_code_tech.md
│   ├── fc_openai_agents.md
│   └── uv-single-file-scripts.md
├── images/                                      # Screenshots and diagrams
├── tests/                                       # Testing framework
│   └── test_claude_testing_v1.py               # Basic pytest examples
├── bonus/                                       # Advanced examples
│   ├── starter_notion_agent.py                 # OpenAI Agent SDK starter
│   └── claude_code_inside_openai_agent_sdk_4_bonus.py  # Claude + OpenAI SDK
│
├── Shell Scripts (Level 1 - Basic)
├── claude_code_is_programmable_1.sh            # Hello world with Claude
├── aider_is_programmable_1.sh                  # Comparison with Aider
├── reset.sh                                    # Cleanup utility
│
├── Python Scripts (Levels 2-4)
├── claude_code_is_programmable_2.py            # TypeScript todo app generation
├── claude_code_is_programmable_3.py            # Notion API integration
├── claude_code_is_programmable_4.py            # Output format demonstrations
├── aider_is_programmable_2.py                  # Aider comparison (Python)
├── claude_testing_v1.py                        # Testing utilities
├── voice_to_claude_code.py                     # Voice interface (advanced)
├── anthropic_search.py                         # Web search utility
│
├── JavaScript Scripts
├── claude_code_is_programmable_2.js            # Bun/Node example
└── aider_is_programmable_2.js                  # Aider comparison (JS)
```

## Implementation Levels

### Level 1: Shell Scripts (Simplest)
- **claude_code_is_programmable_1.sh**: Basic hello world generation
- **Purpose**: Show minimal viable example of programmatic Claude Code
- **Tools**: Limited to Write and Edit only
- **Use Case**: Quick automation, simple file generation

### Level 2: Python/JavaScript Basic Integration
- **claude_code_is_programmable_2.py/js**: Generate TypeScript CLI todo app
- **Tools**: Edit, Replace, Bash, Create
- **Use Case**: More complex code generation, git integration
- **Key Learning**: How to pass allowed tools and prompts programmatically

### Level 3: API Integration (Notion)
- **claude_code_is_programmable_3.py**: Full Notion API integration
- **Tools**: Standard tools + MCP Notion API tools
- **Features**:
  - Rich console output with color
  - Streaming responses
  - MCP server integration
  - Real-world API interaction
- **Use Case**: Building agents that interact with external services

### Level 4: Advanced Features
- **claude_code_is_programmable_4.py**: Output format control
- **voice_to_claude_code.py**: Voice-enabled coding assistant
- **Features**:
  - Multiple output formats (text, json, stream-json)
  - Real-time speech recognition (RealtimeSTT)
  - Text-to-speech responses (OpenAI TTS)
  - Conversation history tracking
  - Voice trigger activation

### Bonus: OpenAI Agent SDK Integration
- **claude_code_inside_openai_agent_sdk_4_bonus.py**: Hybrid approach
- **Purpose**: Show Claude Code can work within other agent frameworks
- **Use Case**: Complex multi-agent systems

## Key Scripts Deep Dive

### claude_testing_v1.py
**Purpose**: Utility functions for testing Claude Code outputs

**Functions**:
```python
run_claude(prompt, output_format="json", allowed_tools=None, cli="claude")
run_claude_json(prompt, allowed_tools=None, cli="claude")
```

**Key Features**:
- Subprocess-based execution
- JSON parsing support
- Error handling with stderr capture
- Flexible tool permissions

**Testing Approach**:
- Uses pytest with conditional execution
- Checks for Claude CLI availability
- Requires `RUN_CLAUDE_TESTS=1` environment variable
- Basic validation of JSON output structure

### voice_to_claude_code.py
**Purpose**: Voice-activated Claude Code assistant

**Configuration**:
- Trigger words: ["claude", "cloud", "sonnet", "sonny"]
- STT Model: small.en (configurable)
- TTS Voice: nova (configurable)
- Default tools: Bash, Edit, Write, GlobTool, GrepTool, LSTool, Replace

**Usage**:
```bash
# Basic usage
uv run voice_to_claude_code.py

# With conversation ID
uv run voice_to_claude_code.py --id "my-chat-id"

# With initial prompt
uv run voice_to_claude_code.py --prompt "create a hello world script"
```

**Technical Stack**:
- RealtimeSTT for speech recognition
- OpenAI TTS for speech synthesis
- Rich console for formatted output
- Conversation history with compression

### anthropic_search.py
**Purpose**: Command-line web search using Claude with web search capability

**Features**:
- Domain filtering (allow/block)
- Location and timezone context
- Configurable max searches
- Citation formatting
- Usage tracking

**Usage Examples**:
```bash
./anthropic_search.py "your search query"
./anthropic_search.py "javascript best practices" --domains "developer.mozilla.org,javascript.info"
./anthropic_search.py "climate change" --blocked "unreliablesource.com"
./anthropic_search.py "local restaurants" --location "US,California,San Francisco"
./anthropic_search.py "complex topic" --max-uses 5
```

## Configuration Files

### .mcp.sample.json
Template for MCP (Multi-call Protocol) server configuration. Used for integrating external APIs like Notion.

**Setup**:
```bash
cp .mcp.sample.json .mcp.json
# Edit .mcp.json with your API keys
```

### .env.sample
Template for environment variables.

**Required Variables**:
- `ANTHROPIC_API_KEY`: For Claude Code and search
- `OPENAI_API_KEY`: For voice TTS
- `NOTION_INTERNAL_INTEGRATION_SECRET`: For Notion integration

### .aider.conf.yml
Comprehensive Aider configuration showing all available options. Used for comparison and alternative workflows.

**Key Settings**:
- `auto-commits: false` - Manual commit control
- `yes-always: true` - Skip confirmations
- `suggest-shell-commands: false` - Reduce noise
- `detect-urls: false` - Disable URL detection

### .claude/commands/prime.md
Custom slash command for quick context loading.

**What it does**:
1. Runs `eza . --tree --git-ignore` to show directory structure
2. Reads README.md and all aider/claude scripts in parallel
3. Provides quick context for AI assistance

**Usage**: `/prime` in Claude Code interactive mode

## Available Output Formats

Claude Code supports three output formats via `--output-format`:

1. **text** (default): Human-readable, colorized output
2. **json**: Structured JSON response with full conversation context
3. **stream-json**: Line-delimited JSON for streaming consumption

**Example**:
```bash
claude -p 'list files' --output-format text > output.txt
claude -p 'list files' --output-format json > output.json
claude -p 'list files' --output-format stream-json > output.stream.json
```

## Core Claude Code Tools

Understanding which tools are available helps control Claude's capabilities:

- **Task**: Launch specialized agents for complex tasks
- **Bash**: Execute shell commands
- **Batch**: Run multiple tools in parallel
- **Glob**: Find files with pattern matching
- **Grep**: Search file contents with regex
- **LS**: List directory contents
- **Read**: Read file contents
- **Edit**: Make targeted file edits
- **Write**: Create or overwrite files
- **NotebookRead/Edit**: Work with Jupyter notebooks
- **WebFetch**: Fetch and process web content

**Tool Restriction Strategy**:
- Use minimal tools for security (e.g., only Write/Edit for simple tasks)
- Add Bash for system operations
- Include MCP tools for API integrations
- Full toolset for autonomous agents

## Recent Development History

### PR #4: Testing System Design
- **Added**: `claude_testing_v1.py` - Utility functions for running Claude
- **Added**: `tests/test_claude_testing_v1.py` - Basic pytest framework
- **Purpose**: Enable automated validation of Claude Code outputs
- **Status**: Basic implementation complete, needs expansion

### PR #3: Bug Fix - Subprocess Output
- **Issue**: Claude Code subprocess wasn't capturing output correctly
- **Fix**: Implemented proper `stdout`/`stderr` capture using `subprocess.run()`
- **Impact**: Critical for testing and programmatic usage

### Earlier Work
- Multiple "progress" commits showing iterative development
- Voice interface implementation
- Notion integration
- Web search utility
- Documentation collection in `ai_docs/`

## What's Working Well

1. **Core Concept Validation** - Successfully demonstrated programmable Claude Code
2. **Multi-Language Support** - Python, JavaScript, and Shell examples all functional
3. **Voice Interface** - Real-time STT/TTS integration works smoothly
4. **MCP Integration** - Notion API integration demonstrates extensibility
5. **Testing Framework** - Basic pytest structure in place
6. **Documentation** - Comprehensive README and ai_docs collection
7. **Tool Permissions** - Granular control over Claude's capabilities works as expected

## Known Issues & Limitations

1. **Testing Coverage** - Currently minimal, needs expansion (only 1 basic test)
2. **Error Handling** - Could be more robust in subprocess execution
3. **Documentation** - No centralized AI-readable guide (addressed by this file)
4. **MCP Setup** - Requires manual configuration, could be streamlined
5. **Voice Interface** - Depends on multiple external services (OpenAI + Anthropic)

## What's Next / TODO

### Immediate Priorities
1. **Expand Testing Framework**
   - Add tests for each main script
   - Test tool permission enforcement
   - Test output format handling
   - Add integration tests with mock APIs

2. **Enhanced Documentation**
   - Video tutorials for each level
   - Troubleshooting guide
   - Performance benchmarks
   - Common patterns and anti-patterns

3. **More Examples**
   - Database integration examples
   - CI/CD pipeline integration
   - Multi-agent coordination
   - Error recovery patterns

### Medium-Term Goals
1. **Additional MCP Servers**
   - GitHub API integration
   - Slack integration
   - Database MCP servers
   - File system watchers

2. **Advanced Features**
   - Conversation branching
   - Multi-model orchestration
   - Cost tracking and optimization
   - Prompt template library

3. **Developer Experience**
   - Setup automation script
   - Better error messages
   - Performance profiling
   - Debug mode

### Long-Term Vision
1. **Framework/Library**
   - Package as installable library
   - Plugin system for extensions
   - CLI tool generator
   - Agent composition patterns

2. **Community Growth**
   - Example gallery
   - Best practices guide
   - Integration showcases
   - Contributing guidelines

## Best Practices (From This Repo)

1. **Start Simple** - Begin with shell scripts, progress to complex integrations
2. **Control Tools** - Use `--allowedTools` to restrict Claude's capabilities
3. **Use UV for Python** - Single-file scripts with inline dependencies
4. **Output Formats** - Choose appropriate format for your use case
5. **Environment Variables** - Keep secrets in `.env`, never commit
6. **MCP for APIs** - Use MCP servers for clean API integration
7. **Test Programmatically** - Validate outputs with pytest
8. **Rich Output** - Use Rich library for better terminal UX
9. **Streaming** - Use stream-json for real-time processing
10. **Voice Compression** - Compress long outputs for TTS to save costs

## Development Setup

### Prerequisites
- Python 3.9+
- Node.js/Bun (for JavaScript examples)
- UV package manager: `pip install uv`
- Claude Code CLI: [Installation guide](https://docs.anthropic.com/en/docs/agents-and-tools/claude-code/overview)
- Aider (optional, for comparison): `pip install aider-chat`

### Quick Start
```bash
# Clone repo
git clone <repo-url>
cd claude-code-is-programmable

# Setup environment
cp .env.sample .env
cp .mcp.sample.json .mcp.json
# Edit both files with your API keys

# Run simplest example
sh claude_code_is_programmable_1.sh

# Run Python example
uv run claude_code_is_programmable_2.py

# Run tests
RUN_CLAUDE_TESTS=1 pytest tests/

# Try voice interface (requires audio devices)
uv run voice_to_claude_code.py
```

## API Keys Required

- **ANTHROPIC_API_KEY** - Required for all Claude Code examples
- **OPENAI_API_KEY** - Required only for voice_to_claude_code.py (TTS)
- **NOTION_INTERNAL_INTEGRATION_SECRET** - Required only for Notion examples

## Resources & References

### Video Content
- [Why Claude Code is Programmable](https://youtu.be/2TIXl2rlA6Q) - Core concepts
- [Voice to Claude Code Demo](https://youtu.be/LvkZuY7rJOM) - Voice interface walkthrough

### Documentation (in ai_docs/)
- `claude_code_best_practices.md` - Anthropic's official best practices
- `claude-code-tutorials.md` - Tutorial collection
- `claude_code_tech.md` - Technical deep dive
- `anthropic_web_search_tool.md` - Web search documentation
- `fc_openai_agents.md` - OpenAI Agent SDK integration
- `uv-single-file-scripts.md` - UV script documentation

### External Links
- [Claude Code Official Docs](https://docs.anthropic.com/en/docs/agents-and-tools/claude-code/overview)
- [Agentic Coding Guide](https://www.anthropic.com/engineering/claude-code-best-practices)
- [Aider Documentation](https://aider.chat/docs/scripting.html)
- [Principled AI Coding](https://agenticengineer.com/principled-ai-coding)

## Contributing

This repository is primarily educational, but improvements are welcome:
- Bug fixes
- New examples at different complexity levels
- Documentation improvements
- Additional MCP server integrations
- Testing coverage expansion

## Common Patterns

### Pattern 1: Simple Script Generation
```python
subprocess.run([
    "claude",
    "-p", "create a hello world script",
    "--allowedTools", "Write", "Edit"
])
```

### Pattern 2: JSON Output Parsing
```python
result = subprocess.run([
    "claude",
    "-p", prompt,
    "--output-format", "json"
], capture_output=True, text=True)
data = json.loads(result.stdout)
```

### Pattern 3: MCP Tool Integration
```python
allowed_tools = [
    "Bash", "Edit", "Write",
    "mcp__notionApi__API-post-search",
    "mcp__notionApi__API-retrieve-a-page"
]
```

### Pattern 4: Voice-Activated Command
```python
# Listen for trigger word
# Pass to Claude Code
# Compress response
# Convert to speech
```

## Troubleshooting

### "claude failed: command not found"
- Install Claude Code CLI: Follow [official docs](https://docs.anthropic.com/en/docs/agents-and-tools/claude-code/overview)

### "ANTHROPIC_API_KEY not found"
- Copy `.env.sample` to `.env`
- Add your API key to `.env`

### MCP server not connecting
- Check `.mcp.json` configuration
- Verify API keys in env variables
- Ensure npx is installed

### Tests not running
- Set `RUN_CLAUDE_TESTS=1` environment variable
- Install pytest: `pip install pytest`
- Ensure Claude CLI is available

### Voice interface issues
- Check audio device permissions
- Verify OpenAI API key for TTS
- Test microphone separately
- Check Python audio library installation

## Metrics & Status

- **Scripts**: 10+ examples across 3 languages
- **Test Coverage**: Basic (1 test) - needs expansion
- **Documentation**: Comprehensive README + this CLAUDE.md
- **MCP Integrations**: 1 (Notion)
- **Voice Support**: Yes (experimental)
- **CI/CD**: Not yet implemented
- **Active Development**: Yes
- **Production Ready**: Educational/prototype stage

## Philosophy

This repository embodies the principle that **AI coding tools should be programmable, composable, and scriptable** - not just interactive. By treating Claude Code as a Unix-style utility, we unlock:

- **Automation**: Scripts that write scripts
- **Integration**: AI in CI/CD pipelines
- **Composition**: Combining multiple AI calls
- **Control**: Explicit tool and permission management
- **Reproducibility**: Deterministic, testable workflows

This is the future of software engineering.

---

**Last Updated**: 2025-11-16
**Version**: 1.0
**Status**: Active Development
