(Just gathering some notes here; for whatever ends up being useful, we can pull it out into separate 'guides / tutorials' and etc.)

### Development log, DWB

- Dec 26. DWB. Looked into to options for easy ssh into R-Pi, Raspbian vs. Occidentalis, etc. [Time: 1 hour]

- Sunday, Dec 28. DWB. Soldered together 10 DOF sensors, tested out with Arduino.  [Time: 1 hour]

- Monday, Dec 29. DWB. Got Google Text-To-Speech API working. Also: reading in values from 10 DOF sensor: temp, barometric pressure, and compass heading.  Python script gets values from sensor via Arduino and converts to speech using remote API.  Needed to modify sound defaults (made note of this in the wiki).  Next step: a more robust 'call and response' Serial interface between the Arduino and the RPi. Video demo: https://www.youtube.com/watch?v=1SNMgbJMnVA&feature=youtu.be [Time: about 5 hours].

- Tuesday, Dec 30. DWB. Worked on serial interface between RPi and Arduino.  Have basic 'RPi asks Arduino for value, listens for response' functionality working now when testing with laptop, along with error catching in the python script.  Next: try on RPi.  [Time: 2 hours]

- Wed, Dec 31. DWB.  Now the RPi first queries the sensor for a reading over serial, and the sensor replies with a value.  This should be more stable.  Use: pitchrollheading_talkback.ino loaded on the arduino, and rpi_talkback.py on the RPi. [Time: 1.5 hours]

- We, Jan 7. DWB.  Spent some time with Catherine and James learning about the vacuum-forming process; installed Flask locally for use in testing the Joke API. [Time: 1 hour]