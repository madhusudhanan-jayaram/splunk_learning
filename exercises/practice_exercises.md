# Splunk Practice Exercises

Complete these exercises using the sample data files provided. Try to write the SPL queries yourself before looking at the solutions.

## Exercise 1: Basic Filtering
**Scenario**: Analyze web access logs for error conditions
**Data**: `data/web_access.log`
**Tasks**:
1. Find all requests that returned a 403 status code
2. Find all POST requests
3. Find all requests from IP 192.168.1.100
4. Find all requests to URLs containing "api"

**Your Solutions**:
```spl
# 1. 403 status codes


# 2. POST requests


# 3. Requests from specific IP


# 4. API requests

```

## Exercise 2: Statistics and Counting
**Scenario**: Generate reports from web access data
**Data**: `data/web_access.log`
**Tasks**:
1. Count total number of requests by HTTP method
2. Find the top 3 most requested URLs
3. Calculate average response size by status code
4. Count unique IP addresses

**Your Solutions**:
```spl
# 1. Count by HTTP method


# 2. Top 3 URLs


# 3. Average response size by status


# 4. Count unique IPs

```

## Exercise 3: Error Analysis
**Scenario**: Investigate application errors
**Data**: `data/app_errors.log`
**Tasks**:
1. Count errors by log level (ERROR, WARN, etc.)
2. Find all FATAL errors with their timestamps
3. Identify the most common error types
4. Find errors that occurred within the last hour (simulate with recent timestamps)

**Your Solutions**:
```spl
# 1. Count by log level


# 2. FATAL errors with timestamps


# 3. Most common error types


# 4. Recent errors

```

## Exercise 4: Security Analysis  
**Scenario**: Analyze security events for threats
**Data**: `data/security_events.csv`
**Tasks**:
1. Find all failed login attempts
2. Identify users with more than 2 failed attempts
3. Find all events from external IPs (not 192.168.x.x or 10.x.x.x)
4. List all successful privilege escalations

**Your Solutions**:
```spl
# 1. Failed login attempts


# 2. Users with multiple failed attempts


# 3. External IP events


# 4. Successful privilege escalations

```

## Exercise 5: Performance Monitoring
**Scenario**: Monitor system performance metrics
**Data**: `data/system_metrics_array.json`
**Tasks**:
1. Find hosts with CPU usage over 80%
2. Calculate average memory usage by host
3. Identify the host with highest network output
4. Find time periods where any metric exceeded normal ranges

**Your Solutions**:
```spl
# 1. High CPU usage hosts


# 2. Average memory by host


# 3. Highest network output host


# 4. Metric anomalies

```

## Exercise 6: Advanced Correlation
**Scenario**: Correlate different data sources
**Data**: Multiple files
**Tasks**:
1. Find time periods with both high error rates and high CPU usage
2. Identify security events that coincide with application errors
3. Create a timeline showing system metrics and error counts together
4. Find patterns between failed logins and system performance

**Your Solutions**:
```spl
# 1. Errors + High CPU correlation


# 2. Security + App error correlation


# 3. Timeline analysis


# 4. Login failure patterns

```

## Bonus Challenges

### Challenge 1: Custom Dashboard Query
Create a query that could power a security dashboard showing:
- Total login attempts (success/failure)  
- Top attacking IPs
- Timeline of security events
- Alert conditions

### Challenge 2: Performance Report
Build a comprehensive system health report including:
- Resource utilization trends
- Performance baselines
- Anomaly detection
- Capacity planning metrics

### Challenge 3: Incident Investigation
Simulate investigating a security incident:
- Identify the timeline of suspicious activities
- Correlate multiple data sources
- Determine impact scope
- Create remediation recommendations

---

**Note**: Since you don't have actual Splunk running, focus on understanding the SPL syntax and logic. You can validate your queries by checking them against the sample data patterns in the files.