# Checkout projects from GitHub

The COVIDScenarioPipeline repo will be put inside the COVID19_<spatial> repo. They are treated as independent, so push and pull code to them independently, and make sure they are both at the specific commit that you need.

1. Create a spatial repo from the COVID19_Minimal template by navigating to [COVID19_Minimal](https://github.com/HopkinsIDD/COVID19_Minimal) and clicking "Use this template". For this example, we'll do Hawaii. We will name it COVID19_Hawaii and create the repository as yourgithubuser

2. Checkout the spatial repo you just created.

`git clone https://github.com/yourgithubuser/COVID19_Hawaii.git`

3. Checkout COVIDScenarioPipeline repo within the spatial repo.

```
cd COVID19_Hawaii
git clone https://github.com/HopkinsIDD/COVIDScenarioPipeline.git
```

# Run Docker Image

1. Go to the Docker Hub website (https://hub.docker.com) and create an account.

2. Download, install, and run Docker Desktop to start the Docker service on your computer.

3. Open a terminal. For the following commands, if you run into permissions problems, you will need to put sudo in front of the docker commands in this section.

4. Pull the docker image from hub.docker.com. You'll only have to do this the first time.

`docker pull hopkinsidd/covidscenariopipeline:latest`

5. Run the docker container with your current directory mounted as /home/app/covidsp

`docker run -it --rm -v "$(pwd)":/home/app/covidsp hopkinsidd/covidscenariopipeline`

6. You are now in the docker container in /home/app. The files from the directory you ran step #3 from are in /home/app/covidsp. You should edit files from your local machine and run scripts from this docker container.

`cd covidsp`

7. For now, the Docker container needs some extra R things installed. Run these commands in R:

If there's a prompt `Enter one or more numbers, or an empty line to skip updates:`, just hit <Enter>.

```
devtools::install_github("HopkinsIDD/covidImportation",ref="v1.2")
devtools::install_github(repo='HopkinsIDD/COVIDScenarioPipeline', subdir='R/pkgs/covidcommon')
devtools::install_github(repo='HopkinsIDD/COVIDScenarioPipeline', subdir='R/pkgs/hospitalization')
devtools::install_github(repo='HopkinsIDD/COVIDScenarioPipeline', subdir='R/pkgs/report_generation')
```

# Generate geodata.csv and mobility.txt

1. `cd COVIDScenarioPipeline/data`
2. Edit build-model-input.py
* Change **filterUSPS** to match the state postal code of the states you are interested in. For this example, "HI".
* Change **foldername** to match your spatial scenario. For this example, "../../data/".
3. `python3 build-model-input.py`
4. Check the contents of data/geodata.csv. If the geoids end in ".0", remove the ".0".

# Get shapefile data

Put it in the data folder.

# Edit the config

The config file config.yml controls all of the options currently available. This file has a tabbed outline structure. We will refer to keys using their full position in the outline.  For example, we denote
```
spatial_setup:
  ...
  geodata: minimal
```
as `spatial_setup::geodata` having a value of `minimal`

Some parts of the pipeline are only for US states. If modeling one or more US states, see Case 1. Otherwise, see Case 2.

For both cases, delete the line `this_file_is_unedited`, or set it's value to FALSE. This is just to make sure people edit the config.yml.

## Case 1 - Modeling a US state

There are several tags in the config like `<Your State Postal Code>`.  Fill these tags in with state-specific information.  

| Config Item | Explanation of Value | Example | 
|-------------|----------------------|---------|
| name        | Give it a name       | hawaii  |
| spatial_setup::modeled_states | This should be a list of the states you want to simulate, with each state on it's own line preceded by `-` | modeled_states:<br>   - MD<br>   - VA |
| spatial_setup::shapefile | A path to a shapefile relative to spatial_setup::base_path (check [here](https://www.census.gov/cgi-bin/geo/shapefiles/index.php) with a GEOID column. | shapefile: maryland_counties.shp |
| spatial_setup::popnodes | The name of the column in spatial_setup::geodata file that specifies population | pop2010 |
| spatial_setup::shapefile_name | same as above | shapefile_name: maryland_counties.shp |
| importation::census_api_key | An api_key to use [tidycensus](https://walkerke.github.io/tidycensus/reference/census_api_key.html).| Please protect this key |

## Case 2 - Not modeling a US state

Remove or comment out the following sections:

* `importation` - specific to states
* `seeding::method FolderDraw` - relies on the importation process and will not be run.

Uncomment out `seeding::method` PoissonDistributed and specify a lambda_file.

### lambda_file

The COVID19_Minimal repository has an example seeding::lambda_file `data/minimal/seeding.csv`.

It should have three columns to provide to a poisson distribution to determine the actual number of imported cases.:
1. `place` - the geoid of the seeded case
2. `date` - the date that the case occurs
3. `amount` - the percentage of the population that are infected


# Build and run

1. Create the Makefile using the R script.

`Rscript make_makefile.R`

2. Make a report directory just to keep things organized.

`mkdir report`

3. In R, make the initial R markdown (.Rmd) by running the following command. When it opens an editor to the .Rmd, save and exit.

`rmarkdown::draft("report/HI_report.Rmd",template="state_report",package="report.generation")`

4. Edit the .Rmd. In this case, report/HI_report.Rmd.

* Replace "[STATE POSTAL CODE  HERE]" with "HI".
* Find the line listed below and replace "../.." with the path from the .Rmd to the spatial repo folder. In this case, replace with "../.." with  ".."

`knitr::opts_knit$set(root.dir = "../..") ##Assumes we are in a subdirectory of notebooks`

5. Write the render line into compile_Rmd.R. (compile_Rmd.R is later used by fancy automation.)

`echo 'rmarkdown::render("report/HI_report.Rmd")' >compile_Rmd.R`

6. Build and run.

`make`

Tada! The data that you are looking for is in csv's in the folders `model_output` and `hospitalization`.

The report you are looking for is in report/HI_report.html. View with your new browser.

# Exit the Docker container

To exit without stopping the container so you can attach later, type `Ctrl-p; Ctrl-q`.

Otherwise, exit and remove the container with `Ctrl-c`.