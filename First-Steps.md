# First steps

## Connecting

The header shows the connection state. With **Connect automatically** on (the default) the app connects as soon as exactly one DCA75 is present; otherwise press **Connect**. Once connected the header shows the unit's serial number and firmware, and the footer shows the battery, the 12 V rail, Vref and the calibrated sense resistor.

The unit powers itself off after a few minutes idle. Press its button or replug it and the app reconnects.

## Identify

Clip a component into the red, green and blue leads (any order) and press **Test**. The result card shows:

- the component type and flags (NPN/PNP, silicon/germanium, Darlington, body diode…);
- the **pinout by lead color**, exactly as on the unit's display;
- all measured parameters.

The unit is silent for the few seconds a test takes; that is normal.

![A saved reading on the Identify tab](images/identify-reading.png)

Left: the result card with type, flags, pinout by lead color and every parameter. Right: where the reading falls among its bin siblings, once it is tagged.

### Drafts

A test started with the **button on the unit** appears as a **draft**: the same card with **Save** and **Discard** buttons. Tag it, then save it (Enter) or discard it (Backspace). Several drafts queue in a tray so you can work through a bag of parts. Tests started from the app's Test button are saved immediately. Both behaviors can be swapped in Settings. Drafts live in memory only: quitting the app discards any that are still unsaved, without asking.

![A draft from the unit button waiting to be saved or discarded](images/identify-draft.png)

The badge on the Identify tab counts waiting drafts. Here an MP40A came in from the unit's button; the bin panel already compares it with the bin chosen for the previous part, which is why it lands at the 0th percentile.

## Tagging

Under the result: **part number** (type it and press Enter to create the part), **bin** (a lot, bag or batch of that part), a free **label**, **notes** and a **star**. Tags save on their own.

Once a reading is tagged into a part or bin, the right‑hand panel shows **where it falls**: its percentile among its siblings for each headline parameter, with a histogram.

## Follow‑up measurements

After a saved identify the app can run extra measurements automatically (Settings):

- **DCA55‑equivalent** figures for transistors;
- **reverse leakage** for diodes and for a transistor's collector–base junction.

See [Extra measurements](Extra-Measurements). With **Pedal Builder** on (Settings), each transistor and diode reading also shows which classic circuit positions it is valid for; see [Pedal Builder](Pedal-Builder).

![The follow‑up cards under a reading: DCA55‑equivalent, reverse leakage and pedal circuits, then the tag fields](images/identify-cards.png)

Scroll down under the result for the follow‑up cards and the tag fields.

## History

![The History tab](images/history.png)

Every saved reading, newest first, with its headline figures and pinout. Filter by type with the chips, search labels, notes, parts and bins, tick rows for bulk tagging or deletion, and export CSV with the download icon.

## No unit yet? Demo device

*Available from version 0.3.0.*

Settings → **Demo device** runs the app against a simulated DCA75 built from real captured parts (a 2N5088, an MP40A germanium PNP, a J201, a silicon diode and a germanium diode). Identify, unit‑button drafts, every sweep and the follow‑up measurements all work. A banner shows which part is "clipped in", with **Press unit button** and **Next part** controls. Demo readings are recorded under a demo session; **Delete demo readings** in Settings removes them all.

![Settings, with the demo device and every follow‑up switch on](images/settings.png)
