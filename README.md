# 心智守护AI智库(MindGuard AI) 🛡️

> **让照护的爱有迹可循，让家庭的智慧得以传承。**

## 🌟 项目初衷
在心智障碍家庭的照护长跑中，家长的智慧往往碎片化地存在于记忆中。本工具旨在为家长提供一个“数字避风港”：
- **私有化存储**：所有数据仅保存在您的本地电脑，保护家庭隐私。
- **经验结构化**：通过 AI 辅助，将随手记下的照护碎化片整理成系统的照护锦囊。
- **接棒无缝化**：为未来的照护接棒者留下一份详尽的、带有人文温度的指引手册。

## 🚀 快速开始

### 对于普通用户 (Mac)
1. 前往 [Releases](你的仓库链接/releases) ，根据您的电脑系统，下载对应的 `心智守护AI智库Mac.zip`或`心智守护AI智库Windows.zip`
2. 解压并将程序拖入 **应用程序 (Applications)** 文件夹。
3. **右键点击**图标选择“打开”，默认用户名 admin，密码是admin123，登录后可自行修改密码
4. 若提示“无法验证开发者”，请前往 **系统设置 -> 隐私与安全性**，点击底部的 **“仍要打开”**。

### 对于开发者
1. 克隆仓库：`git clone https://github.com/chengze2009/Mindguard-AI
2. 创建虚拟环境：`python3.12 -m venv venv`
3. 激活环境：`source venv/bin/activate`
4. 安装依赖：`pip install -r requirements.txt`
5. 运行程序：`streamlit run mindguard.py`

## 🛠️ 技术栈
- **Frontend**: [Streamlit](https://streamlit.io/)
- **AI Engine**: [OpenAI API](https://openai.com/)
- **Document Generation**: ReportLab, python-docx
- **Packaging**: PyInstaller

## 📄 授权协议
本项目采用 MIT 协议开源，仅供公益及个人照护使用。

---
**因为爱，需要被看见；智慧，需要被传承。**
