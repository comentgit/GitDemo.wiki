## 本项目采用node + react + webpack 的方式进行开发
### 前提安装好node,整个过程注意文件的路径   
> node版本：6.4+  
express版本：3.3.8  
webpack版本：1.13.2  
详情见下面的package.json文件
```
{
  "name": "react_demo",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "start": "webpack",
    "dev": "webpack-dev-server"
  },
  "author": "frabklin",
  "license": "ISC",
  "devDependencies": {
    "babel-core": "^6.17.0",
    "babel-loader": "^6.2.5",
    "babel-plugin-react-transform": "^2.0.2",
    "babel-preset-es2015": "^6.16.0",
    "babel-preset-react": "^6.16.0",
    "css-loader": "^0.26.2",
    "file-loader": "^0.10.1",
    "html-loader": "^0.4.5",
    "html-webpack-plugin": "^2.28.0",
    "less": "^2.7.2",
    "less-loader": "^2.2.3",
    "react": "^15.3.2",
    "react-dom": "^15.3.2",
    "react-transform-hmr": "^1.0.4",
    "style-loader": "^0.13.2",
    "url-loader": "^0.5.8",
    "webpack": "^1.13.2",
    "webpack-dev-server": "^1.13.0"
  }
}
```
> fork之后直接npm install,在控制台定位到项目的目录下，在控制台直接输入"npm run dev",之后再浏览器地址栏输入"localhost:8080"即可看到效果。


