
## Physical Features
* reionization model
* integrate recfast wrapper / BBN from Cosmology.jl, need to wrap some finite difference-based forward-diff handling
* relativistic neutrinos
* synchronous gauge?
* massive neutrinos
* polarization
* matter power spectra
* lensing of the primary by matter

## Technical Features
* optimizations on source function calculations
* documentation ("how to add onto Bolt")
* reverse-mode autodiff? current spline type is not zygote-compatible, but could wait for Diffractor
* GPU support (mostly waiting on stability of DiffEqGPU.jl)
