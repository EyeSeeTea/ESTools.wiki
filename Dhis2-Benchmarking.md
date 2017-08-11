## Setup

In the client:

- [JMeter](http://jmeter.apache.org/download_jmeter.cgi).
- [JMeter Plugins Manager](https://jmeter-plugins.org/wiki/PluginsManager)
- Install JMeter plugin: _jpgc standard set_ (using the plugins manager)
- Apache Benchmark: [ab](https://httpd.apache.org/docs/2.4/programs/ab.html)

Use the [HTTP script recorder](http://jmeter.apache.org/usermanual/jmeter_proxy_step_by_step.html) to save automatically the requests for each scenario. Configure your Android device to use the JMeter proxy.

In the DHIS2 server, you need:

- [ServerAgent](https://github.com/undera/perfmon-agent/blob/master/README.md)
- [Custom scripts](https://github.com/EyeSeeTea/ESTools/tree/feature/dhis2-benchmarking/DHIS2/benchmarking/jmeter/server-agent-scripts) (to _/usr/local/bin_): 

Before starting the tests, make sure that the client is linked with the server through an SSH tunnel on TCP port 444:

```
$ ssh -L 4444:localhost:4444 DHIS2_SERVER
```

## Run tests

### Ab tests

Infrastructure: https://github.com/EyeSeeTea/ESTools/tree/feature/dhis2-benchmarking/DHIS2/benchmarking/ab

### JMeter tests

Infrastructure:  https://github.com/EyeSeeTea/ESTools/tree/feature/dhis2-benchmarking/DHIS2/benchmarking/jmeter

Example for multiple instances, multiple users:

```
$ bash run-jmeter-test.sh \
  "android-previous2,android-previous1,android-current" \
  "1,2,5" \
  dhis2-android-dashboard/dhis2-android-dashboard.jmx \
  "protocol=https,host=play.dhis2.org,path_prefix=android-current,port=443,rampup_period=0,loop_count=1"
```

## Results

### Dhis2AndroidDashboard

- InitialSyncController: Initial sync performed at app startup.
- UsageController: Get a report table, add an interpretation, add a dashboard, add two items to new created dashboard.

Notes:

- [ab](https://github.com/EyeSeeTea/ESTools/blob/feature/dhis2-benchmarking/DHIS2/benchmarking/ab/results/dhis2-android-dashboard-results-sorted-concurrency10.txt)
- Tags in graphs show the success rate of requests. Note that, in this case, 85% and 97% success rates are the base success rate, there are some requests that failed because of some other reason (bad ID, whatever), not load errors.
- Perfmon graphs shown for _users = 35_.
- Performance is similar across dhis2 versions (2.25, 2.26, 2.27).
- Consistently with the `ab` results, the DHIS2 servers hang for >= 40 simultaneous users. An increase in memory (double heap: `-Xmx4096`)has the same behavior.
- An increase on CPU should reduce roughly proportionally the mean times, but more tests on real scenarios should be made.
- How many users can the instance manage? Before reaching the 40-user limit, the responses times are already quite high. For example, 25 users take ~600secs/10 minutes by user. An upper-limit of 10-15 users seems reasonable.

### 2.25

[[https://github.com/EyeSeeTea/ESTools/blob/feature/dhis2-benchmarking/DHIS2/benchmarking/jmeter/dhis2-android-dashboard/android-previous2-elapsed.png]]

<img src="https://github.com/EyeSeeTea/ESTools/blob/feature/dhis2-benchmarking/DHIS2/benchmarking/jmeter/dhis2-android-dashboard/android-previous2-users35-perfmon.png" width="480" >

### 2.26

[[https://github.com/EyeSeeTea/ESTools/blob/feature/dhis2-benchmarking/DHIS2/benchmarking/jmeter/dhis2-android-dashboard/android-previous1-elapsed.png]]

<img src="https://github.com/EyeSeeTea/ESTools/blob/feature/dhis2-benchmarking/DHIS2/benchmarking/jmeter/dhis2-android-dashboard/android-previous1-users35-perfmon.png" width="480" >

### 2.27

[[https://github.com/EyeSeeTea/ESTools/blob/feature/dhis2-benchmarking/DHIS2/benchmarking/jmeter/dhis2-android-dashboard/android-current-elapsed.png]]

<img src="https://github.com/EyeSeeTea/ESTools/blob/feature/dhis2-benchmarking/DHIS2/benchmarking/jmeter/dhis2-android-dashboard/android-current-users35-perfmon.png" width="480" >

### Dhis2AndroidDataCapture

- InitialSyncController: Initial sync performed at app startup.
- UsageController: Send 1 form.

Notes: 

- [ab](https://github.com/EyeSeeTea/ESTools/blob/feature/dhis2-benchmarking/DHIS2/benchmarking/ab/results/dhis2-android-datacapture-results-sorted-concurrency10.txt)
- Dhis2 server does not hang for < 1000 users.
- Performance is similar across dhis2 versions (2.25, 2.26, 2.27), slightly better for 2.27.
- How many users can the instance manage? This app loads less the server than dashboards, but the responses time for > 50 users are already quite high (75secs for initial sync).

### 2.25

[[https://github.com/EyeSeeTea/ESTools/blob/feature/dhis2-benchmarking/DHIS2/benchmarking/jmeter/dhis2-android-datacapture/android-previous2-elapsed.png]]

<img src="https://github.com/EyeSeeTea/ESTools/blob/feature/dhis2-benchmarking/DHIS2/benchmarking/jmeter/dhis2-android-datacapture/android-previous2-users25-perfmon.png" width="480" >

### 2.26

[[https://github.com/EyeSeeTea/ESTools/blob/feature/dhis2-benchmarking/DHIS2/benchmarking/jmeter/dhis2-android-datacapture/android-previous1-elapsed.png]]

<img src="https://github.com/EyeSeeTea/ESTools/blob/feature/dhis2-benchmarking/DHIS2/benchmarking/jmeter/dhis2-android-datacapture/android-previous1-users25-perfmon.png" width="480" >

### 2.27

[[https://github.com/EyeSeeTea/ESTools/blob/feature/dhis2-benchmarking/DHIS2/benchmarking/jmeter/dhis2-android-datacapture/android-current-elapsed.png]]

<img src="https://github.com/EyeSeeTea/ESTools/blob/feature/dhis2-benchmarking/DHIS2/benchmarking/jmeter/dhis2-android-datacapture/android-current-users25-perfmon.png" width="480" >

### Dhis2AndroidTrackerCapture

- InitialSyncController: Initial sync performed at app startup.
- UsageController: Send 1 form.

Notes: 

- [ab](https://github.com/EyeSeeTea/ESTools/blob/feature/dhis2-benchmarking/DHIS2/benchmarking/ab/results/dhis2-android-trackercapture-results-sorted-concurrency10.txt)
- Load performance very similar to Dhis2AndroidDashboard.

### 2.25

[[https://github.com/EyeSeeTea/ESTools/blob/feature/dhis2-benchmarking/DHIS2/benchmarking/jmeter/dhis2-android-trackercapture/android-previous2-elapsed.png]]

<img src="https://github.com/EyeSeeTea/ESTools/blob/feature/dhis2-benchmarking/DHIS2/benchmarking/jmeter/dhis2-android-trackercapture/android-previous2-users35-perfmon.png" width="480" >

### 2.26

[[https://github.com/EyeSeeTea/ESTools/blob/feature/dhis2-benchmarking/DHIS2/benchmarking/jmeter/dhis2-android-trackercapture/android-previous1-elapsed.png]]

<img src="https://github.com/EyeSeeTea/ESTools/blob/feature/dhis2-benchmarking/DHIS2/benchmarking/jmeter/dhis2-android-trackercapture/android-previous1-users35-perfmon.png" width="480" >

### 2.27

[[https://github.com/EyeSeeTea/ESTools/blob/feature/dhis2-benchmarking/DHIS2/benchmarking/jmeter/dhis2-android-trackercapture/android-current-elapsed.png]]

<img src="https://github.com/EyeSeeTea/ESTools/blob/feature/dhis2-benchmarking/DHIS2/benchmarking/jmeter/dhis2-android-trackercapture/android-current-users35-perfmon.png" width="480" >



### Dhis2AndroidEventCapture

- InitialSyncController: Initial sync performed at app startup.
- UsageController: Send 4 events

Notes: 

- Load performance very similar to Dhis2AndroidDashboard
- [ab](https://github.com/EyeSeeTea/ESTools/blob/feature/dhis2-benchmarking/DHIS2/benchmarking/ab/results/dhis2-android-eventcapture-results-sorted-concurrency10.txt)

### 2.25

[[https://github.com/EyeSeeTea/ESTools/blob/feature/dhis2-benchmarking/DHIS2/benchmarking/jmeter/dhis2-android-eventcapture/android-previous2-elapsed.png]]

<img src="https://github.com/EyeSeeTea/ESTools/blob/feature/dhis2-benchmarking/DHIS2/benchmarking/jmeter/dhis2-android-eventcapture/android-previous2-users35-perfmon.png" width="480" >

### 2.26

[[https://github.com/EyeSeeTea/ESTools/blob/feature/dhis2-benchmarking/DHIS2/benchmarking/jmeter/dhis2-android-eventcapture/android-previous1-elapsed.png]]

<img src="https://github.com/EyeSeeTea/ESTools/blob/feature/dhis2-benchmarking/DHIS2/benchmarking/jmeter/dhis2-android-eventcapture/android-previous1-users35-perfmon.png" width="480" >

### 2.27

[[https://github.com/EyeSeeTea/ESTools/blob/feature/dhis2-benchmarking/DHIS2/benchmarking/jmeter/dhis2-android-eventcapture/android-current-elapsed.png]]

<img src="https://github.com/EyeSeeTea/ESTools/blob/feature/dhis2-benchmarking/DHIS2/benchmarking/jmeter/dhis2-android-eventcapture/android-current-users35-perfmon.png" width="480" >