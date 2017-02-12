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

**Step 1** - Create a PitchStretch object as a global variable

```
var pitchStretcher = new maximJs.maxiPitchStretch();
```

**Step 2** - Create a conditional which only happens once, in the play loop

In this conditional, we will set the sample of our pitchStretcher object. We will use boolean logic to ensure this is only triggered once.

<pre>
// GLOBAL
var samplePlayerSet = false;

function playLoop() {
  <b>if(!samplePlayerSet) {
    pitchStretcher.setSample(sound);
    samplePlayerSet = true;
  }</b>

  if(sound.isReady()) {
    this.output = sound.play();  
  } else {
    this.output = 0;
  }
}
</pre>

**Step 3** - Play the pitchStretcher object

<pre>
function playLoop() {
  if(!samplePlayerSet) {
    pitchStretcher.setSample(sound);
    samplePlayerSet = true;
  }

  if(sound.isReady()) {
    this.output = <b>pitchStretcher.play(<u>0.5</u>, <u>2</u>, 0.1, 2, 0);</b>  
  } else {
    this.output = 0;
  }
}
</pre>

The first value controls pitch and the second is speed (where 0.5 is half and 2 is double).