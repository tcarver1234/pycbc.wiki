# Running pycbc-multi-inspiral for an array of locations

### Context
Most GRB observations do not have precise locations but instead of associated spatial uncertainties. The skygrid fuctionality allows us to search an array of points spanning this region with enough precision to locate the point with the highest GW signal correlation.


### Current Method
* Separate functions from pycbc-multi-inspiral into multiinspiral.py where they can be called from
* Adapt/add functions which can accept an array of objects instead of a single set. 
* Decide how best to structure the handling of these arrays
* Store the details of the most significant location. 
* Evaluate how much of this method is relevant for timeslides

### Status
* Functions are separated into [multiinspiral.py](https://github.com/tcarver1234/pycbc/blob/timeslides/bin/multiinspiral.py)(eventually belonging in pycbc directory with other tools) 
* Grid function exist to handle array of objects for different positions
* Implementation of these functions in the main script is missing
* evaluation of how to adapt this for timeslides is missing
* First shots at implementing timeslides is happening in timeslides branch, most changes being in new [pycbc_multi_inspiral_slides](https://github.com/tcarver1234/pycbc/blob/timeslides/bin/pycbc_multi_inspiral_slides) 


