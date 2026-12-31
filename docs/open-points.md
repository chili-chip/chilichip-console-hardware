# Open points

What is left before the first order.

| # | Point | Status |
|---|---|---|
| 1 | Check the 1.1 V tracks on the first boards | All connections are routed. The last tracks to U1 pin 23 and pin 39 (+1V1) are 0.127 mm wide instead of 0.25 mm, because there is no space between the pins. Measure the voltage at TP6 with the processor busy |
| 1a | Vias under the RM2 | Tented ground vias sit under the RM2 body (not under the antenna). Check this against the RM2 datasheet before ordering |
| 2 | Parts with low stock | All LCSC numbers are picked. L1 shows 0 in stock and L2 only 340, see [parts list](parts.md#watch-the-stock) |
| 3 | Parts we leave out | Radio, rumble and clock are [not fitted](parts.md#not-fitted) at launch. Radio points 1a and 7 only matter when the radio is fitted |
| 4 | Charge LED light pipe | D1 at (8, 2) on the front. The casing has a 1.6 mm frosted pipe over it; check the light on the first boards |
| 5 | USB-C moved 1 mm left | Casing model: `USB_X` 19.3 → 18.3 |
| 6 | Speaker position | Chosen: a 15 × 11 × 3 mm speaker on its edge below the board, sound holes in the bottom edge of the case. The wire runs from J4 down the right side. Check the length and the sound on the first boards |
| 7 | Radio range | Panel (y 5.7 to 40.3) is clear of the antenna keep-out. Test the range on the first boards |
| 8 | Firmware board file | Same pins as main board v4 with the 2.0" TFT (`dbi_st7789_scaled`). GP24 USB sense is optional |
| 9 | EU battery rule (issue #3) | The battery is on a plug and taped, so the user can replace it |
| 10 | Production test (issue #11) | 11 test pads on the back: power rails, SWD, RUN and the spare GPIOs |
| 11 | Tilt sensor | Fitted. Check the [directions](design.md#tilt-sensor) on the first boards with the `hardware-test` program from 32blit-sdk |
| 12 | Bring-up | Order, assemble, flash, check every block |
