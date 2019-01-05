**Configuration in JSON-Object**
```json
{
	"cats": [
		{
			"name": "Balu",
			"uid": 213546,
			"lastfeedingtime": "2019-01-18T16:00:13Z",
			"extra_amount_size": "M",
			"extra_amount_number": 3,
                        "extra_amount_count": 0,
			"extra_delay": 60,
                        "created": 0
		}
	],
	"feedingtimes": {
		"time_1": [9,30],
		"time_2": [13,0],
		"time_3": [19,30],
		"time_4": [22,0],
		"time_amount_size": "M"
	},
	"statistics": {
		"configured": true,
		"startdate": "2019-01-18T16:00:13Z",
		"last_savedate": "2019-01-18T16:00:13Z",
		"total_amount_number": [150,80]
	}
}
```

**Configuration in ESP32 flashmemory**
```json
# Feedingtimes
"time_1_h": 9,
"time_1_m": 15,
"time_2_h": 13,
"time_2_m": 00,
"time_3_h": 19,
"time_3_m": 30,
"time_4_h": 22,
"time_4_m": 00,
"time_amount_size": "M"

# Cats
"c1_name": "Balu"
"c1_uid": 21654
"c1_lastfeedingtime": "2019-01-18T16:00:13Z"
"c1_extra_amount_size": "M"
"c1_extra_amount_number": 3 
"c1_extra_amount_count": 0,
"c1_extra_delay": 60
"c1_created": 0

# Statistics
"startdate": "2019-01-18T16:00:13Z"
"last_savedate": "2019-01-18T16:00:13Z"
"lastfeedingtime": "2019-01-18T16:00:13Z"
"total_amount_time": 150
"total_amount_extra": 80
"cnosh_configuration": false
```