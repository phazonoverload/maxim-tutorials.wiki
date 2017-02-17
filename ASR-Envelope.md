Note: we need to include maxiExtras.js for this envelope to work.

This example will work with an oscillator or a sample. I am using an oscillator here, but the steps are exactly the same regardless.

**Step 0** - Set up our basic oscillator 

```
var audio = new maximJs.maxiAudio();
var osc = new maximJs.maxiOsc();

function setup() {
  audio.play = playLoop;
  audio.init();
}

function playLoop() {
  this.output = osc.sinewave(440);
}
```

**Step 1** - Set up our envelope object

<pre>
var audio = new maximJs.maxiAudio();
var osc = new maximJs.maxiOsc();
<b>var env = new maximEx.env();</b>
</pre>

**Step 2** - Set up our envelope's settings

<pre>
function playLoop() {
  this.output = osc.sinewave(440) <b>* env.asr(0.1, 2)</b>;
}
</pre>

The first argument is the attack time in seconds, and the second argument is the release time in seconds. 

**Step 3** - Trigger the envelope

```
function mousePressed() {
  env.trigger();
}
```

**Step 3** - Release the envelope

```
function mouseReleased() {
  env.release();
}
```