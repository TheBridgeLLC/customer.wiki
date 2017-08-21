You could use the following macros in the bidder's config.

|**Macro**|**Meaning**|**Config fields where the macro is resolved**|**Example**|
|--------------|------------------------|---------------------------|-----------|
|**{RANDOM}**|Random string|impression_tracking_url||
|**{CLICK_URL}**|Click handler|html_content||
|**{CLICK_URL_ESC}**|Escaped click handler|html_content||
|**{PUB_ID}**|Replaced with the '{SSP}_{PUBLISHER_ID}' string|html_content|Pubmatic_123|
|**{APP_ID}**|Application id|html_content||
|**{SITE_ID}**|Site id|html_content||
|**{SSP}**|SSP in case of ad exchange (traffic resellers from different SSPs like Bidswitch or SmartRTB)|html_content||
|**{IP}**|IP|vast_url, html_content||
|**{IP_HASH}**|MD5 hash of the IP|html_content|'19ac6447295f79495d3f49b4e1e0c54d' value for the '66.120.1.1' ip|
|**{UA}**|User Agent|vast_url|Mozilla/5.0 (Windows NT 6.1; WOW64; rv:47.0) Gecko/20100101 Firefox/47.0|
|**{UA_ESC}**|User Agent Escaped string|html_content|Mozilla%2F5.0+%28Windows+NT+6.1%3B+WOW64%3B+rv%3A47.0%29+Gecko%2F20100101+Firefox%2F47.0|
|**{UA_HASH}**|MD5 hash of the User Agent|html_content|'be739c6bf1571a85c9fef3f1ebdcd2df' value for the 'Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/54.0.2840.99 Safari/537.36' user agent|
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