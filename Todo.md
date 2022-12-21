# Workflow items to address

## High level/deployment:

- do we unwrap in the same workflow? Or will it need to be different if we're stitching together multiple images?


## General

- [ ] loading/saving in background thread
- [ ] ?convert all intermediate tiffs to HDF5, saving dataset/attrs
- [ ]  ?save a `_completed` attribute to know it wasn't stopped halfway
	- [ ]  use this to know whether to redo something
- [ ]  test the timing of reading first/last for mask, vs just reading it all
- [ ]  should i do PS + SHP + phase link all in same loading?
	- making a data pipieline... would be nice to just load -> PS -> ....
- [ ] make the PS into a function that operstas on numpy block
- [ ] export OMP_NUM_THREADS=1, test whether thats faster

- implementing the eigenvalue checks from Sara's paper

- *Do we want a separate workflow for PS, DS, and unwrapping? will it work like a
  pipeline? or will it be a single workflow that can be configured to do one or
  more of the steps?

- *How will we be able to point to old SLCs? 
    - Are they all sitting in some directory, and we'd just `SORT BY "date" DESC LIMIT k`?
    - Will we have to specify each one individually?


## PS:
- *Will we be able to overwrite the amp dispersion files? Or have to write new ones?

- (If using a "moving window" approach to the amp disp.):
    - Decide how many days the "moving window" should last
    - Related, use this to decide what the extra SLC is to pull and update this moving window


## DS:

- Decide how often to save a compressed SLC (e.g. every 10 days, or every 100 days)
    - Also, how will we indicate this in the workflow? Will there be a flag, or just calculate some condition?


- Pulling in Compressed SLCs
- Make sure EVD accounts for nodata
- Possible feature: Save the covariance matrix at each pixel for analysis purposes




## Interferograms
- Do we only make 1 single interferogram? Or some small network?
    - If only 1, make the final nearest neighbor ifg?

## Unwrap

- Add more of TOPHU's unwrapping options
- Integrate TOPHU instead of manually SNAPHU-ing
- convert nodata nan to 0 (if we use SNAPHU)
- (related to "combine"): can we unwrap more than 1?