The all purpose old-school sampler for Linux. Samplv1 is an all-digital polyphonic sampler synthesizer with stereo fx.
Features:
* a pure stand-alone JACK client with JACK-session, NSM (Non Session management) and both JACK MIDI and ALSA MIDI input support; 
* a LV2 instrument plug-in.

This sampler does take in mono and stereo samples, but the stereo samples are mixed into mono. This has to do with some settings using the LFO to be able to pan this mono (or mixed-stereo-to-mono sample) in a stereofield.
  
**2 different looping strategies**

Looping in Samplv1 is done by choosing one of the two different methods. If one method does not produce the loop you like or produce a click in the looped sound, try the other one. This way, a perfect loop is guaranteed!
1.  Zero looping method - good for clearly pitched sounds. As close as possible to the loop values you choose, this method looks for zero crossings in the sample. 

_example zero method_

2.  Xfade method - the right choice for non-pitched sounds. The sample fade out/fade out system allows for fades with a maximum of 2000 samples.

_example xfade method_

It's also possible to use both methods at the same time.

**Env. Time**

- what is the purpose of this knob? Influences all ADSR release times?

**Fun with LFO**

- nearly granulating the sounds: 

_example_

**2 for the price of 1**

- examples to exploit the A and B option musically
- links to examples to be heard
- explain the left/right difference in LFO panning and volume

**Effects**

Chorus, flanger, phaser, delay, reverb are the main effects. There i also a compressor and a limiter that is turned on by default.

**NSM (Non Session management**
