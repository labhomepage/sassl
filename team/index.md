---
title: Team
nav:
  order: 3
---

# {% include icon.html icon="fa-solid fa-users" %} Team

<style>
  .team-grid {
    display: grid;
    /* 카드 너비를 280px로 더 늘려서 이름이 옆으로 길게 들어갈 공간 확보 */
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: 30px;
    margin-top: 20px;
  }

  .member-card {
    background: #ffffff;
    border: 1px solid #eaeaea;
    border-radius: 10px;
    overflow: hidden;
    box-shadow: 0 3px 6px rgba(0,0,0,0.05);
  }

  .member-card:hover {
    transform: translateY(-5px);
    box-shadow: 0 8px 15px rgba(0,0,0,0.1);
  }

  .member-photo {
    width: 100%;
    height: 250px; 
    object-fit: contain; 
    background-color: #fcfcfc; 
    border-bottom: 1px solid #eee;
    padding: 10px; 
    box-sizing: border-box;
  }

  .member-info {
    padding: 20px;
  }

  /* 이름 부분: 모두 검은색 */
  .member-name {
    font-size: 1.3rem;
    font-weight: 700;
    margin: 0 !important;   /* !important를 붙여 브라우저 기본 마진을 무시 */
    color: #000;
    white-space: nowrap; /* 이름이 카드 안에서 강제로 줄바꿈되지 않게 함 */
  }

  /* 영어 이름: 한국어 옆에 붙고, 크기만 작게 */
  .member-name-en {
    font-size: 1.0rem; /* 영어 이름 크기 축소 */
    font-weight: 600;
    color: #000;
    margin-left: 5px; /* 한국어 이름과의 간격 */
    display: inline-block; /* 옆으로 나란히 배치 */
    /* 자간(글자 사이 간격)을 미세하게 좁힘 */
    letter-spacing: -0.01em; /* -0.02em ~ -0.05em 사이에서 조절해 보세요 */
  }

  .member-role {
    font-size: 1.1rem;
    font-weight: 700;
    color: #000;
    margin: 0 0 10px 0 !important; /* 위 마진은 0, 아래만 10px */
  }

  .member-detail {
    font-size: 0.9rem;
    color: #000;
    margin: 2px 0;
    line-height: 1.5;
    text-align: left;
  }

  /* 연구 주제: 글씨 크기 줄이고 줄간격 좁게 조정 */
  .member-research-list {
    margin: 0;
    padding-left: 12px; 
    list-style-type: disc;
    color: #333;
  }

  .member-research-list li {
    font-size: 0.9rem; 
    line-height: 1.3;   /* 줄간격 좁게 */
    margin-top: 2px;
    margin-bottom: 2px;
    word-break: keep-all;
  }

  /* 세부 항목 라벨 스타일 (추가) */
  .member-detail b {
    color: #555;      /* 라벨 색상을 약간 흐리게 */
    font-weight: 600; /* 너무 두껍지 않게 조정 */
    margin-right: 5px;
  }

  .team-grid-narrow {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(210px, 1fr));
    gap: 30px;
    margin-top: 20px;
  }

  .team-grid-narrow .member-photo {
    height: 200px;
  }
  
  .member-name-en-block {
    display: block;
    font-size: 1.0rem;
    font-weight: 600;
    color: #000;
    letter-spacing: -0.01em;
    margin-top: 2px;      /* 한글이름과의 위아래 간격 (좁게) */
    margin-bottom: 6px;   /* 영문이름과 Senior 사이 간격 */
  }
  
</style>

<!-- 구성원 목록
     - 내용(이름·사진·역할·이메일·연구주제)은 _data/team.json → 관리자 페이지(/sassl/admin/)에서 편집
     - 카드 모양(틀)은 _includes/team-list.html, 색·크기는 위 <style> 에서 수정 -->
{% include team-list.html %}
