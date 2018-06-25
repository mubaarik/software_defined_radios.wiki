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


This can be used to demod FM, FSK, GMSK, etc.  The input is complex
baseband, output is the signal frequency in relation to the sample rated, multiplied with the gain.



Mathematically, this block calculates the product of the one-sample
delayed input and the conjugate undelayed signal, and then calculates
the argument of the resulting complex number:




\f$y[n] = \mathrm{arg}\left(x[n] \, \bar x [n-1]\right)\f$.

 Let \f$x\f$ be a complex sinusoid with amplitude \f$A>0\f$, (absolute)
frequency \f$f\in\mathbb R\f$ and phase \f$\phi_0\in[0;2\pi]\f$ sampled at
\f$f_s>0\f$ so, without loss of generality,

\f$x[n]= A e^{j2\pi( \frac f{f_s} n + \phi_0)}\f$


then
     

\f{align*}{ y[n] &= \mathrm{arg}\left(A e^{j2\pi\left( \frac f{f_s} n + \phi_0\right)} \overline{A e^{j2\pi( \frac f{f_s} (n-1) + \phi_0)}}\right)\\

& = \mathrm{arg}\left(A^2 e^{j2\pi\left( \frac f{f_s} n + \phi_0\right)} e^{-j2\pi( \frac f{f_s} (n-1) + \phi_0)}\right)\\

& = \mathrm{arg}\left( A^2 e^{j2\pi\left( \frac f{f_s} n + \phi_0 - \frac f{f_s} (n-1) - \phi_0\right)}\right)\\

 & = \mathrm{arg}\left( A^2 e^{j2\pi\left( \frac f{f_s} n - \frac f{f_s} (n-1)\right)}\right)\\
 & = \mathrm{arg}\left( A^2 e^{j2\pi\left( \frac f{f_s} \left(n-(n-1)\right)\right)}\right)\\
 & = \mathrm{arg}\left( A^2 e^{j2\pi \frac f{f_s}}\right) \intertext{$A$ is real, so is $A^2$ and hence only \textit{scales}, therefore $\mathrm{arg}(\cdot)$ is invariant:} &= \mathrm{arg}\left(e^{j2\pi \frac f{f_s}}\right)\\
 &= \frac f{f_s}\\
 &&\blacksquare 
 \f}