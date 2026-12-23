<h1 align="center">Ziya Özgül</h1>

<p align="center">
  <b>AI engineer</b><br/>
  <i>I build AI-native apps for phones and the web, from the first screen to the store release.</i><br/>
  <sub>ANKARA, TR</sub>
</p>

<p align="center">
  <a href="https://xn--ziya-zgl-r4a6d.com">ziya-özgül.com</a> &nbsp;·&nbsp; <a href="https://xn--ziya-zgl-r4a6d.com/cv">cv</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/ziyaozguldeveloper">linkedin</a>
</p>

<br/>

### AI work

**Themis**: a legal assistant for Turkish lawyers. It turns a case into a tree of steps with calculated deadlines, and a draft cannot be signed until every citation in it has been checked.

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart LR
  case[case file] --> tree[steps and deadlines]
  law[(9 codes<br/>4,307 court decisions)] --> search[pgvector search]
  tree --> draft
  search --> draft[draft<br/>claude · openai]
  draft --> check{every citation<br/>checked?}
  check -- yes --> sign[ready to sign]
  check -- no --> draft
```

> Tested with a lawyer on their real case files. Most of what broke wasn't the prompts. It was how Turkish words got split before retrieval.

**[Turkish Legal RAG](https://github.com/ZiyaOzgul/rag-mcp-project)**: an open-source MCP server that lets assistants such as Claude Code search Turkish law on local models. It refused 96% of 25 trap questions about laws outside its sources.

| right source ranked first | 75 questions, 654 passages |
|:--|--:|
| vector search | 26.7% |
| keyword search | 48.0% |
| both combined | 62.7% |
| **with reordering** | **68.0%** |

<br/>

### apps

<table>
  <tr>
    <td width="50%" valign="top">
      <b>Physio</b><br/>
      <sub>3D ANATOMY ATLAS · MOBILE</sub><br/><br/>
      More than 3,000 structures you can rotate, peel back and tap, with quizzes and timed spot exams.<br/><br/>
      <sub><code>react native</code> <code>three.js</code> <code>typescript</code></sub>
    </td>
    <td width="50%" valign="top">
      <b>Nixara</b><br/>
      <sub>AI ASTROLOGY · <a href="https://play.google.com/store/apps/details?id=com.anonymous.horoscope">GOOGLE PLAY</a></sub><br/><br/>
      Natal charts, palm reading and daily insights written by Claude. Designed, built and released by me.<br/><br/>
      <sub><code>react native</code> <code>claude</code> <code>convex</code> <code>clerk</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>Shapely</b><br/>
      <sub>AI WRITING APP · <a href="https://github.com/ZiyaOzgul/Shapely">CODE</a></sub><br/><br/>
      Rewrites, summarizes and restyles any text. Works in five languages, with subscriptions.<br/><br/>
      <sub><code>react native</code> <code>gpt-4o</code> <code>gemini</code> <code>next.js</code></sub>
    </td>
    <td width="50%" valign="top">
      <b>Cafe POS</b><br/>
      <sub>WINDOWS + MOBILE + WEB</sub><br/><br/>
      In daily use at the till. Keeps working offline and syncs when the connection returns.<br/><br/>
      <sub><code>electron</code> <code>react native</code> <code>next.js</code> <code>supabase</code></sub>
    </td>
  </tr>
</table>

<sub>also made for myself: a gym tracker, and an app for my cat's food, water, vet visits and vaccines.</sub>

<br/>

### the road so far

```mermaid
%%{init: {'theme': 'neutral', 'gitGraph': {'mainBranchName': 'web', 'showCommitLabel': true}}}%%
gitGraph
  commit id: "2021 · react, next.js"
  commit id: "10+ freelance clients"
  branch embedded
  commit id: "2022 · takosan"
  checkout web
  branch mobile
  commit id: "2023 · bites"
  branch ai
  commit id: "2024 · nixara" type: HIGHLIGHT
  commit id: "2026 · shapely" type: HIGHLIGHT
  commit id: "2026 · themis" type: HIGHLIGHT
  checkout web
  merge mobile id: "2026 · cafe pos"
  checkout mobile
  commit id: "2026 · physio"
  checkout ai
  commit id: "2026 · legal rag" type: HIGHLIGHT
```

<sub>highlighted commits have a language model or retrieval inside.</sub>

<br/>

### tools

| | |
|:--|:--|
| <sub>AI</sub> | <kbd>Claude</kbd> <kbd>OpenAI</kbd> <kbd>Gemini</kbd> <kbd>RAG</kbd> <kbd>MCP</kbd> <kbd>pgvector</kbd> <kbd>agents</kbd> |
| <sub>LANGUAGES</sub> | <kbd>TypeScript</kbd> <kbd>JavaScript</kbd> <kbd>Python</kbd> <kbd>SQL</kbd> <kbd>Dart</kbd> |
| <sub>MOBILE & DESKTOP</sub> | <kbd>React Native</kbd> <kbd>Expo</kbd> <kbd>Flutter</kbd> <kbd>Electron</kbd> |
| <sub>WEB</sub> | <kbd>React</kbd> <kbd>Next.js</kbd> <kbd>Node.js</kbd> <kbd>Express</kbd> <kbd>Tailwind</kbd> |
| <sub>DATA</sub> | <kbd>PostgreSQL</kbd> <kbd>Supabase</kbd> <kbd>Firebase</kbd> <kbd>Convex</kbd> <kbd>MongoDB</kbd> <kbd>MySQL</kbd> |
| <sub>3D</sub> | <kbd>Three.js</kbd> <kbd>React Three Fiber</kbd> |
| <sub>EVERY DAY</sub> | <kbd>Claude Code</kbd> <kbd>Cursor</kbd> <kbd>Docker</kbd> <kbd>Git</kbd> <kbd>n8n</kbd> |

<br/>

<img src="https://raw.githubusercontent.com/ZiyaOzgul/ZiyaOzgul/main/github-isocalendar.svg" alt="contribution calendar" width="100%"/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ZiyaOzgul/ZiyaOzgul/output/github-contribution-grid-snake-dark.svg"/>
  <img alt="contribution snake" src="https://raw.githubusercontent.com/ZiyaOzgul/ZiyaOzgul/output/github-contribution-grid-snake.svg" width="100%"/>
</picture>
