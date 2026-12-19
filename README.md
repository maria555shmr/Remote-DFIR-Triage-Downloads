
# Remote DFIR Triage & Collection Tool

**A lightweight digital forensics triage and evidence collection tool for Windows and Linux endpoints.**

**Developed by Maria Al-Shammari**

> **Release status:** Public Beta (v0.7.0-beta). Intended for authorized testing and evaluation. Not yet validated for production investigations.

## Overview

Remote DFIR Triage & Collection Tool helps Digital Forensics and Incident Response (DFIR) analysts collect, organize, inspect, and report on forensic artifacts from authorized endpoints.

The tool focuses on rapid forensic triage rather than full disk imaging or memory acquisition.

## Features

- Case and Endpoint Management
- Windows Local Evidence Collection
- Running Processes and Network Connections
- System Information and Persistence Indicators
- Evidence Explorer and IOC Search
- SQLite Investigation Metadata Storage
- SHA-256 Evidence Integrity Verification
- Investigation Reports (JSON and Markdown)
- SSH and WinRM Remote Collection (experimental; not yet fully validated)
- Linux Collection (experimental; not yet fully validated)

## Download

**[Download Remote DFIR Triage v0.7 Beta](https://github.com/maria555shmr/Remote-DFIR-Triage-Downloads/releases/tag/v0.7.0-beta)**

Download the file:

`RemoteDFIRTriage-v0.7-Windows-PRIVATE-TEST.zip`

Do not download the automatically generated GitHub source archives as application installers.

## Installation — Windows

1. Download the ZIP file from GitHub Releases.
2. Extract it to a short directory, such as `C:\DFIR`.
3. Open the extracted `RemoteDFIRTriage` folder.
4. Run `RemoteDFIRTriage.exe`.
5. Keep the application console open while using the tool.
6. If the browser does not open automatically, visit `http://127.0.0.1:18501`.

Python installation is not required for the packaged Windows application.

## Basic Usage

1. Create a new investigation case.
2. Register an authorized endpoint.
3. Select a collection profile.
4. Start evidence collection after confirming authorization.
5. Explore collected JSON artifacts.
6. Verify SHA-256 hashes.
7. Search collected evidence for indicators of interest.
8. Export investigation reports.

## Testing Status

The Windows application has undergone local testing, including case creation, endpoint registration, forensic artifact collection, SHA-256 verification, and report generation.

The packaged application has also been opened and tested on a second Windows device.

Remote SSH/WinRM collection, Linux support, and enterprise-scale reliability have not yet been fully validated.

## Security and Forensic Limitations

- Use only on endpoints you own or are explicitly authorized to investigate.
- Evidence may contain sensitive system or user information.
- SHA-256 verification detects changes relative to recorded hashes; it does not prove forensic completeness.
- Findings and IOC matches require analyst review and do not establish a confirmed compromise.
- The tool is not a substitute for full forensic disk imaging, memory acquisition, or validated enterprise DFIR platforms.
- Some collection methods may create normal operating-system audit traces.

## Distribution

This repository distributes Windows application builds only.

The original project source repository is private. The packaged application contains compiled Python components, which may be technically recoverable.

## Developer

**Maria Al-Shammari**

Remote DFIR Triage & Collection Tool — Digital Forensics and Incident Response.
