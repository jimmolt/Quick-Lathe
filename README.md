# Quick Lathe

Draw a half-profile of a turned part, give diameters off the spindle centerline, and get Haas SL-30 G-code. Single-file HTML app, works offline.

**Live app:** https://jimmolt.github.io/Quick-Lathe/

- OD turning and facing, ID boring, grooving, cutoff and threading (Haas canned cycles G71/G70, G72, G75, G76)
- Visible tool library and turret view with click-to-swap
- Right-click a corner point for a chamfer or radius, or a line to add a thread
- Starts from the origin (Z0 on the centerline); save and open jobs as files

**v1.0:** each operation (and a master "Cycles" button) can be Canned (Haas G71/G72/G75/G76) or Manual (long-hand G00/G01/G02/G03 and G32), so undercuts and other shapes canned cycles can't do can still be cut.

**v1.1:** true arc segments (right-click a line > Make arc). Draw ball ends and other round shapes; written as G02/G03. Undercut shapes like a ball behind a neck use Manual rough.

**v1.2:** Arc tool (button next to Draw points): each point makes a tangent arc; the first arc from the centerline is a ball. Right-click a segment for tangent-to-previous, tangent-to-next, ball arc, or a typed radius.

**v1.3:** every arc gets a dot at its top centre with Ø and Z pills to dimension to (balls resize and slide the rest of the part).
