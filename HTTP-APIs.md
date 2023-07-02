# HTTP APIs used by the Web App
<details>
  <summary><code>POST</code> <code>/api/status</code> <code>Create user or check if user exists</code></summary><br/>

Checks if the user id is valid. If the user id is valid, responds with same user id else responds with newly created user id.

##### Parameters

| name      |  type     | data type               | description                                                           |
|:--------- |:--------- |:----------------------- |:--------------------------------------------------------------------- |
| None      |  required | JSON                    | `{"os":"Linux","userId":"Njg4MzA0NzE0NjA1"}`                            |

##### Responses

| http code     | content-type                      | response                                                            |
|:------------- |:--------------------------------- |:--------------------------------------------------------------------|
| `200`         | `application/json`                | `{"isAuthorized":true,"isBlocked":false,"isSecurityEnabled":false,"name":"User_2","id":"Njg4MzA2NTIyMTU1"}`               |


</details>

<details>
  <summary><code>GET</code> <code>/api/image/<b>{file id}</b></code> <code>Image preview for images, videos and icon of android applications</code></summary><br/>

Uses [Coil](https://coil-kt.github.io/coil/) for svg and [Glide](https://bumptech.github.io/glide/) for other image formats and video formats


##### Responses

| http code     | content-type                      | response                                                            |
|:------------- |:--------------------------------- |:--------------------------------------------------------------------|
| `200`         | `text/plain`                      | Image in base64 format                                              |
| `404`         | `application/json`                | `{"error":"image not found"}`                                       |

</details>
