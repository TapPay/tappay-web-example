# Direct Pay - iframe

## DEMO

<img src="https://media.giphy.com/media/3oxHQk8dTxGiyXatRm/giphy.gif" width="400px">

## Required

1. 請到 TapPay Portal 申請帳號，取得 APP_ID 和 APP_KEY

## Overview

1. 引用 SDK 並且初始化
2. 在 html 裡面加上要顯示 card view 得地方
3. 初始化 card view 並且設定基本樣式
4. 使用 `TPDirect.card.onUpdate(function(update){})` 去查看使用者輸入狀況
5. 當 `canGetPrime` 為 `true` 得時候, 使用 `TPDirect.card.getPrime(function(result){})` 進行 Get Prime

## 教學

### Step 1

引入 SKD 並且進行初始化

```javascript
<script src="https://js.tappaysdk.com/sdk/tpdirect/v5.19.2"></script>
<script>
    TPDirect.setupSDK(APP_ID, 'APP_KEY', 'sandbox')
</script>
```

### Step 2

在 html 裡面，加入顯示 card view 的地方

```html
<div>
    <label>CardView</label>
    <div id="tappay-iframe"></div>
</div>
```

### Step 3

初始化並且設定表單基本樣式

```javascript
var defaultCardViewStyle = {
    color: 'rgb(0,0,0)',
    fontSize: '15px',
    lineHeight: '24px',
    fontWeight: '300',
    errorColor: 'red',
    placeholderColor: ''
}
// 預設不戴第三個參數的話, 是會必須填入 CCV
TPDirect.card.setup('#cardview-container', defaultCardViewStyle)
// 帶入第三個參數, config.isUsedCcv 為以下兩種參數代表不同意思
// false 為 CCV 非必填
// true 為 CCV 必填

// 卡號輸入完畢，驗證成功後會將設定的起始位元至結束位元以 * 做遮蔽
// 若遮蔽後，點擊到信用卡欄位做變更(輸入或刪除卡號)，會將遮蔽卡號 * 清除
// 若結束位元超過信用卡卡號長度，會以信用卡卡號長度上限做遮蔽

// isMaskCreditCardNumber: boolean
// 設定是否要啟用遮蔽卡號功能
// beginIndex: Int
// 起始遮蔽卡號位元
// endIndex: Int
// 結束遮蔽卡號位元
TPDirect.card.setup('#cardview-container', defaultCardViewStyle, { 
    isUsedCcv: false,
    // 此設定會顯示卡號輸入正確後，會顯示前六後四碼信用卡卡號
    isMaskCreditCardNumber: true,
    maskCreditCardNumberRange: {
        beginIndex: 6, 
        endIndex: 11
    }
})
```

### 欄位遮罩、預設 placeholder 與電話國碼 (選填)

Card View 用法的新參數加在第三個參數 `config`，持卡人欄位 (含電話國碼設定) 加在第四個參數 `cardholder`。
所有新參數皆為選填，不帶時與舊版行為相同；遮罩只影響畫面顯示，`getPrime()` 與 `onUpdate()` 一律使用真實值。
完整的遮罩行為、遮罩格式、輸入規範與 `lang` 預設文字，請見 [TapPay Fields - 欄位遮罩與輸入規範說明](../TapPay_Fields#7-欄位遮罩與輸入規範說明)。

| 參數 | 型別 | 預設 | 說明 |
|---|---|---|---|
| `isMaskExpirationDate` | boolean | `false` | 遮罩效期 |
| `isMaskCcv` | boolean | `false` | 遮罩末三碼 |
| `isMaskNameEn` | boolean | `false` | 遮罩持卡人英文姓名 |
| `isMaskEmail` | boolean | `false` | 遮罩持卡人 Email |
| `isMaskPhoneNumber` | boolean | `false` | 遮罩持卡人電話號碼 |
| `lang` | `'en'` \| `'zh-TW'` | 無 | 預設 placeholder 語系，Card View 目前只影響效期欄位 (`zh-TW` 顯示「月 / 年」) |

> `isMaskNameEn`、`isMaskEmail`、`isMaskPhoneNumber` 只在同時有設定對應的 `cardholder` 欄位時有作用。

```javascript
TPDirect.card.setup(
    '#cardview-container',   // element
    defaultCardViewStyle,    // style
    {                        // config
        isUsedCcv: true,
        lang: 'zh-TW',
        isMaskExpirationDate: true,
        isMaskCcv: true,
        isMaskNameEn: true,
        isMaskEmail: true,
        isMaskPhoneNumber: true
    },
    {                        // cardholder
        name_en: { element: '#name-en' },
        email: { element: '#email', placeholder: 'Email' },
        phone: {
            // type: 'input' (預設) | 'select'；defaultValue 為 1–3 位數字，不含 +
            country_code: { element: '#phone-cc', type: 'select', defaultValue: '886' },
            number: { element: '#phone-number' }
        }
    }
)
```

- 遮罩參數必須是 boolean，傳入其他型別時 console 會顯示 type error，且該次 `setup` 不會執行。
- 效期輸入完成後會自動遮罩；卡號被改成新的完整卡號時，已遮罩的末三碼會被清除，需重新輸入。
- 電話國碼設定 (`type`、`defaultValue`、`countryCodes`) 請見 [TapPay Fields - 電話國碼設定](../TapPay_Fields#電話國碼設定)。

### Step 4

設定 `TPDirect.card.onUpdate(function(update){})` 去取得使用者輸入表單的狀況
分別可以取得下列五種狀況

| 名稱 | 內容 |
| -------- | -------- |
| update.canGetPrime  | true = 全部欄位皆為正確，可以呼叫 `getPrime` function |
| update.hasError     | true = 任何欄位有錯誤     |
| update.status.number| <table><thead><tr><td>Code</td><td>內容</td></tr></thead><tbody><tr><td>0</td><td>欄位已填好，並且沒有問題</td></tr><tr><td>1</td><td>欄位還沒有填寫</td></tr><tr><td>2</td><td>欄位有錯誤，此時在 CardView 裡面會用顯示 errorColor </td></tr><tr><td>3</td><td>使用者正在輸入中</td></tr></tbody></table> |
| update.status.expiry| <table><thead><tr><td>Code</td><td>內容</td></tr></thead><tbody><tr><td>0</td><td>欄位已填好，並且沒有問題</td></tr><tr><td>1</td><td>欄位還沒有填寫</td></tr><tr><td>2</td><td>欄位有錯誤，此時在 CardView 裡面會用顯示 errorColor </td></tr><tr><td>3</td><td>使用者正在輸入中</td></tr></tbody></table>     |
| update.status.ccv   | <table><thead><tr><td>Code</td><td>內容</td></tr></thead><tbody><tr><td>0</td><td>欄位已填好，並且沒有問題</td></tr><tr><td>1</td><td>欄位還沒有填寫</td></tr><tr><td>2</td><td>欄位有錯誤，此時在 CardView 裡面會用顯示 errorColor </td></tr><tr><td>3</td><td>使用者正在輸入中</td></tr></tbody></table>     |


### Step 5

設定完之後，當 `canGetPrime` 等於 `true` 的時候，就可以進行 Get Prime 了
`result` 回傳的格式可以參考 [TapPay Docs - Get Prime Result](https://docs.tappaysdk.com/tutorial/zh/web/front.html#get-prime)

```javascript
TPDirect.card.getPrime(function(result) {
    if (result.status !== 0) {
      console.error('getPrime error')
    }
    var prime = result.card.prime
    console.log('getPrime success: ' + prime)
})
```

## 完整 html 頁面

[Direct Pay - iframe](./example/index.html)
