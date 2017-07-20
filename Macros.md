You could use the following macros in the bidder's config.

|**Macro**|**Meaning**|**Config fields where the macro is resolved**|**Example**|
|--------------|------------------------|---------------------------|-----------|
|**{RANDOM}**|Random string|impression_tracking_url||
|**{CLICK_URL}**|Click handler|html_content||
|**{CLICK_URL_ESC}**|Escaped click handler|html_content||
|**{PUB_ID}**|Publisher id|html_content||
|**{APP_ID}**|Application id|html_content||
|**{SITE_ID}**|Site id|html_content||
|**{SSP}**|SSP in case of ad exchange (traffic resellers from different SSPs like Bidswitch or SmartRTB)|html_content||
|**{IP}**|IP|vast_url, html_content||
|**{UA}**|User Agent|vast_url|Mozilla/5.0 (Windows NT 6.1; WOW64; rv:47.0) Gecko/20100101 Firefox/47.0|
|**{UA_ESC}**|User Agent Escaped string|html_content|Mozilla%2F5.0+%28Windows+NT+6.1%3B+WOW64%3B+rv%3A47.0%29+Gecko%2F20100101+Firefox%2F47.0|
|**{APP_NAME}**|Application name|vast_url||
|**{APP_BUNDLE}**|Application bundle|vast_url||
|**{APP_STOREURL}**|Application store url|vast_url||
|**{APP_VERSION}**|Application version|vast_url||
|**{IFA}**|Mobile Identifier for Advertising|vast_url||
|**{LAT}**|Latitude|vast_url||
|**{LONG}**|Longitude|vast_url||
|**{VIDEO_W}**|Requested video width|vast_url||
|**{VIDEO_H}**|Requested video height|vast_url||
|**{DNT}**|Device "Do Not Track" flag|vast_url||
|**{DOMAIN}**|Site's domain|html_content||