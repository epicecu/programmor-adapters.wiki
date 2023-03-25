# Performance
Throughput testing was carried out to determine the maximum poll rate in Hz. [Commit 5cf5392](https://github.com/epicecu/programmor-adapters/commit/5cf539224c93d32da66026ad8795d00efae03b9e).

## Adapter
- It seems that the Python code is able to request and receive a message from a Teensy 4.1 development board running the test_e2e firmware around 21 - 23ms or 47.62 - 43.48Hz. Note that a message currently takes two 64 byte frames to deliver a request message and another two frames to receive a response, hence a single share/common message request needs 4x 64 byte USB frames to complete the transaction. A single USB interaction may take around 5.5ms to complete.

## Test HMI
- The Vue application is able to receive messages from the adapter at a maximum rate of 7Hz or an interval of 143ms

## Websocket
- The connection seems drop if too many messages are backed up and waiting to emit, for example if 10hz is selected and the HMI on receives at 7Hz then the connection will drop after some time.