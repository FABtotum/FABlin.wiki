FABtotum add-ons
----------------

Add-on IDs from 0 to 99 are reserved for FABtotum products. At present the following are recognized and officially supported:

|  ID | Name               | Working mode |
| --: | ------------------ | ------------ |
| `1` | Hybrid Head        | `0` (Hybrid) |
| `2` | Printing Head      | `1` (FFF)    |
| `3` | Milling Head       | `3` (CNC)    |
| `4` | [[Laser Head]]     | `2` (Laser)  |
| `6` | [[Printing Head PRO]] | `1` (FFF) |
| `7` | [[Laser Head PRO]] | `2` (Laser)  |


Third party add-ons
-------------------

Third party add-ons can be identified with IDs from 100 to 255.


Add-on installation
-------------------

_FABtotum add-ons should always be installed by the UI to guarantee proper initialization._

In general the correct procedure to change add-ons is:

1. Disable current add-ons: `M793 S0`. All relevant IO pins will be disabled.
2. Possibly remove installed add-ons, head or bed.
3. Physically install new add-ons.
4. Set a convenient working mode with `M450 Sxx`.
5. Set an add-on ID with `M793 Sxx`.
6. Configure firmware.
