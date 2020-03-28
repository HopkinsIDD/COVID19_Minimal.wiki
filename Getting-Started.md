# Checkout projects from GitHub

The COVIDScenarioPipeline repo will be put inside the COVID19_<spatial> repo. They are treated as independent, so push and pull code to them independently, and make sure they are both at the specific commit that you need.

1. Checkout the spatial repo. In this case, we will checkout COVID19_Minimal.

`git clone https://github.com/HopkinsIDD/COVID19_Minimal.git`

2. Checkout COVIDScenarioPipeline repo within the spatial repo

```
cd COVID19_Minimal
git clone https://github.com/HopkinsIDD/COVIDScenarioPipeline.git
cd .. # to end in the COVID19_Minimal
```

# Run Docker Image

1. Make sure your Docker service is running and you are in the docker group. If you are not in the docker group, you will need to put sudo in front of the docker commands.

2. Pull the docker image from hub.docker.com. You'll only have to do this the first time.

`docker pull shahsam/covidscenariopipeline:latest`

3. Run the docker container with your current directory mounted as /home/app/covidsp

`docker run -it --rm -v "$(pwd)":/home/app/covidsp shahsam/covidscenariopipeline`

# Build and run

1. You are now in the docker container in /home/app. Create the Makefile using the R script.

```
cd covidsp
Rscript make_makefile.R
```

2. If you get a message like: `Error in loadNamespace(name) : there is no package called ‘covidcommon’`

Run the following in R to install and re-run the Rscript command above.
```
R
> devtools::install_github(repo='HopkinsIDD/COVIDScenarioPipeline', ref='dataseed', subdir='R/pkgs/covidcommon'
> devtools::install_github(repo='HopkinsIDD/COVIDScenarioPipeline', ref='dataseed', subdir='R/pkgs/hospitalization')
> # When prompted "Enter one or more numbers, or an empty line to skip updates:" hit <Enter>
> # at the time of this writing, the report_generation package does not install. But it should eventually. It can be skipped for now.
> devtools::install_github(repo='HopkinsIDD/COVIDScenarioPipeline', ref='dataseed', subdir='R/pkgs/report_generation')
> q()
> Save workspace image? [y/n/c]: n
```

2. Build and run.

`make`

3. Tada! The data that you are looking for should be in csv's in the folders `model_output` and `hospitalization`.

# Exit the Docker container

To exit without stopping the container so you can attach later, type `Ctrl-p; Ctrl-q`.

Otherwise, exit and remove the container with `Ctrl-c`.