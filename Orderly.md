**This is out of date since move to orderly2, I need to update this**

Page contains links to resources which will help using orderly and some specific documentation to HIV group

## Orderly

* [Main orderly docs](https://www.vaccineimpact.org/orderly/) - this should be first port of call for package documentation and vignettes which cover getting started, using remotes, using bundles etc.
* [Orderly motivation](https://www.youtube.com/watch?v=mSKGjkQ8yQI) - why use Orderly?
* [Orderly Rstudio addins](https://github.com/vimc/orderly.rstudio)

## Orderly sharepoint remote

You can set orderly up with a remote archive using sharepoint. This uses [spud](https://github.com/reside-ic/spud) to interact programmatically with sharepoint. To authenticate you will need to generate an app password and use this when prompted for your password. Generate an app password here [https://account.activedirectory.windowsazure.com/AppPasswords.aspx](https://account.activedirectory.windowsazure.com/AppPasswords.aspx). Your username is the `<account_name>@ic.ac.uk` form of your imperial email address. 

To save time you can put these in an `.Renviron` file either in the root of your project or at user level. You can use `usethis::edit_r_environ()` to edit your `.Renviron` file. See [SO post](https://stackoverflow.com/questions/40788645/how-to-create-renviron-file) for info about creating this file. Which is a list of key value pairs like 
```
SHAREPOINT_USERNAME=rashton@ic.ac.uk
SHAREPOINT_PASS=<your app password>
```
these will be read into your R environment and so will be used first for pushing/pulling from the remote. You will need to restart your R session after creating/editing the `.Renviron` file. Make sure to add `.Renviron` to your `.gitiginore` file to avoid pushing the app password to git. This should be considered as secure as your password. If you accidentally do push it, you can invalidate the token via the app password page linked above.

See [orderly.sharepoint](https://github.com/vimc/orderly.sharepoint) for details of orderly configuration.

## Orderly web remote
The HIV group has multiple orderly web instances available at [www.hiv-orderly.dide.ic.ac.uk](www.hiv-orderly.dide.ic.ac.uk).

### To request a new Orderly Web instance
* Have an orderly repo set up, see [naomi-orderly](https://github.com/mrc-ide/naomi-orderly) for an example
* Choose a name, this will be the path you access it at e.g. the `naomi` in [hiv-orderly.dide.ic.ac.uk/naomi](hiv-orderly.dide.ic.ac.uk/naomi)
* Choose an icon from the list of [free fontawesome icons](https://fontawesome.com/search?m=free)
* [Generate an ssh key pair](https://docs.oracle.com/en/cloud/cloud-at-customer/occ-get-started/generate-ssh-key-pair.html) (or use an existing one) and send the public key to Rob, you will need the ssh key to install packages on the server
* Send all these to Rob and he can set it up for you

### Setup
See [orderly remotes vignette](https://www.vaccineimpact.org/orderly/articles/remote.html)

### Pull dependency from another instance
The process is manual, we will add a better way to do it through orderly at some point. For now

1. Make sure the remote is configured in your `orderly.yml`
1. ssh onto the server
1. Run `./hiv-orderly-web/orderly_r <instance_name>` where instance name is the name of your orderly instance e.g. naomi or fertility. This will start an R session inside the docker container for your instance. You can then run `orderly_pull_dependencies` or `orderly_pull_archive` to pull the dependencies you need

### Update a package on Orderly Web
At the moment this process is quite manual, I want to add a better way to do this in the future. But for now

* ssh onto the server (speak to Rob if you've not done this before) and run `./hiv-orderly-web/orderly_install <instance_name> script​` (be careful with quotes) where instance name is the name of your orderly instance e.g. naomi or fertility and script can be any arbitrary R command e.g.
   * `./hiv-orderly-web/orderly_install naomi 'install.packages("dplyr")'`
   * `./hiv-orderly-web/orderly_install fertility 'remotes::install_github("something")'​`
   * `./hiv-orderly-web/orderly_install threemc 'packageVersion("thing")'
* or from your local machine run `ssh vagrant@wpia-hiv-orderly.dide.ic.ac.uk "./orderly_install <instance_name> 'install.packages(\"dplyr\")'"​` being careful with quotes

