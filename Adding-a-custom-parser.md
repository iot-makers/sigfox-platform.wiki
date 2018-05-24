**Let's focus on how to add your new parser in order to decode custom payloads.**

You must respect a particular ontology such as the payload variable name, the geolocation structure _(if any)_ and the result of the function you will write.

### 1. The payload variable name: `var payload`

This variable will automatically contain the Sigfox message hexadecimal frame used for your parsing, make sure to name it as above.

### 2. The result of the parser

This has to be an **array of objects**. Each object has to follow this structure:

* key
* value
* type
* unit

```javascript
var obj = {};
obj.key = ; //(string) a key name
obj.value = ; //(any) a value
obj.type = ; //(string) a type (string, number, boolean)
obj.unit = ; //(string) a unit or none ('°C', '%', '')
```

#### Geolocation

> Payloads can contain GPS coordinates, WiFi mac address, BLE mac address & more... The platform can decode these automatically and create geoloc objets linked to receveived messages.

If the payload cointains GPS coordinates you have to respecting the following naming for latitude and longitude keys:

```javascript
obj = {};
obj.key = 'lat';
obj.value = 48.858093;
obj.type = 'number';
obj.unit = '';
parsedData.push(obj);
obj = {};
obj.key = 'lng';
obj.value = 2.294694;
obj.type = 'number';
obj.unit = '';
parsedData.push(obj);
```

#### Creation date

If you wish to override the creation date of the message and if the payload cointains a timestamp, you have to follow:

```javascript
obj = {};
obj.key = 'time';
obj.value = new Date(1527149661 * 1000);
obj.type = 'date';
obj.unit = '';
parsedData.push(obj);
```

### Example
```javascript
var payload,
  temperature,
  parsedData = [],
  obj = {};

// If byte #1 of the payload is temperature (hex to decimal)
temperature = parseInt(payload.slice(0, 2), 16);

// Store objects in parsedData array
obj = {};
obj.key = 'temperature';
obj.value = temperature;
obj.type = 'number';
obj.unit = '°C';
parsedData.push(obj);

//console.log(parsedData);
return parsedData;
```

Returns:

If the hexadecimal payload is '11'.
```javascript
[
  {
    "key": "temperature",
    "value": 17,
    "type": "number",
    "unit": "°C"
  }
]
```