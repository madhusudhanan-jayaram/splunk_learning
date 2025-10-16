# How to Execute SPL Queries

Since you don't have Splunk installed locally, here are several options to execute and practice SPL queries:

## Option 1: Splunk Free (Recommended)

### Download and Install Splunk Free
1. Go to [splunk.com](https://www.splunk.com/en_us/download/splunk-enterprise.html)
2. Download Splunk Enterprise (Free license allows 500MB/day)
3. Install locally on your Windows machine
4. Access via web browser at `http://localhost:8000`

### Upload Your Sample Data
```bash
# In Splunk Web UI:
Settings > Add Data > Upload Files
# Upload the sample files from your data/ folder
```

### Execute Queries
```spl
# Example: Search uploaded web access logs
source="web_access.log" status=200
| stats count by clientip
| sort -count
```

## Option 2: Splunk Cloud Trial

### Free Cloud Trial (14 days)
1. Visit [splunk.com/cloud-trial](https://www.splunk.com/en_us/products/splunk-cloud-platform.html)
2. Sign up for free trial
3. Upload sample data
4. Execute queries in cloud environment

## Option 3: Online Splunk Simulators

### Splunk Fundamentals Learning Labs
- **Splunk Education**: Free online courses with virtual labs
- **Boss of the SOC**: Hands-on security challenges
- **Splunkbase**: Community apps with sample data

### Third-party Simulators
- **Katacoda Splunk Scenarios**: Interactive browser-based labs
- **TryHackMe Splunk Rooms**: Cybersecurity-focused exercises

## Option 4: Docker Splunk (Advanced)

### Run Splunk in Docker
```bash
# Pull Splunk Docker image
docker pull splunk/splunk:latest

# Run Splunk container
docker run -d -p 8000:8000 -e SPLUNK_START_ARGS=--accept-license -e SPLUNK_PASSWORD=changeme splunk/splunk:latest

# Access at http://localhost:8000
# Username: admin, Password: changeme
```

## Option 5: Query Validation in VS Code

### While Learning Syntax (Current Setup)
```spl
# Write queries in .spl files in VS Code
# Use syntax highlighting and validation
# Compare with sample data patterns manually
```

### Install Splunk VS Code Extension
```bash
# In VS Code Command Palette (Ctrl+Shift+P):
ext install Splunk.splunk
```

## Option 6: Alternative Tools for Practice

### 1. Using Pandas (Python) to Simulate SPL
```python
import pandas as pd
import re

# Load sample data
df = pd.read_csv('security_events.csv')

# Simulate: source="security_events.csv" action="login" | stats count by status
login_stats = df[df['action'] == 'login'].groupby('status').size()
print(login_stats)
```

### 2. Using SQLite for Similar Analytics
```sql
-- Create table and import CSV data
CREATE TABLE security_events AS 
SELECT * FROM read_csv_auto('security_events.csv');

-- Similar to SPL stats command
SELECT status, COUNT(*) as count 
FROM security_events 
WHERE action = 'login' 
GROUP BY status;
```

## Quick Start with Splunk Free

### Step-by-Step Setup:

1. **Download Splunk Free**
   ```bash
   # Visit splunk.com and download
   # Install with default settings
   # Start Splunk service
   ```

2. **Upload Sample Data**
   ```spl
   # In Splunk Web > Settings > Add Data
   # Choose "Upload" and select your sample files:
   # - web_access.log
   # - app_errors.log  
   # - security_events.csv
   # - system_metrics_array.json
   ```

3. **Execute Your First Query**
   ```spl
   # Search for all web access events
   source="web_access.log"
   
   # Count by status code
   source="web_access.log" 
   | rex "\s(?<status>\d{3})\s"
   | stats count by status
   ```

4. **Practice with Exercises**
   ```spl
   # Use the exercises from your exercises/ folder
   # Try each query and see real results
   ```

## VS Code Integration (After Installing Splunk)

### Configure Splunk Extension
```json
// In VS Code settings.json
{
  "splunk.commands.splunkRestUrl": "https://localhost:8089",
  "splunk.commands.token": "your-auth-token"
}
```

### Execute Queries from VS Code
- Write SPL in .spl files
- Use Command Palette: "Splunk: Run Search"
- See results directly in VS Code

## Recommended Learning Path

1. **Start with Splunk Free** (best for real execution)
2. **Use your VS Code setup** for syntax learning and query writing
3. **Try online simulators** for specific scenarios
4. **Practice with real data** using the samples you have

## Cost-Free Options Summary

| Option | Pros | Cons | Best For |
|--------|------|------|----------|
| Splunk Free | Real SPL execution | 500MB/day limit | Learning & practice |
| Cloud Trial | Full features | 14-day limit | Advanced features |
| Online Labs | Guided learning | Limited customization | Structured learning |
| VS Code Only | No installation | No execution | Syntax learning |

**Recommendation**: Start with **Splunk Free** installation - it's the most practical way to execute real SPL queries with your sample data while learning.