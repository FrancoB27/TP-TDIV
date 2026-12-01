# TP - File Transfer Server

University group project for the course **Tecnología Digital IV (TDIV)** at Universidad Torcuato Di Tella (UTDT).

## Overview

This project implements a client-server application for transferring files over a local network using Python sockets and the HTTP protocol.

The server supports two operating modes: file upload and file download, allowing users to exchange files through a web browser without requiring additional software.

## Features

- **File Upload:** Upload files to the server through an HTML form using HTTP POST requests.
- **File Download:** Download files from the server using HTTP GET requests.
- **GZIP Compression:** Compress files before transferring them to reduce data transmission size.
- **QR Code Generation:** Automatically generates a QR code containing the server's local network address for easy access from other devices.
- **HTTP Handling:** Manually handles HTTP requests, responses, headers and status codes.
- **Transfer Measurements:** Measures file transfer time and compression ratios.

## Technologies

- Python
- TCP/IP Sockets
- HTTP Protocol
- HTML
- GZIP Compression
- QR Code Generation

## Usage

Start the server in upload mode:

```bash
python codigo_base.py upload
```

Start the server in download mode:

```bash
python codigo_base.py download filename.txt
```

Enable GZIP compression for downloads:

```bash
python codigo_base.py download filename.txt gzip
```

The server runs on port 5000 and displays its local network address and a QR code for connecting from other devices.

## Academic Context

Developed as part of a university group assignment at Universidad Torcuato Di Tella.
