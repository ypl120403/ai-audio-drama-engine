# AI Audio Drama Engine (AADE)

## 1. 核心架构
- **Segmenter**: 负责将长文本切分为章节。
- **Parser**: AI 角色与对白解析 (输出 JSON)。
- **Voice Manager**: 角色音色映射与 ID 锁定。
- **Synthesizer**: 调度 TTS 生成片段。
- **Stitcher**: 音频拼接。

## 2. 数据契约 (JSON 格式)
[
  {"speaker": "角色名", "content": "台词", "emotion": "情绪", "voice_id": "ID"}
]

## 3. 开发路线图
- [ ] Phase 1: 文本解析逻辑实现
- [ ] Phase 2: 基础 TTS 生成与拼接
- [ ] Phase 3: Gradio 预览界面
