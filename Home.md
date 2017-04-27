# 工作中遇到的问题记录
> ### 1.  img标签爆裂图或者无图片时浏览器默认边框
> 在图片资源没有加载之前设置一个base64透明图，`<img class="my-icon" src="data:image/gif;base64,R0lGODlhAQABAAD/ACwAAAAAAQABAAACADs="></img>`,这样要比1像素透明图要减少一个网络请求