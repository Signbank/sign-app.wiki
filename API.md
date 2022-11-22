## API requests

### Signbank

This request is used to get all the signs from the Signbank which the user has searched for. It Looks for which translation in the given dataset starts with the search term that the user has specified. This endpoint returns the name of the signs that match the search options and also returns a thumbnail and video URL.

Request type: **GET**

| Arguments    | Required | Type | Description       |
| ------------ |:--------:|:----:| ----------------- |
| Search  | :heavy_check_mark: | String  | The search term that will be used to filter all the signs in the Signbank. It will search for all the translations of a sign that start with the search term. For example if you search for *"a"* it will return all the signs where a translation starts with *"a"* like *"accept"*.|
| Dataset | :heavy_check_mark: | Integer | The dataset that the users would like to use, like NGT or ASL. The dataset is represented as its ID in the Signbank database. So NGT becomes *"5"* when handeling this request.|
| Results |         :x:        | Integer | The results limits the amount of signs that are returned. It is optional so if it is left empty it will default to 50 signs. |

#### Request example

```
$ curl {base_url}/dictionary/gloss/api/?search=ac&dataset=5&results=2
```

#### Response example

```
[
  {
    "sign_name": "ACCEPTEREN-A",
    "video_url": "glossvideo/NGT/AC/ACCEPTEREN-A-51.mp4",
    "image_url": "glossimage/NGT/AC/ACCEPTEREN-A-51.png"
  },
  {
    "sign_name": "ACCEPTEREN-B",
    "video_url": "glossvideo/NGT/AC/ACCEPTEREN-B-3277.mp4",
    "image_url": "glossimage/NGT/AC/ACCEPTEREN-B-3277.png"
  }
]
```

[Previous page](./Use_cases.md)
&emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp;
[Back to home](./Home.md) 
&emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp;
[Next page](./API.md)
