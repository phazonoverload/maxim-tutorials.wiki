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

**Step 1** - Set up a series of arrays as global variables

```
var oscs = [];
var freqs = [];
var amps = [];
var fundamental = 100;
```

Later, we'll push oscillators, frequencies and amplitudes into the three arrays. The fundamental is the multiple that our sinewaves will differ by. 

**Step 2** - Push objects to our three arrays

<pre>
function setup() {
  audio.play = playLoop;
  audio.init();

  <b>for(var i = 0; i < 10; i++) {
    oscs.push(new maximJs.maxiOsc());
    freqs.push(fundamental + fundamental * i);
    amps.push(1/(i+1));
  }</b>
}
</pre>

Each frequency will be 100 more than the last. Each amplitude will be less than the last.

**Step 3** - Play all of our oscillators at the same time

<pre>
function playLoop() {
  var sum = 0;

  for(var i = 0; i < 10; i++) {
    sum += oscs[i].sinewave(freqs[i]) * amps[i];
  }

  this.output = sum / 10;
}
</pre>

For each item in the array, we're adding it's value (altered by the corresponding frequency and amplitude) to teh sum variable. We're then playing the sum variable having divided it by 10, so it never clips. 