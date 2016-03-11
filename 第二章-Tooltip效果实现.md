###效果
鼠标经过的时候，出现提示框。

![](http://7xrdfc.com1.z0.glb.clouddn.com/%E6%90%9C%E7%8B%97%E6%88%AA%E5%9B%BE20160311202325.png)

###css
```
.sns li img{
 width:31px;
 transition:All ease-in-out 0.4s;
 -webkit-transition:All ease-in-out 0.4s;
 -o-transition:All ease-in-out 0.4s;
 -moz-transition:All ease-in-out 0.4s;
 -ms-transition:All ease-in-out 0.4s;
 }
 .sns li img:hover{
 transform:rotate(360deg);/*旋转效果*/
 -webkit-transform:rotate(360deg);
 -moz-transform:rotate(360deg);
 -o-transform:rotate(360deg);
 -ms-transform:rotate(360deg);
 }
 .sns li{
 float:left;
 margin:60px 10px 20px;
 }
 .sns .tip{
 padding: 0 14px;
 position: absolute;
 background-color: #2DCB70;
 opacity: 0;
 border-radius: 7%;
 top: 105px;
 height: 35px;
 line-height: 35px;
 color:#3D3D3D;
 font-weight: bold;
 white-space:nowrap;/*文字不换行*/
 transition:All ease-in-out 0.4s;
 -webkit-transition:All ease-in-out 0.4s; |
 -o-transition:All ease-in-out 0.4s; |
 -moz-transition:All ease-in-out 0.4s; |
 -ms-transition:All ease-in-out 0.4s; |
 } |
 .sns .tip span{
 position: absolute;
 width:0px;height:0px;
 display: block;
 top:-14px;
 left:50%;
 margin-left:-6px;
 border:7px solid transparent; /*三角形的实现*/
 border-bottom-color:#2DCB70; /*三角形的实现*/
 }
```
###html
```
<div class="sns">
   <ul>
     <li><a href="http://music.163.com/#/user/home?id=30828384" target="_blank">
     <img src="" alt="网易云音乐" data-tooltip="网易云音乐">
     </a></li>
     <li><a>
      <img src="" alt="898843651" data-tooltip="QQ:898843651"></a></li>
     <li><a href="http://youthol.cn" target="_blank">
      <img src="" alt="青春在线" data-tooltip="青春在线" >
     </a></li>
     <li><a>
     <img src="public/img/iconfont-appicon06.svg" alt="邮箱" data-tooltip="hi@hufangyun.com">
     </a></li>
     <li><a href="https://github.com/Youthink" target="_blank">
     <img src="" alt="GitHub" data-tooltip="GitHub">
     </a></li>
 </ul>
 <div class="tip">
    <p></p><span></span>
 </div>
</div>
```
###JQuery
```
 $(document).ready(function(){
 $('.sns img').hover(function(){
 var title = $(this).attr('data-tooltip'); //attr取得属性值
 $('.tip p').text(title);
 var dis = $(this).position().left;
 var l = ($('.tip').outerWidth()-$(this).outerWidth())/2;
 $('.tip').css({'left':dis - l +'px','opacity':1});
 },function(){
 $('.tip').css('opacity',0);
 });
 });
```
