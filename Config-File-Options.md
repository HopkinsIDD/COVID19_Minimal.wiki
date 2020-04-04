This page is under construction.

# Type/Formats

The format of date is <year>-<month>-<day>. Ex) 2020-01-31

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
| modeled_states | optional | string | 
| include_in_report | optional | string |

## `importation`

The `importation` section is optional.

If you wish to include it, here are the options.

## `seeding`


## `interventions`


## `seir`


## `hospitalization`

## `report`

The `report` section is optional.

If you wish to include it, here are the options.