We'll be using the phasor to control playback speed, and have more granularity as to how often we can play sounds. 

**Step 0** - Set up your sample

```
var audio = new maximJs.maxiAudio();

function setup() {
  audio.play = playLoop;
  audio.init();
  sound = new maximJs.maxiSample();
  audio.loadSample("assets/click.mp3", sound);
}
```

**Step 1** - Set up the global variables required

We'll step through what each of these do further in the tutorial.

```
var timer = new maximJs.maxiOsc();
var currentCount;
var isTriggered;
var playhead;
```

**Step 2** - Set up the metronome (playhead) speed and counter in the play loop

```
function playLoop(){
  currentCount = timer.phasor(8);
  if(currentCount < 0.5 && isTriggered === false) {
    playhead = (playhead+1)%16;
    isTriggered = true;
  } else if (currentCount > 0.5) {
    isTriggered = false;
  }
}
```

Let's run through this line by line:

1. currentCount gets set to timer.phasor(8). This creates 8 linear ramps which goes between 0 and 1 at a frequency of 8 times a second. If you were to play a click each ramp, that click would play 8 times a second. 
2. This if statement checks if the current value of the ramp is less than 0.5 and that isTriggered is set to false.
3. Playhead will be a value between 0 and 15, and will reset every 16 beats. This means we have 4 bars (16 beats) that we can use. 
4. We set isTriggered to true. This means that any code in this if statement will only happen once per beat (such as the playhead value increasing).
5. During the else if statement, we set isTriggered back to false so this loop can repeat each beat.

**Step 3** - Use the playhead to trigger the sample on specific beats

<pre>
if(currentCount < 0.5 && !isTriggered) {
  playhead = (playhead+1)%16;
  isTriggered = true;

  <b>if(playhead % 4 == 0) {
    sound.trigger();
  }</b>

} else if (currentCount > 0.5) {
  isTriggered = false;
}
</pre>

**Step 4** - Use playOnce() to play the sound only once every trigger

<pre>
function playLoop(){
  currentCount = timer.phasor(8);

  if(currentCount < 0.5 && !isTriggered) {
    playhead = (playhead+1)%16;
    isTriggered = true;

    if(playhead % 2 == 0) {
      sound.trigger();
    }

  } else if (currentCount > 0.5) {
    isTriggered = false;
  }

  <b>this.output = sound.playOnce();</b>
}
</pre>

The sound will now play only once every 4 beats. 