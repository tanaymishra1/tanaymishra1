# Hi, I'm Tanay

I'm a junior at NCSSM (North Carolina School of Science and Mathematics) and I want to study computer engineering. I like building things that cut down on wasted energy, water and time.

## Things I've built

- [Charlotte Rain-Skip Check](https://github.com/tanaymishra1/charlotte-rain-skip): uses 10 years of NOAA weather data to compare lawn watering schedules in Charlotte. 15.4% of a timer's waterings came right after real rain, and in simulation, a rule based on what the soil needs used 46% less water than the timer without letting the lawn dry out (27–65% depending on how much water I assume the lawn loses). I also tested a machine learning rain model: it barely beat chance (AUC 0.61) and was no more accurate than always guessing no rain.
- [Engineering Trade-Off Visualizer](https://github.com/tanaymishra1/engineering-tradeoff-visualizer): a web app that scores design options out of 100 on speed, torque and cost and ranks the ones you save. [Try it here](https://tanaymishra1.github.io/engineering-tradeoff-visualizer/).
- [Engineering Trade-Off Simulator](https://github.com/tanaymishra1/engineering-tradeoff-simulator): the Python command-line version, which is where the idea started. Both are on v2.0 now, with the same scoring and tests that run on every push.
- GalaXiuZ: my first website, a concept site for an all-in-one platform covering learning, entertainment and more. I'm rebuilding it from scratch, and the code is private.

## Open source

- Fixed a documentation error in [pyet](https://github.com/pyet-org/pyet), a Python library for estimating how much water plants lose. The documented formula for its Hargreaves method didn't match the code. I found it while checking my rain-skip estimate, and the fix was merged ([PR #104](https://github.com/pyet-org/pyet/pull/104)).
- Added millisievert and microsievert units to [hepunits](https://github.com/scikit-hep/hepunits), a units library from Scikit-HEP, the Python tools used in particle physics. Gray (absorbed dose) had prefixed versions but sievert (dose equivalent) didn't, so I opened an issue and then a pull request with tests, which was merged ([PR #359](https://github.com/scikit-hep/hepunits/pull/359)).

## What I'm working on

- [study-tilt-cube](https://github.com/tanaymishra1/study-tilt-cube) (paused): a cube for my desk that tracks what I'm doing by which face is up, using an ESP32 and an MPU6050 accelerometer in MicroPython. I paused it at milestone 1, reading the sensor and telling which face is up, and plan to come back to it.
- A soil moisture sensor check for rain-skip, to test the simulation's water loss estimate on a real lawn.

## Skills

Python (including pandas and scikit-learn), JavaScript, HTML and CSS. I was a junior TA in the NCSSM Fab Lab this fall, where I did 3D printing, laser cutting and electronics, and I'm still learning CAD.

## Contact

tanaym2010@gmail.com, or see my [portfolio](https://tanaymishra1.github.io/tanay-mishra-portfolio/).
