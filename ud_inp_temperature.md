## Description:
Specifies daily air temperatures, monthly wind speed, and various snowmelt
parameters for the study area.
## Fields:

| Column name | Data type | Description | Domain values |
|:---:|:---:|:---:|:---:|
|id | serial| Id| | |
|temp_type | character varying(60)|Type of temperature, defined on [inp_typevalue](https://github.com/Giswater/giswater_dbmodel/wiki/inp_typevalue) as _inp_typevalue_temp_ |`[ADC IMPERVIOUS, ADC PERVIUOS, FILE, SNOWMELT, TIMESERIES, WINDSPEED FILE, WINDSPEED MONTHLY]` | |
|value | text|Value of temperature | | |