# Socket.io Artillery Stress Testing

The first socket.io stress test was run with [Artillery](https://artillery.io/) from a machine in Southern California with the following configuration:


### Server info

2 vCPU cores @ 2GHz, 512KB cache, 4GB vRAM

Locale: NYC, US

### socketio-stress-test.yml

```
config:
  target: "http://localhost:3000" # Replace with your server URL
  phases:
    - duration: 60
      arrivalRate: 50 # Number of new connections per second
      rampTo: 200     # Ramp up to 200 connections per second

scenarios:
  - name: 'My Socket.IO test'
    engine: socketio
    flow:
      - emit:
          channel: 'echo' # Replace with your event name
          data: { "message": "Hello, Server!" }
```

### Results format

![results-2](https://i.imgur.com/nwMvHTw.png)
![results-1](https://i.imgur.com/HbTmklP.png)

## Test #1 Results

```
➜  socketio-stress-test npx artillery run socketio-stress-test.yml
Test run id: tc7nx_mftatknybtb7badk96fect5kjqfbe_rjm6
Phase started: unnamed (index: 0, duration: 60s) 16:14:33(-0700)

All VUs finished. Total time: 1 minute, 2 seconds

--------------------------------
Summary report @ 16:15:36(-0700)
--------------------------------

socketio.emit: ................................................................. 7500
socketio.emit_rate: ............................................................ 129/sec
socketio.response_time:
  min: ......................................................................... 0
  max: ......................................................................... 1.5
  mean: ........................................................................ 0.2
  median: ...................................................................... 0.2
  p95: ......................................................................... 0.3
  p99: ......................................................................... 0.4
vusers.completed: .............................................................. 7500
vusers.created: ................................................................ 7500
vusers.created_by_name.My Socket.IO test: ...................................... 7500
vusers.failed: ................................................................. 0
vusers.session_length:
  min: ......................................................................... 345.1
  max: ......................................................................... 1424.1
  mean: ........................................................................ 400.7
  median: ...................................................................... 391.6
  p95: ......................................................................... 450.4
  p99: ......................................................................... 507.8
```



The next test was performed using a JS custom processor that exports a function creating random strings between 5 and 200 characters to more realistically simulate real user data.

### socketio-stress-test.yml

```
config:
  target: "http://157.230.6.40:3000" # Replace with your server URL
  phases:
    - duration: 60
      arrivalRate: 50 # Number of new connections per second
      rampTo: 200     # Ramp up to 200 connections per second
  processor: "./custom-processor.js"
  

scenarios:
  - name: 'My Socket.IO test'
    engine: socketio
    flow:
      - function: "generateRandomString"
      - emit:
          channel: 'echo' # Replace with your event name
          data: { "message": "{{ randomString }}" }
```

### custom-processor.js

```
function generateRandomString() {
    const characters = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789';
    const charactersLength = characters.length;
    const randomLength = Math.floor(Math.random() * 196) + 5; // Length between 5 and 200
    let randomString = '';
    
    for (let i = 0; i < randomLength; i++) {
        randomString += characters.charAt(Math.floor(Math.random() * charactersLength));
    }
    
    return randomString;
}

module.exports = {
  generateRandomString: function (context, events, done) {
    // Generate a random string and add it to the context vars
    context.vars.randomString = generateRandomString();
    return done();
  }
};
```

## Test #2 Results

```
--------------------------------
Summary report @ 18:42:01(-0700)
--------------------------------

socketio.emit: ................................................................. 7500
socketio.emit_rate: ............................................................ 119/sec
socketio.response_time:
  min: ......................................................................... 0
  max: ......................................................................... 1.6
  mean: ........................................................................ 0.2
  median: ...................................................................... 0.2
  p95: ......................................................................... 0.3
  p99: ......................................................................... 0.4
vusers.completed: .............................................................. 7500
vusers.created: ................................................................ 7500
vusers.created_by_name.My Socket.IO test: ...................................... 7500
vusers.failed: ................................................................. 0
vusers.session_length:
  min: ......................................................................... 355.2
  max: ......................................................................... 1429.1
  mean: ........................................................................ 429.4
  median: ...................................................................... 415.8
  p95: ......................................................................... 507.8
  p99: ......................................................................... 727.9

```

The similarity in test results indicates that payload size, at this scope, does not significantly impact performance.

## Test #3 Results

The third test was conducted with a realistic server message of the game state, which is a 2D array with 50 rows of 20 columns, with each cell containing an object with the color of the block and the username. The YAML configuration for Artillery is as follows:

### socketio-stress-test.yaml

```
config:
  target: "http://157.230.6.40:3000" # Replace with your server URL
  phases:
    - duration: 60
      arrivalRate: 16 # Number of new connections per second
      concurrency: 16 # Ensure all users are active concurrently
  processor: "./custom-processor.js"
  

scenarios:
  - name: 'My Socket.IO test'
    engine: socketio
    flow:
      - function: "generateGameBoard"
      - loop:
          - emit:
              channel: 'echo' # Replace with your event name
              data: { "message": "{{ gameState }}" }
        count: 5
```

### custom-processor.js

```
function generateRandomString() {
  const characters =
    "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789";
  const charactersLength = characters.length;
  const randomLength = Math.floor(Math.random() * 196) + 5; // Length between 5 and 200
  let randomString = "";

  for (let i = 0; i < randomLength; i++) {
    randomString += characters.charAt(
      Math.floor(Math.random() * charactersLength)
    );
  }

  return randomString;
}

function generateGameBoard() {
  let gameState = [];
  for (let i = 0; i < 50; i++) {
    const row = Array.from({ length: 20 }, () => {
      return {
        color: "blue",
        user: "someguy",
      };
    });
    gameState.push(row);
  }
  ``;

  const board = gameState.concat(gameState).concat(gameState).concat(gameState);

  const state = {
    board: board,
    username: "someguy",
  };

  return gameState;
}

module.exports = {
  generateRandomString: function (context, events, done) {
    // Generate a random string and add it to the context vars
    context.vars.randomString = generateRandomString();

    return done();
  },
  generateGameBoard: function (context, events, done) {
    context.vars.gameState = generateGameBoard();

    return done();
  },
};

```

### Results

```
--------------------------------
Summary report @ 17:42:45(-0700)
--------------------------------

socketio.emit: ................................................................. 316
socketio.emit_rate: ............................................................ 87/sec
socketio.response_time:
  min: ......................................................................... 7.3
  max: ......................................................................... 22
  mean: ........................................................................ 9.7
  median: ...................................................................... 9.1
  p95: ......................................................................... 15.3
  p99: ......................................................................... 16.6
vusers.completed: .............................................................. 64
vusers.created: ................................................................ 46
vusers.created_by_name.My Socket.IO test: ...................................... 46
vusers.failed: ................................................................. 0
vusers.session_length:
  min: ......................................................................... 617
  max: ......................................................................... 25103.2
  mean: ........................................................................ 2168.7
  median: ...................................................................... 742.6
  p95: ......................................................................... 6838
  p99: ......................................................................... 13770.3

```

The testing framework was configured to send game state updates 5 times per second to 16 distinct users, as well as receive the game state back from each user. This provides a realistic example of sharing game state to and from the server for live updates to multiple players and spectators.

As the payload on both client side and server side increases, the latency of sending and receiving messages increases in step - though at this version of the game state, which is larger than a typical Tetris board to account for any additions to the passed state, latency does not increase past 10ms, and connection integrity is preserved.