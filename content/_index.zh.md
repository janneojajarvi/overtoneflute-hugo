---
title: "柳笛"
description: "欢迎来到 overtoneflute.fi！这里提供关于北欧泛音笛（柳笛 / Pitkähuilu）的演奏教程、乐谱、音频及自学资料，带你探索天然倍音的音乐世界。"
images:
- "/images/huiluukko.jpg"
aliases:
- /chin/
---
 
<div class="tc pv2" style="margin-bottom: 2rem;">
  <img src="/images/banner.jpg" alt="手工制作的木制泛音笛（柳笛）特写，展示吹口与笛唇的细节" style="max-width: 100%; height: auto; border-radius: 2px;" loading="eager" decoding="async" width="560" height="158">
</div>

<div style="background: rgba(255, 255, 255, 0.05); padding: 1rem; border-radius: 4px; margin-bottom: 1.5rem; text-align: center; font-style: italic; color: #cbd5e0;">
  "Overtone flute, 柳笛, willow flute, pitkähuilu, sälgflöjt, seljeføyte, pikkvile, overtoneflute, koncovka, telenka, калюка..."
</div>

<p style="font-size: 1.05rem; line-height: 1.6; margin-bottom: 1.5rem;">
欢迎来到 overtoneflute.fi！本网站的目标是提供尽可能多的信息、自学资料、曲目（乐谱和音频）以及斯堪的纳维亚柳笛的聆听建议，全部集中在一个地方。本站特别关注无音孔的侧吹式泛音笛，尽管所有练习和曲目都可以用大多数无音孔的泛音笛演奏。
</p>

<div class="tc pv2" style="margin-bottom: 2.5rem;">
  <div id="weekly-video-container" style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%;">
  </div>
  <p style="font-size: 0.9rem; color: #a0aec0; margin-top: 0.5rem; font-style: italic;">本周视频</p>
</div>

<script>
  // Lista YouTube-videoiden ID:istä
  const weeklyVideos = [
      "sQxQA46WuaY",
    "i54uu2Lc7jk",
    "P0V0oLu799Y",
    "sEURxC5CeLc",
    "iZlH1ET5ouc",
    "FUWEN3dYwzY",
    "pn1mn-RCiZ0",
    "9Sm7pcVfbqQ",
    "niqDIUnEfLU",
    "5T9E6Fvv8II",
    "Hv2vAQMpQps",
    "s1Kf1DJXrHs",
    "rceyUZqBgE8",
    "dxNrQ3QkADA",
    "B--FIbZd27o",
    "ezureVn-cJQ",
    "qDIK3JlYpeo",
    "nVRmnqPDj2E",
    "bgYVT_lxlxs",
    "x2oW18XS6tk",
    "1KqIbTe6chY",
    "rYG9ZZch8QI",
    "NCiCMhig0z0",
    "y9ndzf_ev2Y",
    "fNbs9eGK04s",
    "0_W2Osel9gk",
    "4lwnKR4vbLE",
    "KI8mXl3xNN0",
    "dCp6w6bf2NA",
    "4a4rB6TDsOw",
    "wjPfYymfcgs",
    "ICU7RAp2frE",
    "iYWuc3qR5ys",
    "DYN16utru1o",
    "Mk2obS_jEpc",
    "xwRVLzKi-7Y",
    "gMH0XyWw9r4",
    "8ceUoWrF-EU",
    "B3FIi7eS3i8",
    "BAcgpamZNEM",
    "Q0Mbsewq63o",
    "E5FgUyyDhn8",
    "vLe7g6HOWeM",
    "DP6_I6zEcZc",
    "F1fl60ypdLs",
    "Z8Z51no1TD0",
    "B0guALHZg30",
    "jad2oY7elzA",
      "I2JnbwJD54E",
      "7nh-J7sd_7g",
      "mhw0BVbrXUI",
      "hoSefY0E5P4",
      "4jaLEKARUIs",
      "vDv96KtS7r4",
      "UiEGVYOruLk",
      "TSJhzDy1ID8",
      "GNKKSHf4W8Q",
      "o8sibdyT7Fk",
      "QPby01qNro8",
      "GaWxxytV55A",
      "IkDeFPpdREE",
      "Oyae55fAZzU",
      "ZZc5yLRr4M4",
      "duKuMZ_5kx0",
      "YcCmpdbVGuQ",
      "z93uksrLSnI",
      "348i1gdxOqo",
    "F2uk0v90gtI",
    "ODd-OVyjzzw",
    "iy82mQ0BwoU",
    "FTlyq8SF1Lo",
    "dA6LMbAm5V8",
    "T3YWgorrqOM",
    "9q1VXyJKRhg",
    "HhM3Cce3ITk",
    "KA5bGAwFDQA"
  ];

  function getWeekNumber(d) {
    d = new Date(Date.UTC(d.getFullYear(), d.getMonth(), d.getDate()));
    d.setUTCDate(d.getUTCDate() + 4 - (d.getUTCDay()||7));
    var yearStart = new Date(Date.UTC(d.getUTCFullYear(),0,1));
    var weekNo = Math.ceil((((d - yearStart) / 86400000) + 1)/7);
    return weekNo;
  }

  const now = new Date();
  const weekIndex = getWeekNumber(now) % weeklyVideos.length;
  const selectedVideoId = weeklyVideos[weekIndex];

  const container = document.getElementById('weekly-video-container');
  container.innerHTML = `
    <iframe width="100%" height="100%" style="position:absolute;top:0;left:0;border:0;" loading="lazy" src="https://www.youtube-nocookie.com/embed/${selectedVideoId}" title="Viikon video" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
  `;
</script>


<div class="tc pv2" style="margin-bottom: 1.5rem;">
  <img src="/images/infograph_chn2.png" alt="图像描述：一张关于芬兰传统乐器“柳笛”的介绍信息图。内容分为四个部分：首先介绍了柳笛是一种基于物理规律和自然泛音、无指孔的极简长笛。其次将柳笛与中国笛子和箫进行了对比，强调了其独特的呼吸控制法。第三部分列出了适合人群，包括：无音乐经验的初学者、追求深度冥想的人，以及热爱大自然的音色探索者。最后提供了官方网站的链接信息和《柳笛传统民谣》乐谱包的购买指南。" style="max-width: 100%; height: auto; border-radius: 2px;" loading="lazy" decoding="async" width="800" height="2000">
</div>

<p style="font-size: 1.05rem; line-height: 1.6; margin-bottom: 1.5rem;">
本网站上的大多数练习和曲目都是为 D 调笛子编写的，但你仍然可以用任何调的笛子演奏它们，尽管大多数音频示例都是用 D 调笛子演奏的。恭喜你来到这个页面，也许你正渴望学习演奏这种古老的乐器。热烈欢迎你！
</p>

<div class="tc pv2" style="margin-bottom: 1.5rem;">
  <img src="/images/bassopitkahuilu.jpg" alt="Vladiswar Nadishana 制作的专业低音泛音笛" style="max-width: 100%; height: auto; border-radius: 2px;" loading="lazy" decoding="async" width="490" height="210">
  <p style="font-size: 0.9rem; color: #a0aec0; margin-top: 0.5rem; font-style: italic;">低音泛音笛（制作者：Vladiswar Nadishana）</p>
</div>

<div class="tc pv2" style="margin-bottom: 1.5rem;">
  <img src="/images/d-pitkahuilu.jpg" alt="Kirsi Vinkki 制作的 D 调柳笛（芬兰泛音笛）" style="max-width: 100%; height: auto; border-radius: 2px;" loading="lazy" decoding="async" width="1024" height="682">
  <p style="font-size: 0.9rem; color: #a0aec0; margin-top: 0.5rem; font-style: italic;">D 调柳笛（制作者：Kirsi Vinkki）</p>
</div>

<div class="tc pv2" style="margin-bottom: 2rem;">
  <img src="/images/erilaisia-pitkahuiluja.jpg" alt="各种不同尺寸的斯堪的纳维亚泛音笛与柳笛" style="max-width: 100%; height: auto; border-radius: 2px;" loading="lazy" decoding="async" width="490" height="417">
  <p style="font-size: 0.9rem; color: #a0aec0; margin-top: 0.5rem; font-style: italic;">不同类型的柳笛</p>
</div>

<nav class="explore-links" aria-label="Explore in English">
  <span class="explore-links-label">Explore in English:</span>
  <a href="/en/mika-on-pitkahuilu/">What is the pitkähuilu?</a> ·
  <a href="/en/soitto-opas/">Playing guide</a> ·
  <a href="/en/mika-on-pitkahuilu/hankinta/">Getting and making</a> ·
  <a href="/en/julkaisut/">Publications</a> ·
  <a href="/en/linkit/">Links</a> ·
  <a href="/en/tekijasta/">About</a>
</nav>
