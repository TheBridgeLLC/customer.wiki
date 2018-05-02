You could use the following macros in the bidder's config.

|**Macro**|**Meaning**|**Config fields the macro is resolved in**|**Example**|
|--------------|------------------------|---------------------------|-----------|
|**{RANDOM}**|Bid request id. String.|impression_tracking_url, html_content||
|**{CLICK_URL}**|Click handler|html_content||
|**{CLICK_URL_ESC}**|Escaped click handler|html_content||
|**{PUB_ID}**|Replaced with the '{SSP}_{PUBLISHER_ID}' string|html_content, click_url, vast_url|Pubmatic_123|
|**{APP_ID}**|Application id|html_content||
|**{SITE_ID}**|Site id|html_content||
|**{SSP}**|SSP in case of ad exchange (traffic resellers from different SSPs like Bidswitch or SmartRTB)|html_content||
|**{IP}**|IP|vast_url, click_url, html_content||
|**{IP_HASH}**|SHA3-256 hash of the IP|html_content|'ec5e67317f3a18878eafabc931809ec96cab68f628400f4ba798a36db0e672c6' value for the '66.66.66.66' ip|
|**{UA}**|User Agent|vast_url, click_url|Mozilla/5.0 (Windows NT 6.1; WOW64; rv:47.0) Gecko/20100101 Firefox/47.0|
|**{UA_ESC}**|User Agent Escaped string|html_content|Mozilla%2F5.0+%28Windows+NT+6.1%3B+WOW64%3B+rv%3A47.0%29+Gecko%2F20100101+Firefox%2F47.0|
|**{UA_HASH}**|SHA3-256 hash of the User Agent|html_content|'8f8ec4245ba5eed4a5a76523eff0e1ce5be2fbb67ed7439efc5dc83ed47f9f77' value for the 'Dalvik/2.1.0 (Linux; U; Android 5.0.2; SM-G360BT Build/LRX22G)' user agent|
|**{APP_NAME}**|Application name|vast_url, click_url, html_content||
|**{APP_BUNDLE}**|Application bundle|vast_url, click_url, html_content||
|**{APP_STOREURL}**|Application store url|vast_url, click_url, html_content||
|**{APP_VERSION}**|Application version|vast_url, click_url||
|**{IFA}**|Mobile Identifier for Advertising|vast_url, click_url, html_content||
|**{LAT}**|Latitude|vast_url, click_url, html_content||
|**{LONG}**|Longitude|vast_url, click_url, html_content||
|**{VIDEO_W}**|Requested video width|vast_url, click_url||
|**{VIDEO_H}**|Requested video height|vast_url, click_url||
|**{DNT}**|Device "Do Not Track" flag|vast_url, click_url||
|**{DOMAIN}**|Site's domain|html_content||
|**{DEVICE_MODEL}**|Device's model from the device.model field|html_content||
|**{DEVICE_CARRIER}**|Mobile carrier from the device.carrier field|html_content||