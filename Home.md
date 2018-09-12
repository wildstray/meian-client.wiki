# Welcome to the meian-client wiki!

**meian-client** is a python TCP client for proprietary protocol of safety alarm systems of Shenzhen Meian Technology.

## Premise

Shenzhen Meian Technology products are widely known and marketed low cost safety alarm systems. Sold all around the world with custom OEM brand names and logos (the generic one is **Focus**, anyway I prefer to avoid other brand named cause I don't want to get in trouble with vendors).

These safety alarms can be configured and managed via web interface or mobile app for Android and iOS.

Mobile apps communicate with the alarm box or cloud server with a proprietary encrypted protocol.

With a bit reverse engineering and using a demo installation I wrote this python client. I had nothing to do with Meian, simply I wish/need some bindings for home automation so I wrote it. Moreover I think that flaws and security issues of the protocol should be known.

If you want to look for Meian/Focus alarms or verify if your safety alarm system is manifactured by Meain, take a look to their website: [Shenzhen Meian Technology Co. Ltd](http://www.meiantech.com/)

## Meain protocol

Communications occurs on TCP port 18034. There are three message types: 1) get/set ('@ieM') 2) push ('@alA') 3) keepalive ('%maI'). 

An example of message exchange (without blank spaces, put only for better clarity):

C: `@ieM 0123 0001 0000<encrypted request>0123`

S: `@ieM 0200 0001 0000<encrypted response>-001`

First 4 bytes is the message type, next four bytes are size of encrypted data, next four bytes are a sequence number (I think for asyncronous communications), next four bytes are always zeroes then there is an encrypted request or response. Last four bytes are size of encrypted data for request, 0000 or -001 for response. Headers and footer are ASCII, encypted data is binary.

Request and response are RESTful XML XOR encrypted with a 128 bytes key. An example or cleartext request and response:

C: `<Root><Host><GetAlarmStatus><DevStatus/><Err/></GetAlarmStatus></Host></Root>`

S: `<Root><Host><GetAlarmStatus><DevStatus>TYP,DISARM|1</DevStatus><Err>ERR|00</Err></GetAlarmStatus></Host></Root>`

XML tags values have headers that defines data type and data lenght (es. STR, PWD, NUM, BOL).

An example of push alarm message:

S: `<Root><Host><Alarm><Cid>STR,4|3441</Cid><Content>STR,12|M. Partielle</Content><Time>DTA|2018.09.02.01.12.01</Time><Zone>S32,0,99|70</Zone><ZoneName>STR,16|</ZoneName><Name>STR,15|ORION IP2      </Name><Err/></Alarm></Host></Root>`

get/set request requires username/password authentication, push subscription don't.

## Meain Client

The clients exposes two classes:

* **MeianClient()**: this is syncronous TCP client to get and set alarm box parameters and to get events and logs.
* **MeianPushClient()**: this is an asyncronous TCP client to subscribe and received push events/alarms.

## TODO

* better test case
* better error management?
* debugging/logging?
* any ideas for lists? is it a correct approach to get and return all list items instead of 2, 8 or so with an offset?
* _xmlread(): there are all data types and they are processed in the best way?
* would it be possibile to write an _xmlwrite() processor to automagically set the data type for the value?
* MeianPushClient(): any PR is welcome!
* testing on different alarm box models and firmware versions
* listen audio from alarm box? there is a microphone, is connected to the GSM module or could be used to stream audio over IP? and how?
* how to export the alarm box configuration at all?
* packet capture, analyze and write SetRemote(), SetSensor() and SetSwitch() missing set functions.
