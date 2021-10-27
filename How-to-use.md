## How to use this app


* create strava application as in guide: [https://developers.strava.com/docs/getting-started/#account](https://developers.strava.com/docs/getting-started/#account). Follow B section only.
* set authorization callback domain to:`localhost`

### Method one (download executable)
* Download executable for your system here: [https://github.com/GrzegorzWziatek/strava-stats/releases/tag/1.0.0](https://github.com/GrzegorzWziatek/strava-stats/releases/tag/1.0.0)
* follow application instructions
* stats will be downloaded and report.html file will be generated (alongside with raw activity data & stats json file)

### Method two (needs you to compile application)
* clone repository
* install dependencies by `yarn install` or `npm i`
* run build task by `yarn build` or `npm run build`
* execute `cd build`
* execute `node main/index.js`
* follow application instructions
* stats will be downloaded and report.html file will be generated (alongside with raw activity data & stats json file)


