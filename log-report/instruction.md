Analyze the Apache access log located at:

/app/access.log

Generate a JSON report at:

/app/report.json

The JSON report must contain exactly these fields:

- total_requests
- unique_ips
- top_path

Success criteria

1. Count every request in the log and store it as total_requests.
2. Count the number of distinct client IP addresses and store it as unique_ips.
3. Determine the most frequently requested URL path and store it as top_path.
4. Write valid JSON to /app/report.json.
