# Peripheral spec: Coin counter (worked example)

> **This is an example.** It's the practice peripheral you'll build next in [Your first peripheral](your-first-peripheral.md). Read it first, so you know exactly what you're building. Every team's real `SPEC.md` has these same 8 sections.

| | |
|---|---|
| **Team / sub-group** | Example / Coin counter |
| **Owners** (2 names) | Alex Example, Sam Sample |
| **Type** | Full peripheral |
| **Slot number** | Given by OR |
| **Size budget** | Given by OR, in cells |
| **Status** | Example |

## 1. Purpose

Keeps the player's coin count for the game. The game adds coins when the player picks them up, clears them at the start of a level, and reads the total to draw it on screen. The count is also shown on 8 LEDs, so you can see it working on the FPGA board without a screen.

## 2. Pins

| Pin | Direction | Use |
|---|---|---|
| `uo_out[7:0]` | out | Always equal to `COINS`, one bit per LED. 5 coins = `00000101` |
| `ui_in[7:0]` | in | Not used |

## 3. Registers

| Offset | Name | R/W | Bits | Reset value | Meaning |
|---|---|---|---|---|---|
| 0x00 | COINS | R | 7:0 | 0 | The number of coins, 0–255. Writing does nothing |
| 0x04 | ADD | W | 7:0 | – | Writing *n* adds *n* coins to `COINS`. Reads as 0 |
| 0x08 | CLEAR | W | – | – | Writing any value sets `COINS` to 0. Reads as 0 |

Bits not listed read as 0. Offsets 0x0C–0x3C are unused: reading gives 0, writing does nothing.

## 4. Behaviour

- After reset, `COINS` = 0.
- Writing *n* to `ADD` makes `COINS` = `COINS` + *n* on the next clock tick. Only bits 7:0 of the written value are used.
- Past 255 the count **wraps round**, like a car's odometer: 250 + 10 = 4. There's no "full" flag.
- Writing anything to `CLEAR` makes `COINS` = 0 on the next clock tick.
- `uo_out` always shows `COINS`, with no delay.
- `user_interrupt` is not used (always 0). The game reads `COINS` whenever it wants.

## 5. Checks

- **T1:** after reset, `COINS` reads 0.
- **T2:** writing 5 to `ADD` makes `COINS` read 5. Writing 3 more makes it read 8.
- **T3:** after adding 42, writing to `CLEAR` makes `COINS` read 0.
- **T4:** after adding 0b10100101, `uo_out` shows 0b10100101.
- **T5:** adding 250 then 10 makes `COINS` read 4 (it wrapped past 255).

## 6. How the game uses it

```c
// New level: start with no coins.
BRISS_COINS->clear = 1;

while (1) {
    if (player_touching_coin()) {
        BRISS_COINS->add = 1;                     // picked up one coin
    }
    draw_number(BRISS_COINS->coins);              // show the total on screen
}
```

## 7. Versions

| Version | Done when | Target |
|---|---|---|
| v0.1 | `COINS` reads 0 and `uo_out` is wired up; T1 passes | (practice: step D) |
| v1.0 | Adding, clearing and wrapping work; T1–T5 pass | (practice: step F) |

## 8. Open questions

- Is 255 coins enough? A 16-bit count would reach 65,535 but costs 8 more flip-flops of chip area.
- Should the game get an interrupt every 100 coins (for an extra life), or just check `COINS` itself?

## How this spec came from the 8 questions

When you write your own spec ([Writing your spec](writing-your-spec.md)), you answer 8 questions. Here's how the coin counter's answers became the spec above:

| Question | Coin counter's answer | Became |
|---|---|---|
| 1. Tell | "Add this many coins", "clear them" | `ADD` (W), `CLEAR` (W) |
| 2. Ask | "How many coins are there?" | `COINS` (R) |
| 3. On its own | Nothing: it only changes when told | Behaviour section |
| 4. Events | None | No interrupt |
| 5. Reset | 0 coins | Reset value column |
| 6. Pins | Show the count on 8 LEDs | `uo_out` |
| 7. Smallest | `COINS` reads 0 and the LEDs are wired up | v0.1 |
| 8. Prove | 5 checks | T1–T5 |

Next: [build it](your-first-peripheral.md).
