## API post fields

|Veld|Gebruikt als|Niet gebruikt|
|:--|:--|:--|
|no|`id`|  |
|resto|`thread`|  |
|sticky|`thread.is_sticky`||
|closed|`thread.is_closed`||
|archived||Nee|
|archived_on||Nee|
|now||Nee, overlapt met time|
|time|`timestamp`||
|name|`author`||
|trip||Nee|
|id||Nee|
|capcode||Nee|
|country||Nee|
|country_name||Nee|
|sub||Nee|
|com|`body`||
|tim|Deel van `image_4chan`||
|filename|`image_file`||
|ext|Deel van `image_4chan` en `image_file`||
|fsize|`image_filesize`||
|md5|`image_md5`||
|w|Deel van `image_dimensions`||
|h|Deel van `image_dimensions`||
|tn_w|Deel van `image_dimensions`||
|tn_h|Deel van `image_dimensions`||
|filedeleted||Nee|
|spoiler||Nee|
|custom_spoiler||Nee|
|omitted_posts||Nee|
|omitted_images||Nee|
|replies|`thread.num_replies`||
|images|`thread.num_images`||
|bumplimit|`thread.limit_bump`||
|imagelimit|`thread.limit_image`||
|capcode_replies||Nee|
|last_modified|`thread.timestamp_modified`||
|tag||Nee|
|semantic_url|`thread.semantic_url`||
|since4pass||Nee|
|unique_ips|`thread.num_unique_ips`||