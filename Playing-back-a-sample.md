**Step 0** - Make sure we have our basic audio context set up 

```
var audio = new maximJs.maxiAudio();

function setup() {
  audio.play = playLoop;
  audio.init();
}
```

**Step 1** - Load our sample in to our audio context, during setup. 

<pre>
function setup() {
  audio.play = playLoop;
  audio.init();
  <b>audio.loadSample("example.mp3", audio);</b>
}
</pre>

**Step 2** - Only start running logic in the loop if the audio file has fully loaded

```
function playLoop(){
  if(loopingPlayer.isReady() ) {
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
  if(loopingPlayer.isReady() ) {
    <b>this.output = audio.play();</b>
  } else {
    this.output = 0;
  }
}
</pre>