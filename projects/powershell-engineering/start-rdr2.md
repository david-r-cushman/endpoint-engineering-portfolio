# Start RDR2 in Windows Efficiency Mode

[← PowerShell Engineering](./README.md) · [Portfolio](../../README.md)

## Summary

`Start-RDR2.ps1` launches Red Dead Redemption 2 through Steam, waits for the game process, and applies Windows 11 Efficiency Mode to that process. It began as a personal response to a repetitive Task Manager workaround, then became an investigation into the limits of PowerShell's built-in process-management surface.

Repository:
[david-r-cushman/Start-RDR2](https://github.com/david-r-cushman/Start-RDR2)

## Problem Space

A Steam Community discussion described a manual workaround for players whose RDR2 experience improved when Efficiency Mode was enabled. That process meant launching the game, finding `RDR2.exe` in Task Manager, enabling the setting, and repeating the steps for every launch.

The project automates that targeted, per-launch change. It does not claim to fix crashes, modify game files, change registry or Steam settings, or provide a permanent Windows configuration. Efficiency Mode behavior and usefulness can vary by system.

## What I Built

The launcher:

- opens Steam's RDR2 launch URI and waits for `RDR2.exe`
- selects the newest matching process when a prior instance may still be closing
- sets the process to `Idle` base priority and enables EcoQoS, the two process-level settings that compose Task Manager's Efficiency Mode
- reapplies the settings during the game's startup stabilization window because the game can replace them while initializing
- reads the state back from Windows before reporting success
- provides both audible feedback and an optional visible-result launcher

PowerShell has no direct cmdlet for the required power-throttling policy. The script therefore compiles a small embedded C# type with `Add-Type`, then uses P/Invoke declarations for the Windows process APIs. The native wrapper opens and closes process handles, restores the original priority if EcoQoS cannot be applied, and exposes a small interface to the surrounding PowerShell workflow.

## Design Priorities

### Precise, Reversible Scope

The script changes only the running game process. Both settings end when that process exits, and the script avoids modifying game files, persistent Windows configuration, or launcher settings.

### Native Interop Only Where Needed

Most of the workflow remains ordinary PowerShell: launching Steam, waiting for a process, handling timeouts, presenting feedback, and coordinating failure paths. Embedded C# is limited to the Windows APIs that PowerShell does not expose directly.

### Verification Rather Than Assumption

An accepted API call is not treated as proof that the setting remains in effect. The script re-applies the process settings during startup and then reads them back from Windows before declaring success.

### Approachable Documentation

The script comments and README name concepts such as comment-based help, parameter validation, here-strings, `Add-Type`, P/Invoke, static classes, and `try`/`finally`. The goal is to give a curious reader useful terms to research while following an automation problem they can recognize.

### Proportional Validation

Automated tests and Pester were intentionally omitted. The project keeps a single, inspectable PowerShell script approachable for readers who may not yet know PowerShell, while embedded C# and Win32 APIs already create a substantial learning surface.

Its runtime read-back verification provides operational confirmation that Windows retained the requested process state; it is not presented as a substitute for automated test coverage.

## Why This Project Belongs In The Portfolio

This is personal operational tooling, not enterprise endpoint software. Its value in the portfolio is the engineering path it makes visible: start with a small repeated problem, identify the boundary of the available scripting surface, use a narrow native interop layer, constrain the scope of change, and verify the final system state.

## What It Demonstrates

- PowerShell automation driven by a real repeated user task
- Windows process management beyond the built-in PowerShell surface
- embedded C# and P/Invoke for focused Win32 interoperability
- rollback, handle cleanup, timeout handling, and post-change verification
- user-oriented documentation that makes technical concepts easier to investigate
