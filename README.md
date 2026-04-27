[amred sop 1.html](https://github.com/user-attachments/files/27110186/amred.sop.1.html)
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>엠레드클리닉 — 공통 모듈 SOP</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;background:#f5f3ef;color:#1a1a1a;font-size:14px}
.lock-screen{position:fixed;inset:0;background:#1e1e2e;display:flex;align-items:center;justify-content:center;z-index:9999;flex-direction:column;gap:20px}
.lock-screen.hidden{display:none}
.lock-logo{font-size:32px;font-weight:700;color:#fff;letter-spacing:-1px}
.lock-logo span{color:#7b6ef6}
.lock-sub{font-size:13px;color:#888;margin-top:-12px}
.lock-box{background:#2a2a3e;border-radius:16px;padding:32px;width:320px;display:flex;flex-direction:column;gap:14px}
.lock-box label{font-size:12px;color:#aaa;font-weight:500}
.lock-box input{padding:12px 16px;border-radius:10px;border:1px solid #3a3a5a;background:#1e1e2e;color:#fff;font-size:15px;outline:none;letter-spacing:2px;width:100%}
.lock-box input:focus{border-color:#7b6ef6}
.lock-btn{padding:12px;background:#7b6ef6;color:#fff;border:none;border-radius:10px;font-size:14px;font-weight:600;cursor:pointer;transition:background .2s}
.lock-btn:hover{background:#6a5de0}
.lock-err{font-size:12px;color:#ff6b6b;text-align:center;display:none}
.top-nav{display:flex;gap:4px;padding:12px 16px;background:#fff;border-bottom:1px solid #e8e4de;position:sticky;top:0;z-index:100;overflow-x:auto;scrollbar-width:none}
.top-nav::-webkit-scrollbar{display:none}
.nav-btn{flex-shrink:0;padding:8px 14px;cursor:pointer;font-size:12px;font-weight:500;color:#666;background:transparent;border:1px solid #e0dbd3;border-radius:8px;transition:all .15s;white-space:nowrap}
.nav-btn:hover{background:#f5f3ef;color:#333}
.nav-btn.active{background:#EEEDFE;color:#3C3489;border-color:#AFA9EC}
.section{display:none;padding:16px;max-width:900px;margin:0 auto}
.section.visible{display:block}
.card{background:#fff;border:1px solid #e0dbd3;border-radius:12px;margin-bottom:12px;overflow:hidden}
.card-head{padding:14px 16px;border-bottom:1px solid #f0ebe4;display:flex;justify-content:space-between;align-items:flex-start;gap:8px}
.card-head h3{font-size:15px;font-weight:600;color:#1a1a1a}
.card-head p{font-size:12px;color:#888;margin-top:3px;line-height:1.4}
.badge{font-size:11px;padding:3px 10px;border-radius:20px;font-weight:500;white-space:nowrap;flex-shrink:0}
.badge-purple{background:#EEEDFE;color:#3C3489}
.badge-teal{background:#E1F5EE;color:#085041}
.badge-coral{background:#FAECE7;color:#712B13}
.badge-amber{background:#FAEEDA;color:#633806}
.badge-gray{background:#f0ebe4;color:#555}
.card-body{padding:16px}
.stitle{font-size:11px;font-weight:600;color:#534AB7;margin-bottom:8px;margin-top:14px;padding-bottom:5px;border-bottom:1px solid #EEEDFE;display:flex;align-items:center;gap:6px}
.stitle:first-child{margin-top:0}
.stitle::after{content:'';flex:1;height:1px;background:#EEEDFE}
.info-row{display:flex;gap:8px;padding:7px 0;border-bottom:1px solid #f5f3ef;align-items:flex-start}
.info-row:last-child{border-bottom:none}
.info-key{font-size:12px;color:#888;min-width:120px;flex-shrink:0;padding-top:1px;font-weight:500}
.info-val{font-size:12px;color:#333;line-height:1.6}
.sc{background:#EEEDFE;border-radius:8px;padding:11px 13px;margin-bottom:8px}
.sc p{font-size:12px;color:#26215C;line-height:1.75;margin-bottom:3px}
.sc p:last-child{margin-bottom:0}
.sc-tag{font-size:10px;font-weight:700;color:#3C3489;background:#fff;padding:2px 7px;border-radius:4px;display:inline-block;margin:4px 0 5px}
.warn{background:#FAECE7;border-radius:8px;padding:10px 14px;margin-bottom:8px}
.warn-t{font-size:10px;color:#712B13;font-weight:600;margin-bottom:3px}
.warn p{font-size:12px;color:#712B13;line-height:1.6}
.tip{background:#E1F5EE;border-radius:8px;padding:10px 14px;margin-bottom:8px}
.tip-t{font-size:10px;color:#085041;font-weight:600;margin-bottom:3px}
.tip p{font-size:12px;color:#085041;line-height:1.6}
.step-row{display:grid;grid-template-columns:34px 1fr;gap:10px;padding:9px 0;border-bottom:1px solid #f5f3ef;align-items:flex-start}
.step-row:last-child{border-bottom:none}
.step-num{width:26px;height:26px;background:#EEEDFE;color:#534AB7;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:11px;font-weight:700;flex-shrink:0;margin-top:1px}
.step-content h4{font-size:13px;font-weight:600;color:#1a1a1a;margin-bottom:3px}
.step-content p{font-size:12px;color:#555;line-height:1.6}
.cg{display:grid;grid-template-columns:1fr 1fr;gap:6px;margin-top:8px}
@media(max-width:480px){.cg{grid-template-columns:1fr}}
.ci{display:flex;align-items:flex-start;gap:7px;padding:8px 10px;background:#f5f3ef;border-radius:8px;font-size:12px;color:#333;line-height:1.5}
.ci::before{content:'☑';color:#534AB7;flex-shrink:0;font-size:13px}
.tag-row{display:flex;gap:6px;flex-wrap:wrap;margin:6px 0}
.tag{font-size:11px;padding:3px 9px;background:#f0ebe4;color:#555;border-radius:99px}
.vwrap{position:relative;padding-bottom:56.25%;height:0;overflow:hidden;border-radius:10px;margin:10px 0}
.vwrap iframe{position:absolute;top:0;left:0;width:100%;height:100%;border:none;border-radius:10px}
.vlabel{font-size:11px;font-weight:600;color:#534AB7;margin-bottom:6px;display:flex;align-items:center;gap:5px}
.vlabel::before{content:'▶';font-size:10px}
.page-hdr{padding:20px 0 8px;text-align:center}
.page-hdr h1{font-size:22px;font-weight:700;color:#1a1a1a}
.page-hdr p{font-size:13px;color:#888;margin-top:4px}
table{width:100%;border-collapse:collapse;font-size:12px;margin-top:8px}
th{background:#f5f3ef;padding:8px 10px;text-align:left;font-weight:600;color:#555;border-bottom:2px solid #e0dbd3}
td{padding:8px 10px;border-bottom:1px solid #f5f3ef;color:#333;line-height:1.55;vertical-align:top}
tr:hover td{background:#fafaf8}
</style>
</head>
<body>

<!-- ===== 비밀번호 화면 ===== -->
<div class="lock-screen" id="lockScreen">
  <div class="lock-logo">엠레드<span>클리닉</span></div>
  <div class="lock-sub">간호·관리파트 직무 SOP</div>
  <div class="lock-box">
    <label>비밀번호를 입력하세요</label>
    <input type="password" id="pwInput" placeholder="••••••" onkeydown="if(event.key==='Enter')checkPw()">
    <button class="lock-btn" onclick="checkPw()">입장하기</button>
    <div class="lock-err" id="pwErr">비밀번호가 올바르지 않습니다</div>
  </div>
</div>

<!-- ===== 상단 네비 ===== -->
<div class="top-nav">
  <button class="nav-btn active" onclick="showSec('home')">공통 모듈</button>
  <button class="nav-btn" onclick="showSec('anesthesia')">마취 Guide</button>
  <button class="nav-btn" onclick="showSec('nurse')">간호 Basic</button>
  <button class="nav-btn" onclick="showSec('care')">관리 Basic</button>
  <button class="nav-btn" onclick="showSec('doctor')">원장별 세팅</button>
</div>

<!-- ===== 홈 ===== -->
<div id="sec-home" class="section visible">
  <div class="page-hdr">
    <h1>간호·관리파트 직무 SOP</h1>
    <p>공통 모듈 — 마취 Guide · 간호 Basic · 관리 Basic · 원장별 세팅</p>
  </div>
  <div class="card">
    <div class="card-head"><div><h3>📋 페이지 구성 안내</h3><p>각 탭을 눌러 필요한 내용을 확인하세요</p></div></div>
    <div class="card-body">
      <div class="step-row"><div class="step-num">①</div><div class="step-content"><h4>마취 Guide</h4><p>마취 유형별 준비물 · 원장님별 특이사항 · 고객 응대 스크립트 · 공통 주의사항</p></div></div>
      <div class="step-row"><div class="step-num">②</div><div class="step-content"><h4>간호 Basic (공통모듈)</h4><p>모든 간호 시술에 공통 적용 — 고객 맞이 · 클렌징 · 시술 보조 · 퇴실 안내</p></div></div>
      <div class="step-row"><div class="step-num">③</div><div class="step-content"><h4>관리 Basic (공통모듈)</h4><p>모든 관리 시술에 공통 적용 — 두피마사지 · 클렌징 · 마무리 스트레칭 · 퇴실 안내</p></div></div>
      <div class="step-row"><div class="step-num">④</div><div class="step-content"><h4>원장별 세팅</h4><p>스컬트라 · 엘란쎄 · 필러 · 리쥬란 · 침샘보톡스 · 브이올렛 원장님별 니들·세팅</p></div></div>
    </div>
  </div>
  <div class="warn"><div class="warn-t">⚠️ 우선 적용 원칙</div><p>세부 시트에서 별도 지침이 있을 경우, 세부 시트 기준을 공통 모듈보다 우선 적용합니다.</p></div>
</div>

<!-- ===== 마취 Guide ===== -->
<div id="sec-anesthesia" class="section">

  <div class="card">
    <div class="card-head"><div><h3>연고 마취 (EMLA)</h3><p>마취크림 도포 — 공통 프로세스</p></div><div class="badge badge-purple">엠라크림</div></div>
    <div class="card-body">
      <div class="stitle">준비물</div>
      <div class="tag-row"><span class="tag">엠라 크림</span><span class="tag">스파츌러</span><span class="tag">랩</span><span class="tag">해면</span></div>
      <div class="stitle">원장님별 특이사항</div>
      <div class="info-row"><div class="info-key">정준범 원장</div><div class="info-val">울쎄라·소프웨이브 시 인중·마리오네트 라인까지 꼼꼼하게 도포</div></div>
      <div class="info-row"><div class="info-key">김수현 원장</div><div class="info-val">피부 상태에 따라 도포 범위 조정 지시</div></div>
      <div class="stitle">고객 응대 스크립트</div>
      <div class="sc">
        <p>고객님, 마취크림 바르겠습니다. 약간 얼얼한 느낌이 들 수 있습니다.</p>
        <p>(어레인지 확인 후) OO분 후 제거해드리겠습니다. 잠시만 기다려주세요.</p>
        <p>(제거 시) 고객님, 마취크림 제거하겠습니다. 더 닦고 싶으신 부분 있으시면 말씀해주세요.</p>
      </div>
      <div class="stitle">공통 주의사항</div>
      <div class="info-row"><div class="info-key">대기 시간</div><div class="info-val">도포 후 20~30분 충분히 흡수 후 제거 / 랩 사용 시 흡수 효과 ↑</div></div>
      <div class="info-row"><div class="info-key">부작용 체크 (필수)</div><div class="info-val">리도카인 알레르기 유무 / 과거 발진·가려움 이력 / 파열된 피부·상처 부위 도포 금지</div></div>
      <div class="info-row"><div class="info-key">속눈썹 연장</div><div class="info-val">눈 주변 도포 시 각별히 주의</div></div>
    </div>
  </div>

  <div class="card">
    <div class="card-head"><div><h3>덴탈 마취 (국소)</h3><p>국소 마취 — 원장님 지시에 따라 준비</p></div><div class="badge badge-coral">덴탈</div></div>
    <div class="card-body">
      <div class="stitle">준비물</div>
      <div class="tag-row"><span class="tag">덴탈 실린지</span><span class="tag">덴탈 니들 2개</span><span class="tag">에피리도 10개</span><span class="tag">헥시딘 거즈</span><span class="tag">거즈 2×2</span><span class="tag">글러브</span></div>
      <div class="stitle">원장님별 특이사항</div>
      <div class="info-row"><div class="info-key">고범준 원장</div><div class="info-val">스컬트라·필러·실리프팅·써마지·울쎄라 → 항상 덴탈 준비+</div></div>
      <div class="info-row"><div class="info-key">이철희 원장</div><div class="info-val">스컬트라·필러·실리프팅 → 덴탈 필수 준비</div></div>
      <div class="info-row"><div class="info-key">정준범·홍서영·김민선·윤태빈·김수현·이정일 원장</div><div class="info-val">엘란쎄·필러 → 덴탈 준비 ○</div></div>
      <div class="info-row"><div class="info-key">김수현·홍서영 원장 (스컬트라)</div><div class="info-val">T자 진동마취기 기본 세팅 추가</div></div>
      <div class="stitle">고객 응대 스크립트</div>
      <div class="sc">
        <p>고객님, 시술 부위 국소 마취 진행하겠습니다. 뻐근한 느낌이 잠시 있을 수 있습니다.</p>
        <p>소독 진행해드리겠습니다. 차갑습니다.</p>
        <p>따끔하실거에요. (스트레스볼 쥐어드리기)</p>
      </div>
      <div class="stitle">공통 주의사항</div>
      <div class="info-row"><div class="info-key">효과 발현</div><div class="info-val">주사 후 1~2분 내 마취 효과 발현</div></div>
      <div class="info-row"><div class="info-key">감각 회복 안내 (퇴실 전 필수)</div><div class="info-val">시술 후 2~3시간 감각 저하 지속 가능 / 귀가 중 음식 섭취 시 입술·혀 깨물지 않도록 안내</div></div>
      <div class="info-row"><div class="info-key">부작용 체크 (필수)</div><div class="info-val">리도카인 알레르기 / 과거 마취 쇼크(아나필락시스) 이력 / 복용 중인 약물(혈액희석제) / 만성질환(당뇨·심장·간·신장) → 이상 시 즉시 원장님 보고 후 마취 방식 변경</div></div>
    </div>
  </div>

  <div class="card">
    <div class="card-head"><div><h3>시술 약물 내 MIX 마취</h3><p>리도카인 혼합 — 믹스 후 즉시 사용 원칙</p></div><div class="badge badge-amber">약물믹스</div></div>
    <div class="card-body">
      <div class="stitle">준비물</div>
      <div class="tag-row"><span class="tag">2WAY 믹싱 튜브</span><span class="tag">리도카인 (1% or 2%)</span><span class="tag">주사용수 or N/S</span><span class="tag">해당 약물</span></div>
      <div class="stitle">원장님별 특이사항</div>
      <div class="info-row"><div class="info-key">전체 공통</div><div class="info-val">스테로이드(트리암) 믹스 시 농도 주의</div></div>
      <div class="info-row"><div class="info-key">이정일·정준범 원장</div><div class="info-val">리쥬란 믹스 시 거품 최소화 요청</div></div>
      <div class="info-row"><div class="info-key">엘란쎄</div><div class="info-val">원액 vs 믹스 여부 — 반드시 원장님 오더 확인 후 진행</div></div>
      <div class="stitle">고객 응대 스크립트</div>
      <div class="sc">
        <p>고객님, 오늘 진행되는 시술 약물에는 통증을 줄이기 위한 마취 성분이 함께 포함되어 있습니다.</p>
        <p>처음에 살짝 따끔할 수 있는데 금방 편안해지실거에요.</p>
        <p>혹시 불편감이 느껴지시면 바로 말씀해주세요.</p>
      </div>
      <div class="stitle">주의사항</div>
      <div class="info-row"><div class="info-key">감각 회복</div><div class="info-val">시술 후 1~2시간 해당 부위 감각 저하 가능</div></div>
      <div class="info-row"><div class="info-key">믹스 원칙</div><div class="info-val">믹스 후 즉시 사용 / 장시간 방치 금지 / 거품 발생 시 가볍게 흔들어 제거 후 사용</div></div>
      <div class="info-row"><div class="info-key">부작용 체크 (필수)</div><div class="info-val">리도카인 알레르기 / 스테로이드(트리암) 포함 시 당뇨 여부 확인 / AM컷+·갭주사+ 진행 시 트리암 추가 여부 원장님 오더 재확인 필수</div></div>
    </div>
  </div>

  <div class="card">
    <div class="card-head"><div><h3>진동 마취기 (보조)</h3><p>T자 진동기 — 보조 통증 완화 수단</p></div><div class="badge badge-gray">진동마취</div></div>
    <div class="card-body">
      <div class="stitle">준비물</div>
      <div class="tag-row"><span class="tag">T자 진동기</span><span class="tag">배터리 충전 확인</span><span class="tag">전층 시술실·룸에 배치</span></div>
      <div class="stitle">원장님별 특이사항</div>
      <div class="info-row"><div class="info-key">고범준 원장</div><div class="info-val">스컬트라·울쎄라 등 항상 기본 세팅</div></div>
      <div class="info-row"><div class="info-key">김수현·홍서영 원장 (스컬트라)</div><div class="info-val">T자 진동기 기본 세팅 추가</div></div>
      <div class="info-row"><div class="info-key">보톡스 (얼굴주름·윤곽·바디)</div><div class="info-val">진동마취기가 유일한 통증 완화 수단</div></div>
      <div class="stitle">고객 응대 스크립트</div>
      <div class="sc">
        <p>고객님, 주사 시 불편감을 줄이기 위해 진동 마취 장비를 함께 사용하겠습니다.</p>
        <p>가볍게 진동이 느껴질 수 있습니다. 불편하시면 언제든지 말씀 부탁드립니다.</p>
      </div>
      <div class="stitle">사용 팁 및 주의사항</div>
      <div class="info-row"><div class="info-key">효과</div><div class="info-val">진동 자극으로 통증 감각 분산 — 마취 효과 아님, 감각 자체는 유지됨</div></div>
      <div class="info-row"><div class="info-key">사용법</div><div class="info-val">주사 놓는 위치 인근에 밀착하여 사용 / 고객이 불편해할 경우 즉시 중단</div></div>
      <div class="info-row"><div class="info-key">주의</div><div class="info-val">배터리 잔량 시술 전 반드시 확인 / 피부 민감 부위 과도한 진동 주의</div></div>
    </div>
  </div>

  <div class="card">
    <div class="card-head"><div><h3>수면 마취</h3><p>수면 시술 전 체크리스트 및 스크립트</p></div><div class="badge badge-coral">수면</div></div>
    <div class="card-body">
      <div class="stitle">준비물</div>
      <div class="tag-row"><span class="tag">케토신</span><span class="tag">모비눌</span><span class="tag">미다</span><span class="tag">포폴</span><span class="tag">NS 500</span><span class="tag">Y수액줄</span><span class="tag">연결줄(익스텐션)</span><span class="tag">50cc 실린지</span><span class="tag">20cc 실린지</span><span class="tag">5cc 실린지</span><span class="tag">NS 20</span><span class="tag">설압자</span><span class="tag">테가덤</span><span class="tag">지혈밴드</span></div>
      <div class="warn" style="margin-top:8px"><div class="warn-t">고범준 원장님</div><p>안연고 (네오덱스) 준비 — 눈에 넣어드려야 함</p></div>
      <div class="stitle">문진표 이중체크 리스트</div>
      <div class="sc">
        <div class="sc-tag">체크 순서</div>
        <p>수면 문진표 작성하신 거 잘 확인 했습니다. 정확한 진행을 위해 중요한 항목만 몇 가지 확인 도와드리겠습니다.</p>
        <p>1. 성함 확인 &nbsp;|&nbsp; 2. GLP-1 복용 여부 &nbsp;|&nbsp; 3. 렌즈 착용 여부 &nbsp;|&nbsp; 4. 약물 알러지 &nbsp;|&nbsp; 5. 금식 6시간 재확인 &nbsp;|&nbsp; 6. 혈압 체크</p>
      </div>
      <div class="stitle">약물 안내 스크립트</div>
      <div class="sc"><div class="sc-tag">케토신 안내</div><p>수면 진행하셔도 몸은 통증을 느끼기 때문에 진통제 같이 드리겠습니다.</p></div>
      <div class="sc"><div class="sc-tag">모비눌 안내</div><p>분비물 억제제 때문에 오늘 하루 정도 목 따가우실 수 있고 목 마른 느낌 드실 수 있습니다. 하루 정도 따듯한 물 자주 드셔주세요.</p></div>
      <div class="sc"><div class="sc-tag">수면 깨신 후</div><p>고객님 수면 모두 끝났습니다. 불편한 곳은 없으실까요? 조금 더 쉬고 계실게요. 괜찮아지시면 벨 눌러주세요.</p><p>수액 제거 도와드리겠습니다. 수액 맞으신 팔은 오늘 너무 무리하지 마시고, 지혈밴드는 30분 뒤에 제거해주세요.</p></div>
    </div>
  </div>

</div><!-- /sec-anesthesia -->

<!-- ===== 간호 Basic ===== -->
<div id="sec-nurse" class="section">

  <div class="card">
    <div class="card-head"><div><h3>간호 Basic — 고객 맞이 및 룸 안내</h3><p>모든 간호 시술 공통 적용</p></div><div class="badge badge-purple">공통</div></div>
    <div class="card-body">
      <div class="stitle">행동</div>
      <div class="step-row"><div class="step-num">1</div><div class="step-content"><h4>고객 맞이 인사 및 자기소개</h4><p>고객 성함과 함께 맞이 인사 / 자기소개 / 시술실 동행 안내</p></div></div>
      <div class="step-row"><div class="step-num">2</div><div class="step-content"><h4>물수건·어메니티 제공</h4><p>따뜻한 물수건 제공 / 어메니티 설명 / 다과 안내</p></div></div>
      <div class="step-row"><div class="step-num">3</div><div class="step-content"><h4>귀중품·소지품 안내</h4><p>외투 옷걸이 / 소지품 지정 보관 / 귀중품 금고 안내</p></div></div>
      <div class="step-row"><div class="step-num">4</div><div class="step-content"><h4>베드 안내 및 온도 확인</h4><p>베드에 편하게 누우시도록 안내 / 룸 온도 확인</p></div></div>
      <div class="stitle">스크립트</div>
      <div class="sc">
        <p>OO님, 안녕하세요. 오늘 시술 준비를 도와드릴 OOO입니다.</p>
        <p>시술실로 안내해드리겠습니다.</p>
        <p>고객님, 외투는 옷걸이에 걸어주시면 되고, 소지품은 이쪽에 보관해드리겠습니다.</p>
        <p>오늘 관리 받으시기 전, 따뜻한 수건 먼저 준비해드리겠습니다.</p>
        <p>다과도 같이 준비해드렸으니 더 필요하신 게 있으면 말씀해 주세요.</p>
        <p>귀중품은 금고에 보관해드리겠습니다. 원하시는 번호로 설정하시면 됩니다.</p>
        <p>베드에 편하게 누우시면 됩니다. 온도는 괜찮으세요?</p>
      </div>
    </div>
  </div>

  <div class="card">
    <div class="card-head"><div><h3>간호 Basic — 클렌징</h3><p>케이스별 클렌징 프로세스 및 사진촬영 안내</p></div><div class="badge badge-teal">클렌징</div></div>
    <div class="card-body">
      <div class="stitle">클렌징 전 확인사항</div>
      <div class="cg">
        <div class="ci">클렌징 여부 체크 (제품 발림 범위 확인)</div>
        <div class="ci">속눈썹 연장 여부 체크</div>
        <div class="ci">손소독 시행</div>
        <div class="ci">온습포 온도 테스트 (손목 안쪽)</div>
      </div>
      <div class="stitle">케이스별 프로세스</div>
      <div class="sc"><div class="sc-tag">케이스 1 — 기초만 바르고 온 경우</div><p>온습포만 원할 경우: 온습포 → 토너정리</p><p>클렌징 원할 경우: 클렌징 + 정수 → 해면처리 → 물러빙 → 해면처리 → 온습포 → 토너정리</p></div>
      <div class="sc"><div class="sc-tag">케이스 2 — 선크림/베이스만 한 경우</div><p>클렌징 겔 OR 밀크 + 정수 이용 클렌징 러빙 → 해면처리 → 물러빙 → 해면처리 → 온습포 → 토너정리</p></div>
      <div class="sc"><div class="sc-tag">케이스 3 — 포인트 메이크업까지 한 경우</div><p>화장솜 6장 + 면봉 2~3개 + 립 앤 아이 리무버로 포인트 제거 → 클렌징 겔/밀크 + 정수 → 해면 → 물러빙 → 해면처리 → 온습포 → 토너정리</p></div>
      <div class="stitle">온습포 사용법 상세</div>
      <div class="sc">
        <p>① 고객님에게 사용하기 전 손목 안쪽에 온도 테스트</p>
        <p>② 얼굴 위로 지나간 후 이마에서 온도체크 → 괜찮으면 진행 / 뜨거우면 다시 손목 테스트 후 재확인</p>
        <p>③ 입술 가린 후 위로 살짝 텐션 준 후 삼각접기 진행</p>
        <p>④ 펼쳐서 밑으로 내린 다음 피부결 안쪽에서 바깥쪽으로 닦기</p>
      </div>
      <div class="stitle">토너 정리</div>
      <div class="sc"><p>화장솜에 스킨을 적셔 피부결에 따라 안쪽에서 바깥쪽으로 닦아 드린다.</p></div>
      <div class="stitle">클렌징 스크립트</div>
      <div class="sc">
        <p>클렌징 진행해드릴건데 제품 어디까지 바르고 오셨나요?</p>
        <p>손소독 하고 클렌징 진행해드리겠습니다.</p>
        <div class="sc-tag">케이스 1</div><p>가볍게 온습포로 닦아드려도 될까요?</p>
        <div class="sc-tag">케이스 2</div><p>전용 클렌징 제품 이용해서 클렌징 진행해드리겠습니다.</p>
        <div class="sc-tag">케이스 3</div><p>포인트 메이크업 먼저 클렌징해드리겠습니다. 이어서 전용 클렌징 제품 이용해서 얼굴 전체 클렌징 진행해드리겠습니다.</p>
        <div class="sc-tag">해면 사용 시</div><p>해면으로 먼저 닦아드리겠습니다. 조금 차갑습니다.</p>
        <div class="sc-tag">온습포</div><p>따뜻한 타올 이용해서 한번 더 닦아드리겠습니다. 온도 괜찮으신가요?</p>
      </div>
      <div class="stitle">클렌징 후 사진촬영 안내 — 무전 흐름</div>
      <div class="sc">
        <div class="sc-tag">무전 멘트</div><p>OO룸 클렌징 끝났고 포토룸 이동할까요?</p>
        <div class="sc-tag">초진 — 포토룸 이동</div>
        <p>무전: "OO고객님 지금 포토룸 이동하세요." → 이동 후 선생님 없을 경우: "코디팀 OO고객님 포토룸 이동하셨습니다." → 룸정리 후 무전: "OO룸 룸정리 완료."</p>
        <p>고객멘트: 고객님 정확한 피부 진단을 위해 포토룸으로 이동 하실겁니다. 사진 촬영 후 얼굴이 건조하시면 발라주세요. (수분크림 샘플 챙겨드리기) ※ 꼭 사진 촬영 이후에 바를것 강조</p>
        <div class="sc-tag">초진 — 대기실 안내</div>
        <p>무전: "OO고객님 대기실 이동하셨습니다. 코디팀 체크해주세요." → 룸정리 후 무전: "OO룸 룸정리 완료."</p>
        <div class="sc-tag">재진 — 포토룸 이동</div>
        <p>무전: "OO룸 클렌징 끝났고 포토 어디로 이동할까요?" → 답콜: 지층 OR 4층 이동 → 슬리퍼 안내 → 포토룸까지 동행</p>
      </div>
      <div class="warn"><div class="warn-t">특수 관리 시</div><p>필링, 옥시크라이오 등 특수 관리 시, 해당 시트의 클렌징 프로토콜을 우선 적용</p></div>
    </div>
  </div>

  <div class="card">
    <div class="card-head"><div><h3>간호 Basic — 시술 보조 및 마무리</h3><p>원장님 호출 · 소독 · 어시스트 · 룸정리</p></div><div class="badge badge-amber">시술보조</div></div>
    <div class="card-body">
      <div class="stitle">원장님 호출 및 소독·어시스트</div>
      <div class="step-row"><div class="step-num">1</div><div class="step-content"><h4>시술 트레이·소모품 최종 확인</h4><p>원장님 호출 전 필수</p></div></div>
      <div class="step-row"><div class="step-num">2</div><div class="step-content"><h4>글러브 착용 보조</h4><p>원장님 도착 후 즉시</p></div></div>
      <div class="step-row"><div class="step-num">3</div><div class="step-content"><h4>헥시딘으로 시술 부위 소독</h4><p>고객 불편감 최소화하며 소독 핸들링 유지</p></div></div>
      <div class="step-row"><div class="step-num">4</div><div class="step-content"><h4>원장님 디자인·차팅 보조</h4></div></div>
      <div class="stitle">시술 진행 어시스트</div>
      <div class="info-row"><div class="info-key">도구 지원</div><div class="info-val">원장님 요청 시 추가 도구 지원</div></div>
      <div class="info-row"><div class="info-key">지혈 보조</div><div class="info-val">2×2 거즈로 수직 압박</div></div>
      <div class="info-row"><div class="info-key">고객 모니터링</div><div class="info-val">불편감·통증 상시 체크 / 스트레스 볼 제공</div></div>
      <div class="info-row"><div class="info-key">혈액 처리</div><div class="info-val">건조 시 웻거즈로 부드럽게 제거</div></div>
      <div class="stitle">시술 스크립트</div>
      <div class="sc">
        <p>시술 전 소독 먼저 진행하겠습니다. 살짝 차갑습니다.</p>
        <p>시술 중 불편하시면 언제든 말씀해 주세요.</p>
        <p>고객님, 많이 긴장되셨죠? 약물에 점도가 있어서 주입 시 뻐근한 통증이 있을 수 있습니다.</p>
        <p>스트레스 볼 드릴까요?</p>
        <p>시술 마무리 도와드리겠습니다. 가벼운 보습제 발라드릴까요?</p>
      </div>
      <div class="stitle">룸 정리 — 주사 시술</div>
      <div class="cg">
        <div class="ci">니들·시린지 즉시 손상성 폐기물 용기에 폐기</div>
        <div class="ci">도구(보릭·포셉) 알코올 소독 → 1차 세제 세척 → 멸균기</div>
        <div class="ci">캐뉼라·믹싱튜브 1회용 즉시 폐기</div>
        <div class="ci">하이쿡스·초음파 기기 사용 시 → 전원 OFF 및 원상 복귀</div>
        <div class="ci">겔 전용 붓·해면 알코올 소독 후 정리 (2중 세척 필요)</div>
        <div class="ci">베드 소독·시트 교체 / 룸 청소·미스트 분사 / 금고 초기화</div>
      </div>
      <div class="stitle" style="margin-top:4px">룸 정리 — 레이저·기기 시술</div>
      <div class="cg">
        <div class="ci">주 장비 전원 OFF 및 원상 복귀 (핸드피스·팁 분리)</div>
        <div class="ci">1회용 팁·패치 의료폐기물 처리 (X자 표시 후 폐기)</div>
        <div class="ci">핸드피스 전용 소독제 또는 알코올솜 닦기 ※ 인모드 FX/FORMA: 반드시 전용 솔 사용</div>
        <div class="ci">겔 전용 붓·해면 알코올 소독 후 정리 / 다음 고객용 레포트 세팅</div>
        <div class="ci">베드 소독·시트 교체</div>
        <div class="ci">룸 청소·미스트 분사 / 금고 확인·비밀번호 초기화</div>
      </div>
    </div>
  </div>

  <div class="card">
    <div class="card-head"><div><h3>간호 Basic — 퇴실 안내</h3><p>마무리 제품 도포 · 주의사항 · 소지품 안내</p></div><div class="badge badge-gray">퇴실</div></div>
    <div class="card-body">
      <div class="stitle">행동</div>
      <div class="step-row"><div class="step-num">1</div><div class="step-content"><h4>마무리 제품 도포</h4></div></div>
      <div class="step-row"><div class="step-num">2</div><div class="step-content"><h4>시술 후 주의사항 안내</h4><p>시술 마무리 단계에서 미진한 경우 보충</p></div></div>
      <div class="step-row"><div class="step-num">3</div><div class="step-content"><h4>귀중품 및 소지품 안내</h4></div></div>
      <div class="stitle">스크립트</div>
      <div class="sc">
        <p>시술 모두 마무리되었습니다. 고생 많으셨습니다.</p>
        <p>오늘 시술받으시면서 불편하신 점 없으셨나요?</p>
        <p>다음 일정 확인 위해 데스크로 나오시면 됩니다.</p>
      </div>
      <div class="cg">
        <div class="ci">불편사항 체크 완료</div>
        <div class="ci">주의사항 안내 완료</div>
        <div class="ci">다음 일정 확인 안내</div>
        <div class="ci">소지품 확인</div>
      </div>
    </div>
  </div>

</div><!-- /sec-nurse -->

<!-- ===== 관리 Basic ===== -->
<div id="sec-care" class="section">

  <div class="card">
    <div class="card-head"><div><h3>관리 Basic — 준비 및 고객 맞이</h3><p>모든 관리 시술 공통 적용</p></div><div class="badge badge-purple">공통</div></div>
    <div class="card-body">
      <div class="stitle">사전 준비</div>
      <div class="step-row"><div class="step-num">1</div><div class="step-content"><h4>룸 환경 세팅</h4><p>룸 미스트 분사 / 적정 실내온도 확인 / 베드 온도 사전 세팅 / 편안한 음악 / 조명 조절 / 수건·가운·어메니티 위치 세팅</p></div></div>
      <div class="step-row"><div class="step-num">2</div><div class="step-content"><h4>장비·소모품 준비</h4><p>해당 관리 기기 전원 ON 및 정상 작동 확인 / 소모품 충분히 준비 / 도구 소독 상태 확인</p></div></div>
      <div class="stitle">고객 맞이 스크립트</div>
      <div class="sc">
        <p>OO님, 안녕하세요. 피부관리사 OOO입니다.</p>
        <p>시술실로 안내해드리겠습니다.</p>
        <p>오늘 관리 받으시기 전, 따뜻한 수건 먼저 준비해드리겠습니다.</p>
        <p>다과도 같이 준비해드렸으니 더 필요하신 게 있으면 말씀해 주세요.</p>
        <p>외투는 옷걸이에, 소지품은 이쪽 금고에 보관해드리겠습니다. 금고 비밀번호는 원하시는 번호로 설정하시면 됩니다.</p>
        <p>베드에 편하게 누우시면 됩니다. 혹시 온도는 괜찮으세요?</p>
      </div>
    </div>
  </div>

  <div class="card">
    <div class="card-head"><div><h3>관리 Basic — 클렌징</h3><p>케이스별 클렌징 프로세스 및 사진촬영 안내</p></div><div class="badge badge-teal">클렌징</div></div>
    <div class="card-body">
      <div class="stitle">클렌징 전 확인사항</div>
      <div class="cg">
        <div class="ci">클렌징 여부 체크 (제품 발림 범위 확인)</div>
        <div class="ci">속눈썹 연장 여부 체크</div>
        <div class="ci">손소독 시행</div>
        <div class="ci">온습포 온도 테스트 (손목 안쪽)</div>
      </div>
      <div class="stitle">케이스별 프로세스</div>
      <div class="sc"><div class="sc-tag">케이스 1 — 기초만 바르고 온 경우</div><p>온습포만 원할 경우: 온습포 → 토너정리</p><p>클렌징 원할 경우: 클렌징 + 정수 → 해면처리 → 물러빙 → 해면처리 → 온습포 → 토너정리</p></div>
      <div class="sc"><div class="sc-tag">케이스 2 — 선크림/베이스만 한 경우</div><p>클렌징 겔 OR 밀크 + 정수 이용 클렌징 러빙 → 해면처리 → 물러빙 → 해면처리 → 온습포 → 토너정리</p></div>
      <div class="sc"><div class="sc-tag">케이스 3 — 포인트 메이크업까지 한 경우</div><p>화장솜 6장 + 면봉 2~3개 + 립 앤 아이 리무버로 포인트 제거 → 클렌징 겔/밀크 + 정수 → 해면 → 물러빙 → 해면처리 → 온습포 → 토너정리</p></div>
      <div class="stitle">온습포 사용법 상세</div>
      <div class="sc">
        <p>① 고객님에게 사용하기 전 손목 안쪽에 온도 테스트</p>
        <p>② 얼굴 위로 지나간 후 이마에서 온도체크 → 괜찮으면 진행 / 뜨거우면 재테스트</p>
        <p>③ 입술 가린 후 위로 살짝 텐션 준 후 삼각접기 진행</p>
        <p>④ 펼쳐서 밑으로 내린 다음 피부결 안쪽에서 바깥쪽으로 닦기</p>
      </div>
      <div class="stitle">토너 정리</div>
      <div class="sc"><p>화장솜에 스킨을 적셔 피부결에 따라 안쪽에서 바깥쪽으로 닦아 드린다.</p></div>
      <div class="stitle">클렌징 스크립트</div>
      <div class="sc">
        <p>클렌징 진행해드릴건데 제품 어디까지 바르고 오셨나요?</p>
        <p>손소독 하고 클렌징 진행해드리겠습니다.</p>
        <div class="sc-tag">케이스 1</div><p>가볍게 온습포로 닦아드려도 될까요?</p>
        <div class="sc-tag">케이스 2</div><p>전용 클렌징 제품 이용해서 클렌징 진행해드리겠습니다.</p>
        <div class="sc-tag">케이스 3</div><p>포인트 메이크업 먼저 클렌징해드리겠습니다. 이어서 전용 클렌징 제품 이용해서 얼굴 전체 클렌징 진행해드리겠습니다.</p>
        <div class="sc-tag">온습포</div><p>따뜻한 타올 이용해서 한번 더 닦아드리겠습니다. 온도 괜찮으신가요?</p>
      </div>
      <div class="stitle">클렌징 후 사진촬영 안내 — 무전 흐름</div>
      <div class="sc">
        <div class="sc-tag">무전 멘트</div><p>OO룸 클렌징 끝났고 포토룸 이동할까요?</p>
        <div class="sc-tag">초진 — 포토룸 이동</div>
        <p>무전: "OO고객님 지금 포토룸 이동하세요." → 룸정리 후: "OO룸 룸정리 완료."</p>
        <p>고객멘트: 고객님 정확한 피부 진단을 위해 포토룸으로 이동 하실겁니다. 얼굴이 건조하시면 발라주세요. (수분크림 샘플 챙겨드리기) ※ 꼭 사진 촬영 이후에 바를것 강조</p>
        <div class="sc-tag">초진 — 대기실 안내</div>
        <p>무전: "OO고객님 대기실 이동하셨습니다. 코디팀 체크해주세요." → 룸정리 후: "OO룸 룸정리 완료."</p>
        <div class="sc-tag">재진 — 포토룸 이동</div>
        <p>무전: "OO룸 클렌징 끝났고 포토 어디로 이동할까요?" → 슬리퍼 안내 → 포토룸까지 동행</p>
      </div>
      <div class="warn"><div class="warn-t">특수 관리 시</div><p>필링, 옥시크라이오 등 특수 관리 시, 해당 시트의 클렌징 프로토콜을 우선 적용</p></div>
    </div>
  </div>

  <div class="card">
    <div class="card-head"><div><h3>관리 Basic — 두피·림프 마사지 (관리 전)</h3><p>릴렉스 효과 · 혈액순환 촉진 · 노폐물 배출</p></div><div class="badge badge-teal">두피마사지</div></div>
    <div class="card-body">
      <div class="vlabel">관리 시작 전 — 두피·림프 마사지 영상</div>
      <div class="vwrap"><iframe src="https://www.youtube.com/embed/py2J0XAPVTw" allowfullscreen></iframe></div>
      <div class="stitle">진행 순서 (각 동작 2회 반복)</div>
      <div class="step-row"><div class="step-num">1</div><div class="step-content"><h4>머리 중앙 3포인트 × 2번</h4></div></div>
      <div class="step-row"><div class="step-num">2</div><div class="step-content"><h4>오른쪽 눈썹산 기준 3포인트 × 2번</h4></div></div>
      <div class="step-row"><div class="step-num">3</div><div class="step-content"><h4>왼쪽 눈썹산 기준 3포인트 × 2번</h4></div></div>
      <div class="step-row"><div class="step-num">4</div><div class="step-content"><h4>두피 전체 쓸어주기 + 후두부 지압 × 2번 (오른쪽)</h4></div></div>
      <div class="step-row"><div class="step-num">5</div><div class="step-content"><h4>두피 전체 쓸어주기 + 후두부 지압 × 2번 (왼쪽)</h4></div></div>
      <div class="step-row"><div class="step-num">6</div><div class="step-content"><h4>목 전체적으로 이완 마사지</h4></div></div>
      <div class="step-row"><div class="step-num">7</div><div class="step-content"><h4>후두부 지압 한 번 더</h4></div></div>
      <div class="step-row"><div class="step-num">8</div><div class="step-content"><h4>마사지 마무리</h4></div></div>
      <div class="stitle">스크립트</div>
      <div class="sc">
        <p>관리 전, 혈액순환과 긴장을 줄이기 위해 두피·림프 마사지를 진행하겠습니다. 혹시라도 아프거나 불편하시면 바로 말씀해 주세요. 압은 조절해 드릴게요.</p>
        <p>손소독 먼저 진행하겠습니다. 알콜향이 살짝 나실 수 있습니다.</p>
        <p>(1단계) 중간 압으로 시작하겠습니다. 압 괜찮으세요?</p>
        <p>(2단계) 오른쪽부터 진행하겠습니다. 불편하시면 말씀해주세요.</p>
        <p>(3단계) 반대쪽도 동일하게 진행하겠습니다.</p>
        <p>(4단계) 고개를 오른쪽으로 천천히 돌려 주시겠어요?</p>
        <p>(5단계) 이번에는 반대쪽 대목 진행하겠습니다. 고개를 왼쪽으로 돌려주세요.</p>
        <p>(6단계) 정면 보시고 편안하게 기대주세요. 호흡은 편안하게 해주세요.</p>
        <p>(마무리) 손소독하고 이어서 관리 진행해 드리겠습니다.</p>
      </div>
      <div class="warn"><div class="warn-t">주의</div><p>너무 강한 압으로 하면 아플 수 있으니 압 조절 필수</p></div>
    </div>
  </div>

  <div class="card">
    <div class="card-head"><div><h3>관리 Basic — 마무리 스트레칭 (데콜테)</h3><p>노폐물 배출 · 근육이완 · 림프 순환 촉진</p></div><div class="badge badge-amber">마무리</div></div>
    <div class="card-body">
      <div class="vlabel">관리 마무리 — 데콜테 스트레칭 영상</div>
      <div class="vwrap"><iframe src="https://www.youtube.com/embed/A0xpOOKyKEc" allowfullscreen></iframe></div>
      <div class="stitle">진행 순서 (각 동작 2회 반복)</div>
      <div class="step-row"><div class="step-num">1</div><div class="step-content"><h4>승모근 풀어주기</h4></div></div>
      <div class="step-row"><div class="step-num">2</div><div class="step-content"><h4>앞수건으로 댄 후 어깨 안쪽 말린 부분 풀어주기</h4></div></div>
      <div class="step-row"><div class="step-num">3</div><div class="step-content"><h4>앞수건으로 댄 후 겨드랑이 림프 풀어주기</h4><p>"팔 만세 한번 해 주시겠어요. 겨드랑이 림프 풀어드릴건데 좀 아플 수 있어요. 압 괜찮으세요?"</p></div></div>
      <div class="step-row"><div class="step-num">4</div><div class="step-content"><h4>팔 풀어주기</h4></div></div>
      <div class="step-row"><div class="step-num">5</div><div class="step-content"><h4>손목 양쪽으로 잡고 당기기</h4></div></div>
      <div class="step-row"><div class="step-num">6</div><div class="step-content"><h4>뒤로 넘겨서 팔 전체적으로 눌러주기</h4></div></div>
      <div class="step-row"><div class="step-num">7</div><div class="step-content"><h4>손목 양쪽으로 잡고 당긴 후 마무리</h4></div></div>
      <div class="step-row"><div class="step-num">8</div><div class="step-content"><h4>천천히 기상 안내</h4><p>오늘 관리와 스트레칭 모두 마쳤습니다. 천천히 일어나주세요. (등을 부드럽게 밀어줌)</p></div></div>
      <div class="step-row"><div class="step-num">9</div><div class="step-content"><h4>귀가 안내</h4><p>귀가 안내 도와드리겠습니다.</p></div></div>
      <div class="stitle">마무리 제품 안내 스크립트</div>
      <div class="sc">
        <p>지금 피부가 예민하고 수분이 빠진 상태라, 자극을 진정시키고 회복에 필요한 피쓰 수딩크림으로 수분을 채워드리겠습니다.</p>
        <p>피부 재생과 장벽을 강화해 회복 속도와 시술 효과 유지력을 높여주는 피쓰 재생크림으로 마무리 해드릴게요.</p>
        <p>자외선 차단제 발라드릴까요?</p>
        <p>약 1주일간 스크럽은 피하시고, 보습과 자외선 차단에 신경 써주세요.</p>
        <p>오늘 관리 후 피부 상태는 어떠세요?</p>
      </div>
      <div class="stitle">룸 정리 — 레이저·기기 관리 (아쿠아필·LDM·수소토닝·더마에스 등)</div>
      <div class="cg">
        <div class="ci">주 장비 전원 OFF 및 원상 복귀 (핸드피스·팁 분리)</div>
        <div class="ci">1회용 팁·패치 의료폐기물 처리 (X자 표시 후 폐기)</div>
        <div class="ci">핸드피스 전용 소독제 또는 알코올솜으로 닦기 ※ 인모드 FX/FORMA: 반드시 전용 솔 사용 (알코올솜 금지)</div>
        <div class="ci">겔 전용 붓은 해면으로 닦거나 물세척 / 다음 고객용 레포트 세팅</div>
      </div>
      <div class="stitle" style="margin-top:4px">룸 정리 — 도구 사용 관리 (필링·LDM·옥시크라이오 등)</div>
      <div class="cg">
        <div class="ci">유리볼·팩볼 세제로 세척 후 건조</div>
        <div class="ci">팩붓 세제로 세척 후 건조 → 살균기에 보관</div>
        <div class="ci">해면(스펀지) 1회 사용 후 즉시 폐기</div>
        <div class="ci">도자(헤드) 에탄올 또는 전용 소독제로 닦기</div>
        <div class="ci">연결 선 정리, 기기 전원 OFF 및 원상 복귀</div>
        <div class="ci">사용한 제품 뚜껑 닫고 정해진 위치에 정리</div>
      </div>
      <div class="stitle" style="margin-top:4px">룸 정리 — 공통 마무리 (모든 관리 후)</div>
      <div class="cg">
        <div class="ci">베드 시트 교체 및 베드 표면 소독 티슈로 닦기</div>
        <div class="ci">룸 바닥 청소 및 룸 미스트 분사</div>
        <div class="ci">금고 내용물 확인 및 비밀번호 초기화</div>
      </div>
    </div>
  </div>

  <div class="card">
    <div class="card-head"><div><h3>관리 Basic — 퇴실 안내</h3><p>마무리 제품 도포 · 불편사항 확인 · 소지품 안내</p></div><div class="badge badge-gray">퇴실</div></div>
    <div class="card-body">
      <div class="stitle">행동</div>
      <div class="step-row"><div class="step-num">1</div><div class="step-content"><h4>마무리 제품 도포</h4></div></div>
      <div class="step-row"><div class="step-num">2</div><div class="step-content"><h4>불편사항 확인</h4></div></div>
      <div class="step-row"><div class="step-num">3</div><div class="step-content"><h4>귀가 주의사항 안내</h4><p>해당 시술 시트의 귀가 안내 스크립트 참조</p></div></div>
      <div class="step-row"><div class="step-num">4</div><div class="step-content"><h4>다음 방문 일정 안내</h4></div></div>
      <div class="step-row"><div class="step-num">5</div><div class="step-content"><h4>귀중품 및 소지품 안내</h4></div></div>
      <div class="stitle">스크립트</div>
      <div class="sc">
        <p>오늘 관리 마무리되었습니다. 고생 많으셨습니다.</p>
        <p>불편하신 점 없으셨나요?</p>
        <p>다음 관리 일정은 데스크에서 확인해드리겠습니다.</p>
        <p>소지품 챙기셔서 데스크로 나오시면 됩니다.</p>
      </div>
      <div class="cg">
        <div class="ci">불편사항 체크 완료</div>
        <div class="ci">귀가 주의사항 안내 완료</div>
        <div class="ci">다음 일정 안내</div>
        <div class="ci">소지품 확인</div>
      </div>
    </div>
  </div>

</div><!-- /sec-care -->

<!-- ===== 원장별 세팅 ===== -->
<div id="sec-doctor" class="section">

  <div class="card">
    <div class="card-head"><div><h3>스컬트라 — 원장님별 세팅</h3></div><div class="badge badge-purple">스컬트라</div></div>
    <div class="card-body">
      <div class="warn"><div class="warn-t">공통 주의사항</div><p>소독 시 헥시딘 꽉 짜서 가볍게 두드리듯 도포 / 지혈 시 수직으로 지긋이 눌러주기 / 혈액 말라있을 경우 웻거즈로 적셔서 닦기</p></div>
      <table>
        <tr><th>원장님</th><th>니들·캐뉼라 세팅</th><th>마취·특이사항</th></tr>
        <tr><td>고범준</td><td>캐뉼라 23G / 펑쳐 21G / 실린지 3CC / 베이스 1번 25G 캐뉼라</td><td>덴탈 마취 기본 준비 (항상 덴탈+)</td></tr>
        <tr><td>김수현</td><td>캐뉼라 25G / 펑쳐 23G / 실린지 1CC / 베이스 1번 25G 캐뉼라</td><td>T자 진동기 기본 세팅 추가</td></tr>
        <tr><td>이정일</td><td>캐뉼라 25G / 펑쳐 23G / 실린지 1CC / 베이스 1번 23G 캐뉼라</td><td>—</td></tr>
        <tr><td>이철희</td><td>캐뉼라 25G / 펑쳐 23G / 실린지 1CC / 베이스 1번 25G 캐뉼라</td><td>덴탈 마취 필수 준비</td></tr>
        <tr><td>정준범</td><td>캐뉼라 25G / 펑쳐 23G / 실린지 1CC / 베이스 1번 25G 캐뉼라</td><td>—</td></tr>
        <tr><td>홍서영</td><td>캐뉼라 25G / 펑쳐 23G / 실린지 1CC / 베이스 1번 25G 캐뉼라</td><td>T자 진동기 기본 세팅 추가</td></tr>
        <tr><td>김민선</td><td>캐뉼라 25G / 펑쳐 23G / 실린지 1CC / 베이스 1번 23G 캐뉼라</td><td>—</td></tr>
        <tr><td>윤태빈</td><td>캐뉼라 23G / 펑쳐 23G / 실린지 1CC (베이스 별도 없음)</td><td>—</td></tr>
        <tr><td>김동휘</td><td>캐뉼라 23G / 펑쳐 23G / 실린지 1CC (베이스 별도 없음)</td><td>—</td></tr>
      </table>
    </div>
  </div>

  <div class="card">
    <div class="card-head"><div><h3>엘란쎄 — 원장님별 세팅</h3></div><div class="badge badge-amber">엘란쎄</div></div>
    <div class="card-body">
      <div class="warn"><div class="warn-t">공통 주의사항</div><p>소독 시 헥시딘 꽉 짜서 가볍게 두드리듯 도포 / 지혈 시 수직으로 지긋이 눌러주기</p></div>
      <table>
        <tr><th>원장님</th><th>니들·캐뉼라 세팅</th><th>마취·특이사항</th></tr>
        <tr><td>고범준</td><td>펑쳐 21G / 캐뉼라 23G / 27G 니들</td><td>덴탈 마취 준비 ○</td></tr>
        <tr><td>김수현</td><td>펑쳐 23G / 캐뉼라 23G</td><td>덴탈 마취 준비 ○ / 엘란쎄 플러스 사용 → 오더 확인 후 믹스</td></tr>
        <tr><td>이정일</td><td>펑쳐 23G / 캐뉼라 23G</td><td>덴탈 마취 준비 ○</td></tr>
        <tr><td>이철희</td><td>펑쳐 23G / 캐뉼라 23G</td><td>덴탈 마취 준비 ○</td></tr>
        <tr><td>정준범</td><td>펑쳐 23G / 캐뉼라 23G</td><td>덴탈 마취 준비 ○</td></tr>
        <tr><td>홍서영</td><td>펑쳐 21G / 캐뉼라 23G</td><td>덴탈 마취 준비 ○</td></tr>
        <tr><td>김민선</td><td>펑쳐 23G / 캐뉼라 23G</td><td>덴탈 마취 준비 ○</td></tr>
        <tr><td>윤태빈</td><td>펑쳐 23G / 캐뉼라 23G</td><td>덴탈 마취 준비 ○</td></tr>
        <tr><td>김동휘</td><td>동봉 니들 사용 (별도 준비 없음)</td><td>—</td></tr>
      </table>
    </div>
  </div>

  <div class="card">
    <div class="card-head"><div><h3>필러 — 원장님별 세팅</h3></div><div class="badge badge-teal">필러</div></div>
    <div class="card-body">
      <div class="warn"><div class="warn-t">공통 주의사항</div><p>소독 시 헥시딘 꽉 짜서 가볍게 두드리듯 도포 / 지혈 시 수직으로 지긋이 눌러주기 / 혈액 말라있을 경우 웻거즈로 적셔서 닦기</p></div>
      <table>
        <tr><th>원장님</th><th>니들·캐뉼라 세팅</th><th>마취·특이사항</th></tr>
        <tr><td>고범준</td><td>캐뉼라 23G·25G / 니들 23G·27G</td><td>덴탈 마취 준비 ○</td></tr>
        <tr><td>김수현</td><td>오더 확인 후 캐뉼라·니들 세팅 (필러 오더지 반드시 확인)</td><td>—</td></tr>
        <tr><td>이정일</td><td>오더 확인 후 캐뉼라·니들 세팅</td><td>—</td></tr>
        <tr><td>이철희</td><td>캐뉼라·니들 굵기 오더 확인 후 세팅</td><td>덴탈 마취 준비 ○</td></tr>
        <tr><td>정준범</td><td>캐뉼라·니들 굵기 오더 확인 후 세팅</td><td>덴탈 마취 준비 ○</td></tr>
        <tr><td>홍서영</td><td>캐뉼라·니들 굵기 오더 확인 후 세팅</td><td>덴탈 마취 준비 ○</td></tr>
        <tr><td>김민선</td><td>캐뉼라·니들 굵기 오더 확인 후 세팅</td><td>덴탈 마취 준비 ○</td></tr>
        <tr><td>윤태빈</td><td>니들 굵기 오더 확인 후 세팅 (23G 눈밑 / 21G 팔자, 원장님 확인 후 개봉)</td><td>덴탈 마취 준비 ○</td></tr>
        <tr><td>김동휘</td><td>오더 확인 후 세팅</td><td>—</td></tr>
      </table>
    </div>
  </div>

  <div class="card">
    <div class="card-head"><div><h3>리쥬란 오리지널 — 원장님별 세팅</h3></div><div class="badge badge-purple">리쥬란 오리지널</div></div>
    <div class="card-body">
      <div class="warn"><div class="warn-t">공통 주의사항</div><p>소독 시 헥시딘 꽉 짜서 가볍게 두드리듯 도포 / 지혈 시 수직으로 지긋이 눌러주기</p></div>
      <table>
        <tr><th>원장님</th><th>실린지·니들 세팅</th></tr>
        <tr><td>고범준</td><td>30G 숏 니들 / 락실린지 사용 (일반 실린지)</td></tr>
        <tr><td>김수현</td><td>락실린지 준비 ○ / 리쥬란 전 종류: 234G 니들 사용</td></tr>
        <tr><td>이정일</td><td>락실린지 준비 ○</td></tr>
        <tr><td>이철희</td><td>오리지널: 락실린지 준비 ○ / 나머지(HB·SB 등): 일반 실린지 / 리쥬란 전 종류: 234G 니들</td></tr>
        <tr><td>정준범</td><td>락실린지 → 본체에 니들 끼워서 33G 니들 사용</td></tr>
        <tr><td>홍서영</td><td>락실린지 준비 ○ / 33G 니들 사용</td></tr>
        <tr><td>김민선</td><td>오리지널·SB: 락실린지 준비 ○ / 오리지널·SB: 234G 니들 사용</td></tr>
        <tr><td>윤태빈</td><td>락실린지 → 본체에 니들 끼워서 33G 니들 사용</td></tr>
        <tr><td>김동휘</td><td>동봉 니들 사용</td></tr>
      </table>
    </div>
  </div>

  <div class="card">
    <div class="card-head"><div><h3>리쥬란 HB·아이 — 원장님별 세팅</h3></div><div class="badge badge-teal">리쥬란 HB·아이</div></div>
    <div class="card-body">
      <div class="warn"><div class="warn-t">공통 주의사항</div><p>소독 시 헥시딘 꽉 짜서 가볍게 두드리듯 도포</p></div>
      <table>
        <tr><th>원장님</th><th>니들·실린지 세팅</th></tr>
        <tr><td>고범준</td><td>SB·아이리쥬란: 234G 니들 / HB: 33G 니들</td></tr>
        <tr><td>김수현</td><td>리쥬란 전 종류: 234G 니들</td></tr>
        <tr><td>이정일</td><td>공통 표준 적용</td></tr>
        <tr><td>이철희</td><td>HB·아이: 일반 실린지 + 234G 니들</td></tr>
        <tr><td>정준범</td><td>공통 표준 적용</td></tr>
        <tr><td>홍서영</td><td>락실린지 준비 ○ / 33G 니들</td></tr>
        <tr><td>김민선</td><td>SB·오리지널: 234G 니들</td></tr>
        <tr><td>윤태빈</td><td>공통 표준 적용</td></tr>
        <tr><td>김동휘</td><td>공통 표준 적용</td></tr>
      </table>
    </div>
  </div>

  <div class="card">
    <div class="card-head"><div><h3>리쥬란 SB — 원장님별 세팅</h3></div><div class="badge badge-purple">리쥬란 SB</div></div>
    <div class="card-body">
      <div class="warn"><div class="warn-t">공통 주의사항</div><p>소독 시 헥시딘 꽉 짜서 가볍게 두드리듯 도포</p></div>
      <table>
        <tr><th>원장님</th><th>니들·실린지 세팅</th></tr>
        <tr><td>고범준</td><td>SB: 234G 니들 / 락실린지 (일반 실린지)</td></tr>
        <tr><td>김수현</td><td>234G 니들 사용</td></tr>
        <tr><td>이정일</td><td>공통 표준 적용</td></tr>
        <tr><td>이철희</td><td>SB: 일반 실린지 + 234G 니들</td></tr>
        <tr><td>정준범</td><td>공통 표준 적용</td></tr>
        <tr><td>홍서영</td><td>공통 표준 적용</td></tr>
        <tr><td>김민선</td><td>SB·오리지널: 락실린지 ○ + 234G 니들</td></tr>
        <tr><td>윤태빈</td><td>공통 표준 적용</td></tr>
        <tr><td>김동휘</td><td>공통 표준 적용</td></tr>
      </table>
    </div>
  </div>

  <div class="card">
    <div class="card-head"><div><h3>침샘보톡스 (윤곽·사각턱) — 원장님별 세팅</h3></div><div class="badge badge-coral">침샘보톡스</div></div>
    <div class="card-body">
      <div class="warn"><div class="warn-t">공통 주의사항</div><p>소독 시 헥시딘 꽉 짜서 가볍게 두드리듯 도포 / 지혈 시 수직으로 지긋이 눌러주기</p></div>
      <table>
        <tr><th>원장님</th><th>세팅 특이사항</th></tr>
        <tr><td>고범준</td><td>롱니들 준비 ○</td></tr>
        <tr><td>김수현</td><td>롱니들 준비 ○</td></tr>
        <tr><td>이정일</td><td>롱니들 준비 ○</td></tr>
        <tr><td>이철희</td><td>롱니들 준비 ○ / 턱 니들 별도 추가 준비 ○</td></tr>
        <tr><td>정준범</td><td>롱니들 준비 ○</td></tr>
        <tr><td>홍서영</td><td>롱니들 준비 ○</td></tr>
        <tr><td>김민선</td><td>롱니들 준비 ○</td></tr>
        <tr><td>윤태빈</td><td>롱니들 준비 ○</td></tr>
        <tr><td>김동휘</td><td>롱니들 준비 ○</td></tr>
      </table>
    </div>
  </div>

  <div class="card">
    <div class="card-head"><div><h3>브이올렛 — 원장님별 세팅</h3></div><div class="badge badge-amber">브이올렛</div></div>
    <div class="card-body">
      <div class="warn"><div class="warn-t">공통 주의사항</div><p>소독 시 헥시딘 꽉 짜서 가볍게 두드리듯 도포 / 지혈 시 수직으로 지긋이 눌러주기</p></div>
      <table>
        <tr><th>원장님</th><th>니들 세팅</th></tr>
        <tr><td>고범준</td><td>33G 니들 준비</td></tr>
        <tr><td>김수현</td><td>33G 니들 준비</td></tr>
        <tr><td>이정일</td><td>30G 2/1 니들 준비 + 33G 니들 추가 준비</td></tr>
        <tr><td>이철희</td><td>33G 니들 준비</td></tr>
        <tr><td>정준범</td><td>30G 2/1 니들 준비</td></tr>
        <tr><td>홍서영</td><td>30G 2/1 니들 준비</td></tr>
        <tr><td>김민선</td><td>33G 니들 준비</td></tr>
        <tr><td>윤태빈</td><td>33G 니들 준비</td></tr>
        <tr><td>김동휘</td><td>33G 니들 준비</td></tr>
      </table>
    </div>
  </div>

</div><!-- /sec-doctor -->

<script>
const PW = '1234'; // ← 여기서 비밀번호 변경

function checkPw(){
  const v = document.getElementById('pwInput').value;
  if(v === PW){
    document.getElementById('lockScreen').classList.add('hidden');
  } else {
    document.getElementById('pwErr').style.display = 'block';
    document.getElementById('pwInput').value = '';
    document.getElementById('pwInput').focus();
  }
}

function showSec(s){
  ['home','anesthesia','nurse','care','doctor'].forEach(id=>{
    document.getElementById('sec-'+id).classList.toggle('visible', id===s);
  });
  document.querySelectorAll('.nav-btn').forEach((b,i)=>{
    b.classList.toggle('active', ['home','anesthesia','nurse','care','doctor'][i]===s);
  });
}
</script>
</body>
</html>
