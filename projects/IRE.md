# IP Rotation Engine (IRE)

[Back to portfolio](../README.md)

## Problem

Network behavior can change over time. A passive observer can help distinguish observed connectivity changes from assumptions while preserving privacy.

## Implemented baseline

The project documents passive IPv4 and IPv6 observation, prefix-change detection, persistent local observation history, and periodic execution using a Linux systemd user timer. The baseline documentation records eight passing offline tests.

## Engineering priorities

- Minimize collection and exposure of network identifiers.
- Keep observations local and redact default reports.
- Separate passive measurement from any active connection-management feature.
- Make persistence and recovery behavior testable offline.
- Represent unavailable information explicitly.

## Status and limitations

The passive observer is implemented. Additional observation and reliability improvements are under development and are not necessarily deployed. Automated reconnection is not implemented in the documented baseline.

This portfolio intentionally excludes network addresses, service configuration, credentials, and operational procedures. The source repository remains private.
