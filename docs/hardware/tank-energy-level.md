# Tank energy level

Block 27 holds two 48-bit values, high word first, that the vendor names `OADR_GRID_PRESENT_ENERGY_LEVEL` (params 10-12) and `OADR_GRID_TOTAL_ENERGY_LEVEL` (params 13-15). This page calls them present and total. On an HPTS-66 they behave like the energy still needed to reheat the tank (present) and the tank's capacity (total) (**partly verified on hardware**: the behaviour below was observed on one unit; the meaning and the units are unverified). See [Blocks](../protocol/blocks.md#block-27).

## Observed on an HPTS-66

One unit, firmware 6.0, HYBRID mode, 145 F setpoint, read once a minute for several days:

- **High words.** Params 10, 11, 13 and 14 read 0 throughout. Only the low words, params 12 and 15, moved.
- **Total changes scale.** Total took four values: 5916, 6324, 9622 and 10302. It changed with no mode change, sometimes alternating between two values on successive reads. Present changed in proportion in the same reply, so the ratio present/total stayed continuous across a change, to within one step.
- **Steps.** Present moves in steps: 85 while total read 5916 or 6324, and 136 (occasionally 153) while total read 9622 or 10302. About 75 steps span the range.
- **Standby.** With no draw, present rose by about 2% of total an hour.
- **Draws.** Present rose steeply after a large draw. The rise started a few minutes after the water began running and continued after it stopped. After a 14-minute shower that overlapped a dishwasher fill, it went from 0 to 74% of total within about 15 minutes. After two morning showers it went from 15% to 59%. A 9-minute shower during a compressor run raised it only to about 5%.
- **Reheat.** While the compressor ran, present fell at a steady rate: about 85 every 3-4 minutes while total read 5916 or 6324, so about 1,200-1,500 an hour. If the unit is watt-hours, that matches the heat a 356 W heat pump delivers (**unverified**). Present reached 0 between 25 and 60 minutes before the compressor stopped.
- **Compressor starts.** Every compressor start in the period happened when present was 20-32% of total, and each coincided with the start of a draw.
- **Hot water availability does not follow it.** Param 23 read Low while present was 13-15% of total with no draw, and High while present rose through 27-51% of total during a draw ([hot water availability](hot-water-availability.md)).

## Reading it

100 × (1 − present ÷ total) estimates the hot water remaining, as a percentage. Read both values from the same reply, since total can change between reads.

If total is watt-hours, 6324 is the heat released by a 66-gallon tank cooling about 39 F, from the 145 F setpoint to roughly shower temperature (**unverified**).

## Observed on an HPTS-50

On the HPTS-50 test unit, param 12 moved in steps of 30 in HYBRID and 75 in ELECTRIC and rose after a hot water draw. Param 15 read 1626 in HYBRID and 4875 in ELECTRIC and changed with the mode ([Blocks](../protocol/blocks.md#block-27)).
