# Session 8 – MQTT

## Introduction

The objective of this session is to use the **MQTT** protocol to send and receive data between different systems.

Our system (Raspberry Pi), acting as a **publisher**, will be able to share the data obtained through its I/O with several clients simultaneously. In the same way, acting as a **subscriber**, it can receive data from other entities on the Internet.

![MQTT chart](https://bitbucket.org/repo/kMKX5xR/images/1527580823-Captura%20de%20pantalla%202025-02-28%20a%20las%2017.51.59.png)

In this tutorial you will find exercises to complete during the session. In any case, they must be finished before the next session.

> **Convention used in this document:** wherever `<user>` appears, replace it with a unique identifier of your own (for example, your university username). This avoids collisions with classmates when using public brokers.

---

## Background concepts

| Concept | Description |
|---|---|
| **Broker** | Server that receives all messages and forwards them to the subscribed clients. |
| **Publisher** | Client that sends messages to a *topic*. |
| **Subscriber** | Client that subscribes to one or more *topics* to receive messages. |
| **Topic** | Hierarchical string separated by `/` that identifies the channel. E.g.: `etsidi/iot/ana/temperature`. |
| **Payload** | Content of the message (number, text, JSON, file...). |

### Wildcards in subscriptions

| Wildcard | Meaning | Example | Matches |
|---|---|---|---|
| `+` | Exactly **one** level | `home/+/temperature` | `home/livingroom/temperature`, `home/kitchen/temperature` |
| `#` | **Any** number of levels (only at the end) | `home/#` | `home/livingroom/temperature`, `home/kitchen/light/state` |

Wildcards can only be used when **subscribing**, never when publishing.

### Quality of Service (QoS)

| QoS | Guarantee | Typical use |
|---|---|---|
| 0 | At most once (no acknowledgement) | Periodic readings that may be lost |
| 1 | At least once (may be duplicated) | Important events |
| 2 | Exactly once | Critical cases (higher cost) |

### Good practice with topics

- **Do not start a topic with `/`**: `/etsidi/iot` creates an empty first level. It is valid, but not recommended. Use `etsidi/iot/<user>/...`.
- Use lowercase, no spaces, and levels that go from general to specific.

---

## Material

### Hardware

- Raspberry Pi 3 / 4 / 5 / 400
- Sensors and actuators board: buttons, temperature sensor, reed sensor, LEDs, Sense HAT.

### Software

- Latest available version of Raspberry Pi OS.

---

## Installation

### 1. Mosquitto (broker and clients)

```shell
sudo apt update
sudo apt install mosquitto mosquitto-clients
```

Check that the broker is running:

```shell
systemctl status mosquitto
```

It should show `active (running)`.

### 2. Paho-MQTT (in a virtual environment)

Recent versions of Raspberry Pi OS (Bookworm and later) do not allow installing packages with `pip` outside a virtual environment. Use any name instead of `env_mqtt`:

```shell
python3 -m venv env_mqtt --system-site-packages
source env_mqtt/bin/activate
pip3 install paho-mqtt
```

> The `--system-site-packages` option lets the virtual environment see the libraries installed with `apt`, such as `sense_hat` and `gpiozero`, which we will use later.

When you are finished, run `deactivate`.

### 3. Sense HAT

```shell
sudo apt install sense-hat
```

---

## Exercise 1: Mosquitto broker and clients

In this exercise we get familiar with the commands that Mosquitto provides for the **command line**.

*Eclipse Mosquitto™ is an open source message broker that implements the MQTT protocol versions 5.0, 3.1 and 3.1.1. MQTT provides a lightweight method of carrying out messaging using a publish/subscribe model.*

To implement publish/subscribe communication we need a broker. We can build one ourselves or use a free one over the Internet. At first we will use public brokers:

- `test.mosquitto.org`
- `broker.hivemq.com`

> **Warning:** on a public broker anyone can read what you publish and publish to your topics. Do not send personal or sensitive data, and keep in mind that subscribing to `#` may deliver content from third parties that you do not control.

### Command parameters

| Option | Meaning |
|---|---|
| `-h` | Host: the broker we connect to (default: `localhost`). |
| `-p` | Port. Default is 1883 (unencrypted: anyone can see the traffic). |
| `-t` | Topic. |
| `-v` | Verbose: shows topic and message (without it only the payload is shown). |
| `-m` | Message to send: a number or a string. |
| `-f` | Sends the contents of a file as the message. |
| `-q` | QoS level (0, 1 or 2). |
| `-r` | Retained message. |
| `-C n` | (`mosquitto_sub` only) Exit after receiving `n` messages. |

### Part 1

Subscribe to all topics on the public broker using a wildcard. We limit it to 20 messages so the screen is not flooded:

```shell
mosquitto_sub -h test.mosquitto.org -t "#" -v -C 20
```

Without `-C 20` you will receive a continuous stream of messages; cancel it with `CTRL + C`.

### Part 2

Subscribe only to some of the topics you saw in the previous part.

### Part 3

Open another terminal. Use one to publish and the other to subscribe. Create a topic of your own, for example `etsidi/iot/<user>/temp`.

Terminal 1 (subscriber):

```shell
mosquitto_sub -h test.mosquitto.org -t "etsidi/iot/<user>/#" -v
```

Terminal 2 (publisher):

```shell
mosquitto_pub -h test.mosquitto.org -t "etsidi/iot/<user>/temp" -m 21.3
```

Try sending the string `Hola` and the string `"Hola"`. Do quotes make any difference? How about `What's up` and `"What's up"`?

> **Hint:** the quotes are interpreted by the **shell** (bash), not by MQTT. `-m Hola` and `-m "Hola"` send exactly the same thing: `Hola`. To send the quotes as part of the message you have to protect them: `-m '"Hola"'`.

### Part 4

Now we will use our own broker on the Raspberry Pi. When installing Mosquitto, a broker is installed that starts automatically on port 1883. We can do the same as before, but without specifying the host.

Terminal 1:

```shell
mosquitto_sub -t "etsidi/iot/<user>/temp" -v
```

Terminal 2:

```shell
mosquitto_pub -t "etsidi/iot/<user>/temp" -m 21.3
```

This is equivalent to specifying the local host explicitly:

```shell
mosquitto_sub -h 127.0.0.1 -t "etsidi/iot/<user>/temp" -v
mosquitto_pub -h 127.0.0.1 -t "etsidi/iot/<user>/temp" -m 21.3
```

> **Note on `Connection refused` or rejected remote connections:** since Mosquitto 2.0 (2020), the broker only listens on `localhost` and does not accept anonymous clients by default. To allow connections from other machines on the network, create the configuration file:
>
> ```shell
> sudo mousepad /etc/mosquitto/conf.d/local.conf
> ```
>
> with this content (order matters: `listener` must come **before** `allow_anonymous`):
>
> ```
> listener 1883 0.0.0.0
> allow_anonymous true
> ```
>
> and restart the service:
>
> ```shell
> sudo systemctl restart mosquitto
> ```
>
> This configuration without authentication is only suitable for the lab; see the security section at the end.

### Part 5

Ask a classmate for the IP address of their Raspberry Pi (you can get yours with `hostname -I`). You will be able to subscribe and publish on their broker.

Terminal 1:

```shell
mosquitto_sub -h 192.168.2.14 -t "etsidi/iot/chat" -v
```

Terminal 2:

```shell
mosquitto_pub -h 192.168.2.14 -t "etsidi/iot/chat" -m "What's up"
```

Exchange messages like in a chat: one terminal to send (publish) and one to receive (subscribe).

### Part 6
 
Now we will check what each QoS level guarantees (see the QoS table in the background concepts). Use your **local broker**: on public brokers the results may vary.
 
New options used in this part:
 
| Option | Command | What it does |
|---|---|---|
| `-d` | `pub` and `sub` | Debug mode: shows the packets exchanged (`PUBLISH`, `PUBACK`...). |
| `-i id` | `pub` and `sub` | Fixed client identifier. |
| `-c` | `sub` | **Non-clean** session (requires `-i`). |
| `-F "format"` | `sub` | Output format: `%t` = topic, `%p` = payload, `%q` = received QoS. |
| `-W s` | `sub` | Exit after `s` seconds without receiving anything. |
 
**6.1 See the packets of each QoS**
 
Terminal 1 (leave it open):
 
```shell
mosquitto_sub -t "etsidi/qos/test" -q 2 -v
```
 
Terminal 2, one command at a time:
 
```shell
mosquitto_pub -d -t "etsidi/qos/test" -q 0 -m "hello"
mosquitto_pub -d -t "etsidi/qos/test" -q 1 -m "hello"
mosquitto_pub -d -t "etsidi/qos/test" -q 2 -m "hello"
```
 
Expected packets on the publisher (the exact text may vary with the version):
 
| QoS | Packets |
|:-:|---|
| 0 | `PUBLISH` |
| 1 | `PUBLISH` → `PUBACK` |
| 2 | `PUBLISH` → `PUBREC` → `PUBREL` → `PUBCOMP` |
 
*Question:* how many packets are exchanged with each QoS? What is the price of QoS 2?
 
**6.2 The subscription limits the QoS**
 
Terminal 1:
 
```shell
mosquitto_sub -t "etsidi/qos/test" -q 0 -F "Received QoS: %q | %p"
```
 
Terminal 2:
 
```shell
mosquitto_pub -t "etsidi/qos/test" -q 2 -m "hello"
```
 
Repeat with `-q 1` and `-q 2` in the subscriber. You should receive QoS 0, 1 and 2 respectively: the effective QoS is the **lower** of the publisher's QoS and the subscription's QoS.
 
**6.3 Disconnected subscriber (persistent session)**
 
1. In terminal 1 create the session and close it right away with `CTRL + C`:
```shell
   mosquitto_sub -t "etsidi/qos/test" -q 1 -i student01 -c -F "Received QoS: %q | %p"
```
 
2. In terminal 2 publish while nobody is listening:
```shell
   mosquitto_pub -t "etsidi/qos/test" -q 0 -m "msg-q0"
   mosquitto_pub -t "etsidi/qos/test" -q 1 -m "msg-q1"
   mosquitto_pub -t "etsidi/qos/test" -q 2 -m "msg-q2"
```
 
3. Run **exactly the same command** from step 1 again. Expected result:
```
   Received QoS: 1 | msg-q1
   Received QoS: 1 | msg-q2
```
 
*Questions:* why is `msg-q0` missing? Why does `msg-q2` arrive with QoS 1? What happens if you repeat the exercise without `-c`?
 
Cleanup (deletes the stored session):
 
```shell
mosquitto_sub -t "etsidi/qos/test" -i student01 -C 1 -W 1
```

---

## Exercise 2: MQTT with Python

We will use the `paho.mqtt.client` library to write our own Python program that publishes, subscribes, and runs actions depending on the messages received.

Library documentation: <https://pypi.org/project/paho-mqtt/>

> **Compatibility:** these examples use **paho-mqtt 2.x** (`CallbackAPIVersion.VERSION2`). Older examples you may find online use different callback signatures (version 1) and will not work with this version without adaptation.

### Part 1: Publish

Complete publishing program (`publisher.py`):

```python
import paho.mqtt.client as mqtt

BROKER = "test.mosquitto.org"   # or the Raspberry Pi IP, e.g. "192.168.1.184"
TOPIC = "etsidi/iot/<user>/val"

# Call-back functions that are called when an event happens. In this case, 
# when the connection is stablished.
def on_connect(client, userdata, flags, reason_code, properties):
    print(f"Connected. Flags: {flags}. Result code: {reason_code}")

# Same when a message is published.
def on_publish(client, userdata, mid, reason_code, properties):
    print(f"Message published (mid={mid})")


client = mqtt.Client(mqtt.CallbackAPIVersion.VERSION2)
client.on_connect = on_connect
client.on_publish = on_publish

# 1883: default port. 60: keep alive (maximum seconds without communication
# before the client sends a ping to the broker).
client.connect(BROKER, 1883, 60)

# The network loop: without it, incoming packets are not processed and
# outgoing ones are not sent in time. Here we use loop_start()/loop_stop().
client.loop_start()

info = client.publish(TOPIC, 23, qos=1)
info.wait_for_publish()      # wait for the message to go out before closing

client.disconnect()
client.loop_stop()
```

> If `disconnect()` is called right after `publish()` without waiting, the message may never be sent. That is why we use `wait_for_publish()`.

Understand every command in everyline.

### Part 2: Subscribe

Complete subscribing program (`subscriber.py`):

```python
import paho.mqtt.client as mqtt

BROKER = "test.mosquitto.org"
TOPIC = "etsidi/iot/<user>/#"


def on_connect(client, userdata, flags, reason_code, properties):
    if reason_code.is_failure:
        print(f"Failed to connect: {reason_code}. loop_forever() will retry the connection")
    else:
        print(f"Connected. Flags: {flags}. Result code: {reason_code}")
        # Subscribing inside on_connect() guarantees that, if the connection
        # is lost and re-established, the subscriptions are renewed.
        client.subscribe(TOPIC)


def on_subscribe(client, userdata, mid, reason_code_list, properties):
    # We subscribe to a single topic, so the list has one entry.
    if reason_code_list[0].is_failure:
        print(f"Broker rejected your subscription: {reason_code_list[0]}")
    else:
        print(f"Broker granted the following QoS: {reason_code_list[0].value}")


def on_message(client, userdata, message):
    print(f"[{message.topic}] {message.payload.decode('utf-8')}")


client = mqtt.Client(mqtt.CallbackAPIVersion.VERSION2)
client.on_connect = on_connect
client.on_subscribe = on_subscribe
client.on_message = on_message

client.connect(BROKER, 1883, 60)

try:
    # It blocks the program! Only callbacks run when a message arrives.
    client.loop_forever()
except KeyboardInterrupt:
    print("Exiting...")
finally:
    client.disconnect()
```

Test it by publishing from another terminal or with the program from the previous part.

### Part 3: Doing other things while listening

If we want the program to do other tasks, we use `loop_start()` and `loop_stop()` and put our code between them. The network loop runs in a separate thread.

```python
import time
import paho.mqtt.client as mqtt

client = mqtt.Client(mqtt.CallbackAPIVersion.VERSION2)
client.connect("test.mosquitto.org", 1883, 60)

client.loop_start()
client.subscribe("etsidi/iot/<user>/#")

try:
    while True:
        time.sleep(1.5)
        print("Hello")
except KeyboardInterrupt:
    pass
finally:
    # Cleanup goes in "finally": after a while True it would never run.
    client.disconnect()
    client.loop_stop()
```

**Task:** create your own loop inside `loop_start()`/`loop_stop()` that asks the user for a value with `input()` and publishes it. Do it repeatedly (until the user types `quit`). Also subscribe to a topic so that you can send and receive in the same program.

### Part 4: Sensor board

Use the sensor board to publish values (e.g. temperature). Create the topics you need. Send the values automatically every 2 seconds, or when one of the buttons is pressed. Turn on an LED each time a message is received.

---

## Exercise 3: JSON and MQTT

### Part 1

Given the following JSON:

```json
{"user": "myuser", "localization": "etsidi", "date": 1493041425, "measurements": [{"temp": 25.2}, {"humid": 54}]}
```

Create a dictionary variable in Python with `json.loads`:

```python
import json

json_string = '{"user":"myuser", "localization":"etsidi", "date": 1493041425, "measurements":[{"temp":25.2},{"humid": 54}]}'
py_dict = json.loads(json_string)
```

Print its fields individually, for example:

```python
print(py_dict["user"])
```

How do you change the value of `temp` or `humid`?

> **Hint:** `temp` and `humid` are inside a list of dictionaries: `py_dict["measurements"][0]["temp"] = 26.0`.

Now create a Python dictionary with real values obtained from the Sense HAT.

**Note:** the date is given as a *timestamp*: the number of seconds elapsed since the *Unix Epoch* (January 1, 1970, UTC). In Python it is obtained with the `time` library:

```python
import time
ts = time.time()
```

To get the date in a more readable format, use `datetime`:

```python
import datetime
datetime.datetime.fromtimestamp(ts).strftime("%Y-%m-%d %H:%M:%S")
```

To convert between the two you can use <https://www.epochconverter.com>.

### Part 2

Write two Python programs and run them in different terminals:

- **One** that reads the board sensor values (e.g. temperature), encodes them in a JSON and sends them over MQTT.
- **Another** that receives it and prints its fields on the screen. Example:

```
The temperature is: 23.9 ºC
```

You can write the JSON directly and send it as the payload, or create a Python dictionary, convert it to JSON with `json.dumps`, and send it.

**Note:** when decoding in Python 3 you must use `.decode("utf-8")`:

```python
py_dict = json.loads(msg.payload.decode("utf-8"))
```

Recommendation: protect the decoding with `try/except json.JSONDecodeError` so that a malformed message does not crash the program.

### Homework: Part 3

Create a Python function that encodes the board sensor values (e.g. temperature) and builds a JSON with that information.

### Homework: Part 4

Create a function that decodes the previous JSON and shows the values on the screen individually. 

### Part 5: retained messages

Use the `-r` (`--retain`) option when publishing to a topic, for example `etsidi/iot/<user>/topic1`:

```shell
mosquitto_pub -t "etsidi/iot/<user>/topic1" -m "Hello" -r
```

Then, in **another terminal and with the publisher already finished**, subscribe to the same topic:

```shell
mosquitto_sub -t "etsidi/iot/<user>/topic1" -v
```

Without `-r`, a subscriber that connects late receives nothing, because the message has already gone by. With `-r`, the broker stores the last message on the topic and delivers it immediately to anyone who subscribes. Compare both cases.

To delete a retained message, publish an empty message with retain enabled to the same topic:

```shell
mosquitto_pub -t "etsidi/iot/<user>/topic1" -n -r
```

---

## Submission

For the next session you must submit:

1. The programs for Exercises 2 and 3 (including the homework, Parts 3 and 4).
2. At least **one** of the additional exercises A–E, of your choice.

---

## Exercise 4: additional exercises

All these exercises can be done with just the Raspberry Pi and the **Sense HAT** (LED matrix, joystick and environmental sensors). No other components or wiring are needed.

### Exercise A – Topic map with wildcards (basic)

On your local broker, open three subscriber terminals with different filters and a fourth one to publish:

- Subscriber 1: `home/+/temperature`
- Subscriber 2: `home/#`
- Subscriber 3: `home/livingroom/+`

Publish to: `home/livingroom/temperature`, `home/livingroom/humidity`, `home/kitchen/temperature` and `home/kitchen/light/state`.

Write down in a table which subscriber receives each message and explain why.

### Exercise B – LED matrix control by commands (basic-intermediate)

Write a Python program that subscribes to `etsidi/<user>/led/set`. If the payload is `ON`, light up the whole Sense HAT LED matrix in white; if it is `OFF`, turn the matrix off; any other value must be ignored, showing a warning. After each change, publish the actual state to `etsidi/<user>/led/status`. Test it with `mosquitto_pub` from another terminal.

### Exercise C – Door alarm with the joystick and QoS (intermediate)

Use the Sense HAT joystick to simulate a door sensor: every press of the **middle button** toggles the door between open and closed. Publish `OPEN` or `CLOSED` to `etsidi/<user>/door` **every time the state changes** (not periodically), using QoS 1, and show the current state on the LED matrix (green = closed, red = open). Create a second subscriber program that records every event in `log.txt` with a human-readable date and time. If the door has been open for more than 10 seconds, the subscriber must publish an alert to `etsidi/<user>/alarm`.

### Exercise D – Retained message and Last Will (intermediate)

Modify a temperature publisher so that it:

1. Publishes each reading with `retain=True`.
2. Configures a *Last Will* (`client.will_set`) on the topic `etsidi/<user>/status` with the message `offline`, and publishes `online` (retained) when it connects.

Start a subscriber **after** the publisher has sent data and check what it receives. Then kill the publisher with `kill -9` and observe the `offline` message. Explain the difference between closing with `disconnect()` and killing the process.

### Exercise E – Weather station with JSON and validation (intermediate)

Create a publisher that every 5 seconds sends a JSON with `user`, `timestamp`, `temperature`, `humidity` and `pressure` (read from the Sense HAT) to `etsidi/<user>/station`. Create a subscriber that:

- Decodes the JSON with error handling (`try/except`) in case a malformed message arrives.
- Shows the values with formatting (`The temperature is: 23.9 ºC`).
- Shows a colour on the Sense HAT LED matrix depending on the temperature: blue (< 18 ºC), green (18–26 ºC), red (> 26 ºC).

To test robustness, manually publish a non-valid JSON message from the terminal and check that the program does not crash.

---

## Security (reading)

In the lab we use `allow_anonymous true` and the unencrypted port 1883 for convenience. In a real deployment:

- **Authentication:** create users with `mosquitto_passwd -c /etc/mosquitto/passwd <user>` and enable `password_file` in the configuration with `allow_anonymous false`.
- **Encryption:** use TLS on port **8883** (certificates on the broker and `client.tls_set()` in Paho).
- **Authorization:** restrict which topics each user can read or write using an ACL file (`acl_file`).

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Connection refused` | The broker is not running or not listening on that interface. | `systemctl status mosquitto`; check `listener` and `allow_anonymous` (see Exercise 1, Part 4). |
| `Connection timed out` | Wrong IP or firewall. | Check the IP with `hostname -I`, `ping` the host, and make sure port 1883 is open. |
| `SyntaxError` when pasting code | Typographic quotes (“ ”) copied from a document. | Replace them with straight quotes (`"`). |
| Messages do not arrive | Different topics or a badly written filter. | Subscribe to `#` on your local broker to see what is actually published. |
| `ModuleNotFoundError: paho` | The virtual environment is not activated. | `source env_name/bin/activate`. |
| `ModuleNotFoundError: sense_hat` | The virtual environment cannot see system packages. | Create the environment with `--system-site-packages`. |
| Callback signature error | Example written for paho-mqtt 1.x. | Use `CallbackAPIVersion.VERSION2` and the signatures from this tutorial. |
| Sense HAT temperature reads too high | The CPU heats up the sensor. | This is normal; it can be compensated by subtracting a calibrated offset. |

---

