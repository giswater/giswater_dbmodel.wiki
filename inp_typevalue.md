## Description:
Catalog values used on inp tables. Catalog of typevalues for hydraulic model.

## Fields:

| Column name | Data type | Description | Example | 
|:---:|:---:|:---:|:---:|
| typevalue | character varying(50) | Name of typevalue catalog | `inp_value_opti_headloss`||
| id | character varying(30) | Id inserted on database | `D-W`| |
| idval | character varying(100) | Value showed to user|`D-W` || 
| descript | text |Description |`Changes in the data, not in the geometry` |
| addparam | json | Additional parameters| |

List of defined system typevalues:<br>
* inp_iterative_function
* inp_options_dscenario_priority
* inp_options_networkmode
* inp_typevalue_energy
* inp_typevalue_source
* inp_typevalue_valve
* inp_value_ampm
* inp_value_curve
* inp_value_demandtype
* inp_value_mixing
* inp_value_noneall
* inp_value_opti_headloss
* inp_value_opti_hyd
* inp_value_opti_qual
* inp_value_opti_rtc_coef
* inp_value_opti_unbal
* inp_value_opti_units
* inp_value_opti_valvemode
* inp_value_param_energy
* inp_value_pattern_type
* inp_value_patternmethod
* inp_value_reactions
* inp_value_status_pipe
* inp_value_status_pump
* inp_value_status_valve
* inp_value_times
* inp_value_yesno
* inp_value_yesnofull
