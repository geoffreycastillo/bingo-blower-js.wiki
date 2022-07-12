`bingo-blower.js`, like all JavaScript, runs in your subjects' browser, so you can never be absolutely sure that for them it will look like exactly like on your own screen.
Therefore, my advice is to record what you can and control for it later on.

# Controlling for the refresh rate

To get your subjects' refresh rate, use the following JavaScript snippet:
```
<script>
    let previousTimestamp, divFPS;

    const raf = window.requestAnimationFrame || window.mozRequestAnimationFrame ||
        window.webkitRequestAnimationFrame || window.msRequestAnimationFrame;

    let frame = 0;
    const rafLoop = timestamp => {
        frame++;
        let interval = timestamp - previousTimestamp;
        let fps = Math.round(1000 / interval);
        // insert code here to record fps
        previousTimestamp = timestamp;
        if (frame < 200) {
            raf(rafLoop);
        }
    };

    // This is run first to set the previousTimestamp variable with an initial value, and then call the rafLoop function.
    raf(timestamp => {
        previousTimestamp = timestamp;
        raf(rafLoop);
    });
</script>
```

# Controlling for the OS and browser

To get your subjects' OS and browser, you can use [`UAParser.js`](https://github.com/faisalman/ua-parser-js), for example like this:
```
<script src="https://cdn.jsdelivr.net/npm/ua-parser-js@1.0.2/src/ua-parser.min.js"></script>
<script>
    let parser = new UAParser();
    let result = parser.getResult();
    // insert code here to record what you need, for example: 
    // result.browser.name, result.browser.version, result.os.name, result.os.version, result.device.type
</script>
```

# Encoding the ball number
 
If you do `blower.addBalls([1, 2, 3])`, subjects can in principle inspect the page and see the number of balls.
If you want to create ambiguity, this is far from ideal.

For this reason, `addBalls()` accepts a [base64](https://en.wikipedia.org/wiki/Base64)-encoded list.
For example, [`[1,2,3]` encoded into base64 becomes `WzEsMiwzXQ==`](https://www.base64encode.org/enc/[1,2,3]), which is less transparent.