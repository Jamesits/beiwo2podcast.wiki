返回一个用户上传的音频列表

方式：GET

参数：

 * id：用户 ID
 * limit：返回的最大条数
 * curItems：排序方式，0 为从新到老，1 相反

返回值示例：

```json
{
    "items": [
        {
            "tags": {
                "__type": "Relation",
                "className": "tag"
            },
            "rank1": 39332,
            "favorTimes": 2,
            "sound": {
                "__type": "File",
                "id": "55b64b3000b0d7c04ccd6284",
                "name": "transCode.mp3",
                "url": "http://soundfile.beiwo.ac/xM-8xiiF838JlaWJoqgLtIGpLNw=/lkzMwC3ayXaBDM5ZHj4nGioE1ODI"
            },
            "readTimes": 89,
            "index": 0,
            "barrages": 1,
            "content": "渣。\r\n虽然很多人听过了，被窝再传一遍吧。\r\n第一次唱歌，多包涵。\r\n\r\n后期：霜叶/牛腩\r\n原曲出处：《东方不败之风云再起》",
            "images": 0,
            "likeTimes": 5,
            "playTimes": 6634,
            "comments": 9,
            "barrageUsers": 1,
            "rank": 0,
            "cover": {
                "__type": "File",
                "id": "55b64a5d00b0d7c04ccd5890",
                "name": "defaultCover.jpg",
                "url": "http://ac-1yygk2hk.clouddn.com/988e9a0ec827cb5b.jpg?imageView/2/w/182/h/182/q/100/format/png"
            },
            "type": 1,
            "rank0": 82600,
            "size": 9691,
            "title": "【笑红尘】老歌翻唱",
            "column": {
                "__type": "Pointer",
                "className": "tag",
                "objectId": "54bf5d4fe4b04839756a7128"
            },
            "score": 329,
            "length": 248,
            "commentUsers": 9,
            "rank2": 82600,
            "user": {
                "__type": "Pointer",
                "className": "_User",
                "objectId": "543a7790e4b06297c60d6ef9"
            },
            "objectId": "55b64b2e00b0d7c04ccd626a",
            "createdAt": "2015-07-27T15:15:58.966Z",
            "updatedAt": "2015-07-29T05:52:16.006Z"
        }
        // more array items here
    ],
    "info": "",
    "isCur": false
}
```