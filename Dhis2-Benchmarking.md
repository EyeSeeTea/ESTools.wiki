# Setup

- JMeter: http://jmeter.apache.org/download_jmeter.cgi
- PerfMon: https://jmeter-plugins.org/wiki/PerfMon/
- ServerAgent: https://github.com/undera/perfmon-agent/blob/master/README.md
- Command-Line Graph Plotting Tool: https://jmeter-plugins.org/?search=jpgc-cmd

Install ServerAgent in the machine hosting the DHIS2 server and create a link between the testing machine and the server through SSH:

```
$ ssh -L 4444:localhost:4444 DHIS2_SERVER
```

Install server agent scripts in DHIS2 server (/usr/local/bin):

https://github.com/EyeSeeTea/ESTools/tree/feature/dhis2-benchmarking/DHIS2/benchmarking/jmeter/server-agent-scripts

# Run tests

https://github.com/EyeSeeTea/ESTools/tree/feature/dhis2-benchmarking/DHIS2/benchmarking/jmeter

Example for instance _android-current- in _play.dhis2.org_ with N (1,2,5,10,25,50,100) users:

```
$ bash run-jmeter-test.sh android-current "1,2,5,10,25,50,100" dhis2-android-dashboard/dhis2-android-dashboard.jmx protocol=https,host=play.dhis2.org,path_prefix=android-current,port=443,rampup_period=0,loop_count=1
```

# Results

## Dhis2AndroidDashboard

- InitialSyncController: Start up of the Android app.
- UsageController: Get report table, add interpretation, add dashboard, add two items to new dashboard

(see jmx file for more details):

Results for instance _previous2_. Format is `ActionName(USERS): mean elapsed by user: TIME`:

```
  InitialSyncController (1) - mean elapsed by user: 87723 ms
  UsageController (1) - mean elapsed by user: 74162 ms
  InitialSyncController (2) - mean elapsed by user: 86487 ms
  UsageController (2) - mean elapsed by user: 75049 ms
  InitialSyncController (5) - mean elapsed by user: 125181 ms
  UsageController (5) - mean elapsed by user: 102003 ms
  InitialSyncController (10) - mean elapsed by user: 249986 ms
  UsageController (10) - mean elapsed by user: 196597 ms
  InitialSyncController (25) - mean elapsed by user: 587918 ms
  UsageController (25) - mean elapsed by user: 510058 ms
[ server hangs for 50 ]
```

Results for instance _previous1_:

```
  InitialSyncController (1) - mean elapsed by user: 92526 ms
  UsageController (1) - mean elapsed by user: 69782 ms
  InitialSyncController (2) - mean elapsed by user: 86517 ms
  UsageController (2) - mean elapsed by user: 74025 ms
  InitialSyncController (5) - mean elapsed by user: 151972 ms
  UsageController (5) - mean elapsed by user: 126403 ms
  InitialSyncController (10) - mean elapsed by user: 267942 ms
  UsageController (10) - mean elapsed by user: 230014 ms
  InitialSyncController (25) - mean elapsed by user: 593057 ms
  UsageController (25) - mean elapsed by user: 582602 ms
[ server hangs for 50 ]
```

Results for instance _current_:

```
  InitialSyncController (1) - mean elapsed by user: 68915 ms
  UsageController (1) - mean elapsed by user: 65892 ms
  InitialSyncController (2) - mean elapsed by user: 76941 ms
  UsageController (2) - mean elapsed by user: 59415 ms
  InitialSyncController (5) - mean elapsed by user: 134961 ms
  UsageController (5) - mean elapsed by user: 101856 ms
  InitialSyncController (10) - mean elapsed by user: 266411 ms
  UsageController (10) - mean elapsed by user: 196688 ms
  InitialSyncController (25) - mean elapsed by user: 662075 ms
  UsageController (25) - mean elapsed by user: 513200 ms
[ server hangs for 50 ]
```

Performance results are very similar across different versions.