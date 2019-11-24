## 
Do not edit armData.json and charaData.json as they are generated via script(.py).

## Change charactor DA/TA rate
[
commit-example](https://github.com/MotocalDevelopers/motocal/pull/132/commits/0380c656106827e920e766ccdee183ccd47d24e3#diff-ce6354acdc1419f341a7a0251990c459)  
Edit and run chara_data_converter.py.
If chara always DA/TA, you write 1000%. (To be unaffected by debuff.)

## Change weapon status
1. Edit armData-XX.txt. [
commit-example](https://github.com/MotocalDevelopers/motocal/pull/132/commits/48d69a289ce6ec16e18d7fb7da0798a6c0dc0f32#diff-af4d04cd9174198b99fce33866258e54)

### 3★ Weapon  
`|&attachref(img/1040906400.png,15%);|イクサバ|&color(#ff0000){火};|刀|40|[[無双閃>武器奥義#musousen]]|[[紅蓮の攻刃II>スキル一覧#gurennokoujin2]]||30|502|195|3000|[[スツルム (SSR)]]加入|レジェンドガチャ||`  
⬇Details  
|&attachref(img/**ImageID**.png,15%);|**WeaponName**|&color(#ff0000){**Element**};|**Type**|40|[無双閃>武器奥義#musousen]]|[**SkillName**>スキル一覧#gurennokoujin2]]||**MinHP**|**MinATK**|**MaxHP**|**MaxATK**|[スツルム (SSR)]]加入|**SeriesName**||  
### 4★ Weapon  
`|&attachref(img/1040906400.png,15%);|[4凸]イクサバ|&color(#ff0000){火};|刀|40|[[無双閃>武器奥義#musousen]]|[[紅蓮の攻刃III>スキル一覧#gurennokoujin3]]|[[業火の渾身>スキル一覧]]|30|502|236|3620|[[スツルム (SSR)]]加入|レジェンドガチャ|○|195|3000|`  
⬇Details  
|&attachref(img/**ImageID**.png,15%);|**WeaponName**|&color(#ff0000){**Element**};|**Type**|40|[無双閃>武器奥義#musousen]]|[**Skill1Name**>スキル一覧#gurennokoujin3]]|[**Skill2Name**>スキル一覧]]|**MinHP**|**MinATK**|**MaxHP**|**MaxATK**|[スツルム (SSR)]]加入|**SeriesName**|○|**lv100HP**|**lv100ATK**|

2. Run arm_data_converter.py.