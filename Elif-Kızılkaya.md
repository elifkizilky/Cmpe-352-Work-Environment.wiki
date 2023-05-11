### Important Issues Related to the Practice Application

* [#158](https://github.com/bounswe/bounswe2023group7/issues/158): Described the functionalities I'm going to implement, their views, endpoints, model and steps to my overall task.
* [#161](https://github.com/bounswe/bounswe2023group7/issues/161): Described my database model for API with its indexes and functions.
* [#162](https://github.com/bounswe/bounswe2023group7/issues/162): Described my endpoints separately and divide my overall task into steps
* [#163](https://github.com/bounswe/bounswe2023group7/issues/163): Related to Unit test
* [#173](https://github.com/bounswe/bounswe2023group7/issues/173): Constructing the frontend project (aka. client folder)
* [#185](https://github.com/bounswe/bounswe2023group7/issues/185): Frontend for Landing page- Home Page
* [#198](https://github.com/bounswe/bounswe2023group7/issues/198): Described my frontend views for my functions

 
### Third-Party URIs

I utilized the IP geolocation API, which is an API provided by Abstract API. This API allows retrieving location information based on a user's IP address. It provides data such as the city, region, country, country flag, postal code, and time information which I make use of.

To make the API call, I used the following URI: [https://ipgeolocation.abstractapi.com/v1/?api_key=${process.env.LOCATION_TOKEN}&ip_address=${req.query.ip_address}](https://ipgeolocation.abstractapi.com/v1/?api_key=$%7Bprocess.env.LOCATION_TOKEN%7D&ip_address=$%7Breq.query.ip_address%7D).

This URI is used to send a request to the IP geolocation API of Abstract API. The "${process.env.LOCATION_TOKEN}" part represents the API key, which is a local environment variable and should be provided by you. The "${req.query.ip_address}" is the request parameter used to obtain the user's IP address.

If you would like to learn more about the API, you can visit this [link](https://www.abstractapi.com/api/ip-geolocation-api).

### API Functions
### Unit Tests
### Sample Calls
### Other Significant Work
### Challenges