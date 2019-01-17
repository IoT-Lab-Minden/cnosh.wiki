**Configuration in JSON-Object**
```json
{
    "cats": {
        "c1_name": "Balu",
        "c1_uid": "0",
        "c1_lastfeedingtime": "2019-01-18T16:00:13Z",
        "c1_extra_amount_size": "1",
        "c1_extra_amount_number": "3",
        "c1_extra_amount_count": "0",
        "c1_extra_delay": "60",
        "c1_created": "1",
        "c2_name": "Lisa",
        "c2_uid": "654321",
        "c2_lastfeedingtime": "2019-01-18T16:00:13Z",
        "c2_extra_amount_size": "2",
        "c2_extra_amount_number": "2",
        "c2_extra_amount_count": "0",
        "c2_extra_delay": "30",
        "c2_created": "1",
        "c3_name": "",
        "c3_uid": "0",
        "c3_lastfeedingtime": "",
        "c3_extra_amount_size": "0",
        "c3_extra_amount_number": "0",
        "c3_extra_amount_count": "0",
        "c3_extra_delay": "0",
        "c3_created": "0"
    },
    "feedingtimes": {
        "time_1_h": "9",
        "time_1_m": "15",
        "time_2_h": "13",
        "time_2_m": "0",
        "time_3_h": "19",
        "time_3_m": "30",
        "time_4_h": "22",
        "time_4_m": "0",
        "time_amount_size": "2"
    },
    "statistics": {
        "startdate": "2019-01-18T16:00:13Z",
        "last_savedate": "2019-01-18T16:00:13Z",
        "lastfeedingtime": "2019-01-18T16:00:13Z",
        "total_amount_time": "150",
        "total_amount_extra": "80",
        "cnosh_configuration": "0"
    }
}
```

**Configuration in ESP32 flashmemory**
```json
# Feedingtimes
"time_1_h": "9"
"time_1_m": "00"
"time_2_h": "12"
"time_2_m": "00"
"time_3_h": "15"
"time_3_m": "00"
"time_4_h": "19"
"time_4_m": "00"
"time_amount_size": "1"

# Cats
"c1_name": "Balu"
"c1_uid": "120-130-12-69"
"c1_lastfeedingtime": "2019-01-18T16:00:13Z"
"c1_extra_amount_size": "2"
"c1_extra_amount_number": "3" 
"c1_extra_amount_count": ""
"c1_extra_delay": "60"
"c1_created": "1"
"c2_name": ""
"c2_uid": ""
"c2_lastfeedingtime": ""
"c2_extra_amount_size": "1"
"c2_extra_amount_number": "0" 
"c2_extra_amount_count": "0"
"c2_extra_delay": "30"
"c2_created": "0"
...

# Statistics
"startdate": "2019-01-18T16:00:13Z"
"last_savedate": "2019-01-18T16:00:13Z"
"lastfeedingtime": "2019-01-18T16:00:13Z"
"total_amount_time": "150"
"total_amount_extra": "80"
"cnosh_configuration": "0"
```