#### <a name="#top">List of Tasks with Step by Step Instructions</a>

<a href="#1">Install the Network Tap</a>

<a href="#2">Logon to bluerange0 Elasticsearch/Kibana</a>

<a href="#3">Check indexes</a>

<a href="#4">Test Json Script (for searches, etc.)</a>

<a href="#5">Check Index sizes</a>

<a href="#6">View the Dashboard</a>

<a href="#7">Watcher Configuration steps</a>

<a href="#8">Execute a watcher automatically</a>

<a href="#9">Execute a watcher manually</a>

<a href="#10">Edit a watcher</a>

<a href="#11">Delete a watcher</a>

<a href="#12">Check Alarms</a>

<a href="#13">SSH into the Safehouse AP</a>

<a href="#14">access Safehouse AP through Web Interface</a>

<A HREF="#15">Useful Linux Terminal Commands</a>
<br><br></br>

<a name="1">__Install the Network Tap:__</a>

1. Plug Internet cable into port A.

2. Plug Access Point or Switch cable into port B.  

    __NOTE:__ Network Tap MUST be connected before the Access Point in order to intercept all incoming traffic.

3. Run an ethernet cable from port C directly to the laptop.

<a href="#top">back to top</a>

<br><br>

<a name="2">__Logon to Elasticsearch/Kibana:__</a>

1. Open the Chrome browser (works best in this browser).

2. Type in the URL address for Elasticsearch.

      For example: https://kibana.bluerange0.devwerx.org:20443/

3. Enter account name

4. Enter password

<a href="#top">back to top</a>

<br><br>

<a name="3">__Check indexes:__</a>  

1. Click the Discover option (left side menu).

2. Select desired index from the drop-down menu.

3. Select the time-period:

    a. Click the clock icon in the upper right-hand corner. Choose one of the following options:

      - Quick tab - Select one of the time ranges from the list.

      - Relative tab - input the desired time range.

      - Absolute tab - input the desired time range.

<a href="#top">back to top</a>

<br><br>

<a name="4">__Test Json Script (for searches, etc.):__</a>

1. Click the Dev Tools option (left side menu).

2. Enter code into Console.

3. View results in right panel.

<a href="#top">back to top</a>

<br><br>

<a name="5">__Check Index sizes:__</a>

1. Click the Monitoring option (left side menu).

2. Click on Indices.

3. Scroll through list to see data on the indexes.

<a href="#top">back to top</a>

<br><br>

<a name="6">__View the Dashboard:__</a>

1. Click the Dashboard option (left side menu).

2. Navigate through the entries.

<a href="#top">back to top</a>

<br><br>

<a name="7">__Watcher Configuration steps:__</a>

1. Click the Sentinl  option (left side menu).

2. Click on the New tab (top row).

3. Click on + Watcher (upper left).

4. In the General tab:

  <img src='images/Watcher tab General.png' ALIGN="left"/>
  <br><br><br><br>

  &nbsp; &nbsp; &nbsp; a. Go to the Title box. Type in the name of the watcher.

  &nbsp; &nbsp; &nbsp; b. Go to the Schedule box. Type in the schedule (e.g. every 5 seconds). This will tell the &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; watcher how often to run.

5. In the Input tab:

  <img src='images/Watcher tab Input.png' ALIGN="left"/>
  <br><br><br><br>
  &nbsp; &nbsp; &nbsp; a. Go to the Title box. Type in the name of the input section of the script (or alternatively select &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; one that was already created from the drop down menu).

  &nbsp; &nbsp; &nbsp; b. Go to the Body box. If writing a new script, put the Input code here.

6. In the Condition tab:

  <img src='images/Watcher tab Condition.png' ALIGN="left"/>
  <br><br><br><br>
  &nbsp; &nbsp; &nbsp; a. Go to the Title box. Type in the name of the condition section of the script (or alternatively &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; select one that was already created from the drop-down menu).

  &nbsp; &nbsp; &nbsp; b. Go to the Body box. If writing a new script, put the Condition code here.

7. In the Transform tab:

  <img src='images/Watcher tab Transform.png' ALIGN="left"/>
  <br><br><br><br>
  &nbsp; &nbsp; &nbsp; a. Go to the Title box. Type in the name of the transform section of the script (or alternatively &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; select one that was already created from the drop-down menu).

  &nbsp; &nbsp; &nbsp; b. Go to the Body box. If writing a new script, put the Transform code here.

8. In the Actions tab:

 <img src='images/Watcher tab Actions.png' ALIGN="left"/>
 <br><br><br><br>
  &nbsp; &nbsp; &nbsp; a. Click the > in the email_admin box (right side of the box). Scroll down and click the delete &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; button. Click yes in the pop-up window.

  &nbsp; &nbsp; &nbsp; b. Expand the Add action drop down menu. Select webhook.

  &nbsp; &nbsp; &nbsp; c. Click the > in the New webhook action box (right side of the box).  

  &nbsp; &nbsp; &nbsp; d. Check the alarm box.

  &nbsp; &nbsp; &nbsp; e. Check the save payload box ONLY if you want the watcher to save the payload (packet &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; information such as IP addresses, etc.)

  &nbsp; &nbsp; &nbsp; f. Customize the title.

  &nbsp; &nbsp; &nbsp; g. Select POST from the Method drop down menu.

  &nbsp; &nbsp; &nbsp; h. Input the Host's IP address.

  &nbsp; &nbsp; &nbsp; i. Input the port number.

  &nbsp; &nbsp; &nbsp; j. Input the path (/).

  &nbsp; &nbsp; &nbsp; k. Input:  
```JavaScript
    {
      "message": "Found {{payload.hits.total}} Events", "payload": "{{payload.hits.total}}"
    }
```
  &nbsp; &nbsp; &nbsp; l. Input:
```JavaScript
    {
      "Content-Type": "application/json"
    }
```
  &nbsp; &nbsp; &nbsp; m. Click Save in the upper right-hand corner of screen.

9. Select the Raw tab to see the entire script at once.  

  <img src='images/Watcher tab Raw.png' ALIGN="left"/>
  <br><br><br><br>
  &nbsp; &nbsp; &nbsp; a. The script can be viewed in its entirety from this tab. Although it is possible to edit the script &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; from here, it is more preferable to use the tabs as described in steps 4 through 8.
  <br><br>

<a href="#top">back to top</a>

<br><br>

<a name="8">__Execute a watcher automatically:__</a>


1. Click the Sentinl  option (left side menu).

2. Go to the Watchers tab.

  <img src='images/Sentinl bar Watcher.png' ALIGN="left"/>
  <br><br><br>

3. Enable the watcher by moving the slider button (under ACTIONS) to the right. The watcher will now automatically execute as scheduled in the script.  

  <img src='images/watcher tool bar 4.png' width= 25% height=25% ALIGN="left"/>
  <br><br>

4. Moving the slider to the left will disable the watcher.

  <img src='images/watcher tool bar off.png' width= 25% height=25% ALIGN="left"/>
  <br><br>

<a href="#top">back to top</a>

<br><br>

<a name="9">__Execute a watcher manually:__</a>

1. Click the Sentinl  option (left side menu).

2. Go to the Watchers tab.

  <img src='images/Sentinl bar Watcher.png' ALIGN="left"/>
  <br><br><br>

3. Click the circle (under ACTIONS).  

  <img src='images/watcher tool bar 2.png' width= 25% height=25% ALIGN="left"/>
  <br><br>

4. The watcher will execute immediately one time.

<a href="#top">back to top</a>

<br><br>

<a name="10">__Edit a watcher:__</a>

1. Click the __Sentinl__  option (left side menu).

2. Go to the __Watchers__ tab.

  <img src='images/Sentinl bar Watcher.png' ALIGN="left"/>
  <br><br><br>

3. Click the three dots (under ACTIONS).

  <img src='images/watcher tool bar 1.png' width= 25% height=25% ALIGN="left"/>
  <br><br>

4. Edit the script (see __Watcher Configuration Steps__).
<br><br>

<a href="#top">back to top</a>

<br><br>

<a name="11">__Delete a watcher:__</a>

1. Click the Sentinl option (left side menu).

2. Go to the Watchers tab.

  <img src='images/Sentinl bar Watcher.png' ALIGN="left"/>
  <br><br><br>

3. Click the trashcan (under ACTIONS). WARNING: This will permanently delete the watcher.

   <img src='images/watcher tool bar 3.png' width= 25% height=25% ALIGN="left" width= 25% height=25%/>
<br><br>

<a href="#top">back to top</a>

<br><br>

<a name="12">__Check Alarms:__</a>

1. Click the Sentinl  option (left side menu).

2. Go to the ALARMS tab.

    <img src='images/Alarm List.jpg' ALIGN="left"/>
    <br><br><br><br>

    a. Select an alarm from the list.

    b. Click the three dots to view the information and/or payload.

      <img src='images/alarm tool bar - dots.png' width= 25% height=25% ALIGN="left"/>
      <br><br><br>

    c. Click the trashcan to delete the alarm.  

      <img src='images/alarm tool bar - trash.png' width= 25% height=25% ALIGN="left"/>
      <br><br><br>

    NOTE: List will be empty if there are no alarms during the selected time-period.

    <img src='images/No Alarms.png' ALIGN="left"/>
    <br><br><br>
    <br><br><br><br><br>
3. Change the time-period:

    a. Click the clock icon/time-period in the upper right-hand corner.     

    <img src='images/No Alarms.png' ALIGN="left"/>  
    <br><br><br>
    <br><br><br><br><br>
    b. Choose one of the following options:

      - Quick tab - Select one of the time ranges from the list.
        <img src='images/Time Range Quick.png' ALIGN="left"/>
        <br><br><br><br><br><br><br><br><br><br>

      - Relative tab - input the desired time range.

        <img src='images/Time Range Relative.png' ALIGN="left"/>
        <br><br><br><br><br><br>

      - Absolute tab - input the desired time range.

        <img src='images/Time Range Absolute.png' ALIGN="left"/>

        <br><br><br><br><br><br>

  <a href="#top">back to top</a>

  <br><br>

<a name="13">__SSH into the Safehouse AP__</a>

1. Open terminal window (keyboard shortcut: command t).

2. Enter "ssh" followed by the username@IPaddress

      For example:

      ssh jsmith@192.168.0.2

3. Enter password.

4. Type the desired submenu (left column) to navigate through the options.

<a href="#top">back to top</a>

<br><br>

<a name="14">__Access Safehouse AP through Web interface__</a>

1. Open a browser window.

2. Type the Safehouse AP's IP address into the address bar.

3. Enter username.

4. Enter password.

5. Navigate through the menus (left hand side).

<a href="#top">back to top</a>

<br><br>

<a name="15">__Useful Linux terminal commands__</a>

1. Open a terminal window (keyboard shortcut: command t).

2. Type the following command to show all running docker processes:

    <img src='images/docker ps -a.png' ALIGN="left"/>
    <br><br>

3. Type the following to shut down the laptop:

  <img src='images/shutdown -r.png' ALIGN="left"/>
  <br><br>

<a href="#top">back to top</a>

<br><br>
