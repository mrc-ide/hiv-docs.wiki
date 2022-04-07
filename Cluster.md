## Documentation links

* [Main cluster docs](https://mrc-ide.github.io/didehpc/) including getting started and details of how to ask for help

## Running [TMB](https://kaskr.github.io/adcomp/index.html) models on the cluster

1. Create a new R package to contain your TMB C++ code
   1. To create a package use `usethis::create_package`
   1. Follow this [SO post](https://stackoverflow.com/questions/48627069/guidelines-for-including-tmb-c-code-in-an-r-package) on how to include your TMB code in your package. Remembering to run `devtools::document()` to generate your NAMESPACE file
1. Get set up on the cluster
   1. Make sure you can follow tutorial [https://mrc-ide.github.io/didehpc/articles/didehpc.html](https://mrc-ide.github.io/didehpc/articles/didehpc.html)
1. If running your model fit as part of an orderly task see [https://mrc-ide.github.io/didehpc/articles/orderly.html](https://mrc-ide.github.io/didehpc/articles/orderly.html) for running orderly code on the cluster as a bundle
1. In your cluster job install your new R package from github with 
   ```
   context::context_save(..., package_sources = conan::conan_sources("mrc-ide/dust"))
   ```

### FAQ

**Q:** How do I stop package build warnings like 
```
File ‘threemc/libs/Surv_SpaceAgeTime.so’:
  Found non-API call to R: ‘R_RunExitFinalizers’
File ‘threemc/libs/Surv_SpaceAgeTime_ByType_withUnknownType.so’:
  Found non-API call to R: ‘R_RunExitFinalizers’
```

**A:** Set a preprocessor flag, see https://github.com/kaskr/adcomp/wiki/Development#distributing-code

