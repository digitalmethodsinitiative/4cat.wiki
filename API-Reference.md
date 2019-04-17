```
This page is obsolete; refer to the auto-generated API documentation for 
up-to-date information on the 4CAT API. This is available via 
[4cat-host]/api.
```


# 4CAT API

## 4CAT endpoints
All 4CAT API endpoints are formatted as JSON and contain the following items:

|Key|Value|
|---|-----|
|`status`|Numeric identifier indicating whether the API request was successful. `200` on success.
|`items`|API response.

#### `/api/status.json`

|Item|Value|
|----|-----|
|`backend`|`live`: Boolean, is the backend up and running?<br>`queued`: Number of jobs queued, with a `type -> amount` style mapping. Always contains a `total` element containing the total number of queued jobs.
|`frontend`|`live`: Boolean, is the frontend up and running?

## 4chan API emulation endpoints
4CAT supports all of the endpoints exposed by the [official 4chan API](https://github.com/4chan/4chan-API). Below is a list of endpoints and their availability. Please refer to 4chan's documentation for information on the response's format. Endpoint URLs are identical between 4CAT and 4chan: in other words, `http://a.4cdn.org/pol/catalog.json` becomes `http://[4cat-website]/api/pol/catalog.json`.

There is a rate limit of one request per second for 4chan API requests. You can set specific requester host names to be exempt from this limit in `config.py`.

|4chan endpoint|4CAT endpoint|
|--------------|-------------|
|`/<board>/thread/<thread>.json`|✅|
|`/<board>/<page>.json`|✅|
|`/<board>/catalog.json`|✅|
|`/<board>/threads.json`|✅|
|`/<board>/archive.json`|✅|
|`/boards.json`|✅ (Only the `board` key is available for each board) |