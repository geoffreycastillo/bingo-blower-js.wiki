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

# oTree

In oTree, this is what I usually do to record OS, browser and FPS:
```
# models.py 
browser_name = models.StringField()
browser_version = models.StringField()
device = models.StringField()
os_name = models.StringField()
os_version = models.StringField()
fps = models.FloatField()

# pages.py
form_fields = ['browser_name', 'browser_version', 'device', 'os_name', 'os_version', 'fps']

# template js
<script src="https://cdn.jsdelivr.net/npm/ua-parser-js@1.0.2/src/ua-parser.min.js"></script>

<script>
    let parser = new UAParser();
    let result = parser.getResult();
    document.getElementById('browser_name').value = result.browser.name;
    document.getElementById('browser_version').value = result.browser.version;
    document.getElementById('os_name').value = result.os.name;
    document.getElementById('os_version').value = result.os.version;
    document.getElementById('device').value = result.device.type;
</script>

<script>
    let previousTimestamp, divFPS;

    const raf = window.requestAnimationFrame || window.mozRequestAnimationFrame ||
        window.webkitRequestAnimationFrame || window.msRequestAnimationFrame;

    let frame = 0;
    const rafLoop = timestamp => {
        frame++;
        let interval = timestamp - previousTimestamp;
        document.getElementById('fps').value = Math.round(1000 / interval);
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

# template html
<input type="hidden" name="browser_name" id="browser_name"/>
<input type="hidden" name="browser_version" id="browser_version"/>
<input type="hidden" name="device" id="device"/>
<input type="hidden" name="os_name" id="os_name"/>
<input type="hidden" name="os_version" id="os_version"/>
<input type="hidden" name="fps" id="fps"/>
```
Add it early in the experiment (introduction, consent form...).

To encode a python list in base64, you can use the function
```
import json
from base64 import b64encode

def encode_balls(ball_list):
    return b64encode(json.dumps(ball_list).encode('ascii')).decode('utf-8')
```
Then you can do
```
# pages.py
def vars_for_template(self):
    return {
        'number_balls': encode_balls([1, 2, 3])
    }

# template js
<script>
    let blower = new BingoBlower();
    blower.addBalls({{ number_balls|json }});
</script>
```

