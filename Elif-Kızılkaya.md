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

I have created three functions, including two GET requests and one POST request. These functions are as follows:

* `history` - **GET**:
This function retrieves the location history information of a logged-in user based on their email from the database. The route used for this function is _http://localhost:8080/api/location/history_. If the user's email is not available, indicating that they are not logged in, it returns a 400 error code. Otherwise, it successfully returns the user's location history.

* `addLocation` - **POST**:
This function adds the user's location information to the database using their IP address and email. To accomplish this, a call is made to the IP Geolocation API using the IP address. From the data received in the API response, the city, region, postal code, country, country flag, and current time information are extracted and stored in the database along with the user's email. If the IP address and email are not provided, it returns a 400 error code. The route used for this function is _http://localhost:8080/api/location/addLocation?ip_address=${userIP}_

* `findLocation` - **GET**:
In this function, the location information is returned based on the provided IP address. To achieve this, a call is made to the IP Geolocation API using the IP address. Along with the IP address, the retrieved data from the API call, including the city, region, country, country flag, postal code, and current time information, is sent as a response. The route used for this function is _http://localhost:8080/api/location/findLocation?ip_address=${userIP}_

These functions allow for managing location-related data, retrieving location history, adding new location entries to the database, and finding location information based on an IP address.
### Unit Tests
### Sample Calls
### Other Significant Work
### Challenges