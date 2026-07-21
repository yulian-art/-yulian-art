<!-- 粉黑系个人主页 README -->
<p align="center">
  <!-- 打字机效果的 hello world，粉黑配色 -->
  <span style="
    display: inline-block;
    font-size: 3rem;
    font-weight: bold;
    color: #ff69b4;
    background: #0d0d0d;
    padding: 0.2em 0.6em;
    border-radius: 12px;
    font-family: 'Courier New', monospace;
    overflow: hidden;
    white-space: nowrap;
    border-right: 0.15em solid #ff69b4;
    animation: typing 3s steps(11) 1s forwards, blink 0.75s step-end infinite;
    width: 0; /* 初始宽度为0，动画展开 */
    max-width: fit-content;
    margin: 0 auto;
  ">
    hello world
  </span>
</p>

<style>
  /* 定义打字机动画 */
  @keyframes typing {
    from { width: 0; }
    to { width: 100%; }
  }
  /* 光标闪烁动画 */
  @keyframes blink {
    from, to { border-color: transparent; }
    50% { border-color: #ff69b4; }
  }
  /* 全局背景与字体（可自定义） */
  body {
    background-color: #0d0d0d;
    color: #f0e6f6;
  }
  .quote {
    text-align: center;
    font-size: 1.4rem;
    color: #ffb6c1;
    font-style: italic;
    margin: 2rem 0;
    letter-spacing: 1px;
    background: #1a1a1a;
    padding: 1rem 2rem;
    border-radius: 30px;
    display: inline-block;
    backdrop-filter: blur(2px);
  }
  .lang-card {
    display: flex;
    justify-content: center;
    margin-top: 2rem;
  }
  /* 自适应移动端 */
  @media (max-width: 600px) {
    .quote { font-size: 1rem; padding: 0.8rem 1.2rem; }
    span[style*="font-size: 3rem"] { font-size: 2rem !important; }
  }
</style>

<!-- 名言区域（居中） -->
<p align="center">
  <span class="quote">
    “Water flows not for the first place,<br> but for the endless torrent.”
  </span>
</p>

<!-- 仓库语言统计卡片（居中） -->
<p align="center" class="lang-card">
  <a href="https://github.com/anuraghazra/github-readme-stats">
    <img 
      src="https://github-readme-stats.vercel.app/api/top-langs/?username=yourusername&layout=compact&theme=dark&title_color=ff69b4&text_color=ffb6c1&bg_color=0d0d0d&hide_border=true" 
      alt="Top Languages"
      style="max-width: 100%; height: auto; border-radius: 16px;"
    />
  </a>
</p>

<!-- 加一个轻量级装饰脚注 -->
<p align="center" style="color: #555; font-size: 0.8rem; margin-top: 3rem;">
  ✦ 代码如诗，流水不绝 ✦
</p>
