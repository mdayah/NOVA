# NOVA - Screen Library Editor

## Overview

NOVA is a specialized **text and screen library (.SLB) editor** used for creating and maintaining the screen definitions and configuration files used by [the DOS business software in MCS](https://github.com/mdayah/MCS).

## Directory Structure

```
NOVA/
├── NSEDIT.EXE      # Main editor executable (193K)
├── NSLIB.EXE       # Library viewer/manager (60K)
├── NSRES.EXE       # Resource manager (69K)
├── NSEDIT.DAT      # Editor data file (78K)
├── NSEDIT.CFG      # Configuration (224 bytes)
├── NSPOP.COM       # Popup utility (12 bytes)
└── NSREM.COM       # Memory resident utility (298 bytes)
```

## Components

### NSEDIT.EXE - Screen Editor
The primary tool for creating and editing:
- Screen layout definitions (.SLB files)
- Menu structures
- Form designs
- Data entry screens

### NSLIB.EXE - Library Manager
Manages collections of screen definitions:
- View existing screens
- Import/export screen data
- Organize screen libraries

### NSRES.EXE - Resource Manager
Handles resource files and configurations:
- Screen resources
- Font definitions
- Color schemes

### TSR Utilities
- **NSPOP.COM** - Popup editor access
- **NSREM.COM** - Memory-resident helper

## Usage

The NOVA editor is used to create the .SLB (Screen Library) files found in each application:
- AC.SLB, AR.SLB, AP.SLB, etc.
- Menu screens, data entry forms
- Report layouts

## File dates

The files run from January 1989 to January 1999. See the commit history, which follows them.

## Running

```bash
# In DOSBox
NSEDIT.EXE
```

## Related Files in Projects

Each application contains .SLB files created with NOVA:
```
PROJECT/
├── AC/
│   └── AC.SLB      # Accounting screens
├── AR/
│   └── AR.SLB      # Accounts Receivable screens
└── ...
```
