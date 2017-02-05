Setting up an oscillator is super easy. 

**Step 0** - Set up our usual audio context:

```
var audio = new maximJs.maxiAudio();

function setup() {
  audio.play = playLoop;
  audio.init();
}

function playLoop() {
  this.output = 0;
}
```

**Step 1** - Create an oscillator object as a global variable

```
var osc = new maximJs.maxiOsc();
```

**Step 2** - Output a wave at a set frequency

<pre>
function playLoop() {
  this.output = <b>osc.sinewave(440);</b>
}
</pre>

This will output a sinewave oscillating at 440 Hz.

For reference, the audible hearing range is between 20 Hz and 20,000 Hz.