### 一、前置条件

**浏览器语言设置为日语**
<img width="3028" height="750" alt="image" src="https://github.com/user-attachments/assets/e741addb-79ad-42d4-9611-6a115ee51954" />

### 二、使用日本IP注册账号和购买视频

任意IP都可以，机房日本IP也可以，机房IP也可以
注册邮箱随意，不需要gmail邮箱，任意后缀邮箱都可以，新的邮箱还能领取500日元的优惠券

### 三、浏览器插件
有两个：
- 猫抓：嗅探视频地址
- widevine-l3-decrypt：解密用的

<img width="322" height="370" alt="image" src="https://github.com/user-attachments/assets/fdf9a0fc-d83b-4ac6-812d-f9ce5399af83" />


### 四、下载配置

下载链接：代理切换到台湾Hinet家宽，然后就可以播放了，然后，使用猫抓嗅探到mbd的下载链接
解密密钥：视频开始播放后，点开widevine-l3-decrypt插件会有一串密钥，复制过来
代理地址：使用台湾Hinet家宽，可以使用NAT机器，大概10-20块钱一月。

对了，那个自动下载最佳轨道也勾选上

<img width="3028" height="750" alt="image" src="https://github.com/user-attachments/assets/d186974c-f720-4328-bdcd-6a2d7a195542" />

### 五、ffmpeg压缩视频
这里用CPU压制的，转成H265，一般压制完成后的视频在2G~4G之间，比源视频小很多
```
"""
x265_encoder.py — 批量 H.265 视频转码工具
依赖：Python 3.8+，系统已安装 ffmpeg（在 PATH 中）
用法：python x265_encoder.py
"""

import tkinter as tk
from tkinter import ttk, filedialog, messagebox
import subprocess
import threading
import os
import re
import json
import time
from pathlib import Path

# ffmpeg 工具的绝对路径（PyCharm 等 IDE 环境可能读不到系统 PATH）
FFMPEG_BIN = r"D:\Program Files (x86)\ffmpeg"
FFMPEG_CMD = str(Path(FFMPEG_BIN) / "ffmpeg.exe")
FFPROBE_CMD = str(Path(FFMPEG_BIN) / "ffprobe.exe")
from pathlib import Path
from dataclasses import dataclass, field
from typing import List, Optional
from queue import Queue, Empty


# ─────────────────────────── 数据模型 ──────────────────────────────

@dataclass
class VideoTask:
    input_path: str
    output_path: str = ""
    duration_sec: float = 0.0       # 原视频总时长（秒）
    input_size: int = 0             # 原文件大小（字节）
    output_size: int = 0            # 最终输出文件大小
    progress: float = 0.0           # 0.0 ~ 1.0
    current_time: float = 0.0       # 已处理到的时间点（秒）
    estimated_size: int = 0         # 实时估算输出大小
    status: str = "等待中"           # 等待中 / 处理中 / 完成 / 错误
    error_msg: str = ""
    speed: str = ""                 # 转码速度，如 "1.2x"
    eta: str = ""                   # 预计剩余时间


# ─────────────────────────── ffprobe 工具 ──────────────────────────

def probe_video(path: str) -> tuple[float, int]:
    """返回 (时长秒, 文件字节数)，失败时返回 (0, 0)"""
    size = os.path.getsize(path) if os.path.exists(path) else 0
    try:
        cmd = [
            FFPROBE_CMD, "-v", "quiet",
            "-print_format", "json",
            "-show_format",
            path
        ]
        result = subprocess.run(
            cmd, capture_output=True, text=True, timeout=15,
            creationflags=subprocess.CREATE_NO_WINDOW if os.name == "nt" else 0
        )
        data = json.loads(result.stdout)
        duration = float(data.get("format", {}).get("duration", 0))
        return duration, size
    except Exception:
        return 0.0, size


def fmt_duration(seconds: float) -> str:
    if seconds <= 0:
        return "--:--"
    h = int(seconds // 3600)
    m = int((seconds % 3600) // 60)
    s = int(seconds % 60)
    if h > 0:
        return f"{h:02d}:{m:02d}:{s:02d}"
    return f"{m:02d}:{s:02d}"


def fmt_size(bytes_val: int) -> str:
    if bytes_val <= 0:
        return "—"
    for unit in ("B", "KB", "MB", "GB"):
        if bytes_val < 1024:
            return f"{bytes_val:.1f} {unit}"
        bytes_val /= 1024
    return f"{bytes_val:.1f} TB"


def fmt_eta(seconds: float) -> str:
    if seconds <= 0:
        return "—"
    h = int(seconds // 3600)
    m = int((seconds % 3600) // 60)
    s = int(seconds % 60)
    if h > 0:
        return f"{h}h {m:02d}m"
    if m > 0:
        return f"{m}m {s:02d}s"
    return f"{s}s"


# ─────────────────────────── 转码命令构造 ─────────────────────────

def build_ffmpeg_cmd(task: VideoTask) -> List[str]:
    return [
        FFMPEG_CMD, "-hide_banner", "-nostdin",
        "-i", task.input_path,
        "-map", "0:v:0",
        "-c:v", "libx265",
        "-preset", "medium",
        "-crf", "25",
        "-x265-params",
        "colorprim=bt709:transfer=bt709:colormatrix=bt709:range=limited",
        "-map", "0:a:0?",
        "-c:a", "copy",
        "-map", "0:s?",
        "-c:s", "copy",
        "-map_metadata", "0",
        "-movflags", "+faststart",
        "-progress", "pipe:1",   # 进度输出到 stdout
        "-nostats",
        "-y",
        task.output_path,
    ]


# ─────────────────────────── 主界面 ────────────────────────────────

class App(tk.Tk):
    COL_WIDTHS = {
        "#":       40,
        "文件名":  260,
        "时长":     80,
        "原大小":   90,
        "进度":    110,
        "速度":     70,
        "预估大小": 90,
        "最终大小": 90,
        "状态":     80,
        "剩余时间": 90,
    }
    COLUMNS = list(COL_WIDTHS.keys())

    def __init__(self):
        super().__init__()
        self.title("x265 批量转码工具")
        self.geometry("1100x600")
        self.minsize(900, 480)
        self.configure(bg="#1e1e1e")

        self.tasks: List[VideoTask] = []
        self.running = False
        self.stop_flag = threading.Event()
        self.current_proc: Optional[subprocess.Popen] = None
        self.msg_queue: Queue = Queue()

        self._build_ui()
        self._poll_queue()

    # ── UI 构建 ────────────────────────────────────────────────────

    def _build_ui(self):
        style = ttk.Style(self)
        style.theme_use("clam")
        style.configure("Treeview",
                        background="#2d2d2d",
                        foreground="#e0e0e0",
                        rowheight=28,
                        fieldbackground="#2d2d2d",
                        font=("Segoe UI", 9))
        style.configure("Treeview.Heading",
                        background="#3c3c3c",
                        foreground="#ffffff",
                        font=("Segoe UI", 9, "bold"))
        style.map("Treeview", background=[("selected", "#0078d4")])
        style.configure("TProgressbar",
                        troughcolor="#3c3c3c",
                        background="#0078d4",
                        thickness=8)
        style.configure("TButton",
                        background="#0078d4",
                        foreground="white",
                        font=("Segoe UI", 10),
                        padding=(12, 6))
        style.map("TButton",
                  background=[("active", "#005a9e"), ("disabled", "#555555")],
                  foreground=[("disabled", "#aaaaaa")])
        style.configure("Danger.TButton",
                        background="#c42b1c",
                        foreground="white",
                        font=("Segoe UI", 10),
                        padding=(12, 6))
        style.map("Danger.TButton",
                  background=[("active", "#8b1a12")])

        # 顶部工具栏
        toolbar = tk.Frame(self, bg="#2d2d2d", pady=8)
        toolbar.pack(fill="x", padx=10, pady=(10, 0))

        ttk.Button(toolbar, text="＋ 添加文件",
                   command=self._add_files).pack(side="left", padx=4)
        ttk.Button(toolbar, text="✕ 移除选中",
                   command=self._remove_selected).pack(side="left", padx=4)
        ttk.Button(toolbar, text="清空列表",
                   command=self._clear_all).pack(side="left", padx=4)

        # 输出目录选择
        tk.Label(toolbar, text="  输出目录：",
                 bg="#2d2d2d", fg="#cccccc",
                 font=("Segoe UI", 9)).pack(side="left")
        self.out_dir_var = tk.StringVar(value="（与源文件同目录）")
        tk.Entry(toolbar, textvariable=self.out_dir_var,
                 width=28, bg="#3c3c3c", fg="#e0e0e0",
                 insertbackground="white", relief="flat",
                 font=("Segoe UI", 9)).pack(side="left", padx=2)
        ttk.Button(toolbar, text="浏览",
                   command=self._pick_out_dir).pack(side="left", padx=2)

        self.btn_start = ttk.Button(toolbar, text="▶  开始转码",
                                    command=self._start)
        self.btn_start.pack(side="right", padx=4)
        self.btn_stop = ttk.Button(toolbar, text="⏹  停止",
                                   command=self._stop,
                                   style="Danger.TButton")
        self.btn_stop.pack(side="right", padx=4)
        self.btn_stop.state(["disabled"])

        # 文件列表
        list_frame = tk.Frame(self, bg="#1e1e1e")
        list_frame.pack(fill="both", expand=True, padx=10, pady=8)

        vsb = ttk.Scrollbar(list_frame, orient="vertical")
        hsb = ttk.Scrollbar(list_frame, orient="horizontal")

        self.tree = ttk.Treeview(
            list_frame,
            columns=self.COLUMNS,
            show="headings",
            yscrollcommand=vsb.set,
            xscrollcommand=hsb.set,
            selectmode="extended"
        )
        vsb.config(command=self.tree.yview)
        hsb.config(command=self.tree.xview)

        for col in self.COLUMNS:
            self.tree.heading(col, text=col)
            self.tree.column(col, width=self.COL_WIDTHS[col],
                             minwidth=30, anchor="center")
        self.tree.column("文件名", anchor="w")

        vsb.pack(side="right", fill="y")
        hsb.pack(side="bottom", fill="x")
        self.tree.pack(fill="both", expand=True)

        # 拖拽提示覆盖（有文件后消失）
        self.hint_label = tk.Label(
            list_frame,
            text="将视频文件拖拽到此处，或点击「添加文件」",
            bg="#2d2d2d", fg="#888888",
            font=("Segoe UI", 12)
        )
        self.hint_label.place(relx=0.5, rely=0.5, anchor="center")

        # 底部状态栏
        status_bar = tk.Frame(self, bg="#007acc", height=28)
        status_bar.pack(fill="x", side="bottom")
        self.status_var = tk.StringVar(value="就绪")
        tk.Label(status_bar, textvariable=self.status_var,
                 bg="#007acc", fg="white",
                 font=("Segoe UI", 9),
                 padx=12).pack(side="left", fill="y")

        self.overall_var = tk.StringVar(value="")
        tk.Label(status_bar, textvariable=self.overall_var,
                 bg="#007acc", fg="white",
                 font=("Segoe UI", 9),
                 padx=12).pack(side="right", fill="y")

        # 绑定拖拽（Windows）
        try:
            self.tree.drop_target_register("DND_Files")  # type: ignore
            self.tree.dnd_bind("<<Drop>>", self._on_drop)  # type: ignore
        except Exception:
            pass

    # ── 文件操作 ───────────────────────────────────────────────────

    def _add_files(self):
        paths = filedialog.askopenfilenames(
            title="选择视频文件",
            filetypes=[
                ("视频文件", "*.mp4 *.mkv *.mov *.avi *.ts *.m2ts *.wmv *.flv *.webm"),
                ("所有文件", "*.*"),
            ]
        )
        for p in paths:
            self._enqueue_file(p)

    def _on_drop(self, event):
        paths = self.tk.splitlist(event.data)
        for p in paths:
            if os.path.isfile(p):
                self._enqueue_file(p)

    def _enqueue_file(self, path: str):
        # 避免重复
        for t in self.tasks:
            if t.input_path == path:
                return
        task = VideoTask(input_path=path)
        self.tasks.append(task)
        self._refresh_row(task)
        self.hint_label.place_forget()
        # 异步读取文件信息
        threading.Thread(target=self._probe_task, args=(task,),
                         daemon=True).start()

    def _probe_task(self, task: VideoTask):
        dur, size = probe_video(task.input_path)
        task.duration_sec = dur
        task.input_size = size
        self.msg_queue.put(("refresh", task))

    def _remove_selected(self):
        if self.running:
            return
        for iid in self.tree.selection():
            idx = int(self.tree.item(iid, "values")[0]) - 1
            if 0 <= idx < len(self.tasks):
                self.tasks[idx] = None  # type: ignore
            self.tree.delete(iid)
        self.tasks = [t for t in self.tasks if t is not None]
        self._renumber_all()
        if not self.tasks:
            self.hint_label.place(relx=0.5, rely=0.5, anchor="center")

    def _clear_all(self):
        if self.running:
            return
        self.tasks.clear()
        for iid in self.tree.get_children():
            self.tree.delete(iid)
        self.hint_label.place(relx=0.5, rely=0.5, anchor="center")

    def _pick_out_dir(self):
        d = filedialog.askdirectory(title="选择输出目录")
        if d:
            self.out_dir_var.set(d)

    # ── Treeview 刷新 ──────────────────────────────────────────────

    def _row_values(self, task: VideoTask, idx: int):
        progress_text = f"{task.progress*100:.1f}%" if task.progress > 0 else "—"
        return (
            idx + 1,
            Path(task.input_path).name,
            fmt_duration(task.duration_sec),
            fmt_size(task.input_size),
            progress_text,
            task.speed or "—",
            fmt_size(task.estimated_size) if task.estimated_size > 0 else "—",
            fmt_size(task.output_size) if task.output_size > 0 else "—",
            task.status,
            task.eta or "—",
        )

    def _refresh_row(self, task: VideoTask):
        idx = self.tasks.index(task)
        iid = str(id(task))
        vals = self._row_values(task, idx)
        if self.tree.exists(iid):
            self.tree.item(iid, values=vals)
        else:
            self.tree.insert("", "end", iid=iid, values=vals)
        # 状态颜色
        tag = {"完成": "done", "错误": "err", "处理中": "active"}.get(task.status, "")
        if tag:
            self.tree.tag_configure("done", foreground="#4ec94e")
            self.tree.tag_configure("err",  foreground="#f47174")
            self.tree.tag_configure("active", foreground="#58c8ff")
            self.tree.item(iid, tags=(tag,))

    def _renumber_all(self):
        for i, task in enumerate(self.tasks):
            iid = str(id(task))
            if self.tree.exists(iid):
                vals = list(self.tree.item(iid, "values"))
                vals[0] = i + 1
                self.tree.item(iid, values=vals)

    # ── 转码逻辑 ───────────────────────────────────────────────────

    def _get_output_path(self, task: VideoTask) -> str:
        out_dir_str = self.out_dir_var.get().strip()
        src = Path(task.input_path)
        if out_dir_str and out_dir_str != "（与源文件同目录）":
            out_dir = Path(out_dir_str)
        else:
            out_dir = src.parent
        out_name = src.stem + "_x265.mp4"
        return str(out_dir / out_name)

    def _start(self):
        if not self.tasks:
            messagebox.showinfo("提示", "请先添加视频文件！")
            return
        pending = [t for t in self.tasks if t.status in ("等待中", "错误")]
        if not pending:
            messagebox.showinfo("提示", "没有待处理的任务（已全部完成）。")
            return
        self.running = True
        self.stop_flag.clear()
        self.btn_start.state(["disabled"])
        self.btn_stop.state(["!disabled"])
        threading.Thread(target=self._run_all, daemon=True).start()

    def _stop(self):
        self.stop_flag.set()
        if self.current_proc and self.current_proc.poll() is None:
            try:
                self.current_proc.terminate()
            except Exception:
                pass
        self.status_var.set("已停止")

    def _run_all(self):
        tasks_to_run = [t for t in self.tasks if t.status in ("等待中", "错误")]
        total = len(tasks_to_run)
        for i, task in enumerate(tasks_to_run):
            if self.stop_flag.is_set():
                break
            self.msg_queue.put(("status_bar",
                                f"正在处理 {i+1}/{total}：{Path(task.input_path).name}",
                                f"队列进度 {i+1}/{total}"))
            self._run_one(task)
        self.msg_queue.put(("done",))

    def _run_one(self, task: VideoTask):
        task.output_path = self._get_output_path(task)
        task.status = "处理中"
        task.progress = 0.0
        task.estimated_size = 0
        task.speed = ""
        task.eta = ""
        self.msg_queue.put(("refresh", task))

        cmd = build_ffmpeg_cmd(task)
        flags = subprocess.CREATE_NO_WINDOW if os.name == "nt" else 0
        try:
            proc = subprocess.Popen(
                cmd,
                stdout=subprocess.PIPE,
                stderr=subprocess.PIPE,  # 独立管道，不影响 stdout 读取
                text=True,
                bufsize=1,
                creationflags=flags
            )
            self.current_proc = proc
            self._parse_progress(proc, task)
            returncode = proc.wait()
            if self.stop_flag.is_set():
                task.status = "已停止"
            elif returncode == 0:
                task.status = "完成"
                task.progress = 1.0
                if os.path.exists(task.output_path):
                    task.output_size = os.path.getsize(task.output_path)
            else:
                task.status = "错误"
                stderr_out = ""
                try:
                    stderr_out = proc.stderr.read() if proc.stderr else ""
                except Exception as e2:
                    stderr_out = f"<读取失败: {e2}>"
                task.error_msg = f"ffmpeg 返回错误码 {returncode}\n\n{stderr_out[:800] if stderr_out else '无详细错误信息'}"
                # 弹窗直接显示错误内容
                messagebox.showerror("转码失败", task.error_msg)
        except FileNotFoundError as e:
            task.status = "错误"
            task.error_msg = f"找不到 ffmpeg，请确认文件存在：\n{FFMPEG_CMD}"
            messagebox.showerror("转码失败", task.error_msg)
        except Exception as e:
            task.status = "错误"
            task.error_msg = str(e)
            messagebox.showerror("转码失败", task.error_msg)
        finally:
            self.current_proc = None
            task.eta = ""
            task.speed = ""
            self.msg_queue.put(("refresh", task))

    def _parse_progress(self, proc: subprocess.Popen, task: VideoTask):
        """
        解析 ffmpeg -progress pipe:1 的输出（key=value 格式）
        """
        kv: dict = {}
        start_wall = time.time()

        for line in proc.stdout:  # type: ignore
            if self.stop_flag.is_set():
                break
            line = line.strip()
            if "=" not in line:
                continue
            key, _, val = line.partition("=")
            kv[key.strip()] = val.strip()

            if key.strip() == "progress":
                # 每次收到 progress=continue / progress=end 时更新一次
                out_time_us = int(kv.get("out_time_us", 0) or 0)
                current_sec = out_time_us / 1_000_000

                if task.duration_sec > 0:
                    task.progress = min(current_sec / task.duration_sec, 1.0)
                task.current_time = current_sec

                # 速度
                speed_str = kv.get("speed", "")
                if speed_str and speed_str != "N/A":
                    task.speed = speed_str

                # 预估输出大小
                total_size_str = kv.get("total_size", "0") or "0"
                try:
                    written = int(total_size_str)
                except ValueError:
                    written = 0
                if written > 0 and task.progress > 0.01:
                    task.estimated_size = int(written / task.progress)

                # ETA
                elapsed = time.time() - start_wall
                if task.progress > 0.01 and elapsed > 2:
                    remaining = elapsed / task.progress * (1 - task.progress)
                    task.eta = fmt_eta(remaining)

                self.msg_queue.put(("refresh", task))
                kv = {}

    # ── 消息队列轮询（主线程） ─────────────────────────────────────

    def _poll_queue(self):
        try:
            while True:
                msg = self.msg_queue.get_nowait()
                kind = msg[0]
                if kind == "refresh":
                    self._refresh_row(msg[1])
                elif kind == "status_bar":
                    self.status_var.set(msg[1])
                    self.overall_var.set(msg[2])
                elif kind == "done":
                    self._on_all_done()
        except Empty:
            pass
        self.after(120, self._poll_queue)

    def _on_all_done(self):
        self.running = False
        self.btn_start.state(["!disabled"])
        self.btn_stop.state(["disabled"])
        done = sum(1 for t in self.tasks if t.status == "完成")
        err  = sum(1 for t in self.tasks if t.status == "错误")
        self.status_var.set(f"全部完成 ✓  成功 {done} 个" +
                            (f"，失败 {err} 个" if err else ""))
        self.overall_var.set("")
        if err:
            failed = [Path(t.input_path).name for t in self.tasks if t.status == "错误"]
            messagebox.showwarning(
                "部分文件转码失败",
                "以下文件转码失败：\n" + "\n".join(failed) +
                "\n\n请检查文件格式或查看控制台输出。"
            )


# ─────────────────────────── 入口 ─────────────────────────────────

if __name__ == "__main__":
    app = App()
    app.mainloop()
```
