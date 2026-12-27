<p align="center">
  <img src=".github/assets/banner.png" alt="Z840 GPU Power" width="100%">
</p>
<p align="center">
  <strong>HP left one out. Here's the wiring.</strong>
</p>
<p align="center">
  Pinout, pictures, and steps for adding the missing GPU lead yourself.
</p>
<p align="center">
  <a href="#pinout">Pinout</a> &bull;
  <a href="#adding-the-lead">Adding the Lead</a> &bull;
  <a href="#limits">Limits</a> &bull;
  <a href="#the-other-two-plugs">The Other Two Plugs</a> &bull;
  <a href="#compatible-supplies">Compatible Supplies</a> &bull;
  <a href="#sources">Sources</a>
</p>
<p align="center">
  <img alt="Workstation HP Z840" src="https://img.shields.io/badge/workstation-HP%20Z840-0096D6?logo=hp&logoColor=white">
  <img alt="Power supply 1125 W" src="https://img.shields.io/badge/power%20supply-1125%20W-6f42c1">
  <img alt="License MIT" src="https://img.shields.io/badge/license-MIT-green">
</p>

---

HP's 1125 W supply for the Z840 has four GPU outputs, but HP's cable only uses three of them. Six holes in the plug stay empty. Fill those six and you get a fourth 6-pin GPU lead with an output of its own.

I did this to my Z840 years ago. It works, and nothing has burned down. When I asked for a schematic in 2020 nobody had one, so here's the wiring for anyone else who needs it.

![Wiring diagram. Four GPU outputs run through the white 24-pin plug to four 6-pin GPU plugs. HP's cable covers the first three, the fourth is added by hand.](images/gpu-wiring-schematic.png)

## Pinout

![Pin map. The ground row of the 24-pin plug goes to pins 4, 5 and 6 of the 6-pin plug, the side with the clip. The 12 V row goes to pins 1, 2 and 3.](images/fourth-lead-pin-map.png)

| White 24-Pin Plug | 6-Pin GPU Plug | Carries |
| --- | --- | --- |
| Three empty holes in the 12 V row | Pins 1, 2, and 3 | +12 V from output G4 |
| Three empty holes in the ground row | Pins 4, 5, and 6, the side with the clip | Ground |

> [!WARNING]
> Never swap the rows. That puts 12 V straight onto the card's ground.

- **This is for the middle white plug only**, the one HP's 6-pin leads come out of. The other two look the same but [carry other things](#the-other-two-plugs).
- It's the same pattern as HP's own three leads.
- The order within a row doesn't matter, because all three 12 V pins are the same output.
- The G1 to G3 order in the picture is just my numbering. HP doesn't publish it, and every group of six is wired the same way.

## Adding the Lead

![HP's cable fills 18 of the 24 holes. The six empty ones sit together at one end of the plug and make the fourth lead.](images/gpu-cable-fourth-lead.png)

You need a meter, a 6-pin GPU plug, crimp contacts that fit both plugs, a crimp tool, and wire at least as thick as HP's.

1. **Check the label on your supply.** If it doesn't list G4, stop. This is for the 1125 W supply, not the 850 W one.
2. **Take the supply out.** Shut the machine down and unplug it first.
3. **Find the rows** with the meter set to continuity. Go from the clip side of one of HP's 6-pin plugs to the white plug its wires run to. The hole that beeps is in the ground row.
4. **Run six wires** from the six empty holes to the new 6-pin plug: 12 V row to pins 1, 2, and 3, ground row to pins 4, 5, and 6.
5. **Test it with no card connected.** Put the supply back, power on, and compare the new lead with one of HP's using the meter. 12 V and ground have to be in the same places.
6. **Shut down and connect the card.** Add up what the whole machine draws and stay under the supply's limit.

## Limits

- More wires don't make more watts. The whole supply stops at 1125 W on 100 V, 1275 W on 115 to 127 V, and 1450 W on 200 to 240 V.
- Each GPU output is rated for 18 A at 12.2 V, which is about 220 W. A 6-pin plug is meant for 75 W.
- HP's service guide allows two 300 W cards or three 225 W cards with this supply.
- HP doesn't offer a fourth lead. You do this at your own risk.

## The Other Two Plugs

The supply has three white 24-pin plugs that look the same. HP's cable table splits them like this:

| Plug | Goes To |
| --- | --- |
| C1 | P1 on the mainboard, the hard drive cable H1, and the drive plugs D1 to D5 |
| C2, the middle one | The graphics cards: G1, G2, and G3 |
| C3 | P2, P3, and P4 on the mainboard |

C2 is only 12 V and ground. The label also lists 5 V standby and a small 12 V output called 12VN, and those have to come out of the other two. **Don't use this pin map on C1 or C3.**

If you need the pinout of those, the [2016 meter readings](https://web.archive.org/web/20210123081455/https://andybrown.me.uk/forum/index.php?topic=108.0) cover all three plugs of the Z820's supply, and [this Z840 case swap](https://web.archive.org/web/20260214204418/https://projects.diegoromero.eu/hacking-the-hp-z840-into-a-standard-case/) measured the power connectors on the Z840's mainboard.

## Compatible Supplies

| Supply | Pins in the Middle Plug | GPU Outputs on the Label |
| --- | --- | --- |
| Z840: HP 719799-003 and 719799-004, spare 860477-001, Delta DPS-1125AB-1 A | 24 | G1, G2, G3, G4 |
| Z820: HP 623196-002, Delta DPS-1125AB A | 18 | G1, G2, G3 |

Only the Z840's supply has the fourth output. The Z820's has the same wattage, but the two can't be swapped. Even the standby voltage is different: 5 V on the Z840, 11 V on the Z820.

![The Z820's GPU plug has 18 pins and three outputs. The Z840's has 24 pins and four outputs.](images/z840-vs-z820-gpu-plug.png)

## Sources

| What | Where |
| --- | --- |
| G1 to G4 on the label, 18 A each at 12.2 V, and 24 pins in the middle plug | [Photos of a 719799-004](https://pcserverandparts.com/hp-power-supply-1125w-for-hp-z840-workstation-860477-001/), and [the label typed out](https://www.itcreations.com/product/63988) |
| HP's cable runs from that plug (C2) to G1, G2, and G3, with no G4 | [HP Z840 service guide](https://h10032.www1.hp.com/ctg/Manual/c04823811.pdf), page 75. The card limits are on page 20. |
| 12 V on pins 1, 2, and 3 of the 6-pin plug, ground on pins 4, 5, and 6, clip on the ground side | [HP xw9300 guide](https://h10032.www1.hp.com/ctg/Manual/c00293075.pdf), page 190 |
| One row of the big plug is all 12 V, the other all ground | My own look at the Z840's plug in 2020, and [meter readings of the Z820's version](https://web.archive.org/web/20210123081455/https://andybrown.me.uk/forum/index.php?topic=108.0) from 2016 |
| The Z820's supply stops at G3 | [Photos and label](https://www.cpumedics.com/hp-dps-1125ab-a-1125w-power-supply-for-hp-z820-workstation/) |
| The Z840's plug can feed four GPU plugs | [ModDIY sells a cable that does it](https://www.moddiy.com/products/6630/4-x-8-Pin-PCIE-Graphic-Card-GPU-Power-Cable-for-HP-Z840.html) |

I couldn't find a schematic from HP for the inside of this supply. The drawings show the GPU side only, put together from the sources above. The 2016 readings are from a Z820, so if you have a Z840 supply and a meter, [send me yours](https://github.com/TheAbider/Z840GPUPower/issues/new?template=meter-readings.yml) and I'll add them.

## Background

In December 2020 I asked about this [on HP's forum](https://h30434.www3.hp.com/t5/Business-PCs-Workstations-and-Point-of-Sale-Systems/Z840-1125w-4x-6-pin/td-p/7886859). I was told it would overload the rails, that there are only two GPU rails, and that the extra one is "redundant (not-connected)". I did it anyway, and in 2026 I went back and [posted the answer](https://h30434.www3.hp.com/t5/Business-PCs-Workstations-and-Point-of-Sale-Systems/Z840-1125W-4x-6-pin-six-years-later-I-was-right-and-it-works/m-p/9760988).

## License

MIT. See [LICENSE](LICENSE). Use the pictures wherever you like.
