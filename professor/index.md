---
title: Professor
nav:
  order: 2
---
# {% include icon.html icon="fa-solid fa-user-tie" %} Professor

{% capture col1 %}
<div style="display:flex; align-items:flex-start; gap:40px; margin-top:30px;">

  <div style="flex:0 0 300px; text-align:center;margin-top:-40px;">
    {% include figure.html image="images/professor.jpg" %}
  </div>

  <div style="flex:1; text-align:left; line-height:1.7;">

  <div style="font-family: Arial, Helvetica, sans-serif; font-size: 2rem; font-weight: 700; line-height: 1.2; color: #111; margin-bottom: 10px;">
    Prof. Son, Dong-Hee <span style="font-weight: 600;">(손 동 희)</span>
  </div>

    <div style="font-size:1.15rem; font-weight:600; color:#333; margin-bottom:4px;">
      Assistant Professor
    </div>

    <div style="font-size:1rem; color:#444; margin-bottom:20px;">
      Department of Architectural Engineering<br>
      Korea National University of Transportation
    </div>

    <div style="font-size:0.98rem; margin-bottom:18px;">
      <div><strong>E-mail:</strong> <a href="mailto:dhson@ut.ac.kr">dhson@ut.ac.kr</a></div>
      <div><strong>Tel:</strong> 043-841-5210</div>
      <div><strong>Address:</strong> (27469) 충북 충주시 대소원면 대학로 50, 국립한국교통대학교 건축공학과 323호<br>
      50 Daehak-ro, Daesowon-myeon, Chungju-si, Korea National University of Transportation</div>
    </div>

    <div style="font-size:0.98rem;">
      <div><strong>Google Scholar:</strong> <a href="https://scholar.google.com/citations?user=0Q-GOQMAAAAJ&hl=ko&authuser=1" target="_blank">View Profile</a></div>
      <div><strong>KNUT Homepage:</strong> <a href="https://www.ut.ac.kr/prog/professorInfo/9111104501/aec/sub02_01/view.do?cntno=688&pageIndex=1" target="_blank">Visit Page</a></div>
    </div>

  </div>

</div>
{% endcapture %}

{% include cols.html col1=col1 %}

<!-- 아래 목록 5개(학력·경력·기술활동·수상·논문심사)
     - 내용은 _data/professor.json → 관리자 페이지(/sassl/admin/)에서 편집
     - 틀은 _includes/professor-sections.html. 위쪽 사진·이름·연락처는 이 파일에서 직접 수정 -->
{% include professor-sections.html %}
