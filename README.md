# TG-Toolkit
DNA reverse complimenter, Tm calculator, and handy links added to a custom macro-enabled Word Document for use with DNA and transgenic work in Word.

## Download
[Download the Latest Version](https://github.com/joseph-shiley/TG-Toolkit/releases/latest)

## Overview
Designed for use in transgenic DNA-related workflows that use Word. 

## Method
This document contains a custom macro-enabled Office document featuring a RibbonX interface and VBA functionality, writes output to Status Bar. 

## Features
**Status Bar Features:** (Automatic) - runs automatically, use by simply making a selection in Word by highlighting text. Output writes to the Status Bar in Word, (at the bottom of the window). Selection must be greater than 5 nt for the macro to fire. 
- **Length Counter:** 
    Counts the number of selected chars in the selected text, collapses spaces.
- **GC Content calculator:** 
    Counts the number of G's and C's in the selected text, then divides by the total character count in the selected text.
- **NEB Q5 2x MMX Tm Calculator:** (500nM primer concentration) 
    Returns the "Anneal At" temperature, which is the Q5 Tm computation +1C
- **NEB 2x Taq MMX Tm Calculator:** (500nM primer concentration) 
    Returns the "Anneal At" temperature, which is the Taq Tm computation -5C

**TG Toolkit Ribbon Features:** 
- **Enable all tools:** 
    Toggles all tools, including automatic Status Bar Features
- **DNA Reverse Complimenter:** 
    Make selection, then press button. Reverse and compliment sequence is copied to clipboard. 
- **Open Blast:** 
    Copies selected text to clipboard, then navigates to URL = "https://blast.ncbi.nlm.nih.gov/Blast.cgi?PROGRAM=blastn&PAGE_TYPE=BlastSearch&LINK_LOC=blasthome" in browser. 
- **Open Blat:** 
    Copies selected text to clipboard, then navigates to URL = "https://genome.ucsc.edu/cgi-bin/hgBlat" in browser. 
- **Open Crispor:** 
    Copies selected text to clipboard, then navigates to URL = "https://crispor.gi.ucsc.edu/" in browser. 
- **Open Ensembl:** 
    Copies selected text to clipboard, then navigates to URL = "https://may2025.archive.ensembl.org/index.html" in browser. 
- **Open Expasy:** 
    Copies selected text to clipboard, then navigates to URL = "https://web.expasy.org/translate/" in browser. 
- **NEB Cutter:** 
    Copies selected text to clipboard, then navigates to URL = "https://nc3.neb.com/NEBcutter/" in browser. 
- **NEB Tm Calculator:**
    Copies selected text to clipboard, then navigates to URL = "https://tmcalculator.neb.com/#!/main" in browser. 
- **Information:**
    Displays information and the current version.

## Security & Trusted Documents

This project contains VBA macros and a custom RibbonX interface. The document is saved in Microsoft Word's macro-enabled format (.docm).

### Microsoft Office Security

Microsoft Word may display a security warning when opening the document. This is normal behavior for macro-enabled documents.

Before enabling macros:

1. Make sure you downloaded the document from this official GitHub repository.
2. Verify that the downloaded filename and version match the latest release.
3. Review your organization's security policies if you're using a work computer.
4. Only enable macros if you trust the source and are comfortable running the VBA code.

### Trusted Documents

Depending on your Microsoft Office security settings, Word may restrict macros in documents downloaded from the internet.

If you trust this project and your organization's policies permit it, consult Microsoft's documentation for managing trusted documents and trusted locations.

**Important:** Do not bypass Office security warnings or enable macros in documents from unknown or unverified sources.

This project is distributed as-is, and users are responsible for following their organization's security requirements.

### Troubleshooting & Additional Resources
[Microsoft: Macros from the internet are blocked by default](https://learn.microsoft.com/en-us/deployoffice/security/internet-macros-blocked) 

[Microsoft: Trusted locations in Office](https://support.microsoft.com/en-us/office/add-remove-or-change-a-trusted-location-in-microsoft-office)

## Author and Copyright
Created by Joseph Shiley.
Copyright © 2026 Joseph Shiley. All rights reserved.
Please acknowledge the original author and link back to this repository when referencing this project.

## Updates
Check the Releases section for new versions and improvements. 

## Feedback
Suggestions, bug reports and feedback are welcome through GitHub Issues.






