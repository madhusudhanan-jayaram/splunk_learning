# SPL Command Reference

Quick reference for commonly used Splunk SPL commands.

## Search Commands

### `search`
```spl
search ERROR
search source="app.log" AND level="error"
```

### `where`
```spl
| where cpu_usage > 80
| where len(user_name) > 5
| where status_code >= 400 AND status_code < 500
```

### `regex`
```spl
| regex _raw="[Ee]rror"
| regex user_name="^admin.*"
```

## Field Commands

### `eval`
```spl
| eval status_category=if(status<400, "OK", "Error")
| eval total_bytes=bytes_in + bytes_out
| eval day_of_week=strftime(_time, "%A")
```

### `rex`
```spl
| rex field=_raw "(?<ip>\d+\.\d+\.\d+\.\d+)"
| rex "GET\s+(?<uri>/\S+)"
```

### `rename`
```spl
| rename src_ip as source_ip
| rename "response time" as response_time
```

### `fields`
```spl
| fields user, action, timestamp
| fields - _raw, _time  # Exclude fields
```

## Statistical Commands

### `stats`
```spl
| stats count
| stats count by user
| stats avg(response_time) as avg_resp, max(cpu) as max_cpu by host
| stats sum(bytes) as total_bytes, dc(user) as unique_users
```

### `timechart`
```spl
| timechart span=1h count
| timechart span=5m avg(cpu_usage) by host
```

### `top`
```spl
| top user
| top 10 src_ip
| top user by action
```

### `rare`
```spl
| rare user_agent
| rare 5 error_code
```

## Grouping Commands

### `bucket`
```spl
| bucket response_time span=100
| bucket _time span=1h
```

### `bin` (alias for bucket)
```spl
| bin status_code span=100
```

## Ordering Commands

### `sort`
```spl
| sort user
| sort -count, +_time  # Descending count, ascending time
| sort 0 _time  # Sort all results by time
```

### `head`
```spl
| head 10
| head 5 by user  # First 5 for each user
```

### `tail`
```spl
| tail 20
```

## Transformation Commands

### `table`
```spl
| table user, action, _time
```

### `dedup`
```spl
| dedup user
| dedup user, src_ip keepfirst=true
```

### `transaction`
```spl
| transaction user maxspan=5m
| transaction session_id startswith="login" endswith="logout"
```

## Join Commands

### `join`
```spl
| join user [search source="user_info.csv" | fields user, department]
| join type=left user_id [search index=users | fields user_id, email]
```

### `lookup`
```spl
| lookup user_lookup username OUTPUT department, manager
```

## Date/Time Commands

### `convert`
```spl
| convert ctime(_time) as readable_time
| convert dur2sec(duration) as duration_seconds
```

## Advanced Commands

### `eventstats`
```spl
| eventstats avg(response_time) as avg_response by user
```

### `streamstats`
```spl
| streamstats count as running_count
| streamstats current=f window=5 avg(cpu) as moving_avg
```

### `predict`
```spl
| timechart span=1h count
| predict count as predicted_count
```

### `anomalydetection`
```spl
| timechart span=1h count
| anomalydetection count
```

## Functions in eval

### String Functions
- `len(field)` - Length of string
- `substr(field, start, length)` - Substring
- `upper(field)`, `lower(field)` - Case conversion
- `trim(field)` - Remove whitespace
- `split(field, delimiter)` - Split string

### Math Functions
- `abs(field)` - Absolute value
- `ceil(field)`, `floor(field)` - Ceiling/floor
- `round(field, decimals)` - Round number
- `sqrt(field)` - Square root
- `pow(field, exponent)` - Power

### Date Functions
- `now()` - Current timestamp
- `strftime(time, format)` - Format time
- `strptime(string, format)` - Parse time
- `relative_time(time, offset)` - Add/subtract time

### Conditional Functions
- `if(condition, true_value, false_value)`
- `case(condition1, value1, condition2, value2, ..., default)`
- `coalesce(field1, field2, ...)` - First non-null value

## Operators

### Comparison
- `=`, `!=` - Equal, not equal
- `<`, `<=`, `>`, `>=` - Less/greater than
- `LIKE` - Pattern matching

### Logical
- `AND`, `OR`, `NOT`
- `XOR` - Exclusive or

### Arithmetic
- `+`, `-`, `*`, `/` - Basic math
- `%` - Modulo