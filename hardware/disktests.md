# What software is available to thoroughly test an ssd at bash command prompt?
The best command-line tools for thoroughly testing an SSD in Linux are smartctl
, nvme-cli
, fio
, and badblocks
. Using a combination of these allows you to check hardware health, run internal self-tests, benchmark read/write speeds, and verify data integrity.
1. Hardware Health & Self-Tests
These tools read the drive's internal telemetry (S.M.A.R.T. data) to check wear levels, temperature, and error logs without writing destructive data.

    smartctl
    (from the smartmontools package)
        Best for: SATA SSDs and general health checks across all drive types.
        Key commands:
            Check health and wear level: sudo smartctl -a /dev/sdX
            Run a short internal test (~2 minutes): sudo smartctl -t short /dev/sdX
            Run an extended thorough test (takes longer): sudo smartctl -t long /dev/sdX
            View test results: sudo smartctl -l selftest /dev/sdX
    nvme
    (from the nvme-cli package)
        Best for: NVMe M.2 SSDs, offering deeper telemetry than smartctl.
        Key commands:
            Check health, temperature, and percentage used: sudo nvme smart-log /dev/nvme0n1
            Run an extended device self-test: sudo nvme device-self-test /dev/nvme0n1 -s 2

2. Performance & Stress Testing
To ensure an SSD isn't throttling, degrading, or failing under heavy workloads, you need to benchmark its IOPS and throughput.

    fio
    (Flexible I/O Tester)
        Best for: Industry-standard, customizable stress testing and benchmarking.
        Key usage: Can simulate random reads/writes, sequential transfers, and heavy queue depths. (Note: Writing directly to a raw block device like /dev/sdX will destroy data, so always test against a mounted file or an empty drive).
        Example command (safe file-based test):
        fio --name=randwrite --ioengine=libaio --iodepth=16 --rw=randwrite --bs=4k --direct=1 --size=1G --numjobs=4 --runtime=60 --group_reporting
    hdparm
        Best for: Quick, non-destructive sequential read speed checks.
        Key command: sudo hdparm -Tt /dev/sdX

3. Surface & Data Integrity Verification
If you suspect silent data corruption or want to verify that a newly purchased drive isn't a fake/counterfeit capacity drive, use write-and-verify tools. Warning: These are destructive tests and will wipe the drive.

    f3
    (Fight Flash Fraud)
        Best for: Detecting counterfeit SSDs or drives with bad flash blocks by filling the drive with verifiable data and reading it back.
        Key commands: Mount the drive, then run f3write /mnt/ssd followed by f3read /mnt/ssd.
    badblocks
        Best for: Destructive read-write surface scans to force the SSD's controller to remap any failing NAND blocks. (Note: Only use this once or twice if you suspect severe corruption, as it consumes write cycles).
        Key command: sudo badblocks -wsv -b 4096 /dev/sdX

Summary Comparison
Tool	Primary Purpose	Destructive?	Drive Type
smartctl
	Health stats & internal self-tests	No	SATA & NVMe
nvme-cli
	Deep telemetry & self-tests	No	NVMe only
fio	Deep speed & IOPS stress testing	Optional (if targeting raw drive)	All
f3	Capacity & data integrity verification	Yes (writes test files)	All
badblocks
	Low-level block read/write verification	Yes (wipes drive completely)	All
Recommended Testing Workflow:

    Start with smartctl or nvme-cli to check for existing hardware errors and run the built-in extended self-test.
    If the drive is blank, run f3 or a fio write/verify job to confirm the controller handles sustained writes without dropping offline or corrupting data.
    Re-check smartctl afterward to ensure no new media errors or unsafe shutdowns were logged during the stress test.

How do I see the outcome from smartctl -t long ?
Run sudo smartctl -l selftest /dev/sdX (replacing /dev/sdX with your drive identifier) to view the outcome of a smartctl -t long test.
Because smartctl -t long runs in the background on the drive's controller, your terminal prompt returns immediately while the test continues. You can check the status or final results using these commands:
Commands to Check Self-Test Results

    View the self-test log only: Run sudo smartctl -l selftest /dev/sdX to display a clean table of past and currently running tests.
    View all drive data including the test log: Run sudo smartctl -a /dev/sdX and scroll down to the SMART Self-test log section near the bottom.
    Check NVMe drives: If you are testing an NVMe SSD (such as /dev/nvme0n1), use sudo smartctl -l selftest /dev/nvme0n1 or sudo nvme self-test-log /dev/nvme0n1.

How to Read the Output
Look at the top row (# 1) in the self-test log table for your most recent test:

    Completed without error: The drive passed the extended test with no detected issues.
    Self-test routine in progress: The test is still running, and the output will show the percentage remaining (e.g., 40% of test remaining).
    Completed: read failure (or other failure): The drive encountered a bad block or hardware fault, and the LBA_of_first_error column will show where the error occurred.
    Aborted by host / Interrupted: The test was stopped early, which often happens if the computer went to sleep or spun down the drive during the test.

If you'd like to share the output of your self-test log (or tell me if you see a specific error status), I can help interpret the exact health metrics for your drive.
What does this output mean from that command?
SMART Attributes Data Structure revision number: 10
Vendor Specific SMART Attributes with Thresholds:
ID# ATTRIBUTE_NAME          FLAG     VALUE WORST THRESH TYPE      UPDATED  WHEN_FAILED RAW_VALUE
  5 Reallocated_Sector_Ct   0x0032   100   100   000    Old_age   Always       -       0
  9 Power_On_Hours          0x0032   100   100   000    Old_age   Always       -       1584 (160 86 0)
 12 Power_Cycle_Count       0x0032   098   098   000    Old_age   Always       -       2860
170 Unknown_Attribute       0x0033   100   100   010    Pre-fail  Always       -       0
171 Unknown_Attribute       0x0032   100   100   000    Old_age   Always       -       0
172 Unknown_Attribute       0x0032   100   100   000    Old_age   Always       -       0
174 Unknown_Attribute       0x0032   100   100   000    Old_age   Always       -       71
183 Runtime_Bad_Block       0x0032   100   100   000    Old_age   Always       -       10
184 End-to-End_Error        0x0033   100   100   097    Pre-fail  Always       -       0
187 Reported_Uncorrect      0x0032   100   100   000    Old_age   Always       -       0
190 Airflow_Temperature_Cel 0x0032   030   075   000    Old_age   Always       -       30 (Min/Max 10/75)
192 Power-Off_Retract_Count 0x0032   100   100   000    Old_age   Always       -       71
199 UDMA_CRC_Error_Count    0x0032   100   100   000    Old_age   Always       -       45
225 Unknown_SSD_Attribute   0x0032   100   100   000    Old_age   Always       -       178136
226 Unknown_SSD_Attribute   0x0032   100   100   000    Old_age   Always       -       65535
227 Unknown_SSD_Attribute   0x0032   100   100   000    Old_age   Always       -       57
228 Power-off_Retract_Count 0x0032   100   100   000    Old_age   Always       -       65535
232 Available_Reservd_Space 0x0033   100   100   010    Pre-fail  Always       -       0
233 Media_Wearout_Indicator 0x0032   097   097   000    Old_age   Always       -       0
241 Total_LBAs_Written      0x0032   100   100   000    Old_age   Always       -       178136
242 Total_LBAs_Read         0x0032   100   100   000    Old_age   Always       -       241860
249 Unknown_Attribute       0x0032   100   100   000    Old_age   Always       -       27105

SMART Error Log not supported

SMART Self-test log structure revision number 1
Num  Test_Description    Status                  Remaining  LifeTime(hours)  LBA_of_first_error
# 1  Offline             Interrupted (host reset)      10%      1569         -
# 2  Offline             Interrupted (host reset)      10%      1569         -
# 3  Offline             Interrupted (host reset)      10%      1568         -
# 4  Offline             Interrupted (host reset)      10%      1568         -
# 5  Offline             Interrupted (host reset)      10%      1568         -
# 6  Offline             Interrupted (host reset)      10%      1568         -
# 7  Offline             Interrupted (host reset)      10%      1568         -
# 8  Offline             Interrupted (host reset)      10%      1568         -
# 9  Offline             Interrupted (host reset)      10%      1568         -
#10  Offline             Interrupted (host reset)      10%      1568         -
#11  Offline             Interrupted (host reset)      10%      1568         -
#12  Offline             Interrupted (host reset)      10%      1568         -
#13  Offline             Interrupted (host reset)      10%      1568         -
#14  Offline             Interrupted (host reset)      10%      1568         -
#15  Offline             Interrupted (host reset)      10%      1568         -
#16  Offline             Interrupted (host reset)      10%      1568         -
#17  Offline             Interrupted (host reset)      10%      1568         -
#18  Offline             Interrupted (host reset)      10%      1567         -
#19  Offline             Interrupted (host reset)      10%      1567         -
#20  Offline             Interrupted (host reset)      10%      1567         -
#21  Offline             Interrupted (host reset)      10%      1567         -

SMART Selective self-test log data structure revision number 0
Note: revision number not 1 implies that no selective self-test has ever been run
 SPAN  MIN_LBA  MAX_LBA  CURRENT_TEST_STATUS
    1        0        0  Not_testing
    2        0        0  Not_testing
    3        0        0  Not_testing
    4        0        0  Not_testing
    5        0        0  Not_testing
Selective self-test flags (0x0):
  After scanning selected spans, do NOT read-scan remainder of disk.
If Selective self-test is pending on power-up, resume after 0 minute delay.

The above only provides legacy SMART information - try 'smartctl -x' for more
Your SSD shows healthy flash memory overall, though it has some connection errors and no completed extended self-test in the log.
The SMART Self-test log only lists automated background checks (Offline) that were interrupted when your computer went to sleep or restarted. Your manual smartctl -t long test is either still running or has not been logged yet.
Self-Test Log Breakdown

    Interrupted Offline Tests: Entries #1 through #21 are automatic background scans triggered by the drive's firmware when idle. They stopped with 10% remaining because the host computer accessed the drive or reset power.
    Missing Long Test: If you ran smartctl -t long at power-on hour 1584 (your current hour), it does not appear in the log yet. Run sudo smartctl -c /dev/sdX to see if the test is still running under Self-test execution status.
    Preventing Interruptions: Keep the computer awake and prevent the drive from entering standby while the long test runs. You can run a background read loop like watch -n 30 sudo smartctl -c /dev/sdX to monitor progress and keep the link active.

Key SMART Health Indicators
Your SSD's internal flash cells are in great shape, with only minor communication warnings to keep an eye on.

    Wear Level (Media_Wearout_Indicator): At 97 (out of 100), your drive still has 97% of its rated write lifespan remaining.
    Critical Flash Errors (Reallocated_Sector_Ct & Reported_Uncorrect): Both have a raw value of 0. This means the SSD has not had to retire any bad flash sectors or report unrecoverable data errors.
    Connection Errors (UDMA_CRC_Error_Count): Shows a raw value of 45. This indicates data corruption occurred while traveling over the SATA cable or motherboard port rather than inside the SSD itself.
    Runtime Bad Blocks (Runtime_Bad_Block): Shows 10, which is minor for a drive with 1,584 power-on hours. Keep an eye on this number to ensure it does not rapidly climb.
    Temperature (Airflow_Temperature_Cel): Currently a cool 30°C, though it reached a historical maximum of 75°C (which is warm, but typical under heavy load).
    Unsafe Shutdowns (Power-Off_Retract_Count): Shows 71 unexpected power losses out of 2,860 total power cycles.

Recommended Next Steps

    Check Current Test Progress: Run sudo smartctl -c /dev/sdX to check if your long test is still running.
    Check Your SATA Cable: Because of the 45 UDMA CRC errors, reseat the SATA data cable on both the drive and motherboard ends (or replace the cable if the number continues to increase).

If you'd like, you can share the output of smartctl -c or let me know if this is an internal SATA drive or USB enclosure, and I can help troubleshoot why the test isn't finishing.
I have two SSDs that I'm testing. Each is in an M.2 to SATA adaptor, then a SATA to USB, so lots of scope for errors. I might create a better test rig!
stevecos@research:~$ for DRIVE in /dev/sdd /dev/sdc ; do sudo smartctl -c $DRIVE ; echo "--------------------------" ; done
smartctl 7.4 2023-08-01 r5530 [x86_64-linux-6.8.0-151-generic] (local build)
Copyright (C) 2002-23, Bruce Allen, Christian Franke, www.smartmontools.org

=== START OF READ SMART DATA SECTION ===
General SMART Values:
Offline data collection status:  (0x02)	Offline data collection activity
					was completed without error.
					Auto Offline Data Collection: Disabled.
Self-test execution status:      (   0)	The previous self-test routine completed
					without error or no self-test has ever 
					been run.
Total time to complete Offline 
data collection: 		(   32) seconds.
Offline data collection
capabilities: 			 (0x5b) SMART execute Offline immediate.
					Auto Offline data collection on/off support.
					Suspend Offline collection upon new
					command.
					Offline surface scan supported.
					Self-test supported.
					No Conveyance Self-test supported.
					Selective Self-test supported.
SMART capabilities:            (0x0003)	Saves SMART data before entering
					power-saving mode.
					Supports SMART auto save timer.
Error logging capability:        (0x01)	Error logging supported.
					General Purpose Logging supported.
Short self-test routine 
recommended polling time: 	 (   2) minutes.
Extended self-test routine
recommended polling time: 	 (  12) minutes.
SCT capabilities: 	       (0x003d)	SCT Status supported.
					SCT Error Recovery Control supported.
					SCT Feature Control supported.
					SCT Data Table supported.

--------------------------
smartctl 7.4 2023-08-01 r5530 [x86_64-linux-6.8.0-151-generic] (local build)
Copyright (C) 2002-23, Bruce Allen, Christian Franke, www.smartmontools.org

=== START OF READ SMART DATA SECTION ===
General SMART Values:
Offline data collection status:  (0x02)	Offline data collection activity
					was completed without error.
					Auto Offline Data Collection: Disabled.
Self-test execution status:      (   0)	The previous self-test routine completed
					without error or no self-test has ever 
					been run.
Total time to complete Offline 
data collection: 		( 4395) seconds.
Offline data collection
capabilities: 			 (0x7f) SMART execute Offline immediate.
					Auto Offline data collection on/off support.
					Abort Offline collection upon new
					command.
					Offline surface scan supported.
					Self-test supported.
					Conveyance Self-test supported.
					Selective Self-test supported.
SMART capabilities:            (0x0003)	Saves SMART data before entering
					power-saving mode.
					Supports SMART auto save timer.
Error logging capability:        (0x01)	Error logging supported.
					General Purpose Logging supported.
Short self-test routine 
recommended polling time: 	 (   1) minutes.
Extended self-test routine
recommended polling time: 	 (  48) minutes.
Conveyance self-test routine
recommended polling time: 	 (   2) minutes.
SCT capabilities: 	       (0x0025)	SCT Status supported.
					SCT Data Table supported.

--------------------------
stevecos@research:~$
Neither drive is currently running a self-test, and your double-adapter setup (M.2 to SATA to USB) explains both the missing test results and the connection errors.
USB-to-SATA bridge chips often swallow or block SMART self-test commands, or put the drive to sleep after a few minutes of inactivity, which silently aborts background tests without recording them in the log.
What Your Output Shows

    No Active Tests: Both drives report Self-test execution status: ( 0), meaning the controller is completely idle. If you ran smartctl -t long earlier, the USB bridge either ignored the command or dropped power before it finished.
    Expected Test Times: When connected directly, /dev/sdd needs 12 minutes for an extended self-test, while /dev/sdc needs 48 minutes (likely a larger capacity or slower controller).
    Source of Errors: Chaining an M.2-to-SATA adapter into a SATA-to-USB bridge introduces extra physical connectors and protocol translations. This directly causes the 45 UDMA_CRC_Error_Count errors seen earlier and makes stress testing unreliable.

How to Test Reliably Over USB (or Improve Your Rig)

    Bypass SMART Self-Tests Over USB: Instead of relying on smartctl -t long through a USB bridge, use host-side read/write tests like f3write / f3read or badblocks. Because these tools actively push data over the USB bus, they keep the adapter awake and test the entire chain at once.
    Check for USB Resets: After running a heavy f3 or fio test over your current adapter setup, run dmesg -T | grep -iE "usb|sd[cd]|reset|error" to see if the USB bridge disconnected or threw I/O errors under load.
    Upgrade Your Test Rig:
        Direct Motherboard Connection: Plugging the M.2-to-SATA adapter straight into an internal motherboard SATA port eliminates the USB bridge entirely, allowing smartctl -t long to run natively.
        Dedicated USB Dock: If you need external hot-swapping, a single USB-to-SATA dock with UASP support (skipping the M.2 adapter if testing standard 2.5" SATA drives, or using a dedicated M.2 SATA USB enclosure) cuts out a whole layer of failure points.

If you'd like to share the model numbers of these two SSDs or tell me whether they are currently blank, I can give you the exact f3 or fio command to safely stress-test them on your current rig.
The precise commands would be nice please!
=== START OF INFORMATION SECTION ===
Device Model:     32GB SATA Flash Drive
Serial Number:    E01184187000000039F0

smartctl 7.4 2023-08-01 r5530 [x86_64-linux-6.8.0-151-generic] (local build)
Copyright (C) 2002-23, Bruce Allen, Christian Franke, www.smartmontools.org

=== START OF INFORMATION SECTION ===
Device Model:     INTEL SSDSCKGW180A4L
You can stress-test both drives right now using f3probe (for a fast, destructive test on blank drives) or f3write / f3read (for a full-surface data integrity test). Because your drives are 32 GB (generic flash) and 180 GB (Intel SSD Pro 1500 Series), testing them via host-side writes keeps your double-adapter USB bridge awake and verifies the entire connection chain.
Warning: The commands below will erase all data on /dev/sdc and /dev/sdd. Double-check with lsblk that /dev/sdc and /dev/sdd still point to your two USB SSDs before running them.
Option 1: Full Surface & Adapter Stress Test (Recommended)
This method formats each drive temporarily, fills every megabyte with verifiable data, and reads it back to confirm there are no bad flash blocks or USB dropouts.

    Install f3 if not already installed:
    bash

    sudo apt update && sudo apt install -y f3

    Use code with caution.
    Unmount any active partitions on both drives:
    bash

    sudo umount /dev/sdc* /dev/sdd* 2>/dev/null

    Use code with caution.
    Wipe, format, and mount both drives for testing:
    bash

    for DRIVE in /dev/sdc /dev/sdd; do
      NAME=$(basename $DRIVE)
      sudo mkfs.ext4 -F $DRIVE
      sudo mkdir -p /mnt/test_$NAME
      sudo mount $DRIVE /mnt/test_$NAME
      sudo chown $USER:$USER /mnt/test_$NAME
    done

    Use code with caution.
    Run the full write-and-read verification (32 GB takes ~2–4 mins; 180 GB takes ~10–20 mins over USB):
    bash

    f3write /mnt/test_sdd && f3read /mnt/test_sdd
    f3write /mnt/test_sdc && f3read /mnt/test_sdc

    Use code with caution.
    Check for USB bridge drops and clean up:
    bash
# Terminal Output
`````{Text}

    dmesg -T | grep -iE "usb|sd[cd]|reset|error" | tail -n 20
    sudo umount /mnt/test_sdc /mnt/test_sdd
    sudo rmdir /mnt/test_sdc /mnt/test_sdd
stevecos@research:~$ for DRIVE in /dev/sdd /dev/sdc ; do sudo smartctl -a $DRIVE ; echo "--------------------------" ; done
smartctl 7.4 2023-08-01 r5530 [x86_64-linux-6.8.0-151-generic] (local build)
Copyright (C) 2002-23, Bruce Allen, Christian Franke, www.smartmontools.org

=== START OF INFORMATION SECTION ===
Device Model:     32GB SATA Flash Drive
Serial Number:    E01184187000000039F0
LU WWN Device Id: 5 dc663a 65f9039f0
Firmware Version: SFDN0A4A
User Capacity:    32,017,047,552 bytes [32.0 GB]
Sector Size:      512 bytes logical/physical
Rotation Rate:    Solid State Device
Form Factor:      < 1.8 inches
TRIM Command:     Available
Device is:        Not in smartctl database 7.3/5528
ATA Version is:   ACS-2 (minor revision not indicated)
SATA Version is:  SATA 3.1, 6.0 Gb/s (current: 1.5 Gb/s)
Local Time is:    Fri Dec 11 10:14:57 2026 NZDT
SMART support is: Available - device has SMART capability.
SMART support is: Enabled

=== START OF READ SMART DATA SECTION ===
SMART overall-health self-assessment test result: PASSED

General SMART Values:
Offline data collection status:  (0x02)	Offline data collection activity
					was completed without error.
					Auto Offline Data Collection: Disabled.
Self-test execution status:      (   0)	The previous self-test routine completed
					without error or no self-test has ever 
					been run.
Total time to complete Offline 
data collection: 		(   32) seconds.
Offline data collection
capabilities: 			 (0x5b) SMART execute Offline immediate.
					Auto Offline data collection on/off support.
					Suspend Offline collection upon new
					command.
					Offline surface scan supported.
					Self-test supported.
					No Conveyance Self-test supported.
					Selective Self-test supported.
SMART capabilities:            (0x0003)	Saves SMART data before entering
					power-saving mode.
					Supports SMART auto save timer.
Error logging capability:        (0x01)	Error logging supported.
					General Purpose Logging supported.
Short self-test routine 
recommended polling time: 	 (   2) minutes.
Extended self-test routine
recommended polling time: 	 (  12) minutes.
SCT capabilities: 	       (0x003d)	SCT Status supported.
					SCT Error Recovery Control supported.
					SCT Feature Control supported.
					SCT Data Table supported.

SMART Attributes Data Structure revision number: 16
Vendor Specific SMART Attributes with Thresholds:
ID# ATTRIBUTE_NAME          FLAG     VALUE WORST THRESH TYPE      UPDATED  WHEN_FAILED RAW_VALUE
  1 Raw_Read_Error_Rate     0x002f   100   100   050    Pre-fail  Always       -       0
  5 Reallocated_Sector_Ct   0x0033   100   100   005    Pre-fail  Always       -       0
  9 Power_On_Hours          0x0032   100   100   000    Old_age   Always       -       18045
 12 Power_Cycle_Count       0x0032   100   100   000    Old_age   Always       -       37
163 Unknown_Attribute       0x0032   100   100   000    Old_age   Always       -       35
164 Unknown_Attribute       0x0032   100   100   000    Old_age   Always       -       14
166 Unknown_Attribute       0x0033   100   100   000    Pre-fail  Always       -       0
167 Unknown_Attribute       0x0022   100   100   000    Old_age   Always       -       0
171 Unknown_Attribute       0x0032   100   100   000    Old_age   Always       -       0
172 Unknown_Attribute       0x0032   100   100   000    Old_age   Always       -       0
173 Unknown_Attribute       0x0032   100   100   005    Old_age   Always       -       14
174 Unknown_Attribute       0x0032   100   100   000    Old_age   Always       -       15
176 Erase_Fail_Count_Chip   0x0022   100   100   000    Old_age   Always       -       123
181 Program_Fail_Cnt_Total  0x0022   094   094   000    Old_age   Always       -       186702
183 Runtime_Bad_Block       0x0032   100   100   000    Old_age   Always       -       0
184 End-to-End_Error        0x003b   100   100   097    Pre-fail  Always       -       0
187 Reported_Uncorrect      0x0032   100   100   000    Old_age   Always       -       0
188 Command_Timeout         0x0032   100   100   000    Old_age   Always       -       0
194 Temperature_Celsius     0x0022   067   067   000    Old_age   Always       -       33 (Min/Max 33/35)
198 Offline_Uncorrectable   0x0030   100   100   000    Old_age   Offline      -       0
199 UDMA_CRC_Error_Count    0x0032   100   100   000    Old_age   Always       -       2
201 Unknown_SSD_Attribute   0x0023   100   100   005    Pre-fail  Always       -       100
241 Total_LBAs_Written      0x0032   100   100   000    Old_age   Always       -       14129
242 Total_LBAs_Read         0x0032   100   100   000    Old_age   Always       -       6320

SMART Error Log Version: 1
No Errors Logged

SMART Self-test log structure revision number 1
Num  Test_Description    Status                  Remaining  LifeTime(hours)  LBA_of_first_error
# 1  Short offline       Completed without error       00%         1         -

SMART Selective self-test log data structure revision number 1
 SPAN  MIN_LBA  MAX_LBA  CURRENT_TEST_STATUS
    1        0        0  Not_testing
    2        0        0  Not_testing
    3        0        0  Not_testing
    4        0        0  Not_testing
    5        0        0  Not_testing
Selective self-test flags (0x0):
  After scanning selected spans, do NOT read-scan remainder of disk.
If Selective self-test is pending on power-up, resume after 0 minute delay.

The above only provides legacy SMART information - try 'smartctl -x' for more

--------------------------
smartctl 7.4 2023-08-01 r5530 [x86_64-linux-6.8.0-151-generic] (local build)
Copyright (C) 2002-23, Bruce Allen, Christian Franke, www.smartmontools.org

=== START OF INFORMATION SECTION ===
Device Model:     INTEL SSDSCKGW180A4L
Serial Number:    CVDA5062021D180H
LU WWN Device Id: 5 5cd2e4 04bf49fc1
Firmware Version: LAFi
User Capacity:    180,045,766,656 bytes [180 GB]
Sector Size:      512 bytes logical/physical
Rotation Rate:    Solid State Device
TRIM Command:     Available, deterministic
Device is:        Not in smartctl database 7.3/5528
ATA Version is:   ACS-2 (minor revision not indicated)
SATA Version is:  SATA 3.0, 6.0 Gb/s (current: 6.0 Gb/s)
Local Time is:    Fri Dec 11 10:14:58 2026 NZDT
SMART support is: Available - device has SMART capability.
SMART support is: Enabled

=== START OF READ SMART DATA SECTION ===
SMART overall-health self-assessment test result: PASSED

General SMART Values:
Offline data collection status:  (0x05)	Offline data collection activity
					was aborted by an interrupting command from host.
					Auto Offline Data Collection: Disabled.
Self-test execution status:      (  33)	The self-test routine was interrupted
					by the host with a hard or soft reset.
Total time to complete Offline 
data collection: 		( 4395) seconds.
Offline data collection
capabilities: 			 (0x7f) SMART execute Offline immediate.
					Auto Offline data collection on/off support.
					Abort Offline collection upon new
					command.
					Offline surface scan supported.
					Self-test supported.
					Conveyance Self-test supported.
					Selective Self-test supported.
SMART capabilities:            (0x0003)	Saves SMART data before entering
					power-saving mode.
					Supports SMART auto save timer.
Error logging capability:        (0x01)	Error logging supported.
					General Purpose Logging supported.
Short self-test routine 
recommended polling time: 	 (   1) minutes.
Extended self-test routine
recommended polling time: 	 (  48) minutes.
Conveyance self-test routine
recommended polling time: 	 (   2) minutes.
SCT capabilities: 	       (0x0025)	SCT Status supported.
					SCT Data Table supported.

SMART Attributes Data Structure revision number: 10
Vendor Specific SMART Attributes with Thresholds:
ID# ATTRIBUTE_NAME          FLAG     VALUE WORST THRESH TYPE      UPDATED  WHEN_FAILED RAW_VALUE
  5 Reallocated_Sector_Ct   0x0032   100   100   000    Old_age   Always       -       0
  9 Power_On_Hours          0x0032   100   100   000    Old_age   Always       -       1584 (160 86 0)
 12 Power_Cycle_Count       0x0032   098   098   000    Old_age   Always       -       2860
170 Unknown_Attribute       0x0033   100   100   010    Pre-fail  Always       -       0
171 Unknown_Attribute       0x0032   100   100   000    Old_age   Always       -       0
172 Unknown_Attribute       0x0032   100   100   000    Old_age   Always       -       0
174 Unknown_Attribute       0x0032   100   100   000    Old_age   Always       -       71
183 Runtime_Bad_Block       0x0032   100   100   000    Old_age   Always       -       10
184 End-to-End_Error        0x0033   100   100   097    Pre-fail  Always       -       0
187 Reported_Uncorrect      0x0032   100   100   000    Old_age   Always       -       0
190 Airflow_Temperature_Cel 0x0032   030   075   000    Old_age   Always       -       30 (Min/Max 10/75)
192 Power-Off_Retract_Count 0x0032   100   100   000    Old_age   Always       -       71
199 UDMA_CRC_Error_Count    0x0032   100   100   000    Old_age   Always       -       45
225 Unknown_SSD_Attribute   0x0032   100   100   000    Old_age   Always       -       178136
226 Unknown_SSD_Attribute   0x0032   100   100   000    Old_age   Always       -       65535
227 Unknown_SSD_Attribute   0x0032   100   100   000    Old_age   Always       -       57
228 Power-off_Retract_Count 0x0032   100   100   000    Old_age   Always       -       65535
232 Available_Reservd_Space 0x0033   100   100   010    Pre-fail  Always       -       0
233 Media_Wearout_Indicator 0x0032   097   097   000    Old_age   Always       -       0
241 Total_LBAs_Written      0x0032   100   100   000    Old_age   Always       -       178136
242 Total_LBAs_Read         0x0032   100   100   000    Old_age   Always       -       241860
249 Unknown_Attribute       0x0032   100   100   000    Old_age   Always       -       27105

SMART Error Log not supported

SMART Self-test log structure revision number 1
Num  Test_Description    Status                  Remaining  LifeTime(hours)  LBA_of_first_error
# 1  Offline             Interrupted (host reset)      10%      1569         -
# 2  Offline             Interrupted (host reset)      10%      1569         -
# 3  Offline             Interrupted (host reset)      10%      1568         -
# 4  Offline             Interrupted (host reset)      10%      1568         -
# 5  Offline             Interrupted (host reset)      10%      1568         -
# 6  Offline             Interrupted (host reset)      10%      1568         -
# 7  Offline             Interrupted (host reset)      10%      1568         -
# 8  Offline             Interrupted (host reset)      10%      1568         -
# 9  Offline             Interrupted (host reset)      10%      1568         -
#10  Offline             Interrupted (host reset)      10%      1568         -
#11  Offline             Interrupted (host reset)      10%      1568         -
#12  Offline             Interrupted (host reset)      10%      1568         -
#13  Offline             Interrupted (host reset)      10%      1568         -
#14  Offline             Interrupted (host reset)      10%      1568         -
#15  Offline             Interrupted (host reset)      10%      1568         -
#16  Offline             Interrupted (host reset)      10%      1568         -
#17  Offline             Interrupted (host reset)      10%      1568         -
#18  Offline             Interrupted (host reset)      10%      1567         -
#19  Offline             Interrupted (host reset)      10%      1567         -
#20  Offline             Interrupted (host reset)      10%      1567         -
#21  Offline             Interrupted (host reset)      10%      1567         -

SMART Selective self-test log data structure revision number 0
Note: revision number not 1 implies that no selective self-test has ever been run
 SPAN  MIN_LBA  MAX_LBA  CURRENT_TEST_STATUS
    1        0        0  Not_testing
    2        0        0  Not_testing
    3        0        0  Not_testing
    4        0        0  Not_testing
    5        0        0  Not_testing
Selective self-test flags (0x0):
  After scanning selected spans, do NOT read-scan remainder of disk.
If Selective self-test is pending on power-up, resume after 0 minute delay.

The above only provides legacy SMART information - try 'smartctl -x' for more

--------------------------
stevecos@research:~$ for DRIVE in /dev/sdd /dev/sdc ; do sudo smartctl -t long $DRIVE ; echo "--------------------------" ; done
smartctl 7.4 2023-08-01 r5530 [x86_64-linux-6.8.0-151-generic] (local build)
Copyright (C) 2002-23, Bruce Allen, Christian Franke, www.smartmontools.org

=== START OF OFFLINE IMMEDIATE AND SELF-TEST SECTION ===
Sending command: "Execute SMART Extended self-test routine immediately in off-line mode".
Drive command "Execute SMART Extended self-test routine immediately in off-line mode" successful.
Testing has begun.
Please wait 12 minutes for test to complete.
Test will complete after Fri Dec 11 10:31:49 2026 NZDT
Use smartctl -X to abort test.
--------------------------
smartctl 7.4 2023-08-01 r5530 [x86_64-linux-6.8.0-151-generic] (local build)
Copyright (C) 2002-23, Bruce Allen, Christian Franke, www.smartmontools.org

=== START OF OFFLINE IMMEDIATE AND SELF-TEST SECTION ===
Sending command: "Execute SMART Extended self-test routine immediately in off-line mode".
Drive command "Execute SMART Extended self-test routine immediately in off-line mode" successful.
Testing has begun.
Please wait 48 minutes for test to complete.
Test will complete after Fri Dec 11 11:07:49 2026 NZDT
Use smartctl -X to abort test.
--------------------------
stevecos@research:~$ for DRIVE in /dev/sdd /dev/sdc ; do sudo smartctl -l selftest $DRIVE ; echo "--------------------------" ; done
[sudo] password for stevecos: 
smartctl 7.4 2023-08-01 r5530 [x86_64-linux-6.8.0-151-generic] (local build)
Copyright (C) 2002-23, Bruce Allen, Christian Franke, www.smartmontools.org

=== START OF READ SMART DATA SECTION ===
SMART Self-test log structure revision number 1
Num  Test_Description    Status                  Remaining  LifeTime(hours)  LBA_of_first_error
# 1  Extended offline    Completed without error       00%     18045         -
# 2  Short offline       Completed without error       00%         1         -

--------------------------
smartctl 7.4 2023-08-01 r5530 [x86_64-linux-6.8.0-151-generic] (local build)
Copyright (C) 2002-23, Bruce Allen, Christian Franke, www.smartmontools.org

=== START OF READ SMART DATA SECTION ===
SMART Self-test log structure revision number 1
Num  Test_Description    Status                  Remaining  LifeTime(hours)  LBA_of_first_error
# 1  Offline             Interrupted (host reset)      10%      1569         -
# 2  Offline             Interrupted (host reset)      10%      1569         -
# 3  Offline             Interrupted (host reset)      10%      1568         -
# 4  Offline             Interrupted (host reset)      10%      1568         -
# 5  Offline             Interrupted (host reset)      10%      1568         -
# 6  Offline             Interrupted (host reset)      10%      1568         -
# 7  Offline             Interrupted (host reset)      10%      1568         -
# 8  Offline             Interrupted (host reset)      10%      1568         -
# 9  Offline             Interrupted (host reset)      10%      1568         -
#10  Offline             Interrupted (host reset)      10%      1568         -
#11  Offline             Interrupted (host reset)      10%      1568         -
#12  Offline             Interrupted (host reset)      10%      1568         -
#13  Offline             Interrupted (host reset)      10%      1568         -
#14  Offline             Interrupted (host reset)      10%      1568         -
#15  Offline             Interrupted (host reset)      10%      1568         -
#16  Offline             Interrupted (host reset)      10%      1568         -
#17  Offline             Interrupted (host reset)      10%      1568         -
#18  Offline             Interrupted (host reset)      10%      1567         -
#19  Offline             Interrupted (host reset)      10%      1567         -
#20  Offline             Interrupted (host reset)      10%      1567         -
#21  Offline             Interrupted (host reset)      10%      1567         -

--------------------------
stevecos@research:~$ for DRIVE in /dev/sdd /dev/sdc ; do sudo smartctl -c $DRIVE ; echo "--------------------------" ; done
smartctl 7.4 2023-08-01 r5530 [x86_64-linux-6.8.0-151-generic] (local build)
Copyright (C) 2002-23, Bruce Allen, Christian Franke, www.smartmontools.org

=== START OF READ SMART DATA SECTION ===
General SMART Values:
Offline data collection status:  (0x02)	Offline data collection activity
					was completed without error.
					Auto Offline Data Collection: Disabled.
Self-test execution status:      (   0)	The previous self-test routine completed
					without error or no self-test has ever 
					been run.
Total time to complete Offline 
data collection: 		(   32) seconds.
Offline data collection
capabilities: 			 (0x5b) SMART execute Offline immediate.
					Auto Offline data collection on/off support.
					Suspend Offline collection upon new
					command.
					Offline surface scan supported.
					Self-test supported.
					No Conveyance Self-test supported.
					Selective Self-test supported.
SMART capabilities:            (0x0003)	Saves SMART data before entering
					power-saving mode.
					Supports SMART auto save timer.
Error logging capability:        (0x01)	Error logging supported.
					General Purpose Logging supported.
Short self-test routine 
recommended polling time: 	 (   2) minutes.
Extended self-test routine
recommended polling time: 	 (  12) minutes.
SCT capabilities: 	       (0x003d)	SCT Status supported.
					SCT Error Recovery Control supported.
					SCT Feature Control supported.
					SCT Data Table supported.

--------------------------
smartctl 7.4 2023-08-01 r5530 [x86_64-linux-6.8.0-151-generic] (local build)
Copyright (C) 2002-23, Bruce Allen, Christian Franke, www.smartmontools.org

=== START OF READ SMART DATA SECTION ===
General SMART Values:
Offline data collection status:  (0x02)	Offline data collection activity
					was completed without error.
					Auto Offline Data Collection: Disabled.
Self-test execution status:      (   0)	The previous self-test routine completed
					without error or no self-test has ever 
					been run.
Total time to complete Offline 
data collection: 		( 4395) seconds.
Offline data collection
capabilities: 			 (0x7f) SMART execute Offline immediate.
					Auto Offline data collection on/off support.
					Abort Offline collection upon new
					command.
					Offline surface scan supported.
					Self-test supported.
					Conveyance Self-test supported.
					Selective Self-test supported.
SMART capabilities:            (0x0003)	Saves SMART data before entering
					power-saving mode.
					Supports SMART auto save timer.
Error logging capability:        (0x01)	Error logging supported.
					General Purpose Logging supported.
Short self-test routine 
recommended polling time: 	 (   1) minutes.
Extended self-test routine
recommended polling time: 	 (  48) minutes.
Conveyance self-test routine
recommended polling time: 	 (   2) minutes.
SCT capabilities: 	       (0x0025)	SCT Status supported.
					SCT Data Table supported.

--------------------------
stevecos@research:~$ 
stevecos@research:~$ sudo apt update && sudo apt install -y f3
Hit:1 http://nz.archive.ubuntu.com/ubuntu noble InRelease
Hit:2 http://nz.archive.ubuntu.com/ubuntu noble-updates InRelease                                                                           
Hit:3 http://nz.archive.ubuntu.com/ubuntu noble-backports InRelease                                                                         
Hit:4 https://packages.microsoft.com/repos/code stable InRelease                                                                                                                     
Get:5 https://dl.google.com/linux/chrome-stable/deb stable InRelease [2548 B]                                                                                           
Get:6 http://security.ubuntu.com/ubuntu noble-security InRelease [126 kB]                                                 
Get:7 https://dl.google.com/linux/chrome-stable/deb stable/main amd64 Packages [1406 B]                                 
Hit:8 https://ppa.launchpadcontent.net/mozillateam/ppa/ubuntu noble InRelease                                           
Hit:9 https://ppa.launchpadcontent.net/x2go/stable/ubuntu noble InRelease
Get:10 http://security.ubuntu.com/ubuntu noble-security/main amd64 Packages [1310 kB]
Get:11 http://security.ubuntu.com/ubuntu noble-security/main Translation-en [259 kB]
Get:12 http://security.ubuntu.com/ubuntu noble-security/main amd64 Components [55.0 kB]                                                                                              
Get:13 http://security.ubuntu.com/ubuntu noble-security/universe amd64 Packages [1289 kB]                                                                                            
Get:14 http://security.ubuntu.com/ubuntu noble-security/universe amd64 Components [76.8 kB]                                                                                          
Fetched 3120 kB in 7s (472 kB/s)                                                                                                                                                     
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
63 packages can be upgraded. Run 'apt list --upgradable' to see them.
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following packages were automatically installed and are no longer required:
  epiphany-browser-data libgranite-7-7 libgranite-7-common libjavascriptcoregtk-6.0-1 libportal-gtk4-1 libportal1 libwebkitgtk-6.0-4
Use 'sudo apt autoremove' to remove them.
The following NEW packages will be installed:
  f3
0 upgraded, 1 newly installed, 0 to remove and 63 not upgraded.
Need to get 51.4 kB of archives.
After this operation, 187 kB of additional disk space will be used.
Get:1 http://nz.archive.ubuntu.com/ubuntu noble/universe amd64 f3 amd64 8.0-2build2 [51.4 kB]
Fetched 51.4 kB in 0s (1255 kB/s)
debconf: delaying package configuration, since apt-utils is not installed
Selecting previously unselected package f3.
(Reading database ... 466385 files and directories currently installed.)
Preparing to unpack .../f3_8.0-2build2_amd64.deb ...
Unpacking f3 (8.0-2build2) ...
Setting up f3 (8.0-2build2) ...
Processing triggers for man-db (2.12.0-4build2) ...
Scanning processes...                                                                                                                                                                 
Scanning candidates...                                                                                                                                                                
Scanning processor microcode...                                                                                                                                                       
Scanning linux images...                                                                                                                                                              

Pending kernel upgrade!
Running kernel version:
  6.8.0-151-generic
Diagnostics:
  The currently running kernel version is not the expected kernel version 6.8.0-155-generic.

Restarting the system to load the new kernel will not be handled automatically, so you should consider rebooting.

The processor microcode seems to be up-to-date.

Restarting services...

Service restarts being deferred:
 systemctl restart NetworkManager.service
 /etc/needrestart/restart.d/dbus.service
 systemctl restart getty@tty1.service
 systemctl restart systemd-logind.service
 systemctl restart unattended-upgrades.service
 systemctl restart wpa_supplicant.service

No containers need to be restarted.

User sessions running outdated binaries:
 stevecos @ user manager service: systemd[1351]

No VM guests are running outdated hypervisor (qemu) binaries on this host.
stevecos@research:~$ sudo umount /dev/sdd*
umount: /dev/sdd: not mounted.
umount: /dev/sdd1: not mounted.
umount: /dev/sdd2: not mounted.
stevecos@research:~$ df
Filesystem                         1K-blocks       Used  Available Use% Mounted on
tmpfs                                3274220       1512    3272708   1% /run
/dev/mapper/ubuntu--vg-ubuntu--lv  102626232   75617896   21749072  78% /
tmpfs                               16371096          0   16371096   0% /dev/shm
tmpfs                                   5120          0       5120   0% /run/lock
/dev/sda2                            1992552     204560    1666752  11% /boot
/dev/mapper/ubuntu--vg-uniback     124884380   52616664   65877752  45% /mnt
/dev/sdb2                         3363935312 1925040584 1267941512  61% /mnt/mass
/dev/sdb1                          479492784      46488  455015912   1% /mnt/mirror
tmpfs                                3274216         88    3274128   1% /run/user/1001
/dev/sdc2                          122849604   30872072   91977532  26% /mnt/sdc2
stevecos@research:~$ sudo umount /dev/sdc*
umount: /dev/sdc: not mounted.
umount: /dev/sdc1: not mounted.
stevecos@research:~$ 
stevecos@research:~$ 
stevecos@research:~$ screen
[screen is terminating]
stevecos@research:~$ whereis terminal
terminal:
stevecos@research:~$ whereis term
term:
stevecos@research:~$ whereis xterm
xterm: /usr/bin/xterm
stevecos@research:~$ echo $XDG_CURRENT_DESKTOP

stevecos@research:~$ wmctl -m
-bash: wmctl: command not found
stevecos@research:~$ neofetch
-bash: neofetch: command not found
stevecos@research:~$ fastfetch
-bash: fastfetch: command not found
stevecos@research:~$ ps -e | grep -iE 'gnome|kde|xfce|mate'
     63 ?        00:00:00 kdevtmpfs
stevecos@research:~$ xprop
^C
stevecos@research:~$ xprop -root _NET_WM_NAME
_NET_WM_NAME:  not found.
stevecos@research:~$ xprop -root 
_NET_ACTIVE_WINDOW(WINDOW): window id # 0x600003
XIM_SERVERS(ATOM) = @server=ibus
GDK_VISUALS(INTEGER) = 876, 711
_NET_CLIENT_LIST_STACKING(WINDOW): window id # 
_NET_CLIENT_LIST(WINDOW): window id # 
_NET_WORKAREA(CARDINAL) = 134, 64, 6778, 2096, 134, 64, 6778, 2096
_GTK_WORKAREAS_D1(CARDINAL) = 134, 64, 2938, 1664, 3072, 0, 3840, 2160
_GTK_WORKAREAS_D0(CARDINAL) = 134, 64, 2938, 1664, 3072, 0, 3840, 2160
_NET_DESKTOP_NAMES(UTF8_STRING) = "Workspace 1", "Workspace 2"
_NET_SHOWING_DESKTOP(CARDINAL) = 0
_NET_NUMBER_OF_DESKTOPS(CARDINAL) = 2
_NET_DESKTOP_GEOMETRY(CARDINAL) = 6912, 2160
_NET_DESKTOP_VIEWPORT(CARDINAL) = 0, 0
_NET_SUPPORTING_WM_CHECK(WINDOW): window id # 0x600001
_NET_SUPPORTED(ATOM) = _NET_WM_NAME, _NET_CLOSE_WINDOW, _NET_WM_STATE, _NET_WM_STATE_MAXIMIZED_HORZ, _NET_WM_STATE_MAXIMIZED_VERT, _NET_WM_DESKTOP, _NET_NUMBER_OF_DESKTOPS, _NET_CURRENT_DESKTOP, _NET_WM_WINDOW_TYPE, _NET_WM_WINDOW_TYPE_DESKTOP, _NET_WM_WINDOW_TYPE_DOCK, _NET_WM_WINDOW_TYPE_TOOLBAR, _NET_WM_WINDOW_TYPE_MENU, _NET_WM_WINDOW_TYPE_UTILITY, _NET_WM_WINDOW_TYPE_SPLASH, _NET_WM_WINDOW_TYPE_DIALOG, _NET_WM_WINDOW_TYPE_DROPDOWN_MENU, _NET_WM_WINDOW_TYPE_POPUP_MENU, _NET_WM_WINDOW_TYPE_TOOLTIP, _NET_WM_WINDOW_TYPE_NOTIFICATION, _NET_WM_WINDOW_TYPE_COMBO, _NET_WM_WINDOW_TYPE_DND, _NET_WM_WINDOW_TYPE_NORMAL, _NET_WM_STATE_MODAL, _NET_CLIENT_LIST, _NET_CLIENT_LIST_STACKING, _NET_WM_STATE_SKIP_TASKBAR, _NET_WM_STATE_SKIP_PAGER, _NET_WM_ICON, _NET_WM_ICON_GEOMETRY, _NET_WM_MOVERESIZE, _NET_ACTIVE_WINDOW, _NET_WM_STRUT, _NET_WM_STATE_HIDDEN, _NET_WM_STATE_FULLSCREEN, _NET_WM_PING, _NET_WM_PID, _NET_WORKAREA, _NET_SHOWING_DESKTOP, _NET_DESKTOP_LAYOUT, _NET_DESKTOP_NAMES, _NET_WM_ALLOWED_ACTIONS, _NET_WM_ACTION_MOVE, _NET_WM_ACTION_RESIZE, _NET_WM_ACTION_SHADE, _NET_WM_ACTION_STICK, _NET_WM_ACTION_MAXIMIZE_HORZ, _NET_WM_ACTION_MAXIMIZE_VERT, _NET_WM_ACTION_CHANGE_DESKTOP, _NET_WM_ACTION_CLOSE, _NET_WM_STATE_ABOVE, _NET_WM_STATE_BELOW, _NET_STARTUP_ID, _NET_WM_STRUT_PARTIAL, _NET_WM_ACTION_FULLSCREEN, _NET_WM_ACTION_MINIMIZE, _NET_FRAME_EXTENTS, _NET_REQUEST_FRAME_EXTENTS, _NET_WM_USER_TIME, _NET_WM_STATE_DEMANDS_ATTENTION, _NET_MOVERESIZE_WINDOW, _NET_DESKTOP_GEOMETRY, _NET_DESKTOP_VIEWPORT, _NET_WM_USER_TIME_WINDOW, _NET_WM_ACTION_ABOVE, _NET_WM_ACTION_BELOW, _NET_WM_STATE_STICKY, _NET_WM_FULLSCREEN_MONITORS, _NET_WM_STATE_FOCUSED, _NET_WM_BYPASS_COMPOSITOR, _NET_WM_OPAQUE_REGION, _NET_WM_FRAME_DRAWN, _NET_WM_FRAME_TIMINGS, _NET_WM_WINDOW_OPACITY, _NET_WM_WINDOW_TAG, _NET_RESTACK_WINDOW, _GTK_FRAME_EXTENTS, _GTK_SHOW_WINDOW_MENU, _GTK_EDGE_CONSTRAINTS, _GTK_WORKAREAS
WM_ICON_SIZE(CARDINAL):
		minimum icon size: 32 by 32
		maximum icon size: 32 by 32
		incremental size change: 0 by 0
AT_SPI_BUS(STRING) = "unix:path=/run/user/1001/at-spi/bus,guid=6bc7ac1d3c5474e52c58fad26b1ae8a2"
RESOURCE_MANAGER(STRING) = "*customization:\t-color\nXcursor.size:\t48\nXcursor.theme:\tYaru\nXft.antialias:\t1\nXft.dpi:\t192\nXft.hinting:\t1\nXft.hintstyle:\thintslight\nXft.rgba:\trgb\n"
_XKB_RULES_NAMES(STRING) = "evdev", "pc105", "us", "", ""
stevecos@research:~$ env
SHELL=/bin/bash
LC_ADDRESS=C.UTF-8
LC_NAME=C.UTF-8
LC_MONETARY=C.UTF-8
PWD=/home/stevecos
LOGNAME=stevecos
XDG_SESSION_TYPE=tty
HOME=/home/stevecos
LANG=C.UTF-8
LC_PAPER=C.UTF-8
SSH_CONNECTION=192.168.80.224 56176 192.168.80.16 22
XDG_SESSION_CLASS=user
TERM=xterm-256color
LC_IDENTIFICATION=C.UTF-8
USER=stevecos
DISPLAY=localhost:10.0
SHLVL=1
LC_TELEPHONE=C.UTF-8
LC_MEASUREMENT=C.UTF-8
XDG_SESSION_ID=4272
XDG_RUNTIME_DIR=/run/user/1001
SSH_CLIENT=192.168.80.224 56176 22
LC_TIME=C.UTF-8
XDG_DATA_DIRS=/usr/share/gnome:/usr/local/share:/usr/share:/var/lib/snapd/desktop
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/1001/bus
SSH_TTY=/dev/pts/0
LC_NUMERIC=C.UTF-8
_=/usr/bin/env
stevecos@research:~$ systemctl --user restart udg-desktop-portal
Failed to restart udg-desktop-portal.service: Unit udg-desktop-portal.service not found.
stevecos@research:~$ ptyxis &
[1] 972630
stevecos@research:~$ -bash: ptyxis: command not found
stevecos@research:~$ gnome-
gnome-disk-image-mounter   gnome-keyring              gnome-menus-blacklist      gnome-screensaver-command  gnome-session-inhibit      gnome-www-browser          
gnome-disks                gnome-keyring-3            gnome-power-statistics     gnome-screenshot           gnome-session-properties   
gnome-help                 gnome-keyring-daemon       gnome-screensaver          gnome-session              gnome-session-quit         
stevecos@research:~$ sudo apt install && sudo apt install -y ptyxis
[sudo] password for stevecos: 
Sorry, try again.
[sudo] password for stevecos: 
Sorry, try again.
[sudo] password for stevecos: 
sudo: 3 incorrect password attempts
[1]+  Exit 127                ptyxis
stevecos@research:~$ 
stevecos@research:~$ 
stevecos@research:~$ 
stevecos@research:~$ 

    Use code with caution.

Option 2: Quick Destructive Probe (Fastest)
If you want a faster test that checks true capacity and controller stability without formatting or mounting filesystems, use f3probe on each unmounted raw drive:
bash

sudo umount /dev/sdd* 2>/dev/null && sudo f3probe --destructive --time-ops /dev/sdd
sudo umount /dev/sdc* 2>/dev/null && sudo f3probe --destructive --time-ops /dev/sdc

Use code with caution.
Option 3: Sustained Speed & Heat Test (fio)
To check if your Intel 180 GB SSD or USB adapter throttles or disconnects under heavy random I/O, run a 60-second fio workload against a test file on the mounted drive (from Option 1):
bash

fio --name=ssd_stress --directory=/mnt/test_sdc --ioengine=libaio --iodepth=16 \
    --rw=randrw --rwmixread=70 --bs=4k --direct=1 --size=4G --numjobs=2 \
    --runtime=60 --time_based --group_reporting && rm -f /mnt/test_sdc/ssd_stress*

Use code with caution.
If you run these tests and get any kernel dmesg errors or f3read corrupted sector counts, paste the output here and I can help determine whether the fault is the SSD itself or your M.2-to-SATA-to-USB adapter chain.
Ask about
`````
