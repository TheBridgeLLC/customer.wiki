You could use the following macros in the bidder's config.

|**Macro**|**Meaning**|**Config fields where the macro is resolved**|
|--------------|------------------------|---------------------------|
|**{RANDOM}**|Random string|impression_tracking_url|
|**{CLICK_URL}**|Click handler|html_content|
|**{CLICK_URL_ESC}**|Escaped click handler|html_content|
|**{PUB_ID}**|Publisher id|html_content|
|**{APP_ID}**|Application id|html_content|
|**{SITE_ID}**|Site id|html_content|
|**{SSP}**|SSP in case of ad exchange (traffic resellers from different SSPs like Bidswitch or SmartRTB)|html_content|