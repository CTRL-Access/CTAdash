# Device Library

*Production figures current as of August 17, 2026*

| | |
|---|---:|
| Total built | 114 |
| Device types | 16 |
| QA-cleared, ready to distribute | 105 |
| Failed QA | 9 |
| QA pass rate | 92% |

---

## Devices in production

Named types confirmed in the August 13 production log. Three further types have been added since and need itemising here.

| Device | Category | Notes |
|---|---|---|
| MMC10 Beverage Opener | Daily living | Highest volume item. Older model file, watch bed levelling and plate crowding. |
| Jar Opener (30mm) | Daily living | Size-graded set, print all three. |
| Jar Opener (35mm) | Daily living | |
| Jar Opener (40mm) | Daily living | |
| Bag Carrier | Daily living | Distributes load across the forearm. |
| Key Turner | Daily living | High demand, low print time. Good beginner build. |
| Blister Pack Opener | Daily living | |
| Tube Opener | Daily living | |
| Signature Guide | Writing | Pairs well with the palm pen holder in a kit. |
| Palm Pen Holder | Writing | |
| Braille Stylus Set | Writing | |
| Book Page Holder | Reading | One-handed. This is the item Guelph Public Library is interested in across all branches. |
| Spruce Joystick Case | Gaming and access | Enclosure only, joystick module sourced separately. |
| *Type 14* | To be logged | Added since August 13 |
| *Type 15* | To be logged | Added since August 13 |
| *Type 16* | To be logged | Added since August 13 |

---

## Print settings

Defaults across the library unless a specific repo README says otherwise.

| Setting | Value |
|---|---|
| Layer height | 0.2mm |
| Infill | 20% |
| Supports | Only where the source repo specifies |
| Material, general | PLA |
| Material, high-wear | PETG |
| Material, flexible parts | TPU |

**Known issues:** plate overcrowding causes adhesion failures and is the main driver of the 9 QA rejections. Fewer parts per plate.

---

## Where designs come from

All designs are open-source from the [Makers Making Change library](https://www.makersmakingchange.com/project/). We print and assemble, we do not redesign unless there is a fit problem worth reporting upstream.

Individual device repositories live at [github.com/makersmakingchange](https://github.com/makersmakingchange).

---

## Lifecycle

1. **Select** a device from the MMC library, or claim an open request from the MMC request portal
2. **Print** to the settings above
3. **Assemble** per the source repo instructions
4. **QA** against the checklist for that device type
5. **Log** in the build tracker (built, pass or hold, date, builder)
6. **Package** with the device insert card
7. **Distribute** direct to requester or via a community partner

---

## QA checklist, general

Every device, regardless of type:

- [ ] No sharp edges, no stringing, no unremoved support scars on contact surfaces
- [ ] Layer adhesion sound, no visible delamination
- [ ] Moving parts move, fixed parts do not
- [ ] Fits its intended object or hand position
- [ ] Electronics, if any: continuity checked, jack secure
- [ ] Logged in the build tracker

A device that fails goes in the QA hold bin with a sticky note saying why. It does not go back on the shelf.
