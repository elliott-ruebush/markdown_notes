### Setup Improvements

On NPS/DOI machine - is difficult to get started.
We have a base miniforge installation, but creating a conda env with a new python version/executable doesn't work as we're unable to use that executable. We also cannot use alternative package managers. uv cannot be run.

Instead, let's use 3.12 like we have available from conda

Could we support uv usage for public users? (this could be helpful to do development on personal box too)

File formats, interoperability here. Can we support a common geospatial file format if not already? Can we modernize any formats?

Default config - start with a working example one for internal DENA?
* Difficulties of true default here are datasize and availability
* Can we provide a test config with small subsets of test data to demonstrate usage? How difficult is it to construct an artificial example that's still actually reasonable. Could we construct a very simple active space with a couple flights? over a very small land area?

Gain for viz.py - specify what the expected arg format for -g is

### Script structure/functionality
* Clearer error messages and input guards on things. 
* Use dataframe schemas to better show expected schemas and avoid empty dataframes with no columns. For example def load_annotations can return empty if no annotations are found, and this causes 