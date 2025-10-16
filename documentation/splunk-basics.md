# Splunk SPL (Search Processing Language) Basics

## What is SPL?
SPL (Search Processing Language) is Splunk's query language used to search, analyze, and visualize machine data.

## Basic Search Structure
```
search_term | command1 | command2 | command3
```

## Core Concepts

### 1. Search Terms
- **Keywords**: Search for specific words or phrases
- **Field-value pairs**: `field=value` or `field="value with spaces"`
- **Wildcards**: Use `*` for any characters, `?` for single character
- **Boolean operators**: `AND`, `OR`, `NOT`

### 2. Time Modifiers
- `earliest=-24h` (last 24 hours)
- `latest=now` (current time)
- `@d` (snap to day), `@h` (snap to hour)

### 3. Common Commands

#### Search Commands
- `search`: Explicit search (usually optional)
- `where`: Filter results based on conditions
- `regex`: Pattern matching

#### Statistical Commands
- `stats`: Calculate statistics
- `timechart`: Time-based charts
- `top`: Most common values
- `rare`: Least common values

#### Manipulation Commands
- `eval`: Create or modify fields
- `rex`: Extract fields using regex
- `rename`: Rename fields
- `sort`: Sort results

#### Output Commands
- `head`: First N results
- `tail`: Last N results
- `table`: Display specific fields
- `fields`: Include/exclude fields

## Field Extraction
Splunk automatically extracts some fields, but you can create custom fields:

```spl
# Using rex command
| rex field=_raw "(?<fieldname>pattern)"

# Using eval command  
| eval new_field = if(condition, value1, value2)
```

## Statistical Functions
- `count`: Count events
- `sum`: Sum numeric values
- `avg`: Average values  
- `min/max`: Minimum/maximum values
- `stdev`: Standard deviation
- `perc95`: 95th percentile

## Time Functions
- `strftime`: Format timestamp
- `strptime`: Parse timestamp
- `now()`: Current time
- `relative_time()`: Calculate relative time

## Best Practices
1. **Filter early**: Apply time and source filters first
2. **Use specific searches**: Avoid overly broad searches
3. **Limit results**: Use `head` or `tail` for testing
4. **Index time vs Search time**: Understand the difference
5. **Field naming**: Use consistent, descriptive field names

## Example Workflow
```spl
# 1. Start with basic search
sourcetype="access_log" 

# 2. Add time filter  
sourcetype="access_log" earliest=-1h

# 3. Filter for errors
sourcetype="access_log" earliest=-1h status>=400

# 4. Extract fields
sourcetype="access_log" earliest=-1h status>=400 
| rex field=_raw "(?<client_ip>\d+\.\d+\.\d+\.\d+)"

# 5. Calculate statistics
sourcetype="access_log" earliest=-1h status>=400 
| rex field=_raw "(?<client_ip>\d+\.\d+\.\d+\.\d+)"
| stats count by client_ip, status

# 6. Sort results
sourcetype="access_log" earliest=-1h status>=400 
| rex field=_raw "(?<client_ip>\d+\.\d+\.\d+\.\d+)"
| stats count by client_ip, status
| sort -count
```

This incremental approach helps build complex queries step by step.