**Step 0** - Set up our sample with the output playing once only

```
var audio = new maximJs.maxiAudio();

function setup() {
  audio.play = playLoop;
  audio.init();
  sound = new maximJs.maxiSample();
  audio.loadSample("assets/kick.mp3", sound);
}

function playLoop() {

  if(sound.isReady()) {
    this.output = sound.playOnce();
  } else {
    this.output = 0;
  }
}
```

**Step 1** - Create a Delayline object as a global variable

```
var delay = new maximJs.maxiDelayline();
```

**Step 2** - Feed the sound through the delay

<pre>
function playLoop() {
  if(sound.isReady()) {
    this.output = <b>delay.dl(sound.playOnce(), (<u>1</u> * 44100), 1);</b>
  } else {
    this.output = 0;
  }
}
</pre>

Assuming our sample rate is 44100, change the underlined value to how long you want to delay to be (in seconds). If you play this now, the audio will play repeatedly with a one-second delay. 