# HTTP API

All API functions may return 401 Unauthorized or 429 Too Many Requests. Make sure to handle these.
Each description contains a box containing an EtcSchema description of the response format.

## ZDB Authorization system

### /v1/zdb/newCaptcha

```r
struct newCaptcha {
  string captchaID
}
```

### /v1/zdb/captcha/{captchaID}.png

(PNG data)

### /v1/zdb/userExists/{user}
```r
struct userExists {
  bool exists
}
```

### /v1/zdb/login
Client POSTS:

```r
struct loginChallenge {
  string  username # must always be lowercase
  uint8   transit[64]
  uint8   salt[32]
}
```

Response:

```r
struct loginResponse {
  uint8   opcode
  string  token
}
```

