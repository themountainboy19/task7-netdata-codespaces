# Task 7 – Netdata Monitoring (GitHub Codespaces)

## What I did
- Ran Netdata using Docker in GitHub Codespaces.
- Exposed port **19999** and opened the dashboard in the browser.
- Captured a screenshot showing CPU, memory, disk, and container metrics.

## How to reproduce
```bash
docker run -d --name netdata -p 19999:19999 -e DO_NOT_TRACK=1 netdata/netdata
# Open port 19999 from the Ports tab and click "Open in Browser".
