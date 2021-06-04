# PEDALO project

PEDALO project contains two parts, server and client. Server is based on tornado web framework and client is scratch3 extension written on javascript.

The main point of the server side is to communicate with sensors and send data to client via websocket.

Server contains multiple web sockets and http handlers these are responsible for communicating with client by sending JSON messages back and forth.

Communication between sensors are established using i2c. Sensors have a base class called sensors, which works similar to interfaces, the main idea behind
this base class is to simplify addition of new sensors. The actual class for sensors are used to pull data via native sensors functions. These functional are encapsulated
in class method called `pull_data`.

## How to add a new sensor.

All sensors classes are contained with folder named `sensors`.

To add a new sensors a new class needs to be created. For modularity this class needs to be created in the separate file. For better readability the file name should be same as sensor name.
For example of sensor is called `BME280` the file name should be `bme280.py`.

Inside the actual file a class needs to be initiated with `__init__` method that will describe the main information about the sensor, and setup the actual connection via i2c. At this time a dict of all data needs to be created.
This dict needs to be called `self.data` as it is used directly in server class.

After creating initializing method a new method named `pull_data` needs to be created. This method is responsible for getting data from sensor via sensors native methods.

`self.data` must have a time variable that should be a timestamp of time when reading was taken. To do this `pull_data` method should update time with `datetime.datetime.now().strftime("%H:%M:%S")`

After doing all that and testing that sensor works. It needs to be added to the server class by first importing it and then adding it to `load_sensors` method with try-except block. This will insure that the server will try to load sensor.

## Communication with client.

Most of the communication is done via websocket. However, there is some situation [see](##When-http-handler-is-used) where http request needs to be made. All of the communications between client and server are described in `handlers.py`.
Main communication appear in `WSHandler` class which inherits from tornados `WebSocketHandler` class. When message is received from the client it is mapped with `message_handler` method. It uses switch like statement, to map message from client to specific function. Please see to read about how messages are constructed in client [see](##Message-from-client-to-server).

`handlers.py` also contains http handlers such as `graphHandler` that uses html template that is served with an image. This template is then rendered to the user to display a graph.

## Message from client to server.

All messages from client to server are sent as JSON strings with two values. One of them is called `command` and another one is `Args`. Command behaves like a main payload which will be looked at at server side and mapped to a function. `Args` is optional and it is mainly used to send state of the client or option from dropdown list.

Before the message is sent a new websocket connection needs to be established. This is done for each sprite that exists in scratch. Establishing a new connection is done using a promise. After promise is resolved by opening the websocket it is added to array with sprite id. This is done to maintain websocket connection for each sprite.

## When http handler is used

There are two scenarios when http handler is used, the first one is when extension needs to gain information before websocket connection is established for example when getting a list of available readings for connected sensors.

## How to create image

When you have made an image you are happy with you can create an image of your OS. The easier way to it would be using RPi utility named card copier.

## How to launch and use scratch3 and its extension

After launching scratch head up to the extension menu on the bottom left corner and click on PEDALO extension. After doing that you should see PEDALO blocks appearing.

## How to build Scratch 3 application

To build Scratch3 you will need to clone scratch-desktop repo. After cloning the repo establish the link to all modified modules by using `npm link <repo>`. For example to build scratch3 with changes made in scratch-gui do this

`cd scratch-gui`
`npm link`
`cd scratch-desktop`
`npm link scratch-gui`

After doing so the build can be started by `npm run dist`

### Problems encountered

When trying to build scratch 3 of Rpi there is an error which has been documented here https://github.com/LLK/scratch-desktop/issues/161
When trying to build scratch 3 after increasing memory for npm linux support needs to be added. To do this use package and electron wrapper files provided
The last step to do the build will be to run these commands in scratch-desktop repo:
```
  - apt update && apt-get install --no-install-recommends -y ruby-full bsdtar rpm libopenjp2-tools
  - gem install fpm -v 1.10.1
  - export USE_SYSTEM_FPM="true"
```
### How scratch repos are related

Scratch is very modular software and because of this it has many repos that needs to be linked together.

The "main" repo is scratch-gui which is dependent on scratch-vm repo. Therefore if you want to see changes that were made in scratch-vm in scratch-gui you will need to link those changes by using
`npm link`. Scratch-desktop is only used for building the final electron application. If you want your changes to be shown in scratch-desktop the first thing you will need to do is to link scratch-vm to scratch-gui and after link scratch-gui to scratch-desktop so the final chain looks like this: scratch-vm>>scratch-gui>>scratch-desktop

### Supervisor D configuration

Config for supervisorD can be found in pedalo-server repo under the name `supervisord.conf`
