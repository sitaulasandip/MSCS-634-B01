# Lab 6: Association Rule Mining (Apriori and FP-Growth)

In this lab I find items that are often bought together in the Online Retail dataset (UCI). I use Apriori and FP-Growth to find frequent itemsets, then make association rules and measure them with support, confidence and lift. I use Seaborn for the plots.


Results (min support 0.02, min confidence 0.5):
- Apriori: 492 itemsets, 100 rules, about 8 s
- FP-Growth: 492 itemsets, 100 rules, about 2 s

Key points:
- Both algorithms found exactly the same itemsets and rules. Only the speed is different.
- FP-Growth was about 4 to 9 times faster at support 0.02 and 0.015. At 0.05 they were equal. It is faster because it does not create candidate itemsets.
- All 100 rules have lift above 1 (4.9 to 25.2), so they are real links.
- The strongest rules link matching items from the same range, like the Regency teacup colours (highest confidence 0.90) and the Wooden Star/Heart Christmas decorations.
- Popular items like the Jumbo bags have lower lift (5 to 8).

Notes:
- I chose support 0.02 because lower values make Apriori very slow. A test at 0.01 ran for more than 8 minutes, so I removed it.
- Some cleaning steps removed 0 rows because the data was already cleaned. I kept them to show the process.
- Some wholesale customers buy whole ranges, so some rules may not reflect single-customer taste. I did not check this.

