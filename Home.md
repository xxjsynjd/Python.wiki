Welcome to the Python wiki!
# Python 音频可视化工具集

一套基于Python+FFmpeg，将音频渲染为可视化视频的脚本集合，支持多种音频仪表与频谱效果，兼容 Termux / Linux。

## 📋环境依赖
- Python 3.10+
- ffmpeg、ffprobe
- python库：`numpy`、`pillow`
> 部分模式额外需要 opencv‑python

### Termux安装依赖
```bash
pkg install ffmpeg python
pip install numpy pillow
```
# 🚀快速开始
```bash
# 克隆仓库
git clone https://github.com/xxjsynjd/Python.git
cd Python

# GenerateAll 一键渲染全部可用模式
python3 GenerateAll.py input.mp3 --modes all

# 单独运行相位表 PhaseMeter
python3 PhaseMeter.py input.mp3 -o output_phase.mp4
```
# ✨全部可用模式
| 模式名称 |	脚本文件 |	说明 |
| --- | --- | --- |
| spectrum3d |	Spectrum3DAudacious.py |	3D立体频谱 |
| spectrum2d |	Spectrum_2d.py |	二维频谱 |
| loud |	LoudMeter.py |	响度表 |
| thrust | 	ThrustMeter.py |	冲击力仪表 |
| vibration |	VibrationMeter.py |	振动仪表 |
| noisegate |	NoiseGateMeter.py |	噪声门仪表 |
| phase |	PhaseMeter.py |	立体声相位表(Vectorscope/Goniometer) |
| scope |	Oscilloscope.py |	时域波形示波器(峰谷标记/余晖拖尾) |
| timeline |	TimelineRoll.py |	时间轴滚动 |
| pitch |	PitchMeter.py |	音高检测仪表 |
| lyrics |	LyricsDisplayAI.py |	AI歌词显示 |
| progress |	ProgressBar.py |	播放进度条 |
| speaker |	SpeakerMeter.py |	扬声器振膜物理模拟 |
| status |	StatusBarOverlay.py |	状态栏插件(混音版) |
| TitleLineBar |	TitleLineBar.py |	播放器标题栏(含版本号) |
| wmp |	WMPVisualizer.py |	WMP粒子特效 |
| vu |	VU_Meter.py |	VU电平表 |

## 补充文档提示
> ⚠️历史占位说明：
> - 旧配置中的 `physics`(SpeakerPhysics)：功能等价于 `speaker`（SpeakerMeter.py扬声器振膜模拟），已移除占位条目。
> - `waterfall`、`waterfall3d`：暂无对应实现脚本，目前仓库没有2D/3D瀑布频谱效果。

## 相关页面
- [使用定位与公告](使用定位与公告)
- [各个可视化模式详细参数](支持的可视化模式列表)
- [PhaseMeter相位表详解](Phase-Meter相位表工具)
- [常见问题FAQ](常见问题FAQ)

GenerateAll参数参考
```bash
python3 GenerateAll.py --help
```
-  **--modes all** 渲染全部可用模式
-  **--modes phase,vu,speaker** 指定部分模式，逗号分隔不要空格