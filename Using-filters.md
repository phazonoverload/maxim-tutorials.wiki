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

**Step 1** - Output some white noise

<pre>
function playLoop() {
  this.output = <b>random(-0.5, 0.5)</b>;
}
</pre>

This will just output a random string of numbers, resulting in white noise

**Step 2** - Set up our filter object as a global variable

```
var myFilter = maximEx.filter();
```

**Step 3** - Pass the output through a filter

<pre>
function playLoop() {
  this.output = <b>myFilter.lowpass(</b>random(-0.5, 0.5)<b>, 500);</b>
}
</pre>

OR

<pre>
function playLoop() {
  this.output = <b>myFilter.highpass(</b>random(-0.5, 0.5)<b>, 500);</b>
}
</pre>

The first argument for the filter.lowpass or filter.highpass methods is for the output. The second is for the cutoff.

The lowpass filter will cutoff sounds which are higher than the second argument, which the highpass will do exactly the opposite and cut off sounds which are too low. 