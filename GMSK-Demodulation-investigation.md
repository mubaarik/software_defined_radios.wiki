## Investigated Modules 
- Block implementation of the GMSK Modulation and Demodulation in [GNU Radio Digital](https://github.com/gnuradio/gnuradio/blob/master/gr-digital/python/digital/gmsk.py)
- Investigating the implementation of the three blocks that make up the demodulation block of GMSK:
   - [ ] [quadrature_demod_cf](https://github.com/gnuradio/gnuradio/blob/master/gr-analog/lib/quadrature_demod_cf_impl.cc)
   - [ ] [clock_recovery_mm_ff](https://github.com/gnuradio/gnuradio/blob/master/gr-digital/lib/clock_recovery_mm_ff_impl.cc)
   - [ ] [binary_slicer_fb]()
### About the quadrature demodulation module

The quadrature_demod module in GNU radio implements simple quadrature demodulation using as explanation [here]()

### About the clock recovery module 

The clock recovery module implements the [Muller-Muller(MM) clock recovery algorithm]().

#### Questions to answer
- Need solid understanding of the final output this module is. There probably are GNU radio documentations to explain the OI of the module.
- Read more about Quadrature modulation with regard to Minimum Shift Keying.
#### Questions to answer
- How and why is the FIR filter used?
   - [FIR Filter](https://github.com/gnuradio/gnuradio/blob/master/gr-filter/lib/fir_filter.cc) 
- Need solid understanding of how this actually works. Definitely must understand Muller-Muller algorithm.
- Need solid understanding of the output of this module is.


### About the binary slicer

Yet to be investigated  

### General Questions to answer

1. Need solid understanding of the inputs and the output GMSK demodulation blocks

### references 
1. The [volk GNU radio sub-library]() used by the quadrature demodulation block for vector analysis.
2. [Q/I signals and the quadrature demodulation intuitive blog](https://www.allaboutcircuits.com/textbook/radio-frequency-analysis-design/radio-frequency-demodulation/understanding-i-q-signals-and-quadrature-modulation/). 
3. [High Speed Baud rate clock recovery](http://www.eecg.toronto.edu/~tcc/thesis-musa-final.pdf) article.
4. FIR filters 



