## Nicholas Maloba <img align="right" src="./assets/nm.png" width="52" height="52" alt="NM">

**Software Engineer & Algorithmic Trader**

I trade FX and write the Python software behind my strategies, from the first backtest to the risk checks before an order goes out.

My favourite part of a trading rule is **“except when…”** 👀

Say EUR/USD breaks above the Asian session high at the London open, then falls back into range. Would I still go short on a US payrolls day? I test those exceptions out of sample, with spreads, commissions and slippage included.

### MetaTrader 5 → cTrader

I built a Python adapter that lets my MetaTrader 5 strategies use the cTrader Open API without changing the trading rules. It handles differences in broker clocks, currency conversion and overnight fees.

I ran four historical replays with and without the adapter. For **all 984 simulated trades**, both versions took the same side and entered and exited on the same bars.

<details>
<summary><strong>Why I don’t retry orders blindly</strong></summary>

A timeout tells me I didn’t get a reply. The broker may have filled the order, and sending it again could double my position.

In one of the adapter’s 126 offline tests, I make the simulated broker go silent. The test checks that the adapter reports a timeout and sends exactly one order request.

</details>

`Python` · `pandas` · `NumPy` · `SQL` · `Linux` · `Docker`

### Let’s talk 🤝

I’m open to engineering roles with trading firms and fintech teams. If you’re an independent trader, tell me which part of your strategy you still run by hand.

📩&nbsp;[nicholasmaloba07@gmail.com](mailto:nicholasmaloba07@gmail.com) &nbsp; 𝕏&nbsp;[@NickyM29559](https://x.com/NickyM29559)
