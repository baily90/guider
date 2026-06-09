# 模拟面试：LLM API 对接与流式渲染

> **面试官视角：** 本面试聚焦于候选人在大语言模型（LLM）前端对接领域的实战能力。候选人具备10年前端经验与AI医疗系统中SSE流式渲染的一线实战背景，面试将从基础概念逐步深入到生产级架构设计，重点考察其能否将已有经验迁移到更广泛的AI Agent开发场景。
>
> **难度：** ⭐⭐⭐⭐（中高级） — 前4题为基础确认，中间3题考察工程深度，最后3题考察架构与生产经验  
> **时长：** 60-90 分钟  
> **适用岗位：** 高级前端工程师（AI方向）、AI应用开发工程师、前端架构师（AIGC/Agent方向）、AI产品技术负责人
>
> **学习指南：** 每道题按「入门 → 进阶 → 深度」三层递进。代码示例全部保留，是实战中可直接复用的生产级代码。这是10个面试文件中代码量最大的一个，建议结合IDE边看边练。

---

## 目录

1. [SSE vs WebSocket 在 LLM 场景的选型](#题目1)
2. [OpenAI / Claude / 国产模型的 API 对接差异](#题目2)
3. [流式数据解析与增量渲染](#题目3)
4. [Markdown 流式渲染的边界情况处理](#题目4)
5. [AbortController 中断控制](#题目5)
6. [多模型统一封装层设计](#题目6)
7. [Token 计数与上下文管理](#题目7)
8. [错误处理与重试策略](#题目8)
9. [流式输出中的工具调用（Tool Use）事件处理](#题目9)
10. [生产环境的可靠性保障](#题目10)

---

<a id="题目1"></a>
## 题目 1：SSE vs WebSocket 在 LLM 场景的选型

### 题目

> 在对接大语言模型的流式输出时，SSE（Server-Sent Events）和 WebSocket 都可以实现实时数据推送。请从协议特性、LLM 场景适配性、浏览器兼容性、工程复杂度等维度，分析两者的优劣，并说明你在实际项目中的选型依据。

### 考察意图

- 确认候选人理解 SSE 与 WebSocket 的底层协议差异
- 考察在 LLM 特定场景下的技术选型能力
- 验证是否有真实的落地经验（而非纯理论）

**一句话核心：** LLM场景首选SSE，因为LLM本质是「请求-流式响应」的单向模式，SSE天然匹配且工程复杂度更低。

---

**Level 1 - 通俗理解：**

用「点外卖」和「打电话」来理解两者的区别：

- **SSE（Server-Sent Events）**就像点外卖——你下了单（发请求），然后商家一直给你推送状态更新（做好了/在路上/已到达）。通信是单向的，你不需要在配送过程中和商家对话。
- **WebSocket**就像打电话——建立连接后双方可以随时说话。适合需要实时对话的场景。

LLM的工作模式本质上就是「点外卖」——你发一个问题，模型一直吐字给你。你不需要在模型生成过程中频繁发送数据。所以SSE是更自然的选择。

对前端开发者来说：SSE基于HTTP，你熟悉的所有HTTP基础设施（CORS、认证、CDN、代理）都直接复用；WebSocket需要独立协议升级，很多反向代理和CDN需要额外配置。

---

**Level 2 - 技术细节：**

**协议层面对比：**

| 维度 | SSE | WebSocket |
|------|-----|-----------|
| 通信方向 | 单向（服务端→客户端） | 全双工 |
| 协议 | 基于 HTTP/1.1 或 HTTP/2 | 独立协议 ws:// / wss:// |
| 自动重连 | 浏览器原生支持 | 需手动实现 |
| 数据格式 | 纯文本（text/event-stream） | 文本或二进制 |
| 跨域 | 遵循 CORS | 无 CORS 限制 |
| 代理/CDN兼容 | 好（标准 HTTP） | 差（需要升级协议） |

**为什么 LLM 场景首选 SSE：**

1. **通信模式匹配：** LLM 推理本质上是「请求-流式响应」模式，天然契合 SSE 的单向推送
2. **HTTP 生态兼容：** SSE 基于标准 HTTP，可以无缝使用现有的认证、限流、日志、CDN 等基础设施
3. **简单可靠：** 浏览器原生 `EventSource` API 自带重连机制
4. **主流 LLM API 的选择：** OpenAI、Anthropic、通义千问等均采用 SSE 作为流式协议

**WebSocket 更适合的场景：**
- 多人实时协作编辑（需要双向通信）
- 实时语音/视频场景（需要二进制帧）
- 需要服务端主动推送通知的场景

**代码示例 — 使用 fetch + ReadableStream 实现 SSE（推荐方式）：**

```typescript
async function streamChat(messages: Message[]) {
  const response = await fetch('/api/chat', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ messages, stream: true }),
  });

  if (!response.ok) throw new Error(`HTTP ${response.status}`);

  const reader = response.body!.getReader();
  const decoder = new TextDecoder();
  let buffer = '';

  while (true) {
    const { done, value } = await reader.read();
    if (done) break;

    buffer += decoder.decode(value, { stream: true });
    const lines = buffer.split('\n');
    buffer = lines.pop()!; // 保留未完成的行

    for (const line of lines) {
      if (line.startsWith('data: ')) {
        const data = line.slice(6);
        if (data === '[DONE]') return;
        const parsed = JSON.parse(data);
        yield parsed; // 生成器模式
      }
    }
  }
}
```

---

**Level 3 - 深度洞察（面试加分）：**

- **为什么不用原生 EventSource：** `EventSource` API只支持GET请求，不能自定义Header（无法传Bearer Token）。实际项目中更多使用 `fetch` + `ReadableStream` 手动解析SSE协议，虽然代码多一点但灵活性完全不同。
- **HTTP/2下的SSE优势：** HTTP/2支持多路复用，一个TCP连接上可以同时开多个SSE流，解决了HTTP/1.1下每个域名6个并发连接的限制。
- **特殊场景需要WebSocket：** 如果你的产品有「实时协作+AI」的场景（比如多人同时编辑一个AI生成的文档），那通信层用WebSocket，AI流式响应用SSE封装在WebSocket消息里。

---

**最佳面试回答：**

> LLM场景我首选SSE，核心原因是通信模式匹配——LLM推理本质是「请求-流式响应」的单向模式，SSE天然适配。
>
> 具体优势有三：第一，基于标准HTTP，现有的认证、限流、CDN等基础设施直接复用；第二，浏览器原生支持自动重连；第三，OpenAI、Claude、通义千问等所有主流LLM API都采用SSE。
>
> 实际项目中，我不用原生的`EventSource` API（因为只支持GET、不能自定义Header），而是用`fetch + ReadableStream`手动解析SSE协议，这样可以发POST请求并携带认证Token。
>
> WebSocket更适合双向实时通信的场景，比如多人协作编辑或实时语音。如果产品同时有协作和AI功能，可以在WebSocket通道上封装SSE格式的AI响应。

---

<a id="题目2"></a>
## 题目 2：OpenAI / Claude / 国产模型的 API 对接差异

### 题目

> 你对接过哪些 LLM 的 API？请对比 OpenAI（GPT 系列）、Anthropic（Claude 系列）、以及至少一个国产模型（如通义千问/文心一言/GLM）的 API 在以下方面的差异：请求格式、流式响应结构、角色系统（system/user/assistant）、以及特殊能力（如 vision、tool use）的调用方式。

### 考察意图

- 考察候选人是否真正对接过多个模型
- 验证对不同厂商 API 设计哲学差异的理解深度
- 评估跨模型适配的经验

**一句话核心：** 三大差异——system消息位置不同（Claude放顶层）、流式格式不同（Claude有事件系统）、max_tokens要求不同（Claude必填）。

---

**Level 1 - 通俗理解：**

对接不同LLM的API，就像同时使用三家外卖平台：
- **OpenAI**像美团——接口规范，文档清晰，大家都跟着它的格式走
- **Claude**像饿了么——基本思路一样但细节不同（下单格式、订单状态推送方式都有差异）
- **通义千问**像抖音外卖——又是另一套格式，有自己独特的参数命名

核心痛点：**三家的「菜单格式」不一样**。你的前端需要一个适配层来统一这些差异，否则每换一个模型就要改一遍代码。

---

**Level 2 - 技术细节：**

**1. 请求格式对比：**

```typescript
// === OpenAI GPT ===
const openaiRequest = {
  model: 'gpt-4o',
  messages: [
    { role: 'system', content: '你是一个助手' },
    { role: 'user', content: '你好' }
  ],
  stream: true,
  temperature: 0.7,
  max_tokens: 2048
};

// === Anthropic Claude ===
const claudeRequest = {
  model: 'claude-sonnet-4-20250514',
  system: '你是一个助手',           // system 是顶层字段！
  messages: [
    { role: 'user', content: '你好' }
  ],
  stream: true,
  temperature: 0.7,
  max_tokens: 2048                  // Claude 中此字段为必填！
};

// === 通义千问 (DashScope) ===
const qwenRequest = {
  model: 'qwen-max',
  input: {
    messages: [
      { role: 'system', content: '你是一个助手' },
      { role: 'user', content: '你好' }
    ]
  },
  parameters: {
    result_format: 'message',
    incremental_output: true         // 增量输出开关
  }
};
```

**2. 流式响应结构差异：**

```typescript
// OpenAI 流式 chunk
{
  "id": "chatcmpl-xxx",
  "choices": [{
    "delta": { "content": "你" },   // 注意是 delta 不是 message
    "index": 0,
    "finish_reason": null
  }]
}

// Claude 流式事件（基于事件类型区分）
// event: content_block_delta
{
  "type": "content_block_delta",
  "index": 0,
  "delta": {
    "type": "text_delta",
    "text": "你"                     // 文本在 delta.text 中
  }
}

// 通义千问流式 chunk
{
  "output": {
    "choices": [{
      "message": { "content": "你" },
      "finish_reason": ""
    }]
  }
}
```

**3. 关键差异总结：**

| 维度 | OpenAI | Claude | 通义千问 |
|------|--------|--------|----------|
| system消息 | 在 messages 数组中 | 顶层 system 字段 | 在 messages 数组中 |
| max_tokens | 可选 | **必填** | 可选 |
| 流式内容字段 | `choices[0].delta.content` | `delta.text` | `output.choices[0].message.content` |
| 结束信号 | `data: [DONE]` | `event: message_stop` | `finish_reason: "stop"` |
| 多模态(Vision) | content 数组含 image_url | content 数组含 image source | 类似 OpenAI 格式 |
| 事件类型系统 | 无（统一chunk格式） | 有（message_start / content_block_start / delta / stop） | 无 |

**4. Claude 独特的事件流架构：**

Claude 的流式响应不是简单的 chunk 序列，而是一套完整的事件系统：

```
event: message_start       → 消息元数据（model、usage等）
event: content_block_start  → 内容块开始（text/tool_use）
event: content_block_delta  → 增量内容
event: content_block_stop   → 内容块结束
event: message_delta        → 消息级元数据更新（stop_reason、usage）
event: message_stop         → 消息结束
```

这种设计使得 Claude 能更优雅地处理混合内容（文本+工具调用交替出现）。

---

**Level 3 - 深度洞察（面试加分）：**

- **Claude的max_tokens必填是最常见的坑：** 很多开发者从OpenAI迁移到Claude时忘了这个，导致请求直接400报错。而且Claude不会给你默认值，如果不填就是错误。
- **通义千问的incremental_output默认false：** 这意味着默认是全量输出（每个chunk包含到目前为止的所有内容），不是增量的。不开这个参数会导致渲染逻辑重复。
- **OpenAI的API格式已成为事实标准：** 很多国产模型（DeepSeek、Moonshot等）选择兼容OpenAI格式，这降低了适配成本。但Claude坚持自己的格式，因为它的事件系统在处理Tool Use混合流时确实更优雅。
- **适配层是必须的：** 任何对接超过两个模型的项目都需要统一封装层（见题目6）。否则业务代码会充满`if (provider === 'openai') ... else if (provider === 'claude') ...`的判断，维护成本极高。

---

**最佳面试回答：**

> 我对接过OpenAI、Claude和通义千问三家。最核心的差异有三个：
>
> **第一，system消息位置不同。** OpenAI和通义千问把system放在messages数组里，Claude把system提到顶层字段。
>
> **第二，流式响应格式不同。** OpenAI用统一的chunk格式，内容在`choices[0].delta.content`；Claude有完整的事件类型系统（message_start、content_block_delta、message_stop等），内容在`delta.text`；通义千问又嵌套了一层`output`。
>
> **第三，参数要求不同。** Claude的`max_tokens`是必填的（这是最常见的迁移坑），通义千问的`incremental_output`默认是false需要显式开启。
>
> Claude的事件系统虽然解析更复杂，但在处理混合内容（文本穿插工具调用）时更优雅。实际项目中我一定会做统一适配层，避免业务代码里到处写`if provider === xxx`。

---

<a id="题目3"></a>
## 题目 3：流式数据解析与增量渲染

### 题目

> 当 LLM 以流式方式返回文本时，前端需要将收到的文本片段实时渲染到页面上。请描述你的增量渲染方案，包括：如何解析 SSE 数据流、如何高效地更新 DOM、如何处理解码边界问题（如 UTF-8 多字节字符被截断的情况）。

### 考察意图

- 考察流式数据处理的工程细节
- 验证对 TextDecoder 流式解码的理解
- 评估 DOM 更新性能优化意识

**一句话核心：** 三个关键——TextDecoder的stream模式处理多字节截断、requestAnimationFrame批量更新DOM、SSE协议按双换行分割事件。

---

**Level 1 - 通俗理解：**

流式渲染就像「实时字幕」——电影的台词一个字一个字地出现在屏幕上。

三个技术挑战可以这样理解：
- **SSE解析**：消息是用换行符分隔的，就像每句台词之间有个空行。但网络传输时一句台词可能被切成两半到达，你需要拼接起来再处理。
- **UTF-8截断**：中文和emoji是多字节字符（一个中文3字节，一个emoji 4字节）。网络传输按字节切分，可能把一个字切成两半。就像快递包裹被拆成两个小包，你需要等两个都到了才能拼出完整内容。
- **DOM更新性能**：如果每来一个字就更新一次DOM，会卡死。就像不能每来一个字幕就重绘整个屏幕——要攒一批再一起更新（requestAnimationFrame）。

---

**Level 2 - 技术细节：**

**1. SSE 数据流解析器：**

```typescript
class SSEParser {
  private buffer = '';

  feed(chunk: string): SSEEvent[] {
    this.buffer += chunk;
    const events: SSEEvent[] = [];
    
    // SSE 协议：事件以双换行分隔
    const parts = this.buffer.split('\n\n');
    this.buffer = parts.pop()!; // 最后一段可能不完整
    
    for (const part of parts) {
      const event: SSEEvent = { data: '' };
      for (const line of part.split('\n')) {
        if (line.startsWith('data: ')) {
          event.data += line.slice(6);
        } else if (line.startsWith('event: ')) {
          event.event = line.slice(7);
        } else if (line.startsWith('id: ')) {
          event.id = line.slice(4);
        }
      }
      events.push(event);
    }
    return events;
  }
}

interface SSEEvent {
  event?: string;
  data: string;
  id?: string;
}
```

**2. UTF-8 多字节截断处理：**

```typescript
// 错误做法：每个 chunk 独立解码
const wrongDecode = (chunk: Uint8Array) => new TextDecoder().decode(chunk);

// 正确做法：使用 stream 模式
class StreamDecoder {
  private decoder = new TextDecoder('utf-8', { fatal: false });

  decode(chunk: Uint8Array): string {
    // stream: true 告诉解码器 chunk 可能不完整
    // 不完整的多字节字符会在下一次 decode 时拼接
    return this.decoder.decode(chunk, { stream: true });
  }

  flush(): string {
    // 最后一次调用，处理剩余字节
    return this.decoder.decode();
  }
}
```

**3. 高效 DOM 更新策略：**

```typescript
// 方案 A：使用 requestAnimationFrame 批量更新（推荐）
class StreamRenderer {
  private pendingText = '';
  private rafId: number | null = null;
  private container: HTMLElement;
  private fullText = '';

  constructor(container: HTMLElement) {
    this.container = container;
  }

  append(text: string) {
    this.pendingText += text;
    this.fullText += text;
    
    if (!this.rafId) {
      this.rafId = requestAnimationFrame(() => {
        this.flush();
      });
    }
  }

  private flush() {
    this.container.textContent = this.fullText;
    this.pendingText = '';
    this.rafId = null;
    this.container.scrollTop = this.container.scrollHeight;
  }
}

// 方案 B：React 中使用 state 批量更新
function ChatMessage() {
  const [content, setContent] = useState('');
  const bufferRef = useRef('');
  const rafRef = useRef<number>();

  const appendToken = useCallback((token: string) => {
    bufferRef.current += token;
    
    if (!rafRef.current) {
      rafRef.current = requestAnimationFrame(() => {
        setContent(bufferRef.current);
        rafRef.current = undefined;
      });
    }
  }, []);

  useEffect(() => {
    return () => {
      if (rafRef.current) cancelAnimationFrame(rafRef.current);
    };
  }, []);

  return <div className="message">{content}</div>;
}
```

---

**Level 3 - 深度洞察（面试加分）：**

- **emoji等4字节UTF-8字符更容易被截断：** 中文是3字节，emoji是4字节（如表情符号）。在高频传输时4字节字符被截断的概率更高。`TextDecoder`的`stream: true`模式是唯一正确的解决方案。
- **React的批量更新陷阱：** React 18的自动批处理（Automatic Batching）在异步回调中也会生效，但如果每个token都触发setState，仍然会造成大量的re-render。用ref累积 + RAF批量更新state是最佳实践。
- **Vue3的响应式优势：** Vue3的`ref`是细粒度响应式，`content.value += token`会触发更新，但Vue的异步更新队列（nextTick）会自动合并同一tick内的多次修改，天然比React的更新机制更适合流式渲染。
- **虚拟化长文本：** 当AI生成非常长的文本时（如代码生成几百行），全量渲染会导致DOM节点过多。考虑对超长文本做分段虚拟化渲染。

---

**最佳面试回答：**

> 流式增量渲染有三个关键技术点：
>
> **第一，SSE解析：** SSE协议用双换行分隔事件，但网络传输可能在任意位置切分。我用buffer拼接，按`\n\n`分割完整事件，保留最后一段不完整的等下一个chunk。
>
> **第二，UTF-8多字节截断：** 中文3字节、emoji 4字节，网络传输可能把一个字切成两半。关键是使用`TextDecoder`的`stream: true`模式——它会自动处理跨chunk的不完整字符拼接。这是唯一正确的做法。
>
> **第三，DOM更新性能：** 不能每来一个token就更新DOM。我用`requestAnimationFrame`批量更新——把一帧内到达的所有token累积起来，一次性写入DOM。在React中，我用ref累积内容，RAF中更新state，避免高频re-render。Vue3中反而简单些，它的响应式系统会自动合并同一tick的多次更新。

---

<a id="题目4"></a>
## 题目 4：Markdown 流式渲染的边界情况处理

### 题目

> LLM 输出的内容通常包含 Markdown 格式（标题、列表、代码块、表格等）。在流式渲染过程中，Markdown 语法元素是逐字到达的，这会产生大量边界情况。请举例说明至少3种典型的边界情况，并描述你的处理方案。

### 考察意图

- 这是 LLM 前端开发中最具挑战性的问题之一
- 考察候选人是否真正踩过坑
- 评估工程方案的完整性和健壮性

**一句话核心：** 核心策略是「安全前缀解析」——找到最后一个语法完整的位置，前面正常渲染Markdown，后面作为纯文本显示。

---

**Level 1 - 通俗理解：**

想象你在看一个人写板书：

- 他写了`` ` ``，你不知道这是行内代码还是代码块的开始（要等看到是`` ` ``还是`` ``` ``）
- 他写了`[这篇文`，你不知道这是不是超链接（要等`](url)`出现才能确认）
- 他写了`**加粗`，你不知道加粗到哪里结束（要等另一个`**`）

就像看一个人写了一半的字——你不能根据半个字猜他要写什么字。正确的做法是：**已经写完的字正常显示，正在写的那个字先原样显示，等写完了再渲染**。

---

**Level 2 - 技术细节：**

**典型边界情况：**

**情况 1：代码块的开合标记被截断**
```
时刻1: "下面是示例代码：\n`"
时刻2: "``"
时刻3: "typescript\nconst x"
时刻4: " = 1;\n``"
时刻5: "`\n完成"
// 时刻1 会把 ` 解析为行内代码开始，但实际是代码块
```

**情况 2：不完整的 Markdown 链接/图片**
```
时刻1: "请参考 [这篇文"
时刻2: "章](https://ex"
时刻3: "ample.com)"
// 时刻1 解析时，[ 开始了但没闭合
```

**情况 3：表格结构逐行到达**
```
时刻1: "| 名称 | 值 |\n"
时刻2: "|------|----|\n"    // 分隔行到达后才能确认是表格
时刻3: "| A    | 1  |\n"
```

**情况 4：行内样式嵌套未闭合**
```
时刻1: "这是**加粗的"
时刻2: "文字**和普通文字"
// 时刻1 只有开标记，** 之后的内容是否加粗？
```

**处理方案——安全前缀解析：**

```typescript
class StreamMarkdownRenderer {
  private md: MarkdownIt;
  private fullText = '';
  private container: HTMLElement;
  private renderTimer: number | null = null;

  constructor(container: HTMLElement) {
    this.md = new MarkdownIt({ html: false, linkify: true, breaks: true });
    this.container = container;
  }

  append(token: string) {
    this.fullText += token;
    this.scheduleRender();
  }

  private scheduleRender() {
    if (this.renderTimer) return;
    this.renderTimer = requestAnimationFrame(() => {
      this.render();
      this.renderTimer = null;
    });
  }

  private render() {
    const { safeText, pending } = this.splitAtSafeBoundary(this.fullText);
    
    let html = '';
    if (safeText) {
      html = this.md.render(safeText);
    }
    if (pending) {
      html += `<span class="streaming-cursor">${this.escapeHtml(pending)}</span>`;
    }
    
    this.container.innerHTML = html;
  }

  private splitAtSafeBoundary(text: string): { safeText: string; pending: string } {
    const state = this.analyzeOpenStructures(text);
    
    if (!state.hasOpenStructure) {
      return { safeText: text, pending: '' };
    }
    
    return {
      safeText: text.slice(0, state.lastSafeIndex),
      pending: text.slice(state.lastSafeIndex)
    };
  }

  private analyzeOpenStructures(text: string): {
    hasOpenStructure: boolean;
    lastSafeIndex: number;
  } {
    let inCodeBlock = false;
    let lastSafeIndex = 0;
    const lines = text.split('\n');
    let pos = 0;

    for (const line of lines) {
      if (line.startsWith('```')) {
        inCodeBlock = !inCodeBlock;
      }
      
      if (!inCodeBlock) {
        const hasOpenInline = this.hasUnclosedInline(line);
        if (!hasOpenInline) {
          lastSafeIndex = pos + line.length + 1;
        }
      }
      
      pos += line.length + 1;
    }

    return {
      hasOpenStructure: inCodeBlock || lastSafeIndex < text.length,
      lastSafeIndex: inCodeBlock ? lastSafeIndex : text.length
    };
  }

  private hasUnclosedInline(line: string): boolean {
    let boldCount = (line.match(/\*\*/g) || []).length;
    let italicCount = (line.match(/(?<!\*)\*(?!\*)/g) || []).length;
    let codeCount = (line.match(/`/g) || []).length;
    let bracketOpen = (line.match(/\[/g) || []).length;
    let bracketClose = (line.match(/\]/g) || []).length;
    
    return (boldCount % 2 !== 0) || 
           (italicCount % 2 !== 0) || 
           (codeCount % 2 !== 0) ||
           (bracketOpen > bracketClose);
  }

  private escapeHtml(text: string): string {
    return text.replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;');
  }
}
```

**更成熟的生产方案 — marked + DOMPurify + morphdom：**

```typescript
import { marked } from 'marked';
import DOMPurify from 'dompurify';
import morphdom from 'morphdom';

class ProductionStreamRenderer {
  private fullText = '';
  private container: HTMLElement;

  append(token: string) {
    this.fullText += token;
    
    requestAnimationFrame(() => {
      // 1. 全量解析（marked 对不完整语法有良好容错）
      const rawHtml = marked.parse(this.fullText) as string;
      // 2. XSS 防护
      const safeHtml = DOMPurify.sanitize(rawHtml);
      // 3. morphdom 做最小化 DOM diff 更新
      const template = document.createElement('div');
      template.innerHTML = safeHtml;
      morphdom(this.container, template, { childrenOnly: true });
    });
  }
}
```

---

**Level 3 - 深度洞察（面试加分）：**

- **morphdom vs innerHTML：** `innerHTML`每次全量替换会导致DOM闪烁（已有元素被销毁重建）。`morphdom`做最小化diff更新，只修改变化的DOM节点——流式渲染时体验平滑得多，而且不会丢失用户的选中状态。
- **marked比markdown-it更适合流式场景：** `marked`对不完整Markdown的容错能力更好（会尽量渲染已有内容），而`markdown-it`在某些边界情况下会把整段内容当纯文本处理。
- **代码高亮的性能陷阱：** 使用highlight.js/Prism对代码块做语法高亮时，如果在流式过程中每次都重新高亮整个代码块，会非常卡。解决方案：在流式过程中只做纯文本渲染，等代码块的结束标记`` ``` ``到达后再一次性高亮。
- **前端工程师的核心竞争力：** 这道题是最考验前端功底的，纯AI工程师很难回答好。Markdown流式渲染的方案质量直接决定了AI产品的用户体验。

---

**最佳面试回答：**

> Markdown流式渲染是LLM前端开发中最有挑战性的问题。典型的边界情况包括：代码块的` ``` `被截断成` ` `和` `` `、链接的`[title](url)`到一半、`**加粗**`只到了开标记。
>
> 我的核心策略是「安全前缀解析」：从文本末尾向前查找最后一个语法完整的位置，前面的部分正常渲染为Markdown，后面未闭合的部分作为纯文本显示（带一个闪烁光标效果）。
>
> 生产环境中，我用更成熟的方案：`marked`做Markdown解析（它对不完整语法的容错性比markdown-it好），`DOMPurify`做XSS防护，`morphdom`做最小化DOM diff更新——避免innerHTML的全量替换导致闪烁和选中状态丢失。
>
> 有个重要的性能经验：代码块的语法高亮（highlight.js）不要在流式过程中实时做——等结束标记到达后一次性高亮，否则会非常卡。

---

<a id="题目5"></a>
## 题目 5：AbortController 中断控制

### 题目

> 用户在 LLM 流式响应过程中可能需要停止生成（如点击「停止」按钮）。请详细说明你如何使用 AbortController 实现完整的中断控制，包括：前端中断、后端通知、资源清理、UI 状态管理，以及在 React/Vue 中的最佳实践。

### 考察意图

- 考察对 AbortController API 的深度理解
- 验证对资源泄漏的防范意识
- 评估生命周期管理的工程素养

**一句话核心：** AbortController的signal同时控制fetch和reader，中断时区分AbortError和真实错误，组件卸载时必须清理。

---

**Level 1 - 通俗理解：**

AbortController就像遥控器上的「暂停/停止」按钮：
- 你按下按钮，整个播放链路（网络请求+数据读取）同时停止
- 停止后要做善后工作：释放资源（关闭连接）、更新UI（显示已生成的内容）、记录状态（告诉系统这是用户主动停止的，不是出错了）

对前端开发者来说，这和组件卸载时取消未完成的请求是一个道理——都是用AbortController来防止内存泄漏和状态更新报错。

---

**Level 2 - 技术细节：**

**完整的中断控制实现：**

```typescript
class ChatStreamController {
  private abortController: AbortController | null = null;
  private reader: ReadableStreamDefaultReader<Uint8Array> | null = null;

  async startStream(
    messages: Message[],
    onToken: (token: string) => void,
    onComplete: () => void,
    onError: (error: Error) => void
  ) {
    this.abort();
    this.abortController = new AbortController();
    const { signal } = this.abortController;

    try {
      const response = await fetch('/api/chat', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ messages, stream: true }),
        signal,
      });

      if (!response.ok) throw new Error(`HTTP ${response.status}: ${response.statusText}`);

      this.reader = response.body!.getReader();
      const decoder = new TextDecoder();
      let buffer = '';

      while (true) {
        if (signal.aborted) break;
        const { done, value } = await this.reader.read();
        if (done) break;

        buffer += decoder.decode(value, { stream: true });
        const lines = buffer.split('\n');
        buffer = lines.pop()!;

        for (const line of lines) {
          if (line.startsWith('data: ')) {
            const data = line.slice(6);
            if (data === '[DONE]') { onComplete(); return; }
            try {
              const parsed = JSON.parse(data);
              const content = parsed.choices?.[0]?.delta?.content;
              if (content) onToken(content);
            } catch (e) { /* 解析失败，跳过 */ }
          }
        }
      }
      onComplete();
    } catch (error) {
      if (error instanceof DOMException && error.name === 'AbortError') {
        console.log('Stream aborted by user');
        onComplete(); // 用户主动中断，保留已生成内容
      } else {
        onError(error as Error);
      }
    } finally {
      this.cleanup();
    }
  }

  abort() {
    if (this.abortController) this.abortController.abort();
    this.cleanup();
  }

  private cleanup() {
    if (this.reader) { this.reader.releaseLock(); this.reader = null; }
    this.abortController = null;
  }
}
```

**React Hook 封装：**

```typescript
function useChatStream() {
  const [status, setStatus] = useState<'idle' | 'streaming' | 'complete' | 'error'>('idle');
  const [content, setContent] = useState('');
  const controllerRef = useRef(new ChatStreamController());
  const contentRef = useRef('');

  useEffect(() => {
    return () => { controllerRef.current.abort(); }; // 组件卸载自动中断
  }, []);

  const send = useCallback(async (messages: Message[]) => {
    setStatus('streaming');
    contentRef.current = '';
    setContent('');

    await controllerRef.current.startStream(
      messages,
      (token) => {
        contentRef.current += token;
        requestAnimationFrame(() => { setContent(contentRef.current); });
      },
      () => setStatus('complete'),
      (err) => { setStatus('error'); }
    );
  }, []);

  const stop = useCallback(() => {
    controllerRef.current.abort();
    setStatus('complete');
  }, []);

  return { content, status, send, stop };
}
```

**Vue3 Composable 封装：**

```typescript
export function useStreamChat() {
  const content = ref('');
  const status = ref<'idle' | 'streaming' | 'complete' | 'error'>('idle');
  const controller = shallowRef(new ChatStreamController());

  onUnmounted(() => { controller.value.abort(); });

  async function send(messages: Message[]) {
    status.value = 'streaming';
    content.value = '';
    await controller.value.startStream(
      messages,
      (token) => { content.value += token; },
      () => { status.value = 'complete'; },
      () => { status.value = 'error'; }
    );
  }

  function stop() { controller.value.abort(); status.value = 'complete'; }

  return { content: readonly(content), status: readonly(status), send, stop };
}
```

---

**Level 3 - 深度洞察（面试加分）：**

- **AbortSignal.timeout()：** 可以创建一个自动超时的signal：`AbortSignal.timeout(30000)`，30秒后自动中断。可以和用户手动中断的signal用`AbortSignal.any()`合并。
- **后端资源释放：** 前端abort后，HTTP连接断开，但后端的LLM推理可能仍在继续（GPU资源还在占用）。理想情况下后端应该监听连接断开并取消推理任务。如果后端不支持，至少应该有超时清理机制。
- **reader.releaseLock()是必须的：** 不释放锁会导致底层ReadableStream无法被GC，造成内存泄漏。很多开发者漏掉这一步。
- **中断后的续传：** 高级场景下，可以在中断时记录已接收的token数，下次请求时通过continuation prompt从断点续传。但大多数产品直接保留已生成内容就够了。

---

**最佳面试回答：**

> AbortController在LLM流式场景下的完整实现有四个关键点：
>
> **第一，signal传递：** AbortController的signal同时传给fetch和reader.read()，确保中断时网络请求和数据读取同时停止。
>
> **第二，区分中断类型：** catch中判断是否是AbortError——用户主动中断保留已生成内容标记为完成，真实网络错误才走错误处理流程。
>
> **第三，资源清理：** finally中必须调用reader.releaseLock()释放ReadableStream的锁，否则内存泄漏。
>
> **第四，生命周期管理：** React中useEffect的cleanup函数调用abort，Vue中onUnmounted调用abort，防止组件卸载后仍在更新state。
>
> 一个进阶技巧是AbortSignal.timeout()实现自动超时中断，可以和手动中断的signal用AbortSignal.any()合并。

---

<a id="题目6"></a>
## 题目 6：多模型统一封装层设计

### 题目

> 假设你的产品需要同时支持 OpenAI、Claude、通义千问、DeepSeek 等多个 LLM 供应商，且未来还会不断接入新模型。请设计一个统一的封装层（Adapter / Provider 模式），使得上层业务代码无需关心底层模型差异。

### 考察意图

- 考察架构设计能力
- 评估设计模式的实际应用水平
- 验证对 SOLID 原则的理解

**一句话核心：** Provider接口定义统一契约，每个模型实现适配器，Router注册中心做模型路由——新增模型只需加适配器，零业务代码改动。

---

**Level 1 - 通俗理解：**

这就像「万能充电器」的设计思路：

- 你有苹果、安卓、Type-C三种手机，每种充电口不同
- 与其买三根专用线（业务代码到处写if-else），不如设计一个万能充电器：统一的USB口（Provider接口）+ 可替换的转接头（Adapter）
- 以后出了新手机？只需加一个转接头（新Provider），充电器本身不用改

在设计模式中这叫「策略模式 + 适配器模式」，对前端开发者来说就像Vue Router或React Router的Provider模式——上层组件通过统一API使用，底层实现可以随意切换。

---

**Level 2 - 技术细节：**

**1. 统一接口定义：**

```typescript
interface UnifiedMessage {
  role: 'system' | 'user' | 'assistant' | 'tool';
  content: string | ContentPart[];
  toolCallId?: string;
}

interface ChatRequest {
  model: string;
  messages: UnifiedMessage[];
  temperature?: number;
  maxTokens?: number;
  tools?: ToolDefinition[];
  stream?: boolean;
  signal?: AbortSignal;
}

interface StreamChunk {
  type: 'text' | 'tool_call' | 'usage' | 'done' | 'error';
  text?: string;
  toolCall?: { id: string; name: string; arguments: string; };
  usage?: { promptTokens: number; completionTokens: number; totalTokens: number; };
  error?: Error;
  raw?: unknown;
}

interface LLMProvider {
  readonly name: string;
  readonly supportedModels: string[];
  chat(request: ChatRequest): Promise<ChatResponse>;
  streamChat(request: ChatRequest): AsyncGenerator<StreamChunk>;
  supportsVision(model: string): boolean;
  supportsToolUse(model: string): boolean;
  getMaxContextLength(model: string): number;
}
```

**2. 适配器实现（以 OpenAI 为例）：**

```typescript
class OpenAIProvider implements LLMProvider {
  readonly name = 'openai';
  readonly supportedModels = ['gpt-4o', 'gpt-4o-mini', 'gpt-4-turbo', 'o1', 'o3'];
  private apiKey: string;
  private baseUrl: string;

  constructor(config: { apiKey: string; baseUrl?: string }) {
    this.apiKey = config.apiKey;
    this.baseUrl = config.baseUrl || 'https://api.openai.com/v1';
  }

  async *streamChat(request: ChatRequest): AsyncGenerator<StreamChunk> {
    const body = this.transformRequest(request);
    const response = await fetch(`${this.baseUrl}/chat/completions`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${this.apiKey}`,
      },
      body: JSON.stringify(body),
      signal: request.signal,
    });

    if (!response.ok) {
      yield { type: 'error', error: new Error(`OpenAI API error: ${response.status}`) };
      return;
    }

    const reader = response.body!.getReader();
    const decoder = new TextDecoder();
    let buffer = '';

    try {
      while (true) {
        const { done, value } = await reader.read();
        if (done) break;
        buffer += decoder.decode(value, { stream: true });
        const lines = buffer.split('\n');
        buffer = lines.pop()!;

        for (const line of lines) {
          if (!line.startsWith('data: ')) continue;
          const data = line.slice(6);
          if (data === '[DONE]') { yield { type: 'done' }; return; }
          const parsed = JSON.parse(data);
          yield* this.transformStreamChunk(parsed);
        }
      }
    } finally {
      reader.releaseLock();
    }
  }

  private *transformStreamChunk(chunk: any): Generator<StreamChunk> {
    const choice = chunk.choices?.[0];
    if (!choice) return;
    if (choice.delta?.content) {
      yield { type: 'text', text: choice.delta.content, raw: chunk };
    }
    if (choice.delta?.tool_calls) {
      for (const tc of choice.delta.tool_calls) {
        yield {
          type: 'tool_call',
          toolCall: { id: tc.id || '', name: tc.function?.name || '', arguments: tc.function?.arguments || '' },
          raw: chunk,
        };
      }
    }
    if (chunk.usage) {
      yield {
        type: 'usage',
        usage: { promptTokens: chunk.usage.prompt_tokens, completionTokens: chunk.usage.completion_tokens, totalTokens: chunk.usage.total_tokens },
      };
    }
  }

  private transformRequest(request: ChatRequest): object {
    return {
      model: request.model,
      messages: request.messages.map(m => ({
        role: m.role, content: m.content,
        ...(m.toolCallId && { tool_call_id: m.toolCallId }),
      })),
      stream: true,
      stream_options: { include_usage: true },
      temperature: request.temperature,
      max_tokens: request.maxTokens,
      tools: request.tools?.map(t => ({ type: 'function', function: t })),
    };
  }

  supportsVision(model: string) { return ['gpt-4o', 'gpt-4o-mini'].includes(model); }
  supportsToolUse(model: string) { return !model.startsWith('o1'); }
  getMaxContextLength(model: string) { return model.includes('4o') ? 128000 : 8192; }
  async chat(request: ChatRequest) { return {} as any; }
}
```

**3. 注册中心与路由：**

```typescript
class LLMRouter {
  private providers = new Map<string, LLMProvider>();
  private modelToProvider = new Map<string, string>();

  register(provider: LLMProvider) {
    this.providers.set(provider.name, provider);
    for (const model of provider.supportedModels) {
      this.modelToProvider.set(model, provider.name);
    }
  }

  getProvider(model: string): LLMProvider {
    const providerName = this.modelToProvider.get(model);
    if (!providerName) throw new Error(`No provider for model: ${model}`);
    return this.providers.get(providerName)!;
  }

  async *streamChat(request: ChatRequest): AsyncGenerator<StreamChunk> {
    yield* this.getProvider(request.model).streamChat(request);
  }
}

// 使用 — 上层业务代码完全不关心底层差异
const router = new LLMRouter();
router.register(new OpenAIProvider({ apiKey: process.env.OPENAI_API_KEY! }));
router.register(new ClaudeProvider({ apiKey: process.env.ANTHROPIC_API_KEY! }));

for await (const chunk of router.streamChat({
  model: 'claude-sonnet-4-20250514',
  messages: [{ role: 'user', content: '你好' }],
})) {
  if (chunk.type === 'text') appendToUI(chunk.text!);
}
```

---

**Level 3 - 深度洞察（面试加分）：**

- **Vercel AI SDK是很好的参考：** 它的Provider模式和上面的设计思路一致，支持OpenAI、Anthropic、Google等多家。如果不需要自研，直接用Vercel AI SDK可以省很多工作。
- **中间件模式扩展：** 在Router和Provider之间插入中间件层（日志、限流、缓存、审计、计费），每个中间件是一个AsyncGenerator的包装——和Express/Koa的中间件模式异曲同工。
- **特殊参数处理：** Claude的thinking模式、OpenAI的response_format等模型特有参数，用`extra?: Record<string, unknown>`字段透传，不污染统一接口。
- **新增模型零改动：** 这个设计满足开闭原则——对扩展开放（新增Provider），对修改关闭（不改业务代码）。面试时强调SOLID原则的应用是加分项。

---

**最佳面试回答：**

> 我用Provider模式 + 注册中心设计统一封装层。核心三层：
>
> **统一接口：** 定义LLMProvider接口，包含streamChat、supportsVision等方法，以及统一的StreamChunk类型（text/tool_call/usage/done/error）。
>
> **适配器层：** 每个供应商实现LLMProvider接口，内部做请求格式转换和响应格式适配。比如Claude的system提到顶层、OpenAI的delta.content转换为统一的text字段。
>
> **路由中心：** LLMRouter维护model到provider的映射表，业务层直接`router.streamChat({model: 'xxx', ...})`，完全不关心底层差异。新增模型只需注册新Provider，零业务改动。
>
> 这个设计参考了Vercel AI SDK的Provider模式，满足开闭原则。还可以在Router和Provider之间插入中间件层做日志、限流和缓存，和Express中间件的思路一致。

---

<a id="题目7"></a>
## 题目 7：Token 计数与上下文管理

### 题目

> LLM 有上下文窗口限制。在多轮对话中，随着历史消息累积，很容易超出限制。请设计一套前端侧的 Token 计数与上下文管理方案。

### 考察意图

- 考察对 Token/Tokenizer 的理解
- 评估长对话管理的工程方案

**一句话核心：** 精确计数用tiktoken，轻量估算用字符比例（中文1:1.5、英文1:4），裁剪策略从简到复杂：滑动窗口 → 智能保留 → 摘要压缩。

---

**Level 1 - 通俗理解：**

把上下文窗口想象成一个固定大小的行李箱：
- **Token计数**就是给每件行李称重——你需要知道还能装多少
- **上下文裁剪**就是行李超重时的取舍——扔掉旧衣服（滑动窗口）、把旧衣服压缩成真空袋（摘要压缩）、或者只带最重要的和最新的（智能裁剪）

Token是什么？简单理解就是LLM处理文本的最小单位。不是按字计算的——一个英文单词约1个token，一个中文字约1.5个token，一个emoji约2-3个token。

---

**Level 2 - 技术细节：**

**1. Token 计数方案：**

```typescript
// 方案 A：精确计数（tiktoken）
import { encoding_for_model } from 'tiktoken';

class TokenCounter {
  private encoders = new Map<string, any>();

  count(text: string, model: string): number {
    if (!this.encoders.has(model)) {
      try {
        this.encoders.set(model, encoding_for_model(model as any));
      } catch {
        this.encoders.set(model, encoding_for_model('gpt-4o'));
      }
    }
    return this.encoders.get(model)!.encode(text).length;
  }

  countMessages(messages: Message[], model: string): number {
    let total = 0;
    for (const msg of messages) {
      total += 4; // 消息结构开销
      total += this.count(msg.role, model);
      total += this.count(
        typeof msg.content === 'string' ? msg.content : JSON.stringify(msg.content),
        model
      );
    }
    total += 2; // 对话结构开销
    return total;
  }

  dispose() {
    for (const encoder of this.encoders.values()) encoder.free();
    this.encoders.clear();
  }
}

// 方案 B：轻量级估算（不引入依赖）
function estimateTokens(text: string): number {
  const chineseChars = (text.match(/[一-鿿]/g) || []).length;
  const otherChars = text.length - chineseChars;
  return Math.ceil(chineseChars / 1.5 + otherChars / 4);
}
```

**2. 上下文裁剪策略：**

```typescript
class ContextManager {
  private counter = new TokenCounter();
  private config: { maxTokens: number; reserveForOutput: number; systemPromptTokens: number; };

  get budget(): number {
    return this.config.maxTokens - this.config.reserveForOutput - this.config.systemPromptTokens;
  }

  // 策略1：滑动窗口
  slidingWindow(messages: Message[], model: string): Message[] {
    const result: Message[] = [];
    let tokenCount = 0;
    for (let i = messages.length - 1; i >= 0; i--) {
      const msgTokens = this.counter.countMessages([messages[i]], model);
      if (tokenCount + msgTokens > this.budget) break;
      tokenCount += msgTokens;
      result.unshift(messages[i]);
    }
    return result;
  }

  // 策略2：智能裁剪（保留首轮+关键消息+最新消息）
  smartTrim(messages: Message[], model: string): Message[] {
    const keyMessages = messages.filter((m, i) => 
      i < 2 || m.role === 'tool' || 
      (typeof m.content === 'string' && m.content.includes('记住'))
    );
    let usedTokens = this.counter.countMessages(keyMessages, model);
    
    const recentMessages: Message[] = [];
    for (let i = messages.length - 1; i >= 0; i--) {
      if (keyMessages.includes(messages[i])) continue;
      const msgTokens = this.counter.countMessages([messages[i]], model);
      if (usedTokens + msgTokens > this.budget) break;
      usedTokens += msgTokens;
      recentMessages.unshift(messages[i]);
    }

    return [...keyMessages, ...recentMessages]
      .sort((a, b) => messages.indexOf(a) - messages.indexOf(b));
  }

  // 策略3：摘要压缩
  async summarizeAndTrim(
    messages: Message[], model: string,
    summarizer: (text: string) => Promise<string>
  ): Promise<Message[]> {
    if (messages.length <= 6) return messages;
    const oldContent = messages.slice(0, -6).map(m => `${m.role}: ${m.content}`).join('\n');
    const summary = await summarizer(oldContent);
    return [
      { role: 'system' as const, content: `之前对话的摘要：\n${summary}` },
      ...messages.slice(-6)
    ];
  }
}
```

---

**Level 3 - 深度洞察（面试加分）：**

- **tiktoken在浏览器端的包体积问题：** tiktoken的WASM版本约4MB，对前端应用来说太大了。生产中通常在后端做精确计数，前端只做轻量估算用于UI提示（如显示上下文使用率进度条）。
- **不同模型的Tokenizer差异：** Claude用自己的tokenizer，和OpenAI的不一样。同一段中文文本，在GPT-4o和Claude中的token数可能差20%。如果你的产品支持多模型切换，需要按模型分别计算。
- **图片消息的Token计算：** OpenAI对图片的Token计算取决于分辨率和detail参数。一张高分辨率图片可能消耗几千token。图片多了上下文很快就满了。
- **预留输出空间：** 上下文限制是输入+输出的总量。如果模型最大128K，你的输入用了125K，那输出最多3K个token——可能一段话都说不完。通常预留4096-8192给输出。

---

**最佳面试回答：**

> Token管理分两块：计数和裁剪。
>
> **计数方面：** 精确计数用tiktoken（但WASM版4MB太大，建议后端做精确计数），前端用轻量估算——中文约1 token/1.5字符、英文约1 token/4字符，用于UI上的上下文使用率提示。
>
> **裁剪策略：** 按复杂度递增有三种。最简单的滑动窗口，从最新消息向前累加直到预算用完；智能裁剪，保留首轮对话（通常有重要背景）+ 工具调用结果 + 最新N轮；最完善的摘要压缩，用LLM把旧消息总结成一段摘要，用摘要替换原始历史。
>
> 工程上有两个关键：第一，预留4096-8192 token给输出，不能把上下文填满；第二，不同模型的tokenizer不一样，同一段文本在GPT和Claude中token数可能差20%，多模型产品需要分别计算。

---

<a id="题目8"></a>
## 题目 8：错误处理与重试策略

### 题目

> LLM API 调用会遇到各种错误。请设计一套完整的错误处理与重试策略，覆盖：错误分类、重试判断、退避算法、用户体验处理。

### 考察意图

- 考察生产级别的错误处理意识
- 评估对 LLM API 特有错误场景的理解

**一句话核心：** 先分类（可重试 vs 不可重试），可重试的用指数退避+抖动自动重试，不可重试的翻译成用户能理解的提示。

---

**Level 1 - 通俗理解：**

LLM API的错误处理就像开车遇到路障：
- **429限速**：交通管制，等一会儿再走 → 自动等待重试
- **500服务器错误**：路上有坑，换条路试试 → 切换模型重试
- **400请求格式错**：你走错路了，不能重试，需要改路线 → 提示用户修改
- **401认证失败**：你没驾照，不让上路 → 提示用户检查配置

关键策略是**指数退避**——第一次等1秒，第二次等2秒，第三次等4秒...加上**抖动（Jitter）**——在等待时间上加随机偏移，避免所有人同时重试（惊群效应）。

---

**Level 2 - 技术细节：**

**1. 错误分类：**

```typescript
enum LLMErrorType {
  // 可重试
  RATE_LIMITED = 'RATE_LIMITED',           // 429
  SERVER_ERROR = 'SERVER_ERROR',           // 500/502/503
  NETWORK_ERROR = 'NETWORK_ERROR',
  TIMEOUT = 'TIMEOUT',
  STREAM_INTERRUPTED = 'STREAM_INTERRUPTED',
  // 不可重试
  AUTH_ERROR = 'AUTH_ERROR',               // 401/403
  CONTEXT_TOO_LONG = 'CONTEXT_TOO_LONG',   // 400
  CONTENT_FILTERED = 'CONTENT_FILTERED',
  INVALID_REQUEST = 'INVALID_REQUEST',
  QUOTA_EXCEEDED = 'QUOTA_EXCEEDED',
  UNKNOWN = 'UNKNOWN',
}

class LLMError extends Error {
  constructor(
    public type: LLMErrorType,
    public statusCode: number | null,
    public retryable: boolean,
    public retryAfter: number | null,
    message: string
  ) { super(message); }

  static fromResponse(response: Response, body?: any): LLMError {
    const status = response.status;
    const retryAfter = response.headers.get('Retry-After');
    const retryMs = retryAfter ? parseInt(retryAfter) * 1000 : null;

    switch (status) {
      case 429: return new LLMError(LLMErrorType.RATE_LIMITED, status, true, retryMs, `Rate limited`);
      case 400:
        if (body?.error?.code === 'context_length_exceeded')
          return new LLMError(LLMErrorType.CONTEXT_TOO_LONG, status, false, null, '上下文超限');
        if (body?.error?.code === 'content_policy_violation')
          return new LLMError(LLMErrorType.CONTENT_FILTERED, status, false, null, '内容被拦截');
        return new LLMError(LLMErrorType.INVALID_REQUEST, status, false, null, '请求格式错误');
      case 401: case 403:
        return new LLMError(LLMErrorType.AUTH_ERROR, status, false, null, 'API认证失败');
      case 500: case 502: case 503:
        return new LLMError(LLMErrorType.SERVER_ERROR, status, true, null, '服务暂时不可用');
      default:
        return new LLMError(LLMErrorType.UNKNOWN, status, status >= 500, null, `未知错误: ${status}`);
    }
  }
}
```

**2. 指数退避重试器：**

```typescript
class RetryableStreamClient {
  private config = { maxRetries: 3, initialDelayMs: 1000, maxDelayMs: 30000, backoffMultiplier: 2, jitterFactor: 0.3 };

  async *streamWithRetry(request: ChatRequest, provider: LLMProvider): AsyncGenerator<StreamChunk> {
    let lastError: LLMError | null = null;

    for (let attempt = 0; attempt <= this.config.maxRetries; attempt++) {
      try {
        if (attempt > 0) {
          const delay = this.calculateDelay(attempt, lastError?.retryAfter);
          yield { type: 'text' as const, text: '', raw: { retrying: true, attempt, delay } };
          await new Promise(resolve => setTimeout(resolve, delay));
        }
        for await (const chunk of provider.streamChat(request)) { yield chunk; }
        return;
      } catch (error) {
        lastError = error instanceof LLMError ? error
          : new LLMError(LLMErrorType.UNKNOWN, null, true, null, String(error));
        if (!lastError.retryable || attempt === this.config.maxRetries) {
          yield { type: 'error', error: lastError };
          return;
        }
      }
    }
  }

  private calculateDelay(attempt: number, retryAfterMs: number | null): number {
    if (retryAfterMs) return retryAfterMs;
    const baseDelay = this.config.initialDelayMs * Math.pow(this.config.backoffMultiplier, attempt - 1);
    const jitter = baseDelay * this.config.jitterFactor * (Math.random() * 2 - 1);
    return Math.min(baseDelay + jitter, this.config.maxDelayMs);
  }
}
```

**3. 用户体验层面的错误提示：**

```typescript
function getErrorMessage(error: LLMError) {
  const map: Record<string, { title: string; action: string; showRetry: boolean }> = {
    RATE_LIMITED: { title: '请求过于频繁', action: '稍后自动重试...', showRetry: false },
    CONTEXT_TOO_LONG: { title: '对话太长了', action: '开启新对话', showRetry: false },
    CONTENT_FILTERED: { title: '内容被过滤', action: '修改消息', showRetry: false },
    NETWORK_ERROR: { title: '网络连接失败', action: '重试', showRetry: true },
    SERVER_ERROR: { title: '服务暂时不可用', action: '重试', showRetry: true },
  };
  return map[error.type] || { title: '出了点问题', action: '重试', showRetry: true };
}
```

---

**Level 3 - 深度洞察（面试加分）：**

- **上下文过长的降级重试：** 400 context_length_exceeded虽然不可重试，但可以在应用层做降级——自动裁剪历史消息后重试。这相当于把「不可重试错误」转化为「需要修改参数后重试」。
- **熔断器模式（Circuit Breaker）：** 当某个模型连续失败5次后，自动「熔断」——一段时间内不再发请求给它，切换到备选模型。过一段时间再「半开」测试是否恢复。这和前端的图片懒加载失败重试逻辑类似。
- **流中断的特殊处理：** 流式传输中途网络断开，已接收的部分应该保留，不要全部丢弃。可以用continuation prompt从断点续传。
- **尊重Retry-After响应头：** 429错误通常会返回Retry-After头告诉你应该等多久。优先使用服务端建议的等待时间，而不是自己的指数退避时间。

---

**最佳面试回答：**

> 我的错误处理策略分三步：分类、重试、降级。
>
> **分类：** 先把错误分成可重试（429限流、500服务器错误、网络超时）和不可重试（401认证失败、上下文过长、内容被审核拦截）。
>
> **重试：** 可重试错误用指数退避+随机抖动——1秒→2秒→4秒递增，加随机偏移避免惊群效应。优先尊重服务端的Retry-After响应头。最多重试3次。
>
> **降级：** 上下文过长不是简单的「不可重试」——可以自动裁剪历史消息后重试。连续失败多次触发熔断器，切换到备选模型。流中断时保留已接收内容，不全部丢弃。
>
> 前端UX也很重要：可重试错误自动重试不打扰用户，不可重试错误翻译成用户能理解的提示（「对话太长了，开启新对话」而不是「400 context_length_exceeded」）。

---

<a id="题目9"></a>
## 题目 9：流式输出中的工具调用（Tool Use）事件处理

### 题目

> 在流式场景下，模型可能在生成文本的过程中穿插工具调用请求。请描述流式输出中 Tool Use 的完整事件流，以及前端实现方案。

### 考察意图

- 这是 AI Agent 开发的核心能力
- 考察复杂异步流程的编排能力

**一句话核心：** 文本和工具调用在流中交替出现，前端需要状态机来管理：流式拼接参数JSON → 执行工具 → 把结果发回LLM → 继续生成。

---

**Level 1 - 通俗理解：**

想象你在和一个助手对话，他说到一半突然说「等一下，让我查个数据」：

1. 助手开始说话：「让我帮你查一下天气...」（文本流）
2. 助手暂停说话，开始查询：「调用天气API，参数是北京」（工具调用开始）
3. 参数一点点到达：先来`{"ci`，再来`ty":"北京"}`（参数流式拼接）
4. 工具执行完毕：天气API返回结果
5. 把结果告诉助手，助手继续说话：「北京今天晴天，25度...」

整个过程就是一个循环（Agent Loop）：文本→工具调用→执行→结果→继续文本→可能又有工具调用...直到助手说完。

---

**Level 2 - 技术细节：**

**1. Tool Use 事件流全景：**

```
用户消息 → LLM 开始思考
  ↓
[text] "让我帮你查一下天气"
  ↓
[tool_call_start] { id: "call_1", name: "get_weather", arguments: "" }
[tool_call_delta] { arguments: '{"ci' }
[tool_call_delta] { arguments: 'ty":"北京"}' }
[tool_call_end]
  ↓
[tool_call_start] { id: "call_2", name: "get_time", arguments: "" }
[tool_call_delta] { arguments: '{"timezone":"Asia/Shanghai"}' }
[tool_call_end]
  ↓
[message_end] finish_reason: "tool_calls"
  ↓
前端并行执行两个工具 → 拿到结果
  ↓
前端发送工具结果 → LLM 继续生成
  ↓
[text] "北京现在的天气是..."
[message_end] finish_reason: "stop"
```

**2. 流式工具调用处理器：**

```typescript
interface ToolCall {
  id: string;
  name: string;
  arguments: string;
  status: 'streaming' | 'ready' | 'executing' | 'done' | 'error';
  result?: string;
}

class StreamToolCallHandler {
  private toolCalls = new Map<string, ToolCall>();
  private currentToolCallId: string | null = null;

  processChunk(chunk: StreamChunk) {
    switch (chunk.type) {
      case 'text': return { type: 'text', text: chunk.text };
      case 'tool_call': {
        const tc = chunk.toolCall!;
        if (tc.id && !this.toolCalls.has(tc.id)) {
          this.currentToolCallId = tc.id;
          this.toolCalls.set(tc.id, { id: tc.id, name: tc.name, arguments: '', status: 'streaming' });
        }
        if (this.currentToolCallId) {
          const existing = this.toolCalls.get(this.currentToolCallId)!;
          existing.arguments += tc.arguments || '';
          if (tc.name) existing.name = tc.name;
        }
        return { type: 'tool_update', toolCall: { ...this.toolCalls.get(this.currentToolCallId!)! } };
      }
      case 'done': {
        const pending = Array.from(this.toolCalls.values()).filter(tc => tc.status === 'streaming');
        if (pending.length > 0) {
          pending.forEach(tc => { tc.status = 'ready'; });
          return { type: 'tools_ready', toolCalls: pending };
        }
        return null;
      }
      default: return null;
    }
  }
}
```

**3. 完整 Agent Loop：**

```typescript
class AgentLoop {
  private provider: LLMProvider;
  private tools: Map<string, (args: any) => Promise<string>>;
  private maxIterations = 10;

  async *run(messages: UnifiedMessage[]): AsyncGenerator<StreamChunk> {
    let currentMessages = [...messages];
    let iteration = 0;

    while (iteration < this.maxIterations) {
      iteration++;
      const handler = new StreamToolCallHandler();
      let hasToolCalls = false;

      for await (const chunk of this.provider.streamChat({
        model: 'gpt-4o', messages: currentMessages,
        tools: this.getToolDefinitions(),
      })) {
        const processed = handler.processChunk(chunk);
        if (processed?.type === 'text') yield chunk;
        else if (processed?.type === 'tool_update') yield { type: 'tool_call' as const, toolCall: processed.toolCall! };
        else if (processed?.type === 'tools_ready') hasToolCalls = true;
      }

      if (!hasToolCalls) break;

      // 并行执行所有工具
      const toolCalls = handler.getToolCalls().filter(tc => tc.status === 'ready');
      currentMessages.push({ role: 'assistant', content: '' } as any);

      const results = await Promise.allSettled(
        toolCalls.map(async (tc) => {
          const fn = this.tools.get(tc.name);
          if (!fn) throw new Error(`Unknown tool: ${tc.name}`);
          return { id: tc.id, result: await fn(JSON.parse(tc.arguments)) };
        })
      );

      for (const result of results) {
        currentMessages.push({
          role: 'tool',
          content: result.status === 'fulfilled' ? result.value.result : `Error: ${result.reason}`,
          toolCallId: result.status === 'fulfilled' ? result.value.id : toolCalls[results.indexOf(result)].id,
        });
      }
    }
  }
}
```

**4. UI 状态展示：**

```
┌─────────────────────────────────────┐
│ 让我帮你查一下相关信息...              │
│ ┌─── 正在调用工具 ─────────────────┐ │
│ │ [完成] get_weather("北京") → 晴25°│ │
│ │ [执行中] search_web("AI新闻")     │ │
│ └────────────────────────────────┘ │
│ (等待工具结果后继续生成...)            │
└─────────────────────────────────────┘
```

---

**Level 3 - 深度洞察（面试加分）：**

- **参数JSON的流式拼接是难点：** 工具调用的参数是逐块到达的JSON片段（如先来`{"ci`，再来`ty":"北京"}`），不能在每个片段到达时就解析。要等`tool_call_end`后才能`JSON.parse`完整的参数字符串。
- **Claude和OpenAI的Tool Use事件结构不同：** OpenAI把tool_calls放在choice.delta中，Claude用content_block_start/delta/stop事件系统。统一适配层需要把两者都转换为一致的tool_call事件序列。
- **Human-in-the-loop：** 某些危险工具（如发邮件、删除数据）在执行前应该暂停，展示「确认执行？」的弹窗让用户审批。这需要在Agent Loop中加入中断点。
- **并行工具执行是优化关键：** 当LLM同时请求调用多个工具（如查天气和查航班），用`Promise.allSettled`并行执行，延迟只取决于最慢的那个，而不是所有工具的延迟之和。

---

**最佳面试回答：**

> 流式Tool Use是Agent开发的核心。完整事件流是：文本 → 工具调用开始 → 参数流式拼接 → 调用结束 → 前端执行工具 → 结果返回LLM → 继续生成。这个循环可能重复多次，就是Agent Loop。
>
> 技术实现的几个关键点：第一，参数JSON是流式拼接的，不能每个chunk都parse，要等完整了再解析；第二，多个工具调用用Promise.allSettled并行执行，一个失败不影响其他的；第三，Claude和OpenAI的事件结构不同，需要在适配层统一。
>
> UI方面，我会在消息区域中嵌入工具调用状态卡片，展示每个工具的名称、参数、执行状态（等待/执行中/完成/失败）和结果。对于危险操作（如发邮件），加Human-in-the-loop确认弹窗。
>
> 防无限循环方面，设置maxIterations硬限制，超过就停止并告知用户。

---

<a id="题目10"></a>
## 题目 10：生产环境的可靠性保障

### 题目

> 假设你负责一个日活 10 万用户的 AI 对话产品，需要保证 LLM 对接链路的高可用性。请从多模型Fallback、请求队列与限流、健康检查与告警、用户体验降级等维度展开讨论。

### 考察意图

- 最高难度的架构题，考察全局视野
- 评估从"能用"到"稳定可用"的工程成熟度

**一句话核心：** 四层保障——Fallback切换（熔断器模式）+ 限流队列 + 健康监控告警 + 分级降级（从换模型到关功能到用缓存）。

---

**Level 1 - 通俗理解：**

把AI对话产品的可靠性想象成一家医院的运作：
- **多模型Fallback**：主治医生（GPT-4o）请假了，立刻安排副主任（Claude）顶上，实在不行找住院医生（GPT-4o-mini）
- **限流队列**：门诊不能无限接患者，超过容量就排队等候
- **健康监控**：每天检查各科室的「出诊率」「误诊率」「等待时间」，异常就告警
- **分级降级**：正常时提供全套检查；高峰期简化流程；极端情况只提供急诊

---

**Level 2 - 技术细节：**

**1. 多模型 Fallback（熔断器模式）：**

```typescript
class ModelFallbackManager {
  private failureCounts = new Map<string, number>();
  private circuitBreakers = new Map<string, { state: 'closed' | 'open' | 'half-open'; openedAt: number }>();
  private config: { primary: string; fallbacks: string[]; failoverThreshold: number; recoveryCheckInterval: number };

  getAvailableModel(): string {
    const allModels = [this.config.primary, ...this.config.fallbacks];
    for (const model of allModels) {
      const breaker = this.circuitBreakers.get(model)!;
      if (breaker.state === 'closed') return model;
      if (breaker.state === 'open' && Date.now() - breaker.openedAt > this.config.recoveryCheckInterval) {
        breaker.state = 'half-open';
        return model;
      }
    }
    return this.config.primary; // 全部不可用，强制尝试主模型
  }

  recordSuccess(model: string) {
    this.failureCounts.set(model, 0);
    this.circuitBreakers.get(model)!.state = 'closed';
  }

  recordFailure(model: string) {
    const count = (this.failureCounts.get(model) || 0) + 1;
    this.failureCounts.set(model, count);
    if (count >= this.config.failoverThreshold) {
      const breaker = this.circuitBreakers.get(model)!;
      breaker.state = 'open';
      breaker.openedAt = Date.now();
    }
  }
}
```

**2. 请求队列与限流：**

```typescript
class RequestQueue {
  private queue: Array<{ resolve: Function; reject: Function; request: ChatRequest }> = [];
  private activeRequests = 0;
  private maxConcurrent = 5;
  private requestsPerMinute = 30;
  private requestTimestamps: number[] = [];

  async enqueue(request: ChatRequest) {
    await this.waitForRateLimit();
    if (this.activeRequests >= this.maxConcurrent) {
      return new Promise((resolve, reject) => {
        this.queue.push({ resolve, reject, request });
      });
    }
    return this.execute(request);
  }

  private async waitForRateLimit() {
    const now = Date.now();
    this.requestTimestamps = this.requestTimestamps.filter(ts => now - ts < 60000);
    if (this.requestTimestamps.length >= this.requestsPerMinute) {
      const waitTime = 60000 - (now - this.requestTimestamps[0]);
      if (waitTime > 0) await new Promise(r => setTimeout(r, waitTime));
    }
  }
}
```

**3. 用户体验分级降级：**

```typescript
const DEGRADATION_LEVELS = {
  normal:   { model: 'gpt-4o',      maxTokens: 4096, features: ['streaming', 'tool_use', 'vision', 'markdown'] },
  light:    { model: 'gpt-4o-mini', maxTokens: 2048, features: ['streaming', 'tool_use', 'markdown'],
              userNotice: '当前使用快速模式' },
  moderate: { model: 'gpt-4o-mini', maxTokens: 1024, features: ['streaming', 'markdown'],
              userNotice: '部分高级功能暂时不可用' },
  severe:   { model: 'gpt-4o-mini', maxTokens: 512,  features: ['markdown'],
              userNotice: '服务压力较大，响应可能较慢', queueEnabled: true },
  critical: { model: null, features: [],
              userNotice: 'AI服务暂时不可用，正在修复', useCachedResponses: true },
};
```

**4. 健康监控关键指标：**

```typescript
interface LLMRequestLog {
  traceId: string;
  model: string;
  latencyMs: number;
  firstTokenLatencyMs: number; // TTFT
  promptTokens: number;
  completionTokens: number;
  success: boolean;
  errorType?: string;
  retryCount: number;
  fallbackUsed: boolean;
}
```

**整体架构图：**

```
┌─────────────┐     ┌──────────────┐     ┌─────────────────┐
│   前端 UI    │────▶│  请求队列     │────▶│   Fallback      │
│  (React/Vue) │     │  + 限流       │     │   Manager       │
└─────────────┘     └──────────────┘     └────────┬────────┘
                                                   │
                    ┌──────────────┐     ┌─────────▼────────┐
                    │  健康监控     │◀────│   Provider        │
                    │  + 告警       │     │   Router          │
                    └──────────────┘     └─────────┬────────┘
                                                   │
                    ┌──────────┬──────────┬─────────┘
                    ▼          ▼          ▼
               ┌────────┐ ┌────────┐ ┌────────┐
               │ OpenAI │ │ Claude │ │  Qwen  │
               └────────┘ └────────┘ └────────┘
```

---

**Level 3 - 深度洞察（面试加分）：**

- **TTFT（Time to First Token）是最关键的体验指标：** 用户等待第一个字出现的时间直接决定了「感知速度」。P95 TTFT > 5秒时用户会开始怀疑系统是否在工作。
- **成本控制也是可靠性的一部分：** 10万日活 × 平均5轮对话 × 每轮1000 token = 每天5亿token。如果不监控和优化，一个月的API费用可能上百万。降级到更便宜的模型不仅是功能降级，也是成本控制。
- **合规要求：** 数据不出境（需要用国内模型或API代理）、敏感信息脱敏（用户输入中的身份证号、手机号等需要在发送给LLM前掩码处理）、审计日志（所有AI交互记录需要保留N天）。
- **A/B测试框架：** 不同用户使用不同模型，对比效果和成本。这需要在Router层支持按用户ID分流。

---

**最佳面试回答：**

> 日活10万的AI产品可靠性保障，我的方案是四层架构：
>
> **第一层，多模型Fallback：** 用熔断器模式管理——主模型连续失败N次后自动熔断，切换到备选模型。一段时间后半开状态测试恢复。优先级链路是GPT-4o → Claude → Qwen-Max。
>
> **第二层，请求队列与限流：** 客户端侧控制并发数和每分钟请求数，超过阈值排队等待。避免把LLM API打爆。
>
> **第三层，健康监控与告警：** 核心指标是TTFT（首Token时间）、P95延迟、错误率。TTFT是用户体验最直接的感知——P95超过5秒就要告警。
>
> **第四层，分级降级：** 5个等级——正常→轻度降级（切小模型）→中度（关高级功能）→严重（非流式+排队）→完全降级（缓存/预设回复）。每个级别对应不同的用户提示。
>
> 还有两个容易忽略的点：成本控制（10万日活每天可能消耗5亿token，需要实时监控），以及合规（敏感信息脱敏、数据不出境、审计日志）。

---

## 学习要点总结

| 核心概念 | 一句话记忆 | 面试常追问 |
|---------|-----------|----------|
| SSE vs WebSocket | LLM首选SSE，单向推送天然匹配 | 为什么不用EventSource？ |
| 多模型API差异 | Claude的system在顶层，max_tokens必填 | 怎么统一适配？ |
| 流式解析 | TextDecoder stream模式 + RAF批量更新 | UTF-8截断怎么处理？ |
| Markdown流式渲染 | 安全前缀解析 + morphdom diff更新 | 代码块高亮的性能问题？ |
| AbortController | signal控制fetch和reader，区分AbortError | 组件卸载时怎么清理？ |
| 多模型封装 | Provider模式 + Router注册中心 | 怎么处理模型特有参数？ |
| Token管理 | 精确用tiktoken，估算用字符比例 | 图片消息怎么计算？ |
| 错误重试 | 分类+指数退避+抖动+尊重Retry-After | 熔断器模式怎么做？ |
| 流式Tool Use | 参数流式拼接+并行执行+Agent Loop | Claude和OpenAI的差异？ |
| 生产可靠性 | Fallback+限流+监控+分级降级 | TTFT为什么最重要？ |

---

*本面试文档已按「由浅入深」三级结构重新组织，代码示例均为生产级可用代码。建议结合IDE边看边练，尤其是SSE解析、AbortController、多模型适配三个核心模块。*
