
#wordpress 主题制作

##关于设计 

> 不会设计，没关系，仿呗。根据自己的喜好，把各个主题的特色糅合到一起。我这个主题，刚开始仿的[简书](http://www.jianhsu.com)，然后又把其他主题的设计加在了上面。肯定会有人说我的主题不好看啦，其实我也觉得很多地方不是很协调，尤其是色彩的搭配方面，没关系，慢慢优化。就是上网的时候，看见好的设计，就转换一下，加在自己的博客上。

## 开始

只要有两个文件，主题就可以安装，使用。

**index.php**和同目录下的**style.css** （注意这两个文件要放在同一个目录下）

**style.css**开始处，加上这几行：

```
/*
Theme Name: 主题名
Theme URI: 主题地址
Description: 描述
Version: 版本
Author: 作者
Author URI: 作者地址
Tags: 标签
*/
```

示例：

```
/*
Theme Name: VicSugar
Theme URI: http://hufangyun.com
Description: 类似简书的博客主题
Version: 0.6
Author: Vic.Hu
Author URI: http://hufangyun.com
Tags: 自适应,简洁,博客,白色
*/
```
wordpress 会读取主题的信息，所以这个必须有偶。

在index.php写一些简单的样式，你的主题就可以安装了。

在同目录下放一张，名字为screenshot.png 的图片，这就是主题的介绍图片。

然后把这两个文件放在一个文件夹里，压缩成zip格式，在wordpress后台安装主题就行了。

## 之后
就是使用wordpress内置函数，显示内容。内置函数怎么找呢？上网搜呗。比如你想让博客的站点名称显示出来。比如你想弄个分页。搜一下对应的函数就行。也可以参考我的主题。罗马不是一天建成的。你可以慢慢的修改自己的主题，直到达到你满意的程度。

### 附加

1、其他教程：[WordPress主题制作全过程](http://www.ludou.org/create-wordpress-themes-prepare.html)

 

