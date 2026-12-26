# Hi, I'm Tanay

I'm a junior at NCSSM (North Carolina School of Science and Mathematics) and I want to study computer engineering. I like building things that cut down on wasted energy, water and time.

## Things I've built

- [Rain-Skip Check](https://github.com/tanaymishra1/rain-skip): uses 10 years of NOAA weather data to compare lawn watering schedules in Charlotte. 15.4% of a timer's waterings came right after real rain, and in simulation, a rule based on what the soil needs used 46% less water than the timer without letting the lawn dry out (27–65% depending on how much water I assume the lawn loses). In three other cities, the same rule saved from 21% (San Jose) to 70% (Miami). I also tested a machine learning rain model: it barely beat chance (AUC 0.61) and was no more accurate than always guessing no rain.
- Engineering Trade-Off Simulator and Visualizer: scores design options out of 100 on speed, torque and cost, using your priorities and any rules you set, and ranks them. The [Python version](https://github.com/tanaymishra1/engineering-tradeoff-simulator) also finds the designs no other design beats on every property and checks how far your priorities can change before 1st place changes. The [web app](https://github.com/tanaymishra1/engineering-tradeoff-visualizer) updates live with a chart and saves your designs. Both use the same scoring, with tests that run on every push. [Try the web app](https://tanaymishra1.github.io/engineering-tradeoff-visualizer/).
- [GalaXiuZ](https://galaxiuz.com): my first website, rebuilt from scratch as a live web app for getting better at things, with React, Vite and Supabase (accounts with row-level security and CAPTCHA). It has no-login tools (calculator, graphing, unit converter, password generator), a chess trainer, and a Learning section with a Pomodoro timer that logs focus minutes and flashcards with quiz modes that sync to your account. The code is private.

## Open source

- Fixed a documentation error in [pyet](https://github.com/pyet-org/pyet), a Python library for estimating how much water plants lose. The documented formula for its Hargreaves method didn't match the code. I found it while checking my rain-skip estimate, and the fix was merged ([PR #104](https://github.com/pyet-org/pyet/pull/104)).
- Added millisievert and microsievert units to [hepunits](https://github.com/scikit-hep/hepunits), a units library from Scikit-HEP, the Python tools used in particle physics. Gray (absorbed dose) had prefixed versions but sievert (dose equivalent) didn't, so I opened an issue and then a pull request with tests, which was merged ([PR #359](https://github.com/scikit-hep/hepunits/pull/359)).

## What I'm working on

- Building my own low-cost magnetic cloud chamber, where charged particles from radiation leave visible tracks in alcohol vapor, and a magnet bends the tracks so they can be measured.
- [study-tilt-cube](https://github.com/tanaymishra1/study-tilt-cube) (paused): a cube for my desk that tracks what I'm doing by which face is up, using an ESP32 and an MPU6050 accelerometer in MicroPython. I paused it at milestone 1, reading the sensor and telling which face is up, and plan to come back to it.
- A soil moisture sensor check for rain-skip, to test the simulation's water loss estimate on a real lawn.

## Skills

Python (including pandas and scikit-learn), JavaScript, HTML and CSS. I was a junior TA in the NCSSM Fab Lab this fall, where I did 3D printing, laser cutting and electronics, and I'm still learning CAD.

## Contact

tanaym2010@gmail.com, or see my [portfolio](https://tanaymishra1.github.io/tanay-mishra-portfolio/).
