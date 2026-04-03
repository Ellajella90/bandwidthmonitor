# Go Bandwidth Monitor

A real-time network bandwidth monitoring tool written in Go. Monitor download/upload speeds, total data transferred, and log network usage across different interfaces.

## Features

- Real-time bandwidth monitoring
- Download and upload speed tracking
- Total data transferred counters
- Multiple output formats (table, JSON, quiet)
- Logging to file support
- Auto-detection of network interfaces
- Configurable update intervals
- Graceful shutdown handling
- Lightweight and fast

## Prerequisites

- Go 1.16 or higher
- Linux operating system (reads from `/proc/net/dev`)
- For Windows/Mac, additional system-specific implementations may be needed

## Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/bandwidth-monitor.git
./bandwidth-monitor -i eth0


# Optional: Install to system path
sudo cp bandwidth-monitor /usr/local/bin/

./bandwidth -i eth0

# Change update interval
./bandwidth -i eth0 -interval 2

# JSON output
./bandwidth -i eth0 -output json

# Save to log file
./bandwidth -i eth0 -log monitor.log

# List available interfaces
./bandwidth -list
