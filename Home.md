We optimize the Android emulator with two kinds of optimizations.

We first enable control transfers to cross page boundaries. This allows us to apply popular dynamic binary optimizations, such as indirect branch target caching (IBTC), and cross-page block linking.

Second, we optimize memory virtualisation via optimizing the performance of SoftTLB. 
Detailed can be found in our technical report: [http://www.iis.sinica.edu.tw/page/library/TechReport/tr2015/tr15002.pdf]