<a name="BingoBlower"></a>

## BingoBlower
**See**: [https://brm.io/matter-js/docs/classes/Body.html](https://brm.io/matter-js/docs/classes/Body.html) for details on density, friction, frictionAir, frictionStatic, restitution  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| balls | <code>Array.&lt;Array.&lt;number, string, string&gt;&gt;</code> | List of lists [number of balls, CSS ball colour, human ball colour] |


* [BingoBlower](#BingoBlower)
    * [new BingoBlower(options)](#new_BingoBlower_new)
    * [.addMouseControl()](#BingoBlower+addMouseControl)
    * [.removeMouseControl()](#BingoBlower+removeMouseControl)
    * [.addBalls(ballList, [colours])](#BingoBlower+addBalls)
    * [.reset()](#BingoBlower+reset)
    * [.drawBall()](#BingoBlower+drawBall) ⇒ <code>Promise.&lt;Object&gt;</code> \| <code>string</code> \| <code>string</code>

<a name="new_BingoBlower_new"></a>

### new BingoBlower(options)
Instantiates the virtual bingo-blower.

**Params**

- options <code>Object</code>
    - [.el] <code>string</code> <code> = &quot;&#x27;world&#x27;&quot;</code> - Element where bingo-blower will be inserted
    - [.width] <code>number</code> <code> = 500</code> - Width of the bingo-blower
    - [.height] <code>number</code> <code> = 500</code> - Height of the bingo-blower
    - [.wallWidth] <code>number</code> <code> = 60</code> - Width of the walls
    - [.ballSize] <code>number</code> <code> = 10</code> - Size of the balls
    - [.density] <code>number</code> <code> = 0.004</code> - Density of the balls
    - [.friction] <code>number</code> <code> = 0.02</code> - Friction of the balls
    - [.frictionAir] <code>number</code> <code> = 0.001</code> - Air resistance of the balls
    - [.frictionStatic] <code>number</code> <code> = 0.001</code> - How much force it takes to move the balls again when they are stationary
    - [.restitution] <code>number</code> <code> = 0.7</code> - Bounciness of the balls
    - [.windForce] <code>number</code> <code> = 9e-4</code> - How strong the air blows at the bottom of the blower
    - [.targetColour] <code>string</code> <code> = &quot;&#x27;LightGray&#x27;&quot;</code> - Colour of the target
    - [.targetWidth] <code>number</code> <code> = 50</code> - Width of the target
    - [.targetThickness] <code>number</code> <code> = 10</code> - Thickness of the target
    - [.drawnBallHighlight] <code>string</code> <code> = &quot;&#x27;Black&#x27;&quot;</code> - Colour of the circle surrounding the ball drawn
    - [.drawnBallThickness] <code>number</code> <code> = 10</code> - Thickness of the circle surrounding the ball drawn
    - [.timeSeconds] <code>number</code> <code> = 3</code> - How long the balls keep tumbling after the target appears

<a name="BingoBlower+addMouseControl"></a>

### bingoBlower.addMouseControl()
Adds mouse control

<a name="BingoBlower+removeMouseControl"></a>

### bingoBlower.removeMouseControl()
Removes mouse control

<a name="BingoBlower+addBalls"></a>

### bingoBlower.addBalls(ballList, [colours])
Adds balls to the scene

**Params**

- ballList <code>string</code> | <code>Array.&lt;number&gt;</code> - List of ball numbers, or its base64 representation
- [colours] <code>Array.&lt;string&gt;</code> <code> = [&#x27;Red&#x27;, &#x27;MediumBlue&#x27;, &#x27;Gold&#x27;, &#x27;LimeGreen&#x27;, &#x27;Sienna&#x27;]</code> - List of ball colours

<a name="BingoBlower+reset"></a>

### bingoBlower.reset()
Resets the blower

<a name="BingoBlower+drawBall"></a>

### bingoBlower.drawBall() ⇒ <code>Promise.&lt;Object&gt;</code> \| <code>string</code> \| <code>string</code>
Creates a target, stops the balls, then draws the ball closest to the target

**Returns**: <code>Promise.&lt;Object&gt;</code> ballDrawn - Dictionary  of the ball drawn<code>string</code> 
- ballDrawn.colourRobot - CSS colour of the ball drawn<code>string</code> 
- ballDrawn.colourHuman - Colour of the ball drawn (e.g. MediumBlue becomes blue)  
