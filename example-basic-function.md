`-- For function code use any number of 4 DIGITS starting with '9'. It is reserved for you!!!!`<br>
-- FUNCTION CODE: 9280 <br>
<br>
CREATE OR REPLACE FUNCTION "ud_sample".user_fct_mybasicfunction(p_data json) RETURNS json AS<br>
$BODY$<br>
<br>

`-- Here you can define the example call for your function. Very usefull to debug and to maintenance the code`<br>
/*EXAMPLE
SELECT user_fct_mybasicfunction($${<br>
    "client":{},<br>
    "form":{},<br>
    "feature":{},<br>
    "data":{ "parameters":{"arcId":"2001"}}}$$)::text<br>
*/<br>
<br>
DECLARE<br>
<br>
`--Definition of all the variables used in the function`<br>
v_arc_id text;`-- We recomend to use v_* to define all variables to prevent conflicts with columnnames and tablenames`<br>
<br>
BEGIN<br>
<br>
`-- Search path - definition of schema in which the function will execute all the processes`<br>
SET search_path = "ud_sample", public;<br>
<br>
`-- Getting input data from the input json`<br>
v_arc_id := ((p_data ->>'data')::json->>'parameters')::json->>'arcId';<br>
<br>
`--Computing process`<br>
UPDATE arc SET the_geom = St_Reverse (the_geom) WHERE arc_id = v_arc_id;<br>
<br>
`--Return - create return`<br>
RETURN ('{"status":"Accepted", "message":{"level":1, "text":"Analysis done successfully"}'||<br>
	',"body":{"form":{}'||<br>
		',"data":{}}'||<br>
	 '}')::json;<br>
<br>
END;<br>
$BODY$<br>
LANGUAGE plpgsql VOLATILE<br>
COST 100;<br>