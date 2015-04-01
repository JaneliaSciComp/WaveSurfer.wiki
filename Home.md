## Roadmap 

April 1, 2015

Currently, Adam is theoretically working on timed digital input, but in practice is mostly fixing bugs as they get discovered by Hidehiko, Jianing, and Ben.  Ben is working on spike raster display vs lap position for Magee Lab, especially in the context of Xinyu's VR rig.


### Adam's current tasks

1. Support for Axon Multiclamp amplifiers.  (Done.)

1. Saving of stimulus information to the data file header.  (Done.)

1. Ability to trigger fixed-length stimuli while acquiring continuously.  (Done.)

1. User hook function that fires when new data is available.  (Done.)

1. Caching of recent data in main memory for use by user hook functions.  (Done.)

1. Timed digital output.  (Done.)

1. Untimed digitial output.  (On hold.)

1. Timed digital input.  (In progress.)

1. Untimed digital input.

1. Multiboard support.

1. Implement hook function that determines the minimum current required to fire a cell.  (For Minoru.)

1. Ability to terminate a trial when a TTL edge is received.  (For Jeff/Karel.)

### Ben's current tasks

1. Write user hook function to display spike raster vs lap position for Magee Lab.  (In progress.)

1. Add ability to output arbitrary sampled data.  (Done.)

1. Implement spike-frequency calculator in the data available hook function, turn on an untimed digital output when spike frequency is above a threshold.  (For Jeff.)

1. Incorporate USB-based position information coming from a virtual reality system.  (In progress.  For Jeff.)



### Longer-term

One of the things that Jeff & Nelson would really like to see is better support for feedback loops operating on time scales down to ~1 ms.  The current architecture of Wavesurfer is not particularly well-suited to this, so we need to think about the best way to make this happen, without breaking all the things that are good about Wavesurfer now.  We have some ideas about this.



