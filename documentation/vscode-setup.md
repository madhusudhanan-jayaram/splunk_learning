# Recommended VS Code Extensions for Splunk Learning

To enhance your Splunk learning experience in VS Code, consider installing these extensions:

## Essential Extensions

### 1. Splunk Extension for VSCode
- **Extension ID**: `Splunk.splunk`
- **Features**: 
  - SPL syntax highlighting
  - Code snippets for common queries
  - Basic syntax validation
  - Integration with Splunk environments (when available)

### 2. Log File Highlighter  
- **Extension ID**: `emilast.LogFileHighlighter`
- **Features**:
  - Syntax highlighting for log files
  - Customizable color schemes for different log levels
  - Pattern recognition for timestamps, IPs, etc.

### 3. Rainbow CSV
- **Extension ID**: `mechatroner.rainbow-csv`
- **Features**:
  - Color-coded CSV columns
  - SQL-like querying of CSV files
  - Perfect for analyzing security_events.csv

### 4. JSON Tools
- **Extension ID**: `eriklynd.json-tools`
- **Features**:
  - Pretty print JSON
  - Minify JSON
  - Useful for system_metrics.json analysis

## Helpful Extensions

### 5. Regex Previewer
- **Extension ID**: `chrmarti.regex`
- **Features**:
  - Test regular expressions inline
  - Essential for SPL rex command practice
  - Real-time pattern matching

### 6. Code Spell Checker
- **Extension ID**: `streetsidesoftware.code-spell-checker`
- **Features**:
  - Spell checking in comments and documentation
  - Helps maintain clean documentation

### 7. Markdown All in One
- **Extension ID**: `yzhang.markdown-all-in-one`
- **Features**:
  - Enhanced markdown editing
  - Table of contents generation
  - Perfect for documentation files

### 8. GitLens
- **Extension ID**: `eamodio.gitlens`
- **Features**:
  - Enhanced Git capabilities
  - Track changes to your practice queries
  - Collaboration features

## Installation Commands

You can install these extensions via VS Code marketplace or use the command palette:

1. Open VS Code
2. Press `Ctrl+Shift+P` (or `Cmd+Shift+P` on Mac)
3. Type "Extensions: Install Extensions"
4. Search for the extension names above

## Workspace Settings

Add these settings to your VS Code workspace for better SPL experience:

```json
{
  "files.associations": {
    "*.spl": "splunk-spl",
    "*.log": "log",
    "*.csv": "csv"
  },
  "editor.wordWrap": "on",
  "editor.minimap.enabled": true,
  "files.autoSave": "onDelay",
  "files.autoSaveDelay": 1000
}
```

## File Type Associations

Configure VS Code to recognize Splunk file types:

- `.spl` files → Splunk SPL syntax
- `.log` files → Log file highlighting  
- `.csv` files → CSV highlighting
- `.json` files → JSON formatting

## Themes Recommended for Log Analysis

### Dark Themes:
- **Monokai Pro**
- **One Dark Pro** 
- **Dracula Official**

### Light Themes:
- **Solarized Light**
- **Quiet Light**
- **GitHub Light**

## Keyboard Shortcuts for Efficiency

Set up these custom keybindings for faster SPL development:

```json
[
  {
    "key": "ctrl+shift+s",
    "command": "workbench.action.files.save",
    "when": "editorTextFocus"
  },
  {
    "key": "ctrl+shift+f",
    "command": "workbench.action.findInFiles"
  }
]
```

## Tips for Using Extensions

1. **Configure Log Highlighter**: Set up custom patterns for your specific log formats
2. **Use Rainbow CSV**: Enable column highlighting for easier CSV analysis
3. **Leverage Regex Previewer**: Test SPL rex patterns before using them
4. **Organize Workspaces**: Use VS Code workspaces to keep different Splunk projects separate

These extensions will make your Splunk learning experience much more productive and enjoyable!