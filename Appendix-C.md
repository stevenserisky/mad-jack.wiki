## Safehouse AP: connected devices
    ```JavaScript
    {
    "search": {
      "request": {
        "index": [
          "<logstash-{now/d}>"
        ],
        "body": {
          "sort": [
            {
              "@timestamp": {
                "order": "desc"
              }
            }
          ],
          "query": {
            "bool": {
              "must": [
                {
                  "term": {
                    "host": "192.168.0.21"
                  }
                },
                {
                  "match": {
                    "message": "WPA"
                  }
                },
                {
                  "query_string": {
                    "query": "message:\"10:f1:f2:85:90:63\" OR message:\"b4:f1:da:eb:51:2f\" OR message:\"b4:f1:da:ec:99:10\""
                  }
                }
              ],
              "filter": [
                {
                  "range": {
                    "@timestamp": {
                      "gte": "now-15s",
                      "lt": "now"
                    }
                  }
                }
              ]
            }
          }
        }
      }
    }
    }
    ```
