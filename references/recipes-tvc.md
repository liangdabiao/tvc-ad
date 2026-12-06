# 运行时代码配方 · Recipes（TVC）

**本 skill 不带成品脚本。** 代码在运行时按当前这条 TVC 现写现用——下面是实战验证过的模板，照抄结构、按本条适配（镜数、参考图、文案、路径都因条而异）。

## 通用纪律

- 参数一律 Python 写文件或 `subprocess` 列表传参；**禁止 bash 管道传中文/URL/任务 ID**（Windows CRLF 会静默丢参数）。
- 每个任务 ID 与产物 URL 立即落盘（`task-<id>.json`、`urls.json` 缓存），中断后免费找回已付款任务。
- 下载带重试（IncompleteRead 是常态）；上传失败重试 3 次仍失败就停下反馈用户。
- 提交前自查（见文末清单）。

## ① 关键帧生成（gpt-image-2.6-flare，≈15 积分/张）

```python
# 每张关键帧一次任务；要点：
#   - prompt = 风格定位句(逐字) + 该拍画面(景别/焦段/运镜落位) ；无负面清单
#   - 参考图取舍：风格 ref + 产品 ref 必挂；有人物的镜加人物定妆链（合计 ≤3）
#   - 产品 ref 用 apiz upload 的公网 URL，存 urls.json 复用
import json, subprocess, time, io, urllib.request
from pathlib import Path
from PIL import Image

BASE = Path(__file__).parent
cfg = json.loads((BASE / "tvc.json").read_text(encoding="utf-8"))
urls = json.loads((BASE / "urls.json").read_text(encoding="utf-8"))

def run(args, timeout):
    return subprocess.run(args, capture_output=True, text=True, encoding="utf-8",
                          errors="replace", timeout=timeout)

def jout(s):
    return json.loads(s[s.index("{"):])

def tasks_get(tid):
    return jout(run(["apiz", "tasks", "get", tid], 60).stdout)

def find_image_url(d):
    res = d.get("result", {})
    imgs = res.get("images") or res.get("image_urls")
    if isinstance(imgs, list) and imgs:
        return imgs[0] if isinstance(imgs[0], str) else imgs[0].get("url")
    return None

def fetch(url, dst, tries=3):
    for i in range(tries):
        try:
            data = urllib.request.urlopen(url, timeout=120).read()
            Image.open(io.BytesIO(data)).verify()
            Path(dst).write_bytes(data)
            return True
        except Exception as e:
            print("下载失败", i + 1, e); time.sleep(3)
    return False

for kf in cfg["keyframes"]:
    prompt = cfg["style"]["style_cn"] + " " + kf["scene"]
    refs = [urls[c] for c in kf["refs"]]          # ["style-ref.png","product.png", ...]
    params = {"prompt": prompt, "quality": "low", "aspect_ratio": cfg["style"]["ratio"],
              "size": "1K", "reference_image_urls": refs}
    r = run(["apiz", "generate", "kf-" + kf["id"], "--model", "apiz/gpt-image-2.6-flare",
             "--params", json.dumps(params, ensure_ascii=False)], 300)
    (BASE / ("task-" + kf["id"] + ".json")).write_text(r.stdout, encoding="utf-8")
    tid = jout(r.stdout)["task_id"]
    while True:
        d = tasks_get(tid)
        if d.get("status") in ("completed", "failed"):
            break
        time.sleep(10)
    if d.get("status") == "completed":
        u = find_image_url(d)
        fetch(u, BASE / ("kf-" + kf["id"] + ".png"))
        urls["img-" + kf["id"]] = u
        (BASE / "urls.json").write_text(json.dumps(urls, ensure_ascii=False, indent=1), encoding="utf-8")
```

## ② R2V 一条成片（minimax/h3，15s ≈187 积分）

```python
# content = 5 张关键帧（role=reference_image，顺序即 @ImageN）+ 1 条中文文学化时间轴
STYLE = cfg["style"]["style_cn"]
spans = ["0-3s", "3-6s", "6-9s", "9-12s", "12-15s"]
acts = [s["action"] for s in cfg["r2v"]["shots"]]
lines = [STYLE, ""] + [f"{sp}: {act} @Image{i}" for i, (sp, act) in enumerate(zip(spans, acts), 1)]
text = "\n".join(lines) + "\n\n音效：" + cfg["r2v"]["soundscape"] + "\n配乐：" + cfg["r2v"]["music"]

img_urls = [urls["img-kf-0" + str(i)] for i in range(1, 6)]
params = {"content": [{"type": "image_url", "image_url": {"url": u}, "role": "reference_image"}
                      for u in img_urls] + [{"type": "text", "text": text}],
          "resolution": "480p", "duration": 15, "ratio": "16:9"}   # TVC 用 16:9（横版）；按产品可改 3:4
r = run(["apiz", "generate", "r2v-" + cfg["slug"], "--model", "minimax/h3",
         "--params", json.dumps(params, ensure_ascii=False)], 300)
(BASE / "task-r2v.json").write_text(r.stdout, encoding="utf-8")
tid = jout(r.stdout)["task_id"]
```

## ③ 轮询与下载（结果在 result.video_url）

```python
while True:
    d = tasks_get(tid)
    if d.get("status") in ("completed", "failed"):
        break
    time.sleep(15)
url = d["result"]["video_url"]
(BASE / "成片-480p.mp4").write_bytes(urllib.request.urlopen(url, timeout=300).read())
```

## ④ 后期贴字 / 升档 / GIF（ffmpeg，按用户要求做）

```bash
# 落版贴 Slogan/品牌名（末段 12-15s 处淡入；字体文件路径按本机改）
ffmpeg -y -i 成片-480p.mp4 -vf "drawtext=text='品牌名':fontfile='C\\:/Windows/Fonts/msyh.ttc':\
fontsize=48:fontcolor=white:borderw=2:x=(w-text_w)/2:y=h*0.8:enable='between(t,12.5,15)'" 成片-贴字.mp4

# 升档重渲：同 params 改 resolution 后重提任务（另行报批），再替换
# GIF 小样（palette 两遍法）
ffmpeg -y -i 成片-480p.mp4 -vf "fps=12,scale=480:-2:flags=lanczos,split[s0][s1];[s0]palettegen[p];[s1][p]paletteuse" tvc.gif
```

## ⑤ 提交前自查清单（每条视频任务）

- [ ] `@ImageN` 逐段齐全（1-5），无 `@参考图N` 残留
- [ ] 图片 URL 数 = 镜数（5），顺序 = 时间轴顺序，产品参考挂在每张关键帧上
- [ ] duration = 15（各镜 3s），分辨率 480p（小样档），比例与关键帧一致
- [ ] 无负面词；风格句正面描述；单镜单动作；镜头间物理状态连贯
- [ ] Slogan 未捏造（没给就纯光影落版）；提示词里不写具体品牌文字
- [ ] 文学化：每段有材质/光影/感官细节，不是动作清单；总长 ≤800 字
