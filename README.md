# Ansible-For-Termux

为 Termux (Android aarch64) 发布的 Ansible。让一台平板或手机自己当**控制节点**，用 `ansible-playbook` 去管局域网里的安卓设备、云主机和 VPS，不经过 PC。

仓库里的轮子全部针对 **CPython 3.14 / android_24_arm64_v8a** 构建，可以直接离线 `pip install`。

## 为什么需要单独一个仓库

Ansible 官方只对 x86_64 Linux 发轮子，官方的 `ansible` / `ansible-core` 在 Termux 上 `pip install` 会死在依赖上——不是 Ansible 本身的问题，是脚下这串依赖在 Android 上没有轮子：

| 依赖 | 版本 | Termux 上的问题 |
|---|---|---|
| `cryptography` | 51.0.1 | 要 Rust + OpenSSL 头文件，pip 只找 x86 轮子，aarch64-android 得自己编 |
| `cffi` | 2.1.1 | `cryptography` 与 `pynacl` 的地基，要 libffi |
| `pyyaml` | 6.0.5 | 带 C 扩展，要 `libyaml` |
| `markupsafe` | 3.0.4 | Jinja2 的 C 加速，编不过就用纯 Python 版降速 |
| `ansible-core` | 2.22.1 | 纯 Python，但它卡 Python 版本下限 |
| `ansible` | 15.1.0 | 上面那堆的集合包，51 MB |

## 仓库里有什么

| 文件 | 说明 |
|---|---|
| `ansible-15.1.0-py3-none-any.whl` | 完整 Ansible 集合包（含 collections） |
| `ansible_core-2.22.1-py3-none-any.whl` | ansible-core 本体 |
| `cryptography-51.0.1-cp314-abi3-android_24_arm64_v8a.whl` | SSH 加密栈 |
| `cffi-2.1.1-cp314-cp314-android_24_arm64_v8a.whl` | C 扩展调用层 |
| `pyyaml-6.0.5-cp314-cp314-android_24_arm64_v8a.whl` | YAML 解析 |
| `markupsafe-3.0.4-cp314-cp314-android_24_arm64_v8a.whl` | Jinja2 加速 |
| `jinja2-3.1.6` / `packaging-26.4` / `pycparser-3.12` / `resolvelib-1.2.1` | 纯 Python 依赖 |

## 安装

```bash
pkg install python
pip install --no-index --find-links . ansible
ansible --version
```

`--no-index` 是关键：不让 pip 去 PyPI 找 x86 轮子，全部走本目录。

## 分支约定

**按上游版本号建分支，一个版本一支。** 分支名就是 Ansible 的版本号本身：`2.9.27`、`11.13.0`、`15.1.0`……覆盖 PyPI 上 `ansible` 发布过的全部 443 个版本（含 a/b/rc 预发布）。

这么分的原因：Ansible 2.9 → 3.x → 4.x 之间 `ansible-base` 拆包、`ansible-core` 更名、Python 下限一路抬升（2.9 支持 py2.7+，11.x 要 py3.11+），每个版本的依赖闭包都不一样，塞在一个分支里没法维护。`main` 是当前基线（py3.14 + ansible 15.1.0）。

## 现状

`main` 已收齐 py3.14 一套可离线安装的轮子；各版本分支目前都指向同一基线，按需在对应分支补该版本的轮子与 `NOTES.md`。

## 实测记录（Python 3.14 / Android 17 / 小米平板 2410CRP4CC）

依赖集合（每版 10 个轮子，`pip install --no-index --find-links wheels ansible` 一次装完）：

| 轮子 | 说明 |
|---|---|
| `ansible-8.2.0-py3-none-any.whl` | 集合包，43 MB |
| `ansible_core-2.15.13-py3-none-any.whl` | `ansible 8.2.0` 要求 `ansible-core~=2.15.2` |
| `resolvelib-1.0.1-py2.py3-none-any.whl` | **2.15 线要求 `<1.1.0`**，不能用 1.2.1 |
| `jinja2` / `packaging` / `pycparser` | 纯 Python |
| `cryptography` / `cffi` / `markupsafe` / `pyyaml` | `cp314 / android_24_arm64_v8a` 本地编 |

已验证的版本组合（同一台平板，Python 3.14.10 / Clang 21 / Android 17）：

| ansible | ansible-core | resolvelib | 通过了什么 |
|---|---|---|---|
| `8.2.0` | `2.15.13` | `1.0.1` | `ansible --version`、`ping`、`command` |
| `9.2.0` | `2.16.20` | `1.0.1` | `ansible --version`、`ping`、`command`、`ansible-playbook` |

```
ansible [core 2.16.20]
  python version = 3.14.10 ... [Clang 21.0.0]
  jinja version = 3.1.6

localhost | SUCCESS => { "ping": "pong" }
localhost | CHANGED | rc=0 >> 2410CRP4CC
```

**必须设的一个环境变量**：

```bash
export ANSIBLE_REMOTE_TEMP=$HOME/.ansible/tmp
```

不设的话，Ansible 会把 `remote_tmp` 解析成 `/data/.ansible/tmp`——那是 uid 在 passwd 里的 home，不是 `$HOME`（`/data/data/com.termux/files/home`），Termux 无写权限，模块传输阶段直接 `No such file or directory: b'/data/.ansible/...'`。

作者：沈诗淳（xxjsynjd）

## 许可

MIT，见 [LICENSE](LICENSE)。
