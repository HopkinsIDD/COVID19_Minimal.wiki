This page is under construction.

# Overview

# Type/Formats

* date is <year>-<month>-<day>. Ex) 2020-01-31
* boolean is either "TRUE" or "FALSE"
* probability is a float between 0 and 1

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
| shapefile_name | optional | path to file |
| shapefile      | optional | path to file. Same as shapefile_name? |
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

| Config Item | Required?                    | Type/Format                   | 
|-------------|------------------------------|-------------------------------|
| scenarios   | **required**                 | list of strings               |
| settings    | **required** for FolderDraw  | See section below             |


### `interventions::settings`

Each string in `scenarios` should have a corresponding setting in `settings`.

| Config Item | Required?                    | Type/Format                   | 
|-------------|------------------------------|-------------------------------|
| template    | **required**                 | "ReduceR0" or "Stacked"       |
| period_start_date    | **required**   | date between global `start_date` and `end_date`              |
| period_end_date | **required** | date between global `start_date` and `end_date` |
| value | **required** | See section below |

#### `value` Distributions

| Config Item     | Required?                  | Type/Format          | 
|-----------------|----------------------------|----------------------|
| distribution    | **required**               | "fixed" or "uniform" |
| value           | **required** for "fixed"   | probability          |
| low             | **required** for "uniform" | probability          |
| high            | **required** for "uniform" | probability          |

### Example

```
interventions:
  scenarios:
    - Uncontrolled
    - MD_SocialDistancing
    - SocialDistancing_Testing
  settings:
    Uncontrolled:
      template: ReduceR0
      period_start_date: 2020-03-19
      period_end_date: 2020-05-14   
      value:
        distribution: fixed
        value: 0
    MD_SocialDistancing:
      template: ReduceR0
      period_start_date: 2020-03-19
      period_end_date: 2020-05-14
      value:
        distribution: uniform
        low: .30
        high: .40
    Influenza1918Partial:
      template: ReduceR0
      period_start_date: 2020-03-19
      period_end_date: 2020-05-14
      value:
        distribution: uniform
        low: .44
        high: .65
    TestIsolatePartial:
      template: ReduceR0
      period_start_date: 2020-05-15
      period_end_date: 2020-12-31
      value:
        distribution: uniform
        low: .48
        high: .76
    SocialDistancing_Testing:
      template: Stacked
      scenarios:
        - Influenza1918Partial
        - TestIsolatePartial
```

## `seir`


## `hospitalization`

## `report`

The `report` section is optional.

If you wish to include it, here are the options.