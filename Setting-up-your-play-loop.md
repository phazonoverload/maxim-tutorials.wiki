**Step 1** - Firstly, set up a global variable which will contain the audio context. Here, I call it `audio`
    
```
var audio = new maximJs.maxiAudio();
```

**Step 2** - In setup, set the name of the play loop function

```
function setup() {
  audio.play = playLoop;
}
```

**Step 3** - In setup, you should also initialize the audio context

```
function setup() {
  audio.play = playLoop;
  audio.init();
}
```

**Step 4** - Time to create the play loop. It's incredibly important that it's the same name provided in step 2. 

```
function playLoop() {
}
```

*Note: This loop will be run super quickly. It's important that we keep it process-light.*

**Step 5** - Make sure there is an output in the playLoop()

```
function playLoop() {
  this.output = 0; 
}
```

This will contain our stream of numbers which should be outputted. 

The value should only ever be between 0 and 1. 

Go have fun! 