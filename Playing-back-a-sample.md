**Step 0** - Make sure we have our basic audio context set up 

```
var audio = new maximJs.maxiAudio();

function setup() {
  audio.play = playLoop;
  audio.init();
}
```

**Step 1** - Create a new maxiSample() object and load our sample, during setup. 

<pre>
function setup() {
  audio.play = playLoop;
  audio.init();
  <b>sound = new maximJs.maxiSample();
  <b>audio.loadSample("example.mp3", sound);</b>
}
</pre>

**Step 2** - Only start running logic in the loop if the audio file has fully loaded

```
function playLoop(){
  if(sound.isReady()) {
    // Magic here
  } else {
    this.output = 0;
  }
}
```

The else condition sets the volume to 0.

**Step 3** - Play your sample

<pre>
function playLoop(){
  if(sound.isReady() ) {
    <b>this.output = sound.play();</b>
  } else {
    this.output = 0;
  }
}
</pre>