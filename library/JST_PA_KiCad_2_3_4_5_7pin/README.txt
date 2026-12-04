# JST PA 2.00 mm top-entry footprints (no boss)

Included: B02B-PASK, B03B-PASK, B04B-PASK, B05B-PASK, B07B-PASK.
These are **custom, unverified** KiCad footprints created from the JST PA family published PCB hole pitch (2.00mm) and header width B=2N+2 mm.
Pads: 0.8mm drill and 1.4mm diameter; pad 1 rectangular, all others circular.
**Important:** the body outline is approximate, not a validated collision envelope. The PCB manufacturer's hole tolerance, exact header variant (boss/no boss, vertical/right-angle), front-back and pin-1 orientation MUST be verified against the JST engineering drawing and an actual part before PCB production.

Official drawing: https://www.jst.com/wp-content/uploads/2021/08/ePA-F-new.pdf

In KiCad: Preferences > Manage Footprint Libraries > Project Specific or Global Libraries > Add Existing Library and choose JST_PA_Custom.pretty.
Then choose JST_PA_Custom:<corresponding footprint name> from Assign Footprints.

Not suitable for SxxB-PASK-2 (right angle), BxxB-PASK-1 (with boss), or surface mount parts.
