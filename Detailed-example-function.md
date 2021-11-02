`-- For function code use any number of 4 DIGITS starting with '9'. It is reserved for you!!!!`<br>
-- FUNCTION CODE: 9280 

CREATE OR REPLACE FUNCTION "SCHEMA_NAME".user_fct_anl_node_duplicated(p_data json) RETURNS json AS <br>
$BODY$ <br>

/*EXAMPLE <br>

SELECT user_fct_anl_node_duplicated($${"client":{"device":4, "infoType":1, "lang":"ES"},<br>
"form":{},"feature":{"tableName":"v_edit_node", "featureType":"NODE", "id":[]}, <br>
"data":{"filterFields":{}, "pageInfo":{}, "selectionMode":"wholeSelection",<br>
"parameters":{"exploitation":"1","nodeTolerance":"3.0", "saveOnDatabase":"true"}}}$$)::text<br>

`-- For fprocess code (fid) use any number of 3 DIGITS starting with '9'.It is reserved for you!!!!`<br>
-- fid: 928 

*/
<br>
DECLARE<br>
`-- Definition of context variables`<br>
v_schemaname text;<br>
v_project_type text;<br>
v_version text;<br>
<br>
`-- Definition of system variables`<br>
v_arc_enable_nodes_update boolean;<br>
<br>
`-- Definition of user variables`<br>
v_arc_insert_endpoint boolean;<br>
<br>
`--Definition of all the variables used in the function`<br>
v_id json;<br>
v_selectionmode text;<br>
v_nodetolerance float;<br>
v_saveondatabase boolean;<br>
v_worklayer text;<br>
v_array text;<br>
v_expl_id integer;<br>
rec_arc record;<br>
rec_node record;<br>
<br>
`--Standard giswater variables used to create return and control exceptional errors`<br>
v_version text;<br>
v_result json;<br>
v_result_info json;<br>
v_result_point json;<br>
v_error_context text;<br>
<br>
BEGIN<br>

`-- Search path - definition of schema in which the function will execute all the processes` <br>
SET search_path = "SCHEMA_NAME", public;<br>
v_schemaname = current_schemas(FALSE);<br> <br>

`-- Select version values` <br>
SELECT giswater INTO v_version FROM sys_version order by 1 desc limit 1; `-- version of currently running giswater schema`<br>
SELECT project_type INTO v_project_type FROM sys_version order by 1 desc limit 1; `-- project type (WS or UD)`<br>
	
`-- Getting from system varibles (more than 90)`<br>
v_arc_enable_nodes_update := (SELECT value FROM config_param_system WHERE parameter = 'edit_arc_enable_nodes_update ');<br>

`-- Getting user variables (more than 190)`<br>
v_arc_insert_endpoint := (SELECT value FROM config_param_user WHERE parameter = 'edit_arc_insert_automatic_endpoint' AND cur_user = current_user);<br>	

`-- Getting input data from the input json - there are two ways of doing it - using '->>' or by json_extract_path_text` <br>
v_id :=  ((p_data ->>'feature')::json->>'id')::json;<br>
v_worklayer := json_extract_path_text (p_data,'feature','tableName')::text;<br>
v_expl_id := json_extract_path_text (p_data,'data','parameters','exploitation')::text;<br>
v_selectionmode :=  ((p_data ->>'data')::json->>'selectionMode')::text;<br>
v_saveondatabase :=  (((p_data ->>'data')::json->>'parameters')::json->>'saveOnDatabase')::boolean;<br>
v_nodetolerance := ((p_data ->>'data')::json->>'parameters')::json->>'nodeTolerance';<br>

`--Convert json array into quoted text array (needed for this specific function)`<br>
select string_agg(quote_literal(a),',') into v_array from json_array_elements_text(v_id) a;<br>
<br>
`Computing process` <br>
<br>
`/* Remove current values present in anl_* table for the current user and current process fid (defined by user on sys_fprocess table) saving data temporary on anl table allows to save the result that later on will be used to create a temporary layer in qgis.*/` <br>
DELETE FROM anl_node WHERE cur_user="current_user"() AND fid=928;<br>
DELETE FROM audit_check_data WHERE cur_user="current_user"() AND fid=928;
<br>
`-- TIP: Also you can use anl_arc table to work with. Is not this case` <br>
DELETE FROM anl_arc WHERE cur_user="current_user"() AND fid=928;<br>
<br>
IF v_selectionmode = 'previousSelection' THEN<br>
&nbsp;&nbsp;&nbsp;&nbsp;EXECUTE 'INSERT INTO anl_node (node_id, nodecat_id, state, node_id_aux, nodecat_id_aux, state_aux, expl_id, fid, the_geom) <br>
&nbsp;&nbsp;&nbsp;&nbsp;SELECT * FROM (<br>
&nbsp;&nbsp;&nbsp;&nbsp;SELECT DISTINCT t1.node_id, t1.nodecat_id, t1.state as state1, t2.node_id, t2.nodecat_id, t2.state as state2,<br> &nbsp;&nbsp;&nbsp;&nbsp;t1.expl_id, 928, t1.the_geom <br>
&nbsp;&nbsp;&nbsp;&nbsp;FROM '||v_worklayer||' AS t1 JOIN '||v_worklayer||' AS t2 ON ST_Dwithin(t1.the_geom, t2.the_geom,('||v_nodetolerance||'))  <br>
&nbsp;&nbsp;&nbsp;&nbsp;WHERE t1.node_id != t2.node_id AND t1.node_id IN ('||v_array||') <br>
&nbsp;&nbsp;&nbsp;&nbsp;ORDER BY t1.node_id ) a <br>
&nbsp;&nbsp;&nbsp;&nbsp;WHERE a.state1 > 0 AND a.state2 > 0';

&nbsp;&nbsp;&nbsp;&nbsp;`--Insert into table audit_checK_data the information that will be shown to the user in the log tab`<br>
&nbsp;&nbsp;&nbsp;&nbsp;INSERT INTO audit_check_data (fid, error_message)<br>
&nbsp;&nbsp;&nbsp;&nbsp;VALUES (928, concat('Looking for nodes duplicated with nodes: ',v_array,'.'));<br>
ELSE<br>
&nbsp;&nbsp;&nbsp;&nbsp;EXECUTE 'INSERT INTO anl_node (node_id, nodecat_id, state, node_id_aux, nodecat_id_aux, state_aux, expl_id, fid, the_geom)<br>
&nbsp;&nbsp;&nbsp;&nbsp;SELECT * FROM (<br>
&nbsp;&nbsp;&nbsp;&nbsp;SELECT DISTINCT t1.node_id, t1.nodecat_id, t1.state as state1, t2.node_id, t2.nodecat_id, t2.state as state2,<br> &nbsp;&nbsp;&nbsp;&nbsp;t1.expl_id, 928, t1.the_geom<br>
&nbsp;&nbsp;&nbsp;&nbsp;FROM '||v_worklayer||' AS t1 JOIN '||v_worklayer||' AS t2 ON ST_Dwithin(t1.the_geom, t2.the_geom,('||v_nodetolerance||')) <br>
&nbsp;&nbsp;&nbsp;&nbsp;WHERE t1.node_id != t2.node_id AND t1.expl_id ='||v_expl_id||' <br>
&nbsp;&nbsp;&nbsp;&nbsp;ORDER BY t1.node_id ) a <br>
&nbsp;&nbsp;&nbsp;&nbsp;WHERE a.state1 > 0 AND a.state2 > 0';

&nbsp;&nbsp;&nbsp;&nbsp;`--Insert into table audit_checK_data the information that will be shown to the user in a log tab`<br>
&nbsp;&nbsp;&nbsp;&nbsp;INSERT INTO audit_check_data (fid, error_message) <br>
&nbsp;&nbsp;&nbsp;&nbsp;VALUES (928, 'Looking for nodes duplicated on entire layer.');<br>
END IF;<br>

`-- Message to user in special case`
IF 'special case' IS TRUE
    SELECT gw_fct_getmessage($${"client":{"device":4, "infoType":1, "lang":"ES"},"feature":{},
    "data":{"message":"3066", "function":"2738","debug_msg":null}}$$);
END IF;


`--Get results from audit_check_data table in order to show information to the user in a log tab`<br>
SELECT array_to_json(array_agg(row_to_json(row))) INTO v_result FROM <br>
(SELECT id, error_message as message FROM audit_check_data WHERE cur_user="current_user"() AND fid=928 <br>
ORDER BY id) row;<br>

`--Coalesce data in order to avoid passing null values to json`<br>
v_result := COALESCE(v_result, '{}'); <br>
v_result_info = concat ('{"geometryType":"", "values":',v_result, '}');<br>
v_result_info := COALESCE(v_result_info, '{}'); <br>

`--Points- get results from anl_node table in order to create a geoJSON to be used on your client`<br>
v_result = null; <br>
SELECT jsonb_agg(features.feature) INTO v_result <br>
FROM ( <br>
SELECT jsonb_build_object( <br>
'type',       'Feature',<br>
'geometry',   ST_AsGeoJSON(the_geom)::jsonb,<br>
'properties', to_jsonb(row) - 'the_geom'<br>
) AS feature FROM <br>
(SELECT id, node_id, nodecat_id, state, node_id_aux,nodecat_id_aux, state_aux, expl_id, descript, fid, the_geom<br>
FROM anl_node WHERE cur_user="current_user"() AND fid=928) row) features;

`--TIP: Same for line geometries, not used in this example, to create a geoJSON to be used on your client`<br>
v_result = null; <br>
SELECT jsonb_agg(features.feature) INTO v_result <br>
FROM ( <br>
SELECT jsonb_build_object( <br>
'type',       'Feature',<br>
'geometry',   ST_AsGeoJSON(the_geom)::jsonb,<br>
'properties', to_jsonb(row) - 'the_geom'<br>
) AS feature FROM <br>
(SELECT id, arc_id, arccat_id, state, arc_id_aux, arccat_id_aux, state_aux, expl_id, descript, fid, the_geom<br>
FROM anl_arc WHERE cur_user="current_user"() AND fid=928) row) features;

`--Coalesce data in order to avoid passing null values to json`<br>
v_result := COALESCE(v_result, '{}'); <br>
v_result_point = concat ('{"geometryType":"Point", "features":',v_result, '}'); <br>
v_result_point := COALESCE(v_result_point, '{}'); <br>

`--In this function user may decide if the values are being kept on anl_* table or not`<br>
IF v_saveondatabase IS FALSE THEN <br>
&nbsp;&nbsp;&nbsp;&nbsp;`--Delete results saved on anl_* table`<br>
&nbsp;&nbsp;&nbsp;&nbsp;DELETE FROM anl_node WHERE cur_user="current_user"() AND fid=928;<br>
ELSE<br>
&nbsp;&nbsp;&nbsp;&nbsp;`--Set selector in order to see results on views v_anl_*`<br>
&nbsp;&nbsp;&nbsp;&nbsp;DELETE FROM selector_audit WHERE fid=928 AND cur_user=current_user;<br>
&nbsp;&nbsp;&nbsp;&nbsp;INSERT INTO selector_audit (fid,cur_user) VALUES (928, current_user);<br>
END IF;<br>

`--Return (3.3 & 3.4) - create return`<br>
RETURN ('{"status":"Accepted", "message":{"level":1, "text":"Analysis done successfully"}, "version":"'||v_version||'"'||<br>
',"body":{"form":{}'|| <br>
',"data":{ "info":'||v_result_info||','||<br>
'"point":'||v_result_point||<br>
'}}'||<br>
'}')::json);<br>


`/*Return (version 3.5) - create return using function gw_fct_json_create_return. First argument is a json with defined keys and values determined by developer or captured from result variables. The second one is the id of a function. Function gw_fct_json_create_return allows to create a temporal layer with the results passed to the function with the symbology defined by the user in config_function */`<br>
RETURN gw_fct_json_create_return(('{"status":"Accepted", "message":{"level":1, "text":"Analysis done successfully"}, "version":"'||v_version||'"'||<br>
',"body":{"form":{}'|| <br>
',"data":{ "info":'||v_result_info||','||<br>
'"point":'||v_result_point||<br>
'}}'||<br>
'}')::json, 9280, null,  null);<br>

`/*Create exception return that is executed if something goes wrong in the execution of the function. Thanks to this execption the process doesn't break, and it gives user information about the function error.*/`<br>
EXCEPTION WHEN OTHERS THEN<br>
GET STACKED DIAGNOSTICS v_error_context = PG_EXCEPTION_CONTEXT;<br>
RETURN ('{"status":"Failed","NOSQLERR":' || to_json(SQLERRM) || ',"SQLSTATE":' || to_json(SQLSTATE) ||',"SQLCONTEXT":' || to_json(v_error_context) || '}')::json;

END;<br>
$BODY$<br>
LANGUAGE plpgsql VOLATILE<br>
COST 100;