# Run Docker Image

1. Make sure your Docker service is running. (Google can help you more than we ever could.)

2. Pull the docker image from hub.docker.com. You'll only have to do this the first time.

`sudo docker pull shahsam/covidscenariopipeline:latest`

3. Run the docker container in detached mode

`docker run -dit shahsam/covidscenariopipeline`

4. Make sure the container is running.

`docker ps -a`

Output should look something like the following. STATUS should say "Up".

```
CONTAINER ID        IMAGE                           COMMAND             CREATED             STATUS                   PORTS               NAMES
9b422830d394        shahsam/covidscenariopipeline   "/bin/bash"         6 hours ago         Up 6 hours                                   serene_solomon
```

5. Attach to the container.

`docker attach <CONTAINER ID or NAMES listed above>`
From the example output above:
`docker attach serene_solomon`

# Checkout projects from GitHub

The COVIDScenarioPipeline repo will be put inside the COVID19_<spatial> repo. They are treated as independent, so push and pull code to them independently, and make sure they are both at the specific commit that you need.

1. Checkout the spatial repo. In this case, we will checkout COVID19_Minimal.

`git clone https://github.com/HopkinsIDD/COVID19_Minimal.git`

2. Checkout COVIDScenarioPipeline repo within the spatial repo

```
cd COVID19_California
git clone https://github.com/HopkinsIDD/COVIDScenarioPipeline.git
```

# Build and run

1. From the COVID19_<spatial> repo, create the Makefile using the R script.

```
cd ..
Rscript make_makefile.R
```

2. If you get a message like: `Error in loadNamespace(name) : there is no package called ‘covidcommon’`

Run the following in R to install and re-run the Rscript command above.
```
R
> devtools::install_github(repo='HopkinsIDD/COVIDScenarioPipeline', ref='dataseed', subdir='R/pkgs/covidcommon')
> # at the time of this writing, the report_generation package does not install. But it should eventually. It can be skipped for now.
> devtools::install_github(repo='HopkinsIDD/COVIDScenarioPipeline', ref='dataseed', subdir='R/pkgs/report_generation')
> devtools::install_github(repo='HopkinsIDD/COVIDScenarioPipeline', ref='dataseed', subdir='R/pkgs/hospitalization')
> q() # Exit interactive R shell
```

2. Build and run.

`make`

3. Tada! The data that you are looking for should be in csv's in the folders `model_output` and `hospitalization`.

# Exit the Docker container

without stopping the container. You can attach to it later.

Type Ctrl-p; Ctrl-q