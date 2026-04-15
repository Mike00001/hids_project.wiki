# Module 5: Alerting Logic

The Alerting Logic module serves as the central nervous system of the HIDS. Unlike other modules that perform active scanning, Module 5 defines the communication standard and the persistence layer that allows the Dashboard to interpret security events in real-time.

## Core Objectives

The primary goals of this module are:
1. Data Uniformity: Ensuring all detection modules speak the same language.
2. Persistence: Maintaining a reliable log of all security events for forensic analysis.
3. Real-time Streaming: Facilitating the transfer of data from Bash scripts to the FastAPI WebSocket.

## The NDJSON Standard

To ensure high performance and ease of parsing, the project uses Newline Delimited JSON (NDJSON). Each security event is written as a single, independent JSON object on a new line. This prevents file corruption issues associated with large JSON arrays and allows the Dashboard to process events one by one as they occur.

## Data Schema (The Integration Contract)

Every module must include the following fields in its output to be correctly rendered by the visualization engine:

* timestamp: The precise time of the event (YYYY-MM-DD HH:MM:SS).
* host: The hostname of the machine where the event originated.
* module: The source module (e.g., system_health, process_network, file_integrity).
* severity: The alert level (INFO, WARNING, HIGH, or CRITICAL).
* message: A human-readable description of the event.

## Centralized Logging Architecture

All modules are configured to write their output directly to a centralized persistent log file using the append operator (>>). 

Log Path: /opt/hids-project/hids_project/dashboard/test_logs/hids_system.log

## Implementation Example

When a module identifies a threat, it executes a standardized log command:
echo "{\"timestamp\":\"$(date +'%F %T')\",\"host\":\"$(hostname)\",\"module\":\"example_module\",\"severity\":\"CRITICAL\",\"message\":\"Detailed alert description\"}" >> /path/to/hids_system.log

This mechanism ensures that the Alerting Engine remains lightweight, decoupled from the backend, and capable of handling high-frequency event bursts.