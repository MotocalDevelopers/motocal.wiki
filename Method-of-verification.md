## Damage formula
In the granblue, "Math.ceil(value * Random Modifier)" ​​is executed at the end of the Normal Damage calculation.  
(Random Modifier = a random number between 0.95 and 1.05 (step size 0.01) )  
The Normal Damage value before cap calculation is passed to Charge Attack damage calculation.  
1. Rewrite result.js so that the decimal point of Chara Single Attack Damage is displayed.  

```js
-                                        className="label label-primary">{intl.translate("単攻撃ダメージ(技巧連撃無)", locale)}</span> {m.data[key].pureDamage.toFixed(0)}&nbsp;
+                                        className="label label-primary">{intl.translate("単攻撃ダメージ(技巧連撃無)", locale)}</span> {m.data[key].pureDamage}&nbsp;
```

----

2. Based on motocal's Chara Single Attack Damage value, create a predicted damage table with Excel etc.  
Example: C.A.
![image](https://user-images.githubusercontent.com/22173829/60386291-06d3e000-9ace-11e9-9b95-ade75a935fc3.png)


3. Check the damage value in granblue to see if it matches the table.  
NOTE: Airship Boost, Airship Parts, Master Bonus of "Boost to main weapon's ATK when…"