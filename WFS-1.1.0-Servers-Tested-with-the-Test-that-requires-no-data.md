## 2015

Server Name | Passed | Problem | Examples |
--- | --- | --- | --- |
[deegree3-Utah-Demo](http://demo.deegree.org/utah-workspace/services/wfs110?request=GetCapabilities&service=WFS) | PASSED | | |
[OKMAPS](http://okmaps.org/geoserver/wfs?VERSION=1.1.0&REQUEST=GetCapabilities&SERVICE=WFS) | NOT PASSED | 16 failures in total; 15 GET failures; SchematronValidatingParser failed as "DefaultSRS value is not a valid URI (invalid scheme name or URN namespace identifier)"; 12 GetCapabilities tests failed as "ogi:20150506_tornado_event_cap' is not a valid value for 'QName'"; 1 GetCapabilities test failed as "Cannot find the declaration of element 'wfs:WFS_Capabilities'"; 1 DescribeFeatureType test failed as "DescribeFeatureType with missing version parameter does not throw an exception"; 1 GetFeatureTest failed | |
[NSDI](https://nsidc.org/cgi-bin/atlas_south?service=WFS&request=GetCapabilities&version=1.1.0) | NOT PASSED | POST is not supported in general (if POST request is sent no XML is returned); 12 GET failures | |
[geonames](http://services.nationalmap.gov/arcgis/services/WFS/geonames/MapServer/WFSServer?request=GetCapabilities&service=WFS) | NOT PASSED | POST Encoding not implemented | |
[govunits](http://services.nationalmap.gov/arcgis/services/WFS/govunits/MapServer/WFSServer?request=GetCapabilities&service=WFS) | NOT PASSED | POST Encoding not implemented | |
[structures](http://services.nationalmap.gov/arcgis/services/WFS/structures/MapServer/WFSServer?request=GetCapabilities&service=WFS) | NOT PASSED | POST Encoding not implemented | |
[transportation](http://services.nationalmap.gov/arcgis/services/WFS/transportation/MapServer/WFSServer?request=GetCapabilities&service=WFS) | NOT PASSED | POST Encoding not implemented | |
[Geochemical and mineralogical data from soils in the conterminous United States](http://mrdata.usgs.gov/wfs/ds801?request=getcapabilities&service=WFS&version=1.0.0) | NOT PASSED | POST Encoding not implemented | |
[National Geochemical Database: Rock](http://mrdata.usgs.gov/wfs/ngdbrock?request=getcapabilities&service=WFS&version=1.0.0) | NOT PASSED | POST Encoding not implemented | |
[Geologic maps of US states](http://mrdata.usgs.gov/wfs/sgmc?request=getcapabilities&service=WFS&version=1.0.0) | NOT PASSED | POST Encoding not implemented | |
[Geoserver Demo](http://demo.opengeo.org/geoserver/ows?service=wfs&version=1.1.0&request=GetCapabilities) | NOT PASSED | DescribeFeatureType failes: http://demo.opengeo.org/geoserver/wfs?service=WFS&version=1.1.0&request=DescribeFeatureType | |