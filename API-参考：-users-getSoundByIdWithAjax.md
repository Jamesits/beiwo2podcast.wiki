返回一个音频 ID 对应的音频信息和上传者数据。

方法：GET

参数：

 * id：音频 ID
 * code：功能未知，值为 0

返回值示例：

```json
{
    "items": [
        {
            "tags": {
                "__type": "Relation",
                "className": "tag"
            },
            "rank1": 39080,
            "favorTimes": 2,
            "sound": {
                "__type": "File",
                "id": "55b64b3000b0d7c04ccd6284",
                "name": "transCode.mp3",
                "url": "http://soundfile.beiwo.ac/xM-8xiiF838JlaWJoqgLtIGpLNw=/lkzMwC3ayXaBDM5ZHj4nGioE1ODI"
            },
            "readTimes": 94,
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
                "url": "http://ac-1yygk2hk.clouddn.com/988e9a0ec827cb5b.jpg"
            },
            "type": 1,
            "rank0": 82908,
            "size": 9691,
            "title": "【笑红尘】老歌翻唱",
            "column": {
                "__type": "Pointer",
                "className": "tag",
                "objectId": "54bf5d4fe4b04839756a7128"
            },
            "score": 334,
            "length": 248,
            "commentUsers": 9,
            "rank2": 82908,
            "user": {
                "__type": "Pointer",
                "className": "_User",
                "objectId": "543a7790e4b06297c60d6ef9"
            },
            "objectId": "55b64b2e00b0d7c04ccd626a",
            "createdAt": "2015-07-27T15:15:58.966Z",
            "updatedAt": "2015-07-29T06:19:45.432Z"
        }
    ],
    "user": {
        "email": "someone@example.com",
        "sex": 0, // 0 为男，1 为女
        "mark": "个人介绍",
        "uid": 1713340,
        "username": "someone@example.com",
        "type": 0,
        "emailVerified": false,
        "nickName": "",
        "weight": 1,
        "photo": {
            "_name": "defaultCover.jpg",
            "_metaData": {
                "mime_type": "image/jpeg",
                "size": 16848,
                "owner": "unknown"
            },
            "_guessedType": "image/jpeg",
            "_url": "http://ac-1yygk2hk.clouddn.com/0c316dbff88e4dcd",
            "id": "545a259ce4b0b14db2bbb57d"
        },
        "installationId": "54eececae4b03a9de6b0370d",
        "rid": "10Q0S",
        "authData": {
            "weibo": {
                "access_token": "",
                "expires_at": "",
                "uid": ""
            }
        },
        "mobilePhoneVerified": false
    },
    "info": ""
}
```