# Analyzing HTTP Traffic with Wireshark

A beginner hands-on lab where I captured and analyzed plain HTTP traffic with Wireshark to understand how a browser and a web server talk to each other, and why unencrypted HTTP is a security risk.

Based on [Wireshark Projects for Beginners – Project 1](https://github.com/0xrajneesh/Wireshark-Projects-for-beginners/blob/main/Project-1-Analyzing-HTTP-Traffic-with-Wireshark.md).

## Tools

- Wireshark on macOS
- Safari 26.5.2
- Test site: `http://httpforever.com` (stays on plain HTTP, so the traffic is readable)

## What I did

## 1. Capture HTTP Traffic
Select the network interface, Start Capture, Enter http://httpforever.com, and stopped the capture.

![image](screenshots/01_capture.jpeg)


## 2. Filter HTTP Traffic
Applied the display filter http to hide everything except HTTP packets.

![image](screenshots/02_filter.png)


## 3. Analyze HTTP Requests
Expand the "Hypertext Transfer Protocol" section and look at the requested URL, headers, and parameters.

![image](screenshots/03_request.png)


## 4. Analyze HTTP Responses
Followed the [Response in frame] link to the server's reply and checked the status code, Server, Content-Type and Content-Length headers

![image](screenshots/04_response.png)


## 5. 
Used Follow → HTTP Stream to read the full conversation as plain text. The full request (red) and response (blue) are readable

![image](screenshots/05-stream.png)

## What I found
|||
|---|---|
| Server IP address | 172.67.132.115 (Cloudflare) |
| Status code of first request | 200 OK |
| My User-Agent | Safari 26.5.2 on macOS |
| HTTP requests for one page load | 1 (`GET /`) |
| Server response time | ~251 ms |
| Page size | 3,737 bytes gzip-compressed, 11,513 bytes uncompressed |
 
## What I learned
- HTTP sends everything in plain text: headers, page content, and any form data (like passwords) can be read by anyone on the network path.
- Display filters are the fastest way to find what matters in a busy capture.
- A real capture is noisy: most of the packets were not related background traffic, so filtering is really matters.

## Files
- `screenshots/` – screenshots of each step
- `capture/http-only.pcapng` – capture filtered to HTTP packets only 


