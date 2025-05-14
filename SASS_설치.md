# sass 설치
npm i sass
npm i sass-loader

yarn add sass
yarn add sass-loader



git init

git config user.name 'moonjongjs'
git config user.email 'moonseonjong@naver.com'

git remote add origin https://github.com/moonjongjs/country_club.git
git remote -v

git add .
git commit -m  '배포'
git push origin master



package.json
"scripts": {
"serve": "vue-cli-service serve",
"build": "vue-cli-service build",
"lint": "vue-cli-service lint",
"predeploy": "npm run build",
"deploy": "gh-pages -b master -d build"
},


package.json
"homepage": "http://moonjongjs.github.io/country_club"



npm i gh-pages

npm run deploy

yarn add gh-pages
yarn build
yarn deploy




