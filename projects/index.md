---
title: Projects
nav:
  order: 6
---

# {% include icon.html icon="fa-solid fa-diagram-project" %} Research Projects

<style>
  .proj-list { margin-top: 16px; }
  .proj-item {
    border-left: 3px solid #e5eaf2;
    padding: 2px 0 2px 16px;
    margin-bottom: 10px;
    min-height: 42px;
  }
  .proj-item.ongoing { border-left-color: #007bff; }
  .proj-title {
    font-size: 1.08rem;
    font-weight: 700;
    color: #111;
    margin: 0;
    line-height: 1.4;
    word-break: keep-all;
  }
  .proj-badge {
    display: inline-block;
    font-size: 0.72rem;
    font-weight: 700;
    color: #fff;
    background: #007bff;
    border-radius: 999px;
    padding: 2px 9px;
    margin-left: 8px;
    vertical-align: middle;
    white-space: nowrap;
  }
  .proj-meta {
    font-size: 0.9rem;
    color: #666;
    margin: 0;
  }
</style>

<!-- 연구과제 목록
     - 내용(과제명·역할·기관·기간·진행중)은 _data/research_projects.json → 관리자 페이지(/sassl/admin/)에서 편집
     - 번호는 자동으로 매겨짐. 모양(틀)은 _includes/project-list.html, 색·크기는 위 <style> 에서 수정 -->
{% include project-list.html %}
