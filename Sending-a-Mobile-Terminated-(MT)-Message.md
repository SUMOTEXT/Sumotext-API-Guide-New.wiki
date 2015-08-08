# Sending an MT

In order to use the SUMOTEXT API to send an MT, your server's IP Address and your SUMOTEXT API Key must be registered in the SUMOTEXT API Database and tied to a specific account and dedicated short code. All clients can send messages from inside our online campaign management tools. However, if you have a dedicated short code, you are free to send messages from your own internal system via this API.

When you want to send an MT text message from your own system, SUMOTEXT will provide a dedicated HTTPS URL. Use HTTP GET with 6 query string parameters. Parameter names are case sensitive and all lower case.

#### URL
    https://api.sumotext.com/api/sumopost/post	

#### Parameters

Parameter | Description
----- | -----
apikey | SUMOTEXT API key
mobile | Number to send MT to.
carrier | Carrier code for Mobile Number.
shortcode | Short code used.
key | Keyword, may be specific or default.
msg | Message to be sent.

All parameter and key names are case sensitive, use all lower case for all key names

