**Step 0** - Set up your sample

```
var audio = new maximJs.maxiAudio();

function setup() {
  audio.play = playLoop;
  audio.init();
  sound = new maximJs.maxiSample();
  audio.loadSample("assets/piano.mp3", sound);
}

function playLoop() {
  if(sound.isReady()) {
    this.output = sound.play();
  } else {
    this.output = 0;
  }
}
```