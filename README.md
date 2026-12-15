# NumPy OpenCLIP 双向检索

深圳大学 Python 程序设计 Final Project。补全课程提供的 OpenCLIP ViT-B-32 框架，使用 NumPy 执行图像和文本 Transformer 推理。两个编码器各输出一个 512 维单位向量，使用余弦相似度在候选库中检索图片或图注。项目使用课程提供的微调权重。

## 文件结构

| 文件 | 用途 |
| --- | --- |
| `image_encoder.py` | 图像切块、图像编码器和两个编码器共用的 Transformer 模块 |
| `text_encoder.py` | 词嵌入、因果注意力、EOT 位置读取与向量投影 |
| `preprocess_image.py`、`preprocess_text.py` | 图片预处理、BPE 分词与补齐 |
| `clip.py` | 读取权重、计算相似度、排序及双向对比损失 |
| `test.py` | 双向检索命令、交互模式及数值校验 |
| `demo_data/` | 课程的十组图文候选、测试用例、图片和教师 FP32 参考值 |
| `requirements.txt` | 实测的 Python 依赖版本 |

## 复现

实测环境为 Windows、Python 3.14.7、NumPy 2.5.5 和 Pillow 12.3.0。以下命令在 `test.py` 所在目录运行。

1. 从畅课下载本次 Final Project 原始课程压缩包。只需取出其中的 `Python_Final_Project/openclip.npz`，放在本仓库根目录，与 `test.py` 同级。这是课程权重和 BPE 词表，约 585 MiB。SHA-256 为 `462e438871d75a33e1d98ad7c02101d1e6b31476214167fc79747f4030a964bd`。
2. 安装依赖并运行校验。

```powershell
python -m pip install -r requirements.txt
python test.py --check
```

3. 运行两个方向的查询。候选库由课程提供，默认包含十组图文。

```powershell
python test.py --text "Naomi Watts talks about art and tattoos"
python test.py --image "demo_data/images/n24_01dd13ff-83c5-58ce-a321-018c6ae986e5.jpg"
```

第一条应返回 Naomi Watts 对应的图片路径。第二条返回课程图注和新闻标题，可用 `--output results` 同时导出图片、文字和带分数的 JSON。输入 `python test.py --interactive` 可连续查询，输入 `q` 退出。

## 结果与验证范围

本地验证了 BPE token 与参考值逐元素一致。十张图片与十段文本的嵌入均通过教师参考校验，容差为 `rtol=5e-4, atol=5e-5`。两方向各五个预选用例均命中 Top-1。对比损失约为 `1.29226e-05`。这些数字只覆盖课程提供的十个候选与示例。课程框架中的 `--full-gallery` 入口还依赖完整课程开发目录的外部数据和教师向量，本仓库复现的是默认小库模式。图注与图片的来源随 `demo_data/cases.json` 保留。

