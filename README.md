# Trader Performance vs Market Sentiment
### Primetrade.ai — Data Science Intern Assignment

---

## What this project is about

The goal was simple — figure out whether the mood of the market 
(Fear or Greed) actually affects how traders behave and whether 
they make money. To answer this I worked with two datasets: daily 
Bitcoin sentiment scores and 200k+ real trades from Hyperliquid, 
a crypto derivatives platform.


## Files in this repo

 `trade.ipynb` — the main notebook with all analysis and charts
 `fear_greed_index.csv` — daily sentiment data
 `historical_data.csv` — raw trade history from Hyperliquid
 ## Note on Data
The historical trade data (`historical_data.csv`) exceeds GitHub's 
25MB file limit and is not included in this repo. You can download 
it directly from the original source:(https://drive.google.com/file/d/1IAfLZwu6rJzyWKgBToqwSmmVYU6VbjVs/view)
 `README.md` — you are reading it


## How to run it

First install the dependencies:

pip install pandas numpy matplotlib seaborn scikit-learn


Then just open `trade.ipynb` in Jupyter or VS Code and run all 
cells from top to bottom. Both CSV files need to be in the same 
folder as the notebook.

---

## How I approached it

I started by auditing both datasets — checking for nulls, 
duplicates and understanding the columns. Both datasets were 
surprisingly clean with zero missing values across 211,224 trade 
rows and 2,644 sentiment records.

The trickier part was the timestamp column in the trader data 
which had a mixed date format. Once that was resolved I extracted 
a clean date column and joined both datasets on date. Less than 
0.01% of rows had no matching sentiment data so the merge was 
essentially lossless.

From there I built out the key metrics — daily PnL per trader, 
win rate, trade frequency, position sizes and long/short ratios. 
I also segmented traders into three groups based on leverage, 
trading frequency and win consistency to see if different trader 
types behaved differently under different market conditions.

---

## What I found

The most interesting finding was that Extreme Greed days were 
actually the best days to trade — highest average PnL, highest 
win rate and the lowest loss rate of any sentiment category. But 
what made this more interesting is that experienced traders were 
not chasing the rally. They were going Short with smaller positions, 
essentially fading the market at its most euphoric point.

Fear days told a different story. Traders were most active during 
Fear — highest trade count and biggest average position sizes. 
The risk appetite was surprisingly high when the market was 
fearful, and it paid off with the second highest average PnL 
across all sentiment categories.

Extreme Fear was clearly the danger zone. Loss rates spiked to 
12%, trade counts dropped to their lowest and average PnL fell 
to the bottom. The market became too erratic for most strategies 
to work consistently.

On the trader segmentation side, only 1 out of 32 traders had a 
win rate above 60% — consistent profitability is genuinely rare. 
High leverage traders earned nearly 2x more than low leverage 
traders but with significantly more volatility. And when I dug 
into the mean vs median PnL, it turned out one outlier trader 
making $2.1M was inflating the averages — the median told a much 
more honest story.

---

## Strategy recommendations

The first rule I would suggest is to size your positions based on 
sentiment. During regular Fear days the data supports taking 
slightly larger positions — the risk/reward is better and the 
market tends to reward contrarian thinking. During Extreme Greed 
do the opposite — shrink your size, consider going Short and do 
not chase the momentum.

The second rule is about when to trade at all. Frequent traders 
genuinely do better than infrequent ones but only in the right 
conditions. Fear days are good — stay active, look for setups. 
Extreme Fear days are not — step back, reduce frequency and wait 
for things to stabilize before going back in with full size.

---

## Submitted by
- Saurav Topwal
- Sauravshtopwal@gmail.com