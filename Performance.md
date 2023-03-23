# Performance
Throughput testing was carried out to determine the maximum poll rate in Hz. [Commit 1734007](https://github.com/epicecu/programmor-adapters/commit/17340070065237c7329bb7575d2ee5517f774aef).

## Adapter
- It seems that the Python code is able to make a round trip to a Teensy 4.1 development board running the test_e2e firmware around 21 - 23ms or 47.62 - 43.48Hz.

## Test HMI
- The Vue application is able to receive message from the adapter at a maximum rate of 66.66ms or 15Hz