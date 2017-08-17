## Postman direct embedded link:
Postman Link:
https://www.getpostman.com/collections/fcd9996e37297532bce6

Just click on the above link to get all the API's request calls in your local postman.

![Postman upload api folder](https://user-images.githubusercontent.com/9073610/29364896-a5874402-82b2-11e7-92cd-a44449db3c74.PNG)

### Getting API_KEY
get on `/api/generatekey?unique_number={your_mobile_number}` will give you the api_key.

**NOTE: API_KEY needs to pass for all the images routes, starting with `/api/images/`. Can be passed in the headers for or in the url as token as the key and API_KEY as the value.**
***


![postman4](https://user-images.githubusercontent.com/9073610/29366543-ea35a4a4-82b7-11e7-92c3-9b7944f52767.PNG)

### Upload Image
post on `/api/images/?token={{API_KEY}}` in postman will give something like-

![postman2](https://user-images.githubusercontent.com/9073610/29365667-6e482184-82b5-11e7-90c6-903be2edf563.PNG)

### Get ALL Images
get on `/api/images` will give you all the images related to this api access user. Token is passed in the headers.

![postman3](https://user-images.githubusercontent.com/9073610/29366434-9fdf84c4-82b7-11e7-9a81-273b9f2ddc4b.PNG)

### Delete a image
delete on `/api/images/'image_name.ext'` will delete the image from the server. Token is passed in the headers.

![postman5](https://user-images.githubusercontent.com/9073610/29366642-2f3d67da-82b8-11e7-9807-31e06a2adea4.PNG)
