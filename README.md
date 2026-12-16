# 华为音乐解密工具集

**最新版本：2.1.7**

本工具集包含华为音乐缓存音频解密、歌词资源提取及批量自动处理脚本。

## 1. 环境依赖

需要 Python 3.10 或更新版本：

```bash
python -m pip install cryptography
```

需要安装 **FFmpeg（包含对应解码器）**，并确保 `ffmpeg`、`ffprobe` 位于 PATH 中。

`extensionless_decrypt.py`、`vivid_decrypt.py`、`shires_decrypt.py` 和 `lyric_extract.py` 需要网络连接及有效凭据。

## 2. 单文件音频解密

### `.qy2` → FLAC

```bash
python qy2_decrypt.py input.qy2 output.flac
```

### `.qy2vivid` → 裸 AV3A

```bash
python qy2vivid_decrypt.py input.qy2vivid output.av3a
```

### `.qy3` → FLAC

```bash
python qy3_decrypt.py input.qy3 output.flac
```

### `.vivid` → 裸 AV3A

```bash
python vivid_decrypt.py "artist-title(songCode_13).vivid" huawei_music_credentials.json output.av3a
```

### `(songCode_qualityType)` → FLAC

```bash
python extensionless_decrypt.py "artist-title(songCode_3)" huawei_music_credentials.json output.flac
```

### `.shires` → FLAC

```bash
python shires_decrypt.py "artist-title(songCode_5).shires" huawei_music_credentials.json output.flac
```

服务端查询型脚本根据文件名中的 `(songCode_qualityType)` 获取解密凭据。

## 3. 批量自动解密

语法：

```text
python auto_decrypt.py <输入文件/通配符> <凭据 JSON> <输出目录>
```

示例：

```bash
python auto_decrypt.py "/data/*a*.qy3" huawei_music_credentials.json /data/result
```

第一个参数支持通配符；第二个参数为凭据文件路径，不支持通配符；第三个参数为输出根目录。

脚本会逐个处理匹配文件，自动选择对应解密器并提取歌词。目录结构如下：

```text
result/
├── audio/       # 解密后的音频
└── lyrics/       # 对应歌词
```

音频扩展名及歌词扩展名（`.lrc` / `.hmrc`）会根据实际识别结果自动确定。输出文件命名时，会从源文件名中移除末尾的 `(songCode_qualityType)`，音频与歌词使用相同的基础文件名。单个文件处理失败不会中断后续文件。未找到歌词资源时输出警告并跳过歌词文件。

支持的输入类型：`.qy2`、`.qy2vivid`、`.qy3`、`.vivid`、`.shires`，以及以 `(songCode_qualityType)` 结尾的无扩展名缓存。

## 4. 歌词资源提取

统一脚本支持本地 UT 元数据解析和服务端查询两种模式。

### QY 本地解析类型

```bash
python lyric_extract.py input.qy2 output.lrc
python lyric_extract.py input.qy3 output.hmrc
```

适用于 `.qy2`、`.qy2vivid`、`.qy3`。

### 服务端查询类型

```bash
python lyric_extract.py "artist-title(songCode_5).shires" huawei_music_credentials.json output.hmrc
```

适用于 `.vivid`、`.shires` 和无扩展名 `(songCode_qualityType)` 缓存。

网络请求遇到连接提前关闭、TLS EOF、超时或连接重置等临时错误时，最多自动重试 5 次，重试等待间隔为 1、2、4、8、16 秒。重试耗尽后仍按提取失败处理。若元数据中没有 `.lrc` 或 `.hmrc` 歌词地址，脚本会输出“警告：未找到歌词资源”并跳过歌词输出；批量处理会保留已成功解密的音频，不将该情况计为处理失败。

## 5. 凭据导出模块

`credential_exporter/` 模块目标应用为 `com.petal.music`。启用模块并重启目标应用后，凭据文件由模块导出至：

```text
Android/data/com.petal.music/files/Download/huawei_music_credentials.json
```

将该 JSON 文件放在运行服务端查询型脚本时可访问的位置，并按命令行参数传入。

## 6. 凭据与安全说明

`huawei_music_credentials.json` 包含应用签名凭据及账号访问令牌。**请勿公开分享该文件！请勿公开分享该文件！请勿公开分享该文件！**

## 7. 说明

- 本工具集针对花瓣音乐 `12.11.37.310` 与华为音乐 `12.11.46.300` 相关格式整理。
- 各脚本的可选参数及默认输出规则可通过 `python scripts/脚本名.py --help` 查看。
- 日志级别统一使用 `[INFO]`、`[SUCCESS]`、`[WARN]`、`[ERROR]` 等标签。

- By `HolySnaketz`
