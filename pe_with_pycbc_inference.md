### Batch injection inference

See:
 - [gwnrtools_create_injection_inference_workflow](https://github.com/prayush/GWNRTools/blob/master/bin/gwnrtools_create_injection_inference_workflow) that can create a Condor-based workflow for a batch of injection runs
 - [gwnrtools_write_injection_inference_configs](https://github.com/prayush/GWNRTools/blob/master/bin/gwnrtools_write_injection_inference_configs) that can write configuration files for workflow generation with the above. This is currently limited to a few configurations for the data / sampler / inference sections:
```
$ gwnrtools_write_injection_inference_configs --show-available-configs
inference: ['gw150914_like']
data: ['gw150914-like-gaussian']
sampler: ['cpnest_v1', 'emcee_pt_v1']
```
