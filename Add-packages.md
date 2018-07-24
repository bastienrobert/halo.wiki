Guide to install packages like React, Preact, Vue...


## React and Preact
Add `@babel/preset-react` [plugin](https://babeljs.io/docs/en/next/babel-preset-react.html) to the project using:
```
yarn add @babel/preset-react eslint-plugin-react -D
```

Then, you need to setup the linter: 
- If you're using react, `yarn add eslint-plugin-react -D` and add `"plugin:react/recommended"` in the end of the **extends** array of **.eslintrc**
- If you're using react, it's the same but with `yarn add eslint-config-standard-preact -D` and `standard-preact` in **extends**

Don't forget to set your webpack config up-to-date (for **development** and **production**) by setting up the preset to your babel loader config:
```
{
  loader: 'babel-loader',
  options: {
    presets: ['@babel/preset-env', ['@babel/preset-react', {
      "pragma": "h" // This option is only needed if you're using preact
    }]],
    cacheDirectory: true
  }
}
```

That's it!