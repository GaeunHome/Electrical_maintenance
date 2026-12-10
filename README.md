# 電力維修

[![C](https://img.shields.io/badge/C-Language-A8B9CC)](https://en.wikipedia.org/wiki/C_(programming_language))

## 題目描述

一個村莊遭受颱風襲擊。因為所有線路都被吹斷，所有用戶都陷於停電的狀況。

假設電力公司決定**根據用戶住家離變電設施的距離，由近到遠做維修**。請撰寫一個程式，根據輸入的村莊大小，變電設施以及用戶的位置，**輸出電力公司最後維修後的村莊電力狀況**。

## 名詞定義

**附近**：以住家為中心，其上、下、左、右兩格範圍，共24格之內。如下圖：

<img src="docs/images/vicinity.png" width="350" alt="附近範圍示意圖" />

## 維修順序說明

1. 第一階段先維修變電設施附近的住家。
2. 接下來利用所有已經有電的住家為標準，維修其他所有在有電住家附近，但還是停電的住家。
3. 依此類推，直到：
   - 不再有住家停電
   - 不再有任何住家可以用此方式獲得維修服務

在圖上會有四種點：

- `0`：代表空格
- `2`：代表變電所。村莊內只有一個變電所。
- `1`：代表有電的住家
- `9`：代表停電的住家

## 輸入格式

- 第一行是兩個整數 `N, M`。代表村莊大小範圍。`N` 和 `M` 都不會超過 10。
- 第二行是兩個整數 `a, b`，代表變電所在村莊內的位置。
- 第三行以下有最多 `Z` 行，每行兩個數值。代表村莊內所有住家位置。`Z` 小於等於 50。

## 輸出格式

- 第一行是有多少房子尚未恢復供電。
- 接下來 `N` 行，每行 `M` 個數字。代表維修後狀況。兩兩數字之間有一個空格，但最後一個數字後面不可以有空格。

## 提示

不知如何完成此作業者可參考以下作法：

- 反覆掃過整個地圖。只要碰到還沒有維修好的房子，就檢查它附近是否有變電所或是已經有電的房子。如果有，就將此房子設為有電。
- 上述步驟在所有房子都已經有電，或是在掃過整個地圖後找不到任何房子可以被修復的話就結束程式。

上述方式，主迴圈虛擬碼(pseudo code)如下：

```text
while there is any power-failure house f
{
    findHousetoRepair <- false
    for each cell c in the map
    {
        if c is a power-failure house
        {
            if there is any substation or house that the power is back on in the vicinity
            {
                f <- power is back on
                findHousetoRepair <- true
            }
        }
    }
    if findHousetoRepair is false
    {
        end the while loop
    }
}
```

## 範例

### 輸入範例 1

假設村莊大小 `7x7`，變電所位於 `(2,2)`。村莊內有 2 個住家，位置 `(3,4)`，`(4,5)`。則初始地圖是：

<img src="docs/images/example1_init.png" width="350" alt="範例 1 初始地圖" />

上例輸入是：

```text
7 7
2 2
3 4
4 5
```

### 輸出範例 1

上面輸入中，`(3,4)` 的住家位於變電所附近，且 `(4,5)` 在 `(3,4)` 附近。因此所有房子最後都會恢復供電。維修完畢後的地圖是：

<img src="docs/images/example1_result.png" width="350" alt="範例 1 維修後地圖" />

輸出為：

```text
0
0 0 0 0 0 0 0
0 0 0 0 0 0 0
0 0 2 0 0 0 0
0 0 0 0 1 0 0
0 0 0 0 0 1 0
0 0 0 0 0 0 0
0 0 0 0 0 0 0
```

### 輸入範例 2

假設村莊大小 `6x8`，變電所位於 `(0,0)`。村莊內有 4 個住家，位置 `(1,1)`，`(3,2)`，`(3,7)`，`(1,5)`。則初始地圖是：

<img src="docs/images/example2_init.png" width="350" alt="範例 2 初始地圖" />

輸入為：

```text
6 8
0 0
1 1
3 2
3 7
1 5
```

### 輸出範例 2

上面輸入中，只有 `(1,1)` 和 `(3,2)` 的住家位於變電所附近，或是因為附近有維修完畢的住家而在維修範圍內。位置 `(3,7)` 和 `(1,5)` 的住家不在維修範圍內。輸出是：

```text
2
2 0 0 0 0 0 0 0
0 1 0 0 0 9 0 0
0 0 0 0 0 0 0 0
0 0 1 0 0 0 0 9
0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0
```

## 解題思路

1. 以二維陣列表示村莊，變電所標為 `2`，讀入所有住家，先標為 `9`（停電）。
2. 讀完所有住家後，掃過整張地圖：停電的住家若附近（以住家為中心的 5x5 範圍內）有變電所或有電的住家，就標為 `1`（有電）。
3. 反覆掃描地圖，直到某一次掃完都沒有修好任何住家為止，讓電力由近到遠擴散。
4. 統計仍為 `9` 的住家數，連同維修後的地圖一起輸出（數字之間以空白分隔，行尾不留空白）。

## 專案結構

```
Electrical_maintenance/
├── src/
│   └── electrical_maintenance.c    # 主程式
├── docs/
│   └── images/                     # 題目說明圖片
│       ├── vicinity.png            # 附近範圍示意圖
│       ├── example1_init.png       # 範例 1 初始地圖
│       ├── example1_result.png     # 範例 1 維修後地圖
│       └── example2_init.png       # 範例 2 初始地圖
├── .gitignore
└── README.md
```

## 編譯與執行

```bash
mkdir -p build
gcc -o build/electrical_maintenance src/electrical_maintenance.c
./build/electrical_maintenance
```

程式會讀到 EOF 才結束：手動輸入時，最後在新的一行按 `Ctrl+D`（Windows 按 `Ctrl+Z` 再按 Enter）。也可以把輸入存成檔案，用 `./build/electrical_maintenance < input.txt` 執行。
