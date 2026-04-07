## Mac OS X STIGViewer 3.7.0

Currently, DISA's (https://cyber.mil) latest 3.X version of STIGViewer is not supported on OS X. For many Mac users, this means finding other means or workarounds, such as installing a Virtual Machine (VM) to meet the DoD STIG requirements.

## Why does this matter?

Example:
DISA regularly releases newer versions of STIGs with updated Vulnerability Identification (V-ID) numbers and also new versions of STIGViewer.

Without using the newer version of STIGViewer, the updated V-IDs cannot be seen.

Additionally, Security Content Automation Protocols (SCAPs) cannot successfully map to previous or legacy V-IDs without using the most up-to-date STIG Viewer.

While this may be a small or minuscule example, having the most up-to-date STIGViewer is important for overall accuracy and compliance.

## Solution

Using Claude Code AI, the existing Linux 3.7.0 version was adapted to recreate it for Mac OS X as a native application bundle.

## Result

Fully functional application supporting creating, importing, exporting, saving, and all other STIG Viewer 3 features.

## Technical Details

- **Version**: 3.7.0
- **Electron**: 40.1.0
- **Platform**: macOS 12.0 and later
- **Bundle ID**: mil.disa.stig.viewer

## Installation

1. Download the `STIG Viewer 3.app` from the releases
2. Move to your Applications folder
3. On first launch, right-click the app and select "Open" to bypass Gatekeeper

## Known Issues & Workaround

Because I am not the originator of STIGViewer, I was not comfortable signing it as an application that I created/made. This causes a security warning when trying to open the application on macOS.

<img width="263" height="231" alt="Security Warning" src="https://github.com/user-attachments/assets/602d4b93-241e-403d-9fda-425766089ef8" />

To fix this issue, perform the following:

1. Right-click (or Control-click) the application
2. Select "Open" from the context menu
3. Click "Open" in the security dialog

<img width="1023" height="614" alt="Security Settings" src="https://github.com/user-attachments/assets/87b4004a-b54a-45a0-8ee0-d5985e81d6ed" />

Alternatively, you can open System Settings > Privacy & Security and allow the application to run.

## Credits

- Original STIG Viewer by DISA (https://cyber.mil)
- macOS adaptation created with Claude Code AI
