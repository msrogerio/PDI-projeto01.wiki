# Project 1 - PDI
(1) Implement functions (with parameters) <br>
Synthesize signals: sin(x); cos(x); sinc(x); heaviside, triangle, rectangle and exponential pulse.
Display such signals at 2000 points (x-axis where x will be time, centered at zero and normalized *)<br>
(2) Choose a signal synthesized above (1). Apply an Expansion and Displacement <br>
View the original signal, the dilated signal and the displaced signal. The three signs - original, dilated and displaced - in the same figure. <br>
(3) Choose a signal synthesized above (1). Process the synthesized signals and apply: Integral and Derivative. <br>
View in a figure the original sign, the derivative and the behavior of the integral *
integration can be from the starting point to a point t, view in t *

--

### Installation
OCTAVE installation followed the official documentation for the tool using the MacOs brew package manager (https://wiki.octave.org/Octave_for_macOS)
<br>
For this work it was necessary to install the following packages:
_“To install a package, use the pkg command from the Octave prompt by typing: `pkg install -forge package_name`, where package_name is the name of the package you want to install.”_ (https://octave.sourceforge.io/)
<br>
* Symbolic -> 
for using the **heaviside** function (Degrau Unitário).<br>
* Signal -> for the use of the **tripuls** (triangular pulse) and **rectpuls** (rectangular pulse) function.<br>
* As a requirement for installing the signal it was necessary to install the package **control**.<br>
After installation Octave requires loading the newly installed package. Run the `pkg load name_package` command *

--
<br>
### Functions used:
`close all`  - closes all figures whose handles are visible.<br>
`clear`  - removes all variables from the current workspace, releasing them from system memory.<br>
`clc` - Clear Command Window.<br>
`linspace()` - Generate linearly spaced vector.<br>
`sin()` - Sine of argument in radians.<br>
`cos()` - Cosine of argument in radians.<br>
`sinc()` - Sinc function.<br>
`heaviside()` - Heaviside step function. <br>
`tripuls()`  - Sampled aperiodic triangle. <br>
`rectpuls()`  - Sampled aperiodic rectangle. <br>
`diff`  - Differences and approximate derivatives. <br>
`grid on`   - displays the major grid lines for the current axes returned by the gca command.<br>
`length`  - Length of largest array dimension. <br>
`trapz`  - Trapezoidal numerical integration. <br>
`hold on`  - retains plots in the current axes so that new plots added to the axes do not delete existing plots. <br>
`hold off`  - sets the hold state to off so that new plots added to the axes clear existing plots and reset all axes properties.<br>
`plot()`  - 2-D line plot.<br>
`legend()` - Add legend to axes.<br>
`figure` - Create figure window.<br>

### Useful commands:
Launching Octave on the Mac termina <br>
`octave --gui` <br>
Generation of the html report: <br>
`publish(“name_project.m”)`<br>

--
<br> 
### References
GONZALEZ, R. C., WOODS, R. E. Processamento de Imagens Digitais. Editora Edgard Blucher, ISBN São Paulo, 2000. <br>
Support MathWorks, 2021. Disponível em: https://www.mathworks.com/help/. Acesso em: 10 de abr. de 2021. <br>
Installation Packages, 2021. Disponível em: https://octave.sourceforge.io/. Acesso em: 10 de abr. de 2021.
