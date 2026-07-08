# SS07 - Bai 2: Toi uu Prompt (Thuc hanh viet Prompt giai nghia Stack Trace va go loi)

## Noi dung Prompt sau khi toi uu

```
Ban la mot chuyen gia go loi Java (Java Debugger) cap cao. Toi dang gap mot loi NullPointerException trong du an Spring Boot va can ban phan tich nguyen nhan goc re cung cach sua an toan nhat.

=== NGU CANH ===
Ma nguon gay loi:

import java.util.Map;

public class PaymentProcessor {
    private Map<String, Double> exchangeRates; // Chua duoc khoi tao (null)

    public double processPayment(String currency, double amount) {
        double rate = exchangeRates.get(currency); // Dong gay loi NullPointerException
        return amount * rate;
    }
}

=== STACK TRACE ===
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.Map.get(Object)" because "this.exchangeRates" is null
    at PaymentProcessor.processPayment(PaymentProcessor.java:7)
    at Main.main(Main.java:8)

=== YEU CAU ===
1. Giai thich nguyen nhan goc re (Root Cause) cua loi: tai sao exchangeRates bi null?
2. De xuat cach sua an toan nhat su dung ConcurrentHashMap, dam bao tinh bao dong (Encapsulation) cua OOP:
   - Khoi tao exchangeRates ngay tai khai bao (hoac trong constructor)
   - Su dung ConcurrentHashMap de dam bao thread-safety (vi he thong tai chinh QuickPay co the xu ly da luong)
   - Them phuong thuc setter/getter hoac constructor injection de cho phep inject Map tu ben ngoai (de dang test)
3. Giai thich tai sao cac cach sua khac (nhu them kiem tra null if(exchangeRates != null) ) la khong an toan hoac khien code kho bao tri.
4. Cung cap ma nguong Java da sua hoan chinh.
```

## Ma nguon Java da sua va giai thich loi do AI sinh ra

---

**AI:**

## 1. Phan tich nguyen nhan goc re (Root Cause)

Loi NullPointerException xay ra tai dong:
```java
double rate = exchangeRates.get(currency);
```

**Nguyen nhan:** Bien `exchangeRates` la `null` vi no duoc khai bao la `private Map<String, Double> exchangeRates;` ma **khong duoc khoi tao**. Trong Java, bien instance khong duoc khoi tao mac dinh nhan gia tri `null` cho kieu tham chieu (reference type).

Khi phuong thuc `processPayment()` duoc goi, `exchangeRates` van la `null`, nen `exchangeRates.get(currency)` nem ra NullPointerException.

## 2. Phan tich tai sao cach sua "them kiem tra null" la khong toi uu

Mot lap trinh vien moi co the sua:
```java
if (exchangeRates != null) {
    double rate = exchangeRates.get(currency);
    return amount * rate;
} else {
    return 0; // hoac throw exception
}
```

**Van de voi cach nay:**
- **Xu ly ngoai le thu dong:** Tra ve 0 hoac mot gia tri mac dinh khi khong co ty gia => sai nghiep vu tai chinh (co the tinh toan sai so tien).
- **Xu ly trieu chung, khong phai benh:** No chi "che giau" loi Null thay vi dam bao `exchangeRates` luon duoc khoi tao.
- **Vi pham Fail-Fast:** He thong tai chinh nen that bai ngay khi phat hien loi cau hinh, khong nen am tham tinh sai.

## 3. Cach sua an toan nhat

### Giai phap: Khoi tao ConcurrentHashMap + Constructor Injection

```java
package com.quickpay.payment;

import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class PaymentProcessor {

    private final Map<String, Double> exchangeRates;

    /**
     * Constructor Injection: Map duoc inject tu ben ngoai,
     * dam bao tinh bao dong (Encapsulation) va de dang test.
     * Neu khong co Map duoc cung cap, dung ConcurrentHashMap mac dinh.
     */
    public PaymentProcessor() {
        this.exchangeRates = new ConcurrentHashMap<>();
    }

    public PaymentProcessor(Map<String, Double> exchangeRates) {
        this.exchangeRates = (exchangeRates != null)
                ? new ConcurrentHashMap<>(exchangeRates)
                : new ConcurrentHashMap<>();
    }

    /**
     * Xu ly thanh toan voi ty gia hoi doai.
     *
     * @param currency Ma tien te (VD: "USD", "EUR")
     * @param amount   So tien can quy doi
     * @return So tien sau quy doi
     */
    public double processPayment(String currency, double amount) {
        Double rate = exchangeRates.get(currency);

        if (rate == null) {
            throw new IllegalArgumentException(
                    "Exchange rate not found for currency: " + currency);
        }

        return amount * rate;
    }

    /**
     * Cho phep cap nhat ty gia. Thread-safe nho ConcurrentHashMap.
     */
    public void updateExchangeRate(String currency, double rate) {
        exchangeRates.put(currency, rate);
    }

    /**
     * Lay tat ca ty gia hien tai (defensive copy de tranh modify tu ben ngoai).
     */
    public Map<String, Double> getExchangeRates() {
        return new ConcurrentHashMap<>(exchangeRates);
    }
}
```

### Giai thich tai sao day la cach toi uu

| Nguyen tac | Ap dung | Loi ich |
|---|---|---|
| **Fail-Fast** | `rate == null` throw `IllegalArgumentException` | Phat hien loi cau hinh ngay, khong tinh sai tien |
| **Encapsulation** | Bien `exchangeRates` la `private final` | Khong the bi gan lai tu ben ngoai |
| **Constructor Injection** | Nhan Map qua constructor | De dang test voi mock, hoac inject ty gia that tu Spring |
| **Thread-safety** | `ConcurrentHashMap` thay vi `HashMap` | Nhieu thread co the cap nhat ty gia dong thoi ma khong bi corruption |
| **Defensive Copy** | `getExchangeRates()` tra ve ban copy | Tranh ben ngoai modify Map goc |
