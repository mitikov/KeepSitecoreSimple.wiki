## Agenda

The article shows how to figure out where the delay is coming from.

We'll try to understand the nature of the Experience Editor opening speed and potential steps to improve it.

The game plan is:
* Record the video showing what are threads doing
* Find the `slow` operation in the video
* Figure out what makes it slow

### Step uno - configure profiling

We'll use the PerfView developed by Microsoft performance architects