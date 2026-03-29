# Bilibili Raindrop 收藏标记

这是一个油猴脚本，用于在 bilibili 收藏夹页面标记已收藏到 Raindrop 的视频，效果如下：

![](assets/2026-03-29-16-42-51-image.png)

## 背景

我有个习惯——看视频看到有触动的视频的时候，会收藏到收藏夹，这样隔一段时间回顾，会发现这些收藏的视频记录了什么占据了我的注意力，我有机会 Review 自己曾经对什么话题产生过兴趣

其中一些值得反复看或者记一些想法的视频我会保存到 Raindrop，写点感想

这个油猴脚本可以让我直观看到什么视频已经保存到 Raindrop 了，相当于让这个习惯更加便利了

## 使用步骤

### 1. 配置 Token

1. 点击油猴图标 → 管理面板
2. 找到 "Bilibili Raindrop 收藏标记" 脚本
3. 点击脚本名称右侧的"编辑"按钮
4. 找到第 23 行的配置区域：
   
   ```javascript
   const RAINDROP_TOKEN = '';  // ← 请在这里填入你的 token
   ```
5. 将你的 token 填入单引号中：
   
   ```javascript
   const RAINDROP_TOKEN = 'your_token_here';
   ```
6. 保存脚本（Ctrl+S 或 Cmd+S）
7. 刷新 bilibili 页面

### 2. 使用方法

1. 打开你的 bilibili 收藏夹页面：
   
   - `https://space.bilibili.com/你的ID/favlist`
   - 或 `https://www.bilibili.com/medialist/`

2. 脚本会自动运行，已收藏到 Raindrop 的视频右上角会显示蓝色对勾

## 工作原理

1. 脚本通过 Raindrop API 获取你所有包含 bilibili.com 的收藏
2. 支持分页获取，每页 50 条，自动获取所有页面的数据
3. 提取每个收藏中的 BV 号（bilibili 视频唯一标识）
4. 在页面上查找所有视频卡片
5. 对比 BV 号，为匹配的视频添加蓝色对勾标记
6. 使用 MutationObserver 监听页面变化，自动标记动态加载的内容
