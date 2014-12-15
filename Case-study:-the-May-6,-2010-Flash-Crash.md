The May 6, 2010 Flash Crash also known as The Flash Crash was a US stock market crash in which the Dow Jones Industrial Average plunged about 1000 points.

## The Flash Crash: chronology of events

The following sequence of events is based on both the joint report of CFTC and SEC regarding the market events of May 6, 2010   [[Preliminary Findings Regarding the Market Events of May 6, 2010](http://www.sec.gov/sec-cftc-prelimreport.pdf), [Findings regarding the market events of May 6, 2010](http://www.sec.gov/news/studies/2010/marketevents-report.pdf), [Nanex](www.nanex.net/FlashCrashFinal/FlashCrashSummary.html)]:



* On May 6, U.S. stock markets opened and trended down for most of the day on worries about the European debt crisis (Greece).

* By 2:30 p.m., the selling pressure had pushed the DJIA down about 2.5 % of its value.

* At 2:32 p.m., a large fundamental trader initiated a sell program to sell a total of 75,000 E-Mini contracts (valued at approximately 4.1 billion).  The sell was initially absorbed by HFTs and fundamental buyers. Usually, such big sell order may take more than 5 hours to execute. However, on May 6, it was executed extremely fast in only 20 minutes. 

* Between 2:41 p.m. and 2:44 p.m., HFTs and other traders drove the price of the E-Mini down by more than 5 %.

* At 2:45:28 p.m., trading on the E-Mini was paused for five seconds when the Chicago Mercantile Exchange (CME), CME Circuit Breakers (CB) was triggered in order to prevent a cascade of further price declines, but NYSE did not trigger its CB, where (CB) is a technique  used by markets to halt or slow trading  in order to prevent potential market failure. 

* At 2:45:33 p.m., prices stabilized when trading resumed, and the E-Mini began to recover. 

In summary, between 2:40 p.m. and 3:00 p.m., approximately 2 billion shares were traded with a total volume exceeding $56 billion. Over 98 % of all shares were executed at prices within 10 % of their 2:40 p.m. value. 


## Main reasons of the Flash Crash

The Flash Crash has raised many questions concerning the efficiency of the information system supporting the stock market.  A deep analysis of the Flash Crash shows that many of the reasons that led to the failure can be avoided if the IQ requirements of the system were captured properly during the early phases of the system design.  

Several theories have been proposed to explain the Flash Crash, including: 

* Fat-finger trade that is a human error caused by pressing a wrong key when using a computer to input data. However, this theory was quickly disproved after it was determined that the E-mini S&P 500 contracts (the trade that was under suspicion of triggering the Flash Crash) was not a result of a fat-finger trade. 

* The behavior of High Frequency Traders (HFTs) that effects the market prices and contributed to the Flash Crash. 

* The highly fragmented nature of the finical market along with the inefficient coordination mechanisms among the CBs of the trading markets also played a role in the Flash Crash. More specifically, trading markets should coordinate their CBs. Otherwise, HFTs will simply search for a market other than the closed ones and continue trading. 


* Fraud information (intentionally falsified information) that have been used by some actors and compromised the overall system performance. For example, HFTs' flickering quotes (orders last very short time, which make them unavailable for most of traders) , and Market Makers' stub quotes (Orders with prices far away from the current market prices), such orders can also be considered as falsified information; since they are orders were not intended to be performed. 

* Finally, several researchers (e.g., [Sommerville et al.](http://arxiv.org/ftp/arxiv/papers/1109/1109.3444.pdf), [cliff](http://www.cs.bris.ac.uk/home/dc/cliff_wtf_transcript_final.pdf)) argue that the failure(s) , which led to the Flash Crash were not caused by a mere software (technical) failure(s), but it was due to undetected vulnerabilities that manifested themselves in the interactions of independently-managed software systems that led to a failure in the socio-technical systems in which the HFTs operate. In other words, the Flash Crash can be best understood as a failure in a large-scale complex socio-technical system.