<a name="Overview"></a>
## 1. Overview  

**cc-znp** allows you to interact with TI's CC253X ZigBee Network Processor(ZNP) on node.js via *TI Z-Stack Monitor and Test(MT) APIs* upon an UART interface.  

This project aims to provide an opportunity for those who like to build IoT applications with zigbee on node.js. With node.js, back-end developers can have RESTful APIs to bring zigbee machines to web world easily, and can push machines to the cloud as well. For front-end developers, they can do more creative things with Javascript, and can build any fascinating GUI they want with many cool UI frameworks.  

<a name="ZNP"></a>
## 2. ZigBee Network Processor  

The following diagram shows the scenario when CC253X operates as a ZNP. In this case, the ZigBee stack is running on CC253X, and the application (app) is running on an external host, i.e. a microcontroller or an application processor. The app can do its job in a resourceful environment and work with ZNP for network transportation.  

![Network Processor Configuration](https://raw.githubusercontent.com/zigbeer/documents/master/cc-znp/znp.png)

<a name="Installation"></a>
## 3. Installation  

> $ npm install cc-znp --save

<a name="Usage"></a>
## 4. Usage  

To begin with **cc-znp**, firstly set up the serial port and call [init() API](#API_init) to enable the interface:  

```js
var znp = require('cc-znp');
var spCfg = {
    path: '/dev/ttyUSB0',
    options: {
        baudrate: 115200,
        rtscts: true
    }
};

znp.on('ready', function () {
    console.log('Initialization completes.');

    // start to run your application

});

znp.init(spCfg, function (err) {
    if (err)
        console.log(err);
});
```

<a name="APIs"></a>
## 5. APIs  

* [init()](#API_init)  
* [close()](#API_close)  
* [request()](#API_request)  
* [sendCmd()](#API_sendCmd)  

*************************************************
<a name="API_init"></a>
### .init(spCfg, callback)

Enable a serial port connecting to CC253X SoC with given `spCfg.path`.  

**Arguments:**  

1. `spCfg` (_Object_): Configuration of the [seiralport](https://www.npmjs.com/package/serialport#usage) instance. Accepted properties of `spCfg` are listed in the following table.  

    | Property     | Type    | Description                                                                                                  |
    |--------------|---------|--------------------------------------------------------------------------------------------------------------|
    | path         | String  | System path of the serial port to open. e.g., `/dev/ttyUSB0`.                                                |
    | options      | Object  | Port configuration [options](https://www.npmjs.com/package/serialport#serialport-path-options-opencallback). |

2. `callback` (_Function_): `function (err) { ... }`  

**Returns:**  

* _none_

**Examples:**  

```js
var znp = require('cc-znp');
var spCfg = {
    path: '/dev/ttyUSB0',
    options: {
        baudrate: 115200,
        rtscts: true
    }
};

znp.init(spCfg, function (err) {
    if (err)
        console.log(err);
});
```

*************************************************
<a name="API_close"></a>
### .close([callback])

This method will close the opened serial port.  

**Arguments:**  

1. `callback` (_Function_): `function (err) { ... }`  

**Returns:**   

* _none_

**Examples:**  

```js
znp.close(function (err) {
    if (err)
        console.log(err);
});
```

*************************************************
<a name="API_request"></a>
### .request(subsys, cmdId, valObj, callback)

Invoke TI Z-Stack Monitor and Test Commands.  

**Arguments:**  

1. `subsys` (_Number_ | _String_): Subsystem, i.e., set it to `1` or `'SYS'` to invoke a SYS command.  

2. `cmdId` (_Number_ | _String_): Command id of which subsys command you like to invoke. See [Z-Stack MT API Reference Tables](#ApiTables) Section.  

3. `valObj` (_Object_): An argument object of the command.  

4. `callback` (_Function_): `function (err, result) { ... }`. Get called when the 'SRSP' is received.  

* Subsystem  

    ```js
    {
        "SYS": 1,
        "MAC": 2,
        "NWK": 3,
        "AF": 4,
        "ZDO": 5,
        "SAPI": 6,
        "UTIL": 7,
        "DBG": 8,
        "APP": 9
    }
    ```

**Returns:**  

* _none_

**Examples:**  

```js
// example of calling ping() from the subsystem 'SYS'
znp.request('SYS', 'ping', {}, function (err, result) {
    if (err) 
        console.log(err);
    else 
        console.log(result);    // { capabilities: 121 }
});

// use numbered ids. The first 1 is subsystem 'SYS', and the second 1 is command 'ping'
znp.request(1, 1, {}, function (err, result) {
    if (err) 
        console.log(err);
    else 
        console.log(result);    // { capabilities: 121 }
});
```

**Request Shorthands:**  

1. **.sysRequest(cmdId, valObj, callback)**  
2. **.macRequest(cmdId, valObj, callback)**  
3. **.nwkRequest(cmdId, valObj, callback)**  
4. **.afRequest(cmdId, valObj, callback)**  
5. **.zdoRequest(cmdId, valObj, callback)**  
6. **.sapiRequest(cmdId, valObj, callback)**  
7. **.utilRequest(cmdId, valObj, callback)**  
8. **.dbgRequest(cmdId, valObj, callback)**  
9. **.appRequest(cmdId, valObj, callback)**  

**Examples:**  

```js
// examples with shorthands

znp.sysRequest('ping', {}, function (err, result) {
    console.log(result);    // { capabilities: 121 }
});

znp.utilRequest('setPanid', { panid: 0xFFFF }, function (err, result) {
    console.log(result);    // { status: 0 }
});
```

*************************************************
<a name="API_sendCmd"></a>
### .sendCmd(type, subsys, cmdId, payload)

Exports the dependencies [Unpi](https://www.npmjs.com/package/unpi) [send() API](https://www.npmjs.com/package/unpi#API_send), you can take it to send some binary data.  

**Arguments:**  

1. `type` (_Number_ | _String_): The [command type](https://www.npmjs.com/package/unpi#Appendix). For exmaple, set `type` to `1` or `'SREQ'` to send a synchronous command.  

2. `subsys` (_Number_ | _String_): The [subsystem](https://www.npmjs.com/package/unpi#Appendix). For example, send a command of subsystem 'RPC_SYS_UTIL', you can set `subsys` to `7`, `'RPC_SYS_UTIL'`, or simply `'UTIL'` (the prefix `'RPC_SYS_'` can be ignored).  

3. `cmdId` (_Number_): The command id which is a number according to which subsystem you are using.  

4. `payload` (_Buffer_): The data payload.  

**Returns:**  

* (_Buffer_): Buffer of the built command packet.  

**Examples:**  

```js
// The following calls do the same thing
znp.send('AREQ', 'SYS', 0, new Buffer([ 0 ]));
znp.send('AREQ', 1, 0, new Buffer([ 0 ]));
znp.send(2, 'SYS', 0, new Buffer([ 0 ]));
znp.send(2, 1, 0, new Buffer([ 0 ]));
```

<a name="Events"></a>
## 6. Events  

* [ready](#EVT_ready)  
* [close](#EVT_close)  
* [data](#EVT_data)  
* [AREQ](#EVT_AREQ)  

*************************************************
<a name="EVT_ready"></a>
### .on('ready', function () { ... })

'ready' event will be fired when the initializing procedure accomplishes.  

**Examples:**  

```js
znp.on('ready', function () {
    console.log('Initialization completes.');
});
```

*************************************************
<a name="EVT_close"></a>
### .on('close', function () { ... })

Fired when the serial port is closed.  

**Examples:**  

```js
znp.on('close', function () {
    console.log('The serialport is closed.');
});
```

*************************************************
<a name="EVT_data"></a>
### .on('data', function (data) { ... })

The 'data' event will be fired along with the parsed result. Here is an example of the parsed data to show you the format. The `csum` is the checksum calculated from the received binaries. You can use it to check that if the received packet is corrupted.  

```js
{ 
    sof: 254,
    len: 6,
    type: 2,
    subsys: 1,
    cmd: 128,
    payload: <Buffer 02 02 00 02 06 02>,
    fcs: 193,  // this is the checksum originated from the sender
    csum: 193  // this is the checksum calculated from the received binaries
}
```

**Examples:**  

```js
znp.on('data', function (data) {
    console.log(data);  // The parsed data
});
```

*************************************************
<a name="EVT_AREQ"></a>
### .on('AREQ', function (msg) { ... })

When there is an 'AREQ' message coming from ZNP, an 'AREQ' event will be fired along with the message content. Here is an example of the msg format.  

```js
{
    subsys: 'ZDO',
    ind: 'endDeviceAnnceInd',
    data: { srcaddr: 63536, nwkaddr: 63536, ieeeaddr: '0x00124b0001ce3631', capabilities: 142 }
}
```

**Examples:**  

```js
znp.on('AREQ', function (msg) {
    console.log(msg);
});
```
