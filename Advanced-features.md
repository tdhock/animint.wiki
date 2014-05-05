# Use aes(key=variable) for constancy in smooth transition durations
By default animint will not use smooth transitions, but you can turn this on for e.g. a duration of 2 seconds for all the geoms with showSelected=year, by writing an option duration=list(year=2000). When there are not the same number of geoms drawn in each frame, you should specify aes(key=variable) to ensure constancy in transitions:
http://bost.ocks.org/mike/constancy/ 
- A simple data set where this is necessary is the World Bank data https://github.com/tdhock/animint/blob/master/examples/WorldBank.R
- A more complicated real data set where this is necessary:
https://github.com/tdhock/animint-examples/blob/master/examples/chip.seq.R
