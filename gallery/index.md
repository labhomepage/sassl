---
title: Activity
nav:
  order: 7
---

# {% include icon.html icon="fa-regular fa-image" %} Activity

<style>
/* =====================================================
   [1] 카드 목록 영역
   ===================================================== */
.activity-list {
  display: flex;
  flex-direction: column;
  gap: 28px;
  margin-top: 24px;
}

/* 카드 한 개 (사진 + 텍스트 + 버튼) */
.activity-item {
  background: #ffffff;
  border: 1px solid #ececec;
  border-radius: 14px;
  padding: 20px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.08);
  transition: box-shadow 0.25s;
}
.activity-item:hover {
  box-shadow: 0 4px 18px rgba(0, 0, 0, 0.12);
}

.activity-row {
  display: flex;
  align-items: center;
  gap: 24px;
}

/* 대표 이미지 — 크기 바꾸려면 width / flex 두 값을 같이 수정 */
.activity-row > img {
  width: 280px;
  flex: 0 0 280px;
  aspect-ratio: 4 / 3;
  object-fit: cover;
  border-radius: 10px;
}

.activity-text {
  flex: 1;
  text-align: left;
}

/* 연도 배지 */
.activity-year {
  display: inline-block;
  background: #eef2f8;
  color: #1b5fc1;
  font-size: 0.75rem;
  font-weight: 700;
  letter-spacing: 0.03em;
  padding: 3px 10px;
  border-radius: 12px;
  margin-bottom: 10px;
}

.activity-title {
  font-size: 1.3rem;
  font-weight: 700;
  margin: 0 0 6px 0;
  color: #111;
  line-height: 1.4;
}

.activity-date {
  font-size: 0.85rem;
  color: #888;
  margin: 0 0 8px 0;
}

.activity-desc {
  font-size: 0.98rem;
  line-height: 1.65;
  color: #444;
  margin: 0;
}

/* =====================================================
   [2] More photo 버튼  ★ 색상/굵기 수정은 여기 ★
   ===================================================== */
.more-photo-wrap {
  display: flex;
  justify-content: flex-end;   /* 오른쪽 정렬 (center / flex-start 로 변경 가능) */
  margin-top: 16px;
}

.more-photo-btn {
  background: #1b5fc1;          /* ← 버튼 배경색 */
  border: 2px solid #1b5fc1;    /* ← 테두리 굵기 & 색 */
  color: #ffffff;               /* ← 글자색 */
  font-size: 0.95rem;           /* ← 글자 크기 */
  font-weight: 700;             /* ← 글자 굵기 (700=굵게, 800=더 굵게) */
  letter-spacing: 0.02em;
  border-radius: 24px;          /* ← 0 으로 하면 각진 버튼 */
  padding: 9px 22px;
  cursor: pointer;
  box-shadow: 0 2px 6px rgba(27, 95, 193, 0.3);
  transition: background 0.2s, border-color 0.2s, transform 0.15s;
}

.more-photo-btn:hover {
  background: #14479a;          /* ← 마우스 올렸을 때 배경색 */
  border-color: #14479a;
  transform: translateY(-1px);
}

.more-photo-btn .arrow {
  display: inline-block;
  margin-left: 8px;
  transition: transform 0.2s;
}
.more-photo-btn:hover .arrow {
  transform: translateX(4px);
}

/* 버튼 안 사진 개수 */
.more-photo-btn .photo-n {
  display: inline-block;
  margin-left: 6px;
  padding: 0 8px;
  border-radius: 10px;
  background: rgba(255, 255, 255, 0.22);
  font-size: 0.8rem;
  line-height: 1.6;
}

/* 원본 사진 목록 보관용 — 화면에는 절대 안 보임 (수정 불필요) */
.photo-source {
  display: none;
}

/* =====================================================
   [3] 사진 보기 창 : 큰 사진 1장 + 아래 작은 사진 줄
       ← → 버튼 / 키보드 / 손가락으로 밀어서 넘김
   ===================================================== */
.photo-modal {
  position: fixed;
  inset: 0;
  z-index: 9999;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(10, 14, 20, 0.9);     /* ← 배경 어둡기 (0~1) */
  padding: 24px;
}
.photo-modal[hidden] {
  display: none;
}

.photo-modal-inner {
  width: 100%;
  max-width: 1100px;                      /* ← 창 최대 너비 */
  max-height: 100%;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

/* 윗줄 : 제목 · 몇 번째 사진 · 닫기 */
.photo-modal-head {
  display: flex;
  align-items: center;
  gap: 14px;
}
.photo-modal-title {
  flex: 1;
  margin: 0;
  font-size: 1.1rem;
  font-weight: 700;
  color: #ffffff;
  text-align: left;
}
.photo-modal-count {
  font-size: 0.9rem;
  color: rgba(255, 255, 255, 0.75);
  white-space: nowrap;
}
.photo-modal-close {
  width: 40px;
  height: 40px;
  flex: none;
  border: none;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.15);
  color: #ffffff;
  font-size: 1.5rem;
  line-height: 1;
  cursor: pointer;
  transition: background 0.2s;
}
.photo-modal-close:hover {
  background: #1b5fc1;
}

/* 큰 사진 칸 */
.photo-stage {
  position: relative;
  height: 68vh;                           /* ← 큰 사진 높이 */
  max-height: 720px;
  background: #000000;
  border-radius: 12px;
  overflow: hidden;
  touch-action: pan-y;
  user-select: none;
}
.photo-media {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
}
.photo-media img,
.photo-media video {
  max-width: 100%;
  max-height: 100%;
  object-fit: contain;                    /* 사진이 잘리지 않고 전체가 보임 */
  display: block;
}

/* 좌우 화살표 */
.photo-nav {
  position: absolute;
  top: 50%;
  z-index: 2;
  transform: translateY(-50%);
  width: 52px;
  height: 52px;
  border: none;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.9);
  color: #111111;
  font-size: 2rem;
  line-height: 1;
  cursor: pointer;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.35);
  transition: background 0.2s, color 0.2s;
}
.photo-nav:hover {
  background: #ffffff;
  color: #1b5fc1;
}
.photo-nav.prev { left: 16px; }
.photo-nav.next { right: 16px; }
.photo-nav[hidden] { display: none; }

/* 아래 작은 사진 줄 (옆으로 스크롤) */
.photo-thumbs {
  display: flex;
  gap: 8px;
  overflow-x: auto;
  padding: 4px 2px 8px;
}
.photo-thumb {
  position: relative;
  flex: 0 0 auto;
  width: 96px;                            /* ← 작은 사진 크기 */
  height: 72px;
  padding: 0;
  border: 3px solid transparent;
  border-radius: 8px;
  overflow: hidden;
  background: #222222;
  cursor: pointer;
  opacity: 0.55;
  transition: opacity 0.15s, border-color 0.15s;
}
.photo-thumb img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}
.photo-thumb:hover {
  opacity: 0.9;
}
.photo-thumb.active {
  border-color: #4f8fff;                  /* ← 지금 보는 사진 테두리 색 */
  opacity: 1;
}
.photo-thumb .play {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #ffffff;
  font-size: 1.3rem;
  text-shadow: 0 1px 4px rgba(0, 0, 0, 0.6);
}

/* 카드의 대표 사진을 눌러도 사진 보기가 열림 */
.activity-cover {
  cursor: zoom-in;
}

/* =====================================================
   [4] 모바일 대응
   ===================================================== */
@media (max-width: 700px) {
  .activity-row {
    flex-direction: column;
    align-items: flex-start;
  }
  .activity-row > img {
    width: 100%;
    flex: none;
  }
  .photo-modal {
    padding: 12px;
  }
  .photo-stage {
    height: 58vh;
  }
  .photo-nav {
    width: 42px;
    height: 42px;
    font-size: 1.6rem;
  }
  .photo-thumb {
    width: 72px;
    height: 54px;
  }
}   /* ← 모바일 대응 끝 : 이 닫는 괄호가 꼭 있어야 함 */

/* =====================================================
   [5] 수상 배지  ★ 색상/크기 수정은 여기 ★
   사용법 : 카드 1 의 award-badge 줄을 복사해서 상 이름만 바꾸기
   ===================================================== */
.award-badge {
  display: inline-block;
  background: #fff7e0;          /* ← 배지 배경색 (연한 금색) */
  border: 1px solid #f0cf6e;    /* ← 테두리색 */
  color: #a66a00;               /* ← 글자·트로피 색 (진한 금색) */
  font-size: 0.8rem;            /* ← 글자 크기 */
  font-weight: 700;
  line-height: 1.5;
  padding: 1px 10px;
  border-radius: 12px;          /* ← 0 으로 하면 각진 배지 */
  margin: 0 4px 0 2px;
  white-space: nowrap;          /* 배지 글자가 두 줄로 쪼개지지 않게 */
  vertical-align: 1px;
}

/* 트로피 아이콘과 글자 사이 간격 */
.award-badge i {
  margin-right: 5px;
}

/* 설명글 한글이 단어 중간에서 줄바꿈되지 않게 (모든 카드에 적용) */
.activity-desc {
  word-break: keep-all;
}
</style>

<!-- ================================================================
     연도 필터 : Total / 연도 버튼 (스타일 + 버튼 자리 + 동작 한 묶음)
     - 버튼은 카드의 연도 배지(activity-year)를 읽어서 자동으로 만들어짐
     - 새 연도 카드를 추가해도 여기는 수정할 필요 없음
     ================================================================ -->
<style>
/* 버튼 줄 */
.year-filter {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;      /* ← 가운데 정렬 (왼쪽 정렬은 flex-start) */
  gap: 10px;
  margin: 10px 0 4px 0;
}

/* 버튼 기본 모양 */
.year-btn {
  background: #ffffff;
  border: 1px solid #d5dce8;    /* ← 기본 테두리색 */
  color: #555555;               /* ← 기본 글자색 */
  font-family: inherit;
  font-size: 0.92rem;
  font-weight: 700;
  padding: 7px 18px;
  border-radius: 22px;          /* ← 0 으로 하면 각진 버튼 */
  cursor: pointer;
  transition: background 0.2s, color 0.2s, border-color 0.2s;
}
.year-btn:hover {
  border-color: #1b5fc1;
  color: #1b5fc1;
}

/* 선택된 버튼 */
.year-btn.active {
  background: #1b5fc1;          /* ← 선택 버튼 배경색 */
  border-color: #1b5fc1;
  color: #ffffff;
  box-shadow: 0 2px 6px rgba(27, 95, 193, 0.3);
}

/* 버튼 안 개수 숫자 */
.year-count {
  display: inline-block;
  margin-left: 6px;
  padding: 0 7px;
  border-radius: 10px;
  background: #eef2f8;
  color: #1b5fc1;
  font-size: 0.78rem;
  line-height: 1.6;
}
.year-btn.active .year-count {
  background: rgba(255, 255, 255, 0.25);
  color: #ffffff;
}

/* 선택 안 된 연도의 카드는 숨김 */
.activity-item.is-hidden {
  display: none;
}

/* 카드가 다시 나타날 때 살짝 올라오는 효과 */
.activity-item.fade-in {
  animation: activityFade 0.35s ease;
}
@keyframes activityFade {
  from { opacity: 0; transform: translateY(8px); }
  to   { opacity: 1; transform: none; }
}
</style>

<!-- 버튼이 들어갈 자리 (비어 있어도 됨 : 아래 스크립트가 채움) -->
<div class="year-filter" id="yearFilter"></div>

<script>
/* ※ 주의 : 이 .md 파일 안의 스크립트에는 세로막대(파이프) 문자를 쓰면 안 됨
   - 사이트 플러그인(jekyll-spaceship)이 그 줄을 표(table)로 오해해서
     괄호·따옴표 앞에 역슬래시를 끼워 넣음 → 스크립트 전체가 멈춤
   - 그래서 "또는(OR)" 조건은 if 문을 두 줄로 나눠서 작성함 */
document.addEventListener('DOMContentLoaded', function () {
  var bar   = document.getElementById('yearFilter');
  var cards = document.querySelectorAll('.activity-list > .activity-item');
  if (!bar) return;                  /* 버튼 자리가 없으면 중단 */
  if (cards.length === 0) return;    /* 카드가 없으면 중단 */

  /* 1) 카드마다 연도 읽어서 연도별 개수 세기 */
  var counts = {};
  cards.forEach(function (card) {
    var tag  = card.querySelector('.activity-year');
    var year = tag ? tag.textContent.trim() : '';
    card.setAttribute('data-year', year);
    if (year) {
      if (!counts[year]) counts[year] = 0;   /* 처음 나온 연도면 0 부터 */
      counts[year] += 1;
    }
  });

  /* 2) 버튼 만들기 : Total + 연도 (최신 연도가 앞) */
  var years = Object.keys(counts).sort(function (a, b) { return b - a; });
  addButton('all', 'Total', cards.length);
  years.forEach(function (y) { addButton(y, y, counts[y]); });

  function addButton(value, label, count) {
    var btn = document.createElement('button');
    btn.type = 'button';
    btn.className = 'year-btn' + (value === 'all' ? ' active' : '');
    btn.setAttribute('data-filter', value);
    btn.textContent = label;

    var num = document.createElement('span');   /* 버튼 안 개수 숫자 */
    num.className = 'year-count';
    num.textContent = count;
    btn.appendChild(num);

    btn.addEventListener('click', function () { applyFilter(value); });
    bar.appendChild(btn);
  }

  /* 3) 버튼 클릭 → 선택한 연도 카드만 보이기 */
  function applyFilter(value) {
    bar.querySelectorAll('.year-btn').forEach(function (b) {
      b.classList.toggle('active', b.getAttribute('data-filter') === value);
    });
    cards.forEach(function (card) {
      var show = (value === 'all');                                  /* Total 이면 전부 보이기 */
      if (!show) show = (card.getAttribute('data-year') === value);  /* 아니면 같은 연도만 */
      card.classList.toggle('is-hidden', !show);
      if (show) {                        /* 나타나는 효과 다시 실행 */
        card.classList.remove('fade-in');
        void card.offsetWidth;
        card.classList.add('fade-in');
      }
    });
  }
});
</script>

<!-- 활동 카드 목록 + 사진 보기 창
     - 내용(제목·날짜·설명·사진)은 _data/activity.json → 관리자 페이지(/sassl/admin/)에서 편집
     - 카드 모양(틀)은 _includes/activity-list.html, 색·크기는 위 <style> 에서 수정 -->
{% include activity-list.html %}
