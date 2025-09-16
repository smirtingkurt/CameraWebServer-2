# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

ESP32 Camera Web Server - An Arduino-based camera streaming application for ESP32 boards with camera modules. The project implements a web server that provides camera streaming, image capture, and camera control features.

## Build and Development Commands

### Arduino IDE Setup
1. Install ESP32 board support in Arduino IDE
2. Select the appropriate ESP32 board variant with PSRAM support
3. Configure partition scheme to "Custom" (uses partitions.csv)
4. Set Flash Mode according to board requirements (see ci.json)

### Compilation
- Open CameraWebServer-1.ino in Arduino IDE
- Verify/Compile: Arduino IDE Menu → Sketch → Verify/Compile (Ctrl+R / Cmd+R)
- Upload: Arduino IDE Menu → Sketch → Upload (Ctrl+U / Cmd+U)

### Board Configuration
- Camera model selection is done in `board_config.h` by uncommenting the appropriate `#define CAMERA_MODEL_*` line
- Currently configured for: ESP_EYE board (has PSRAM)
- WiFi credentials are hardcoded in `CameraWebServer-1.ino` lines 12-13

## Architecture and Key Components

### Main Files Structure
- **CameraWebServer-1.ino**: Entry point, handles WiFi connection and camera initialization. Sets up the camera configuration and starts the web server.
- **app_httpd.cpp**: Core HTTP server implementation providing REST endpoints and streaming functionality. Contains `startCameraServer()` (line 670) and `setupLedFlash()` (line 842).
- **board_config.h**: Board selection configuration - determines which camera model pins to use.
- **camera_pins.h**: Pin mappings for different ESP32 camera boards (WROVER, ESP_EYE, M5STACK variants, etc.)
- **camera_index.h**: Contains the embedded HTML/JS web interface as a large string array.

### Web Server Architecture
The application runs two HTTP servers:
- **camera_httpd** (port 80): Handles control commands, single captures, and serves the web interface
- **stream_httpd** (port 81): Dedicated streaming server using multipart/x-mixed-replace for MJPEG streaming

### Key Endpoints (in app_httpd.cpp)
- `/` - Serves the web interface
- `/capture` - Single frame capture
- `/stream` - MJPEG streaming endpoint
- `/control` - Camera parameter control
- `/status` - Camera status information
- `/cmd` - Command interface for various camera operations

### Hardware Dependencies
- Requires ESP32 board with camera support
- PSRAM recommended for UXGA resolution and higher quality
- LED flash support if LED_GPIO_NUM is defined for the board

## Important Configuration Notes

### Memory Management
- PSRAM presence affects frame buffer allocation and quality settings
- Without PSRAM: Limited to SVGA resolution, single frame buffer in DRAM
- With PSRAM: Supports UXGA resolution, dual frame buffers, better JPEG quality

### Board Support Configurations (ci.json)
Defines build configurations for different ESP32 variants:
- esp32: Standard ESP32 with optional PSRAM
- esp32s2: ESP32-S2 variant support
- esp32s3: ESP32-S3 with various PSRAM configurations (OPI, standard, disabled)