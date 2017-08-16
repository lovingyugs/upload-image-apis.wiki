Welcome to the upload-image-apis wiki!

## API specs
### Generating API_KEY api's
you can get your api_key with this route.
- **GET** `http://localhost:3000/api/generatekey/` will give you your _API_KEY_ . Response will be-
```
{
    "API_KEY": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoxLCJpYXQiOjE1MDI4ODc0OTEsImV4cCI6MTUwMj...",
    "msg": "This is your API_KEY to upload images."
}
```
### Image API's
All the API's need _API_KEY_ to pass as token either in the URL or in the headers or in the body. Example-
```
http://localhost:3000/api/images/?token=API_KEY
or
http://localhost:3000/api/images/
and pass the API_KEY in the headers with the key as x-access-token and value as API_KEY.
```

 - **GET** images: all images linked to the provided access key. `/api/images` . Pass the token in the headers or in url.
 - **GET** images: one image `/api/images/'image_name.ext' (name with extension without quotes)`.
 - **POST** images: create a new image. `/api/images`. Pass the image in the form-data. 
 - **PATCH** images: update one image `/api/images`. Pass the image in the form-data.
 - **DELETE** images: delete one image `/api/images/'image_name.ext' (name with extension without quotes)`
