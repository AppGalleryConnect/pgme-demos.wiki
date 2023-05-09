# 下载多媒体引擎demo
将[多媒体引擎demo](https://github.com/AppGalleryConnect/pgme-demos)下载到本地并解压缩
# 下载依赖
在podfile目录执行`pod install`下载三方依赖
# 使用xcode打开工程
双击HWPGMEKit.xcworkspace打开工程

<img width="416" alt="image" src="https://github.com/AppGalleryConnect/pgme-demos/assets/20596310/672e62ae-01e4-413c-aed8-d87cdc4dd9b2">

# 引入SDK依赖
先从[华为开发者联盟]( https://developer.huawei.com/consumer/cn/doc/development/AppGallery-connect-Guides/gamemme-integratingsdk-ios-0000001323104597)上下载IOS SDK。
然后新建一个SDK的Group  
<img width="189" alt="image" src="https://github.com/AppGalleryConnect/pgme-demos/assets/20596310/426f652c-eb81-49f4-bd8f-e0f0dced15ce">

接着把SDK引入进来  
<img width="416" alt="image" src="https://github.com/AppGalleryConnect/pgme-demos/assets/20596310/eea3fe7b-e820-48e9-8135-2b590997eba2">

最后在copy files中将Frameworks添加进来  
<img width="416" alt="image" src="https://github.com/AppGalleryConnect/pgme-demos/assets/20596310/93fd873b-f5e5-47d8-b7bf-0998d5d07c06">

# 配置多媒体引擎参数
如下图所示，需要将agcAppId、agcClientId、agcClientSecret、agcApiKey等参数添加到引号中，上述4个参数均可以从[AppGallery Connect]([https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/](https://github.com/AppGalleryConnect/pgme-demos/wiki/_new#/))中进行获取  
<img width="416" alt="image" src="https://github.com/AppGalleryConnect/pgme-demos/assets/20596310/3593c632-c27d-4dc1-91f0-c81aebec1dac">

其中agcAppId、agcClientId、agcClientSecret、agcApiKey可以从如下获取  
<img width="416" alt="image" src="https://github.com/AppGalleryConnect/pgme-demos/assets/20596310/ca2dbc18-375d-4669-9037-4271292c641b">


# 启动demo  
<img width="399" alt="image" src="https://github.com/AppGalleryConnect/pgme-demos/assets/20596310/3f060d2a-8bc3-42d6-8ca5-d5bc83a4c75d">
