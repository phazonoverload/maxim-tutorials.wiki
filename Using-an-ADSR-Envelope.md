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

**Step 1** - Create our envelope object as a global variable

```
var env = new maximJs.maxiEnv();
```

**Step 2** - Set our envelope configuration in setup

<pre>
function setup() {
  audio.play = playLoop;
  audio.init();

  <b>env.setAttack(10);
  env.setDecay(200);
  env.setSustain(0.5);
  env.setRelease(3000);</b>
}
</pre>

Note that all env configurations are set in milliseconds, apart from sustain which is a level between 0 and 1.

**Step 3** - Have a trigger which creates a value of 0 or 1. 

When we use our envelope in the next step, we'll need to provide a changing value as one of the parameters to trigger the attack and the release. When the value becomes 1, the attack starts, and when it becomes 0 the release starts. Let's use `mousePressed()` and `mouseReleased()` to change a global variable we'll create called `trig` to achieve this.

```
// GLOBAL
var trig = 0;

function mousePressed() {
  trig = 1;
}

function mouseReleased() {
  trig = 0;
}
```

**Step 4** - Use our envelope

<pre>
function playLoop() {
  this.output = osc.sinewave(440) <b>* env.adsr(1, trig)</b>;
}
</pre>

As you can see, we multiply the output by the envelope, which controls the volume. The first parameter is the overall level of the envelope - and should be set between 0 and 1. The second parameter is the trigger - the attack will start when it's value is 1 and the release will start when it's value is 0. 