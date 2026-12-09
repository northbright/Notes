# Short Generic Test will Fail if HDD is Turned Off when Windows Goes into Sleep Mode

## Problem
* Run SeaTools > Select a Seagate HDD
* Run Quick Tests > Short Generic Test
* It fails after 20 minutes

## Root Cause
* "Short Generic Test" still takes a long time for a large capacity HDD(e.g. 16TB)
* Windows goes into sleep mode and turn off hdd power and test fails

## Solution
Set "Never" for "Turn off hard disk after" in Settings > Power Options.
