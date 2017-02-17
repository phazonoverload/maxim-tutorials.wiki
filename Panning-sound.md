Note: we need to include maxiExtras.js for this envelope to work.

This example will work with an oscillator or a sample. I am using an oscillator here, but the steps are exactly the same regardless.

**Step 0** - Set up our audio context 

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

**Step 1** - Set up global variables required

<pre>
var audio = new maximJs.maxiAudio();
<b>var stereo = maximJs.maxiTools.getArrayAsVectorDbl([0,0]);
var mixer = new maximJs.maxiMix();
var panAmount = 0.5;</b>
</pre>

mixer is the object which will handle the panning, and panAmount will determine how much output is coming from each speaker. 

**Step 2** - Tell our audio context how many channels we have

<pre>
function setup() {
  audio.play = playLoop;
  audio.init();
  <b>audio.outputIsArray(true, 2);</b>
}
</pre>

**Step 3** - Use mixer in the play loop

<pre>
function playLoop() {
  <b>panner.stereo(random(-0.25, 0.25), stereo, panAmount);</b>
  this.output = 0;
}
</pre>

**Step 4** - Set out outputs (one for each channel)

<pre>
function playLoop() {
  panner.stereo(random(-0.25, 0.25), stereo, panAmount);
  <b>this.output[0] = stereo.get(0);
  this.output[1] = stereo.get(1);</b>
}
</pre>

You can now change panAmount to change the levels coming from each speaker. 0 is completely left, 1 is completely right, and 0.5 is even.