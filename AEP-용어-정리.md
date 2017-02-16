### activeProfile
System property로 전달되는 (옵션 -Dapp.env.profile.active) 값에 대한 명칭


### configProfile
[app-config.json](https://github.com/YooYoungmo/AEP/blob/master/src/main/resources/conf/app-config.json)에 profile 속성에 대한 명칭

### configValue
유저가 관리하는 config 정보의 최상위 레벨 Key/value 묶음.
```xml
/* configValue 예) myKey */
{
  "profile": {
    "stage" : {
      "dev": {
        "myKey": {
          "url": "http://aep.com",
        }
      }
    }
  }
  ,"myKey": {
    "url": "http://aep.com",
  }
}
```
default
#31