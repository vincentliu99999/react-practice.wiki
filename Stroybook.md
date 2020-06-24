- [Storybook for React](https://storybook.js.org/docs/guides/guide-react/)

```shell
npx -p @storybook/cli sb init --type react_scripts
npm run storybook

npm i -D @storybook/react
rm -rf node_modules
npm i
npm run build-storybook
```