# Adaptation

Help for future data engineers that may stumble across this repo.

## Disclaimer

*This repo was hastily developed/tested/pushed to GH in late 2019 to meet an urgent need. Its code is difficult to follow and poorly-documented, and contains hard-coded elements that won't be familiar outside the context of a specific project. For instance, the logic to select/join trajectories from "multi-leg" flights (a requirement that only applies to ACT-America) is crammed inside the main function of the __main__.py script. Adapting the code might be more trouble than it's worth, depending on your requirements.*

This page points to and describes the useful logic+data from the code and ancillary files so future users can avoid digging for it themselves.

## Logic

At first glance, the repo is fairly well-organized:

* [ornldaac_icartt_to_netcdf/](https://github.com/jjmcnelis/ornldaac_icartt_to_netcdf/tree/master/ornldaac_icartt_to_netcdf) contains all the code -- Python in it's entirety.
  - [`_utils.py`](https://github.com/jjmcnelis/ornldaac_icartt_to_netcdf/tree/master/ornldaac_icartt_to_netcdf/_utils.py): a script containing helper data and routines; imported and made global by the import line at the top of *__init__.py*
  - [`__init__.py`](https://github.com/jjmcnelis/ornldaac_icartt_to_netcdf/tree/master/ornldaac_icartt_to_netcdf/__init__.py): the standard init script allowing the folder to be recognized/imported/run like a Python module
  - [`__main__.py`](https://github.com/jjmcnelis/ornldaac_icartt_to_netcdf/tree/master/ornldaac_icartt_to_netcdf/__main__.py): the module-level routine that executes when the whole dir is run like a module (i.e. `python -m ornldaac_icartt_to_netcdf <args>`) which implements the ICARTT to netCDF4 conversion for ACT-America