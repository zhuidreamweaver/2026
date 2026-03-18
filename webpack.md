## 基础概念
### 1、webpack是什么，核心作用
模块化打包工具，把js，css，图片等资源打包为浏览器可运行的静态资源
核心：模块化，依赖分析，代码压缩，按需加载，优化

### 2、核心概念
Entry 入口
Output 出口
Loader 处理非js资源
Plugin 拓展，打包优化，资源管理
Chunk 代码块，入口，出口生成
Bundle 打包后的文件

二、Loader 与 Plugin
### 3、Loader 和 Plugin区别
Loader：运行在打包之前，针对单个文件做转义
Plugin： 运行在整个打包周期，做打包优化，资源处理

### 4、常用Loader
babel-loader 转义es6+
css-loader 解析css
style-loader 把css注入dom
less、sass-loader 预编译css
file-loader、url-loader 处理图片，字体

5、常用的Plugin
HtmlWebpackPlugin 生成HTML
CleanWebpackPlugin 清理dist
MiniCssExtractPlugin 抽离css
TerserPlugin 压缩JS
definePlugin 定义全局变量

三、配置与优化
#### 1）、构建速度优化
6、如何提升webpack构建速度
- 配置 mode: production/development
- 使用csche
- 开启thread-loader 多线程
- 缩小 test、include、exclude
- 使用dll、externals 抽离第三方包
- 开发环境使用 devtool：eval-cheap-module-source-mao

#### 2） 打包体积优化
7、如果减小打包体积
- 开启Tree Shaking（ES module + production）
- 代码分割 splitChunks
- 懒加载 import（）
- 图片压缩，转base64
- 移除console、压缩代码
- 使用ES module 替换 commonJS

8、Tree Shaking原理
- 静态分析，删除未使用代码
- 只支持 ES module，不支持Common

9、code splitting 怎么做
- 多入口
- splitChunks 抽离公共代码、第三方库
- 动态导入 import 实现路由懒加载

### 四、原理与进阶
10、webpack 构建流程
11、读取配置
12、从entry 开始递归解析依赖
13、用loder 转义文件
14、生成Chunk、输出Bundle
15、Plugin在生命周期执行
16、webpack 热更新HMR原理
- 不刷新页面，只更新修改模块
- 通过websocket通信，客户端拉去更新模块更新

### 12.Source Map是什么，怎么选
- 源码映射，方便调试
- 开发：eval-cheap-module-source-map
- 生产：hidden-source-map 不开启

13、webpack 与vite、rollup区别
- webpack 生态健全，是和复杂项目，打包慢
- Vite 基于 esbuild，开发鸡块
- Rollup：更适合库打包

### 五、手写
14、手写一个Loader
- 导出函数，接收源码，返回处理后的代码

```
//my-loader.js
module.exports = function(source){
    //source 原文
    const newSource = source.toUpperCase();
    return `module.exports=${JSON.stringify(newSource)}`
}
//使用
// webpack.config.js
module.exports = {
    module:{
        rules:[
            {
                test:/\.txt/,
                use:[path.resolve(__dirname,'./my-loader.js')]
            }
        ]
    }
}
```
15、手写一个简单的plugin
- 类+apply方法，通过compiler钩子监听事件

```
//my-plugin.js
class MyPlugin{
    apply(complier){
        complier.hooks.emit.tap('myPlugin',(compilation)=>{
            compilation.assets['copyright.txt']={
                source:()=>'copyright by myself',
                size:()=>20
            }
        })
    }
}
module.exports = MyPlugin

//使用
calss MyPlugin = require('./my-plugin');
module.exports = {
    plugins:[new MyPlugin()]
}
````


3、手写webpack.config.js
```
const path = require('path')
const HtmlWebpackPlugin = require('html-webpack-plugin')

module.exports = {
    mode:'development',
    entry:'./src/index.js',
    output:{
        filename:'bundle.js'
        path: path.resolve(__dirname,'list')
    },
    module:{
        rules:[
            {
                test:/\.css$/,
                use:['style-loader','css-loader']
            },
            {
                test:/\.(png|jpg)/,
                use: ['file-loader']
            }
        ]
    },
    plugins:[
        new HtmlWebpackPlugin({
            template:'./src/index.html'
        })
    ]
}
```

4. 手写 Tree Shaking配置
```
module.exports = {
    mode:'production',
    optimization:{
        usedExports:true
    }
}
```

5. 手写Code Splitting
```
module.exports = {
    optimization:{
        splitChunks:{
            chunks:'all',
            cacheGroups:{
                vendor:{
                    test: /[\\/]node_modules[//\]/,
                    name:'vendors',
                    chunks:'all'
                }
            }
        }
    }
}
```


