In order to use an oscillator for modulation, we'll require two oscillators. The first will modulate the amplitude, and it is called the 'modulator'. The second is the 'carrier', and it will take the output of the modulator and apply it to the audio player. 

**Step 0** - Set up our oscillator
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

**Step 1** - Set up our modulator oscillator
<pre>
var audio = new maximJs.maxiAudio();
var osc = new maximJs.maxiOsc();
<b>var ampMod = new maximJs.maxiOsc();</b>
</pre>

**Step 2** - Make value of modulator a stream between 0 and 1

function playLoop() {

}