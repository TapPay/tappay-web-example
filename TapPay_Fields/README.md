# TapPay Fields

## DEMO

<img src="./TapPay_Field.gif">

## Overview

1. 設定三個 tappay field container
2. 利用 TPDirect.setupSDK 設定參數
3. 使用 TPDirect.card.setup 設定外觀
4. TPDirect.card.onUpdated 取得 TapPay Fields 狀態
5. 利用 TPDirect.card.getPrime 來取得 prime 字串

## 1. 三個 tappay field container

在您的 HTML 裡面，加入3個 div ，做為 TapPay fields Container

```html
<style>
    .tpfield {
        height: 40px;
        width: 300px;
        border: 1px solid gray;
        margin: 5px 0;
        padding: 5px;
    }
</style>
<div class="tpfield" id="card-number"></div>
<div class="tpfield" id="card-expiration-date"></div>
<div class="tpfield" id="card-ccv"></div>
```

## 2. Setup SDK 

```js
<script src="https://js.tappaysdk.com/sdk/tpdirect/v5.19.2"></script>
<script>
    TPDirect.setupSDK(APP_ID, 'APP_KEY', 'sandbox')
</script>
```

## 3. TPDirect.card.setup(config)

詳細的 config 設定內容可以參考(TapPay Docs - TapPay Field Config)[https://docs.tappaysdk.com/tutorial/zh/web/front.html#tpdirect-card-setup12]

```js
// 以下提供必填 CCV 以及選填 CCV 的 Example
// 必填 CCV Example
var fields = {
    number: {
        // css selector
        element: '#card-number',
        placeholder: '**** **** **** ****'
    },
    // placeholder 為選填，未傳入時依下方的 lang 套用預設文字 (zh-TW 顯示「月 / 年」)
    expirationDate: {
        // DOM object
        element: document.getElementById('card-expiration-date')
    },
    ccv: {
        element: '#card-ccv'
    }
}
// 選填 CCV Example
var fields = {
    number: {
        // css selector
        element: '#card-number',
        placeholder: '**** **** **** ****'
    },
    expirationDate: {
        // DOM object
        element: document.getElementById('card-expiration-date'),
        placeholder: 'MM / YY'
    }
}
// 持卡人欄位 (選填)，電話國碼的 type、defaultValue、countryCodes 設定請見「7. 欄位遮罩與輸入規範說明」
var cardholder = {
    name_en: {
        element: '#name-en'
    },
    email: {
        element: '#email',
        // 卡號與 Email 沒有預設文字，請自行傳入 placeholder
        placeholder: 'Email'
    },
    phone: {
        country_code: {
            element: '#phone-cc',
            // type: 'input' (預設) | 'select'；defaultValue 為 1–3 位數字，不含 +
            type: 'select',
            defaultValue: '886'
        },
        number: {
            element: '#phone-number'
        }
    }
}
TPDirect.card.setup({
    fields: fields,
    cardholder: cardholder,
    // 預設 placeholder 語系: 'en' | 'zh-TW'，未自行傳入 placeholder 的欄位會套用預設文字
    lang: 'zh-TW',
    styles: {
        // Style all elements
        'input': {
            'color': 'gray'
        },
        // Styling ccv field
        'input.ccv': {
            // 'font-size': '16px'
        },
        // Styling expiration-date field
        'input.expiration-date': {
            // 'font-size': '16px'
        },
        // Styling card-number field
        'input.card-number': {
            // 'font-size': '16px'
        },
        // style focus state
        ':focus': {
            // 'color': 'black'
        },
        // style valid state
        '.valid': {
            'color': 'green'
        },
        // style invalid state
        '.invalid': {
            'color': 'red'
        },
        // Media queries
        // Note that these apply to the iframe, not the root window.
        '@media screen and (max-width: 400px)': {
            'input': {
                'color': 'orange'
            }
        }
    },
    // 此設定會顯示卡號輸入正確後，會顯示前六後四碼信用卡卡號
    isMaskCreditCardNumber: true,
    maskCreditCardNumberRange: {
        beginIndex: 6, 
        endIndex: 11
    },
    // 以下遮罩參數皆為選填，預設 false，必須是 boolean
    // 輸入完成、驗證通過並離開欄位後才會遮罩；遮罩只影響畫面顯示，getPrime 取得的仍是真實值
    isMaskExpirationDate: true,   // 12 / 28 -> **/**
    isMaskCcv: true,              // 123 -> ***
    // 以下三個只在有設定對應的 cardholder 欄位時有作用
    isMaskNameEn: true,           // JANE DOE -> J*** D**
    isMaskEmail: true,            // kevin@cherricorp.com -> k***@cherricorp.com
    isMaskPhoneNumber: true       // 912345678 -> 912***678
})
```

新增參數皆為選填，不帶時與舊版行為相同，既有整合不需要修改。
遮罩行為、遮罩格式、輸入規範與 `lang` 預設文字請見 [7. 欄位遮罩與輸入規範說明](#7-欄位遮罩與輸入規範說明)。

## 3. onUpdate

實作 TPDirect.card.onUpdate，得知目前卡片資訊的輸入狀態<br>
Callback 函數回傳的物件內可以參考此文件(TapPay Docs - onUpdate)[https://docs.tappaysdk.com/tutorial/zh/web/front.html#onupdate13]

```javascript
TPDirect.card.onUpdate(function (update) {
    // update.canGetPrime === true
    // --> you can call TPDirect.card.getPrime()
    if (update.canGetPrime) {
        // Enable submit Button to get prime.
        // submitButton.removeAttribute('disabled')
    } else {
        // Disable submit Button to get prime.
        // submitButton.setAttribute('disabled', true)
    }
                                            
    // cardTypes = ['mastercard', 'visa', 'jcb', 'amex', 'unknown']
    if (update.cardType === 'visa') {
        // Handle card type visa.
    }

    // number 欄位是錯誤的
    if (update.status.number === 2) {
        // setNumberFormGroupToError()
    } else if (update.status.number === 0) {
        // setNumberFormGroupToSuccess()
    } else {
        // setNumberFormGroupToNormal()
    }
    
    if (update.status.expiry === 2) {
        // setNumberFormGroupToError()
    } else if (update.status.expiry === 0) {
        // setNumberFormGroupToSuccess()
    } else {
        // setNumberFormGroupToNormal()
    }
    
    if (update.status.ccv === 2) {
        // setNumberFormGroupToError()
    } else if (update.status.ccv === 0) {
        // setNumberFormGroupToSuccess()
    } else {
        // setNumberFormGroupToNormal()
    }
})
```


## 4. Get Tappay Fields Status

> TPDirect.card.getTappayFieldsStatus()

此方法可得到 TapPay Fields 卡片資訊的輸入狀態<br>
與 TPDirect.card.onUpdate Callback 物件相同

## 5. Get Prime


使用 TPDirect.card.getPrime 取得 Prime
回傳格式可以參考 [TapPay Docs - Get Prime Result](https://docs.tappaysdk.com/tutorial/zh/web/front.html#get-prime15)

```js
// call TPDirect.card.getPrime when user submit form to get tappay prime
// $('form').on('submit', onSubmit)

function onSubmit(event) {
    event.preventDefault()

    // 取得 TapPay Fields 的 status
    const tappayStatus = TPDirect.card.getTappayFieldsStatus()

    // 確認是否可以 getPrime
    if (tappayStatus.canGetPrime === false) {
        alert('can not get prime')
        return
    }

    // Get prime
    TPDirect.card.getPrime((result) => {
        if (result.status !== 0) {
            alert('get prime error ' + result.msg)
            return
        }
        alert('get prime 成功，prime: ' + result.card.prime)

        // send prime to your server, to pay with Pay by Prime API .
        // Pay By Prime Docs: https://docs.tappaysdk.com/tutorial/zh/back.html#pay-by-prime-api
    })
}
```



## 6. TapPay Fields focus style

為了讓您可以對 TapPay Fields 的 focus state 進行 style, 我們會在 field focus 的時候，把 tappay field container 加上 `tappay-field-focus` 這個 class，您可以對此 class 撰寫 css

```css
/* Bootstrap 的 focus style */
.tappay-field-focus {
    border-color: #66afe9;
    outline: 0;
    -webkit-box-shadow: inset 0 1px 1px rgba(0, 0, 0, .075), 0 0 8px rgba(102, 175, 233, .6);
    box-shadow: inset 0 1px 1px rgba(0, 0, 0, .075), 0 0 8px rgba(102, 175, 233, .6);
}
```

## 7. 欄位遮罩與輸入規範說明

> 需使用支援此功能的 SDK 版本，`<version>` 與 `integrity` 請參考 TapPay 官方文件。參數的使用方式請見上方「3. TPDirect.card.setup(config)」與 [TapPay Fields 範例](./example/index.html)；Card View 用法請見 [Direct Pay - iframe](../Direct_Pay_iframe)。

### 重點摘要

- 所有新參數都是**選填**，不帶時行為與舊版相同，既有整合不需要修改。
- 遮罩參數預設 `false`，要遮罩請明確傳 `true`。
- 遮罩只影響**畫面顯示**。`getPrime()` 與 `onUpdate()` 一律使用真實值。
- 以下輸入規範是**自動套用**，不需要設定：輸入過濾與長度限制、前後空白去除、關閉鍵盤自動修正。


#### 1. 遮罩行為

1. 使用者輸入完成、**格式驗證通過**並**離開欄位**後，欄位才顯示為遮罩。
2. 驗證未通過（錯誤狀態）時**不遮罩**，使用者仍可看到並修正內容。
3. 使用者**重新點進已遮罩的欄位**時，整欄清空，狀態回到未填寫（clean），需要重新輸入。
4. 遮罩期間 `getPrime()` 取得的是真實值，`onUpdate()` 的狀態也以真實值判斷。
5. 瀏覽器 autofill 填入的值也會遮罩。

#### 2. 遮罩格式

| 欄位 | 參數 | 真實值 | 顯示 |
|---|---|---|---|
| 效期 | `isMaskExpirationDate` | `12 / 28` | `**/**` |
| 末三碼 | `isMaskCcv` | `123` | `***`（星號數量等於位數，4 碼為 `****`） |
| 英文姓名 | `isMaskNameEn` | `JANE DOE` | `J*** D**`（每個單字保留第一個字母；單一字母的單字不遮） |
| Email | `isMaskEmail` | `kevin@cherricorp.com` | `k***@cherricorp.com`（固定 3 顆星，不洩漏長度） |
| 電話號碼 | `isMaskPhoneNumber` | `912345678` | `912***678`（8 碼以上保留前 3、後 3；7 碼以下只保留後 3） |

> 信用卡號遮罩（`isMaskCreditCardNumber`、`maskCreditCardNumberRange`）為舊功能，用法不變。
> 電話**國碼**欄位不遮罩。

#### 3. 輸入規範（自動套用，不需設定）

不允許的字元在輸入或貼上當下就會被移除，之後再截斷到長度上限。

| 欄位 | 允許字元 | 長度限制 | 其他 |
|---|---|---|---|
| 英文姓名 | 英文字母、空格、`.` `'` `-` | 45 | 前後空白在離開欄位時自動去除；只有空白視為錯誤 |
| Email | 帳號：英數與 `. _ % + -`；網域：英數與 `. -` | 帳號 64、整體 40 | 需含單一 `@`、網域至少一個 `.`、頂級網域至少 2 碼 |
| 電話國碼 | 數字 | 3 碼 | |
| 電話號碼 | 數字 | 國碼 + 號碼合計不超過 15 碼（E.164） | 以 `+國碼號碼` 格式貼上或 autofill 時，會自動拆出國碼 |

- **Email 長度**：目前整體上限為 40 碼，未來若調整會另行公告。
- **鍵盤快取**：所有欄位自動關閉 `autocorrect`、`autocapitalize`、`spellcheck`，避免鍵盤記住或建議卡片資料；瀏覽器 autofill 不受影響。

#### 4. 預設 placeholder（`lang`）

| 參數 | 型別 | 說明 |
|---|---|---|
| `lang` | `'en'` \| `'zh-TW'` | 未自行傳入 `placeholder` 的欄位，依此套用預設文字 |

| 欄位 | `en` | `zh-TW` |
|---|---|---|
| 英文姓名 | English Name | 請輸入持卡人英文姓名 |
| 效期 | MM / YY | 月 / 年 |
| 末三碼 | CCV | CCV |
| 電話國碼 | Country Code | 國碼 |
| 電話號碼 | Phone Number | 電話號碼 |

- 優先序：**商戶自行傳入的 `placeholder`（含空字串）> `lang` 預設文字 > 不顯示**。
- 沒傳 `lang` 時維持舊行為（不套用任何預設文字）。
- `zh_TW`、`zh-tw`、`zh-Hant` 都視為 `zh-TW`；`en-US` 等 `en-` 開頭視為 `en`。
- 不支援的語系會在 console 顯示 warning 並以 `en` 處理。
- 卡號與 Email 沒有預設文字，請自行傳入 `placeholder`。
- Card View 用法中，`lang` 目前只影響效期欄位（`zh-TW` 顯示「月 / 年」）。

#### 5. 參數錯誤處理

- 遮罩參數（`isMask*`）必須是 boolean。傳入其他型別時，console 顯示 `[TapPay] <API 名稱>: failed to setup TapPay fields <參數> type error`，**該次 `setup` 不會執行**，欄位不會出現。
- 不帶或傳 `undefined` 視為 `false`。

### 注意事項

- **效期遮罩（TapPay Fields）**：效期輸入完成後會自動跳到末三碼，此時效期欄位會立即遮罩。Android 裝置在焦點移到另一個 iframe 時不一定會觸發 blur，SDK 已另外處理，無需商戶介入。
- **末三碼遮罩與卡別**：卡號變更導致末三碼長度改變（3 碼↔4 碼）時，遮罩中的末三碼會先還原再重新驗證，驗證通過且欄位未聚焦時會再次遮罩。
- **更換卡號會清空末三碼**：Card View 在卡號被改成新的完整卡號時，已遮罩的末三碼會被清除，需重新輸入。
- **取得資料**：`TPDirect.card.getPrime()` 回傳真實的效期、末三碼與持卡人資料，不受遮罩影響。

### 電話國碼設定

設定位置：

- `TPDirect.cardholder.setup()` → `fields.phone.country_code`
- `TPDirect.card.setup()` → `cardholder.phone.country_code`（TapPay Fields 與 Card View 相同）

| 參數 | 型別 | 預設 | 說明 |
|---|---|---|---|
| `defaultValue` | string / number | 無 | 預設國碼，1–3 位數字，不含 `+`。**SDK 不會自行預設 886** |
| `type` | `'input'` \| `'select'` | `'input'` | `input` 為純數字輸入框；`select` 為原生下拉選單 |
| `countryCodes` | `{ label, value }[]` | 內建清單 | 僅 `select` 有效，自訂選項 |

```js
country_code: {
  element: '#phone-cc',
  type: 'select',
  defaultValue: '886',
  countryCodes: [
    { label: 'TW +886', value: '886' },
    { label: 'US +1',   value: '1' }
  ]
}
```

- 不帶任何新參數時，與舊版完全相同。
- `countryCodes` 的 `value` 為 1–3 位數字（不含 `+`），`label` 為選填顯示文字；舊寫法 `{ countryName, countryCode }` 仍可使用。
- 傳入 `countryCodes` 時清單**完全以商戶提供為準**；不帶時使用內建 212 筆清單（顯示如 `TW +886`）。
- `select` 的清單由瀏覽器／作業系統繪製，無法自訂樣式；桌面可鍵入文字跳到項目，iOS 滾輪無搜尋。
- 電話號碼欄位被 autofill 成 `+886912345678` 時，SDK 會自動拆出國碼，兩種 `type` 都有效。
