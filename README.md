<h1 align="center">Hi, I'm Peta Mashub</h1>

<p align="center">
  <a href="https://github.com/pmashubb2005-cell">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=2EA44F&center=true&vCenter=true&width=720&lines=Open-source+contributor+targeting+GSoC+2027;Contributing+to+Rocket.Chat+%26+Sugar+Labs;Building+Apps+with+TypeScript+%26+Apps-Engine;Full-Stack+Web+%26+Applied+AI%2FML+Developer" alt="Typing intro">
  </a>
</p>

<p align="center">
  <b>I build clean full-stack TypeScript apps and practical AI/ML tools, contributing to Rocket.Chat and Sugar Labs ahead of GSoC 2027.</b><br>
  CS Undergrad @ IIIT Kottayam &middot; India
</p>

<p align="center">
  <a href="https://open.rocket.chat/direct/mashub.peta"><img src="https://img.shields.io/badge/Rocket.Chat-@mashub.peta-F5455C?style=for-the-badge&logo=rocket.chat&logoColor=white" alt="Rocket.Chat"></a>
  <a href="https://github.com/pmashubb2005-cell/rc-quick-note-app"><img src="https://img.shields.io/badge/Featured_App-Quick_Note-2EA44F?style=for-the-badge&logo=typescript&logoColor=white" alt="Quick Note App"></a>
  <a href="mailto:p.mashubb2005@gmail.com"><img src="https://img.shields.io/badge/Email-Contact_Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

### What I'm doing right now

- **GSoC 2027 preparation with Rocket.Chat & Sugar Labs** — contributing to `RocketChat/EmbeddedChat` (stabilization, defensive React fixes, AI adapter security) and `sugarlabs/musicblocks` (small-screen responsive UI & Cypress E2E tests).
- **Quick Note (`rc-quick-note-app` `v0.2.1`)** — building a TypeScript Rocket.Chat App with `/quicknote` slash commands and an interactive UIKit modal (auto-clear input, inline edit/delete), live-verified on Rocket.Chat 6.4.8 with MongoDB persistence and green CI.

---

### Open-source work

| Project | What I did | Links |
|---|---|---|
| <img src="https://github.com/sugarlabs.png" width="16"> **Sugar Labs Music Blocks** | Fixed mobile language dropdown clipping (`<= 768px`) with viewport-capped scrolling, added a Cypress viewport E2E spec (including `375×320` short-screen & animation checks), and passed all 22 CI checks. **Merged into `master`!** | **[#12022 (Merged)](https://github.com/sugarlabs/musicblocks/pull/12022)** |
| <img src="https://github.com/RocketChat.png" width="16"> **Rocket.Chat EmbeddedChat** | Moved the Gemini API key into the `x-goog-api-key` header, declared `date-fns` directly in `layout_editor`, and fixed empty `roles` / invalid date / missing username bugs in `UserInformation` (with unit tests). All 3 PRs peer-approved. Reviewed `#1527`, `#1600` (caught a `ChatBody.js` bypass bug, fixed & approved), and `#1601`. | [#1541](https://github.com/RocketChat/EmbeddedChat/pull/1541) [#1567](https://github.com/RocketChat/EmbeddedChat/pull/1567) [#1604](https://github.com/RocketChat/EmbeddedChat/pull/1604) [reviews #1600](https://github.com/RocketChat/EmbeddedChat/pull/1600#pullrequestreview-6555563763) [#1601](https://github.com/RocketChat/EmbeddedChat/pull/1601) [#1527](https://github.com/RocketChat/EmbeddedChat/pull/1527#issuecomment-8113921169) |
| <img src="https://github.com/sktime.png" width="16"> **sktime** | Updated the time series regression extension template to match `BaseRegressor` and current constructor hooks (`__dynamic_tags__`, `__post_init__`), removed classifier-only `_predict_proba` and tags, and fixed docstring typos. | [#12519](https://github.com/sktime/sktime/pull/12519) |
| <img src="https://github.com/scipy.png" width="16"> **SciPy** | Added a tested 2-D spectrum and `hfft2` round-trip docstring example for `scipy.fft.ihfft2` to replace a trivial input example after reviewer feedback. | [#27408](https://github.com/scipy/scipy/pull/27408) |
| <img src="https://github.com/humanai-foundation.png" width="16"> **HumanAI RenAIssance** | Extracted a pure `fuse_and_rerank` helper in `clip_reranking.py`, fixed an empty-prediction crash and hardcoded path separator, and added unit tests. | [#147](https://github.com/humanai-foundation/RenAIssance/pull/147) |

<sub>`sugarlabs/musicblocks#12022` is merged; other PRs are open and awaiting maintainer review.</sub>

---

### Things I built

<table>
<tr>
<td width="33%" valign="top">

**[rc-quick-note-app](https://github.com/pmashubb2005-cell/rc-quick-note-app)**<br>
<sub>TypeScript &middot; Apps-Engine &middot; UIKit &middot; Docker</sub>

Rocket.Chat app (`v0.2.1`) with `/quicknote` slash commands and an interactive UIKit modal (auto-clear input, inline edit/delete, per-user persistence). Live-verified `v0.2.0` on Rocket.Chat 6.4.8, with 14 passing tests and green CI.

</td>
<td width="33%" valign="top">

**[StudyBuddy-new](https://github.com/pmashubb2005-cell/StudyBuddy-new)**<br>
<sub>TypeScript &middot; Web App</sub>

Modern TypeScript study assistant application designed to organize study workflows cleanly. Built as a full-stack iteration on the original Python `StudyBuddy` project.

</td>
<td width="33%" valign="top">

**[fake-news-detection-ml](https://github.com/pmashubb2005-cell/fake-news-detection-ml)**<br>
<sub>Python &middot; Machine Learning</sub>

End-to-end machine learning pipeline for classifying fake vs. real news articles in Python, built alongside other applied ML experiments in `ML-PROJECTS` and `SmartVision-AI`.

</td>
</tr>
</table>

---

### Tech I work with

**Languages** &nbsp;
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

**Web & Apps** &nbsp;
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Rocket.Chat](https://img.shields.io/badge/Rocket.Chat-F5455C?style=flat-square&logo=rocket.chat&logoColor=white)

**Tools & Infra** &nbsp;
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

---

### Ask me about

Building Rocket.Chat Apps with Apps-Engine &middot; contributing to `EmbeddedChat` &middot; TypeScript/React fundamentals &middot; getting started in open source for GSoC 2027

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/pmashubb2005-cell/pmashubb2005-cell/output/github-snake-dark.svg">
    <img src="https://raw.githubusercontent.com/pmashubb2005-cell/pmashubb2005-cell/output/github-snake.svg" alt="Contribution snake">
  </picture>
</p>

<p align="center"><sub>Building toward GSoC 2027 &mdash; reach out on <a href="https://open.rocket.chat/direct/mashub.peta">Rocket.Chat Open (@mashub.peta)</a> or <a href="mailto:p.mashubb2005@gmail.com">email</a>.</sub></p>

