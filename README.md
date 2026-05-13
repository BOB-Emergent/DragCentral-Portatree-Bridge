# DragCentral Portatree Bridge

A modern registration bridge for Portatree Drag Racing timing software.

## Vision
DragCentral replaces the manual paper-and-USB headache with a digital pipeline. It provides a web-based registration portal for racers and a smart local bridge tool to sync that data into Portatree's Paradox database files.

## Core Logic
- **Binary Paradox Sync:** Pure Python implementation for writing .db, .PX, and .VAL files.
- **Identity-Aware Merge:** Matches racers by Name + Number to handle updates vs new entries.
- **Smart Suffixing:** Automatically handles 'A' suffixes for number collisions.
- **M-Prefix Grouping:** Specialized sorting for track sheets.
- **Printable Reports:** Automatic generation of 3-box round tracking sheets.

## Setup
Refer to the `BridgeController.py` instructions for USB track deployment.