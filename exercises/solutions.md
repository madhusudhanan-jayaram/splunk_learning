# Exercise Solutions

Here are the solutions to the practice exercises. Try to solve them yourself first!

## Exercise 1 Solutions: Basic Filtering

```spl
# 1. 403 status codes
source="web_access.log" "403"

# 2. POST requests  
source="web_access.log" "POST"

# 3. Requests from specific IP
source="web_access.log" "192.168.1.100"

# 4. API requests
source="web_access.log" "*api*"
```

## Exercise 2 Solutions: Statistics and Counting

```spl
# 1. Count by HTTP method
source="web_access.log" 
| rex "\"(?<method>\w+)\s+" 
| stats count by method

# 2. Top 3 URLs
source="web_access.log" 
| rex "\"GET\s+(?<url>/\S+)\s+" 
| top 3 url

# 3. Average response size by status
source="web_access.log" 
| rex "\"\s+(?<status>\d+)\s+(?<size>\d+)" 
| stats avg(size) by status

# 4. Count unique IPs
source="web_access.log" 
| rex "^(?<ip>\d+\.\d+\.\d+\.\d+)" 
| stats dc(ip) as unique_ips
```

## Exercise 3 Solutions: Error Analysis

```spl
# 1. Count by log level
source="app_errors.log" 
| rex "\s(?<level>ERROR|WARN|INFO|DEBUG|FATAL)\s" 
| stats count by level

# 2. FATAL errors with timestamps
source="app_errors.log" "FATAL" 
| rex "^(?<timestamp>\d{4}-\d{2}-\d{2}\s\d{2}:\d{2}:\d{2})" 
| table timestamp, _raw

# 3. Most common error types
source="app_errors.log" "ERROR" 
| rex "ERROR.*?:\s(?<error_type>[^:]+)" 
| top error_type

# 4. Recent errors (last hour simulation)
source="app_errors.log" earliest=-1h@h latest=now
```

## Exercise 4 Solutions: Security Analysis

```spl
# 1. Failed login attempts
source="security_events.csv" action="login" status="failed"

# 2. Users with multiple failed attempts
source="security_events.csv" action="login" status="failed" 
| stats count by user_id 
| where count > 2

# 3. External IP events (not private ranges)
source="security_events.csv" 
| where NOT (match(source_ip, "^192\.168\.") OR match(source_ip, "^10\."))

# 4. Successful privilege escalations
source="security_events.csv" event_type="privilege_escalation" status="success"
```

## Exercise 5 Solutions: Performance Monitoring

```spl
# 1. High CPU usage hosts
source="system_metrics_array.json" 
| where cpu_usage > 80

# 2. Average memory by host
source="system_metrics_array.json" 
| stats avg(memory_usage) as avg_memory by host

# 3. Highest network output host
source="system_metrics_array.json" 
| stats max(network_out) as max_network by host 
| sort -max_network 
| head 1

# 4. Metric anomalies
source="system_metrics_array.json" 
| where cpu_usage > 90 OR memory_usage > 95 OR disk_usage > 80
```

## Exercise 6 Solutions: Advanced Correlation

```spl
# 1. Errors + High CPU correlation
(source="app_errors.log" "ERROR") OR (source="system_metrics_array.json" cpu_usage>80) 
| bin _time span=5m 
| stats count(eval(match(source, "app_errors"))) as error_count, 
        avg(eval(if(match(source, "system_metrics"), cpu_usage, null()))) as avg_cpu by _time 
| where error_count > 0 AND avg_cpu > 80

# 2. Security + App error correlation  
(source="security_events.csv") OR (source="app_errors.log" "ERROR") 
| bin _time span=10m 
| stats count by _time, source 
| pivot _time source count

# 3. Timeline analysis
(source="system_metrics_array.json") OR (source="app_errors.log") 
| timechart span=15m 
  count(eval(if(match(source, "app_errors"), 1, null()))) as errors,
  avg(eval(if(match(source, "system_metrics"), cpu_usage, null()))) as avg_cpu

# 4. Login failure patterns
source="security_events.csv" action="login" status="failed" 
| join source_ip [
    search source="system_metrics_array.json" cpu_usage>85 
    | stats max(cpu_usage) as max_cpu by host
] 
| where isnotnull(max_cpu)
```

## Explanation Notes

### Key Concepts Demonstrated:
1. **Field Extraction**: Using `rex` to extract structured data from unstructured logs
2. **Statistical Analysis**: Counting, averaging, and aggregating data
3. **Filtering**: Using `where` for post-processing filters vs search-time filtering
4. **Correlation**: Joining data from multiple sources using time windows
5. **Pattern Matching**: Using regular expressions for flexible text matching

### Best Practices Shown:
- Filter early in the search pipeline for better performance
- Use appropriate time windows for correlation analysis
- Combine search-time and post-processing filters effectively
- Name extracted fields clearly and consistently

### Advanced Techniques:
- Subsearches for complex filtering conditions
- Statistical functions for anomaly detection
- Time-based bucketing for trend analysis
- Multi-source correlation using joins and unions

Remember: In a real Splunk environment, you would also consider:
- Index optimization and data models
- Saved searches and alerts  
- Dashboard integration
- Performance tuning for large datasets