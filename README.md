# Analyzing HTTP Traffic with Wireshark

A beginner hands-on lab where I captured and analyzed plain HTTP traffic with Wireshark to understand how a browser and a web server talk to each other, and why unencrypted HTTP is a security risk.

Based on [Wireshark Projects for Beginners – Project 1](https://github.com/0xrajneesh/Wireshark-Projects-for-beginners/blob/main/Project-1-Analyzing-HTTP-Traffic-with-Wireshark.md).

## Tools

- Wireshark on macOS
- Safari 26.5.2
- Test site: `http://httpforever.com` (stays on plain HTTP, so the traffic is readable)

## What I did

### 1. Captured traffic
Selected my active network interface, started a capture, loaded `http://httpforever.com`, and stopped the capture.

![Capture](screenshots/01-capture.png)

### 2. Filtered for HTTP
Applied the display filter `http` to hide everything except HTTP packets.

Other filters I used:

| Filter | Purpose |
|---|---|
| `http.request` | Requests only |
| `http.response.code == 200` | Successful responses only |
| `http.host contains "httpforever"` | One site only |

![Filter](screenshots/02-filter.png)

### 3. Analyzed an HTTP GET request
Expanded the Hypertext Transfer Protocol layer and looked at the Host, User-Agent, Accept headers and Request URI.

![Request](screenshots/03-request.png)

### 4. Analyzed the HTTP response
Followed the `[Response in frame]` link to the server's reply and checked the status code, Server, Content-Type and Content-Length headers.

![Response](screenshots/04-response.png)

### 5. Followed the HTTP stream
Used **Follow → HTTP Stream** to read the full conversation as plain text. The full request (red) and response (blue) are readable, including the HTML page itself. With HTTPS, this window would show only encrypted data.

![Stream](screenshots/05-stream.png)

## Findings

| Question | Answer |
|---|---|
| Server IP address | 172.67.132.115 (Cloudflare) |
| Status code of first request | 200 OK |
| My User-Agent | Safari 26.5.2 on macOS |
| HTTP requests for one page load | 1 (`GET /`) |
| Server response time | ~251 ms |
| Page size | 3,737 bytes gzip-compressed, 11,513 bytes uncompressed |

## What I learned

- HTTP sends everything in plain text: headers, page content, and any form data (like passwords) can be read by anyone on the network path.
- HTTPS encrypts this. Capturing an HTTPS site with the `tls` filter shows packets but no readable content.
- Display filters are the fastest way to find what matters in a busy capture.
- The site sits behind Cloudflare (`Server: cloudflare`) and sends security headers like `X-Frame-Options` and `Content-Security-Policy`, even over plain HTTP.
- A real capture is noisy: most of the packets were unrelated background traffic, so filtering matters.
- Screenshots can leak private details (MAC addresses, location hints), so I redacted them before publishing.

## Files

- `screenshots/` – screenshots of each step
- `capture/http-only.pcapng` – capture filtered to HTTP packets only (open it in Wireshark to explore)
