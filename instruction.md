A web-server access log is available at /app/access.log. Each non-empty line is one request in the common Apache/Nginx format: the client IP is the first whitespace-separated field, and the HTTP request line is quoted, e.g. "GET /index.html HTTP/1.1".

Parse the log and write a summary report to /app/report.json. The file must contain a single JSON object with exactly these keys:

- total_requests (integer): the number of request lines in the log (ignore blank lines).
- unique_ips (integer): the count of distinct client IP addresses (the first field of each line).
- top_path (string): the request path that appears most often across the request lines (the path taken from the quoted HTTP request line, e.g. /index.html).

Success criteria:

1. /app/report.json exists and contains a single JSON object.
2. total_requests equals the number of request lines in /app/access.log.
3. unique_ips equals the number of distinct client IP addresses in the log.
4. top_path equals the path that was requested most frequently.
