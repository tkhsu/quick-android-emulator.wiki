We optimize the Android emulator with two kinds of optimizations.

(Please checkout the _quick-qemu_ branch)

We first enable control transfers to cross page boundaries. This allows us to apply popular dynamic binary optimizations, such as indirect branch target caching (IBTC), and cross-page block linking.

Second, we optimize memory virtualisation via optimizing the performance of SoftTLB. 

Our optimizations achieve an average speedup of 1.42X for the Android emulator running applications like Antutu, Vellamo, GeekBench, BrowserBench, etc..

Details of our approaches can be found in our technical report: [http://www.iis.sinica.edu.tw/page/library/TechReport/tr2015/tr15002.pdf]