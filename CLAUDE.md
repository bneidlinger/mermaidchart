# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a technical documentation project focused on door access control systems and security hardware configurations. The repository contains:
- Mermaid flowchart diagrams describing door hardware connections
- PDF schematics of wiring diagrams
- PNG assets of door hardware components

## Common Tasks

### Working with Mermaid Diagrams
- The main diagram is in `autooperatordoor.txt` - a Mermaid flowchart showing connections between door hardware components
- When editing diagrams, maintain the existing flowchart LR (left-to-right) format
- Use proper Mermaid syntax for connections: `-->` for solid lines, `-.->` for dotted lines
- Include technical details in node labels using `<br>` for line breaks and `&nbsp;` for spaces

### Hardware Components Referenced
The diagrams document connections between:
- iSTAR Edge controllers (1-door systems)
- Card readers (Wiegand 22/6 interface)
- Electric strikes (24 VDC / 12 VDC)
- REX (Request to Exit) motion sensors
- Auto door operators
- Power supplies with battery backup

### Asset Management
- Hardware component images are stored in `/assets/` directory
- Current assets include: ACM8, HID readers, iSTAR controllers, PAM relays, REX sensors, RM4, and strike components

## Technical Standards
- Wiring notation follows standard access control conventions (NO/COM for normally open/common, D0/D1 for Wiegand data)
- Power specifications are typically 24 VDC or 12 VDC
- Dry contacts are used for triggers and monitoring

## Documentation Format
- Technical diagrams use Mermaid syntax for maintainability
- Hand-drawn schematics are saved as PDFs for reference
- Component images are PNG format for clarity