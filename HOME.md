# ARP- Android Record N Play.


![](https://raw.githubusercontent.com/rils/ARP/master/arp1.PNG)

## What is ARP?

ARP- Android Record N Play. Simple java tool helps to record android touchscreen/touchkey/homebutton/powerbutton events and can playback. 
## How it works ?

### Recording-
ARP captures events from `/dev/input/<input_file>` for corresponding device and redirects to a file.For this arp uses `adb shell getevent` to capture events. 

### Playback-
The events <type code value> are converted to decimal and send back to `/dev/input/<input_file>` using `adb shell sendevent`. But default `sendevent` utility opens the device file for each `"type code value"` triplet. This makes playback extremely slow if there are a series of events. 

 ARP uses a modified sendevent utility which accepts as much `type code value` triplets and open device file at once and close after write.Below is the diff of sendevent.c . The original sendevent.c is found at https://android.googlesource.com/platform/system/core/+/android-5.0.0_r2/toolbox/sendevent.c.

ARP also inserts delay between touch events by checking kernel timestamp diff of each events.


**sendevent.c diff, Original on right side**


![](https://raw.githubusercontent.com/rils/ARP/master/senevent_diff.PNG)

**default sendevent**

`sendevent /dev/input/event1  3 47 0`

`sendevent /dev/input/event1  3 57 13578`

`sendevent /dev/input/event1  1 330 1`

`sendevent /dev/input/event1  1 325 1`

**Modified sendevent**

`/data/local/tmp/mysendevent /dev/input/event1  3 47 0 3 57 13578 1 330 1 1 325 1`


## How it helps?

* Some instant ui testing.
* repeated pattern app ui testing.
* No coding required!

## How to Run?

Download ARP, Double click. [arp.jar](https://github.com/rils/ARP/blob/master/bin/com/ours/tester/arp.jar?raw=true). 


Next is pretty straight forward.

Thanks~