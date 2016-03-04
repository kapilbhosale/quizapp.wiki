#### HTTP Headers
Will be common for all the request except **request_sms**

`Request-Type`

`Timestamp`

`Content-Type`

`Authorization` : `Token api_key="afbadb4ff8485c0adcba486b4ca90cc4"`



<hr/>
#### Registration
**URL:** /register

**Method:** POST

**Request:**
<pre>
{
    "user": {
        "email": "a@b.com",
        "user_name": "9167723424"
    },
    "device_info": {
        "device_id": "abc123",
        "serial_num": "def123",
        "android_id": "ghi123",
        "model": " ",
        "board": " ",
        "brand": "Lg nexus",
        "device": " ",
        "hardware": " ",
        "manufacturer": " ",
        "product": " ",
        "android_os": " "
    }
}
</pre>

**Response:**
<pre>
{
  "status": true,
  "api_key": "afbadb4ff8485c0adcba486b4ca90cc4",
  "error": null
}
</pre>
