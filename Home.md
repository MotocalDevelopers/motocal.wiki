# motocal / Granblue Fantasy ATK Calculator
Languages: React.js (JavaScript library), Python (Some scripts)  
Most of this program was written by hoshimi.

## Code update
Fork → Commit → Creating a pull request  
https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests

## Web services that can deploy in connecting with GitHub repositorys
- PaaS "**Heroku**"  
[GitHub Integration (Heroku GitHub Deploys)](https://devcenter.heroku.com/articles/github-integration)  
[heroku 初級編 - GitHub から deploy してみよう - - Qiita](https://qiita.com/sho7650/items/ebd87c5dc2c4c7abb8f0)

- Cloud IDE "**CodeSandbox**"  
https://github.com/MotocalDevelopers/motocal/pull/179

- Cloud IDE "**Gitpod**"  
Open https://gitpod.io/# + branch URL  
Browser Extension: https://www.gitpod.io/docs/browser-extension/  
Bookmarklet (by kei): `javascript:location.href="https://gitpod.io/#"+location.href`

## Operation test
- Check skill amount  
"Chara Data, Skill Amount" → "Skill Amount"（「キャラ情報・スキル合計値」 → 「スキル合計」）


- On error  
F12 → Console tab

- Save data is stored on local storage. If you want to handle multiple environments, use Chrome's "incognito mode".

## File Description
### src /
- global_logic.js : Do most of the calculations.
    - supplemental.js : Calculate Supplemental damage.
    - support_filter.js : 
- global_const.js : Define various effect sizes.
- content.js : 
    - result.js : Calculated results.
        - chart.js : Enmity Graph.
        - simulator.js : Damage Simulator.
    - profile.js : Player tab.
    - summon.js : Summon tab.
    - chara.js : Chara tab.
    - armlist.js : Weapon tab.
    - notice.js : Save tab.
- translate.js : Define multilingual words.
### txt_source /
- charaData.txt : A copy of charactor data from a Japanese wiki.
- armData-xxx.txt : A copy of weapon data from a Japanese wiki.
- chara-translation.json : English name of the characters.
- arm-translation.json : English name of the weapons.
### scripts /
- arm_data_converter.py : Generate weapon data based on txt_source. 
- chara_data_converter.py : Generate charactor data based on txt_source. 

## Bug Report / Request
Write in [Google Form](https://goo.gl/forms/z1Z8ThAOJxZLAUxc2) or this repositorys [Issues](https://github.com/MotocalDevelopers/motocal/issues).

### Google Form Answer
https://docs.google.com/spreadsheets/d/1zH5OKPLSbFiNhXOjy1GNgqjjHMvDOEwu2Ani1v54nxE/edit#gid=2011749702

## Repository Notification
You can receive notifications via browser or email by registering for "Watch".  
https://help.github.com/en/articles/about-notifications

## Links
- [Motocal Development Blog (Archive) by hoshimi](https://web.archive.org/web/20180815230445/http://dev-hsimyu.hatenablog.com/archive)
- [Development / Operation Motocal Discord](https://discord.gg/ASdMYzh)
- [以前のmotocalソース(コメント日本語ver)](https://github.com/MotocalDevelopers/motocal/tree/production/src)
- [motocalソース概要 by ymkn](https://github.com/ymkn/motocal/wiki/motocal%E3%82%BD%E3%83%BC%E3%82%B9%E6%A6%82%E8%A6%81)

## About this wiki
Anyone please edit.