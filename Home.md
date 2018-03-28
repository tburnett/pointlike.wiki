Welcome to the pointlike wiki!

##  Interface to [fermipy](https://github.com/fermiPy/fermipy)
The basic idea is to create a fermipy environment from a pointlike all-sky model, to allow
* Comparison of fits, especially to assess the difference between diffuse treatments
* Make the analysis of a specific source accessible to others
* Allow use of the display tools

Requirements for code are:

Inputs:
* binned data in the gammapy standard [sparse HEALPix format](http://gamma-astro-data-formats.readthedocs.io/en/latest/skymaps/healpix/index.html#hpx-bands-table) (Nominally 4 bins / decade, 100 MeV to 1 TeV, front/back event types). The FITS file has BANDS and SKYMAP HDU tables, for the full sky. Importantly, the `nside`parameter varies according to energy and event type, from 64 to 1024.
* IRF, currently `P8R3_SOURCE_V2`
* Livetime cube, `ltcube_8years_zmax100.fits`
* ROI specification
* XML files describing selected sources in and near the ROI

Output:
* A set of files for each "component", one for each of the 32 entries in the nomminal BANDS HDU. Certainly selecting the subset of pixels in the ROI containing data to fit. But does gtlike support a sparse array? I go up to nside=1024.
* A config.yaml file for input to GTAnalysis

Notes:

Code to generate the FITS files from FT1 is [here](https://github.com/tburnett/pointlike/blob/master/python/uw/data/binned_data.py)

Studying gtanalysis.py and playing with config dicts:
* setting config['gtlike']['use_external_srcmap'] to True bypasses gtselect and gtbin. Setup then fails since the file bexpmap_00.fits does not exist. 
* There are ~40 loops over a list self.components, which are instances of GTBinnedAnalysis. Clearly I want to generate such a list. The code is in _create_component and _create_component_configs. The default is to create one component with name '00', and config the global config.