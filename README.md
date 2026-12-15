# udev-rules

This extension adds syntax highlighting for udev rules for Microsoft Visual Studio Code. [📦 Install from VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=dpkristensen-garmin.udev-rules)

For more information about udev, see https://www.freedesktop.org/software/systemd/man/udev.html

## Markdown code blocks

Syntax highlighting is also available inside fenced code blocks tagged with `udev` in Markdown files:

~~~markdown
```udev
# Allow access to USB devices
SUBSYSTEM=="usb", MODE="0660", GROUP="plugdev"
```
~~~

Only works in the Text Editor and new [Markdown Editor](https://code.visualstudio.com/Docs/languages/markdown#_markdown-editor), not in [Markdown Preview](https://code.visualstudio.com/Docs/languages/markdown#_markdown-preview)!

# Legal Stuff

The author of this package is NOT affiliated with www.freedesktop.org, the authors of the udev package, or Visual Studio Code.

Please read the Software License ([LICENSE.md](LICENSE.md)) and Contributor License Agreement ([CLA.md](CLA.md)).
