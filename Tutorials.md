# Tutorials Page

## Contents
1. [Continuous Stirred Tank with Heating](#Continuous-Stirred-Tank-with-Heating)
2. [Continuous Stirred Tank Reactor with Van de Vusse Kinetic](#anchors-in-markdown)

## Case Studies

### 1. Continuous Stirred Tank with Heating
In this example, a stirred tank is used to heat a fluid stream that is continuously fed into the tank. A coil, through which steam flows, provides heat to the tank. In this way, a PID controller is used to control the temperature of the tank. 
The tank, containing volume <img src="https://latex.codecogs.com/gif.latex?V" title="V" /> of liquid, is fed with volumetric flow stream <img src="https://latex.codecogs.com/gif.latex?f(t)" title="f(t)" /> with inlet temperature <img src="https://latex.codecogs.com/gif.latex?T_{i}" title="T_{i}" />. The system is heated by a steam stream with mass flow rate of <img src="https://latex.codecogs.com/gif.latex?w(t)" title="w(t)"/> , with output temperature <img src="https://latex.codecogs.com/gif.latex?T_{s}" title="T_{s}" />. The product stream leaves the tank with volumetric flow rate <img src="https://latex.codecogs.com/gif.latex?f_{s}" title="f_{s}" /> and temperature <img src="https://latex.codecogs.com/gif.latex?T" title="T" />.

The next Figure illustrates the Tank. 

![f](https://github.com/NEOEQ/Xcos/blob/master/examples/Continuous%20Stirred%20Tank%20with%20Heating/figure_1.tif)