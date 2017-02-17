This example will work with an any output. I am using an oscillator here, but the steps are exactly the same regardless.

**Step 0** - Set up basic oscillator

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

**Step 1** - Create an empty array and populate it with 512 values

<pre>
var audio = new maximJs.maxiAudio();
var osc = new maximJs.maxiOsc();
<b>var drawValues = [];</b>

function setup() {
  audio.play = playLoop;
  audio.init();
  <b>for(var i = 0; i < 512; i++) {
    drawValues.push(0);
  }</b>
}
</pre>

**Step 2** - Push an item in the array each time the play loop is run, then delete the oldest item

<pre>
function playLoop() {
  this.output = osc.sinewave(440);
  <b>drawValues.push(this.output);
  drawValues.shift();</b>
}
</pre>

**Step 3** - Setup the canvas

<pre>
function setup() {
  <b>createCanvas(windowWidth,windowHeight);</b>
  audio.play = playLoop;
  audio.init();
  for(var i = 0; i < 512; i++) {
    drawValues.push(0);
  }
}
</pre>

**Step 4** - Create the draw loop and draw each item in the array

```
function draw() {
  background(0);
  stroke(255);
  noFill();

  beginShape();
  for(var i = 0; i < 512; i++) {
    vertex(i * width/512, drawValues[i] * 200 + height/2);
  }
  endShape();
}
```