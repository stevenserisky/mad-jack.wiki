__Install the Network Tap:__

1. Plug Internet cable into port A.

2. Plug Access Point or Switch cable into port B.

    __NOTE:__ Network Tap MUST be connected before the Access Point in order to intercept all incoming traffic.

3. Run an ethernet cable from port C directly to the laptop.


__Logon to Elasticsearch/Kibana:__

1. Open the Chrome browser (works best in this browser).

2. Type in the URL address for Elasticsearch.

      For example: https://kibana.bluerange0.devwerx.org:20443/

3. Enter account name

4. Enter password

__Check indexes:__

1. Click the Discover option (left side menu).

2. Select desired index from the drop-down menu.

3. Select the time-period:

      a. Click the clock icon in the upper right-hand corner. Choose one of the following options:

          i. Quick tab - Select one of the time ranges from the list.

          ii. Relative tab - input the desired time range.

          iii. Absolute tab - input the desired time range.


__Test Json Script (for searches, etc.):__

1. Click the Dev Tools option (left side menu).

2. Enter code into Console.

3. View results in right panel.


__Check Index sizes:__

1. Click the Monitoring option (left side menu).

2. Click on Indices.

3. Scroll through list to see data on the indexes.


__View the Dashboard:__

1. Click the Dashboard option (left side menu).

2. Navigate through the entries.


__Watcher Configuration steps:__

1. Click the Sentinl  option (left side menu).

2. Click on the New tab (top row).

3. Click on + Watcher (upper left).

4. In the General tab:

<img src='images/Watcher tab General.png' width= 25% height=25% ALIGN="left"/>
