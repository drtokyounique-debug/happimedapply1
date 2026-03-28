<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>HappiMED 希望の処方箋プロジェクト｜エントリーフォーム</title>
<link href="https://fonts.googleapis.com/css2?family=Noto+Serif+JP:wght@300;400;600;700&family=Noto+Sans+JP:wght@300;400;500;700&family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;0,700;1,300;1,400&display=swap" rel="stylesheet">
<style>
  :root {
    --navy:       #0a1628;
    --deep-blue:  #0d2144;
    --mid-blue:   #1a3a6c;
    --gold:       #c8a96e;
    --gold-light: #e8c98a;
    --white:      #f8f6f1;
    --off-white:  #f0ede6;
    --light-gray: #e2ddd4;
    --border:     #d0c9be;
    --text:       #2c3a4a;
    --muted:      #7a8a9c;
    --error:      #8b1a2a;
    --success:    #1a5c3a;
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  html { scroll-behavior: smooth; }

  body {
    background: var(--navy);
    font-family: 'Noto Sans JP', sans-serif;
    color: var(--text);
    min-height: 100vh;
    position: relative;
    overflow-x: hidden;
  }

  /* Background pattern */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background:
      repeating-linear-gradient(90deg, transparent, transparent 59px, rgba(200,169,110,0.04) 59px, rgba(200,169,110,0.04) 60px),
      repeating-linear-gradient(0deg,  transparent, transparent 59px, rgba(200,169,110,0.04) 59px, rgba(200,169,110,0.04) 60px);
    pointer-events: none;
    z-index: 0;
  }

  /* Decorative circle */
  body::after {
    content: '';
    position: fixed;
    top: -200px; right: -200px;
    width: 600px; height: 600px;
    border: 1px solid rgba(200,169,110,0.08);
    border-radius: 50%;
    pointer-events: none;
    z-index: 0;
  }

  .page-wrap {
    position: relative;
    z-index: 1;
    max-width: 740px;
    margin: 0 auto;
    padding: 60px 24px 80px;
  }

  /* ── HEADER ── */
  .page-header {
    text-align: center;
    margin-bottom: 52px;
    animation: fadeDown 0.7s ease both;
  }

  @keyframes fadeDown {
    from { opacity: 0; transform: translateY(-16px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  .header-eyebrow {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 14px;
    margin-bottom: 20px;
  }

  .eyebrow-line {
    width: 40px; height: 1px;
    background: rgba(200,169,110,0.5);
  }

  .eyebrow-text {
    font-family: 'Cormorant Garamond', serif;
    font-size: 11px;
    letter-spacing: 0.35em;
    color: var(--gold);
    text-transform: uppercase;
  }

  .header-logo {
    font-family: 'Cormorant Garamond', serif;
    font-size: 52px;
    font-weight: 700;
    color: var(--white);
    letter-spacing: 0.04em;
    line-height: 1;
    margin-bottom: 6px;
  }

  .header-logo span { color: var(--gold); }

  .header-project {
    font-family: 'Noto Serif JP', serif;
    font-size: 16px;
    font-weight: 700;
    color: var(--gold);
    letter-spacing: 0.14em;
    margin-bottom: 18px;
  }

  .header-desc {
    font-size: 13px;
    line-height: 2;
    color: rgba(248,246,241,0.6);
    font-weight: 300;
    max-width: 500px;
    margin: 0 auto;
    letter-spacing: 0.04em;
  }

  .header-deadline {
    display: inline-flex;
    align-items: center;
    gap: 10px;
    margin-top: 20px;
    border: 1px solid rgba(200,169,110,0.35);
    padding: 8px 20px;
  }

  .deadline-label {
    font-family: 'Cormorant Garamond', serif;
    font-size: 10px;
    letter-spacing: 0.25em;
    color: var(--gold);
    text-transform: uppercase;
  }

  .deadline-date {
    font-size: 13px;
    font-weight: 700;
    color: var(--white);
    font-family: 'Noto Serif JP', serif;
    letter-spacing: 0.06em;
  }

  /* ── FORM CARD ── */
  .form-card {
    background: var(--white);
    position: relative;
    animation: fadeUp 0.7s 0.15s ease both;
  }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(20px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  .form-card-top {
    height: 5px;
    background: linear-gradient(to right, var(--gold), var(--gold-light), var(--gold));
  }

  .form-inner {
    padding: 48px 52px 52px;
  }

  /* ── SECTION HEADING ── */
  .form-section {
    margin-bottom: 40px;
  }

  .form-section + .form-section {
    padding-top: 36px;
    border-top: 1px solid var(--light-gray);
  }

  .section-header {
    display: flex;
    align-items: center;
    gap: 12px;
    margin-bottom: 26px;
  }

  .section-num {
    width: 28px; height: 28px;
    background: var(--navy);
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: 'Cormorant Garamond', serif;
    font-size: 13px;
    font-weight: 600;
    color: var(--gold);
    flex-shrink: 0;
  }

  .section-title-wrap {}

  .section-en {
    font-family: 'Cormorant Garamond', serif;
    font-size: 10px;
    letter-spacing: 0.28em;
    color: var(--gold);
    text-transform: uppercase;
    display: block;
    margin-bottom: 2px;
  }

  .section-jp {
    font-family: 'Noto Serif JP', serif;
    font-size: 16px;
    font-weight: 700;
    color: var(--navy);
    letter-spacing: 0.08em;
  }

  /* ── FIELD ── */
  .field-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 20px;
    margin-bottom: 20px;
  }

  .field-row.full { grid-template-columns: 1fr; }
  .field-row.thirds { grid-template-columns: 1fr 1fr 1fr; }

  .field {
    display: flex;
    flex-direction: column;
    gap: 7px;
  }

  .field-label {
    font-size: 11.5px;
    font-weight: 500;
    color: var(--navy);
    letter-spacing: 0.06em;
    display: flex;
    align-items: center;
    gap: 6px;
  }

  .required-mark {
    display: inline-block;
    background: var(--navy);
    color: var(--gold);
    font-family: 'Cormorant Garamond', serif;
    font-size: 9px;
    padding: 1px 5px;
    letter-spacing: 0.1em;
  }

  .optional-mark {
    display: inline-block;
    border: 1px solid var(--border);
    color: var(--muted);
    font-size: 9px;
    padding: 1px 6px;
    letter-spacing: 0.1em;
    font-family: 'Cormorant Garamond', serif;
  }

  .field-note {
    font-size: 10.5px;
    color: var(--muted);
    font-weight: 300;
    margin-top: -2px;
    letter-spacing: 0.03em;
  }

  input[type="text"],
  input[type="email"],
  input[type="tel"],
  input[type="number"],
  select,
  textarea {
    width: 100%;
    padding: 11px 14px;
    border: 1.5px solid var(--border);
    background: var(--white);
    font-family: 'Noto Sans JP', sans-serif;
    font-size: 13px;
    font-weight: 300;
    color: var(--text);
    outline: none;
    transition: border-color 0.2s, box-shadow 0.2s;
    -webkit-appearance: none;
    border-radius: 0;
  }

  input:focus,
  select:focus,
  textarea:focus {
    border-color: var(--navy);
    box-shadow: 0 0 0 3px rgba(10,22,40,0.07);
  }

  input::placeholder,
  textarea::placeholder {
    color: var(--muted);
    font-weight: 300;
  }

  textarea {
    resize: vertical;
    min-height: 130px;
    line-height: 1.9;
  }

  select {
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='8' viewBox='0 0 12 8'%3E%3Cpath d='M1 1l5 5 5-5' stroke='%230a1628' stroke-width='1.5' fill='none' stroke-linecap='round'/%3E%3C/svg%3E");
    background-repeat: no-repeat;
    background-position: right 14px center;
    padding-right: 36px;
    cursor: pointer;
  }

  /* Radio / Checkbox group */
  .radio-group,
  .check-group {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
  }

  .radio-label,
  .check-label {
    display: flex;
    align-items: center;
    gap: 8px;
    cursor: pointer;
    font-size: 13px;
    font-weight: 300;
    color: var(--text);
    padding: 9px 16px;
    border: 1.5px solid var(--border);
    transition: border-color 0.2s, background 0.2s;
    user-select: none;
  }

  .radio-label:hover,
  .check-label:hover {
    border-color: var(--navy);
    background: var(--off-white);
  }

  .radio-label input,
  .check-label input {
    width: 14px; height: 14px;
    accent-color: var(--navy);
    flex-shrink: 0;
  }

  .radio-label:has(input:checked),
  .check-label:has(input:checked) {
    border-color: var(--navy);
    background: rgba(10,22,40,0.04);
  }

  /* Character counter */
  .char-count {
    text-align: right;
    font-size: 10px;
    color: var(--muted);
    margin-top: 4px;
    font-family: 'Cormorant Garamond', serif;
    letter-spacing: 0.05em;
  }

  /* ── NOTICE BOX ── */
  .notice-box {
    background: var(--off-white);
    border-left: 3px solid var(--gold);
    padding: 16px 20px;
    margin-bottom: 20px;
  }

  .notice-box p {
    font-size: 12px;
    line-height: 1.9;
    color: var(--text);
    font-weight: 300;
    letter-spacing: 0.03em;
  }

  .notice-box strong {
    font-weight: 500;
    color: var(--navy);
  }

  /* ── AGREEMENT ── */
  .agreement-wrap {
    border: 1.5px solid var(--border);
    padding: 20px;
    margin-bottom: 32px;
  }

  .agreement-text {
    font-size: 12px;
    line-height: 2;
    color: var(--text);
    font-weight: 300;
    margin-bottom: 14px;
  }

  .agree-check {
    display: flex;
    align-items: flex-start;
    gap: 10px;
    cursor: pointer;
    font-size: 13px;
    font-weight: 500;
    color: var(--navy);
  }

  .agree-check input {
    width: 16px; height: 16px;
    accent-color: var(--navy);
    flex-shrink: 0;
    margin-top: 2px;
  }

  /* ── SUBMIT ── */
  .submit-area {
    text-align: center;
  }

  .submit-btn {
    display: inline-flex;
    align-items: center;
    gap: 14px;
    background: var(--navy);
    color: var(--white);
    border: none;
    padding: 18px 56px;
    font-family: 'Noto Serif JP', serif;
    font-size: 15px;
    font-weight: 700;
    letter-spacing: 0.12em;
    cursor: pointer;
    position: relative;
    overflow: hidden;
    transition: background 0.25s;
  }

  .submit-btn::before {
    content: '';
    position: absolute;
    inset: 0;
    background: linear-gradient(135deg, transparent 40%, rgba(200,169,110,0.15));
    opacity: 0;
    transition: opacity 0.3s;
  }

  .submit-btn:hover {
    background: var(--mid-blue);
  }

  .submit-btn:hover::before { opacity: 1; }

  .submit-btn-arrow {
    font-size: 18px;
    color: var(--gold);
    line-height: 1;
    transition: transform 0.2s;
  }

  .submit-btn:hover .submit-btn-arrow {
    transform: translateX(4px);
  }

  .submit-note {
    margin-top: 14px;
    font-size: 11px;
    color: rgba(248,246,241,0.4);
    font-weight: 300;
    letter-spacing: 0.05em;
  }

  /* ── FOOTER ── */
  .page-footer {
    text-align: center;
    margin-top: 40px;
    animation: fadeUp 0.7s 0.3s ease both;
  }

  .footer-brand {
    font-family: 'Cormorant Garamond', serif;
    font-size: 15px;
    font-weight: 700;
    color: var(--white);
    letter-spacing: 0.1em;
    margin-bottom: 6px;
  }

  .footer-brand span { color: var(--gold); }

  .footer-org {
    font-size: 10px;
    color: rgba(248,246,241,0.3);
    font-weight: 300;
    letter-spacing: 0.1em;
  }

  /* ── SUCCESS MODAL ── */
  .modal-overlay {
    display: none;
    position: fixed;
    inset: 0;
    background: rgba(10,22,40,0.85);
    z-index: 100;
    align-items: center;
    justify-content: center;
    padding: 24px;
  }

  .modal-overlay.active { display: flex; }

  .modal-box {
    background: var(--white);
    max-width: 480px;
    width: 100%;
    text-align: center;
    animation: popIn 0.4s cubic-bezier(0.34,1.56,0.64,1) both;
  }

  @keyframes popIn {
    from { opacity: 0; transform: scale(0.88); }
    to   { opacity: 1; transform: scale(1); }
  }

  .modal-top { height: 5px; background: linear-gradient(to right, var(--gold), var(--gold-light), var(--gold)); }

  .modal-inner { padding: 44px 40px; }

  .modal-icon {
    width: 52px; height: 52px;
    background: var(--navy);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    margin: 0 auto 20px;
  }

  .modal-icon svg { width: 22px; height: 22px; }

  .modal-title {
    font-family: 'Noto Serif JP', serif;
    font-size: 20px;
    font-weight: 700;
    color: var(--navy);
    margin-bottom: 12px;
    letter-spacing: 0.06em;
  }

  .modal-body {
    font-size: 13px;
    line-height: 2;
    color: var(--text);
    font-weight: 300;
    margin-bottom: 28px;
  }

  .modal-close {
    background: var(--navy);
    color: var(--white);
    border: none;
    padding: 12px 36px;
    font-family: 'Noto Serif JP', serif;
    font-size: 13px;
    font-weight: 700;
    letter-spacing: 0.1em;
    cursor: pointer;
  }

  /* ── VALIDATION ── */
  .field-error {
    font-size: 11px;
    color: var(--error);
    margin-top: 4px;
    display: none;
    letter-spacing: 0.03em;
  }

  input.invalid, select.invalid, textarea.invalid {
    border-color: var(--error);
  }

  @media (max-width: 600px) {
    .form-inner { padding: 32px 24px 40px; }
    .field-row { grid-template-columns: 1fr; }
    .field-row.thirds { grid-template-columns: 1fr; }
    .submit-btn { padding: 16px 36px; font-size: 14px; }
  }
</style>
</head>
<body>

<div class="page-wrap">

  <!-- HEADER -->
  <div class="page-header">
    <div class="header-eyebrow">
      <div class="eyebrow-line"></div>
      <div class="eyebrow-text">Entry Form — First Cohort 2026</div>
      <div class="eyebrow-line"></div>
    </div>
    <div class="header-logo">Happi<span>MED</span></div>
    <div class="header-project">希望の処方箋プロジェクト</div>
    <div class="header-desc">
      未来を作る小さな一歩。共につくる希望の処方箋。<br>
      体験型学習支援プログラム 一期生 エントリーフォーム
    </div>
    <div class="header-deadline">
      <span class="deadline-label">Deadline</span>
      <span class="deadline-date">2026年4月26日（日）23:59</span>
    </div>
  </div>

  <!-- FORM CARD -->
  <div class="form-card">
    <div class="form-card-top"></div>
    <div class="form-inner">

      <form id="entryForm" novalidate>

        <!-- ① 基本情報 -->
        <div class="form-section">
          <div class="section-header">
            <div class="section-num">1</div>
            <div class="section-title-wrap">
              <span class="section-en">Basic Information</span>
              <span class="section-jp">基本情報</span>
            </div>
          </div>

          <div class="field-row">
            <div class="field">
              <label class="field-label" for="lastName">
                姓（名字）<span class="required-mark">必須</span>
              </label>
              <input type="text" id="lastName" name="lastName" placeholder="山田" required>
              <div class="field-error" id="lastNameError">姓を入力してください</div>
            </div>
            <div class="field">
              <label class="field-label" for="firstName">
                名（下の名前）<span class="required-mark">必須</span>
              </label>
              <input type="text" id="firstName" name="firstName" placeholder="太郎" required>
              <div class="field-error" id="firstNameError">名を入力してください</div>
            </div>
          </div>

          <div class="field-row">
            <div class="field">
              <label class="field-label" for="lastNameKana">
                姓（フリガナ）<span class="required-mark">必須</span>
              </label>
              <input type="text" id="lastNameKana" name="lastNameKana" placeholder="ヤマダ" required>
              <div class="field-error" id="lastNameKanaError">フリガナを入力してください</div>
            </div>
            <div class="field">
              <label class="field-label" for="firstNameKana">
                名（フリガナ）<span class="required-mark">必須</span>
              </label>
              <input type="text" id="firstNameKana" name="firstNameKana" placeholder="タロウ" required>
              <div class="field-error" id="firstNameKanaError">フリガナを入力してください</div>
            </div>
          </div>

          <div class="field-row thirds">
            <div class="field">
              <label class="field-label" for="age">年齢<span class="required-mark">必須</span></label>
              <input type="number" id="age" name="age" placeholder="18" min="13" max="30" required>
              <div class="field-error" id="ageError">年齢を入力してください</div>
            </div>
            <div class="field">
              <label class="field-label" for="school">
                学校区分<span class="required-mark">必須</span>
              </label>
              <select id="school" name="school" required>
                <option value="">選択してください</option>
                <option value="highschool">高校生</option>
                <option value="university">大学生</option>
                <option value="graduate">大学院生</option>
                <option value="junior">中学生（要相談）</option>
                <option value="other">その他</option>
              </select>
              <div class="field-error" id="schoolError">学校区分を選択してください</div>
            </div>
            <div class="field">
              <label class="field-label" for="grade">学年<span class="required-mark">必須</span></label>
              <input type="text" id="grade" name="grade" placeholder="例：大学2年" required>
              <div class="field-error" id="gradeError">学年を入力してください</div>
            </div>
          </div>

          <div class="field-row">
            <div class="field">
              <label class="field-label" for="schoolName">
                学校名・学部<span class="optional-mark">任意</span>
              </label>
              <input type="text" id="schoolName" name="schoolName" placeholder="例：○○大学 医学部">
            </div>
            <div class="field">
              <label class="field-label" for="pref">
                居住都道府県<span class="required-mark">必須</span>
              </label>
              <select id="pref" name="pref" required>
                <option value="">選択してください</option>
                <option>北海道</option><option>青森県</option><option>岩手県</option>
                <option>宮城県</option><option>秋田県</option><option>山形県</option>
                <option>福島県</option><option>茨城県</option><option>栃木県</option>
                <option>群馬県</option><option>埼玉県</option><option>千葉県</option>
                <option>東京都</option><option>神奈川県</option><option>新潟県</option>
                <option>富山県</option><option>石川県</option><option>福井県</option>
                <option>山梨県</option><option>長野県</option><option>岐阜県</option>
                <option>静岡県</option><option>愛知県</option><option>三重県</option>
                <option>滋賀県</option><option>京都府</option><option>大阪府</option>
                <option>兵庫県</option><option>奈良県</option><option>和歌山県</option>
                <option>鳥取県</option><option>島根県</option><option>岡山県</option>
                <option>広島県</option><option>山口県</option><option>徳島県</option>
                <option>香川県</option><option>愛媛県</option><option>高知県</option>
                <option>福岡県</option><option>佐賀県</option><option>長崎県</option>
                <option>熊本県</option><option>大分県</option><option>宮崎県</option>
                <option>鹿児島県</option><option>沖縄県</option>
              </select>
              <div class="field-error" id="prefError">都道府県を選択してください</div>
            </div>
          </div>

          <div class="field-row">
            <div class="field">
              <label class="field-label" for="email">
                メールアドレス<span class="required-mark">必須</span>
              </label>
              <input type="email" id="email" name="email" placeholder="example@email.com" required>
              <div class="field-error" id="emailError">有効なメールアドレスを入力してください</div>
            </div>
            <div class="field">
              <label class="field-label" for="emailConfirm">
                メールアドレス（確認）<span class="required-mark">必須</span>
              </label>
              <input type="email" id="emailConfirm" name="emailConfirm" placeholder="example@email.com" required>
              <div class="field-error" id="emailConfirmError">メールアドレスが一致しません</div>
            </div>
          </div>

          <div class="field-row">
            <div class="field">
              <label class="field-label" for="tel">
                電話番号<span class="optional-mark">任意</span>
              </label>
              <input type="tel" id="tel" name="tel" placeholder="090-0000-0000">
            </div>
            <div class="field">
              <label class="field-label">
                参加形式の希望<span class="required-mark">必須</span>
              </label>
              <div class="radio-group">
                <label class="radio-label">
                  <input type="radio" name="format" value="online"> オンライン
                </label>
                <label class="radio-label">
                  <input type="radio" name="format" value="inperson"> 対面（渋谷）
                </label>
                <label class="radio-label">
                  <input type="radio" name="format" value="hybrid"> ハイブリッド
                </label>
              </div>
              <div class="field-error" id="formatError">参加形式を選択してください</div>
            </div>
          </div>
        </div>

        <!-- ② 関心・背景 -->
        <div class="form-section">
          <div class="section-header">
            <div class="section-num">2</div>
            <div class="section-title-wrap">
              <span class="section-en">Background & Interest</span>
              <span class="section-jp">関心・背景</span>
            </div>
          </div>

          <div class="field-row full">
            <div class="field">
              <label class="field-label">
                関心のある分野（複数選択可）<span class="optional-mark">任意</span>
              </label>
              <div class="check-group">
                <label class="check-label"><input type="checkbox" name="interest" value="medical"> 医療・臨床</label>
                <label class="check-label"><input type="checkbox" name="interest" value="wellbeing"> Wellbeing・精神保健</label>
                <label class="check-label"><input type="checkbox" name="interest" value="ai"> 医療AI・テクノロジー</label>
                <label class="check-label"><input type="checkbox" name="interest" value="social"> 社会的処方・地域医療</label>
                <label class="check-label"><input type="checkbox" name="interest" value="startup"> 起業・事業開発</label>
                <label class="check-label"><input type="checkbox" name="interest" value="patient"> 患者支援・当事者活動</label>
                <label class="check-label"><input type="checkbox" name="interest" value="other"> その他</label>
              </div>
            </div>
          </div>

          <div class="field-row full" style="margin-top:20px;">
            <div class="field">
              <label class="field-label" for="howKnow">
                HappiMEDを知ったきっかけ<span class="optional-mark">任意</span>
              </label>
              <select id="howKnow" name="howKnow">
                <option value="">選択してください</option>
                <option value="sns">SNS（Twitter / Instagram 等）</option>
                <option value="friend">知人・友人からの紹介</option>
                <option value="school">学校・先生からの紹介</option>
                <option value="web">Web検索</option>
                <option value="event">イベント・説明会</option>
                <option value="other">その他</option>
              </select>
            </div>
          </div>
        </div>

        <!-- ③ 志望動機・課題意識 -->
        <div class="form-section">
          <div class="section-header">
            <div class="section-num">3</div>
            <div class="section-title-wrap">
              <span class="section-en">Motivation & Vision</span>
              <span class="section-jp">志望動機・課題意識</span>
            </div>
          </div>

          <div class="notice-box">
            <p>
              <strong>記入のポイント：</strong>正解や立派な実績は不要です。<br>
              「なぜこのプログラムに参加したいのか」「社会のどんな課題に自分事として向き合いたいか」を、あなた自身の言葉で書いてください。実績よりも、<strong>思いの真剣さ</strong>を重視します。
            </p>
          </div>

          <div class="field-row full">
            <div class="field">
              <label class="field-label" for="motivation">
                志望動機<span class="required-mark">必須</span>
              </label>
              <div class="field-note">なぜHappiMEDの希望の処方箋プロジェクトに参加したいのか、教えてください。（200〜400字程度）</div>
              <textarea id="motivation" name="motivation" placeholder="例：医学部で学ぶ中で、薬や治療では解決できない患者さんの苦しみを目の当たりにし、社会的な処方の必要性を感じました。このプログラムを通じて..." required></textarea>
              <div class="char-count"><span id="motivationCount">0</span> / 400字</div>
              <div class="field-error" id="motivationError">志望動機を入力してください（200字以上）</div>
            </div>
          </div>

          <div class="field-row full">
            <div class="field">
              <label class="field-label" for="issue">
                取り組みたい社会課題<span class="required-mark">必須</span>
              </label>
              <div class="field-note">Wellbeing・医療・社会に関して、あなたが自分事として感じている課題を教えてください。実績がなくても構いません。（200〜400字程度）</div>
              <textarea id="issue" name="issue" placeholder="例：私の祖母が介護施設に入ってから、社会的に孤立していくのを感じました。医療の問題だけでなく、繋がりの喪失が健康に与える影響について..." required></textarea>
              <div class="char-count"><span id="issueCount">0</span> / 400字</div>
              <div class="field-error" id="issueError">取り組みたい社会課題を入力してください（200字以上）</div>
            </div>
          </div>

          <div class="field-row full">
            <div class="field">
              <label class="field-label" for="selfPR">
                自己PR・これまでの経験<span class="optional-mark">任意</span>
              </label>
              <div class="field-note">活動実績、研究、ボランティア、アルバイトなど、これまでの経験を自由に記載してください。経験がなくても選考に影響しません。</div>
              <textarea id="selfPR" name="selfPR" placeholder="例：高校生のときにX学校の文化祭実行委員長を務め、..." style="min-height:100px;"></textarea>
              <div class="char-count"><span id="selfPRCount">0</span> / 300字</div>
            </div>
          </div>

          <div class="field-row full">
            <div class="field">
              <label class="field-label" for="question">
                質問・その他<span class="optional-mark">任意</span>
              </label>
              <textarea id="question" name="question" placeholder="プログラムへの質問や、伝えたいことがあればご記入ください。" style="min-height:80px;"></textarea>
            </div>
          </div>
        </div>

        <!-- ④ 説明会参加 -->
        <div class="form-section">
          <div class="section-header">
            <div class="section-num">4</div>
            <div class="section-title-wrap">
              <span class="section-en">Information Session</span>
              <span class="section-jp">説明会への参加予定</span>
            </div>
          </div>

          <div class="field-row full">
            <div class="field">
              <label class="field-label">
                参加予定の説明会日程（複数選択可）<span class="optional-mark">任意</span>
              </label>
              <div class="check-group">
                <label class="check-label"><input type="checkbox" name="session" value="0405"> 4月5日（日）18:00〜</label>
                <label class="check-label"><input type="checkbox" name="session" value="0412"> 4月12日（日）18:00〜</label>
                <label class="check-label"><input type="checkbox" name="session" value="0419"> 4月19日（日）18:00〜</label>
                <label class="check-label"><input type="checkbox" name="session" value="0426"> 4月26日（日）18:00〜</label>
                <label class="check-label"><input type="checkbox" name="session" value="none"> 参加予定なし</label>
              </div>
              <div class="field-note" style="margin-top:8px;">説明会はすべてオンライン開催、1時間程度です。</div>
            </div>
          </div>
        </div>

        <!-- 同意 -->
        <div class="agreement-wrap">
          <div class="agreement-text">
            ご記入いただいた個人情報は、希望の処方箋プロジェクトの選考・運営・ご連絡の目的にのみ使用いたします。第三者への提供は行いません。<br>
            選考面談は、渋谷駅近く・株式会社クロスメディスン オフィスにてオフラインで実施します（日程は個別にご連絡いたします）。
          </div>
          <label class="agree-check">
            <input type="checkbox" id="agree" name="agree" required>
            上記の内容および個人情報の取り扱いに同意します
          </label>
          <div class="field-error" id="agreeError" style="margin-top:8px;">同意のチェックが必要です</div>
        </div>

        <div class="submit-area">
          <button type="submit" class="submit-btn">
            エントリーを送信する
            <span class="submit-btn-arrow">→</span>
          </button>
          <div class="submit-note">送信後、ご登録のメールアドレスに確認メールをお送りします</div>
        </div>

      </form>
    </div>
  </div>

  <!-- FOOTER -->
  <div class="page-footer">
    <div class="footer-brand">Happi<span>MED</span> 希望の処方箋プロジェクト 2026</div>
    <div class="footer-org">ほまれプリンシプル プログラム事務局 ／ 協賛：株式会社クロスメディスン・かすかべ整形外科・内科 ほまれクリニック</div>
  </div>

</div>

<!-- SUCCESS MODAL -->
<div class="modal-overlay" id="modalOverlay">
  <div class="modal-box">
    <div class="modal-top"></div>
    <div class="modal-inner">
      <div class="modal-icon">
        <svg viewBox="0 0 24 24" fill="none" stroke="#c8a96e" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
          <polyline points="20 6 9 17 4 12"/>
        </svg>
      </div>
      <div class="modal-title">エントリーを受け付けました</div>
      <div class="modal-body">
        ご応募ありがとうございます。<br>
        ご登録のメールアドレスに確認メールをお送りしました。<br><br>
        選考面談（オフライン・渋谷）の日程については、<br>
        5月上旬にご連絡いたします。
      </div>
      <button class="modal-close" onclick="document.getElementById('modalOverlay').classList.remove('active')">閉じる</button>
    </div>
  </div>
</div>

<script>
  // Character counters
  function setupCounter(id, countId, max) {
    const el = document.getElementById(id);
    const counter = document.getElementById(countId);
    if (!el || !counter) return;
    el.addEventListener('input', () => {
      const len = el.value.length;
      counter.textContent = len;
      counter.style.color = len > max ? '#8b1a2a' : '#7a8a9c';
    });
  }
  setupCounter('motivation', 'motivationCount', 400);
  setupCounter('issue', 'issueCount', 400);
  setupCounter('selfPR', 'selfPRCount', 300);

  // Validation helpers
  function showError(id, show) {
    const el = document.getElementById(id);
    if (el) el.style.display = show ? 'block' : 'none';
  }

  function markInvalid(id, invalid) {
    const el = document.getElementById(id);
    if (el) {
      if (invalid) el.classList.add('invalid');
      else el.classList.remove('invalid');
    }
  }

  function validateEmail(email) {
    return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
  }

  // Form submit
  document.getElementById('entryForm').addEventListener('submit', function(e) {
    e.preventDefault();
    let valid = true;

    // lastName
    const lastName = document.getElementById('lastName').value.trim();
    markInvalid('lastName', !lastName);
    showError('lastNameError', !lastName);
    if (!lastName) valid = false;

    // firstName
    const firstName = document.getElementById('firstName').value.trim();
    markInvalid('firstName', !firstName);
    showError('firstNameError', !firstName);
    if (!firstName) valid = false;

    // lastNameKana
    const lastNameKana = document.getElementById('lastNameKana').value.trim();
    markInvalid('lastNameKana', !lastNameKana);
    showError('lastNameKanaError', !lastNameKana);
    if (!lastNameKana) valid = false;

    // firstNameKana
    const firstNameKana = document.getElementById('firstNameKana').value.trim();
    markInvalid('firstNameKana', !firstNameKana);
    showError('firstNameKanaError', !firstNameKana);
    if (!firstNameKana) valid = false;

    // age
    const age = document.getElementById('age').value;
    markInvalid('age', !age);
    showError('ageError', !age);
    if (!age) valid = false;

    // school
    const school = document.getElementById('school').value;
    markInvalid('school', !school);
    showError('schoolError', !school);
    if (!school) valid = false;

    // grade
    const grade = document.getElementById('grade').value.trim();
    markInvalid('grade', !grade);
    showError('gradeError', !grade);
    if (!grade) valid = false;

    // pref
    const pref = document.getElementById('pref').value;
    markInvalid('pref', !pref);
    showError('prefError', !pref);
    if (!pref) valid = false;

    // email
    const email = document.getElementById('email').value.trim();
    const emailOk = validateEmail(email);
    markInvalid('email', !emailOk);
    showError('emailError', !emailOk);
    if (!emailOk) valid = false;

    // emailConfirm
    const emailConfirm = document.getElementById('emailConfirm').value.trim();
    const emailMatch = email === emailConfirm && emailOk;
    markInvalid('emailConfirm', !emailMatch);
    showError('emailConfirmError', !emailMatch);
    if (!emailMatch) valid = false;

    // format
    const format = document.querySelector('input[name="format"]:checked');
    showError('formatError', !format);
    if (!format) valid = false;

    // motivation
    const motivation = document.getElementById('motivation').value.trim();
    const motivationOk = motivation.length >= 50;
    markInvalid('motivation', !motivationOk);
    showError('motivationError', !motivationOk);
    if (!motivationOk) valid = false;

    // issue
    const issue = document.getElementById('issue').value.trim();
    const issueOk = issue.length >= 50;
    markInvalid('issue', !issueOk);
    showError('issueError', !issueOk);
    if (!issueOk) valid = false;

    // agree
    const agree = document.getElementById('agree').checked;
    showError('agreeError', !agree);
    if (!agree) valid = false;

    if (valid) {
      document.getElementById('modalOverlay').classList.add('active');
      // ここで実際のフォーム送信処理を追加
      // e.g. fetch('/api/submit', { method: 'POST', body: new FormData(this) })
    } else {
      // Scroll to first error
      const firstError = document.querySelector('.invalid, input.invalid, select.invalid, textarea.invalid');
      if (firstError) firstError.scrollIntoView({ behavior: 'smooth', block: 'center' });
    }
  });

  // Real-time validation clear on input
  document.querySelectorAll('input, select, textarea').forEach(el => {
    el.addEventListener('input', () => {
      el.classList.remove('invalid');
      const errEl = document.getElementById(el.id + 'Error');
      if (errEl) errEl.style.display = 'none';
    });
  });
</script>
</body>
</html>
