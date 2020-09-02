Welcome to the shogi_web_test wiki!

水匠2 download
https://onedrive.live.com/?authkey=%21ADXFPaoXVeV0uFE&id=67BEC1094A080033%2135642&cid=67BEC1094A080033

## react + typescript + github pages のセットアップ

参考
* https://typescript-jp.gitbook.io/deep-dive/tsx/react
* https://qiita.com/yuitnnn/items/11375ea29ec023d19fdf

1. create new typescript + react app

```cmd
npx create-react-app my-app --template typescript
```

2. install gh-pages
```cmd
npm install gh-pages --save-dev
```

3. add homepage to package.json
```json
"homepage": "https://smallcopse.github.io/shogi_web_test/"
```

4. build
```
npm run build
```

5. deploy
```
npm run deploy
```

https://smallcopse.github.io/shogi_web_test/