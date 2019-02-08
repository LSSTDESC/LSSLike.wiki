The MCMC sampling is done using [CosmoHammer](http://cosmo-docs.phys.ethz.ch/cosmoHammer/) and it consists of three different parts:

* `run_CosmoHammer.py`: central script to launch an MCMC run
* `hsc_core_module.py`: computes theoretical power spectra for all tracers
* `hsc_like_module.py`: takes theory spectra computed in `hsc_core_module.py` and computes likelihood

Steps to run MCMCs:

* Install CosmoHammer: `pip install cosmohammer`
* If you want to use MPI, also install `mpi4py`: `pip install mpi4py`
* Then from the command line run something like (adapt the command line arguments to what you need)
`python hsc/run_CosmoHammer.py --fitBias 0 --lmin kmax --lmax kmax --kmax 0.15 --fitNoise 0 --path2output "path to where you would like the MCMC output to be written" --saccfiles "path to sacc files you would like to fit" --chainsPrefix "name of MCMC chains" --modHOD bin --fitHOD 1 --cullCross 1 --joinSaccs 1 --biasMod const`

Note: `run_CosmoHammer.py` currently assumes an old file naming. You can change that by uncommenting the two lines after line 164. 