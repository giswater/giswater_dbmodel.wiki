## Description:
Identifies each gully of the drainage system.
## Fields:

| Column name | Data type | Description | 
|:---:|:---:|:---:|
gully_id |character varying(16) |Id of gully ||
  isepa |boolean| If true gully is exported to hydraulic model ||
  efficiency | double precision | Gully efficiency in runoff control| |   
  y0 | double precision |Water depth at start of simulation | |   
  ysur | double precision | Maximum additional head above ground elevation that manhole junction can sustain under surcharge conditions| |   
  custom_n | double precision | Customized manning coefficient (this value overwrites manning’s value defined for material)| |   
  custom_length | double precision | Customized length of the connection between gully and conduit| |   
  q0 | double precision |Flow in the connection between gully and the network at start of simulation | |   
  qmax | double precision| Maximum flow allowed in the connection between gully and the network| |   
  flap | character varying(3)|YES if gully has a flap valve that prevents back flow, NO otherwise. | |   

