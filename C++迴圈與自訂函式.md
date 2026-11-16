# C++ 迴圈與自訂函式

共 16 題，包含 8 題選擇題和 8 題簡答題。
請先作答，再展開各題下方的答案。
題目中的程式片段假設已引入 `<iostream>`，並直接使用 `cin`、`cout` 和 `endl`。

## 一、選擇題

### 第 1 題｜雙重 for 迴圈的用途

雙重 for 迴圈通常適合處理哪一種資料？

- A. 一個數字
- B. 行與列的排列
- C. 單次判斷
- D. 一個字串

<details>
<summary>查看答案與解析</summary>

**答案：B**
例如要走訪二維陣列，可以用外層迴圈逐行處理，再用內層迴圈走訪該行的各列。
</details>

### 第 2 題｜while 迴圈的執行條件

while 迴圈會在什麼時候執行迴圈本體？

- A. 只能執行 10 次
- B. 條件為 true 時
- C. 條件為 false 時
- D. 一定執行一次

<details>
<summary>查看答案與解析</summary>

**答案：B**
while 在每次執行迴圈本體前先檢查條件。若一開始條件就是 false，迴圈本體一次也不會執行。
</details>

### 第 3 題｜自訂函式的用途

自訂函式的主要用途是什麼？

- A. 讓程式一定變長
- B. 取代所有變數
- C. 將功能分開並重複使用
- D. 只能輸出文字

<details>
<summary>查看答案與解析</summary>

**答案：C**
把一項工作寫成函式後，程式可以在需要時呼叫它。同一個函式也可以用不同的資料反覆執行，例如計算不同分數的平均。
</details>

### 第 4 題｜函式呼叫

根據以下函式定義，下列哪一個選項會正確呼叫這個函式？

```cpp
int square(int x) {
    return x * x;
}
```

- A. `square;`
- B. `return square;`
- C. `square(5);`
- D. `int(5);`

<details>
<summary>查看答案與解析</summary>

**答案：C**
呼叫 square 時，把引數 5 放在括號裡。函式收到 5 後計算 5 × 5，並回傳 25。若要把 25 顯示在畫面上，還需要用 cout 輸出回傳值。
</details>

### 第 5 題｜do-while 迴圈的執行次數

下列程式片段的迴圈本體會執行幾次？

```cpp
int n = 100;
do {
    n /= 10;
} while (n > 0);
```

- A. 1 次
- B. 3 次
- C. 10 次
- D. 100 次

<details>
<summary>查看答案與解析</summary>

**答案：B（3 次）**

每次先把 n 除以 10，再檢查 n 是否大於 0。三次整數除法後，n 依序變成 10、1、0。第三次執行後條件為 false，迴圈結束。

</details>

### 第 6 題｜布林函式的用途

下列函式的功能為何？

```cpp
bool pass(int score) {
    return score >= 60;
}
```

- A. 計算平均
- B. 輸出成績
- C. 判斷成績是否及格
- D. 將成績加 60

<details>
<summary>查看答案與解析</summary>

**答案：C**

分數大於或等於 60 時回傳 true，低於 60 時回傳 false。所以 60 分也算及格。

</details>

### 第 7 題｜選擇適合的迴圈

如果希望「使用者至少輸入一次密碼，錯誤就重新輸入」，下列哪個選項最適合？

- A. 自訂函式
- B. for 迴圈
- C. if 條件句
- D. while 迴圈
- E. do-while 迴圈

<details>
<summary>查看答案與解析</summary>

**答案：E**
do-while 會先執行迴圈本體，再檢查是否繼續。可以先讓使用者輸入一次密碼，再用「密碼錯誤」作為重複輸入的條件。
</details>

### 第 8 題｜while 迴圈的輸出

下列程式片段會輸出什麼？

```cpp
int x = 10;
while (x > 0) {
    x -= 3;
}
cout << x;
```

- A. `0`
- B. `1`
- C. `-1`
- D. `-2`
- E. `2`

<details>
<summary>查看答案與解析</summary>

**答案：D（−2）**
x 從 10 開始，每次減 3，依序變成 7、4、1、−2。當 x 是 1 時，條件仍成立，因此會再減一次。接著迴圈結束，程式輸出 −2。
</details>

## 二、簡答題

### 第 9 題｜for 迴圈的輸出次數

下列程式片段會輸出幾次 Hello？

```cpp
for (int i = 1; i <= 5; i++) {
    cout << "Hello" << endl;
}
```

<details>
<summary>查看參考答案</summary>
**5 次。** i 依序為 1、2、3、4、5，每次都輸出一行 Hello。當 i 增加到 6 時，條件不成立，迴圈結束。
</details>

### 第 10 題｜內層迴圈的執行次數

下列程式片段中，內層迴圈的本體**總共**執行幾次？請說明原因。

```cpp
for (int i = 1; i <= 3; i++) {
    for (int j = 1; j <= 4; j++) {
        cout << "*";
    }
}
```

<details>
<summary>查看參考答案</summary>
**共 12 次。** 外層迴圈執行 3 次，每次都會重新從 j 等於 1 開始跑內層迴圈。內層每輪執行 4 次，所以總共執行 3 × 4 = 12 次，也會印出 12 個星號。
</details>

### 第 11 題｜while 與 for 的使用情境

請說明 while 迴圈與 for 迴圈在使用情境上的主要差異。

<details>
<summary>查看參考答案</summary>
for 常用於迴圈次數或計數範圍清楚的情況，例如逐一處理 30 位學生的成績。while 常用於執行次數取決於某個條件的情況，例如持續讀取資料，直到輸入結束。兩者都會在執行迴圈本體前檢查條件，也可以表達相同的重複工作。
</details>

### 第 12 題｜自訂函式的定義與好處

什麼是「自訂函式」？使用自訂函式有什麼好處？

<details>
<summary>查看參考答案</summary>
自訂函式是由程式設計者定義、可由程式呼叫來完成特定工作的程式區塊。函式可以接收參數，也可以回傳結果。把同一項工作集中寫在一個函式裡，能重複使用，減少重複程式碼，也方便閱讀和修改。
</details>

### 第 13 題｜函式名稱、參數與回傳值

觀察下列函式。

```cpp
bool reachGoal(int steps) {
    return steps >= 8000;
}
```

1. 函式名稱是什麼？
2. 參數的名稱及型別是什麼？
3. 回傳型別是什麼？
4. 當 steps 為 9000 時，會回傳什麼？

<details>
<summary>查看參考答案</summary>
1. 函式名稱為 reachGoal。
2. 參數名稱為 steps，型別為 int。
3. 回傳型別為 bool。
4. 回傳 true，因為 9000 大於 8000。
</details>

### 第 14 題｜程式改錯：回傳兩數相加的結果

希望 add 函式回傳兩數相加的結果。請找出程式碼的錯誤，並說明如何修正。

```cpp
int add(int a, int b) {
    a + b;
}

int main() {
    cout << add(3, 5);
}
```

<details>
<summary>查看參考答案</summary>
add 宣告的回傳型別是 int，但原本的加法運算式只算出結果，沒有把結果回傳給呼叫端。應在加法前加上 return。

```cpp
int add(int a, int b) {
    return a + b;
}
```
修正後，呼叫 add(3, 5) 會回傳 8，主程式也會輸出 8。
</details>

### 第 15 題｜程式改錯：重複輸入直到密碼正確

希望使用者至少輸入一次整數密碼，輸入 1234 時結束，輸入其他數字時重新輸入。請找出錯誤並提出修改。

```cpp
int password;
do {
    cin >> password;
} while (password = 1234);
```

<details>
<summary>查看參考答案</summary>
原條件中的單一等號會把 1234 指派給 password。指派運算式的結果為 1234，在條件判斷中會轉成 true，因此迴圈會一直重複。正確的繼續條件是「輸入的密碼不等於 1234」。

```cpp
int password;
do {
    cin >> password;
} while (password != 1234);
```

輸入 1234 時，條件變成 false，迴圈結束。

</details>

### 第 16 題｜三種迴圈的生活案例

請針對 for、while 和 do-while 迴圈，各舉一個不同的生活案例。

<details>
<summary>查看參考答案</summary>

- **for**：替 30 位學生發講義，按座號發給每人一份。要重複 30 次，次數已知。
- **while**：只要洗衣籃裡還有衣服，就拿一件衣服來摺。如果一開始就是空的，就不用摺。
- **do-while**：煮湯時先試喝一次。如果味道還不夠，再加一點鹽，然後重新試喝。即使第一次就合味，也至少會試喝一次。

</details>
