Meeting with Michael, Ni, Felix, Anh, and Min

* [Slides](http://m.mr-pc.org/work/interspeech16bslides.pdf) about multichannel MESSL and MESSL Beamforming
* Main [MESSL repository](https://github.com/mim/messl)
* MESSL [JSALT 15 experiment repository](https://github.com/speechLabBcCuny/messlJsalt15) (this one)
* Code for running supervised MVDR beamforming is the last three steps of the [README](https://github.com/speechLabBcCuny/messlJsalt15/blob/master/README.md)
* Code for computing spectrograms for CHiME3 is in [enhance_wrapper.m](https://github.com/speechLabBcCuny/messlJsalt15/blob/master/enhance_wrapper.m)
* Wrapper for running multichannel MESSL for CHiME3 (with garbage source) is [stubI_messlMc.m](https://github.com/speechLabBcCuny/messlJsalt15/blob/master/stubI_messlMc.m)
* [Paper](http://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=7178061) about different kinds of ground truth masks: Erdogan, H., Hershey, J. R., Watanabe, S., & Le Roux, J. (2015). Phase-sensitive and recognition-boosted speech separation using deep recurrent neural networks. ICASSP, pp. 708-712.
* Objective measures for measuring separation performance: [STOI](http://www.ceestaal.nl/matlab-code/), [PEASS](http://bass-db.gforge.inria.fr/peass/), [BSS_EVAL ](http://bass-db.gforge.inria.fr/bss_eval/)


Tasks and workflow (Now converted to github issues in this repo)
* Viet Anh
 * Create the _beamformed.wav cleaned audio  
script input: all 6 channels, the mouth mic ch0. output: single cleaned .wav file (don't forget to account for time delay between ch0 and ch1-6)  

Step 1:  
enhance_wrapper(@stubI_justXcorr, '/Users/VietAnh/Documents/Project/chime4/', ...
  '/Users/VietAnh/Documents/Project/chime4/output/', [1 1], 0, 0, 2,'.CH1.wav');  
Step 2:    
correctCh0Delay(fullfile('/Users/VietAnh/Documents/Project/chime4/'), ...
    fullfile('/Users/VietAnh/Documents/Project/chime4/output/data/'));       
Step 3:     
enhance_wrapper(@(X, fail, fs, file) stubI_supervisedMvdr(X, fail, fs, file, 0.75, 0.85, 15), ...
  '/Users/VietAnh/Documents/Project/chime4/', ...     
  '/Users/VietAnh/Documents/Project/chime4/output/', [1 1], 1, 0, 2, '.CH1.wav$');    

* Zhaoheng 
 * Implement 3 different scripts for ground truth masks  
this requires computing spectrograms for _beamformed.wav and ch[1..6].wav .  
then create ideal_amplitude, phase_sensitive, and ideal_complex scripts that output ground_truth.mask.
Pushed the script for generating three different masks. Try to replace the stubFun inside enhance_wrapper with stub_Masks.
* Felix 
 * create a TensorFlow LSTM framework that takes the ch1-6 spectrogram (frame by frame) as input, and learns a model that outputs the ground_truth.mask computed above.