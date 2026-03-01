# ai-desktop-agent
🤖 AI Desktop Agent - AI that sees screen, thinks, and controls keyboard/mouse to help write code
# 🤖 AI Desktop Agent — Development Plan

## 📌 Project Overview
AI Desktop Agent ที่สามารถมองเห็นหน้าจอ ตัดสินใจ และควบคุม Keyboard/Mouse ได้อัตโนมัติ
เพื่อช่วยเขียนโปรแกรมใน IDE

**AI Engine:** Claude Opus 4.6 (Anthropic)
**Platform:** Cross-platform (Windows, macOS, Linux)
**Language:** Python 3.12+
**IDE:** Visual Studio 2026

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────┐
│              AI Desktop Agent                   │
├─────────────────────────────────────────────────┤
│                                                 │
│  ┌──────────┐   ┌───────────┐   ┌───────────┐  │
│  │  👁️ SEE   │──▶│  🧠 THINK  │──▶│  🖐️ ACT   │  │
│  │  Screen  │   │  Claude   │   │  Input    │  │
│  │  Capture │   │  Opus 4.6 │   │  Control  │  │
│  └──────────┘   └───────────┘   └───────────┘  │
│                                                 │
│  Loop: Capture → Analyze → Decide → Act        │
├─────────────────────────────────────────────────┤
│  Safety Layer: Kill Switch (Ctrl+Alt+Q)         │
└─────────────────────────────────────────────────┘
```

## 🛠️ Tech Stack

| Component | Technology | Purpose |
|---|---|---|
| Language | Python 3.12+ | Cross-platform, AI ecosystem |
| AI Vision | Claude Opus 4.6 (Anthropic API) | Screen understanding + Decision |
| Screen Capture | `mss` + `Pillow` | Fast cross-platform screenshot |
| Keyboard/Mouse | `pynput` + `pyautogui` | Cross-platform input control |
| Monitor | `screeninfo` | Monitor information |
| Config | `pydantic-settings` | Type-safe configuration |
| Logging | `loguru` | Structured logging |
| Testing | `pytest` | Unit + Integration tests |

## 📁 Project Structure

```
ai-desktop-agent/
├── src/
│   ├── core/
│   │   ├── agent.py           # Main Agent loop (SEE → THINK → ACT)
│   │   ├── config.py          # Settings & Configuration
│   │   └── safety.py          # Kill switch & Safety controls
│   ├── vision/
│   │   ├── capture.py         # Screen capture (cross-platform)
│   │   └── preprocessor.py    # Image optimization for AI
│   ├── brain/
│   │   ├── base.py            # Abstract AI Engine interface
│   │   ├── claude_engine.py   # Claude Opus 4.6 implementation
│   │   └── mock_engine.py     # Mock AI for testing
│   ├── control/
│   │   ├── keyboard.py        # Keyboard control
│   │   ├── mouse.py           # Mouse control
│   │   └── monitor.py         # Monitor info
│   └── utils/
│       ├── logger.py          # Logging configuration
│       └── helpers.py         # Utility functions
├── tests/                     # Unit tests
├── examples/                  # Demo scripts
├── pyproject.toml
├── requirements.txt
├── .env.example
├── README.md
└── PLAN.md
```

## 📅 Development Phases

### Phase 1: Foundation ✅
> ไม่ต้องใช้ API Key — สร้��งโครงสร้างพื้นฐาน

- [x] Project setup (pyproject.toml, requirements.txt)
- [x] Screen Capture module (full screen, region, specific monitor)
- [x] Image Preprocessor (resize, compress, base64)
- [x] Keyboard Control (type, press, hotkey)
- [x] Mouse Control (move, click, drag, scroll)
- [x] Monitor Info (multi-monitor support)
- [x] Safety System (kill switch, rate limiter, action logger)
- [x] Configuration (pydantic-settings, .env)
- [x] AI Engine Interface (abstract base class)
- [x] Mock AI Engine (for testing)
- [x] Claude Engine Stub (ready for Phase 2)
- [x] Main Agent Loop (SEE → THINK → ACT)
- [x] Unit Tests
- [x] Example Scripts

### Phase 2: AI Integration 🔴
> ต้องมี Anthropic API Key

- [ ] สมัคร Anthropic API Key
- [ ] Claude Opus 4.6 Vision — ส่ง screenshot วิเคราะห์
- [ ] Image preprocessing (resize/compress ก่อนส่ง)
- [ ] Structured response parsing (JSON → AgentAction)
- [ ] Error handling + retry logic

### Phase 3: Full Agent Loop 🔵
> รวมทุกอย่าง + Task System

- [ ] Task decomposition (แบ่งงานใหญ่เป็นขั้นตอนย่อย)
- [ ] Progress tracking
- [ ] IDE-specific features (VS Code, Visual Studio)
- [ ] Verification loop (ตรวจสอบผลลัพธ์)

### Phase 4: Polish & Advanced 🟢
- [ ] GUI Dashboard
- [ ] Performance optimization (smart capture, caching)
- [ ] Multi-AI Engine support (Claude / GPT-4o / Local)
- [ ] Full documentation

## 💰 Cost Estimation (Claude API)

| Action | Estimated Cost |
|---|---|
| 1 screenshot analysis | ~$0.01-0.05 |
| 1 minute of agent work | ~$0.06-0.30 |
| 1 hour of agent work | ~$3.60-18.00 |

> 💡 Tips: resize ภาพ, capture เฉพาะที่จำเป็น, cache ผลลัพธ์

## ⚠️ Safety Rules

1. **Kill Switch** — `Ctrl+Alt+Q` หยุดทันทีเสมอ
2. **Rate Limit** — ไม่เกิน 10 actions/วินาที
3. **Forbidden Actions** — ห้ามลบไฟล์ system, ห้ามเข้า admin
4. **Confirmation Mode** — ถาม user ก่อน action สำคัญ
5. **Full Logging** — บันทึกทุก action + screenshot

## 🔑 API Keys Required

```env
# .env.example
ANTHROPIC_API_KEY=sk-ant-xxxxx    # Claude Opus 4.6
```

### วิธีสมัคร Anthropic API Key:
1. ไปที่ https://console.anthropic.com
2. สมัครบัญชี
3. เข้า Settings → API Keys
4. สร้าง Key ใหม่
5. เติมเงิน (Pay-as-you-go)
