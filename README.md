# Real-Time Video Streaming & Management System

## Overview

A configurable real-time video streaming system designed for multi-camera surveillance environments.

The system uses RTSP-based camera sources and supports multiple streaming protocols through a centralized configuration file.

## Features

- Multi-camera stream configuration
- RTSP source integration
- Centralized YAML-based configuration
- RTSP streaming support
- HLS streaming support
- WebRTC streaming support
- Built-in streaming server API
- Windows executable-based deployment

## Technology Stack

- RTSP Protocol
- YAML Configuration
- MediaMTX Streaming Engine
- HLS
- WebRTC
- Windows Deployment

## Architecture

The system uses a configuration-driven architecture:

1. **Streaming Configuration (`streaming_config.yml`)**
   - Defines camera stream paths.
   - Configures RTSP source URLs.
   - Defines streaming server settings.

2. **Streaming Manager (`stream_manager.exe`)**
   - Runs the streaming server.
   - Loads the provided configuration file.
   - Initializes configured camera paths and streaming protocols.

## Supported Streaming Protocols

| Protocol | Default Port |
|---|---:|
| RTSP | 8554 |
| HLS | 8888 |
| WebRTC | 8889 |

## Project Structure

```text
Real-Time-Video-Streaming-Management-System/
│
├── stream_manager.exe
├── streaming_config.yml
└── README.md
```

## Getting Started

### Prerequisites

- Windows 64-bit operating system
- Valid RTSP camera source URLs
- Streaming configuration file

### Download Streaming Engine

1. Visit the official [MediaMTX Releases](https://github.com/bluenviron/mediamtx/releases) page.
2. Download the Windows AMD64 release ZIP.
3. Extract the downloaded archive.
4. Rename `mediamtx.exe` to `stream_manager.exe`.
5. Place `stream_manager.exe` in the project root directory.

### Configure Camera Sources

Open `streaming_config.yml` and update the camera RTSP source URLs.


### Configuration

Open `streaming_config.yml` and configure the camera source URLs.

Replace the sample camera addresses with your actual RTSP URLs.

### Start the Streaming Server

Open PowerShell in the project directory and run:

```powershell
.\stream_manager.exe .\streaming_config.yml
```

### Access Streams

Once the configured camera sources are reachable, access streams using the corresponding configured paths.

Example:

```text
RTSP: rtsp://localhost:8554/camera1
HLS:  http://localhost:8888/camera1/index.m3u8
```

Actual stream availability depends on camera connectivity and configuration.

## My Contributions

- Designed the streaming configuration structure.
- Configured RTSP camera source integration.
- Set up multi-camera streaming paths.
- Configured RTSP, HLS, and WebRTC streaming.
- Prepared the Windows-based deployment package.
- Tested executable startup and configuration loading.

## Future Enhancements

- Stream health monitoring
- Automated stream recovery
- Web-based monitoring dashboard
- Cloud-based streaming integration
- AI-based video analytics integration

## Author

**Yesu Naik**

Software Engineer | Python | Backend Development