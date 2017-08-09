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
$ bash run-jmeter-test.sh "android-previous2,android-previous1,android-current" "1,2,5,10,25,50,100" dhis2-android-dashboard/dhis2-android-dashboard.jmx protocol=https,host=play.dhis2.org,path_prefix=android-current,port=443,rampup_period=0,loop_count=1
```

# Results

## Dhis2AndroidDashboard

- InitialSyncController: Start up of the Android app.
- UsageController: Get report table, add interpretation, add dashboard, add two items to new dashboard

(see jmx file for more details)