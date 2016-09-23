Meeting with Michael, Ni, Felix, Anh, and Min

* [Slides](http://m.mr-pc.org/work/interspeech16bslides.pdf) about multichannel MESSL and MESSL Beamforming
* Main [MESSL repository](https://github.com/mim/messl)
* MESSL [JSALT 15 experiment repository](https://github.com/speechLabBcCuny/messlJsalt15) (this one)
* Code for running supervised MVDR beamforming is the last three steps of the [README](https://github.com/speechLabBcCuny/messlJsalt15/blob/master/README.md)
* Code for computing spectrograms for CHiME3 is in [enhance_wrapper.m](https://github.com/speechLabBcCuny/messlJsalt15/blob/master/enhance_wrapper.m)
* Wrapper for running multichannel MESSL for CHiME3 (with garbage source) is [stubI_messlMc.m](https://github.com/speechLabBcCuny/messlJsalt15/blob/master/stubI_messlMc.m)
* [Paper](http://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=7178061) about different kinds of ground truth masks: Erdogan, H., Hershey, J. R., Watanabe, S., & Le Roux, J. (2015). Phase-sensitive and recognition-boosted speech separation using deep recurrent neural networks. ICASSP, pp. 708-712.
* Objective measures for measuring separation performance: [STOI](http://www.ceestaal.nl/matlab-code/), [PEASS](http://bass-db.gforge.inria.fr/peass/), [BSS_EVAL ](http://bass-db.gforge.inria.fr/bss_eval/)

Tasks from Felix and Zhaoheng:
* Create ground truths masks for each mic/file
* Spectrogram from  ch0 compared to other 6
* Fix time delay
* Messjsalt15 does all this
* Run a tensor flow LSTM on that  

Viet Anh:
* Running supervised MVDR beamforming 