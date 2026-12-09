---
title: Research
nav:
  order: 4
---

# {% include icon.html icon="fa-solid fa-microscope" %}Research

<style>
  .research-container {
    display: flex;
    flex-direction: column;
    gap: 48px;
    margin-top: 30px;
    margin-bottom: 50px;
  }

  .research-item {
    background: #ffffff;
    border: 1px solid #ececec;
    border-radius: 14px;
    overflow: hidden;
    box-shadow: 0 4px 14px rgba(0,0,0,0.05);
  }

  /* 상단 인포그래픽 (풀폭) */
  .research-figure {
    width: 100%;
    background: #fafbfc;
    border-bottom: 1px solid #eee;
    text-align: center;
  }

  .research-figure img {
    width: 100%;
    height: auto;
    display: block;
  }

  .research-body {
    padding: 24px 28px 28px;
    text-align: left;
  }

  /* 제목: 영문(진하게) + 한글(연하게) */
  .research-title-en {
    font-family: Arial, Helvetica, sans-serif;
    font-size: 1.4rem;
    font-weight: 700;
    color: #111;
    margin: 0;
    line-height: 1.25;
    letter-spacing: -0.01em;
  }

  .research-title-ko {
    font-size: 0.95rem;
    font-weight: 600;
    color: #888;
    margin: 4px 0 0;
  }

  .research-divider {
    height: 1px;
    background: #eee;
    margin: 16px 0;
  }

  /* 설명문: 영문(중간) + 한글(연하게) */
  .research-desc-en {
    font-size: 1.0rem;
    line-height: 1.7;
    color: #333;
    margin: 0 0 6px;
    word-break: keep-all;
  }

  .research-desc-ko {
    font-size: 0.9rem;
    line-height: 1.65;
    color: #999;
    margin: 0 0 16px;
    word-break: keep-all;
  }

  /* 세부 항목: 영문(진하게) + 한글(연하게) */
  .research-list {
    margin: 0;
    padding-left: 20px;
    list-style-type: disc;
  }

  .research-list li {
    margin-bottom: 8px;
    line-height: 1.5;
    word-break: keep-all;
  }

  .research-list .li-en {
    font-size: 0.95rem;
    font-weight: 600;
    color: #222;
  }

  .research-list .li-ko {
    font-size: 0.85rem;
    color: #999;
    margin-left: 6px;
  }

  @media (max-width: 768px) {
    .research-body { padding: 20px 18px 22px; }
    .research-title-en { font-size: 1.2rem; }
  }
</style>

<!-- 연구 분야 카드
     - 내용(그림·제목·설명·세부 항목)은 _data/research.json → 관리자 페이지(/sassl/admin/)에서 편집
     - 카드 모양(틀)은 _includes/research-list.html, 색·크기는 위 <style> 에서 수정 -->
{% include research-list.html %}
