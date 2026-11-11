# Security Policy

## Reporting a vulnerability

Please report suspected vulnerabilities privately, using the **Report a vulnerability** button on the Security tab of this repository. If that button is not there, or you would rather not go through GitHub, email david.anderson@excelano.com instead. I aim to respond within seven days.

Please do not open public issues for security problems.

## Supported versions

The latest release receives security fixes. Older versions are not supported. A fix ships in a new tagged version; update the package dependency to pick it up.

## What Bogenzeit for Swift can access

The package makes no network request, opens no socket and links no networking or analytics code. It reads nothing from the device: the app using it supplies the instant and the coordinates.

## What Bogenzeit for Swift stores

Nothing. Every reading is computed from what the app passes in, and the package keeps no copy.
