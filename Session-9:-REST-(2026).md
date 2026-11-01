# Introduction #

The objective of this practical session is to become familiar with **REST services** and with the Python library **`requests`** to publish and receive data through the HTTP protocol. In this way, our Raspberry Pi will be able to upload the data obtained from its inputs to a REST server. This data can then be accessed easily from any browser or application.

![img_rest_concept.png](https://bitbucket.org/repo/kMKX5xR/images/3894855976-img_rest_concept.png)

We will use **ThingSpeak** as the cloud server to store the data. ThingSpeak is an open IoT platform for monitoring your data online. In ThingSpeak channels you can set the data as private or public according to your choice. It is an easy-to-use platform for building IoT projects.

## Previous concepts ##

**REST** (REpresentational State Transfer) is a way of designing web services in which every resource (a channel, a measurement, a user...) is identified by a URL and is manipulated using the standard HTTP methods:

| HTTP method | Typical meaning | Example in this practice |
|-------------|-----------------|--------------------------|
| `GET`       | Read data       | Read the last values of a channel |
| `POST`      | Create / send data | Upload a new measurement |
| `PUT`       | Update data     | (not used here) |
| `DELETE`    | Delete data     | Clear or delete a channel |

Every response includes a **status code**:

| Code | Meaning |
|------|---------|
| `200` | OK |
| `400` | Bad request (wrong parameters) |
| `401` / `403` | Not authorized (missing or wrong API key) |
| `404` | Resource not found (wrong URL or channel ID) |
| `429` | Too many requests |

Most REST APIs exchange data in **JSON** format, which `requests` converts directly into Python dictionaries and lists with `response.json()`.

## Requirements ##

* Python 3 and the `requests` library: `pip install requests` (on a Raspberry Pi: `sudo apt install python3-requests`).
* For Exercises 2.1 and 2.2 (in the lab): a Raspberry Pi with a Sense HAT (`sudo apt install sense-hat`).
* For the homework exercises: any computer with Python 3 and `requests` (no board needed).

> **Good practice:** never share API keys in public repositories or in the tutorial text. Use placeholders (`"XXXXXXXX"`) and, if you accidentally publish a key, regenerate it in your account.

# PART 1: timeapi.io #

Let's start with an easy exercise. Get the current time in your home city from https://timeapi.io. Note that the API does not use city names directly but **IANA time zone names** with the format `Area/City` (for example `Europe/Madrid`, `America/New_York`). Spaces are written with underscores.

```python
import requests

timezone = "Europe/Madrid"
url = "https://timeapi.io/api/Time/current/zone"

# requests builds the query string "?timeZone=Europe/Madrid" for us
params = {"timeZone": timezone}

response = requests.get(url, params=params, timeout=10)

if response.status_code == 200:
    print("Current date and time in " + timezone + ":")
    print(response.json())
else:
    print("Error getting the date and time. Status code:", response.status_code)
```

The returned JSON looks like this (values may vary):

```json
{
  "year": 2026, "month": 10, "day": 30,
  "hour": 17, "minute": 5, "seconds": 12, "milliSeconds": 345,
  "dateTime": "2026-10-30T17:05:12.345",
  "date": "10/30/2026", "time": "17:05",
  "timeZone": "Europe/Madrid", "dayOfWeek": "Friday", "dstActive": false
}
```

`response.json()` returns a Python dictionary, so you can access each field with `data["time"]`, `data["hour"]`, etc.

## Exercise 1.1 ##

Display only the **time**, not the whole JSON. For example:

```
The time in Madrid is: 17:05
```

## Exercise 1.2 ##

Modify the previous program to ask the user for a time zone (for example `Europe/London`) via the command line and display the current time in that place on the screen. Use the `input` function. Handle the case in which the time zone does not exist (the server will answer with an error status code, check it and print a friendly message).

You can check the valid time zones in the [IANA list](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) or by requesting `https://timeapi.io/api/TimeZone/AvailableTimeZones` (which returns a JSON list).


# PART 2: ThingSpeak #

## Task 2.1. Create an account ##

To create your account go to [https://thingspeak.com/](https://thingspeak.com/).

Click on "Get started for free" and sign up if you don't have an account, or sign in if you do (ThingSpeak uses a MathWorks account).

Once you have your account, create a new channel by clicking the "New Channel" button.

![New_channel](https://bitbucket.org/repo/kMKX5xR/images/3273438390-new_channel.png)

After clicking on "New Channel", enter the Name and Description of the data you want to upload to this channel, for example "sensors". Enter the name of your data (like temperature or humidity) in Field 1 and Field 2. If you want to use more fields you can check the box next to each additional field and enter its name.

After this, click on the "Save Channel" button.

To send data to ThingSpeak we need an API key, which we will use later in our Python code. Click on the "API Keys" tab of your channel. You will see two different keys:

* **Write API Key**: needed to upload data (POST).
* **Read API Key**: needed to read data from a *private* channel (GET). Public channels can be read without a key.

Note also the **Channel ID** (shown at the top of the channel page), which is needed to read data.

> **Free account limits:** you can send at most one update every **15 seconds** per channel. Updates sent more often are rejected.

![api_key](https://bitbucket.org/repo/kMKX5xR/images/2239338658-api_key.png)


## Task 2.2. Documentation ##

Check the [ThingSpeak REST API documentation](https://www.mathworks.com/help/thingspeak/rest-api.html). Keep it at hand to check any question you may have. This is the place to look!


## Task 2.3. POST in ThingSpeak ##

First we will upload some data to our channel using the `requests` library.

```python
import requests

# Write API key of your channel
key = "XXXXXXXXXXXXXX"

# URL obtained from the ThingSpeak documentation
url = "https://api.thingspeak.com/update"

# Data to send: field1, field2... and the key
data = {"api_key": key, "field1": 22, "field2": 56}

# Create the request. With "data=" the values are sent in the body
# of the request (Content-Type: application/x-www-form-urlencoded is added automatically)
response = requests.post(url, data=data, timeout=10)

print(response.status_code)
print(response.headers)
print(response.text)   # ID of the new entry, or 0 if it was NOT stored

if response.status_code == 200 and response.text != "0":
    print("Data uploaded correctly. Entry number:", response.text)
else:
    print("Error uploading data (remember: max. one update every 15 s).")
```

**Important:** ThingSpeak answers with status `200` even when the data is rejected (for example, if you send two updates in less than 15 seconds). In that case the body of the response is `0`. That is why we also check `response.text`.

Send several messages (waiting at least 15 seconds between them, you can use `time.sleep(15)`) to have data in the account. Check in the web page, in the "Private View" tab, that the data have been uploaded successfully.

> The same upload can be done with a `GET` request: `https://api.thingspeak.com/update?api_key=XXXX&field1=22&field2=56`. Try it in the browser. Which one is more appropriate for a REST API, and why? (Hint: think about the meaning of each HTTP method.)


## Task 2.4. GET in ThingSpeak ##

Now that we have data in the account, we can make requests to receive data from the channel. If the channel is private we always need to indicate our **Read API key** (parameter `api_key`).

```python
import requests
import json

key = "XXXXXXXXXXXXXXX"   # Read API key (only needed if the channel is private)
channel = "XXXXXXX"       # Put your Channel ID here

# All values (up to 100 by default)
url = "https://api.thingspeak.com/channels/" + channel + "/feeds.json"

# Other options (uncomment one to test it):
# Last entry:
# url = "https://api.thingspeak.com/channels/" + channel + "/feeds/last.json"
# Only the values of one field (for example field 2):
# url = "https://api.thingspeak.com/channels/" + channel + "/fields/2.json"
# Last value of one field:
# url = "https://api.thingspeak.com/channels/" + channel + "/fields/2/last.json"

# Optional parameters: results = number of entries to retrieve
params = {"api_key": key, "results": 5}

response = requests.get(url, params=params, timeout=10)

if response.status_code == 200:
    # Pretty print of the whole JSON
    print(json.dumps(response.json(), indent=4, sort_keys=True))

    # Last value of field1
    print("Last value of field1:")
    feeds = response.json()["feeds"]
    if feeds:
        print(feeds[-1]["field1"])
    else:
        print("Empty list")
else:
    print("Error receiving data. Status code:", response.status_code)
```

Test the commented lines to try the different ways of accessing the data. Notice that the structure of the JSON changes: `/feeds.json` returns a `"channel"` object and a list called `"feeds"`, while `/feeds/last.json` returns directly one entry. Also note that all values are returned as **strings** (use `float()` if you need to operate with them).

You can also check what happens if you send a wrong key or a wrong channel ID (status codes `400`, `404`...).


## Task 2.5. DELETE in ThingSpeak ##

To test the DELETE method we will use a channel. For this you need the **User API key of your profile** (not the channel key). You can find it in your account profile ("My Profile" → "API Keys").

> **Be careful:** deleted data cannot be recovered. Create a specific channel only to be deleted/cleared.

ThingSpeak offers two different operations:

| Request | Effect |
|---------|--------|
| `DELETE https://api.thingspeak.com/channels/<ID>/feeds.json` | Clears **all the data** of the channel (the channel still exists) |
| `DELETE https://api.thingspeak.com/channels/<ID>.json` | **Deletes the channel** completely |

```python
import requests

key = "XXXXXXXXXXXXXX"        # Put your USER API Key here (not the channel key)
CHANNEL_ID = "XXXXXXX"        # Channel to clear (use a test channel!)

# Clear the data of the channel
url = "https://api.thingspeak.com/channels/" + CHANNEL_ID + "/feeds.json"

# To delete the whole channel use instead:
# url = "https://api.thingspeak.com/channels/" + CHANNEL_ID + ".json"

params = {"api_key": key}

response = requests.delete(url, params=params, timeout=10)

if response.status_code == 200:
    print(response.status_code)
    print(response.headers)
    print(response.text)
else:
    print("Error deleting data. Status code:", response.status_code)
```

After running it, check in the web page that the data (or the channel) has disappeared.


## Exercise 2.1 ##

Write a program that reads data from a sensor (Sense HAT: temperature and humidity, for example) and posts it to your ThingSpeak channel every 15 seconds or more.

Hints:

```python
from sense_hat import SenseHat
sense = SenseHat()
temperature = sense.get_temperature()
humidity = sense.get_humidity()
```

* Use a loop with `time.sleep()` between measurements.
* The temperature of the Sense HAT is usually higher than the real one because of the heat of the Raspberry CPU. It is enough for this practice, but you can round the value with `round(temperature, 1)`.
* Handle connection errors with `try/except requests.exceptions.RequestException`, so the program does not stop if the network fails.

## Exercise 2.2 ##

Write a program that gets the last data from the server and displays it on the Sense HAT screen.

Hint: use the `/feeds/last.json` or `/fields/1/last.json` endpoint and `sense.show_message(text)` to scroll the text on the LED matrix.


# PART 3: OpenWeatherMap #

Get the current temperature in your home city from https://openweathermap.org/.

![3617262204-openweather1.png](https://bitbucket.org/repo/kMKX5xR/images/1049456887-3617262204-openweather1.png)

First you need to create a free account and get an **API key** ("My API keys" in your profile). Note that a new key can take some minutes (up to a couple of hours) to be activated; until then you will receive a `401` error.

Use something like:

```python
import requests

api_key = "XXXXXXXXXXXXXXXXXXXX"
city = "Madrid,ES"          # city name and country code
url = "https://api.openweathermap.org/data/2.5/weather"

# units=metric returns the temperature in degrees Celsius (default is Kelvin)
params = {"q": city, "appid": api_key, "units": "metric"}

response = requests.get(url, params=params, timeout=10)

if response.status_code == 200:
    data = response.json()
    temperature = data["main"]["temp"]
    print("Current temperature in " + city + ":", temperature, "ºC")
else:
    print("Error. Status code:", response.status_code)
```

You can also search by city ID (`"id": idcity`) instead of by name, using the list of IDs available in the OpenWeatherMap documentation. Print the full JSON (`print(json.dumps(data, indent=4))`) to see which other values are available (humidity, pressure, wind...).

* Display it on the screen.
* Use this value to upload it to your ThingSpeak channel (for example in `field3`, or in a new channel together with the values of your Sense HAT, so you can compare the temperature measured by your sensor with the real one).


# HOMEWORK #

These exercises can be done at home on any computer with Python 3 and the `requests` library. **No Raspberry Pi or Sense HAT is needed.** For the ones that use ThingSpeak, create a new channel with the fields indicated in each exercise.

## Homework 1: World clock ##

Using `timeapi.io`, write a program that:

1. Defines a list with at least 5 time zones (for example `Europe/Madrid`, `America/New_York`, `Asia/Tokyo`, `Australia/Sydney`, `America/Mexico_City`).
2. Requests the current time of each one and prints a table like this:

```
Time zone              Time    Day
Europe/Madrid          17:05   Friday
America/New_York       12:05   Friday
Asia/Tokyo             01:05   Saturday
...
```

3. Finally, asks the user for two time zones and prints the **time difference in hours** between them.

Hints: use the fields `time`, `dayOfWeek` and `hour` of the JSON. If a time zone fails (status code different from 200), print a message and continue with the next one instead of stopping the program.

## Homework 2: Simulated sensor + statistics ##

Since you do not have a sensor, you will simulate it.

1. Create a ThingSpeak channel with two fields: `temperature` and `humidity`.
2. Write a program that generates 10 random measurements (`import random`, for example temperature between 15 and 30 ºC and humidity between 30 and 80 %) and posts them to the channel, waiting 15 seconds between each one (`time.sleep(15)`). Check that each response is not `"0"`.
3. Write a second program that reads the last 10 entries of the channel (`results=10`) and prints:
   * the **average**, **minimum** and **maximum** of the temperature,
   * the entry number and the time (`created_at`) of the maximum value.
4. (Optional) Plot the temperature with `matplotlib` (`pip install matplotlib`).

Hints: the values returned by ThingSpeak are strings, convert them with `float()`. Some entries may have a `None` value in a field if it was not sent; ignore them.

## Homework 3: Weather station ##

Combine the three APIs of this practice in a single program, without any board:

1. Ask the user for a city (for example `Valencia,ES`) and get its current temperature and humidity from **OpenWeatherMap** (`data["main"]["temp"]`, `data["main"]["humidity"]`).
2. Get the local time of that city from **timeapi.io** (you can use the time zone name that you ask the user, or the `timezone` offset returned by OpenWeatherMap, in seconds).
3. Upload temperature and humidity to a ThingSpeak channel.
4. Save every query in a local text file `log.csv` with the format `date,time,city,temperature,humidity` (open the file in append mode, `"a"`).
5. Repeat the process every 60 seconds for 5 iterations, and handle network errors with `try/except requests.exceptions.RequestException` so the program does not crash if one request fails.

Questions to answer in a comment at the beginning of your code:
* Which HTTP methods have you used and for what?
* What status codes can each of the three services return if something goes wrong?
* Where have you stored your API keys? Is it safe to upload your code to a public repository with them inside? How could you avoid it? (Hint: environment variables, `os.environ["MY_KEY"]`.)
