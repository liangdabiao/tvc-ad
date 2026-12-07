# 运行时代码配方 · Recipes（TVC）

**本 skill 不带成品脚本。** 代码在运行时按当前这条 TVC 现写现用——下面是实战验证过的模板，照抄结构、按本条适配。

## 通用纪律

- 参数一律 Python 写文件或 `subprocess` 列表传参；**禁止 bash 管道传中文/URL/任务 ID**（Windows CRLF 会静默丢参数）。
- 每个任务 ID 与产物 URL 立即落盘（`task-<id>.json`、`urls.json` 缓存），中断后免费找回已付款任务。
- 下载带重试（IncompleteRead 是常态）；上传失败重试 3 次仍失败就停下反馈用户。
- 轮询用 `apiz tasks get`（`tasks wait` 404）；视频结果 `result.video_url`，图片 `result.images`。

## ① 产品多视图资产（先于一切关键帧，15 积分）

```python
# 有参考图（默认路径）：引用"图中商品"，不描述外观
prompt = ("参考图片，为这个产品生成多视图。纯白影棚背景，统一左侧主光+右侧轮廓光。"
          "包含：3/4 角度全身、正面、侧面，以及 2-3 处关键细节微距特写。"
          "保持所有视角的光影方向和色温一致。")
params = {"prompt": prompt, "quality": "low", "aspect_ratio": "1:1", "size": "1K",
          "reference_image_urls": [PRODUCT_URL]}
# 无参考图（概念产品例外）：文字精确描述外观+多视图，纯文生图
```

## ② 关键帧逐镜生成（≈15 积分/张，逐张独立任务保分辨率，不使用多宫格拼图）

每镜 prompt = 该镜独立提示词（六层结构，[景别·视角] 开头，见 tvc-sop.md ⑤）；
商品类镜头挂产品参考，人物镜头加出镜者标准描述或链第一张人物定妆图。

```python
for shot in cfg["shots"]:
    refs = [urls[c] for c in shot["refs"]]          # ["multiview.png", ...]
    params = {"prompt": shot["kf_prompt"], "quality": "low",
              "aspect_ratio": cfg["style"]["ratio"], "size": "1K",
              "reference_image_urls": refs}
    r = run(["apiz", "generate", "kf-" + shot["id"], "--model", "apiz/gpt-image-2.6-flare",
             "--params", json.dumps(params, ensure_ascii=False)], 300)
    # 落盘任务号 → 轮询 → 下载 → urls.json 记录
```

## ③ R2V 一条成片（minimax/h3，15s ≈187 积分）

```python
# content = 关键帧（role=reference_image，顺序即 @ImageN）+ 时间轴文本
# 时间轴 v3：风格声明 + 素材职责声明 + 产品锁 + 任务分段五环事件链（见 h3-prompt.md）
text = "\n".join([cfg["style_decl"], cfg["ref_duties"], cfg["product_lock"], ""]
                 + [f"{s['span']}：{s['action']} @Image{i}" for i, s in enumerate(cfg["timeline"], 1)]
                 + ["", "音效：" + cfg["soundscape"], "配乐：" + cfg["music"]])

params = {"content": [{"type": "image_url", "image_url": {"url": u}, "role": "reference_image"}
                      for u in img_urls] + [{"type": "text", "text": text}],
          "resolution": "480p", "duration": 15, "ratio": "16:9"}
r = run(["apiz", "generate", "r2v-" + cfg["slug"], "--model", "minimax/h3",
         "--params", json.dumps(params, ensure_ascii=False)], 300)
```

## ④ 轮询与下载

```python
while True:
    d = tasks_get(tid)
    if d.get("status") in ("completed", "failed"):
        break
    time.sleep(15)
data = urllib.request.urlopen(d["result"]["video_url"], timeout=300).read()  # 外层再包 3 次重试
(BASE / "成片-480p.mp4").write_bytes(data)
```

## ⑤ 后期贴字 / 升档 / GIF（ffmpeg，按用户要求做）

```bash
# 落版贴品牌字（末段淡入；字体路径按本机改）
ffmpeg -y -i 成片-480p.mp4 -vf "drawtext=text='品牌名':fontfile='C\\:/Windows/Fonts/msyh.ttc':\
fontsize=48:fontcolor=white:borderw=2:x=(w-text_w)/2:y=h*0.8:enable='between(t,12.5,15)'" 成片-贴字.mp4
```

## ⑥ 提交前自查清单（每条视频任务）

- [ ] `@ImageN` 逐段齐全且与图片顺序一致，无 `@参考图N` 残留
- [ ] 素材职责声明逐张写明负责/不负责维度
- [ ] 产品锁正向句在位；**商品外观词在时间轴中零出现**
- [ ] 时间段之和 = 总时长；0-3s 是钩子（第一帧在事件中），非空镜铺垫
- [ ] 每段五环事件链完整；关键动作有完成态或写明下一镜继承
- [ ] 每段至少一项新东西（信息/证据/景别/阶段/声音）；钩子动作未在中段重现
- [ ] 无负面清单；无空词（高级/震撼/8K）；无比喻；总长 ≤500 字
- [ ] 480p 小样档；比例与关键帧一致
