# Keychron V1 Max - Custom QMK Fork
This repository is a specialized fork of the official Keychron QMK firmware, engineered exclusively for the Keychron V1 Max mechanical keyboard.

The primary objective of this fork is to push the boundaries of the board's per-key RGB lighting and add advanced custom functionalities that are currently missing from the upstream repositories, all while maintaining synchronization with Keychron's official updates.

## 🌟 Core Objectives
Advanced Animation Engine: Developing a robust collection of brand-new, complex dynamic RGB animations and lighting profiles designed specifically to leverage the V1 Max's layout.

Extended Functionality: Implementing custom quality-of-life features, and layer behaviors not found in the standard official QMK releases.

Laser-Focused Scope: Optimized and maintained strictly for the V1 Max hardware configuration to ensure maximum stability and performance without bloat.

Upstream Synchronization: Actively tracking the keychron/qmk_firmware repository to regularly pull in official core updates, bug fixes, and wireless/hardware-level improvements.

## 🛠️ Getting Started
To build the firmware for this specific layout, ensure your local QMK environment is set up and run:

Bash
qmk compile -kb keychron/v1_max/ansi/knob -km custom_animations

(Adjust the layout/variant subfolder name if you are using the ISO or non-knob versions)
