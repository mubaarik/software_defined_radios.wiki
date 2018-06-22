## Investigated Modules 
- Block implementation of the GMSK Modulation and Demodulation in [GNU Radio Digital](https://github.com/gnuradio/gnuradio/blob/master/gr-digital/python/digital/gmsk.py)
- Investigating the implementation of the three blocks that make up the demodulation block of GMSK:
   - [ ] [quadrature_demod_cf]()
   - [ ] [clock_recovery_mm_ff]()
   - [ ] [binary_slicer_fb]()
### About the quadrature demodulation module

The quadrature_demod module in GNU radio implements simple quadrature demodulation using as explanation [here]()

### About the clock recovery module 

The clock recovery module implements the [Muller-Muller(MM) clock recovery algorithm]()

### About the binary slicer

Yet to be investigated  