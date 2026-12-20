# Mini Project · Do Credit Card Taxi Riders Tip More Than Cash Riders?**

**Question:** Do taxi riders who pay by credit card tip more, as a share of the fare, than riders who pay with cash?
**Data:** NYC Taxi Rides (`taxis`) — https://raw.githubusercontent.com/mwaskom/seaborn-data/master/taxis.csv (not uploaded) · 6,389 × 15 after cleaning (added `tip_pct`; dropped 44 rows with missing `payment`)
**Method:** five checks → cleaning (see the log in the notebook) → statistics → 3 charts → bootstrap interval

## Insights
1. Recorded tip percentages are substantially higher for credit card rides than for cash rides — across 4,577 credit card rides, the median tip is 25.5% (mean 23.78%, IQR shown in `fig2` boxplot), whereas all 1,812 cash rides record exactly 0.0% (`fig1` histogram and `fig2`) — this does not prove cash riders never tip; NYC taxi meters do not log cash tips electronically, so the gap reflects a data-recording limitation rather than true generosity.
2. For credit card payments, tip amounts scale upward proportionally with the fare — `fig3` scatter plot shows a clear upward linear trend for card rides while cash rides stay flat at $0 regardless of fare size — this correlation does not control for other trip factors (like distance, time of day, or borough) and includes a few high outliers up to 93.33%.
3. Tip percentages for credit card rides are widely spread and skewed, making the median a more reliable summary than the mean — credit card `tip_pct` has a std of 11.68% (ranging from 0.0% to 93.33%) with a median of 25.5% vs. a mean of 23.78% (`fig1` and `fig2`) — the dataset only covers March 2019 in NYC, so these patterns may not generalize to other periods or cities.

**Authors:** Mahmoud Hassan Elrebihey · GDG on Campus CIC Data Science track
