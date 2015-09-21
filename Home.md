# plan
+    write own first qtopian (https://github.com/fs2013/reading/wiki/Home)
+    continue reading
+    time serieis classification/clustering (http://nbviewer.ipython.org/github/alexminnaar/time-series-classification-and-clustering/blob/master/Time%20Series%20Classification%20and%20Clustering.ipynb)
+    open ib/thinkorswim account?    

# fundamentals
+    r_portfolio = beta_portf * r_market  +   alfa_portf
+    standard deviation of the first part is called market risk [**market**]
+    standard deviation of the second term is called residual risk! [**skill**]
+    .
+    for portfolios:  h_i = %holdings in i
+    r_p = sum_i h_i r_i(t)
+    h1 = .25 h2 = .75,  beta1 = 3 beta2 = 1
+    rp = h1 (beta1 * rm + alfa1) + h2 (beta2 * rm + alfa2) = 1.5 rm + .25 alfa1 + .75 alfa2

+    .
+    Information Ratio  =  Mean(alfa_port) / StdDev(alfa_port)
+    Sharpe Ratio  =  Mean(return) / StdDev(return)
+    Information Coefficient (IC) is related to the skill of fund manager
+    Breadth (BR): number of opportunities to execute
+    .
+    .
+    Fundamental Law:  IR = IC sqrt(BR)
+    .
+    IR : performance
+    IC : skill
+    BR : opportunity
+    .
+    Warren Buffet's: 
     *    Rewards/Risk = 3.0
     *    IR = IC * SQRT(trades)
     *    3. = skill * SQRT(120)
     *    skill = 0.27
+    Jon Simon's RenTec: 
     *    Skill = 0.27 / 100 = 0.0027
     *    IR = 0.0027 * SQRT(trades)
     *    trades = 1,234,567
+    .


# current strategy summary - SPY & SH, minute data

+    2015-07-06handle_data:127INFOclosing Equity(38532 [SPXU])
+    2015-07-06handle_data:130INFOordering Equity(38533 [UPRO])
+    2015-07-06handle_data:127INFOclosing Equity(38532 [SPXU])
+    2015-07-06handle_data:130INFOordering Equity(38533 [UPRO])
+    2015-07-27handle_data:127INFOclosing Equity(38532 [SPXU])
+    2015-07-27handle_data:130INFOordering Equity(38533 [UPRO])
+    2015-07-27handle_data:127INFOclosing Equity(38532 [SPXU])
+    2015-07-27handle_data:130INFOordering Equity(38533 [UPRO])
+    2015-08-14summary:351INFOAlgo time is 13:31:00
+    2015-08-14summary:522INFO_
+        QPortfolio:   $35197                                                          `
+         Buy Count:     8148      (28 trades)                                         `
+        Sell Count:     8146      (28 trades)                                         `
+        Shares Now:        2                                                          `
+      Shares Value:      136                                                          `
+          Cash Now:    35060                                                          `
+       Cash Profit:    25060                                                          `
+       Commissions:       64                                                          `
+         Max Spent:     9785                                                          `
+      Initial Cash:    10000  (214 unused)                                            `
+         Portfolio:   $35197                                                          `
+            Return:    x2.597   Profit/Drawdown                                       `
+    2015-08-14summary:526INFO_      2500 average initial cash, 4 securities       `
+            Return   Buy|   By|Sl    By|Sl    Price    Draw    Cash    Shrs   Shrs    `
+     Symbol  Ratio   Hold   Count    Evnts   Strt|Now  Down     Now     Now   Value   `
+         SH       0  -0.5    0|0      0|0     43|21         0    2500       0       0 `
+       SPXU       0  -0.9    0|0      0|0     324|34        0    2500       0       0 `
+        SPY       0  0.7     0|0      0|0    119|209        0    2500       0       0 `
+       UPRO    11.6  4.3  8148|8146  28|28    13|68     -9803   31383       2     136 `


# reading

## some online sources:
http://elitetrader.com<br>
http://nuclearphynance.com<br>
http://Hightable.com<br>
http://Quora.com<br>
-- for historical split and dividend info http://earnings.com<br> 
-- for historical prices already adjusted by stock splits and dividends http://csidata.com<br> 

## author's blog: 
http://epchan.blogspot.com



Plan:

1. write the first own on quantopian for power cross-over method on dow30 stocks:

    + AAPL   Apple Inc.   115.96 Aug 14  Up 0.81 (0.70%)  42,929,516
    + AXP    American Express Company    80.91 Aug 14     Up 0.15 (0.19%)       5,387,093
    + BA     The Boeing Company          145.09 Aug 14    Up 0.28 (0.19%)       2,927,085
    + CAT            Caterpillar Inc.            78.49 Aug 14     Up 0.73 (0.94%)       3,811,537
    + CSCO           Cisco Systems, Inc.         29.03 Aug 14     Up 0.33 (1.15%)       24,890,756
    + CVX            Chevron Corporation         85.99 Aug 14     Up 0.14 (0.16%)       7,748,930
    + DD             E. I. du Pont de Nemours and Company  53.86 Aug 14   Up 0.83 (1.57%)       5,602,492
    + DIS            The Walt Disney Company  107.16 Aug 14      Down 0.36 (0.33%)              7,104,463
    + GE             General Electric Company 26.08 Aug 14       Up 0.29 (1.12%)                20,786,347
    + GS             The Goldman Sachs Group, Inc.  202.02 Aug 14   Up 1.28 (0.64%)             3,567,146
    + HD             The Home Depot, Inc.     119.75 Aug 14    Up 0.73 (0.61%)                  5,135,524
    + IBM            International Business Machines Corporation  155.75 Aug 14                 Up 0.68 (0.44%) 3,226,434
    + INTC           Intel Corporation      29.02 Aug 14          Up 0.15 (0.52%)               14,302,700
    + JNJ            Johnson & Johnson      98.81 Aug 14          Up 0.33 (0.34%)               5,177,310
    + JPM            JPMorgan Chase & Co.   67.89 Aug 14          Up 0.34 (0.50%)               11,248,813
    + KO             The Coca-Cola Company  41.25 Aug 14          Up 0.15 (0.36%)               9,905,619
    + MCD            McDonald's Corp.       99.27 Aug 14          Down 0.10 (0.10%)             3,185,582
    + MMM            3M Company 148.28 Aug 14     Up 0.88 (0.60%) 1,401,860
    + MRK            Merck & Co. Inc.  59.18 Aug 14  Up 0.20 (0.34%)    9,466,411
    + MSFT           Microsoft Corporation   47.00 Aug 14    Up 0.27 (0.58%)    21,473,402
    + NKE            NIKE, Inc.              114.36 Aug 14   Up 0.76 (0.67%)    2,343,067
    + PFE            Pfizer Inc.             35.32 Aug 14    Down 0.04 (0.11%)  18,067,339
    + PG             The Procter & Gamble Company  75.62 Aug 14   Down 0.16 (0.21%)     5,586,878
    + TRV            The Travelers Companies, Inc. 107.71 Aug 14  Up 0.76 (0.71%)       1,488,314
    + UNH            UnitedHealth Group Incorporated      121.02 Aug 14   Up 0.50 (0.41%)       2,040,515
    + UTX            United Technologies Corporation      98.70 Aug 14    Up 0.32 (0.33%)       4,413,308
    + V      Visa Inc.           74.22 Aug 14     Up 0.29 (0.39%) 3,861,503
    + VZ             Verizon Communications Inc.   47.49 Aug 14   Down 0.17 (0.36%)     8,769,469
    + WMT            Wal-Mart Stores Inc.   72.38 Aug 14 Up 0.27 (0.37%)    5,912,505
    + XOM            Exxon Mobil Corporation      78.36 Aug 14   Down 0.29 (0.37%)      9,129,284

2. read the q-a-trading book <https://github.com/fs2013/reading/wiki/ernie-chen-book>

3. read more blogs

4. open ib / thinkorswim account? 