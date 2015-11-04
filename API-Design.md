## Methods
base uri: https://sqrts.com/thermonitor/api/1/

#### ``sensor/``
returns the payload of a specific sensor.
* ``guid`` - a valid guid of a known sensor

##### Response
* ``sensor_label`` - human-friendly label
* ``latest_temp`` - latest recorded temperature
* ``latest_alert`` - datetime of this sensors latest alert
* ``created`` - datetime of when this sensor was added to thermonitor``

#### ``zone/``
returns a list of sensors within a given zone.
* ``token`` - a valid zone token

##### Response

#### ``report/``
returns a payload of temperature records.
* ``start-date`` - a datetime to mark the start of the range
* ``end-date`` - a datetime to mark the end of the range
* ``zone_token`` - a valid zone token to filter records for only this zone

##### Response
