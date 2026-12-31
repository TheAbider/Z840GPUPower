# Fourth 6-pin GPU lead for the HP Z840

HP's 1125 W supply for the Z840 has four GPU outputs, but HP's cable only uses three of them. The last six holes in the plug are empty. Put wires in those and you get a fourth 6-pin lead.

I did this to my Z840 years ago and it still works. When I asked for a schematic in 2020 nobody had one, so here's the wiring.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="images/wiring-phone-dark.svg">
  <source media="(max-width: 600px)" srcset="images/wiring-phone.svg">
  <source media="(prefers-color-scheme: dark)" srcset="images/wiring-dark.svg">
  <img alt="The wiring from the supply to the graphics cards. The supply has four outputs, 12.2V-G1 to 12.2V-G4, with 18 A each. Each one feeds three +12 V pins and three ground pins of the white 24-pin plug C2, and from there pins 1, 2, 3 (+12 V) and 4, 5, 6 (ground) of a 6-pin GPU plug. HP's cable has G1, G2, and G3. G4 is the lead added by hand." src="images/wiring.svg">
</picture>

## Pinout

| White 24-pin plug | 6-pin GPU plug | Carries |
| --- | --- | --- |
| Three empty holes in the 12 V row | Pins 1, 2, 3 | +12 V from output G4 |
| Three empty holes in the ground row | Pins 4, 5, 6 (the clip side) | Ground |

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="images/pins-phone-dark.svg">
  <source media="(max-width: 600px)" srcset="images/pins-phone.svg">
  <source media="(prefers-color-scheme: dark)" srcset="images/pins-dark.svg">
  <img alt="Which hole goes where. The ground row of the white 24-pin plug goes to pins 4, 5, 6 of the 6-pin plugs, the side with the clip. The +12 V row goes to pins 1, 2, 3. The last three of both rows are the ones HP leaves empty: they make G4. Never swap the two rows." src="images/pins.svg">
</picture>

- Don't swap the rows. That puts 12 V on the card's ground.
- This is the middle white plug, the one HP's 6-pin leads come out of. The other two look the same but [carry other things](#the-other-two-plugs).
- The order within a row doesn't matter. All three 12 V pins are the same output.
- The G1 to G3 order in the picture is my numbering. HP doesn't publish it, and every group of six is wired the same way.

## Adding the lead

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="images/cable-phone-dark.svg">
  <source media="(max-width: 600px)" srcset="images/cable-phone.svg">
  <source media="(prefers-color-scheme: dark)" srcset="images/cable-dark.svg">
  <img alt="HP's cable fills 18 of the 24 holes, six wires each for G1, G2, and G3. The six empty ones sit together at one end of the plug and make the fourth lead." src="images/cable.svg">
</picture>

You need a meter, a 6-pin GPU plug, crimp contacts that fit both plugs, a crimp tool, and wire at least as thick as HP's.

1. Check the label on your supply. If it doesn't list G4, stop. This is for the 1125 W supply, not the 850 W one.
2. Shut the machine down, unplug it, and take the supply out.
3. Find the rows with the meter on continuity. Go from the clip side of one of HP's 6-pin plugs to the white plug its wires run to. The hole that beeps is in the ground row.
4. Run six wires from the empty holes to the new plug: 12 V row to pins 1, 2, 3 and ground row to pins 4, 5, 6.
5. Test it with no card connected. Put the supply back, power on, and compare the new lead with one of HP's. 12 V and ground have to be in the same places.
6. Shut down and connect the card.

## Limits

- You don't get more watts out of it. The whole supply does 1125 W on 100 V, 1275 W on 115 to 127 V, and 1450 W on 200 to 240 V.
- Each GPU output is rated for 18 A at 12.2 V, about 220 W. A 6-pin plug is meant for 75 W.
- HP's service guide allows two 300 W cards or three 225 W cards with this supply.
- HP doesn't offer a fourth lead, so you do this at your own risk.

## The other two plugs

The supply has three white 24-pin plugs that look the same. HP's cable table splits them like this:

| Plug | Goes to |
| --- | --- |
| C1 | P1 on the mainboard, the hard drive cable H1, and the drive plugs D1 to D5 |
| C2, the middle one | The graphics cards: G1, G2, and G3 |
| C3 | P2, P3, and P4 on the mainboard |

C2 is only 12 V and ground. The label also lists 5 V standby and a small 12 V output called 12VN, and those have to come out of the other two. Don't use this pin map on C1 or C3.

For those, the [2016 meter readings](https://web.archive.org/web/20210123081455/https://andybrown.me.uk/forum/index.php?topic=108.0) cover all three plugs of the Z820's supply, and [this Z840 case swap](https://web.archive.org/web/20260214204418/https://projects.diegoromero.eu/hacking-the-hp-z840-into-a-standard-case/) measured the power connectors on the Z840's mainboard.

## Which supplies have it

| Supply | Pins in the middle plug | GPU outputs on the label |
| --- | --- | --- |
| Z840: HP 719799-003 and 719799-004, spare 860477-001, Delta DPS-1125AB-1 A | 24 | G1, G2, G3, G4 |
| Z820: HP 623196-002, Delta DPS-1125AB A | 18 | G1, G2, G3 |

Only the Z840's supply has the fourth output. The two can't be swapped either: standby is 5 V on the Z840 and 11 V on the Z820.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="images/supplies-phone-dark.svg">
  <source media="(max-width: 600px)" srcset="images/supplies-phone.svg">
  <source media="(prefers-color-scheme: dark)" srcset="images/supplies-dark.svg">
  <img alt="The GPU plug of the Z820's supply has 18 pins and three outputs. The Z840's has 24 pins and four outputs." src="images/supplies.svg">
</picture>

## Sources

| What | Where |
| --- | --- |
| G1 to G4 on the label, 18 A each at 12.2 V, and 24 pins in the middle plug | [Photos of a 719799-004](https://pcserverandparts.com/hp-power-supply-1125w-for-hp-z840-workstation-860477-001/), and [the label typed out](https://www.itcreations.com/product/63988) |
| HP's cable runs from that plug (C2) to G1, G2, and G3, with no G4 | [HP Z840 service guide](https://h10032.www1.hp.com/ctg/Manual/c04823811.pdf), page 75. The card limits are on page 20. |
| 12 V on pins 1, 2, and 3 of the 6-pin plug, ground on pins 4, 5, and 6, clip on the ground side | [HP xw9300 guide](https://h10032.www1.hp.com/ctg/Manual/c00293075.pdf), page 190 |
| One row of the big plug is all 12 V, the other all ground | My own look at the Z840's plug in 2020, and [meter readings of the Z820's version](https://web.archive.org/web/20210123081455/https://andybrown.me.uk/forum/index.php?topic=108.0) from 2016 |
| The Z820's supply stops at G3 | [Photos and label](https://www.cpumedics.com/hp-dps-1125ab-a-1125w-power-supply-for-hp-z820-workstation/) |
| The Z840's plug can feed four GPU plugs | [ModDIY sells a cable that does it](https://www.moddiy.com/products/6630/4-x-8-Pin-PCIE-Graphic-Card-GPU-Power-Cable-for-HP-Z840.html) |

I couldn't find a schematic from HP for the inside of the supply, so the drawings only show the GPU side. If you have a Z840 supply and a meter, [send me your readings](https://github.com/TheAbider/Z840GPUPower/issues/new?template=meter-readings.yml) and I'll add them.

## The forum thread

I asked about this [on HP's forum](https://h30434.www3.hp.com/t5/Business-PCs-Workstations-and-Point-of-Sale-Systems/Z840-1125w-4x-6-pin/td-p/7886859) in December 2020. I was told it would overload the rails, that there are only two GPU rails, and that the extra one is "redundant (not-connected)". I did it anyway, and in 2026 I [posted the answer](https://h30434.www3.hp.com/t5/Business-PCs-Workstations-and-Point-of-Sale-Systems/Z840-1125W-4x-6-pin-six-years-later-I-was-right-and-it-works/m-p/9760988).

MIT license. Use the pictures wherever you like. As PNG files: [the wiring](images/gpu-wiring-schematic.png), [the pins](images/fourth-lead-pin-map.png), [HP's cable](images/gpu-cable-fourth-lead.png), and [both supplies](images/z840-vs-z820-gpu-plug.png).
