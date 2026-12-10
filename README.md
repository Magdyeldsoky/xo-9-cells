# XO 9 Cells

A nine-cell Tic-Tac-Toe (XO) board built as digital logic instead of software: nine pushbuttons, nine cell indicators, and a control circuit made from 74HC74 D flip-flops, 74HC08 AND gates and diodes.

Designed and simulated in **Tinkercad Circuits**. No microcontroller, no firmware, no code.

![Circuit overview](images/01-circuit-overview.jpg)

## What it does

- The board has nine cells. Each cell has its own pushbutton and an indicator that shows whether the cell is empty, X, or O.
- Pressing an **empty** cell records a mark for the player whose turn it is. The turn then passes to the other player.
- Pressing a cell that is **already taken** does nothing at all: the circuit blocks the press before it can change anything.

## How it works

**One 74HC74 per cell.** A 74HC74 package holds two D flip-flops, and a cell uses both halves:

- the first half is the *occupied* latch (Occ). Once the cell is played, it stays set, and the cell stops accepting presses;
- the second half stores *which mark* is in the cell (X or O), so the cell keeps its value with no refresh and no scanning.

**A 74HC08 AND gate per cell** decides whether a press counts. The gate combines the cell's button with the cell's occupied state, so the clock that writes the cell is only released while the cell is still empty. A press on an occupied cell never reaches the flip-flop.

**One shared turn bit.** The whole board has a single turn flip-flop that toggles on every accepted move. It decides which mark gets written into the cell that was just played, which is what makes the players alternate X, O, X, O. Because the turn bit only flips when a press is accepted, pressing an occupied cell leaves the turn where it was.

**Diodes join the cells onto shared lines.** The cell outputs are combined through diodes onto the common X and O indicator lines, so one cell driving a line cannot feed back into the other cells.

## Images

The first image is the circuit in Tinkercad. The rest are the seven schematic sheets of the same design.

| | |
|---|---|
| [![Sheet 1](images/02-schematic-sheet-1.jpg)](images/02-schematic-sheet-1.jpg) | [![Sheet 2](images/03-schematic-sheet-2.jpg)](images/03-schematic-sheet-2.jpg) |
| Sheet 1 | Sheet 2 |
| [![Sheet 3](images/04-schematic-sheet-3.jpg)](images/04-schematic-sheet-3.jpg) | [![Sheet 4](images/05-schematic-sheet-4.jpg)](images/05-schematic-sheet-4.jpg) |
| Sheet 3 | Sheet 4 |
| [![Sheet 5](images/06-schematic-sheet-5.jpg)](images/06-schematic-sheet-5.jpg) | [![Sheet 6](images/07-schematic-sheet-6.jpg)](images/07-schematic-sheet-6.jpg) |
| Sheet 5 | Sheet 6 |
| [![Sheet 7](images/08-schematic-sheet-7.jpg)](images/08-schematic-sheet-7.jpg) | |
| Sheet 7 | |

## Parts

- 74HC74 dual D flip-flops (cell state and the shared turn bit)
- 74HC08 AND gates (press gating)
- small-signal diodes (combining cell outputs onto the shared lines)
- resistors, LEDs, pushbuttons
- 9 V battery supply

## What this is not

- **No win detection and no draw detection.** The circuit stores moves and alternates turns; spotting three in a row is not part of the logic.
- **Simulation only.** This is a Tinkercad Circuits simulation that was tested by pressing cells in the simulator. No physical board, no PCB and no soldering were made from it.
- Not a finished product: it is a digital-logic exercise, built from the one-cell XO exercise in my digital logic course and expanded to all nine cells.

## بالعربي

لعبة XO بتسع خلايا، مبنية بدوائر رقمية مش بكود: ٩ أزرار، و٩ مؤشرات للخلايا، ودائرة تحكم من 74HC74 (فليب فلوب) و74HC08 (بوابات AND) ودايودات.

- كل خلية ليها 74HC74: نصف بيسجل إن الخلية اتلعب فيها، والنصف التاني بيحفظ العلامة (X أو O).
- بوابة AND لكل خلية بتخلي الضغط على خلية مشغولة ما يعملش أي حاجة.
- فيه بت واحد مشترك للدور بيتقلب مع كل نقلة مقبولة، فالأدوار بتتبادل X و O.
- التصميم اتعمل واتجرب على محاكاة Tinkercad بس، مفيش بورد حقيقي، ومفيش كشف فوز أو تعادل.
