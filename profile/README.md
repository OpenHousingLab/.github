## What makes two homes comparable?

Open Housing Lab builds open-source tools for comparative market analysis (CMA), starting in Greater Boston. Both tools run offline and include fictional examples you can explore in English or Chinese.

### [Rental CMA](https://github.com/OpenHousingLab/rental-cma)

**How long can you wait for a higher rent before the extra income disappears?** Compare signed leases for the same move-in season with current asking rents. Try three rent levels and see how a later start changes total income.

In the sample, the higher rent earns **$32 more** if the wait is 14 days, but **$24 less** if it stretches to 15 days.

[Get Rental CMA v0.1.0](https://github.com/OpenHousingLab/rental-cma/releases/tag/v0.1.0) · [中文指南](https://github.com/OpenHousingLab/rental-cma/blob/main/README.zh-CN.md)

### [Homebuyer CMA](https://github.com/OpenHousingLab/homebuyer-cma)

**What do closed sales support, and how does an offer compare with your limit?** Review adjusted sale prices, see how much each sale influences the estimate, and check offers in a separate private report. Asking prices and relistings stay separate from the valuation.

In the sample, four sales have a weighted average of **$408,000**. Removing any one sale shifts that average by at most **$2,400**.

[Get Homebuyer CMA v0.1.0](https://github.com/OpenHousingLab/homebuyer-cma/releases/tag/v0.1.0) · [中文指南](https://github.com/OpenHousingLab/homebuyer-cma/blob/main/README.zh-CN.md)

### Try an example

Download the project's ZIP from its release page and extract it. Open `examples/report.html` for rentals or `examples/sales.html` for home purchases in a browser. You only need Python 3.11 or later if you want to run your own CSV or JSON data.

### Greater Boston guides

[Kelly Sells Boston](https://kellysellsboston.com/) · [Renting in Boston](https://kellysellsboston.com/en/rent/) · [Buying a home in Boston](https://kellysellsboston.com/en/buy/)
