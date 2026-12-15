***sampleworks*** is a Python framework for integrating generative biomolecular structure models with experimental data. Read our [blog post](https://diffuse.science/posts/sampleworks/) for an introduction.

> [!NOTE]
> This is a fork of [*sampleworks*](https://github.com/prism-science/sampleworks) for applying position-specific flexibility priors.
---
### Branches
1. [`main`](https://github.com/geanhu/sampleworks-ps) - use asynchronous `step_scale` with Protenix, RF3, or Boltz-2 
2. [`bioemu2`](https://github.com/geanhu/sampleworks-ps/tree/bioemu2) - use asynchronous `step_scale` with BioEmu2
    - uses new float step counts , e.g. diffusion start step `0.6`
3. [`other-scale`](https://github.com/geanhu/sampleworks-ps/tree/other-scale) - use asynchronous `noise_scale` or `guidance_weight` with Protenix, RF3, or Boltz-2
    - **EXPERIMENTAL BRANCH** (checked for obvious errors but behavior not extensively characterized)

### CLI Reference
Four new command line inputs related to asynchronous diffusion are required:

1. `flexibility-prior`: provide the path to a file with **normalized** (between 0.0 and 1.0) flexibility prior values. Expected format is one number (float) per line, with one line **per atom** in the final predicted model (including any unmodeled regions).
   
    - since values are provided per-atom, Protenix (which appends OXT to inputs), requires 1 extra line compared to input for other models
```bash
# b_factors.txt
1.00
1.00
0.59
0.34
1.00
```

2. `asynchronous-diffusion-parameter`: parameter to inject flexibility prior into that will differ per atom, provided as string input
    - `step_scale`: multiplier on the Euler step size $\Delta t$, AF3 default = 1.5
    - `noise_scale`: multiplier on the stochastic noise magnitude, corresponding to
        $S_\text{noise}$ in Karras et al., Table 5, AF3 default = 1.003
    - `guidance_weight`: multiplier on how much guidance direction influences diffusion step

3. `asynchronous-diffusion-bound`: bound on what `asynchronous-diffusion-parameter`'s value should be for the MOST flexible atom. The default value provided for `asynchronous-diffusion-parameter` will then become the value for the LEAST flexible atom.
    - for `step_scale`, provide a LOWER bound (e.g. 1.1 - 1.4) so that more flexible atoms have a smaller `step_scale`
    - for `noise_scale`, provide an UPPER bound (e.g. 1.004 - 1.01) so that more flexible atoms have a higher `noise_scale`
    - for `guidance_weight`, either a lower or upper bound can be provided.
        - for example, providing `--step-size 0.1` and `--asynchronous-diffusion-bound 0.3` will lead atoms with the highest flexibility prior value of 1.0 to have a guidance weight of `0.3`, while atoms with the lowest flexibility prior value of 0.0 will have a guidance weight of `0.1`. Intermediate values are interpolated linearly.

4. `asynchronous-diffusion-shutoff`: if enabled, will turn off asynchronous diffusion (return all atoms to default parameter value) when churn shuts off. Step for churn shutoff is based on the provided `gamma_min`, which is set to a default of 0.2 for *sampleworks* and 1.0 for AF3.

Complete example:
```bash
pixi run -e boltz sampleworks-guidance \
    --model boltz2 \
    --method "X-RAY DIFFRACTION" \
    --guidance-type pure_guidance \
    --protein 6O69 \
    --model-checkpoint ~/.boltz/boltz2_conf.ckpt \
    --structure /home/inputs/6O69/6O69_chain_A.cif \
    --density /home/inputs/6O69/6O69_2mFo-DFc.map \
    --resolution 2.081 \
    --output-dir /home/results/ \
    --guidance-start 120 \
    --step-size 0.1 \
    --ensemble-size 8 \
    --gradient-normalization \
    --augmentation \
    --align-to-input \
    --sequence GREDAELLVTVRGGRLRGIRLKTPGGPVSAFLGI \
    --flexibility-prior /home/inputs/6O69/6O69_b_factors.txt \
    --asynchronous-diffusion-parameter noise_scale \
    --asynchronous-diffusion-bound 1.01 \
    --asynchronous-diffusion-shutoff 
```

### Grid search
The additional command line arguments listed above are compatible with existing scripts to run grid searches. For more examples, check the configurations starting with `_ps` in the [experiments](./experiments/) folder of each branch. 
```bash
[shared_args]
asynchronous-diffusion-shutoff = false
asynchronous-diffusion-parameter = "step_scale"
asynchronous-diffusion-bounds = "1 1.1 1.2 1.3 1.4 1.5"
```
The `flexibility-prior` argument is instead provided in the $PROTEINS_CSV file. An additional column named `flexibility_prior` is expected which contains a path to the flexibility prior file (in the same format as described above) for each protein.

For each parameter combination, a separate output subfolder will be created which appends the following convention to the existing naming scheme
`_asynch-{asynchronous-diffusion-parameter}_bound{asynchronous-diffusion-bound}_shutoff{1 if asynchronous-diffusion-shutoff else 0}`
```bash
# example subfolder names
ens8_gw0.0_asynch-step_scale_bound1.0_shutoff0
ens8_gw0.1_asynch-step_scale_bound1.3_shutoff1
```

### Known bugs/areas of improvement
- `flexibility-prior` must be manually provided instead of being automatically read from input files (b-factor) or passing structure through model confidence heads (pLDDT)
- `asynchronous-diffusion-parameter` takes multiple space-separated inputs on the command line, but adjusting multiple scales at the same time is UNTESTED (though theoretically works) and is definitely NOT COMPATIBLE with grid search
