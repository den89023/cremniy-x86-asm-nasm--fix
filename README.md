# Cremniy Intel x86 Assembly Fix

A custom, high-performance replacement file for `CustomCodeEditor.cpp` that implements a robust, hardcoded Qt-based syntax highlighting engine for Intel x86 Assembly (`.asm`) and various language mapping configuration files. Designed specifically for dark themes.

---

## 📝 Description

This modification provides a complete, drop-in replacement file to fix the broken or limited assembly syntax highlighting in the code editor. Instead of relying on restrictive XML-based highlighters that fail to parse tokens correctly, this implementation uses a custom native `QStyleSyntaxHighlighter` engine tuned specifically for Intel x86 Assembly structure.

It applies a balanced, eye-friendly pastel palette inspired by modern dark IDE themes (like One Dark), ensuring optimal contrast and readability without burning your eyes.

### Key Features:
* **Custom Assembly Parsing:** Distinct color groups for Intel x86 instructions, registers, and numbers.
* **Smart Bracket Highlighting:** Memory references inside square brackets `[...]` are highlighted in a soft yellow.
* **Label & Section Detection:** Properly highlights critical symbols like `_start`, `section .text`, `.data`, and `.bss` in a deep violet.
* **Drop-in Replacement:** No complex code merging required—just replace the file and recompile.
* **GPLv3 Compliant:** Fully open-source and free to distribute under the terms of the GNU General Public License.

---

## 📸 Screenshots

### Fixed Highlighting in Action
<kbd>![Fixed Highlighting Implementation](test.png)</kbd>

---

## 🚀 How to Install & Use

Follow these simple steps to replace the file and compile the project with the updated highlighting mechanism.

### Prerequisites
* **OS:** Linux (Tested on Fedora)
* **Framework:** Qt 5 / Qt 6 development libraries
* **Build System:** CMake & `gmake`

### Installation Steps

1. **Download the File:**
   Download the modified `CustomCodeEditor.cpp` from this repository.

2. **Replace the Original File:**
   Copy and overwrite the downloaded file directly into the editor's widget source directory:
   ```bash
   cp CustomCodeEditor.cpp /path/to/cremniy/src/libs/CodeEditor/src/widgets/CustomCodeEditor.cpp
