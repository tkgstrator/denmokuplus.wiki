## 精密採点Ai

`https://csgw.clubdam.com/minsei/scoring/GetScoringAiList.api`

### Request

何故かWebFormである

```json
cmdCardNo: 0060000003019182
format: json
```

## 精密採点DX-G

`https://csgw.clubdam.com/minsei/scoring/GetScoringDxgList.api`

### Request

```json
compId: 1
detailFlg: 0
dxgType: 1
format: json
compAuthKey: 2/Qb9R@8s*
pageNo: 1
cdmCardNo: 0060000003019182
contractId: 1
```

`dxgType=2`にするとデュエットになり、`detailFlg=1`にすると詳細データが取れる

## 精密採点DXミリオン

`https://csgw.clubdam.com/minsei/scoring/GetScoringMillionHistoryList.api`

```json
compId: 1
format: json
getCount: 100
compAuthKey: 2/Qb9R@8s*
pageNo: 1
dispNumber: 0
cdmCardNo: 0060000003019182
contractId: 1
```

## 精密採点DX

`https://denmoku.clubdam.com/dkdenmoku/DkDamContentsHistoryServlet`

### Request

```json
{
    "songMatchType": "0",
    "osVer": "14.6",
    "songSearchFlag": "1",
    "programTitle": "",
    "deviceId": "xs6I/zA4FzO/kc8P5PlgjIos03G0ayyg7eAp079lzmI=",
    "appVer": "3.3.4.1",
    "deviceNm": "Unknown iPhone",
    "QRcode": "",
    "categoryCd": "080400",
    "cdmNo": "0060000003019182",
    "artistId": "",
    "page": "1",
    "artistMatchType": "0",
    "songName": "",
    "artistName": ""
}
```

## 精密採点2

```json
{
    "songMatchType": "0",
    "osVer": "14.6",
    "songSearchFlag": "1",
    "programTitle": "",
    "deviceId": "xs6I/zA4FzO/kc8P5PlgjIos03G0ayyg7eAp079lzmI=",
    "appVer": "3.3.4.1",
    "deviceNm": "Unknown iPhone",
    "QRcode": "",
    "categoryCd": "080300",
    "cdmNo": "0060000003019182",
    "artistId": "",
    "page": "1",
    "artistMatchType": "0",
    "songName": "",
    "artistName": ""
}
```

## 精密採点

```json
{
    "songMatchType": "0",
    "osVer": "14.6",
    "songSearchFlag": "1",
    "programTitle": "",
    "deviceId": "xs6I/zA4FzO/kc8P5PlgjIos03G0ayyg7eAp079lzmI=",
    "appVer": "3.3.4.1",
    "deviceNm": "Unknown iPhone",
    "QRcode": "",
    "categoryCd": "080200",
    "cdmNo": "0060000003019182",
    "artistId": "",
    "page": "1",
    "artistMatchType": "0",
    "songName": "",
    "artistName": ""
}

```
## ランキングバトル

`https://denmoku.clubdam.com/dkdenmoku/DkDamContentsHistoryServlet`

### Request

```json
{
    "songMatchType": "0",
    "osVer": "14.6",
    "songSearchFlag": "1",
    "programTitle": "",
    "deviceId": "xs6I/zA4FzO/kc8P5PlgjIos03G0ayyg7eAp079lzmI=",
    "appVer": "3.3.4.1",
    "deviceNm": "Unknown iPhone",
    "QRcode": "",
    "categoryCd": "080100",
    "cdmNo": "0060000003019182",
    "artistId": "",
    "page": "1",
    "artistMatchType": "0",
    "songName": "",
    "artistName": ""
}
```

### Response
