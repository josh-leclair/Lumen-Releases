# Lumen

Windows downloads for Lumen, a Markdown knowledge library with quick search, capture, mental notes, and reference cards.

[Download the latest Windows setup](https://github.com/josh-leclair/Lumen-Releases/releases/latest)

## Install or upgrade

1. Quit any older copy of Lumen, including the tray icon.
2. Download and run the Windows x64 setup executable from Releases.
3. Launch Lumen from the Start menu. You can remove the older extracted ZIP folder afterward.

Setup installs for your Windows user. Your existing Markdown library, saved connection, settings, and drafts stay in their existing locations. Windows WebView2 is required; setup can install the runtime when needed. Workplace software policies still apply.

## Updates

In Lumen, open **Library → Settings → Windows updates**. Automatic checks can be turned off. When an update is available, choose **Update and restart**. Downloads are verified against Lumen's update signing key before installation. Updates never install silently in the background.

The installer does not yet have a Microsoft Authenticode certificate; Windows may display an unknown-publisher warning. The updater signature is separate from Windows publisher signing.

## Repository contents

This repository contains download instructions, compiled Windows installers, detached updater signatures, checksums, and update metadata. Source code and development history are maintained in a separate private repository. GitHub's automatic source archives for this repository contain only these public instructions.

Your Markdown files remain accessible outside Lumen. Updating the Windows application does not update a separately hosted Lumen Web container.
