Welcome to the upload-image-apis wiki!

## API specs

For postman embedded link see here: https://github.com/lovingyugs/upload-image-apis/wiki/postman
### Generating API_KEY API's-
You can get your api_key with this route. You have to give your mobile number(10 digits valid mobile number) to get access to the API_KEY.
- **GET** `http://localhost:3000/api/generatekey/?unique_number={your_mobile_number}` will give you your _API_KEY_ . Response will be-
```
{
    "API_KEY": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoxLCJpYXQiOjE1MDI4ODc0OTEsImV4cCI6MTUwMj...",
    "msg": "This is your API_KEY to upload images."
}
```
### Image API's-
All the requests need to pass **_API_KEY_** as token either in the URL or in the headers or in the body. Example-
```
http://localhost:3000/api/images/?token=API_KEY
or
http://localhost:3000/api/images/
and pass the API_KEY in the headers with the key as x-access-token and value as API_KEY.
```

 - **GET**  `/api/images` will get all the images linked to the provided access key. Pass the token in the headers or in url.
 - **GET**  `/api/images/'image_name.ext' (name with extension without quotes)` will get single image with the given name.
 - **POST** `/api/images` Uploads a new Image. Pass the image in the form-data. 
 - **PATCH** `/api/images` Updates the image . Pass the image in the form-data.
 - **DELETE** `/api/images/'image_name.ext' (name with extension without quotes)` delete one image.
