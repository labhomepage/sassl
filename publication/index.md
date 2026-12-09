---
title: Publications
nav:
  order: 5
---

# {% include icon.html icon="fa-regular fa-file-lines" %}Publication

<div class="pub-summary-wrap">
  <div class="pub-stat-card active" onclick="showPub('scie', this)" data-pub="scie">
    <div class="pub-stat-label">SCI(E)</div>
    <div class="pub-stat-value">{{ site.data.citations | size }}</div>
    <div class="pub-stat-sub">Journal Papers</div>
  </div>

  <div class="pub-stat-card" onclick="showPub('scopus', this)" data-pub="scopus">
    <div class="pub-stat-label">Scopus</div>
    <div class="pub-stat-value">16</div>
    <div class="pub-stat-sub">Journal Papers</div>
  </div>

  <div class="pub-stat-card" onclick="showPub('domestic', this)" data-pub="domestic">
    <div class="pub-stat-label">Domestic</div>
    <div class="pub-stat-value">5</div>
    <div class="pub-stat-sub">Journal Papers</div>
  </div>

  <div class="pub-stat-card" onclick="showPub('intl', this)" data-pub="intl">
    <div class="pub-stat-label">International Conf.</div>
    <div class="pub-stat-value">7</div>
    <div class="pub-stat-sub">Conference Papers</div>
  </div>

  <div class="pub-stat-card" onclick="showPub('domconf', this)" data-pub="domconf">
    <div class="pub-stat-label">Domestic Conf.</div>
    <div class="pub-stat-value">64</div>
    <div class="pub-stat-sub">Conference Papers</div>
  </div>
</div>

<style>
  .pub-summary-wrap {
    display: grid;
    grid-template-columns: repeat(5, 1fr);
    gap: 14px;
    max-width: 920px;
    margin: 32px auto 28px;
  }

  .pub-stat-card {
    background: #ffffff;
    border: 1px solid #e5eaf2;
    border-radius: 16px;
    padding: 18px 14px;
    text-align: center;
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.06);
    transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
    cursor: pointer;
    user-select: none;
  }

  .pub-stat-card:hover {
    transform: translateY(-3px);
    box-shadow: 0 12px 28px rgba(0, 0, 0, 0.10);
  }

  .pub-stat-card.active {
    border-color: #007bff;
    box-shadow: 0 12px 28px rgba(0, 123, 255, 0.22);
  }

  .pub-stat-card.active .pub-stat-label,
  .pub-stat-card.active .pub-stat-value {
    color: #007bff;
  }

  .pub-stat-label {
    font-size: 13px;
    font-weight: 700;
    color: #4b5563;
    margin-bottom: 8px;
    transition: color 0.2s ease;
  }

  .pub-stat-value {
    font-size: 32px;
    font-weight: 800;
    color: #111827;
    line-height: 1;
    transition: color 0.2s ease;
  }

  .pub-stat-sub {
    margin-top: 8px;
    font-size: 12px;
    color: #7b8794;
  }

  .latest-sci-title {
    font-size: 24px;
    font-weight: 700;
    margin-bottom: 18px;
    color: #111827;
  }

  @media (max-width: 900px) {
    .pub-summary-wrap {
      grid-template-columns: repeat(2, 1fr);
    }
  }

  @media (max-width: 520px) {
    .pub-summary-wrap {
      grid-template-columns: 1fr;
    }
  }
</style>

<div id="section-scie" class="pub-content">

  <!-- Under Review: 내용은 _data/pubs.json → 관리자 페이지(/sassl/admin/)에서 편집 -->
  {% include pub-under-review.html %}

  {% include list.html data="citations" component="citation" style="rich" %}
</div>

<!-- Scopus · Domestic · International Conf. · Domestic Conf. 목록
     - 내용은 _data/pubs.json → 관리자 페이지(/sassl/admin/)에서 편집 (번호 자동)
     - 모양(틀)은 _includes/pub-sections.html -->
{% include pub-sections.html %}

<script>
  function showPub(targetId, clickedCard) {
    const sections = document.querySelectorAll('.pub-content');

    sections.forEach(section => {
      section.style.display = 'none';
    });

    const target = document.getElementById('section-' + targetId);

    if (target) {
      target.style.display = 'block';
    }

    const cards = document.querySelectorAll('.pub-stat-card');

    cards.forEach(card => {
      card.classList.remove('active');
    });

    if (clickedCard) {
      clickedCard.classList.add('active');
    }

    const latestSciSection = document.getElementById('latest-sci-section');

    if (latestSciSection) {
      latestSciSection.style.display = (targetId === 'scie') ? 'block' : 'none';
    }
  }

  document.addEventListener('DOMContentLoaded', function () {
    // 카드 숫자 자동 계산: 각 목록에 들어 있는 논문 개수를 세어서 카드에 표시
    // → 논문을 추가/삭제해도 카드 숫자는 직접 고칠 필요 없음
    // (SCI(E)는 citations.yaml 개수로 이미 자동 계산되므로 제외)
    ['scopus', 'domestic', 'intl', 'domconf'].forEach(function (key) {
      const section = document.getElementById('section-' + key);
      const valueBox = document.querySelector('.pub-stat-card[data-pub="' + key + '"] .pub-stat-value');

      if (section && valueBox) {
        valueBox.textContent = section.querySelectorAll(':scope > div').length;
      }
    });

    const defaultCard = document.querySelector('.pub-stat-card[data-pub="scie"]');
    showPub('scie', defaultCard);
  });
</script>
