# Your first peripheral: a coin counter

In about 2–3 hours (best done at a workshop, with someone to ask) you'll design a small piece of real chip hardware in Verilog, then prove it works with automated tests. It's the same loop every team uses for the real chip: **write the Verilog → `make` → PASS or FAIL → fix → repeat**.

No experience needed. If you've never written Verilog, that's fine; this page explains every line.

## What you're building

A coin counter for the game. Its full spec is [Peripheral spec: Coin counter](example-spec.md); read that first if you haven't (about 5 minutes). Here's the short version.

The CPU talks to it through three **registers**, each at its own **address**:

| Address | Name | The CPU… | What happens |
|---|---|---|---|
| 0x00 | COINS | **reads** it | gets back how many coins there are (0–255) |
| 0x04 | ADD | **writes** a number to it | that many coins are added |
| 0x08 | CLEAR | **writes** anything to it | coins go back to 0 |

Three more rules:
- After reset, coins = 0.
- The 8 output pins (`uo_out`) always show the count. With LEDs on them, 5 coins = `00000101`.
- Past 255 it wraps round, like a car's odometer: 250 + 10 = **4**.

Think of the peripheral as a box next to the CPU. The CPU can't see inside; it can only read and write those numbered slots.

## Step A: set up (5–10 minutes)

1. Go to [**bristol-silicon/first-peripheral**](https://github.com/bristol-silicon/first-peripheral) and click **Use this template → Create a new repository**. Put it under **your own account**. It's your copy, so you can't break anything.
2. In your new repo: **Code → Codespaces → Create codespace on main**. Pick the **4-core** machine if asked. The first start takes 5–10 minutes.
3. If VS Code asks to install recommended extensions, click **Install**.
4. In the terminal at the bottom, copy and paste this exact line, then press Enter:
   ```bash
   cd test && make
   ```

**What did that line do?** The terminal lets you control the computer by typing commands instead of clicking.

| Part | What it does |
|---|---|
| `cd test` | "Change directory": go into the folder called `test`, like double-clicking it |
| `&&` | "And if that worked, then do…" |
| `make` | Runs the steps listed in a file called `Makefile`. Ours builds your Verilog in a simulator, then runs the tests on it |

You'll see a table ending in **`TESTS=5 PASS=0 FAIL=5`**, plus some red errors mentioning `'z'`. **That's expected.** You haven't built anything yet, so the outputs aren't connected to anything (`z` means "a floating wire"). Your goal is to turn all 5 into PASS.

From now on, to re-run the tests just type `make` (you're already in the `test` folder). It prints a lot; **the table at the bottom is the part that matters**.

### See what you're aiming for

Before you write anything, open **`test/test.py`** and have a look. It's written in Python, and you don't need to understand every word. Each test pretends to be the CPU and checks one rule:

| Test | What it does | What it expects |
|---|---|---|
| t1 | Resets, then reads COINS | 0 |
| t2 | Adds 5, reads COINS, adds 3, reads it again | 5, then 8 |
| t3 | Adds 42, clears, reads COINS | 0 |
| t4 | Adds a number, looks at the LED pins | The same number |
| t5 | Adds 250, then 10 | 4 (it wrapped round) |

In the code, `write_byte_reg(ADD, 5)` means "the CPU writes 5 to ADD", and `assert … == 5` means "this must be 5, or the test fails".

## The file you'll edit

Open **`src/peripheral.v`**. The top part, from `module tqvp_example (` down to `);`, is **the plug**: the inputs and outputs every peripheral on our chip has, so the CPU can talk to it. **Don't change it.** You write your design in the gap between `);` and `endmodule`.

The signals you'll use:

| Signal | In or out | What it is |
|---|---|---|
| `clk` | in | The clock. Hardware updates on every tick |
| `rst_n` | in | Reset. **0** means "reset now" (the `_n` means active low) |
| `address` | in | Which register the CPU is talking to |
| `data_in` | in | The number the CPU is writing |
| `data_write_n` | in | `2'b11` = not writing; anything else = writing |
| `data_out` | out | The number the CPU reads back |
| `data_ready` | out | Set to 1: "your read is ready" |
| `uo_out` | out | The 8 output pins (LEDs) |

## If you've done some VHDL

Good news: you already know the hard ideas (signals, clocked processes, `if`/`elsif`). Verilog mostly just spells them differently. Keep this table open while you work.

| VHDL | Verilog (what you'll write here) |
|---|---|
| `signal coins : std_logic_vector(7 downto 0);` | `reg [7:0] coins;` |
| `if rising_edge(clk) then` | `always @(posedge clk) begin` |
| `if rst_n = '0' then` | `if (!rst_n) begin` |
| `elsif cond then` | `end else if (cond) begin` |
| `end if;` / `end process;` | `end` |
| `coins <= coins + unsigned(data_in(7 downto 0));` | `coins <= coins + data_in[7:0];` |
| `x <= a when sel = '1' else b;` | `assign x = sel ? a : b;` |
| `/=` (not equal) | `!=` |
| `x"04"` | `6'h4` (6 bits wide, hex 4) |
| `-- comment` | `// comment` |

Four things that catch VHDL people out:

- **`begin` … `end` replaces `then` … `end if;`.** Every `begin` needs its own `end`. A missing `end` is the most common error in this tutorial.
- **`reg` or `wire`?** VHDL just says `signal`. In Verilog, use `reg` for anything you set inside `always @(posedge clk)`, and `wire` for anything you set with `assign`.
- **Verilog doesn't complain about sizes.** VHDL refuses to add vectors of different widths. Verilog quietly chops or pads them, so check your `[7:0]`s yourself.
- **No `library`/`use` lines and no type conversions.** Adding numbers just works.

## Step B: somewhere to store the coins

> **Spaces don't matter in Verilog.** Code you paste may not line up with the lines around it. It still works: press Tab or Shift+Tab to tidy it up.

Hardware that **remembers** a value is a `reg` (a register: in silicon, a row of flip-flops).

In `src/peripheral.v`, scroll down past the `);` line and the comment block that lists the steps. Type this on the empty lines there, just **above** `endmodule`:

```verilog
reg [7:0] coins;
```

- `[7:0]` = 8 bits, numbered 7 down to 0, so it holds 0–255
- `coins` = the name you chose
- `;` ends the statement

## Step C: connect the outputs

Every output must be connected to something, or the chip has floating wires (the `z` you saw). Connect them now and the tests can start passing as you go.

These are plain wire connections, made with `assign`. They don't need the clock. Type everything in this step **below** your `reg` line.

**1. The answer to a read (we'll do this one together).** `data_out` should be the coins when the address is 0x00, and 0 for any other address. Type this:

```verilog
assign data_out = (address == 6'h0) ? {24'h0, coins} : 32'h0;
```

It's a one-line if/else. Piece by piece:

| Piece | What it means |
|---|---|
| `assign data_out =` | "Always keep `data_out` connected to…" |
| `(address == 6'h0)` | Is the address 0x00? `==` means "equals"; `6'h0` is a 6-bit number, in hex, equal to 0 |
| `?` … `:` … | If yes, use the first thing. If no, use the second |
| `{24'h0, coins}` | The coins with 24 zeros in front. `data_out` is **32 bits** and `coins` is only **8**, so we pad it. Curly brackets join bits together |
| `32'h0` | 32 bits of zero |

**2. Your turn: the other three outputs.** Write one `assign` for each. They're simpler than the first, with no if/else:

- `uo_out` (the LEDs) should always show `coins`.
- `data_ready` should always be 1, because our answer is always ready straight away. A single bit equal to 1 is written `1'b1`.
- `user_interrupt` should always be 0, because we don't use interrupts.

<details markdown="1">
<summary>Show the answer</summary>

```verilog
assign uo_out         = coins;
assign data_ready     = 1'b1;
assign user_interrupt = 1'b0;
```

</details>

**3. One line to copy.** This tells the tools we're leaving some inputs unused on purpose. You don't need to understand it:

```verilog
wire _unused = &{ui_in, data_read_n, data_in[31:8], 1'b0};
```

Run `make`. **Still 5 FAIL, and that's right.** But the red errors now say `'x'` instead of `'z'`. `z` meant "not connected". `x` means "connected, but nobody has said what the value is". That's the next step.

> **Why isn't `data_read_n` used?** Because reading our coins doesn't change anything. You'd only need it if reading *does* something, like a random-number peripheral that gives a new number every read.

## Step D: reset to zero

Hardware does things **on every clock tick**. In Verilog that's an `always` block, and nearly everything you design will have one, so it's worth writing this yourself.

In words, you want: **"every time the clock ticks: if reset is on, coins becomes 0."**

The building blocks:

- `always @(posedge clk)` = "every time the clock rises from 0 to 1"
- `if ( … )` = the same as in other languages
- `!rst_n` = "reset is on". `rst_n` is 0 during reset, and `!` means "not"
- `begin` … `end` group lines together, like `{ }` in other languages. **Every `begin` needs its own `end`.**
- `<=` = "takes this new value on the clock tick". Use it, not `=`, inside `always` blocks
- `8'd0` = an 8-bit number, in decimal, equal to 0

**Your turn:** type this under your `reg` line, above the `assign`s, and fill in the three gaps:

```verilog
always @(posedge ___) begin
    if ( ___ ) begin
        coins <= ___;
    end
end
```

<details markdown="1">
<summary>Show the answer</summary>

```verilog
always @(posedge clk) begin
    if (!rst_n) begin
        coins <= 8'd0;
    end
end
```

</details>

Run `make`: **2 PASS, 3 FAIL**. ✅ Your first passes! The coins start at 0 (t1). The clear test (t3) passes too, but only by luck: nothing can add coins yet, so the count is always 0.

## Step E: add coins (address 0x04)

Now the `always` block also needs to say: **"otherwise, if the CPU is writing to 0x04, add the number it sent."**

First, give "the CPU is writing" a name. Put this line **above** the `always` block:

```verilog
wire writing = (data_write_n != 2'b11);
```

A `wire` is a name for a signal that's worked out continuously, not stored.

**Your turn:** add an `else if` to the `always` block you already have (don't start a second one). The reset's `end` turns into `end else if`. You'll need:
- "and" is `&&`; "equals" is `==`
- address 0x04 is written `6'h4`
- the CPU's number is `data_in[7:0]` (just the bottom 8 bits)

```verilog
end else if ( ___ && ___ ) begin
    ___
end
```

<details markdown="1">
<summary>Show the answer</summary>

This is the whole `always` block. **Replace** yours with it, don't add it underneath.

```verilog
always @(posedge clk) begin
    if (!rst_n) begin
        coins <= 8'd0;
    end else if (writing && address == 6'h4) begin
        coins <= coins + data_in[7:0];
    end
end
```

</details>

Run `make`: **4 PASS, 1 FAIL**. Now t3 fails with `assert 42 == 0`: the test added 42 coins, cleared them, and they were still there. That's the last piece.

## Step F: clear (address 0x08)

**Your turn:** add one more `else if`: "if writing **and** the address is 0x08, coins becomes 0". It's the same shape as Step E.

Common mistakes:
- Using `6'h0` instead of `6'h8`. 0x00 is COINS, the one the CPU *reads*.
- A missing `end`. Count your `begin`s and `end`s; they must match.

<details markdown="1">
<summary>Show the answer</summary>

Again, this is the whole `always` block:

```verilog
always @(posedge clk) begin
    if (!rst_n) begin
        coins <= 8'd0;
    end else if (writing && address == 6'h4) begin
        coins <= coins + data_in[7:0];
    end else if (writing && address == 6'h8) begin
        coins <= 8'd0;
    end
end
```

</details>

Run `make`. You're aiming for:

```
** TESTS=5 PASS=5 FAIL=0 SKIP=0 **
```

🎉 **You've designed working chip hardware and proved it with tests.** Take a screenshot and send it to your team's chat.

<details markdown="1">
<summary>Show the complete answer</summary>

```verilog
reg [7:0] coins;
wire writing = (data_write_n != 2'b11);

always @(posedge clk) begin
    if (!rst_n) begin
        coins <= 8'd0;
    end else if (writing && address == 6'h4) begin
        coins <= coins + data_in[7:0];
    end else if (writing && address == 6'h8) begin
        coins <= 8'd0;
    end
end

assign data_out       = (address == 6'h0) ? {24'h0, coins} : 32'h0;
assign uo_out         = coins;
assign data_ready     = 1'b1;
assign user_interrupt = 1'b0;

wire _unused = &{ui_in, data_read_n, data_in[31:8], 1'b0};
```

</details>

## Save your work and stop

Do this when you finish, **or whenever you take a break**. You can carry on another day.

1. In the terminal, copy and paste:
   ```bash
   git commit -am "Coin counter" && git push
   ```
   - `git commit` saves a snapshot of your files, with a message saying what you did. At this point it's only on the Codespace.
   - `git push` uploads your snapshots to your repo on GitHub, so they're safe even if the Codespace is deleted.

   You'll use both every week. [Git in 10 minutes](git-guide.md) explains the rest. If some tests still fail, GitHub shows a red ✗ and may email you. That's fine.
2. Stop the Codespace so it doesn't use up your free hours: click **Codespaces** in the bottom-left corner → **Stop Current Codespace**.
3. To carry on later: your repo → **Code → Codespaces** → click the one you already have. Don't create a new one. If `make` says `No rule to make target`, type `cd test` first.

## Bonus: break it on purpose

Change `coins + data_in[7:0]` to `coins - data_in[7:0]` and run `make`. Three tests fail: t2, t4 and t5. Look at t2: `assert 251 == 5` means your design gave 251 when the test expected 5. (0 − 5 wraps round backwards to 251.) That's how you'll debug for real. Change it back afterwards.

Then look at `test/test.py` again. It should make a lot more sense now. Writing tests like these is half of every team's job.

## Challenge: no answer given (optional)

The game team has changed its mind. When a player has 255 coins and picks up another, going back to 0 feels unfair. **The count should stop at 255 instead of wrapping round.**

Save your work first (above), so you can always get back to a working version. Then:

1. **Change the test first.** Edit t5 in `test/test.py` so it checks the new rule: 250 + 10 should give 255. Run `make` and check that t5 **fails**. If it passes before you've built anything, the test isn't checking what you think.
2. **Change your design** until all 5 pass.
3. **Add a test of your own**, t6: exactly 250 + 5 should give 255, and clearing after that should still give 0. Copy the shape of the other tests.

Hint: how can you tell that the total *would* go past 255, before you store it?

There's more than one right way to do it. Post yours in your team's chat and compare, or bring it to the next session.

## If something goes wrong

**Only look at the first error.** One missing `end` or `;` can set off 20 more errors, often in `tt_wrapper.v`, a file you've never touched. Don't open it. Scroll up to the first line that mentions `peripheral.v`, fix that, and run `make` again.

The number after the file name is the line: `peripheral.v:67: syntax error` means line 67. The mistake is often on the line **before** it.

| What you see | What it means |
|---|---|
| `syntax error` with a line number | A typo near that line: often a missing `;`, `end` or bracket |
| Lots of errors in `tt_wrapper.v` | Almost always a missing `end` in **your** file, `peripheral.v` |
| `Malformed conditional expression` | You've used `=` where you need `==` |
| `Unknown module type` or `Unable to bind wire` | A name is spelt differently in two places |
| `Unresolvable bit … 'z'` | An output isn't connected yet (Step C) |
| `Unresolvable bit … 'x'` | A register has never been given a value (Step D, reset) |
| t3 fails but everything looks right | Check you have only **one** `always` block, and that clear uses `6'h8` |
| A test **FAIL** with `assert X == Y` | Your design gave **X**, the test expected **Y**. Find which rule that test checks |

## What's next

- [Example peripheral: line by line](example-walkthrough.md): a bigger peripheral that reads input pins and fires an interrupt
- [Writing your spec](writing-your-spec.md): your team's first real task
- [The Timer example spec](example-spec-timer.md): a bigger spec, with counting on its own, a status flag and edge cases
