|**Macro**|**Adkernel**|**Mars**|**SmartRTB**|**Smartyads**|**Vertoz**|**AOL**|**Bidswitch**|**Google**|**Xapads**|**Pixfuture**|**Bizzclick**|**Stroeer**|**Bidsxchange**|**Adthink**|**Between**|
|-----------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|
|**{BID_ID}**|+	|+	|+	|+	|+	|+	|+	|+	|+|	?|	+|	+	|+|	+|+|
|**{RANDOM}**|+	|+	|+	|+	|+	|+	|+	|+	|+|	?|	+|	+	|+|	+|+|
|**{PUB_ID}**|+	|+	|+	|+	|+	|+	|+	|+	|+|	?|	+|	+	|+|	+|+|
|**{DOMAIN}**|+	|+	|+	|+	|+	|+	|+	|+	|+|	?|	+	|+	|+|	+|+|
|**{APP_ID}**|?	|+	|+	|?	|?	|+	|?	|No	|?|	?	|?|	?	|?	|?|+|
|**{SITE_ID}**|+	|+|	+|	+	|+	|+|	+	|+|	+|	?|	+|	+	|No|	+|+|
|**{SSP}**|No	|No	|+	|+|	No	|No	|+|	No	|No	|?|	+	|No|	No|	+|No|
|**{DEVICE_MODEL}**|?	|+	|TBD|	?|	?	|+	|?	|+|	?|	?	|?|	?	|?	|?|+|
|**{DEVICE_CARRIER}**|+	|+	|+|	+	|+	|+|	?	|+|	+|	?	|+|	No	|+	|+|No|
|**{IP_HASH}**|+|	+|	+|	+	|+	|+|	+|	+|	+	|?|	+|	+|	+	|+|+|
|**{UA_HASH}**|+|	+|	+|	+|	+|	+	|+	|+	|+|	?|	+	|+|	+|	+|+|
|**{APP_NAME}**|?	|+	|TBD|	?|	?	|+|	?	|+|	?|	?	|?	|?	|?	|?|+|
|**{APP_BUNDLE}**|?	|+	|+|	?	|?|	+	|?	|+|	?|	?|	?	|?|	?|	?|+|
|**{APP_STOREURL}**|?|	+	|TBD	|?|	?|	+	|?	|No	|?	|?	|?	|?	|?	|?|No|
|**{APP_VERSION}**|?	|+	|TBD|	?|	?|	No|	?	|No|	?	|?|	?|	?|	?|	?|No|
|**{LAT}**|+|	+	|TBD|	+|	?	|+	|?	|+|	?	|?|	?|	?	|?|	?|+|
|**{LONG}**|+	|+|	TBD|	+	|?	|+	|?	|+	|?	|?	|?	|?	|?|	?|+|
|**{VIDEO_W}**|?|	?|	?	|?	|?	|?|	?	|?	|?|	?	|?|	?	|?	|?|?|
|**{VIDEO_H}**|?|	?	|?	|?	|?	|?|	?|	?	|?|	?	|?|	?|	?|	?|?|
|**{DNT}**|?	|?	|?	|?	|?	|?|	?	|?|	?	|?|	?	|?|	?|	?|No|
|**{NETWORK}**|+	|+	|+	|+	|+	|+	|+	|+	|+|	?|	+|	+	|+|	+|+|	
|**{BIDFLOOR}**|+	|+	|+	|+	|+	|+	|+	|+	|+|	?|	+|	+	|+|	+|+|	

**+** - the network passes the needed information in the bid request, so the macro will be replaced to the actual value;  
**?** - it's not clear if the network passes the needed information in the bid request or not;  
**No** - the network does not pass the needed information in the bid request, so the macro will be replaced by the empty string;  
**TBD** - information will be updated to either "+" or "No" states.