# 常见问题FAQ

### Q：运行生成很小的空MP4文件？
A：大概率Python脚本缩进错乱。执行语法校验：
```bash
python3 -m py_compile 脚本名.py
```
终端无输出代表语法正常。PhaseMeter历史问题就是缩进错位，会只输出空视频。
 
### Q：GenerateAll提示找不到脚本文件？
 
A：旧版本配置内 **physics** / **waterfall** / **waterfall3d** 属于预留占位，仓库无对应实现脚本，已经从配置删除。扬声器模拟使用模式 **speaker** 。
 
### Q：WMPVisualizer运行报错 **import cv2** ？
 
A：该特效依赖 **opencv‑python** ，Termux默认没有预装。
```bash
pip install opencv‑python
```
### Q：Termux渲染速度很慢？
 
- 降低分辨率：**--width 480 --height 854**
​
- 降低帧率：**--fps 24**
​
- 部分脚本调小分析窗口大小
 
### Q：PhaseMeter看不到外层轮廓线？
 
检查轮廓相关代码是否处在每一帧循环内部；缩进跑到循环外就不会绘制轮廓。
 
### Q：**GenerateAll --modes all** 是什么？
 
自动遍历全部仓库存在的可视化脚本，批量一次性输出所有效果视频。
 
### Q：克隆仓库运行报错找不到PhaseMeter.py？
 
确认已经拉取最新代码，该脚本需要同步提交到远端仓库。