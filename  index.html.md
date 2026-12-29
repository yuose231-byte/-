<!DOCTYPE html>    
<html lang="ar" dir="rtl">    
<head>    
  <meta charset="UTF-8" />    
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />    
  <title>مركز تلاع العلي لتعليم القيادة — امتحان النظري (الفئة الثالثة والرابعة)</title>    
  <style>    
    :root {    
      --bg: #f4f7fb;    
      --surface: #ffffff;    
      --surface-soft: #eef3f9;    
      --surface-alt: #f9fbfe;    
      --primary: #0f3d68;    
      --primary-dark: #092744;    
      --primary-light: #e6eff8;    
      --accent: #b45309;    
      --success: #0f766e;    
      --success-bg: #ecfdf5;    
      --success-border: #6ee7b7;    
      --danger: #b91c1c;    
      --danger-bg: #fef2f2;    
      --danger-border: #fca5a5;    
      --text: #102033;    
      --muted: #52637a;    
      --border: #d7e1ec;    
      --radius-lg: 18px;    
      --radius-md: 12px;    
      --radius-sm: 8px;    
      --shadow: 0 8px 24px rgba(15, 61, 104, 0.07);    
    }    
    
    * {    
      box-sizing: border-box;    
    }    
    
    body {    
      margin: 0;    
      font-family: "Segoe UI", Tahoma, Arial, sans-serif;    
      background: var(--bg);    
      color: var(--text);    
      line-height: 1.65;    
    }    
    
    .container {    
      max-width: 1180px;    
      margin: 0 auto;    
      padding: 18px 16px 48px;    
    }    
    
    header.site-header {    
      background: linear-gradient(135deg, var(--primary-dark), var(--primary));    
      color: #fff;    
      border-radius: var(--radius-lg);    
      padding: 22px 24px;    
      box-shadow: var(--shadow);    
      margin-bottom: 18px;    
    }    
    
    .header-top {    
      display: flex;    
      flex-wrap: wrap;    
      justify-content: space-between;    
      align-items: center;    
      gap: 16px;    
    }    
    
    .brand-title {    
      margin: 0 0 6px;    
      font-size: 1.55rem;    
      font-weight: 800;    
    }    
    
    .brand-sub {    
      margin: 0;    
      font-size: 0.96rem;    
      color: #dbeafe;    
    }    
    
    .contact-card {    
      background: rgba(255, 255, 255, 0.12);    
      border: 1px solid rgba(255, 255, 255, 0.24);    
      border-radius: var(--radius-md);    
      padding: 10px 14px;    
      display: flex;    
      flex-wrap: wrap;    
      align-items: center;    
      gap: 10px;    
    }    
    
    .contact-label {    
      font-size: 0.82rem;    
      color: #bfdbfe;    
      display: block;    
    }    
    
    .phone-link {    
      color: #ffffff;    
      font-weight: 800;    
      font-size: 1.05rem;    
      text-decoration: none;    
      direction: ltr;    
      display: inline-block;    
    }    
    
    .phone-link:hover {    
      text-decoration: underline;    
    }    
    
    .btn {    
      border: 1px solid var(--border);    
      background: var(--surface);    
      color: var(--text);    
      padding: 9px 14px;    
      border-radius: var(--radius-sm);    
      font-family: inherit;    
      font-size: 0.92rem;    
      font-weight: 600;    
      cursor: pointer;    
      transition: all 0.15s ease;    
      display: inline-flex;    
      align-items: center;    
      gap: 6px;    
      text-decoration: none;    
    }    
    
    .btn:hover:not(:disabled) {    
      background: var(--surface-soft);    
      border-color: #b7c7d9;    
    }    
    
    .btn:disabled {    
      opacity: 0.45;    
      cursor: not-allowed;    
    }    
    
    .btn-primary {    
      background: var(--primary);    
      color: #fff;    
      border-color: var(--primary);    
    }    
    
    .btn-primary:hover:not(:disabled) {    
      background: var(--primary-dark);    
    }    
    
    .btn-accent {    
      background: var(--accent);    
      color: #fff;    
      border-color: var(--accent);    
    }    
    
    .btn-light-outline {    
      background: rgba(255, 255, 255, 0.14);    
      color: #fff;    
      border-color: rgba(255, 255, 255, 0.35);    
    }    
    
    .btn-light-outline:hover:not(:disabled) {    
      background: rgba(255, 255, 255, 0.24);    
    }    
    
    .header-meta {    
      margin-top: 16px;    
      padding-top: 14px;    
      border-top: 1px solid rgba(255, 255, 255, 0.18);    
      display: flex;    
      flex-wrap: wrap;    
      gap: 10px;    
      align-items: center;    
      justify-content: space-between;    
      font-size: 0.88rem;    
    }    
    
    .badges-row {    
      display: flex;    
      flex-wrap: wrap;    
      gap: 8px;    
    }    
    
    .badge {    
      background: rgba(255, 255, 255, 0.14);    
      padding: 4px 10px;    
      border-radius: 999px;    
      font-size: 0.84rem;    
    }    
    
    .nav-tabs {    
      display: flex;    
      flex-wrap: wrap;    
      gap: 8px;    
      margin-bottom: 16px;    
    }    
    
    .nav-tab {    
      padding: 10px 18px;    
      border-radius: var(--radius-md);    
      border: 1px solid var(--border);    
      background: var(--surface);    
      font-family: inherit;    
      font-size: 0.95rem;    
      font-weight: 700;    
      color: var(--muted);    
      cursor: pointer;    
    }    
    
    .nav-tab.active {    
      background: var(--primary);    
      color: #fff;    
      border-color: var(--primary);    
    }    
    
    .card {    
      background: var(--surface);    
      border: 1px solid var(--border);    
      border-radius: var(--radius-lg);    
      padding: 20px;    
      box-shadow: var(--shadow);    
      margin-bottom: 18px;    
    }    
    
    .card-title {    
      margin: 0 0 12px;    
      font-size: 1.12rem;    
      font-weight: 800;    
      color: var(--primary-dark);    
    }    
    
    .controls-grid {    
      display: grid;    
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));    
      gap: 14px;    
      align-items: end;    
    }    
    
    .control-group label {    
      display: block;    
      font-size: 0.86rem;    
      font-weight: 700;    
      color: var(--muted);    
      margin-bottom: 6px;    
    }    
    
    select.control-select {    
      width: 100%;    
      padding: 10px 12px;    
      border-radius: var(--radius-sm);    
      border: 1px solid var(--border);    
      background: var(--surface-alt);    
      font-family: inherit;    
      font-size: 0.94rem;    
      color: var(--text);    
    }    
    
    .sound-controls {    
      display: flex;    
      flex-wrap: wrap;    
      gap: 8px;    
      align-items: center;    
    }    
    
    .sections-grid {    
      display: grid;    
      grid-template-columns: repeat(auto-fill, minmax(245px, 1fr));    
      gap: 12px;    
    }    
    
    .section-box {    
      border: 1px solid var(--border);    
      background: var(--surface-alt);    
      border-radius: var(--radius-md);    
      padding: 14px;    
      cursor: pointer;    
      transition: all 0.15s ease;    
      text-align: right;    
      font-family: inherit;    
      width: 100%;    
    }    
    
    .section-box:hover {    
      border-color: var(--primary);    
      background: var(--primary-light);    
    }    
    
    .section-box.active {    
      border-color: var(--primary);    
      background: var(--primary-light);    
      box-shadow: inset 0 0 0 1px var(--primary);    
    }    
    
    .section-name {    
      font-weight: 800;    
      font-size: 0.98rem;    
      color: var(--primary-dark);    
      margin-bottom: 4px;    
    }    
    
    .section-meta {    
      font-size: 0.84rem;    
      color: var(--muted);    
    }    
    
    .stats-strip {    
      display: grid;    
      grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));    
      gap: 10px;    
      margin-top: 14px;    
      padding-top: 14px;    
      border-top: 1px solid var(--border);    
    }    
    
    .stat-pill {    
      background: var(--surface-soft);    
      border-radius: var(--radius-sm);    
      padding: 10px 12px;    
      text-align: center;    
    }    
    
    .stat-val {    
      font-size: 1.15rem;    
      font-weight: 800;    
      color: var(--primary);    
      display: block;    
    }    
    
    .stat-lbl {    
      font-size: 0.8rem;    
      color: var(--muted);    
    }    
    
    .question-layout {    
      display: grid;    
      grid-template-columns: minmax(260px, 340px) 1fr;    
      gap: 20px;    
      align-items: start;    
    }    
    
    @media (max-width: 820px) {    
      .question-layout {    
        grid-template-columns: 1fr;    
      }    
    }    
    
    .sign-card {    
      background: var(--surface-alt);    
      border: 1px solid var(--border);    
      border-radius: var(--radius-md);    
      padding: 16px;    
      text-align: center;    
    }    
    
    .sign-token {    
      display: inline-flex;    
      align-items: center;    
      justify-content: center;    
      min-width: 88px;    
      height: 88px;    
      padding: 0 14px;    
      border-radius: 16px;    
      font-weight: 900;    
      font-size: 1.05rem;    
      margin: 6px auto 12px;    
      border: 3px solid var(--primary);    
      background: #fff;    
      color: var(--primary-dark);    
    }    
    
    .sign-token.warning {    
      border-color: #dc2626;    
      background: #fef2f2;    
      color: #991b1b;    
    }    
    
    .sign-token.priority {    
      border-color: #d97706;    
      background: #fffbeb;    
      color: #92400e;    
    }    
    
    .sign-token.prohibition {    
      border-color: #b91c1c;    
      background: #fff1f2;    
      color: #881337;    
    }    
    
    .sign-token.mandatory {    
      border-color: #1d4ed8;    
      background: #eff6ff;    
      color: #1e3a8a;    
    }    
    
    .sign-token.guide {    
      border-color: #0f766e;    
      background: #f0fdfa;    
      color: #115e59;    
    }    
    
    .sign-title {    
      font-weight: 800;    
      font-size: 1.02rem;    
      color: var(--text);    
      margin-bottom: 4px;    
    }    
    
    .sign-group {    
      font-size: 0.84rem;    
      color: var(--muted);    
      margin-bottom: 10px;    
    }    
    
    .sign-ref-link {    
      font-size: 0.83rem;    
      color: var(--primary);    
      font-weight: 700;    
      text-decoration: none;    
    }    
    
    .sign-ref-link:hover {    
      text-decoration: underline;    
    }    
    
    .q-header {    
      display: flex;    
      flex-wrap: wrap;    
      justify-content: space-between;    
      align-items: center;    
