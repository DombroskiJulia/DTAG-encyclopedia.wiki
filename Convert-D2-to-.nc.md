If you want to convert 'prh' files that you have already made for DTAG-2 deployments into the new
.nc format, it is really easy to do with the following steps. It may be quickest to combine these steps
into a script for each field season then you just need to change the depid and re-run it for each
deployment from that season.

`depid = 'pw04_297f' % pick the deployment you want to process`

From here on, everything is automatic (once you have edited a few things!):

`[c,tagon,s,ttype,f,tagid]=tagcue(0,depid) ; % get some information on the deployment`

`loadprh(depid) ; % pick the PRH file you want, if there are multiple versions`

Make the metadata (replace xx with the initials of the data owner, making sure that they are listed in
researchers.csv):

`info = make_info(depid,'D2',depid(1:2),'xx');`

Edit the fields below so that they reflect the deployment method and location etc:

`info.dephist_deploy_method = 'suction cup';`

`info.dephist_deploy_locality = 'Tenerife, Canary Is';`

Add some more fields to info saying where the data came from:

`info.dtype_source = sprintf('%sprh%d',depid,fs) ; % indicate the file that the data came from`

`info.dtype_nfiles = 1;`

`info.dtype_format = 'mat';`

`info.device_serial = num2str(tagid);`

`info.dephist_device_datetime_start = datestr(tagon,info.dephist_device_regset);`

`info.dephist_deploy_datetime_start = datestr(tagon,info.dephist_device_regset);`

Convert the data matrices into sensor structures:

`P = sens_struct(p,fs,depid,'pres');`

`A = sens_struct(9.81*Aw,fs,depid,'acc'); % note 9.81* to convert from g's to m/s2 `

`M = sens_struct(Mw,fs,depid,'mag');`

Indicate in the metadata that the accelerometer and magnetometer data are in the animal frame:

`A.frame = 'animal';`

`M.frame = 'animal';`

Save the data and metadata to a .nc file:

`ncname = sprintf('%ssens%d',depid,fs) ; % make a name for the .nc file`

`save_nc(ncname,info,P,A,M); % save the data`
