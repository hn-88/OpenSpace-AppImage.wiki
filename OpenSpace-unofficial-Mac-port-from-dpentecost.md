Unofficial OpenSpace port repository - https://github.com/dpentecost/openspace-mac-port

## Usage
Download the dmg from https://github.com/dpentecost/openspace-mac-port/releases

Double-click the dmg to install in usual Mac fashion by dragging and dropping all three to Applications folder - 
- OpenSpace: the launcher, for choosing a profile and window;
- OpenSpace Desktop: starts straight into the desktop view;
- OpenSpace Dome: starts straight into the dome preview.

## Notes
- Trail line width default of 10 (v0.6.0.248) may look too wide compared to stock OpenSpace on other platforms. We can reduce the linewidth from 10 to 2 for all trails with `openspace.setPropertyValue("Scene.*rail.Renderable.Appearance.LineWidth", 2.000000)` in the console (File > Show Console, or the ` back-tick key).
- Currently (v0.6.0.248) pasting into the console doesn't work. Typing in values and hitting enter works. Copy-pasting works OK on the web-based console at https://hn-88.github.io/openspace-scripts/OpenSpace-Console/
- The user, logs, sync directory and so on, anything which needs to be writable, is kept in /User/&lt;your username&gt;/Library/Application Support/OpenSpace
- The other directories are inside the app - `openspace.cfg`, `config`, `data`, `modules`, `shaders` folders etc are in `/Applications/OpenSpace.app/Contents/Resources/OpenSpace` folder, following the usual Mac convention.
- Molecule module is not yet functional (v0.7.0.337)
- CEF UI overlay is not implemented (v0.7.0.337), the web ui is auto-opened using Safari.
- Renderable video plane and sphere examples work, even though a Libmpv API error is shown.