## Beacon Findings

For the sensing evolution application, we will want to maximise responsiveness within the museum environment, while retaining adequate range and an acceptable battery life.

The estimote beacons can be programmed with different values for **Broadcasting Power** and **Advertising Interval**

### Broadcasting Power

Broadcasting power ultimately determines the maximum range at which the beacon can be detected. For the purposes of the Sensing Evolution project this can be kept quite low to preserve battery life. A 'weak' value of **-20dBm** still allows the beacon to be picked up at a range of 3-5m for our 'getting warm' indication. However, responsiveness does appear to suffer slightly on a (non-rigorous) inspection

### Advertising Frequency

This value should be set high to maximise responsiveness. However, with the sample iBeacons, the iOS app does not seem to pick up beacons unless their frequency is set to 500ms.

