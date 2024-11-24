Timelapse feature is enabled by default but to use the **layermacro** mode which grabs a frame every layer change you need to add the **`TIMELAPSE_TAKE_FRAME`** macro to your slicer so that it is added to the Gcode before or after a layer change.

- **OrcaSlicer:**

    Go to Printer Settings → Machine G-code → Before layer change G-code → Add **`TIMELAPSE_TAKE_FRAME`**

- **FlsunSlicer / PrusaSlicer / SuperSlicer:**

    Go to Printer Settings → Custom G-code → Before layer change Gcode → Add **`TIMELAPSE_TAKE_FRAME`**