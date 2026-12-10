# Truck BOM, MRP and Make-or-Buy

An Excel model for a toy-truck assembly: the bill of materials, an MRP purchase schedule for a 100-truck order, and a make-or-buy cost comparison for every part.

Built from my Supply Chain Engineering coursework (Northeastern IE 7200) and refined afterwards. Part of my supply chain portfolio.

## The question

To deliver 100 trucks on day 20, should we buy finished trucks or assemble them, which parts should we make ourselves, and when must each purchase order be released?

## Answer

| | Cost |
| --- | --- |
| Assemble 100 trucks from the cheapest source for each part | $29,100 ($291 per truck) |
| Buy 100 finished trucks | $30,000 ($300 per truck) |
| **Saving from assembling** | **$900 (3%)** |

Make-or-buy by part: buy A, B, AB, ABCD, E, F and G; make C and D (cheaper in-house by $0.45 and $2.48 per unit).

## Workbook

| Sheet | What it does |
| --- | --- |
| **BOM and Line** | Four-level bill of materials (Truck → ABCD, E, F, G → AB, C, D → A, B) and a three-station assembly sequence |
| **Make or Buy** | Direct make cost, buy price and rolled-up make cost per item. Each item takes the cheaper of making (including its cheapest children) or buying |
| **MRP** | Net requirements for the 100-truck order: gross need, usable supply, safety stock, supplier minimums and order multiples, lead-time offset to a release day |

### MRP result

| Component | Gross need | Net need | Planned order | Release day |
| --- | --- | --- | --- | --- |
| ABCD | 100 | 60 | 75 | 12 |
| E | 500 | 300 | 300 | 13 |
| F | 100 | 70 | 100 | 16 |
| G | 100 | 0 | none | |

Net need includes the safety-stock target. Shortages round up to the supplier minimum and order multiple, and release day = need day − supplier lead time − receiving days.

## Assumptions and limits

- Cost comparison assumes unlimited capacity, fixed unit prices and independent sourcing by item.
- Station cycle times and capacities were not available, so the line sequence shows dependencies only.
- Existing receipts for ABCD and E are assumed usable on day 20. Change those cells to test timing.

## Tools

Excel (formulas, lookup-driven MRP logic)
