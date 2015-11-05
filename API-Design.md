This document describes the available endpoints, as well as the endpoints' request and response formats, for the Thermonitor API.

## Endpoints ##
### `api/<version>` ###
#### `OPTIONS` ####
Get the supported methods for this endpoint.

#### ` GET` ####
Get an object containing this endpoint's child endpoints.

### `api/<version>/sensors` ###
#### `OPTIONS` ####
Get the supported methods for this endpoint.

#### `GET` ####
Get an object containing the subset of `Sensor`s that satisfy the specified criteria.

Arguments:  
`zone_ids` -- [Optional] A comma-separated list of `Zone` IDs. If specified, only `Sensor`s belonging to the specified `Zone`s will be included in the result set. See also: the `api/<version>/zones/<id>` endpoint.  
`sensor_ids` -- [Optional] A comma-separated list of `Sensor` unique IDs. If specified, only `Sensor`s with matching unique IDs will be included in the result set. See also: the `api/<version>/sensor/<unique_id>` endpoint.  
`sort_by` -- [Optional] The name of the field by which the results will be sorted. If omitted, the ID field will be used.  
`sort_order` -- [Optional] The sort direction for the result set. _Must_ be either `ascending` or `descending`. If omitted, the results will be sorted in ascending order.  
`limit` -- [Optional] The maximum number of elements to include in the result set. If omitted, all elements will be included.  
`skip` -- [Optional] The number of elements to skip in the result set. If omitted, the first available elements will be included.  

Returns:  
An object containing the subset of `Sensor`s that satisfy the specified criteria. The object will have the following properties:  
`_url` -- The absolute URL from which the response was requested.  
`_count` -- The number of elements in the response's result set.  
`result` -- An array of the `Sensor` objects that satisfy the specified criteria.

See the `api/<version>/sensors/<unique_id>`endpoint documentation for details about the `Sensor` data model.

### `api/<version>/sensors/<unique_id>` ###
#### `OPTIONS` ####
Get the supported methods for this endpoint.

#### `GET` ####
Get the details for the `Sensor` with the specified unique ID.

Returns:  
The details for the `Sensor` with the specified unique ID. The object will have the following properties:  
`_url` -- The `Sensor`'s absolute URL.  
`unique_id` -- The unique identifier of the `Sensor`.  
`name` -- The user-defined name of the `Sensor`.  
`notes` -- Optional, additional user-defined notes for the `Sensor`.  
`zone` -- The `Zone` to which the sensor belongs. See the `api/<version>/zones/<id>` endpoint documentation for details about the `Zone` data model.  
`min_value` -- The lower-bound value of the `Sensor`'s alert-triggering range.  
`max_value` -- The upper-bound value of the `Sensor`'s alert-triggering range.  
`min_value_operator` -- The mathematical operator used to compare a value to `min_value` to determine whether an alert should be triggered. Will be one of `<`, `<=`, `>`, or `>=`.  
`max_value_operator` -- The mathematical operator used to compare a value to `max_value` to determine whether an alert should be triggered. Will be one of `<`, `<=`, `>`, or`>=`.  
`last_value` -- The most recent data value reported by the `Sensor`.  

#### `PUT` ####
Replace the complete set of modifiable values for the `Sensor` with the specified unique ID.

Arguments:  
`api_key` -- The API key for the `Zone` to which the `Sensor` belongs. If this key is invalid, the request will be rejected.  
`name` -- The user-defined name of the `Sensor`. May _not_ be an empty or null-like value.  
`notes` -- The optional, additional user-defined notes for the `Sensor`. May be an empty or null-like value.  
`zone_id` -- The ID of the `Zone` to which the sensor belongs.  
`min_value` -- The lower-bound value of the `Sensor`'s alert-triggering range.  
`max_value` -- The upper-bound value of the `Sensor`'s alert-triggering range.  
`min_value_operator` -- The mathematical operator used to compare a value to `min_value` to determine whether an alert should be triggered. _Must_ be one of `<`, `<=`, `>`, or `>=`.  
`max_value_operator` -- The mathematical operator used to compare a value to `max_value` to determine whether an alert should be triggered. _Must_ be one of `<`, `<=`, `>`, or`>=`.  

#### `PATCH` ####
Replace a partial set of modifiable values for the `Sensor` with the specified unique ID.

Arguments:  
`api_key` -- The API key for the `Zone` to which the `Sensor` belongs. If this key is invalid, the request will be rejected.  
`name` -- [Optional] The user-defined name of the `Sensor`. May _not_ be an empty or null-like value.  
`notes` -- [Optional] The optional, additional user-defined notes for the `Sensor`. May be an empty or null-like value.  
`zone_id` -- [Optional] The ID of the `Zone` to which the sensor belongs.  
`min_value` -- [Optional] The lower-bound value of the `Sensor`'s alert-triggering range.  
`max_value` -- [Optional] The upper-bound value of the `Sensor`'s alert-triggering range.  
`min_value_operator` -- [Optional] The mathematical operator used to compare a value to `min_value` to determine whether an alert should be triggered. _Must_ be one of `<`, `<=`, `>`, or `>=`.  
`max_value_operator` -- [Optional] The mathematical operator used to compare a value to `max_value` to determine whether an alert should be triggered. _Must_ be one of `<`, `<=`, `>`, or`>=`.  

### `api/<version>/sensors/<unique_id>/data` ###
#### `OPTIONS` ####
Get the supported methods for this endpoint.

#### `GET` ####
Get a collection of `SensorData` values for the `Sensor` with the specified unique ID. See also: the `api/<version>/data` endpoint.

Arguments:  
`sort_by` -- [Optional] The name of the field by which the results will be sorted. If omitted, the ID field will be used.  
`sort_order` -- [Optional] The sort direction for the result set. _Must_ be either `ascending` or `descending`. If omitted, the results will be sorted in ascending order.  
`limit` -- [Optional] The maximum number of elements to include in the result set. If omitted, all elements will be included.  
`skip` -- [Optional] The number of elements to skip in the result set. If omitted, the first available elements will be included.  
`start_date` -- [Optional] If specified, only data reported after this value will be included in the result set. Dates _must_ be specified in the ISO 8601 format, e.g., `2015-11-05T20:12:33.140Z`.  
`end_date` -- [Optional] If specified, only data reported before this value will be included in the result set. Dates _must_ be specified in the ISO 8601 format, e.g., `2015-11-05T20:12:33.140Z`.

Returns:  
An object containing a subset of the specified `Sensor`'s `SensorData` objects that satisfy the specified criteria. The object will have the following properties:  
`_url` -- The absolute URL from which the response was requested.  
`_count` -- The number of elements in the response's result set.  
`result` -- An array of the `SensorData` objects that satisfy the specified criteria.

See the `api/<version>/sensors/<unique_id>/data/<id>`endpoint documentation for details about the `SensorData` data model.

#### `POST` ####
Create a new `SensorData` object for the `Sensor` with the specified unique ID.

If a `Sensor` with the specified unique ID does not exist, a new object will be created.

Arguments:  
`api_key` -- The API key for the `Zone` to which the `Sensor` belongs. If this key is invalid, the request will be rejected.  
`datetime` -- The date and time and which this value was reported. Dates _must_ be specified in the ISO 8601 format, e.g., `2015-11-05T20:12:33.140Z`.  
`value` -- The data point value. Values _must_ be specified as numbers with one significant decimal place, e.g., `22.2`.

### `api/<version>/sensors/<unique_id>/data/<id>` ###
#### `OPTIONS` ####
Get the supported methods for this endpoint.

#### `GET` ####
Get the details for the `SensorData` object with the specified ID.

Returns:  
The details for the `SensorData` object with the specified ID. The object will have the following properties:  
`_url` -- The `SensorData` object's absolute URL.  
`id` -- The ID of the `SensorData` object.
`datetime` -- The date and time at which the value was reported. Dates will be specified in the ISO 8601 format, e.g., `2015-11-05T20:12:33.140Z`.  
`value` -- The data point value. Values are specified as numbers with one significant decimal place, e.g., `22.2`.  
`sensor` -- The `Sensor` object to which the data point belongs. See the `api/<version>/sensors/<unique_id>`endpoint documentation for details about the `Sensor` data model.

### `api/<version>/zones` ###
#### `OPTIONS` ####
Get the supported methods for this endpoint.

#### `GET` ####
Get an object containing the subset of `Zone`s that satisfy the specified criteria.

Arguments:  
`zone_ids` -- [Optional] A comma-separated list of `Zone` IDs. If specified, only `Zone`s with matching IDs will be included in the result set.  
`sensor_ids` -- [Optional] A comma-separated list of `Sensor` unique IDs. If specified, only `Zone`s associated with the specified `Sensor`s will be included in the result set.  
`sort_by` -- [Optional] The name of the field by which the results will be sorted. If omitted, the ID field will be used.  
`sort_order` -- [Optional] The sort direction for the result set. _Must_ be either `ascending` or `descending`. If omitted, the results will be sorted in ascending order.  
`limit` -- [Optional] The maximum number of elements to include in the result set. If omitted, all elements will be included.  
`skip` -- [Optional] The number of elements to skip in the result set. If omitted, the first available elements will be included.  

Returns:  
An object containing the subset of `Zone`s that satisfy the specified criteria. The object will have the following properties:  
`_url` -- The absolute URL from which the response was requested.  
`_count` -- The number of elements in the response's result set.  
`result` -- An array of the `Zone` objects that satisfy the specified criteria.

See the `api/<version>/zones/<unique_id>`endpoint documentation for details about the `Zone` data model.

### `api/<version>/zones/<id>` ###
#### `OPTIONS` ####
Get the supported methods for this endpoint.

#### `GET` ####
Get the details for the `Zone` with the specified ID.

Returns:  
The details for the `Zone` with the specified ID. The object will have the following properties:  
`_url` -- The `Zone`'s absolute URL.  
`id` -- The UD of the `Zone`.  
`name` -- The user-defined name of the `Zone`.  
`notes` -- Optional, additional user-defined notes for the `Zone`.  
`sensors` -- A collection

#### `PUT` ####
Replace the complete set of modifiable values for the `Zone` with the specified ID.

Arguments:  
`api_key` -- The API key for the `Zone`. If this key is invalid, the request will be rejected.  
`name` -- The user-defined name of the `Zone`. May _not_ be an empty or null-like value.  
`notes` -- The optional, additional user-defined notes for the `Zone`. May be an empty or null-like value.  

#### `PATCH` ####
Replace a partial set of modifiable values for the `Zone` with the specified ID.

Arguments:  
`api_key` -- [Optional] The API key for the `Zone`. If this key is invalid, the request will be rejected.  
`name` -- [Optional] The user-defined name of the `Zone`. May _not_ be an empty or null-like value.  
`notes` -- [Optional] The optional, additional user-defined notes for the `Zone`. May be an empty or null-like value.

### `api/<version>/data` ###
#### `OPTIONS` ####
Get the supported methods for this endpoint.

#### `GET` ####
Get an object containing the subset of `SensorData` objects that satisfy the specified criteria.

Arguments:  
`zone_ids` -- [Optional] A comma-separated list of `Zone` IDs. If specified, only data reported by `Sensor`s belonging to the specified `Zone`s will be included in the result set. See also: the `api/<version>/zones/<id>` endpoint.  
`sensor_ids` -- [Optional] A comma-separated list of `Sensor` unique IDs. If specified, only data reported by `Sensor`s with matching unique IDs will be included in the result set. See also: the `api/<version>/sensor/<unique_id>/data` endpoint.  
`sort_by` -- [Optional] The name of the field by which the results will be sorted. If omitted, the `datetime` field will be used.  
`sort_order` -- [Optional] The sort direction for the result set. _Must_ be either `ascending` or `descending`. If omitted, the results will be sorted in ascending order.  
`limit` -- [Optional] The maximum number of elements to include in the result set. If omitted, all elements will be included.  
`skip` -- [Optional] The number of elements to skip in the result set. If omitted, the first available elements will be included.  
`start_date` -- [Optional] If specified, only data reported after this value (inclusive) will be included in the result set. Dates _must_ be specified in the ISO 8601 format, e.g., `2015-11-05T20:12:33.140Z`.  
`end_date` -- [Optional] If specified, only data reported before this value (inclusive) will be included in the result set. Dates _must_ be specified in the ISO 8601 format, e.g., `2015-11-05T20:12:33.140Z`.  
`min_value` -- [Optional] If specified, only values greater than this value (inclusive) will be included in the result set.  
`max_value` -- [Optional] If specified, only values less than this value (inclusive) will be included in the result set.

Returns:  
An object containing the subset of `Sensor`s that satisfy the specified criteria. The object will have the following properties:  
`_url` -- The absolute URL from which the response was requested.  
`_count` -- The number of elements in the response's result set.  
`result` -- An array of the `SensorData` objects that satisfy the specified criteria.

See the `api/<version>/sensors/<unique_id>/data/<id>`endpoint documentation for details about the `SensorData` data model.