# 新版 i18n 项目迁移指南

```(下述文件路径可能与实际不同，请以自己本地的路径为准)```

## 准备工作：
1. 先增加 assets.t.n.mi.com 的配置 - nginx 复制 buy.t.n.mi.com 的配置, 修改 $webroot 指向  /home/work/data/mi/mi_com_i18n/dev 文件夹
2. 分支切换到 feature_workflow_sxf
3. 修改 i18n 项目里的 scm_config 文件，resurl & https_resurl 对应改成 http://assets.t.n.mi.com/ & https://assets.t.n.mi.com/
4. src/_workflow/ 下的 importSCSS & importJS 的 shell 脚本权限 chmod 775
5. 修改 cms 项目的 scm_config， 
   /home/work/data/mi/mi_com_i18n/views/in_pandora/html/ 等等，修改为 /home/work/data/mi/mi_com_i18n/templateOutput/in/ 这种形式。正则替换（`/mi_com_i18n/views/(.*)_pandora/html/` => `/mi_com_i18n/templateOutput/$1/`，改回来 `/mi_com_i18n/templateOutput/(.*)/` => `/mi_com_i18n/views/$1_pandora/html/`）
6. 删掉 node_modules 文件夹，使用 v6 以上的 node 版本（推荐 6.10.1），重新 npm install。

## 迁移文件时需要做的事情：

### 模板文件的修改：
1. 资源文件引用的地方都去掉 _pandora，去掉 in.p.    in.xm. 等等无用的前缀。
2. \##@@site, #@@# 等修改为如下格式：   

```
<!-- #@@#site.in.id.en -->
输出到 in id en 三个国家的页面

<!-- @@##.in.id -->
Index
<!-- ##@@.in.id -->

<!--@@##.en-—>
English Site
<!--##@@.en-—>

<?php
  // <!--@@##.in.id-—>
  echo 'something';
  // <!--##@@.in.id-—>
?>
```

3. 输出国家命名规范（只对模板有效）：

   - `index.phtml` 根据所在路径，自动输出至所有国家
   - `index.id_in_ua.phtml` 输出至 id、in、ua 三个国家
   - `index.zh.phtml` 输出至 hk、tw 两个国家（`index.hk_tw.phtml` 的快捷方式）

4. 货币符号中文和英文站统一写成 <?php echo _(’S$’); ?> 的形式。 


### JS的修改：
1. ```
   require(['aaaaa.js', 'bbbbb.js']);
   ```
   改为 
    ```
   require('aaaah.js');
   require('bobby.js');
    ```

2. _(’string xxxxx’) 改为 ‘string xxx’。 也即是去掉 _()

3. 引用的公共文件都放到 src/js 里，按照目前的目录放置。不再引用 source 里的任何文件。
   a. 除了 nations 文件夹开头不带 下划线 ‘_’，别的文件夹都要带。里面的 js 都必须在 nations 里引用，才会最终生成到 dev & dist 里。
   b. _plugins 文件夹里放置网上下载的插件等等； _common 文件夹里放置自己写的公共逻辑；
   c. _products 文件夹里放置产品站的逻辑； 商城的逻辑分开放在 _themes &_theme_zh

4. 目前旧文件一律采用 ES5 书写。新文件采用 `*.es6`  格式， `*.es6`  格式的文件会有代码格式检查和 ES6 代码转换，并且支持修改依赖自动编译主文件的功能。

### SCSS 修改：
1. component 文件夹改成了 _component;
2. 文件相对层级有变化，需要看情况修改一下；
3. 中英文站点公共的样式可以提取出来，比如 products
4. 引用的公共文件都放到 src/scss 里，按照目前的目录放置。不再引用 source 里的任何文件。
