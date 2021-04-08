API used to list likes/liked for a post, a comment, or an author.

**Note:** To create a like, use the inbox endpoint!

## All endpoints below are paginated (default page size 20)
### Sample Params for Pagination 
| Pramas | Required / optional | Description | Type | More |
|:---:|---|---|---|---|
| page | optional | Page number | Param | **Default**: 1
| size | optional | Number of items in a page | Param | **Default**: 20

## 1. List likes for a post
### Endpoints
**GET**: `/api/author/{author_id}/posts/{post_id}/likes`

### Endpoint Requirements
Authenticated

### Sample Response:
The following is a sample response from the endpoint:
```
{   
    "type": "likes",
    "items": [
       {
            "type": "like",
            "author": {
                "id": "03bfc0f8-ad29-4ed1-ab03-e2671da98896",
                "url": "https://source/api/author/03bfc0f8-ad29-4ed1-ab03-e2671da98896/",
                "host": "https://source/",
                "type": "author",
                "github": "hailan12",
                "displayName": "Hailan12"
            },
            "object": "https://source/api/author/03bfc0f8-ad29-4ed1-ab03-e2671da98896/posts/6853b02b-2ca8-4ca2-ba68-60611991dbec/"
        },
    ...
    ]
}
```
**Response Status Code**
* `200 OK` List of likes

## 2. List likes for a comment
### Endpoints
**GET**: `/api/author/{author_id}/posts/{post_id}/comments/{comment_id}/likes`

### Endpoint Requirements
Authenticated

### Sample Response:
The following is a sample response from the endpoint:
```
{   
    "type": "likes",
    "items": [
       {
            "type": "like",
            "author": {
                "id": "03bfc0f8-ad29-4ed1-ab03-e2671da98896",
                "url": "https://source/api/author/03bfc0f8-ad29-4ed1-ab03-e2671da98896/",
                "host": "https://source/",
                "type": "author",
                "github": "hailan12",
                "displayName": "Hailan12"
            },
            "object": "https://source/api/author/03bfc0f8-ad29-4ed1-ab03-e2671da98896/posts/6853b02b-2ca8-4ca2-ba68-60611991dbec/comments/<comment_id>"
        },
    ...
    ]
}
```
**Response Status Code**
* `200 OK` List of likes

## 3. List liked for an author
### Endpoints
**GET**: `/api/author/{author_id}/liked`

### Sample Response:
The following is a sample response from the endpoint:
```
{
    "type": "liked",
    "items": [
        {
            "type": "like",
            "author": {
                "id": "8e5a01f5-b9a2-436b-b29d-900a28d46068",
                "url": "http://this.is.a.host/author/author_id",
                "host": "http://this.is.a.host",
                "type": "author",
                "github": "",
                "username": "object",
                "displayName": ""
            },
            "object": "http://127.0.0.1:8000/api/author/1e5a01f5-b9a2-436b-b29d-900a28d46068/posts/2ed70465-0e94-4049-a472-167229a11c78/comments/3ad70465-0e94-4049-a472-167229a11c78"
        },
        {
            "type": "like",
            "author": {
                "id": "8e5a01f5-b9a2-436b-b29d-900a28d46068",
                "url": "http://this.is.a.host/author/author_id",
                "host": "http://this.is.a.host",
                "type": "author",
                "github": "",
                "username": "object",
                "displayName": ""
            },
            "object": "http://127.0.0.1:8000/api/author/1e5a01f5-b9a2-436b-b29d-900a28d46068/posts/2ed70465-0e94-4049-a472-167229a11c78"
        }
    ]
}
```
**Response Status Code**
* `200 OK` List of liked

## 4. Getting Likes and Liked from Remote Servers (Konnections Only)
### Endpoints
**POST**: `/api/author/<remote_author_id>/posts/<remote_post_id>/likes/`
 * Sample Body:
    ```
     {
         "post_url": "https://team6-project-socialdistrib.herokuapp.com/author/2bdec9ff7a234e439cae015a40a1ec60/post/fa61cdf4a7a349ffa8f313e8bed42167/"
      }
    ```
 * Sample Response:
     ```
      {
        "type": "likes",
        "items": [{like1}, {like2}]
      }
     ```

**POST** `/api/author/<remote_author_id>/posts/<remote_post_id>/comments/<remote_comment_id>/likes/`
  * Sample Body
    ```
     {
         "comment_url": "https://team6-project-socialdistrib.herokuapp.com/author/2bdec9ff7a234e439cae015a40a1ec60/post/fa61cdf4a7a349ffa8f313e8bed42167/comments/e6f95fb1347b4a808c726c4ba99c8f5d/likes"
      }
    ```
   * Sample Response:
     ```
      {
        "type": "likes",
        "items": [{like1}, {like2}]
      }
     ```

**POST** `/api/author/<remote_author_id>/liked/`
   * Sample body
     ```
      { 
        "host_url": "https://team6-project-socialdistrib.herokuapp.com/author/2bdec9ff7a234e439cae015a40a1ec60"
       }
     ```
   * Sample Response:
     ```
      {
        "type": "liked",
        "items": [{liked1}, {liked2}]
      }
     ```
**Response Status Code**
* Depends on the remote server