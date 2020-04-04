This page is under construction.

# Type/Formats

The format of date is <year>-<month>-<day>. Ex) 2020-01-31
booleans are either "TRUE" or "FALSE"

# Sections

## Global Header

<Insert Example>

These global configuration options (typically) sit at the top of the configuration file.

| Config Item | Required?    | Type/Format | 
|-------------|--------------|-------|
| name        | **required** | string |
| start_date  | **required** | date |
| end_date    | **required** | date |
| nsimulations | **required** | int |
| dt | **required** | float |
| dynfilter_path | optional | path to file |
| report_location_name | optional | string | 

## `spatial_setup`

| Config Item    | Required?    | Type/Format | 
|----------------|--------------|-------|
| base_path      | **required** | string |
| setup_name     | **required** | date |
| geodata        | **required** | date |
| shapefile_name | **required** | path to file |
| shapefile      | **required** | path to file |
| mobility       | **required** | path to file |
| pop nodes      | **required** | string |
| nodenames      | **required** | string |
| census_year    | optional | string |
| modeled_states | optional | list of US postal codes | 
| include_in_report | optional | string |

## `importation`

The `importation` section is optional.

For more information on this section, see the [covidImportation package](https://github.com/HopkinsIDD/covidImportation).

If you wish to include it, here are the options.

| Config Item                   | Required?    | Type/Format | 
|-------------------------------|--------------|-------|
| census_api_key                | **required** | string |
| travel_dispersion             | **required** | |
| maximum_destinations          | **required** | |
| dest_type                     | **required** |  |
| dest_country                  | **required** |  |
| aggregate_to                  | **required** |  |
| cache_work                    | **required** | boolean |
| update_case_data              | **required** | boolean |
| draw_travel_from_distribution | **required** | boolean |
| print_progress                | **required** | boolean |
| travelers_threshold           | **required** | | 
| airport_cluster_distance      | **required** | |
| param_list                    | **required** | See section below |

### `importation::param_list`

| Config Item    | Required?    | Type/Format | 
|----------------|--------------|-------|
| incub_mean_log      | **required** | string |
| incub_sd_log     | **required** | date |
| inf_period_nohosp_mean        | **required** | date |
| inf_period_nohosp_sd | **required** | path to file |
| inf_period_hosp_shape      | **required** | float |
| inf_period_hosp_scale       | **required** | path to file |
| p_report_source      | **required** | string |
| shift_incid_days      | **required** | string |
| delta    | **required** | string |

## `seeding`

There are two different seeding methods: FolderDraw and PoissonDraw.

Folder Draw is required if the importation section is present and requires `folder_path`. Otherwise, put PoissonDraw, which requires `lambda_file`.

| Config Item | Required?                    | Type/Format                   | 
|-------------|------------------------------|-------------------------------|
| method      | **required**                 | "FolderDraw" or "PoissonDraw" |
| folder_path | **required** for FolderDraw  | path to folder                |
| lambda_file | **required** for PoissonDraw | path to file                  |


## `interventions`


## `seir`


## `hospitalization`

## `report`

The `report` section is optional.

If you wish to include it, here are the options.