* Q: 注射用のMedicationRequestはMedicationを内包する形となっていて、Resourceと薬剤が1対1になっていないのはなぜですか？
* A: 注射は単独ではなく混合して用いられることもあり、用法指示は混合された薬剤に対して行われます。
例えば、「ワソラン(5mg) 2mlから1mlとって、生食20mlを用いて希釈して総量20mlとして側管より頻脈が収まるまで緩徐に静注する」ような場合、MedicationRequestにご指摘のように1薬剤のみを記述した場合には下記のような構造になります。(わかりやすいように簡略化しています）

```json
{
 "resourceType": "MedicationRequest",
 "medication": "ワソラン5mg 2ml"
 "dosage": "ワソラン(5mg) 2mlから1mlとって、生食20mlを用いて希釈して総量20mlとして側管より頻脈が収まるまで緩徐に静注する"
}
{
 "resourceType": "MedicationRequest",
 "medication": "生食20ml"
 "dosage": "ワソラン(5mg) 2mlから1mlとって、生食20mlを用いて希釈して総量20mlとして側管より頻脈が収まるまで緩徐に静注する"
}
```
この2つのMedicationRequestインスタンスの関係を示すことが難しく、同時に使われるものかどうかの判断が機械的には困難です。結果として、現場には別々に2つの薬剤が同じ用法指示で払い出されることになりますので、混乱を招きます。

そこで、現行仕様ではMedicationリソースを内包する形で下記のように表現することとしています。
```json
{
 "resourceType": "MedicationRequest",
 "contained":  [{
   "resourceType": "Medication",
   "ingredient": [{
     "item": "ワソラン(5mg) 2ml"
    },
    {
      "item": "生食20ml"
     }]
   }],
  "dosage": "ワソラン(5mg) 2mlから1mlとって、生食20mlを用いて希釈して総量20mlとして側管より頻脈が収まるまで緩徐に静注する"
}
```
　上記のようにMedication resourceを使って混注される成分をきちんと明示した方が機械的にも人間的にも処理しやすいという理由で現在のような仕様としております。
注射の場合、5-6種類の薬剤を混注することが必要となることもあります。混注する対象の薬剤をMedication resourceにまとめることで明示し、不要な混乱は避けたいという意図があり、現在の仕様となっております。

***
