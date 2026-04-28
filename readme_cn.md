# Game Service Kit（ArKTS）

## 简介

本示例集成了Game Service Kit，实现了一个简单的游戏登录功能，供您参考使用。

## 预览图
![](./image/image_cn.png)

## 工程目录
```
├─entry/src/main/ets	         
│  ├─entryability  
│  │  └─EntryAbility.ets	   // 程序入口类     
│  └─pages     
│      └─Index.ets		   // 主界面               	
│          ├─build()                //页面布局          
│          ├─init()                 //初始化接口         
│          ├─on()                   //注册事件监听接口         
│          ├─unionLogin()           //联合登录接口        
│          ├─verifyLocalPlayer()   //合规校验接口         
│          └─savePlayerRole()      //玩家角色信息提交接口        
└──entry/src/main/resources	  // 资源文件目录     
```

## 使用说明
1. 使用DevEco Studio打开工程目录。
2. 替换AppScope中app.json5文件中的bundleName。
3. 在build-profile.json5的signingConfigs中配置签名信息，并在AppGallery Connect中配置签名证书指纹。
4. 替换entry/src/main/module.json5文件中的client_id和app_id。
5. 在HarmonyOS设备上运行示例代码。

## 相关权限
该Sample应用在调用游戏初始化、联合登录等接口需要访问网络，已在module.json5文件中添加网络权限"ohos.permission.INTERNET"。

## 约束与限制
1. 本示例仅支持标准系统上运行，支持设备：华为手机、平板、2in1、TV。
2. HarmonyOS系统：HarmonyOS 5.0.5 Release及以上。
3. DevEco Studio版本：DevEco Studio 6.1.0 Release及以上。
4. HarmonyOS SDK版本：HarmonyOS 6.1.0 Release SDK及以上。