Welcome to the `bingo-blower.js` wiki!

This page gives advice on using `bingo-blower.js` in an experiment, including with oTree.

# Controlling for the refresh rate

The balls move at the same speed whatever the screen refresh rate, from 20Hz up.
Only on slower screens, or on devices too slow to keep up, will the balls appear to move slower.

If you want to check, you can record your subjects' refresh rate.
Use the following JavaScript snippet:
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

`bingo-blower.js`, and the other libraries it depends on, might break on old browsers. You can also control for that.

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

# Preventing subjects from inferring the number of balls


## Making the number of balls harder to find in the code

The browser needs to know the number of balls to draw them.
So the number of balls is always somewhere in the page, and a subject who knows where to look can find it.

### Encoding the number of balls

If you do `blower.addBalls([1, 2, 3])`, subjects can in principle inspect the page and see the number of balls.
If you want to create ambiguity, this is far from ideal.

For this reason, `addBalls()` accepts a [base64](https://en.wikipedia.org/wiki/Base64)-encoded list.
For example, [`[1,2,3]` encoded into base64 becomes `WzEsMiwzXQ==`](https://www.base64encode.org/enc/[1,2,3]), which is less transparent, although possible to decode if someone recognises the base64 encoding.

### Keeping the blower out of the global scope

The blower itself can also reveal the number of balls.
If you write `let blower = new BingoBlower()` or `const blower = new BingoBlower()` at the top level of a `<script>`, `blower` is reachable from the browser console, and some browsers' developer tools can look inside it.

For a little more security, keep `blower` out of the global scope by wrapping your code in a function:

```
<script>
    (() => {
        const blower = new BingoBlower();
        blower.addBalls('WzEsMiwzXQ==');
        const button = document.getElementById('draw');
        button.addEventListener('click', async () => {
            button.disabled = true;
            const draw = await blower.drawBall();
            document.getElementById('result').textContent = draw.label;
        });
    })();
</script>
```

Everything that uses `blower` has to be inside the function.
In particular, `onclick="blower.drawBall()"` in your HTML will stop working: attach the listener inside the function with `addEventListener()` instead, as above.

This raises the effort needed to find the number of balls.


## Limiting what screenshots and pictures show

### Hiding the bingo-blower until the balls start moving

When balls are first added to the bingo-blower, they progressively gain speed as they are picked up by the wind at the bottom of the bingo-blower.
Thus, during the first few seconds, balls move slower and subjects could more easily count them.

If you're worried about that, use the `blurSeconds` option:

```
let blower = new BingoBlower({blurSeconds: 3});
```

The bingo-blower will appear blurry for the first 3 seconds.

### Frosting the edges

You can frost the edges of the bingo-blower, so that the balls there cannot be counted:

```
let blower = new BingoBlower({frostedEdges: true});
```

The edges are blurred and washed out to white, while the centre of the bingo-blower stays sharp.
Most balls spend most of their time near the walls and at the bottom of the bingo-blower, so the frosting hides many of them.
With the default setting, no picture ever shows every ball sharp: at most 6 out of 10 balls, 10 out of 30, or 14 out of 60.
The frosting and the balls scale with the bingo-blower's `width`, so a smaller or bigger bingo-blower hides the balls in the same way.
These figures are for balls without numbers, at the default `ballSize`, in the square bingo-blower.
A round bingo-blower (`shape: 'round'`) is frosted in a ring along its wall.
Numbered balls are bigger (`numberedBallSize`), so the frosting hides them differently.
The frosting blurs their numbers too.

You can fine-tune the frosting with `edgeBlur`, `edgeBand` and `edgeFrost` (see the [README](https://github.com/geoffreycastillo/bingo-blower-js#api)).

### Hiding the colours

You can hide the colours of the balls entirely, so that subjects see only black balls:

```
let blower = new BingoBlower({hiddenColours: true});
```

By default, the draw reveals only the ball drawn.
With `revealOnDraw: 'all'`, it reveals every ball before the target appears.
Screenshots show only black balls until the reveal.
The ball list is still in the page, so encode it and keep the blower out of the global scope, as above.
With the default, subjects see the colour of a ball only once it is drawn, so they cannot reload the page when a ball of the wrong colour is near the target.


## Detecting subjects who counted the balls

You can also try to detect subjects who counted the balls or tried to, and exclude them.

First, record how often subjects leave the page.
Subjects who leave the page may be switching to a screenshot tool, to an AI assistant, or to the developer tools.
It will not catch everything: for example, a screenshot taken with a keyboard shortcut may not make the subject leave the page.
```
<input type="hidden" name="focus_losses" id="focus_losses" value="0"/>

<script>
    window.addEventListener('blur', () => {
        const field = document.getElementById('focus_losses');
        field.value = Number(field.value) + 1;
    });
</script>
```
In oTree, add `focus_losses = models.IntegerField()` to the `Player` class and `'focus_losses'` to the page's `form_fields`.

Second, at the end of the experiment, you can elicit subjects' beliefs about the number of balls, incentivised or not.
If you incentivise it, do not announce it beforehand and do not show the bingo-blower again at that stage.
Otherwise, you would reward subjects for finding the number of balls.
With enough balls, a subject is unlikely to guess the exact number by chance, so an exact answer suggests they found it.


# Recording the ball drawn

`drawBall()` runs in the subject's browser, and the browser then tells your server which ball was drawn.
A subject can change what the browser sends.
For example, they can edit a hidden form field, or edit what you saved in the browser's storage (`localStorage`, cookies).
They can also reload the page to draw again if they see a ball of the wrong colour near the target.

If the ball drawn determines the payment:

- Send the result to the server as soon as `drawBall()` returns, and store it there.
- Accept only the first result: once a result is stored, ignore any other.
- Tell the server each time a draw starts. A subject who started more than one draw may have reloaded the page to draw again: flag them.
- On reload, show the result stored on the server. Never read it back from the browser's storage.
- Check that the result is one of the colours in the blower and, with numbered balls, one of the numbers of that colour.
- Compute the payment from the result stored on the server.

# Advice for oTree

The examples below use the oTree 5 format, with everything in the app's `__init__.py`.

## Recording OS, browser and FPS

This is what I use:
```
# __init__.py
class Player(BasePlayer):
    browser_name = models.StringField()
    browser_version = models.StringField()
    device = models.StringField()
    os_name = models.StringField()
    os_version = models.StringField()
    fps = models.FloatField()


class Introduction(Page):
    form_model = 'player'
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

## Encoding the list of balls in base64

To encode a python list in base64, you can use the function
```
import json
from base64 import b64encode

def encode_balls(ball_list):
    return b64encode(json.dumps(ball_list).encode('ascii')).decode('utf-8')
```
It works the same for numbered balls, e.g. `encode_balls([list(range(1, 11)), list(range(1, 11))])` for red balls numbered 1 to 10 and blue balls numbered 1 to 10.
Then pass the encoded list to the template with `js_vars`:
```
# __init__.py
class Task(Page):
    @staticmethod
    def js_vars(player):
        return dict(
            number_balls=encode_balls([1, 2, 3]),
        )

# template js
<script>
    (() => {
        const blower = new BingoBlower();
        blower.addBalls(js_vars.number_balls);
    })();
</script>
```

## Recording the ball drawn

Use a [live page](https://otree.readthedocs.io/en/latest/live.html) to send the ball drawn to the server as soon as the draw ends, as explained in [Recording the ball drawn](#recording-the-ball-drawn).
Do not put the ball drawn in a form field.

```
# __init__.py
class C(BaseConstants):
    NAME_IN_URL = 'payment'
    PLAYERS_PER_GROUP = None
    NUM_ROUNDS = 1
    COLOURS = ['red', 'blue', 'yellow']
    NUMBER_BALLS = [1, 2, 3]


class Player(BasePlayer):
    draw_attempts = models.IntegerField(initial=0)
    colour_drawn = models.StringField(initial='')


class Payment(Page):
    @staticmethod
    def js_vars(player):
        return dict(
            number_balls=encode_balls(C.NUMBER_BALLS),
            colour_drawn=player.colour_drawn,
        )

    @staticmethod
    def live_method(player, data):
        if player.colour_drawn != '':
            return
        if data == 'start':
            player.draw_attempts += 1
            return
        if data in C.COLOURS and player.draw_attempts > 0:
            player.colour_drawn = data
            return {player.id_in_group: player.colour_drawn}

# template html (no {{ next_button }})
<canvas id="world"></canvas>
<button type="button" id="draw">Draw a ball</button>
<p>The ball drawn is: <span id="result"></span></p>

# template js
<script>
    (() => {
        const blower = new BingoBlower();
        blower.addBalls(js_vars.number_balls);

        const button = document.getElementById('draw');
        if (js_vars.colour_drawn !== '') {
            button.disabled = true;
            liveRecv(js_vars.colour_drawn);
            return;
        }

        button.addEventListener('click', async () => {
            button.disabled = true;
            liveSend('start');
            const draw = await blower.drawBall();
            liveSend(draw.label);
        });
    })();

    function liveRecv(colourDrawn) {
        document.getElementById('result').textContent = colourDrawn;
        setTimeout(() => document.getElementById('form').submit(), 3000);
    }
</script>
```
The server keeps only the first valid colour it receives, and sends it back.
The page has no Next button: it moves on by itself 3 seconds after the server has confirmed the colour, so subjects cannot move on without drawing.
If a subject reloads the page during the draw, they can draw again, but `draw_attempts` will be more than 1, so you can flag them.
If they reload after the colour is stored, the page shows the stored colour and moves on.
Compute the payment from `player.colour_drawn`, for example in `before_next_page`.

### With numbered balls

With numbered balls, the server also needs the number, and should check that this colour has a ball with this number.
Starting from the example above:

- In `C`, list the numbers of each colour, e.g. `COLOURS = ['red', 'blue']` and `BALLS = [list(range(1, 11)), list(range(1, 11))]`, and pass `encode_balls(C.BALLS)` to the template.
- In `Player`, add `number_drawn = models.IntegerField(initial=0)`.
- In the template, send the number too: `liveSend({label: draw.label, number: draw.number})`.
- In `live_method`, replace the last check with:
```
        if not isinstance(data, dict) or player.draw_attempts == 0:
            return
        colour = data.get('label')
        number = data.get('number')
        if colour in C.COLOURS and number in C.BALLS[C.COLOURS.index(colour)]:
            player.colour_drawn = colour
            player.number_drawn = number
            return {player.id_in_group: f'{colour} {number}'}
```
- In `js_vars`, pass `colour_drawn=f'{player.colour_drawn} {player.number_drawn}' if player.colour_drawn != '' else ''`, so that a reload shows the number too.

Compute the payment from `player.colour_drawn` and `player.number_drawn`.
