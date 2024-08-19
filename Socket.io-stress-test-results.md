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
  const length = Math.floor(Math.random() * 196) + 5; // Generate a length between 5 and 200
  return Math.random().toString(36).substring(2, length + 2);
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
Summary report @ 18:22:04(-0700)
--------------------------------

socketio.emit: ................................................................. 7500
socketio.emit_rate: ............................................................ 127/sec
socketio.response_time:
  min: ......................................................................... 0
  max: ......................................................................... 1.4
  mean: ........................................................................ 0.2
  median: ...................................................................... 0.2
  p95: ......................................................................... 0.3
  p99: ......................................................................... 0.4
vusers.completed: .............................................................. 7500
vusers.created: ................................................................ 7500
vusers.created_by_name.My Socket.IO test: ...................................... 7500
vusers.failed: ................................................................. 0
vusers.session_length:
  min: ......................................................................... 351.4
  max: ......................................................................... 1482.4
  mean: ........................................................................ 439.2
  median: ...................................................................... 415.8
  p95: ......................................................................... 658.6
  p99: ......................................................................... 854.2
```

The similarity in test results indicates that payload size, at this scope, does not significantly impact performance.