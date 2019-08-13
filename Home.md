# motocal / Granblue Fantasy ATK Calculator
languages: React.js (JavaScript), script: Python

## Code update
Fork → commit → Creating a pull request

### Operation test
- deploy (Heroku)  
[GitHub Integration (Heroku GitHub Deploys)](https://devcenter.heroku.com/articles/github-integration)  
[heroku 初級編 - GitHub から deploy してみよう - - Qiita](https://qiita.com/sho7650/items/ebd87c5dc2c4c7abb8f0)

- deploy (Cloud IDE "CodeSandbox")  
https://github.com/MotocalDevelopers/motocal/pull/179

- Check skill amount  
"Chara Data, Skill Amount"(キャラ情報・スキル合計値) → "Skill Amount"(スキル合計)

- Error  
F12 → Console tab

- If you want to use Save Data Import with motocal without erasing existing data, use Chrome's incognito mode.

### Repository Notification
You can receive notifications via browser or email by registering for Watch.  
https://help.github.com/en/articles/about-notifications

### File Descriptions
#### src /
- global_logic.js : Do most of the calculations.
    - supplemental.js : Calculate Supplemental damage.
    - support_filter.js : 
- global_const.js : Define various effect sizes.
- content.js : 
    - result.js : Calculation result.
        - chart.js : Enmity Graph.
        - simulator.js : Damage Simulator.
    - profile.js : Player tab.
    - summon.js : Summon tab.
    - chara.js : Chara tab.
    - armlist.js : Weapon tab.
    - notice.js : Save tab.
- translate.js : Define multilingual words.
#### txt_source /
- charaData.txt : A copy of charactor data from a Japanese wiki.
- armData-xxx.txt : A copy of weapon data from a Japanese wiki.
- chara-translation.json : English name of the characters.
- arm-translation.json : English name of the weapons.
#### scripts /
- arm_data_converter.py : Generate weapon data based on txt_source. 
- chara_data_converter.py : Generate charactor data based on txt_source. 

## Bug Report / Request
[Google Form](https://goo.gl/forms/z1Z8ThAOJxZLAUxc2) or GitHub Issues

## Google Form Answer
https://docs.google.com/spreadsheets/d/1zH5OKPLSbFiNhXOjy1GNgqjjHMvDOEwu2Ani1v54nxE/edit#gid=2011749702

## コメントアウトが英訳される前のmotocal ver
https://github.com/MotocalDevelopers/motocal/tree/production/src

## motocalソース概要
https://github.com/ymkn/motocal/wiki/motocal%E3%82%BD%E3%83%BC%E3%82%B9%E6%A6%82%E8%A6%81

## About this wiki
Anyone please edit.

## Development / Operation DISCORD
https://discord.gg/ASdMYzh