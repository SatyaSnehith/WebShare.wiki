# HTTP APIs used by the Web App 
<details>
  <summary>Image preview for images, videos and icon of android applications </summary><br/>

`GET` <code>/api/image/<b>{file id}</b></code>

Uses [Coil](https://coil-kt.github.io/coil/) for svg and [Glide](https://bumptech.github.io/glide/) for other image formats and video formats

##### Responses

| http code     | content-type                      | response                                                            |
|:------------- |:--------------------------------- |:--------------------------------------------------------------------|
| `200`         | `text/plain`                      | Image in base64 format                                              |
| `404`         | `application/json`                | `{"error":"image not found"}`                                       |

</details>
