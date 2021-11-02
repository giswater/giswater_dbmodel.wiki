---
## Description:
Configuration of user's parameters. Set individually for each user using config button of Giswater plugin.<br>
List of all parameters is available on table [sys_param_user](https://github.com/Giswater/giswater_dbmodel/wiki/sys_param_user).
## Fields:

| Column name | Data type | Description | Example | 
|:---:|:---:|:---:|:---:|
| parameter | character varying(50) | Parameter name |`edit_disable_statetopocontrol`||
| value| text |Parameter value | `2.00`| |
| cur_user | character varying(30) | User name | `postgres`||