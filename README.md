# MATLAB-Based Simulation and Analysis of Industrial Atmospheric Plume Dispersion Under Different Atmospheric Stability Conditions

![MATLAB](https://img.shields.io/badge/MATLAB-Simulation-orange)
![Project](https://img.shields.io/badge/Project-Atmospheric%20Dispersion-blue)
![Domain](https://img.shields.io/badge/Domain-Air%20Pollution-green)

## 1. Project Overview

Industrial activities release pollutants into the atmosphere through chimneys and exhaust stacks. After emission, pollutants are transported by wind and dispersed through atmospheric turbulence.

The behaviour of an emitted plume depends on environmental conditions such as atmospheric temperature, wind speed, vertical temperature distribution, and atmospheric stability.

This project presents a MATLAB-based simulation and analysis of six major industrial atmospheric plume dispersion patterns under different atmospheric stability conditions.

The six plume patterns investigated are:

1. Looping Plume
2. Coning Plume
3. Fanning Plume
4. Lofting Plume
5. Fumigation Plume
6. Trapping Plume

The simulation generates graphical outputs to understand the relationship between atmospheric conditions and pollutant dispersion.

## 2. Abstract

Atmospheric emissions from industrial sources can affect air quality. The dispersion of pollutants depends on environmental parameters such as atmospheric temperature, wind speed, and atmospheric stability.

This project develops a MATLAB-based simulation to visualize and analyse six major atmospheric plume dispersion patterns: looping, coning, fanning, lofting, fumigation, and trapping.

Five graphical outputs are analysed for each plume type. These include atmospheric temperature profiles, wind-speed profiles, industrial plume dispersion contours, ground-level pollutant concentration graphs, and potential-temperature profiles.

Atmospheric temperature values are varied while industrial stack parameters and atmospheric wind-speed profiles are maintained as fixed inputs.

The generated graphs provide a visual comparison of different plume behaviours and their relationship with atmospheric stability.

## 3. Objectives

The main objectives of this project are:

- To simulate six major atmospheric plume dispersion patterns using MATLAB.
- To study atmospheric temperature variation with height.
- To analyse wind-speed variation at different atmospheric heights.
- To visualize pollutant dispersion using MATLAB.
- To examine ground-level pollutant concentration with downwind distance.
- To investigate atmospheric stability using potential-temperature profiles.
- To compare the dispersion characteristics of different plume types.

## 4. Technologies Used

| Technology | Application |
|---|---|
| MATLAB | Simulation and mathematical modelling |
| MATLAB Plotting | Graph generation and visualization |
| Mathematical Modelling | Atmospheric plume representation |
| Data Analysis | Comparison of dispersion behaviour |

## 5. Simulation Methodology

The simulation is developed using MATLAB.

Atmospheric temperature values are varied to investigate different atmospheric profiles. Industrial stack parameters and the wind-speed profile are maintained as fixed inputs throughout the simulation.

The simulation follows these steps:

1. Define industrial stack parameters.
2. Define atmospheric height levels.
3. Set corresponding wind-speed values.
4. Vary atmospheric temperature values.
5. Calculate potential temperature.
6. Simulate six atmospheric plume dispersion patterns.
7. Generate graphical outputs for each plume type.
8. Compare the dispersion characteristics of different plume patterns.

### 5.1 Industrial Stack Parameters

The following industrial stack parameters are used:

| Parameter | Value | Unit |
|---|---:|---|
| Stack Height | 50 | m |
| Stack Diameter | 2.5 | m |
| Exit Velocity | 15 | m/s |
| Gas Temperature | 500 | K |
| Ambient Temperature | 303 | K |
| Emission Rate | 10 | g/s |
| Ground Pressure | 1013 | hPa |

### 5.2 Atmospheric Parameters

Atmospheric height levels considered:

`0, 20, 40, 60, 80, 100, 120 m`

Corresponding wind-speed values:

`1.5, 2.0, 2.8, 3.5, 4.2, 5.0, 5.8 m/s`

Atmospheric temperature values are varied to investigate different atmospheric profiles.

### 5.3 Potential Temperature Calculation

Potential temperature is used to examine atmospheric stability.

It represents the temperature that an air parcel would attain if brought adiabatically to a reference pressure.

The potential-temperature equation is:

\[
\theta=T\left(\frac{P_0}{P}\right)^{0.286}
\]

Where:

- θ = Potential temperature
- T = Atmospheric temperature
- P₀ = Reference pressure
- P = Atmospheric pressure

The variation of potential temperature with height provides information about atmospheric stability.

## 6. Atmospheric Plume Types

### 6.1 Looping Plume

**Atmospheric Condition: Highly Unstable**

Looping plume behaviour occurs under highly unstable atmospheric conditions.

Strong vertical turbulence causes pollutants to move up and down in a wavy pattern.

Characteristics:

- Strong vertical mixing.
- Wavy plume movement.
- High atmospheric turbulence.
- Repeated ground-level concentration peaks.

### 6.2 Coning Plume

**Atmospheric Condition: Neutral or Near-Neutral**

Coning plume behaviour generally occurs under neutral or near-neutral atmospheric conditions.

Vertical and horizontal dispersion occur at comparable rates, producing a cone-shaped plume.

Characteristics:

- Cone-shaped pollutant dispersion.
- Balanced vertical and horizontal spreading.
- Moderate atmospheric mixing.
- Gradual downwind pollutant distribution.

### 6.3 Fanning Plume

**Atmospheric Condition: Stable**

Fanning plume behaviour occurs under stable atmospheric conditions where vertical movement of air is suppressed.

Pollutants spread mainly in the horizontal direction.

Characteristics:

- Restricted vertical dispersion.
- Horizontal pollutant spreading.
- Relatively narrow vertical plume region.
- Limited atmospheric mixing.

### 6.4 Lofting Plume

**Atmospheric Condition: Stable Below and Neutral or Unstable Above**

Lofting occurs when the lower atmospheric layer is stable and the upper atmospheric layer is neutral or unstable.

The stable lower layer suppresses downward pollutant movement, while the upper layer allows upward dispersion.

Characteristics:

- Upward pollutant dispersion.
- Suppressed downward movement.
- Stable lower atmospheric layer.
- Generally reduced ground-level concentration.

### 6.5 Fumigation Plume

**Atmospheric Condition: Unstable Below and Stable Above**

Fumigation occurs when the atmosphere below the plume is unstable and the atmosphere above it is stable.

The unstable lower layer promotes vertical mixing, while the stable upper layer restricts upward dispersion.

Characteristics:

- Downward pollutant mixing.
- Strong vertical mixing in the lower layer.
- Restricted upward dispersion.
- Potentially increased ground-level concentration.

### 6.6 Trapping Plume

**Atmospheric Condition: Stable Layers Above and Below**

Trapping occurs when stable atmospheric layers exist both above and below the plume.

These layers prevent vertical dispersion and confine pollutants within a relatively small atmospheric region.

Characteristics:

- Restricted vertical movement.
- Pollutants confined within a limited atmospheric layer.
- Horizontal pollutant spreading.
- Suppressed vertical dispersion.

## 7. Simulation Results and Graphical Analysis

The MATLAB simulation generates five graphical outputs for each plume type.

These outputs are:

1. Atmospheric Temperature Profile
2. Wind-Speed Profile
3. Industrial Plume Dispersion Contour
4. Ground-Level Pollutant Concentration
5. Potential-Temperature Profile

### 7.1 Looping Plume Results

Looping plume dispersion is associated with highly unstable atmospheric conditions. Strong vertical turbulence produces a wavy pollutant movement pattern.

**Atmospheric Temperature Profile**

![Looping Temperature](atmosphere%20temp_loop.png)

**Wind-Speed Profile**

![Looping Wind](wind_loop.png)

**Industrial Plume Dispersion**

![Looping Dispersion](loop.png)

**Ground-Level Concentration**

![Looping Ground Concentration](ground_lop.png)

**Potential-Temperature Profile**

![Looping Stability](atmosphere%20stability_loop.png)

### 7.2 Coning Plume Results

Coning plume dispersion occurs under neutral or near-neutral atmospheric conditions. Pollutants spread both vertically and horizontally.

**Atmospheric Temperature Profile**

![Coning Temperature](atmosphere%20temp_coning.png)

**Wind-Speed Profile**

![Coning Wind](wind_coning.png)

**Industrial Plume Dispersion**

![Coning Dispersion](coning.png)

**Ground-Level Concentration**

![Coning Ground Concentration](ground_coning.png)

**Potential-Temperature Profile**

![Coning Stability](atmosphere%20stability_coning.png)

### 7.3 Fanning Plume Results

Fanning plume dispersion occurs under stable atmospheric conditions. Vertical movement is suppressed, and pollutants spread mainly horizontally.

**Atmospheric Temperature Profile**

![Fanning Temperature](atmosphere%20temp_faning.png)

**Wind-Speed Profile**

![Fanning Wind](wind_faning.png)

**Industrial Plume Dispersion**

![Fanning Dispersion](fanning.png)

**Ground-Level Concentration**

![Fanning Ground Concentration](ground_faning.png)

**Potential-Temperature Profile**

![Fanning Stability](atmosphere%20stability_fanning.png)

### 7.4 Lofting Plume Results

Lofting favours upward pollutant dispersion because the lower atmospheric layer is stable and restricts downward movement.

**Atmospheric Temperature Profile**

![Lofting Temperature](atmosphere%20temp_loft.png)

**Wind-Speed Profile**

![Lofting Wind](wind_loft.png)

**Industrial Plume Dispersion**

![Lofting Dispersion](loft.png)

**Ground-Level Concentration**

![Lofting Ground Concentration](ground_loft.png)

**Potential-Temperature Profile**

![Lofting Stability](atmosphere%20stability_loft.png)

### 7.5 Fumigation Plume Results

Fumigation promotes downward pollutant mixing due to unstable atmospheric conditions below the plume and stable conditions above it.

**Atmospheric Temperature Profile**

![Fumigation Temperature](atmosphere%20temp_fumigation.png)

**Wind-Speed Profile**

![Fumigation Wind](wind_fumigation.png)

**Ground-Level Concentration**

![Fumigation Ground Concentration](ground_fumigation.png)

**Potential-Temperature Profile**

![Fumigation Stability](atmosphere%20stability_fumigation.png)

*Add the fumigation dispersion contour when its image is uploaded.*

### 7.6 Trapping Plume Results

Trapping occurs when stable atmospheric layers above and below the plume restrict vertical movement.

*Add the five trapping plume simulation graphs when they are uploaded.*

## 8. Comparative Analysis

The six atmospheric plume types have different dispersion characteristics depending on atmospheric stability.

| No. | Plume Type | Atmospheric Condition | Dispersion Behaviour |
|---:|---|---|---|
| 1 | Looping | Highly unstable | Strong vertical mixing |
| 2 | Coning | Neutral or near-neutral | Vertical and horizontal spreading |
| 3 | Fanning | Stable | Restricted vertical mixing |
| 4 | Lofting | Stable below, neutral/unstable above | Upward dispersion |
| 5 | Fumigation | Unstable below, stable above | Downward mixing |
| 6 | Trapping | Stable layers above and below | Vertical confinement |

### Key Observations

- Looping and fumigation conditions promote vertical mixing.
- Fanning and trapping conditions restrict vertical movement.
- Coning represents a balanced dispersion pattern.
- Lofting favours upward pollutant movement.
- Ground-level concentration depends on emission characteristics, atmospheric stability, wind conditions, plume height, and downwind distance.

## 9. Overall Results and Discussion

The MATLAB simulation produces five individual graphical outputs for each of the six plume types.

The generated outputs provide the following information:

- Atmospheric temperature profiles show thermal variation with height.
- Wind-speed profiles describe horizontal pollutant transport conditions.
- Plume dispersion contours visualize the spatial distribution and movement of pollutants.
- Ground-level concentration graphs show simulated pollutant concentration near the surface.
- Potential-temperature profiles provide information about atmospheric stability and vertical air movement.

Together, these graphical outputs provide a visual comparison of atmospheric conditions associated with different plume patterns.

Quantitative conclusions should be based on the actual numerical values obtained from the simulation.

## 10. Limitations

The current simulation has the following limitations:

- Atmospheric temperature values are given manually.
- Atmospheric height and wind-speed profiles are predefined.
- Plume shapes are generated using simplified mathematical representations.
- Detailed terrain effects, chemical reactions, pollutant deposition, and measured atmospheric turbulence are not included.
- Simulated concentration values require validation before quantitative environmental interpretation.

## 11. Future Scope

The simulation can be extended by using real-time meteorological measurements and more advanced atmospheric dispersion models.

Possible future improvements include:

- Integration of real-time weather data.
- Utilization of measured industrial emission data.
- Development of a graphical user interface.
- Three-dimensional plume visualization.
- Validation using experimental or environmental monitoring data.
- Improved atmospheric dispersion models.

## 12. How to Run the Project

1. Clone or download this repository.
2. Install MATLAB.
3. Open the MATLAB simulation source file.
4. Run the complete MATLAB program.
5. Observe the generated atmospheric profiles, plume dispersion contours, and concentration graphs.

**Note:** All six plume simulations are implemented in a single MATLAB program.

## 13. Repository Structure

```text
matlab-plume-dispersion-simulation/
│
├── README.md
│
├── your_matlab_simulation_file.m
│
├── atmosphere temp_loop.png
├── atmosphere temp_coning.png
├── atmosphere temp_faning.png
├── atmosphere temp_loft.png
├── atmosphere temp_fumigation.png
│
├── atmosphere stability_loop.png
├── atmosphere stability_coning.png
├── atmosphere stability_fanning.png
├── atmosphere stability_loft.png
├── atmosphere stability_fumigation.png
│
├── loop.png
├── coning.png
├── fanning.png
├── loft.png
│
├── ground_lop.png
├── ground_coning.png
├── ground_faning.png
├── ground_loft.png
├── ground_fumigation.png
│
├── wind_loop.png
├── wind_coning.png
├── wind_faning.png
├── wind_loft.png
└── wind_fumigation.png
```

*Replace the example MATLAB filename with the actual filename in your repository. This structure lists the image files visible in the screenshots and does not represent the complete set of all possible outputs.*

## 14. Conclusion

The MATLAB-based simulation of six major atmospheric plume dispersion patterns has been developed and analysed.

The six plume types include looping, coning, fanning, lofting, fumigation, and trapping.

Five graphical outputs are analysed for each plume type, including atmospheric temperature, wind speed, plume dispersion, ground-level pollutant concentration, and potential temperature.

The comparative study demonstrates that different atmospheric stability conditions produce different plume dispersion patterns and ground-level concentration distributions.

The developed simulation provides a graphical framework for studying industrial atmospheric plume behaviour. Further validation using real-world meteorological and emission data is required for quantitative environmental applications.

## 15. References

1. D. B. Turner, *Workbook of Atmospheric Dispersion Estimates: An Introduction to Dispersion Modeling*, 2nd ed. Boca Raton, FL, USA: CRC Press, 1994.

2. F. Pasquill and F. B. Smith, *Atmospheric Diffusion*, 3rd ed. Chichester, U.K.: Ellis Horwood, 1983.

3. J. H. Seinfeld and S. N. Pandis, *Atmospheric Chemistry and Physics: From Air Pollution to Climate Change*, 3rd ed. Hoboken, NJ, USA: Wiley, 2016.

4. R. B. Stull, *An Introduction to Boundary Layer Meteorology*. Dordrecht, The Netherlands: Kluwer Academic Publishers, 1988.

5. U.S. Environmental Protection Agency, *Guideline on Air Quality Models*, 40 CFR Part 51, Appendix W, 2024.

6. F. Pasquill, "The estimation of the dispersion of windborne material," *Meteorological Magazine*, vol. 90, pp. 33–49, 1961.

7. A. J. Cimorelli et al., "AERMOD: A dispersion model for industrial source applications. Part I: General model formulation and boundary layer characterization," *Journal of Applied Meteorology*, vol. 44, no. 5, pp. 682–693, 2005.

8. S. G. Perry et al., "AERMOD: A dispersion model for industrial source applications. Part II: Model performance against 17 field study databases," *Journal of Applied Meteorology*, vol. 44, no. 5, pp. 694–708, 2005.

9. G. A. Briggs, "Plume rise and buoyancy effects," in *Atmospheric Science and Power Production*, D. Randerson, Ed. Oak Ridge, TN, USA: U.S. Department of Energy, 1984.

10. Ministry for the Environment, *Good Practice Guide for Atmospheric Dispersion Modelling*. Wellington, New Zealand, 2004.

11. F. Pasquill, *The Gaussian-Plume Model with Limited Vertical Mixing*, U.S. Environmental Protection Agency, EPA-600/4-76-042, 1976.

12. A. H. Weber, *Atmospheric Dispersion Parameters in Gaussian Plume Modeling, Part I: Review of Current Systems and Possible Future Development*, U.S. Environmental Protection Agency, EPA-600/4-76-030a, 1976.

13. F. A. Gifford, "Use of routine meteorological observations for estimating atmospheric dispersion," *Nuclear Safety*, vol. 2, pp. 47–51, 1961.

14. D. B. Turner, *Workbook of Atmospheric Dispersion Estimates*, U.S. Environmental Protection Agency, AP-26, 1970.

## 16. Contributors

- **Vishwas R**
- Shravani S
- Sinchana
- Yashas Kumar

**Department of Electronics and Communication Engineering**

The National Institute of Engineering  
Mysuru, Karnataka, India.

---

## Acknowledgement

This project was carried out as an academic research work to study industrial atmospheric pollution and understand the influence of atmospheric stability on pollutant dispersion using MATLAB.
