**Webpack** `Tree Shaking`
1. 保证代码是es module, @babel/preset-env的modules设置为false（防止webpack把代码编译成CommonJS规范）
2. 将webpack的optimization.usedExports设置为true, production环境默认设置为true（webpack编译时在代码里打上“unused harmony export ***”标记）
3. webpack将代码压缩的时候（mode为"production"自动压缩）会把标记为“unused harmony export ***”的代码删除
