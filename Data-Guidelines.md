The Animated Swimmer Plot library accepts [JSON](https://en.wikipedia.org/wiki/JSON) data in the form of an array with one object per record.  The library expects **one record per participant per assessment** plus the required variables specified below.

## Data structure
one record per individual per assessment with the timepoint, value, and order of the assessment

## Data specification
required and optional variables:

| Setting | Default | Data Type | Description | Required? |
|:--------|:--------|:----------|:------------|:---------:|
|`id_var`|_USUBJID_|**character**|unique identifier of individual|**Yes**|
|`timepoint_var`|_ADY_|**numeric**|study day of assessment|**Yes**|
|`censor_timepoint_var`|_CNSRDY_|**character**|study day of censoring or last day on study|**No**|
|`result_var`|_AVALC_|**character**|assessment value|**Yes**|
|`result_order_var`|_AVAL_|**numeric**|assessment order|**Yes**|
|`result_color_var`|_ACOLOR_|**character**|assessment color|**No**|
|`stratum_var`|`<user-defined>`|**character**|stratification variable|**No**|

## Example data
[example dataset](https://github.com/samussiah/animated-swimmer-plot/blob/main/test-page/response-data.csv)