<!DOCTYPE html>
<html lang="km">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BranchTrack — Logistics Management</title>
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&family=Noto+Sans+Khmer:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"/>
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
<style>
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
:root{
  --primary:#1B4FD8;
  --primary-dark:#1440B8;
  --primary-light:#EEF2FF;
  --primary-mid:#C7D4FB;
  --accent:#F59E0B;
  --danger:#EF4444;
  --danger-bg:#FEF2F2;
  --success:#10B981;
  --success-bg:#ECFDF5;
  --warning:#F59E0B;
  --warning-bg:#FFFBEB;
  --transit:#3B82F6;
  --transit-bg:#EFF6FF;

  --bg:#F4F6FA;
  --surface:#FFFFFF;
  --surface-2:#F8F9FC;
  --border:#E2E8F1;
  --border-light:#EEF1F8;
  --text:#0F1729;
  --text-2:#4A5878;
  --text-3:#8896B0;
  --text-inv:#FFFFFF;

  --dark-bg:#0B0F1A;
  --dark-panel:#101623;
  --dark-surface:#161D2E;
  --dark-border:rgba(255,255,255,.07);
  --dark-text:#E2E8F0;
  --dark-muted:#3E4D6A;

  --r:10px;
  --r-lg:14px;
  --shadow-sm:0 1px 3px rgba(0,0,0,.06),0 1px 2px rgba(0,0,0,.04);
  --shadow:0 4px 16px rgba(0,0,0,.08),0 1px 4px rgba(0,0,0,.04);
  --shadow-lg:0 12px 40px rgba(0,0,0,.12),0 4px 12px rgba(0,0,0,.06);
  --shadow-xl:0 24px 60px rgba(0,0,0,.18),0 8px 20px rgba(0,0,0,.08);
  --tr:all .18s cubic-bezier(.4,0,.2,1);
}
html{font-size:14px}
body{font-family:'Plus Jakarta Sans','Noto Sans Khmer',sans-serif;background:var(--bg);color:var(--text);min-height:100vh;-webkit-font-smoothing:antialiased}

/* ── AI SUPPORT CHAT ── */
#ai-chat-fab{
  position:fixed;bottom:24px;right:24px;z-index:9999;
  width:52px;height:52px;border-radius:50%;
  background:linear-gradient(135deg,#2563EB,#1B4FD8);
  border:none;cursor:pointer;
  display:none;align-items:center;justify-content:center;
  box-shadow:0 4px 20px rgba(27,79,216,.5),0 0 0 0 rgba(27,79,216,.3);
  animation:fabPulse 2.5s infinite;
  transition:transform .2s,box-shadow .2s;
  font-size:1.3rem;
}
#ai-chat-fab:hover{transform:scale(1.1);box-shadow:0 6px 28px rgba(27,79,216,.6)}
@keyframes fabPulse{0%,100%{box-shadow:0 4px 20px rgba(27,79,216,.5),0 0 0 0 rgba(27,79,216,.3)}50%{box-shadow:0 4px 20px rgba(27,79,216,.5),0 0 0 10px rgba(27,79,216,.0)}}
#ai-chat-fab.open{animation:none;background:linear-gradient(135deg,#374151,#1F2937)}

#ai-chat-panel{
  position:fixed;bottom:86px;right:24px;z-index:9998;
  width:360px;max-height:520px;
  background:#0F1729;
  border:1px solid rgba(255,255,255,.1);
  border-radius:18px;
  box-shadow:0 24px 60px rgba(0,0,0,.6),0 0 0 1px rgba(27,79,216,.15);
  display:none;flex-direction:column;overflow:hidden;
  animation:chatSlideIn .25s cubic-bezier(.34,1.56,.64,1);
}
#ai-chat-panel.open{display:flex}
@keyframes chatSlideIn{from{opacity:0;transform:translateY(20px) scale(.95)}to{opacity:1;transform:translateY(0) scale(1)}}

.chat-head{
  background:linear-gradient(135deg,#0A1628,#112040);
  padding:14px 16px;
  display:flex;align-items:center;gap:10px;
  border-bottom:1px solid rgba(255,255,255,.07);flex-shrink:0;
}
.chat-head-icon{
  width:34px;height:34px;border-radius:10px;
  background:linear-gradient(135deg,#2563EB,#1B4FD8);
  display:flex;align-items:center;justify-content:center;
  font-size:.95rem;flex-shrink:0;
  box-shadow:0 2px 12px rgba(27,79,216,.5);
}
.chat-head-info{flex:1}
.chat-head-title{font-size:.82rem;font-weight:800;color:#E2E8F0;letter-spacing:-.2px}
.chat-head-sub{font-size:.62rem;color:#3E4D6A;font-family:'JetBrains Mono',monospace;margin-top:1px}
.chat-status-dot{width:7px;height:7px;border-radius:50%;background:#10B981;box-shadow:0 0 6px #10B981;flex-shrink:0}
.chat-close-btn{background:none;border:none;color:#3E4D6A;cursor:pointer;font-size:1.1rem;padding:2px 4px;transition:color .15s}
.chat-close-btn:hover{color:#8A9EC0}

.chat-messages{
  flex:1;overflow-y:auto;padding:14px 14px 8px;
  display:flex;flex-direction:column;gap:10px;
  scrollbar-width:thin;scrollbar-color:rgba(255,255,255,.08) transparent;
}
.chat-messages::-webkit-scrollbar{width:4px}
.chat-messages::-webkit-scrollbar-thumb{background:rgba(255,255,255,.08);border-radius:4px}

.chat-msg{display:flex;flex-direction:column;gap:3px;max-width:88%}
.chat-msg.user{align-self:flex-end;align-items:flex-end}
.chat-msg.ai{align-self:flex-start;align-items:flex-start}
.chat-bubble{
  padding:9px 13px;border-radius:14px;
  font-size:.78rem;line-height:1.55;
}
.chat-msg.user .chat-bubble{
  background:linear-gradient(135deg,#1B4FD8,#2563EB);
  color:#fff;border-radius:14px 14px 4px 14px;
}
.chat-msg.ai .chat-bubble{
  background:rgba(255,255,255,.06);border:1px solid rgba(255,255,255,.07);
  color:#C8D6F0;border-radius:14px 14px 14px 4px;
}
.chat-msg-time{font-size:.58rem;color:#2A3A56;font-family:'JetBrains Mono',monospace}

.chat-typing{display:flex;align-items:center;gap:5px;padding:9px 13px;background:rgba(255,255,255,.04);border:1px solid rgba(255,255,255,.06);border-radius:14px 14px 14px 4px;width:fit-content}
.typing-dot{width:6px;height:6px;border-radius:50%;background:#3E4D6A;animation:typingBounce 1.2s infinite}
.typing-dot:nth-child(2){animation-delay:.2s}
.typing-dot:nth-child(3){animation-delay:.4s}
@keyframes typingBounce{0%,60%,100%{transform:translateY(0)}30%{transform:translateY(-5px);background:#4A7AEA}}

.chat-suggestions{
  padding:8px 14px 10px;display:flex;flex-wrap:wrap;gap:5px;flex-shrink:0;
  border-top:1px solid rgba(255,255,255,.04);
}
.chat-sug-btn{
  background:rgba(27,79,216,.12);border:1px solid rgba(27,79,216,.2);
  color:#4A7AEA;font-size:.65rem;font-weight:600;
  padding:4px 10px;border-radius:20px;cursor:pointer;
  font-family:'Plus Jakarta Sans',sans-serif;transition:all .15s;
}
.chat-sug-btn:hover{background:rgba(27,79,216,.25);color:#7BAFF8}

.chat-input-row{
  display:flex;gap:7px;padding:10px 12px;
  border-top:1px solid rgba(255,255,255,.07);flex-shrink:0;
  background:rgba(0,0,0,.2);
}
.chat-input{
  flex:1;background:rgba(255,255,255,.05);
  border:1px solid rgba(255,255,255,.08);
  border-radius:10px;padding:8px 12px;
  color:#C8D6F0;font-family:'Plus Jakarta Sans',sans-serif;font-size:.77rem;
  outline:none;transition:border-color .15s;
  resize:none;
}
.chat-input:focus{border-color:rgba(27,79,216,.5);background:rgba(255,255,255,.07)}
.chat-input::placeholder{color:#1E2A3A}
.chat-send-btn{
  width:36px;height:36px;border-radius:10px;
  background:linear-gradient(135deg,#1B4FD8,#2563EB);
  border:none;cursor:pointer;
  display:flex;align-items:center;justify-content:center;
  font-size:.9rem;flex-shrink:0;
  box-shadow:0 2px 10px rgba(27,79,216,.35);
  transition:all .15s;align-self:flex-end;
}
.chat-send-btn:hover{background:linear-gradient(135deg,#1440B8,#1B4FD8);transform:translateY(-1px)}
.chat-send-btn:disabled{opacity:.4;cursor:not-allowed;transform:none}

.page{display:none;min-height:100vh}
.page.active{display:flex;flex-direction:column}
#page-admin.active,#page-staff.active{flex-direction:row}

.topbar{
  position:fixed;top:0;left:0;right:0;height:54px;
  background:#0B0F1A;
  border-bottom:1px solid rgba(255,255,255,.08);
  display:flex;align-items:center;justify-content:space-between;
  padding:0 16px;z-index:100;gap:10px;
}
.topbar-brand{display:flex;align-items:center;gap:9px;flex-shrink:0}
.topbar-logo{
  width:30px;height:30px;
  background:linear-gradient(135deg,#2563EB,#1B4FD8);
  border-radius:7px;
  display:flex;align-items:center;justify-content:center;
  font-size:.78rem;font-weight:800;color:#fff;
  font-family:'Plus Jakarta Sans',sans-serif;flex-shrink:0;
  box-shadow:0 2px 10px rgba(27,79,216,.5),inset 0 1px 0 rgba(255,255,255,.15);
  text-shadow:0 1px 2px rgba(0,0,0,.3);
}
.topbar-name{font-size:.86rem;font-weight:700;color:#fff;letter-spacing:-.2px;white-space:nowrap}
.topbar-name span{color:#4A7AEA}
.topbar-tag{font-size:.55rem;font-weight:600;color:#3E4D6A;text-transform:uppercase;letter-spacing:1px;background:rgba(255,255,255,.04);padding:2px 7px;border-radius:4px;border:1px solid rgba(255,255,255,.06);white-space:nowrap}
.topbar-right{display:flex;align-items:center;gap:6px;flex-shrink:0}
.topbar-right a{
  font-size:.72rem;font-weight:600;color:#3E4D6A;
  padding:5px 11px;border-radius:6px;cursor:pointer;transition:var(--tr);
  border:1px solid transparent;text-decoration:none;white-space:nowrap;
}
.topbar-right a:hover{color:#fff;border-color:rgba(255,255,255,.1);background:rgba(255,255,255,.06)}
.topbar-right a.btn-login{
  background:var(--primary);color:#fff;border-color:#1440B8;
  box-shadow:0 2px 8px rgba(27,79,216,.3);
}
.topbar-right a.btn-login:hover{background:#1440B8}

.apikey-wrap{display:flex;align-items:center;gap:5px;background:rgba(255,255,255,.03);border:1px solid rgba(255,255,255,.06);border-radius:7px;padding:4px 9px;flex:1;min-width:0;max-width:260px}
.apikey-dot{width:6px;height:6px;border-radius:50%;background:#1E2A3A;flex-shrink:0}
.apikey-dot.connected{background:var(--success)}
.apikey-wrap input[type=password],.apikey-wrap input[type=text]{background:none;border:none;outline:none;color:#6A7A96;font-family:'JetBrains Mono',monospace;font-size:.68rem;width:100%;min-width:0}
.apikey-wrap input::placeholder{color:#1E2A3A}
.apikey-wrap button{background:none;border:none;cursor:pointer;color:#2A3550;font-size:.75rem;padding:0 2px;transition:color .15s;flex-shrink:0}
.apikey-wrap button:hover{color:#6A7A96}
@media(max-width:600px){
  .apikey-wrap{display:none}
  .topbar-tag{display:none}
}

.mode-toggle{
  display:flex;align-items:center;
  background:rgba(255,255,255,.06);
  border:1px solid rgba(255,255,255,.09);
  border-radius:8px;padding:3px;gap:2px;flex-shrink:0;
}
.mode-btn{
  display:flex;align-items:center;gap:5px;
  padding:5px 11px;border-radius:6px;border:none;
  font-family:'Plus Jakarta Sans',sans-serif;
  font-size:.72rem;font-weight:600;cursor:pointer;
  transition:all .18s cubic-bezier(.4,0,.2,1);
  background:transparent;color:#3E4D6A;white-space:nowrap;
}
.mode-btn svg{width:13px;height:13px;flex-shrink:0;opacity:.7}
.mode-btn.active{
  background:#1B4FD8;color:#fff;
  box-shadow:0 2px 8px rgba(27,79,216,.45);
}
.mode-btn.active svg{opacity:1}

/* ── PAGE 1 FORM ── */
#page-form{background:var(--bg);padding-top:54px}
.form-layout{
  display:flex;align-items:flex-start;justify-content:center;
  padding:24px 14px 48px;gap:16px;flex-wrap:wrap;
}

.form-card{
  width:100%;max-width:540px;
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:var(--r-lg);
  box-shadow:var(--shadow);
  overflow:hidden;
  animation:fadeUp .35s ease;
}
@keyframes fadeUp{from{opacity:0;transform:translateY(16px)}to{opacity:1;transform:translateY(0)}}

.form-head{
  background:linear-gradient(135deg,#0A1628 0%,#112040 50%,#0D1E3A 100%);
  padding:20px 22px;
  display:flex;align-items:center;gap:12px;
  position:relative;overflow:hidden;
  border-bottom:1px solid rgba(255,255,255,.06);
}
.form-head::before{
  content:'';position:absolute;right:-30px;top:-30px;
  width:120px;height:120px;border-radius:50%;
  background:radial-gradient(circle,rgba(27,79,216,.25),transparent 70%);
}
.form-head::after{
  content:'';position:absolute;bottom:-20px;left:40px;
  width:80px;height:80px;border-radius:50%;
  background:radial-gradient(circle,rgba(245,158,11,.12),transparent 70%);
}
.head-icon{
  width:44px;height:44px;
  background:linear-gradient(135deg,#2563EB,#1B4FD8);
  border-radius:10px;
  display:flex;align-items:center;justify-content:center;
  font-size:1.2rem;flex-shrink:0;
  position:relative;z-index:1;
  box-shadow:0 4px 20px rgba(27,79,216,.5),0 1px 0 rgba(255,255,255,.1) inset;
  border:1px solid rgba(255,255,255,.1);
}
.head-text{position:relative;z-index:1}
.head-text h1{color:#fff;font-size:.95rem;font-weight:700;letter-spacing:-.2px}
.head-text p{color:#4A6080;font-size:.72rem;margin-top:2px;font-family:'Noto Sans Khmer',sans-serif;font-weight:400}
.head-badge{
  margin-left:auto;position:relative;z-index:1;
  background:rgba(27,79,216,.3);border:1px solid rgba(27,79,216,.5);
  color:#7BAFF8;font-size:.58rem;font-weight:700;text-transform:uppercase;
  letter-spacing:.8px;padding:3px 9px;border-radius:20px;white-space:nowrap;
}

.form-body{padding:24px 26px}

/* STEPS */
.steps-row{
  display:flex;align-items:center;
  margin-bottom:22px;
  padding:14px 18px;
  background:linear-gradient(135deg,#F8FAFF 0%,#EEF3FF 100%);
  border:1px solid #D6E2FF;
  border-radius:14px;
  position:relative;
  box-shadow:0 2px 8px rgba(27,79,216,.06),inset 0 1px 0 rgba(255,255,255,.8);
}
.step-item{
  display:flex;flex-direction:column;align-items:center;
  flex:1;position:relative;gap:5px;
}
.step-item:not(:last-child)::after{
  content:'';
  position:absolute;
  left:calc(50% + 20px);
  right:calc(-50% + 20px);
  top:19px;
  height:2px;
  background:linear-gradient(90deg,#D6E2FF,#E8EEFF);
  border-radius:2px;
  transition:all .5s ease;
}
.step-item.done:not(:last-child)::after{
  background:linear-gradient(90deg,#10B981,#34D399);
  box-shadow:0 0 6px rgba(16,185,129,.3);
}
.step-item.active:not(:last-child)::after{
  background:linear-gradient(90deg,rgba(27,79,216,.4),#D6E2FF);
}
.step-circle{
  width:38px;height:38px;border-radius:50%;
  display:flex;align-items:center;justify-content:center;
  font-size:.72rem;font-weight:800;flex-shrink:0;
  border:2px solid #D6E2FF;
  background:#fff;
  color:#94A3B8;
  transition:all .35s cubic-bezier(.34,1.56,.64,1);
  position:relative;z-index:1;
  box-shadow:0 2px 6px rgba(0,0,0,.06),inset 0 1px 0 rgba(255,255,255,.9);
}
.step-item.active .step-circle{
  background:linear-gradient(145deg,#3B6FEA,#1B4FD8);
  border-color:transparent;
  color:#fff;
  width:42px;height:42px;
  font-size:.78rem;
  box-shadow:0 0 0 5px rgba(27,79,216,.1),0 6px 18px rgba(27,79,216,.35),inset 0 1px 0 rgba(255,255,255,.25);
}
.step-item.done .step-circle{
  background:linear-gradient(145deg,#10B981,#059669);
  border-color:transparent;
  color:#fff;
  box-shadow:0 0 0 4px rgba(16,185,129,.12),0 4px 12px rgba(16,185,129,.3),inset 0 1px 0 rgba(255,255,255,.2);
}
.step-label{
  font-size:.65rem;font-weight:600;
  color:#94A3B8;
  letter-spacing:.4px;
  transition:all .3s;
  text-transform:uppercase;
}
.step-item.active .step-label{color:#1B4FD8;font-weight:800;letter-spacing:.5px;text-shadow:0 1px 4px rgba(27,79,216,.15);}
.step-item.done .step-label{color:#059669;font-weight:700;}

/* UPLOAD ZONE */
.upload-zone{
  border:2px dashed var(--border);
  border-radius:var(--r);
  background:var(--surface-2);
  padding:22px 16px;
  text-align:center;
  cursor:pointer;
  transition:var(--tr);
  position:relative;overflow:hidden;
  min-height:120px;display:flex;align-items:center;justify-content:center;
}
.upload-zone:hover,.upload-zone.drag{border-color:var(--primary);background:var(--primary-light);}
.upload-zone input[type=file]{position:absolute;inset:0;opacity:0;cursor:pointer;width:100%;height:100%}
.upload-inner{pointer-events:none}
.upload-icon{font-size:1.8rem;margin-bottom:6px}
.upload-text{font-size:.76rem;color:var(--text-3);font-weight:500;line-height:1.6;font-family:'Noto Sans Khmer',sans-serif}
.upload-text strong{color:var(--primary);font-weight:700}
.upload-text small{display:block;font-size:.65rem;color:var(--text-3);margin-top:2px;font-family:'Plus Jakarta Sans',sans-serif}

.upload-preview{display:none;border-radius:9px;overflow:hidden;border:1px solid var(--border);margin-top:10px}
.upload-preview img{width:100%;max-height:180px;object-fit:contain;background:#f0f2f7;display:block}
.preview-bar{background:var(--dark-panel);padding:6px 12px;display:flex;align-items:center;justify-content:space-between}
.preview-bar span{color:#5A6A88;font-size:.68rem;font-family:'JetBrains Mono',monospace}
.preview-bar button{
  background:rgba(239,68,68,.12);color:#EF4444;
  border:none;border-radius:5px;padding:3px 10px;font-size:.65rem;cursor:pointer;
  font-family:inherit;font-weight:600;transition:var(--tr);
}
.preview-bar button:hover{background:rgba(239,68,68,.2)}

/* AI STATUS */
.ai-bar{
  display:flex;align-items:center;gap:9px;
  padding:9px 13px;border-radius:8px;margin-top:8px;
  font-size:.76rem;font-weight:600;
  display:none;
}
.ai-bar.scanning{display:flex;background:var(--warning-bg);color:#92400E;border:1px solid #FDE68A}
.ai-bar.found{display:flex;background:var(--success-bg);color:#065F46;border:1px solid #A7F3D0}
.ai-bar.error{display:flex;background:var(--danger-bg);color:#991B1B;border:1px solid #FECACA}
.ai-spin{width:13px;height:13px;border:2px solid currentColor;border-top-color:transparent;border-radius:50%;animation:spin .65s linear infinite;flex-shrink:0}
@keyframes spin{to{transform:rotate(360deg)}}

/* BRANCH RESULT */
.branch-box{display:none;margin-top:10px;background:var(--primary-light);border:1.5px solid var(--primary-mid);border-radius:var(--r);padding:13px 15px}
.branch-box.show{display:block}
.bb-label{font-size:.58rem;font-weight:700;color:var(--primary);text-transform:uppercase;letter-spacing:.8px;margin-bottom:8px;display:flex;align-items:center;gap:5px}
.bb-label::before{content:'';display:block;width:8px;height:8px;border-radius:2px;background:var(--primary)}

/* FIELD */
.field{margin-bottom:14px}
.field label{
  display:block;font-size:.62rem;font-weight:800;
  color:#4A5878;text-transform:uppercase;letter-spacing:.9px;margin-bottom:6px;
  text-shadow:0 1px 0 rgba(255,255,255,.8);
}
.field label .req{color:var(--danger)}
.field input,.field select{
  width:100%;padding:10px 13px;
  border:1.5px solid var(--border);border-radius:var(--r);
  font-family:'Plus Jakarta Sans','Noto Sans Khmer',sans-serif;font-size:.88rem;
  color:var(--text);background:#fff;outline:none;
  transition:var(--tr);
  box-shadow:0 1px 2px rgba(0,0,0,.04);
}
.field input:focus,.field select:focus{
  border-color:var(--primary);background:#fff;
  box-shadow:0 0 0 3px rgba(27,79,216,.08);
}
.field input::placeholder{color:var(--text-3);font-family:'Noto Sans Khmer',sans-serif}

.section-divider{
  display:flex;align-items:center;gap:10px;
  margin:18px 0 14px;
  font-size:.6rem;font-weight:800;
  color:transparent;
  background:linear-gradient(90deg,var(--primary),#6366F1);
  -webkit-background-clip:text;background-clip:text;
  text-transform:uppercase;letter-spacing:1px;
}
.section-divider::before,.section-divider::after{
  content:'';flex:1;height:1px;
  background:linear-gradient(90deg,var(--border),var(--primary-mid),var(--border));
}

.phase2{display:none;animation:fadeUp .3s ease}
.phase2.show{display:block}

.btn-row{display:flex;gap:8px;margin-top:18px}
.btn{
  padding:10px 16px;border:none;border-radius:var(--r);
  font-family:'Plus Jakarta Sans',sans-serif;font-size:.82rem;font-weight:700;
  cursor:pointer;transition:var(--tr);
  display:flex;align-items:center;justify-content:center;gap:6px;
}
.btn-reset{background:var(--surface-2);color:var(--text-3);border:1.5px solid var(--border)}
.btn-reset:hover{background:var(--border-light);color:var(--text-2)}
.btn-submit{
  flex:1;background:linear-gradient(135deg,#1B4FD8,#2563EB);color:#fff;
  box-shadow:0 4px 14px rgba(27,79,216,.3);letter-spacing:.2px;
  font-size:.84rem;
}
.btn-submit:hover{background:linear-gradient(135deg,#1440B8,#1B4FD8);transform:translateY(-1px);box-shadow:0 6px 20px rgba(27,79,216,.4)}
.btn-submit:disabled{opacity:.45;pointer-events:none;transform:none}

/* Map */
#map-box,#r-map-box,#c-map-box{display:none;margin-top:10px;border-radius:var(--r);overflow:hidden;border:1.5px solid var(--border)}
#map-box.show,#r-map-box.show,#c-map-box.show{display:block}
#branch-map,#r-branch-map,#c-branch-map{height:200px;width:100%}
.map-label{font-size:.7rem;color:var(--text-3);font-weight:600;padding:5px 10px;background:var(--surface-2);border-bottom:1px solid var(--border)}

/* ── LOGIN ── */
#page-login{
  background:var(--dark-bg);
  align-items:center;justify-content:center;
  position:relative;overflow:hidden;
}
.login-bg{
  position:fixed;inset:0;
  background:
    radial-gradient(ellipse 600px 400px at 20% 50%, rgba(27,79,216,.08), transparent),
    radial-gradient(ellipse 400px 400px at 80% 20%, rgba(124,58,237,.05), transparent);
  pointer-events:none;
}
.login-grid{
  position:fixed;inset:0;
  background-image:
    linear-gradient(rgba(255,255,255,.025) 1px,transparent 1px),
    linear-gradient(90deg,rgba(255,255,255,.025) 1px,transparent 1px);
  background-size:40px 40px;
  pointer-events:none;
}
.login-card{
  background:var(--dark-panel);
  border:1px solid rgba(255,255,255,.07);
  border-radius:var(--r-lg);
  padding:38px 42px;
  width:100%;max-width:380px;
  position:relative;z-index:10;
  box-shadow:var(--shadow-xl);
  animation:fadeUp .4s ease;
}
.login-eyebrow{
  display:inline-flex;align-items:center;gap:7px;
  padding:4px 12px;border-radius:20px;
  background:rgba(255,255,255,.04);border:1px solid rgba(255,255,255,.07);
  color:#3E4D6A;font-size:.62rem;font-weight:700;
  text-transform:uppercase;letter-spacing:.8px;margin-bottom:20px;
}
.login-eyebrow .dot{width:6px;height:6px;border-radius:50%}
.login-icon{
  width:52px;height:52px;border-radius:12px;
  display:flex;align-items:center;justify-content:center;
  font-size:1.4rem;margin-bottom:16px;
  box-shadow:0 8px 24px rgba(0,0,0,.3);
}
.login-card h1{color:#fff;font-size:1.15rem;font-weight:700;margin-bottom:3px;letter-spacing:-.3px}
.login-sub{color:#2A3550;font-size:.75rem;margin-bottom:24px}
.login-err{
  background:rgba(239,68,68,.08);border:1px solid rgba(239,68,68,.18);
  color:#FCA5A5;padding:9px 13px;border-radius:8px;font-size:.76rem;
  margin-bottom:14px;display:none;
}
.login-err.show{display:block}
.login-card label{display:block;font-size:.62rem;font-weight:700;color:#2A3550;text-transform:uppercase;letter-spacing:.7px;margin-bottom:6px}
.login-card input[type=password]{
  width:100%;padding:11px 14px;
  background:rgba(255,255,255,.03);
  border:1.5px solid rgba(255,255,255,.06);
  border-radius:var(--r);color:#fff;
  font-family:inherit;font-size:.9rem;outline:none;transition:var(--tr);
}
.login-card input:focus{border-color:var(--lc,#1B4FD8);box-shadow:0 0 0 3px rgba(var(--lr,27,79,216),.14)}
.login-card input::placeholder{color:#1E2A3A}
.login-btn{
  width:100%;padding:12px;border:none;border-radius:var(--r);
  font-family:'Plus Jakarta Sans',sans-serif;font-size:.88rem;font-weight:700;
  cursor:pointer;margin-top:13px;transition:var(--tr);color:#fff;letter-spacing:.2px;
}
.login-btn:hover{filter:brightness(1.1);transform:translateY(-1px)}
.login-footer{display:flex;justify-content:space-between;margin-top:18px}
.login-footer a{color:#1E2A3A;font-size:.74rem;text-decoration:none;cursor:pointer;transition:color .2s}
.login-footer a:hover{color:#5A7AA8}

/* ── SIDEBAR ── */
.sidebar{
  width:220px;flex-shrink:0;
  background:var(--dark-bg);
  border-right:1px solid rgba(255,255,255,.05);
  display:flex;flex-direction:column;
  padding:16px 12px;
  position:sticky;top:0;height:100vh;overflow-y:auto;
}
.sb-brand{
  display:flex;align-items:center;gap:9px;
  padding:8px 10px 18px;
  border-bottom:1px solid rgba(255,255,255,.05);margin-bottom:16px;
}
.sb-logo-icon{
  width:30px;height:30px;background:var(--primary);border-radius:7px;
  display:flex;align-items:center;justify-content:center;
  font-size:.75rem;font-weight:800;color:#fff;flex-shrink:0;
}
.sb-brand-name{font-size:.84rem;font-weight:700;color:#fff;letter-spacing:-.2px}
.sb-brand-name span{color:rgba(255,255,255,.3)}
.sb-role{display:block;font-size:.56rem;font-weight:600;color:#1E2A3A;text-transform:uppercase;letter-spacing:.8px;margin-top:1px;font-family:'JetBrains Mono',monospace}

.nav-group-label{font-size:.54rem;font-weight:700;color:#1A2235;text-transform:uppercase;letter-spacing:1px;padding:0 10px;margin:12px 0 4px;}
.nav-item{
  display:flex;align-items:center;gap:8px;
  padding:8px 10px;border-radius:8px;
  color:#2A3A56;font-size:.77rem;font-weight:600;
  cursor:pointer;margin-bottom:2px;
  transition:all .15s;background:none;border:none;width:100%;
  font-family:'Plus Jakarta Sans',sans-serif;
}
.nav-item:hover{background:rgba(255,255,255,.04);color:#8A9EC0}
.nav-item.active{
  background:linear-gradient(135deg,rgba(27,79,216,.25),rgba(27,79,216,.1));
  color:#fff;
  box-shadow:inset 0 0 0 1px rgba(27,79,216,.25);
}
.nav-item .nav-icon{font-size:.95rem;flex-shrink:0;width:18px;text-align:center}
.sb-footer{margin-top:auto;padding-top:12px;border-top:1px solid rgba(255,255,255,.04)}
.logout-btn{
  display:flex;align-items:center;gap:8px;
  padding:8px 10px;border-radius:8px;
  color:#3A4A5A;font-size:.77rem;font-weight:600;
  cursor:pointer;transition:var(--tr);width:100%;border:none;background:none;
  font-family:'Plus Jakarta Sans',sans-serif;
}
.logout-btn:hover{background:rgba(239,68,68,.07);color:#EF4444}

/* ── ADMIN MAIN ── */
.main-content{flex:1;padding:24px 32px 32px;overflow-x:hidden;background:var(--bg);min-height:100vh;max-width:100%;box-sizing:border-box}

.page-header{display:flex;align-items:flex-start;justify-content:space-between;margin-bottom:22px;flex-wrap:wrap;gap:12px}
.page-header h1{font-size:1.25rem;font-weight:800;color:var(--dark-text);letter-spacing:-.4px}
.page-header p{color:var(--dark-muted);font-size:.73rem;margin-top:3px;font-family:'JetBrains Mono',monospace}
.header-actions{display:flex;gap:8px;flex-wrap:wrap}

.btn-primary-sm{
  background:var(--primary);color:#fff;
  padding:8px 15px;border-radius:8px;border:none;
  font-family:'Plus Jakarta Sans',sans-serif;font-size:.74rem;font-weight:700;
  cursor:pointer;transition:var(--tr);
  display:inline-flex;align-items:center;gap:6px;
  box-shadow:0 3px 12px rgba(27,79,216,.28);
}
.btn-primary-sm:hover{background:var(--primary-dark);transform:translateY(-1px)}
.btn-ghost-sm{
  background:rgba(255,255,255,.04);color:#6A7A96;
  border:1px solid rgba(255,255,255,.08);
  padding:8px 15px;border-radius:8px;
  font-family:'Plus Jakarta Sans',sans-serif;font-size:.74rem;font-weight:600;
  cursor:pointer;transition:var(--tr);
  display:inline-flex;align-items:center;gap:6px;
}
.btn-ghost-sm:hover{background:rgba(255,255,255,.07);color:var(--dark-text)}

/* STAT CARDS */
.stats-grid{display:grid;grid-template-columns:repeat(5,1fr);gap:14px;margin-bottom:24px;}
.stat-card{
  background:linear-gradient(155deg,rgba(255,255,255,.055) 0%,rgba(255,255,255,.018) 100%);
  border:1px solid rgba(255,255,255,.09);
  border-radius:18px;padding:22px 20px 20px;
  position:relative;overflow:hidden;
  transition:transform .22s cubic-bezier(.4,0,.2,1),box-shadow .22s;
  cursor:default;min-height:120px;
}
.stat-card::after{content:'';position:absolute;inset:0;background:radial-gradient(ellipse at top left,rgba(255,255,255,.04),transparent 65%);pointer-events:none;}
.stat-card:hover{transform:translateY(-4px);box-shadow:0 20px 50px rgba(0,0,0,.45)}
.stat-card::before{content:'';position:absolute;top:0;left:0;right:0;height:3px;border-radius:18px 18px 0 0}
.sc-total::before{background:linear-gradient(90deg,#818CF8,#6366F1);box-shadow:0 0 12px rgba(99,102,241,.5)}
.sc-pending::before{background:linear-gradient(90deg,#FCD34D,#F59E0B);box-shadow:0 0 12px rgba(245,158,11,.5)}
.sc-transit::before{background:linear-gradient(90deg,#60A5FA,#3B82F6);box-shadow:0 0 12px rgba(59,130,246,.5)}
.sc-delivered::before{background:linear-gradient(90deg,#4ADE80,#22C55E);box-shadow:0 0 12px rgba(34,197,94,.5)}
.sc-cancelled::before{background:linear-gradient(90deg,#F87171,#EF4444);box-shadow:0 0 12px rgba(239,68,68,.5)}
.stat-label{font-size:.6rem;color:#4A6888;font-weight:700;text-transform:uppercase;letter-spacing:1.2px;font-family:'JetBrains Mono',monospace;}
.stat-value{font-size:3.5rem;font-weight:900;color:#fff;margin:8px 0 0;line-height:1;letter-spacing:-3px;font-family:'Plus Jakarta Sans',sans-serif;text-shadow:0 2px 20px rgba(255,255,255,.1);}
.stat-icon{position:absolute;right:18px;bottom:18px;font-size:2.2rem;opacity:.08;transition:opacity .2s;}
.stat-card:hover .stat-icon{opacity:.18}

/* CHARTS */
.dash-charts-row{display:grid;grid-template-columns:200px 1fr 1fr;gap:14px;margin-bottom:14px;align-items:start;}
.dash-panel{
  background:linear-gradient(155deg,rgba(255,255,255,.04) 0%,rgba(255,255,255,.015) 100%);
  border:1px solid rgba(255,255,255,.07);
  border-radius:18px;padding:20px 22px;
  position:relative;overflow:hidden;
  width:100%;box-sizing:border-box;
}
.dash-panel::before{content:'';position:absolute;top:-80px;right:-80px;width:200px;height:200px;border-radius:50%;background:radial-gradient(circle,rgba(99,102,241,.05),transparent 70%);pointer-events:none;}
.dash-panel-head{display:flex;align-items:baseline;gap:8px;margin-bottom:16px;padding-bottom:12px;border-bottom:1px solid rgba(255,255,255,.05);}
.dash-panel-title{font-size:.82rem;font-weight:800;color:#C8D6F0;letter-spacing:-.1px;}
.dash-panel-sub{font-size:.62rem;color:#2A3A56;font-family:'Noto Sans Khmer',sans-serif;}

.donut-wrap{display:flex;flex-direction:column;align-items:center;gap:16px}
.donut-legend{display:flex;flex-direction:column;gap:6px;width:100%}
.dl-item{display:flex;align-items:center;gap:9px;padding:6px 8px;border-radius:9px;transition:background .15s;cursor:default;}
.dl-item:hover{background:rgba(255,255,255,.04)}
.dl-dot{width:9px;height:9px;border-radius:3px;flex-shrink:0;}
.dl-label{font-size:.69rem;color:#4A6888;flex:1;font-weight:600}
.dl-val{font-size:.82rem;font-weight:800;color:#C8D6F0;font-family:'JetBrains Mono',monospace;}

.bar-row{display:flex;align-items:center;gap:10px;margin-bottom:11px;}
.bar-row:last-child{margin-bottom:0}
.bar-name{font-size:.68rem;color:#5A6A88;font-weight:600;width:100px;flex-shrink:0;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;font-family:'Noto Sans Khmer',sans-serif;}
.bar-track{flex:1;height:9px;background:rgba(255,255,255,.05);border-radius:5px;overflow:hidden;}
.bar-fill{height:100%;border-radius:5px;background:linear-gradient(90deg,#1B4FD8,#818CF8);transition:width 1s cubic-bezier(.4,0,.2,1);box-shadow:0 0 10px rgba(99,102,241,.4);}
.bar-fill.dest{background:linear-gradient(90deg,#059669,#34D399);box-shadow:0 0 10px rgba(52,211,153,.3);}
.bar-count{font-size:.68rem;font-weight:800;color:#3E4D6A;font-family:'JetBrains Mono',monospace;width:22px;text-align:right;flex-shrink:0;}

.activity-item{display:flex;align-items:center;gap:14px;padding:12px 8px;border-bottom:1px solid rgba(255,255,255,.03);border-radius:10px;transition:background .15s;}
.activity-item:hover{background:rgba(255,255,255,.02)}
.activity-item:last-child{border-bottom:none}
.act-dot{width:10px;height:10px;border-radius:50%;flex-shrink:0;}
.act-info{flex:1}
.act-title{font-size:.77rem;font-weight:700;color:#6A80A0;margin-bottom:2px}
.act-title span{color:#C8D6F0;font-weight:800}
.act-meta{font-size:.63rem;color:#2A3A56;font-family:'JetBrains Mono',monospace}
.act-status{font-size:.62rem;font-weight:700;padding:4px 11px;border-radius:20px;flex-shrink:0;letter-spacing:.3px;}

.dash-header-row{display:flex;align-items:flex-start;justify-content:space-between;margin-bottom:26px;flex-wrap:wrap;gap:12px;}
.dash-header-title{font-size:1.5rem;font-weight:900;background:linear-gradient(135deg,#E2E8F0 30%,#818CF8);-webkit-background-clip:text;background-clip:text;color:transparent;letter-spacing:-.6px;line-height:1.2;}
.dash-header-sub{font-size:.68rem;color:#2A3A56;font-family:'JetBrains Mono',monospace;margin-top:5px;}
.dash-actions{display:flex;gap:8px;align-items:center}
.dash-refresh-btn{background:rgba(255,255,255,.05);border:1px solid rgba(255,255,255,.09);color:#4A6888;padding:8px 16px;border-radius:10px;font-size:.73rem;font-weight:700;cursor:pointer;font-family:'Plus Jakarta Sans',sans-serif;transition:all .18s;}
.dash-refresh-btn:hover{background:rgba(255,255,255,.1);color:#8A9EC0}

@media(max-width:1100px){.dash-charts-row{grid-template-columns:180px 1fr}}
@media(max-width:800px){
  .dash-charts-row{grid-template-columns:1fr}
  .stats-grid{grid-template-columns:repeat(3,1fr)}
  .stats-grid .stat-card:nth-child(n+4){display:none}
}
@media(max-width:500px){
  .stats-grid{grid-template-columns:repeat(2,1fr)}
  .stats-grid .stat-card:nth-child(n+3){display:none}
}

/* FILTER BAR */
.filter-bar{background:var(--dark-panel);border:1px solid var(--dark-border);border-radius:var(--r);padding:10px 14px;display:flex;gap:7px;align-items:center;margin-bottom:14px;flex-wrap:wrap;}
.filter-bar input,.filter-bar select{padding:7px 11px;background:rgba(255,255,255,.03);border:1px solid rgba(255,255,255,.07);border-radius:7px;color:var(--dark-text);font-family:'Plus Jakarta Sans',sans-serif;font-size:.77rem;outline:none;transition:var(--tr);}
.filter-bar input:focus,.filter-bar select:focus{border-color:var(--primary);box-shadow:0 0 0 2px rgba(27,79,216,.12)}
.filter-bar input::placeholder{color:var(--dark-muted)}
.filter-bar input{flex:1;min-width:160px}

/* TABLE */
.table-wrap{background:var(--dark-panel);border:1px solid var(--dark-border);border-radius:var(--r-lg);overflow:hidden;box-shadow:0 4px 20px rgba(0,0,0,.2);}
table{width:100%;border-collapse:collapse}
thead{background:rgba(255,255,255,.025);border-bottom:1px solid var(--dark-border)}
th{padding:10px 13px;text-align:left;font-size:.57rem;font-weight:700;color:var(--dark-muted);text-transform:uppercase;letter-spacing:.9px;white-space:nowrap;font-family:'JetBrains Mono',monospace;}
td{padding:11px 13px;font-size:.79rem;border-top:1px solid rgba(255,255,255,.03);vertical-align:middle;transition:background .1s}
tr:hover td{background:rgba(255,255,255,.02)}
.td-id{color:var(--dark-muted);font-size:.66rem;font-family:'JetBrains Mono',monospace}
.td-mono{font-size:.68rem;color:#4A6888;font-family:'JetBrains Mono',monospace}
.td-kh{font-family:'Noto Sans Khmer',sans-serif;font-size:.79rem;font-weight:600;color:var(--dark-text)}
.td-ts{color:var(--dark-muted);font-size:.63rem;white-space:nowrap;font-family:'JetBrains Mono',monospace}
.td-img a{color:#4A6888;font-size:.68rem;text-decoration:none;background:rgba(74,104,136,.1);padding:3px 8px;border-radius:5px;transition:var(--tr);}
.td-img a:hover{background:rgba(74,104,136,.2);color:#7BAFF8}

/* STATUS BADGES */
.status-select{appearance:none;border:none;cursor:pointer;font-family:'Plus Jakarta Sans',sans-serif;font-size:.65rem;font-weight:700;padding:4px 10px;border-radius:20px;outline:none;transition:opacity .2s;}
.s-pending{background:rgba(245,158,11,.12);color:#FBB024;border:1px solid rgba(245,158,11,.18)}
.s-transit{background:rgba(59,130,246,.12);color:#60A5FA;border:1px solid rgba(59,130,246,.18)}
.s-delivered{background:rgba(34,197,94,.12);color:#4ADE80;border:1px solid rgba(34,197,94,.18)}
.s-cancelled{background:rgba(239,68,68,.12);color:#F87171;border:1px solid rgba(239,68,68,.18)}

.action-group{display:flex;gap:4px}
.act-btn{background:rgba(255,255,255,.03);border:1px solid rgba(255,255,255,.06);cursor:pointer;padding:5px 8px;border-radius:6px;font-size:.78rem;transition:var(--tr);color:#3A4A5A;}
.act-btn:hover{background:rgba(255,255,255,.07);color:#fff;border-color:rgba(255,255,255,.13)}
.act-btn.del:hover{background:rgba(239,68,68,.12);color:#F87171;border-color:rgba(239,68,68,.18)}
.empty-row{text-align:center;padding:48px;color:var(--dark-muted);font-size:.82rem;line-height:2.5}

/* ── STAFF ── */
#page-staff{background:var(--bg)}
.staff-sidebar .nav-item.active{background:linear-gradient(135deg,rgba(27,79,216,.2),rgba(27,79,216,.08));color:#7BAFF8;box-shadow:inset 0 0 0 1px rgba(27,79,216,.2);}
.staff-main{flex:1;padding:28px;background:var(--bg);overflow-x:auto}

.staff-stats{display:grid;grid-template-columns:repeat(5,1fr);gap:10px;margin-bottom:20px}
.staff-stat{background:var(--surface);border:1px solid var(--border);border-radius:var(--r);padding:13px 15px;box-shadow:var(--shadow-sm);}
.staff-stat .sl{font-size:.56rem;color:var(--text-3);font-weight:700;text-transform:uppercase;letter-spacing:.6px;margin-bottom:3px;font-family:'JetBrains Mono',monospace}
.staff-stat .sv{font-size:1.7rem;font-weight:800;color:var(--text);line-height:1;letter-spacing:-1px}
.staff-stat .sbar{height:2px;border-radius:2px;margin-top:9px}

.staff-filter{background:var(--surface);border:1px solid var(--border);border-radius:var(--r);padding:10px 13px;display:flex;gap:7px;align-items:center;margin-bottom:14px;box-shadow:var(--shadow-sm);flex-wrap:wrap;}
.staff-filter input,.staff-filter select{padding:7px 11px;background:var(--surface-2);border:1px solid var(--border);border-radius:7px;color:var(--text);font-family:'Plus Jakarta Sans',sans-serif;font-size:.77rem;outline:none;transition:var(--tr);}
.staff-filter input:focus,.staff-filter select:focus{border-color:var(--primary)}
.staff-filter input::placeholder{color:var(--text-3)}
.staff-filter input{flex:1;min-width:180px}
.export-btn{background:var(--primary);color:#fff;border:none;padding:7px 14px;border-radius:7px;font-family:'Plus Jakarta Sans',sans-serif;font-size:.73rem;font-weight:700;cursor:pointer;transition:var(--tr);}
.export-btn:hover{background:var(--primary-dark)}

.cards-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(280px,1fr));gap:12px}
.record-card{background:var(--surface);border:1px solid var(--border);border-radius:var(--r);padding:14px 16px;box-shadow:var(--shadow-sm);transition:box-shadow .2s,transform .2s;}
.record-card:hover{box-shadow:var(--shadow);transform:translateY(-1px)}
.rc-top{display:flex;justify-content:space-between;margin-bottom:9px}
.rc-id{font-size:.65rem;color:var(--text-3);font-weight:600;font-family:'JetBrains Mono',monospace}
.rc-ts{font-size:.63rem;color:var(--text-3);font-family:'JetBrains Mono',monospace}
.rc-branch{font-family:'Noto Sans Khmer',sans-serif;font-size:.86rem;font-weight:700;color:var(--text);margin-bottom:2px}
.rc-dest{font-size:.75rem;color:var(--primary);font-weight:600;margin-bottom:10px}
.rc-meta{display:flex;gap:4px;flex-wrap:wrap;margin-bottom:11px}
.meta-chip{background:var(--surface-2);border:1px solid var(--border);border-radius:5px;padding:2px 8px;font-size:.63rem;color:var(--text-3);font-weight:600;font-family:'JetBrains Mono',monospace;}
.rc-footer{display:flex;align-items:center;justify-content:space-between}
.staff-status{appearance:none;border:none;cursor:pointer;font-family:'Plus Jakarta Sans',sans-serif;font-size:.65rem;font-weight:700;padding:4px 10px;border-radius:16px;outline:none;}
.ss-pending{background:#FEF3C7;color:#92400E}
.ss-transit{background:#DBEAFE;color:#1E40AF}
.ss-delivered{background:#DCFCE7;color:#14532D}
.ss-cancelled{background:#FEE2E2;color:#991B1B}
.rc-img-thumb{width:100%;height:80px;object-fit:cover;border-radius:6px;margin-bottom:9px;border:1px solid var(--border);cursor:pointer}

/* ── MODAL ── */
.modal-overlay{position:fixed;inset:0;background:rgba(0,0,0,.68);display:none;align-items:center;justify-content:center;z-index:200;backdrop-filter:blur(4px);}
.modal-overlay.open{display:flex}
.modal-box{background:var(--dark-panel);border:1px solid var(--dark-border);border-radius:var(--r-lg);padding:24px;width:100%;max-width:440px;box-shadow:var(--shadow-xl);max-height:90vh;overflow-y:auto;animation:fadeUp .25s ease;}
.modal-box h2{font-size:.9rem;font-weight:800;margin-bottom:16px;color:#fff;letter-spacing:-.2px}
.modal-field{margin-bottom:11px}
.modal-field label{display:block;font-size:.6rem;font-weight:700;color:var(--dark-muted);text-transform:uppercase;letter-spacing:.6px;margin-bottom:4px}
.modal-field input,.modal-field select{width:100%;padding:8px 11px;background:rgba(255,255,255,.03);border:1px solid var(--dark-border);border-radius:7px;color:var(--dark-text);font-family:inherit;font-size:.82rem;outline:none;transition:var(--tr);}
.modal-field input:focus,.modal-field select:focus{border-color:var(--primary)}
.modal-footer{display:flex;gap:8px;justify-content:flex-end;margin-top:16px}

/* LIGHTBOX */
#lightbox{position:fixed;inset:0;background:rgba(0,0,0,.88);z-index:300;display:none;align-items:center;justify-content:center;cursor:zoom-out}
#lightbox.open{display:flex}
#lightbox img{max-width:90vw;max-height:90vh;border-radius:8px;object-fit:contain}

/* TOAST */
.toast-el{position:fixed;bottom:20px;right:20px;padding:10px 16px;border-radius:9px;font-size:.76rem;display:flex;align-items:center;gap:8px;box-shadow:var(--shadow-lg);transform:translateY(80px);opacity:0;transition:all .3s cubic-bezier(.34,1.56,.64,1);z-index:999;}
.toast-el.show{transform:translateY(0);opacity:1}
.toast-dark{background:var(--dark-surface);border:1px solid var(--dark-border);color:var(--dark-text)}
.toast-center{position:fixed;bottom:22px;left:50%;transform:translateX(-50%) translateY(90px);background:#0B0F1A;color:#fff;padding:11px 20px;border-radius:40px;font-size:.8rem;font-weight:600;display:flex;align-items:center;gap:8px;box-shadow:var(--shadow-lg);transition:transform .4s cubic-bezier(.34,1.56,.64,1);z-index:999;border:1px solid rgba(255,255,255,.07);}
.toast-center.show{transform:translateX(-50%) translateY(0)}
.toast-dot{width:6px;height:6px;border-radius:50%;background:var(--success);flex-shrink:0}

.staff-page-head{display:flex;align-items:flex-start;justify-content:space-between;margin-bottom:20px;flex-wrap:wrap;gap:10px;}
.staff-page-head h1{font-size:1.2rem;font-weight:800;color:var(--text);letter-spacing:-.3px}
.staff-page-head p{color:var(--text-3);font-size:.72rem;margin-top:2px}

@media(max-width:768px){
  .stats-grid,.staff-stats{grid-template-columns:repeat(3,1fr)}
  .stats-grid .stat-card:nth-child(n+4),.staff-stats .staff-stat:nth-child(n+4){display:none}
  .sidebar{width:56px;padding:12px 8px}
  .sb-brand{padding:6px 4px 14px;justify-content:center}
  .sb-brand .sb-brand-name,.sb-brand .sb-role{display:none}
  .nav-group-label{display:none}
  .nav-item{padding:9px;justify-content:center;gap:0}
  .nav-item .nav-icon{width:auto;font-size:1.1rem}
  .nav-item span:not(.nav-icon){display:none}
  .logout-btn span:not(:first-child){display:none}
  .logout-btn{justify-content:center;padding:9px}
  .main-content,.staff-main{padding:14px 12px}
  .form-body{padding:18px 16px}
  .form-head{padding:16px 18px}
}
@media(max-width:480px){
  .stats-grid,.staff-stats{grid-template-columns:repeat(2,1fr)}
  .stats-grid .stat-card:nth-child(n+3),.staff-stats .staff-stat:nth-child(n+3){display:none}
}

/* ── PHONE PICKER ── */
.phone-picker{border:1.5px solid var(--border);border-radius:var(--r);background:#fff;padding:10px;box-shadow:0 1px 2px rgba(0,0,0,.04);}
.phone-presets{display:flex;flex-wrap:wrap;gap:7px;align-items:center}
.phone-preset-chip{display:inline-flex;align-items:center;gap:6px;background:var(--primary-light);border:1.5px solid var(--primary-mid);color:var(--primary);border-radius:20px;padding:5px 12px 5px 10px;font-size:.78rem;font-weight:700;cursor:pointer;transition:var(--tr);font-family:'Plus Jakarta Sans',sans-serif;}
.phone-preset-chip:hover{background:var(--primary-mid);color:var(--primary-dark)}
.phone-preset-chip.selected{background:var(--primary);color:#fff;border-color:var(--primary-dark);box-shadow:0 2px 8px rgba(27,79,216,.25);}
.phone-preset-chip .del-chip{background:rgba(0,0,0,.12);border:none;cursor:pointer;width:15px;height:15px;border-radius:50%;font-size:.55rem;color:currentColor;display:flex;align-items:center;justify-content:center;padding:0;transition:background .15s;font-family:inherit;}
.phone-preset-chip .del-chip:hover{background:rgba(0,0,0,.25)}
.add-phone-btn{background:var(--surface-2);border:1.5px dashed var(--border);color:var(--text-3);border-radius:20px;padding:5px 12px;font-size:.75rem;font-weight:600;cursor:pointer;transition:var(--tr);font-family:'Plus Jakarta Sans',sans-serif;}
.add-phone-btn:hover{border-color:var(--primary);color:var(--primary);background:var(--primary-light)}
.phone-input-row{display:flex;gap:6px;align-items:center;margin-top:8px}
.phone-input-row input{flex:1;padding:8px 11px;border:1.5px solid var(--border);border-radius:8px;font-size:.85rem;font-family:inherit;color:var(--text);background:var(--surface-2);outline:none;transition:var(--tr);}
.phone-input-row input:focus{border-color:var(--primary);box-shadow:0 0 0 2px rgba(27,79,216,.08)}
.phone-save-btn{background:var(--success);color:#fff;border:none;padding:8px 12px;border-radius:8px;cursor:pointer;font-size:.72rem;font-weight:700;font-family:inherit;transition:var(--tr);white-space:nowrap;}
.phone-save-btn:hover{filter:brightness(1.1)}
.phone-cancel-btn{background:var(--surface-2);color:var(--text-3);border:1px solid var(--border);padding:8px 10px;border-radius:8px;cursor:pointer;font-size:.75rem;font-family:inherit;transition:var(--tr);}
.phone-cancel-btn:hover{background:var(--border-light)}

/* ── RETURN STATUS ── */
.stat-card-bar{position:absolute;top:0;left:0;right:0;height:2px;border-radius:14px 14px 0 0;}
.ret-status-select{appearance:none;border:none;cursor:pointer;font-family:'Plus Jakarta Sans',sans-serif;font-size:.65rem;font-weight:700;padding:4px 10px;border-radius:20px;outline:none;transition:opacity .2s;}
.rs-pending{background:rgba(59,130,246,.12);color:#60A5FA;border:1px solid rgba(59,130,246,.2)}
.rs-processing{background:rgba(139,92,246,.12);color:#A78BFA;border:1px solid rgba(139,92,246,.2)}
.rs-completed{background:rgba(16,185,129,.12);color:#4ADE80;border:1px solid rgba(16,185,129,.2)}
.rs-rejected{background:rgba(239,68,68,.12);color:#F87171;border:1px solid rgba(239,68,68,.2)}
</style>
</head>
<body>

<!-- ═══════════════════ PAGE 1: FORM ═══════════════════ -->
<div id="page-form" class="page active">
  <nav class="topbar">
    <div class="topbar-brand">
      <div class="topbar-logo">BT</div>
      <span class="topbar-name">Branch<span>Track</span></span>
      <span class="topbar-tag">Logistics</span>
    </div>
    <div class="topbar-right">
      <div class="mode-toggle" id="mode-toggle">
        <button class="mode-btn active" id="mode-chat" onclick="setMode('chat')">
          <svg viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M14 10.5a1.5 1.5 0 01-1.5 1.5H4L1 15V2.5A1.5 1.5 0 012.5 1h10A1.5 1.5 0 0114 2.5z"/></svg>
          Branch Transfer Form
        </button>
        <button class="mode-btn" id="mode-code" onclick="setMode('code')">
          <svg viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><polyline points="2 8 6 4"/><polyline points="2 8 6 12"/><path d="M2 8h9a3 3 0 000-6h-1"/></svg>
          Return Transfer
        </button>
        <button class="mode-btn" id="mode-change" onclick="setMode('change')">
          <svg viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M1 3h9M1 8h7M1 13h5"/><path d="M12 5l2-2-2-2M12 11l2 2-2 2"/></svg>
          Change Number Transfer
        </button>
      </div>
      <div class="apikey-wrap">
        <div class="apikey-dot" id="apikey-dot"></div>
        <input type="password" id="apikey-input" placeholder="sk-ant-… API Key" oninput="saveApiKey(this.value)">
        <button onclick="toggleApiKeyVis()">👁</button>
      </div>
      <a onclick="showLogin('admin')" style="font-size:.75rem;font-weight:600;color:#3E4D6A;cursor:pointer;padding:6px 12px;border-radius:7px;transition:all .18s">Admin</a>
    </div>
  </nav>

  <div class="form-layout">

    <!-- ── BRANCH TRANSFER FORM ── -->
    <div class="form-card" id="main-form-card">
      <div class="form-head">
        <div class="head-icon">📦</div>
        <div class="head-text">
          <h1 style="color:#fff;font-size:1rem;font-weight:800;letter-spacing:-.3px;text-shadow:0 1px 8px rgba(27,79,216,.5)">Branch Transfer Form</h1>
          <p style="color:#4A6890;font-size:.72rem;margin-top:3px;font-family:'Noto Sans Khmer',sans-serif">បំពេញព័ត៌មានផ្ទេរ / Submit a branch transfer</p>
        </div>
        <div class="head-badge" style="background:linear-gradient(135deg,rgba(27,79,216,.35),rgba(99,102,241,.2));border:1px solid rgba(99,102,241,.4);color:#A5B4FC;font-size:.58rem;font-weight:700;letter-spacing:.8px;padding:4px 10px;border-radius:20px;text-transform:uppercase;white-space:nowrap;text-shadow:0 1px 4px rgba(99,102,241,.4)">🔒 Secure</div>
      </div>
      <div class="form-body">
        <div class="steps-row">
          <div class="step-item active" id="step1-ind"><div class="step-circle" id="sc1">1</div><div class="step-label">Upload</div></div>
          <div class="step-item" id="step2-ind"><div class="step-circle" id="sc2">2</div><div class="step-label">Details</div></div>
          <div class="step-item" id="step3-ind"><div class="step-circle" id="sc3">3</div><div class="step-label">Done</div></div>
        </div>

        <div class="field">
          <label>📷 Upload រូបភាព Receipt / Parcel <span class="req">*</span></label>
          <div class="upload-zone" id="upload-zone"
               ondragover="event.preventDefault();this.classList.add('drag')"
               ondragleave="this.classList.remove('drag')"
               ondrop="handleDrop(event)"
               onclick="triggerUpload(event)">
            <input type="file" id="img-input" accept="image/*" onchange="handleImageUpload(event)" onclick="event.stopPropagation()">
            <div class="upload-inner" id="upload-placeholder">
              <div class="upload-icon">🖼️</div>
              <div class="upload-text">
                Click ឬ drag ដើម្បី upload<br>
                <strong>AI នឹងស្កែនរករក "ផ្ញើពីសាខា" ដោយស្វ័យប្រវត្ត</strong>
                <small>PNG, JPG, HEIC accepted · max 10 MB</small>
              </div>
            </div>
          </div>
          <div class="upload-preview" id="upload-preview">
            <img id="preview-img" src="" alt="preview">
            <div class="preview-bar">
              <span id="preview-filename">image.jpg</span>
              <button onclick="clearImage(event)">✕ Remove</button>
            </div>
          </div>
          <div class="ai-bar" id="ai-bar">
            <div class="ai-spin" id="ai-spin"></div>
            <span id="ai-msg">AI កំពុងស្កែន "ផ្ញើពីសាខា"…</span>
          </div>
        </div>

        <div class="branch-box" id="branch-result">
          <div class="bb-label">📍 ផ្ញើពីសាខា — AI Detected</div>
          <div class="field" style="margin-bottom:8px">
            <label>សាខា — កែបានភ្លាមៗប្រសិនបើ AI ខុស</label>
            <input type="text" id="f-branch" placeholder="ឈ្មោះសាខា…" oninput="showBranchMap(this.value)">
          </div>
          <div id="map-box">
            <div class="map-label">📍 <span id="map-label-text">កំពុងស្វែងរកទីតាំង…</span></div>
            <div id="branch-map"></div>
          </div>
        </div>

        <div class="phase2" id="phase2">
          <div class="section-divider">ព័ត៌មានបន្ថែម</div>
          <div class="field">
            <label>📱 លេខទូរស័ព្ទអ្នកទទួល <span class="req">*</span></label>
            <div class="phone-picker" id="phone-picker">
              <div class="phone-presets" id="phone-presets">
                <button class="phone-preset-btn add-phone-btn" onclick="showPhoneInput()">＋ បញ្ចូលលេខ</button>
              </div>
              <div class="phone-input-row" id="phone-input-row" style="display:none">
                <input type="tel" id="f-receiver" placeholder="ឧ. 012 345 678" oninput="syncPhoneDisplay(this.value)">
                <button class="phone-save-btn" onclick="savePhonePreset()">💾 រក្សា</button>
                <button class="phone-cancel-btn" onclick="hidePhoneInput()">✕</button>
              </div>
              <input type="hidden" id="f-receiver-hidden">
            </div>
          </div>
          <div class="field">
            <label>ទីតាំងទៅ (Destination) <span class="req">*</span></label>
            <select id="f-dest"><option value="">— ជ្រើសទីតាំង —</option></select>
          </div>
          <div class="btn-row">
            <button class="btn btn-reset" onclick="resetForm()">← Reset</button>
            <button class="btn btn-submit" id="submit-btn" onclick="submitForm()">Submit Record →</button>
          </div>
        </div>
      </div>
    </div>

    <!-- ── RETURN TRANSFER FORM ── -->
    <div class="form-card" id="return-form-card" style="display:none">
      <div class="form-head" style="background:linear-gradient(135deg,#1A0A00 0%,#2D1500 50%,#1A0E00 100%)">
        <div class="head-icon" style="background:linear-gradient(135deg,#D97706,#F59E0B)">↩</div>
        <div class="head-text">
          <h1 style="color:#fff;font-size:1rem;font-weight:800;letter-spacing:-.3px;text-shadow:0 1px 8px rgba(245,158,11,.5)">Return Transfer Form</h1>
          <p style="color:#7A5A30;font-size:.72rem;margin-top:3px;font-family:'Noto Sans Khmer',sans-serif">បំពេញព័ត៌មានត្រឡប់ / Submit a return</p>
        </div>
        <div class="head-badge" style="background:rgba(245,158,11,.2);border:1px solid rgba(245,158,11,.4);color:#FCD34D;font-size:.58rem;font-weight:700;letter-spacing:.8px;padding:4px 10px;border-radius:20px;text-transform:uppercase;white-space:nowrap">↩ Return</div>
      </div>
      <div class="form-body">
        <div class="steps-row">
          <div class="step-item active" id="rstep1-ind"><div class="step-circle" id="rsc1">1</div><div class="step-label">Upload</div></div>
          <div class="step-item" id="rstep2-ind"><div class="step-circle" id="rsc2">2</div><div class="step-label">Details</div></div>
          <div class="step-item" id="rstep3-ind"><div class="step-circle" id="rsc3">3</div><div class="step-label">Done</div></div>
        </div>

        <div class="field">
          <label>📷 Upload រូបភាព Receipt / Parcel <span class="req">*</span></label>
          <div class="upload-zone" id="r-upload-zone"
               ondragover="event.preventDefault();this.classList.add('drag')"
               ondragleave="this.classList.remove('drag')"
               ondrop="rHandleDrop(event)"
               onclick="rTriggerUpload(event)">
            <input type="file" id="r-img-input" accept="image/*" onchange="rHandleImageUpload(event)" onclick="event.stopPropagation()">
            <div class="upload-inner" id="r-upload-placeholder">
              <div class="upload-icon">🖼️</div>
              <div class="upload-text">
                Click ឬ drag ដើម្បី upload<br>
                <strong>AI នឹងស្កែនរករក "ផ្ញើពីសាខា" ដោយស្វ័យប្រវត្ត</strong>
                <small>PNG, JPG, HEIC accepted · max 10 MB</small>
              </div>
            </div>
          </div>
          <div class="upload-preview" id="r-upload-preview">
            <img id="r-preview-img" src="" alt="preview">
            <div class="preview-bar">
              <span id="r-preview-filename">image.jpg</span>
              <button onclick="rClearImage(event)">✕ Remove</button>
            </div>
          </div>
          <div class="ai-bar" id="r-ai-bar">
            <div class="ai-spin"></div>
            <span id="r-ai-msg">AI កំពុងស្កែន "ផ្ញើពីសាខា"…</span>
          </div>
        </div>

        <!-- RETURN BRANCH RESULT + MAP -->
        <div class="branch-box" id="r-branch-result" style="background:rgba(245,158,11,.06);border-color:rgba(245,158,11,.3)">
          <div class="bb-label" style="color:#F59E0B">📍 ផ្ញើពីសាខា — AI Detected</div>
          <div class="field" style="margin-bottom:8px">
            <label>សាខា — កែបានភ្លាមៗប្រសិនបើ AI ខុស</label>
            <input type="text" id="rf-branch" placeholder="ឈ្មោះសាខា…" oninput="rShowBranchMap(this.value)">
          </div>
          <!-- MAP BOX for Return -->
          <div id="r-map-box">
            <div class="map-label" style="background:rgba(245,158,11,.08);border-bottom:1px solid rgba(245,158,11,.2)">📍 <span id="r-map-label-text">កំពុងស្វែងរកទីតាំង…</span></div>
            <div id="r-branch-map"></div>
          </div>
        </div>

        <div class="phase2" id="r-phase2">
          <div class="section-divider">ព័ត៌មានបន្ថែម</div>
          <div class="field">
            <label>📍 ត្រឡប់ទៅ (Return To) <span class="req">*</span></label>
            <select id="rf-dest"><option value="">— ជ្រើសទីតាំងត្រឡប់ —</option></select>
          </div>
          <div class="field">
            <label>⚠️ មូលហេតុ (Reason) <span class="req">*</span></label>
            <select id="rf-reason">
              <option value="">— ជ្រើសមូលហេតុ —</option>
              <option>Wrong Address</option>
              <option>Recipient Unavailable</option>
              <option>Package Damaged</option>
              <option>Refused by Recipient</option>
              <option>Incorrect Item</option>
              <option>Other</option>
            </select>
          </div>
          <div class="field">
            <label>📱 លេខទូរស័ព្ទ</label>
            <div class="phone-picker" id="r-phone-picker">
              <div class="phone-presets" id="r-phone-presets">
                <button class="phone-preset-btn add-phone-btn" onclick="rShowPhoneInput()">＋ បញ្ចូលលេខ</button>
              </div>
              <div class="phone-input-row" id="r-phone-input-row" style="display:none">
                <input type="tel" id="rf-tel" placeholder="ឧ. 012 345 678" oninput="rSyncPhone(this.value)">
                <button class="phone-save-btn" onclick="rSavePhone()">💾 រក្សា</button>
                <button class="phone-cancel-btn" onclick="rHidePhoneInput()">✕</button>
              </div>
              <input type="hidden" id="rf-tel-hidden">
            </div>
          </div>
          <div class="field">
            <label>📝 កំណត់សម្គាល់ (Note)</label>
            <input type="text" id="rf-note" placeholder="Optional note…">
          </div>
          <div class="btn-row">
            <button class="btn btn-reset" onclick="resetReturnForm()">← Reset</button>
            <button class="btn btn-submit" onclick="submitReturnForm()" style="background:linear-gradient(135deg,#D97706,#F59E0B);box-shadow:0 4px 14px rgba(245,158,11,.35)">↩ Submit Return →</button>
          </div>
        </div>
      </div>
    </div>

    <!-- ── CHANGE NUMBER TRANSFER FORM ── -->
    <div class="form-card" id="change-form-card" style="display:none">
      <div class="form-head" style="background:linear-gradient(135deg,#0A1A0A 0%,#0D2A0D 50%,#0A1A0A 100%)">
        <div class="head-icon" style="background:linear-gradient(135deg,#059669,#10B981)">🔢</div>
        <div class="head-text">
          <h1 style="color:#fff;font-size:1rem;font-weight:800;letter-spacing:-.3px;text-shadow:0 1px 8px rgba(16,185,129,.5)">Change Number Transfer Form</h1>
          <p style="color:#2A5A40;font-size:.72rem;margin-top:3px;font-family:'Noto Sans Khmer',sans-serif">ផ្លាស់ប្តូរលេខទូរស័ព្ទ / Change receiver number</p>
        </div>
        <div class="head-badge" style="background:rgba(16,185,129,.2);border:1px solid rgba(16,185,129,.4);color:#6EE7B7;font-size:.58rem;font-weight:700;letter-spacing:.8px;padding:4px 10px;border-radius:20px;text-transform:uppercase;white-space:nowrap">🔢 Change</div>
      </div>
      <div class="form-body">
        <div class="steps-row">
          <div class="step-item active" id="cstep1-ind"><div class="step-circle" id="csc1">1</div><div class="step-label">Upload</div></div>
          <div class="step-item" id="cstep2-ind"><div class="step-circle" id="csc2">2</div><div class="step-label">Details</div></div>
          <div class="step-item" id="cstep3-ind"><div class="step-circle" id="csc3">3</div><div class="step-label">Done</div></div>
        </div>

        <div class="field">
          <label>📷 Upload រូបភាព Receipt / Parcel <span class="req">*</span></label>
          <div class="upload-zone" id="c-upload-zone"
               ondragover="event.preventDefault();this.classList.add('drag')"
               ondragleave="this.classList.remove('drag')"
               ondrop="cHandleDrop(event)"
               onclick="cTriggerUpload(event)">
            <input type="file" id="c-img-input" accept="image/*" onchange="cHandleImageUpload(event)" onclick="event.stopPropagation()">
            <div class="upload-inner" id="c-upload-placeholder">
              <div class="upload-icon">🖼️</div>
              <div class="upload-text">
                Click ឬ drag ដើម្បី upload<br>
                <strong>AI នឹងស្កែនរករក "ផ្ញើពីសាខា" ដោយស្វ័យប្រវត្ត</strong>
                <small>PNG, JPG, HEIC accepted · max 10 MB</small>
              </div>
            </div>
          </div>
          <div class="upload-preview" id="c-upload-preview">
            <img id="c-preview-img" src="" alt="preview">
            <div class="preview-bar">
              <span id="c-preview-filename">image.jpg</span>
              <button onclick="cClearImage(event)">✕ Remove</button>
            </div>
          </div>
          <div class="ai-bar" id="c-ai-bar">
            <div class="ai-spin"></div>
            <span id="c-ai-msg">AI កំពុងស្កែន "ផ្ញើពីសាខា"…</span>
          </div>
        </div>

        <!-- CHANGE BRANCH RESULT + MAP -->
        <div class="branch-box" id="c-branch-result" style="background:rgba(16,185,129,.06);border-color:rgba(16,185,129,.3)">
          <div class="bb-label" style="color:#10B981">📍 ផ្ញើពីសាខា — AI Detected</div>
          <div class="field" style="margin-bottom:8px">
            <label>សាខា — កែបានភ្លាមៗប្រសិនបើ AI ខុស</label>
            <input type="text" id="cf-branch" placeholder="ឈ្មោះសាខា…" oninput="cShowBranchMap(this.value)">
          </div>
          <!-- MAP BOX for Change -->
          <div id="c-map-box">
            <div class="map-label" style="background:rgba(16,185,129,.08);border-bottom:1px solid rgba(16,185,129,.2)">📍 <span id="c-map-label-text">កំពុងស្វែងរកទីតាំង…</span></div>
            <div id="c-branch-map"></div>
          </div>
        </div>

        <div class="phase2" id="c-phase2">
          <div class="section-divider">ព័ត៌មានបន្ថែម</div>
          <div class="field">
            <label>ទីតាំងទៅ (Destination) <span class="req">*</span></label>
            <select id="cf-dest"><option value="">— ជ្រើសទីតាំង —</option></select>
          </div>
          <div class="field">
            <label>📱 លេខទូរស័ព្ទចាស់ (Old Number) <span class="req">*</span></label>
            <input type="tel" id="cf-old-tel" placeholder="ឧ. 012 345 678">
          </div>
          <div class="field">
            <label>📱 លេខទូរស័ព្ទថ្មី (New Number) <span class="req">*</span></label>
            <div class="phone-picker" id="c-phone-picker">
              <div class="phone-presets" id="c-phone-presets">
                <button class="add-phone-btn" onclick="cShowPhoneInput()">＋ បញ្ចូលលេខថ្មី</button>
              </div>
              <div class="phone-input-row" id="c-phone-input-row" style="display:none">
                <input type="tel" id="cf-new-tel" placeholder="ឧ. 012 999 888" oninput="cSyncPhone(this.value)">
                <button class="phone-save-btn" onclick="cSavePhone()">💾 រក្សា</button>
                <button class="phone-cancel-btn" onclick="cHidePhoneInput()">✕</button>
              </div>
              <input type="hidden" id="cf-new-tel-hidden">
            </div>
          </div>
          <div class="field">
            <label>📝 កំណត់សម្គាល់ (Note)</label>
            <input type="text" id="cf-note" placeholder="Optional note…">
          </div>
          <div class="btn-row">
            <button class="btn btn-reset" onclick="resetChangeForm()">← Reset</button>
            <button class="btn btn-submit" onclick="submitChangeForm()" style="background:linear-gradient(135deg,#059669,#10B981);box-shadow:0 4px 14px rgba(16,185,129,.35)">🔢 Submit Change →</button>
          </div>
        </div>
      </div>
    </div>

  </div>
</div>

<!-- ═══════════════════ PAGE 2: LOGIN ═══════════════════ -->
<div id="page-login" class="page">
  <div class="login-bg"></div>
  <div class="login-grid"></div>
  <div class="login-card">
    <div class="login-eyebrow">
      <span class="dot" id="login-dot" style="background:#1B4FD8"></span>
      <span id="login-role-label">Administrator</span>
    </div>
    <div class="login-icon" id="login-icon" style="background:#1B4FD8">🛡️</div>
    <h1 id="login-title">Admin Login</h1>
    <p class="login-sub">BranchTrack — Secure Access</p>
    <div class="login-err" id="login-err">⚠️ Wrong password. Please try again.</div>
    <label>Password</label>
    <input type="password" id="login-pwd" placeholder="Enter your password" onkeydown="if(event.key==='Enter')doLogin()">
    <button class="login-btn" id="login-btn" onclick="doLogin()" style="background:#1B4FD8">Sign In →</button>
    <div class="login-footer">
      <a onclick="showPage('page-form')">← Back to form</a>
    </div>
  </div>
</div>

<!-- ═══════════════════ PAGE 3: ADMIN ═══════════════════ -->
<div id="page-admin" class="page">
  <aside class="sidebar">
    <div class="sb-brand">
      <div class="sb-logo-icon">BT</div>
      <div>
        <div class="sb-brand-name">Branch<span>Track</span></div>
        <span class="sb-role">Admin Dashboard</span>
      </div>
    </div>
    <div class="nav-group-label">Main</div>
    <button class="nav-item" id="nav-dash-btn" onclick="showAdminDashboard();setActiveNav(this)"><span class="nav-icon">📊</span> Dashboard</button>
    <button class="nav-item active" id="nav-rec-btn" onclick="showAdminRecords();setActiveNav(this)"><span class="nav-icon">📦</span> Records</button>
    <button class="nav-item" id="nav-return-btn" onclick="showAdminReturn();setActiveNav(this)"><span class="nav-icon">↩️</span> Return Back</button>
    <button class="nav-item" onclick="showPage('page-form');setActiveNav(this)"><span class="nav-icon">📋</span> Submit Form</button>
    <div class="nav-group-label">Tools</div>
    <button class="nav-item" onclick="exportAdminCSV()"><span class="nav-icon">⬇</span> Export CSV</button>
    <button class="nav-item" onclick="clearAllRecords()"><span class="nav-icon">🗑</span> Clear All</button>
    <div class="nav-group-label">Portals</div>
    <button class="nav-item" onclick="showLogin('staff')"><span class="nav-icon">👤</span> Staff Portal</button>
    <div class="sb-footer">
      <button class="logout-btn" onclick="doLogout()">🚪 Logout</button>
    </div>
  </aside>
  <main class="main-content">

    <!-- DASHBOARD VIEW -->
    <div id="admin-dash-view" style="display:none">
      <div class="dash-header-row">
        <div>
          <div class="dash-header-title">Overview Dashboard</div>
          <div class="dash-header-sub" id="dash-subtitle">Loading…</div>
        </div>
        <div class="dash-actions">
          <button class="dash-refresh-btn" onclick="renderDashboard()">↻ Refresh</button>
          <button class="btn-primary-sm" onclick="showPage('page-form')">＋ New Record</button>
        </div>
      </div>
      <div class="stats-grid">
        <div class="stat-card sc-total"><div class="stat-label">Total Records</div><div class="stat-value" id="a-stat-total">0</div><div class="stat-icon">📦</div></div>
        <div class="stat-card sc-pending"><div class="stat-label">Pending</div><div class="stat-value" id="a-stat-pending">0</div><div class="stat-icon">⏳</div></div>
        <div class="stat-card sc-transit"><div class="stat-label">In Transit</div><div class="stat-value" id="a-stat-transit">0</div><div class="stat-icon">🚚</div></div>
        <div class="stat-card sc-delivered"><div class="stat-label">Delivered</div><div class="stat-value" id="a-stat-delivered">0</div><div class="stat-icon">✅</div></div>
        <div class="stat-card sc-cancelled"><div class="stat-label">Cancelled</div><div class="stat-value" id="a-stat-cancelled">0</div><div class="stat-icon">❌</div></div>
      </div>
      <div class="dash-charts-row" style="grid-template-columns:220px 1fr 1fr;width:100%">
        <div class="dash-panel">
          <div class="dash-panel-head"><span class="dash-panel-title">Status</span></div>
          <div class="donut-wrap">
            <svg viewBox="0 0 160 160" width="140" height="140">
              <circle cx="80" cy="80" r="60" fill="none" stroke="rgba(255,255,255,.04)" stroke-width="24"/>
              <circle id="d-pending"   cx="80" cy="80" r="60" fill="none" stroke="#F59E0B" stroke-width="24" stroke-dasharray="0 377" stroke-linecap="round" transform="rotate(-90 80 80)" style="transition:stroke-dasharray .9s cubic-bezier(.4,0,.2,1)"/>
              <circle id="d-transit"   cx="80" cy="80" r="60" fill="none" stroke="#3B82F6" stroke-width="24" stroke-dasharray="0 377" stroke-linecap="round" transform="rotate(-90 80 80)" style="transition:stroke-dasharray .9s cubic-bezier(.4,0,.2,1)"/>
              <circle id="d-delivered" cx="80" cy="80" r="60" fill="none" stroke="#10B981" stroke-width="24" stroke-dasharray="0 377" stroke-linecap="round" transform="rotate(-90 80 80)" style="transition:stroke-dasharray .9s cubic-bezier(.4,0,.2,1)"/>
              <circle id="d-cancelled" cx="80" cy="80" r="60" fill="none" stroke="#EF4444" stroke-width="24" stroke-dasharray="0 377" stroke-linecap="round" transform="rotate(-90 80 80)" style="transition:stroke-dasharray .9s cubic-bezier(.4,0,.2,1)"/>
              <text x="80" y="74" text-anchor="middle" font-size="26" font-weight="900" fill="#fff" id="donut-total" font-family="'Plus Jakarta Sans',sans-serif">0</text>
              <text x="80" y="90" text-anchor="middle" font-size="8" fill="#2A3A56" font-family="'JetBrains Mono',monospace" letter-spacing="1">TOTAL</text>
            </svg>
            <div class="donut-legend">
              <div class="dl-item"><span class="dl-dot" style="background:#F59E0B"></span><span class="dl-label">Pending</span><span class="dl-val" id="dl-pending">0</span></div>
              <div class="dl-item"><span class="dl-dot" style="background:#3B82F6"></span><span class="dl-label">Transit</span><span class="dl-val" id="dl-transit">0</span></div>
              <div class="dl-item"><span class="dl-dot" style="background:#10B981"></span><span class="dl-label">Delivered</span><span class="dl-val" id="dl-delivered">0</span></div>
              <div class="dl-item"><span class="dl-dot" style="background:#EF4444"></span><span class="dl-label">Cancelled</span><span class="dl-val" id="dl-cancelled">0</span></div>
            </div>
          </div>
        </div>
        <div class="dash-panel">
          <div class="dash-panel-head"><span class="dash-panel-title">Top Branches</span><span class="dash-panel-sub">ចំនួនកញ្ចប់ច្រើនបំផុត</span></div>
          <div id="bar-chart-wrap"></div>
        </div>
        <div class="dash-panel">
          <div class="dash-panel-head"><span class="dash-panel-title">Top Destinations</span><span class="dash-panel-sub">ទីតាំងទទួលច្រើន</span></div>
          <div id="dest-chart-wrap"></div>
        </div>
      </div>
      <div class="dash-panel" style="width:100%;box-sizing:border-box;margin-top:0">
        <div class="dash-panel-head"><span class="dash-panel-title">Recent Activity</span><span class="dash-panel-sub">10 records ចុងក្រោយ</span></div>
        <div id="recent-activity"></div>
      </div>
    </div>

    <!-- RECORDS VIEW -->
    <div id="admin-rec-view">
      <div class="page-header">
        <div><h1>Branch Records</h1><p>Full control — edit · delete · status · export</p></div>
        <div class="header-actions">
          <button class="btn-ghost-sm" onclick="exportAdminCSV()">⬇ Export CSV</button>
          <button class="btn-primary-sm" onclick="showPage('page-form')">＋ New Record</button>
        </div>
      </div>
      <div class="filter-bar">
        <input type="text" id="a-search" placeholder="🔍  Search branch, code, telephone…" oninput="filterAdminTable()">
        <select id="a-fstatus" onchange="filterAdminTable()"><option value="">All Status</option><option>Pending</option><option>In Transit</option><option>Delivered</option><option>Cancelled</option></select>
        <select id="a-fdest" onchange="filterAdminTable()"><option value="">All Destinations</option></select>
        <select id="a-fbranch" onchange="filterAdminTable()"><option value="">All Branches</option></select>
      </div>
      <div class="table-wrap">
        <table id="admin-table">
          <thead><tr><th>#</th><th>Branch (ផ្ញើពី)</th><th>Destination</th><th>Tracking</th><th>Receiver Tel</th><th>Image</th><th>Status</th><th>Time</th><th>Actions</th></tr></thead>
          <tbody id="admin-tbody"></tbody>
        </table>
      </div>
    </div>

    <!-- RETURN BACK VIEW -->
    <div id="admin-return-view" style="display:none">
      <div class="page-header">
        <div>
          <h1 style="background:linear-gradient(135deg,#FCD34D,#F59E0B);-webkit-background-clip:text;background-clip:text;color:transparent">↩ Return Back</h1>
          <p>គ្រប់គ្រងកញ្ចប់ត្រឡប់មកវិញ · Return shipment management</p>
        </div>
        <button class="btn-primary-sm" onclick="openReturnModal()" style="background:linear-gradient(135deg,#D97706,#F59E0B);box-shadow:0 4px 14px rgba(245,158,11,.3)">＋ New Return</button>
      </div>
      <div class="stats-grid" style="margin-bottom:16px">
        <div class="stat-card"><div class="stat-card-bar" style="background:linear-gradient(90deg,#FCD34D,#F59E0B)"></div><div class="stat-label">Total Returns</div><div class="stat-value" id="rt-total">0</div><div class="stat-icon">↩️</div></div>
        <div class="stat-card"><div class="stat-card-bar" style="background:linear-gradient(90deg,#60A5FA,#3B82F6)"></div><div class="stat-label">Pending</div><div class="stat-value" id="rt-pending">0</div><div class="stat-icon">⏳</div></div>
        <div class="stat-card"><div class="stat-card-bar" style="background:linear-gradient(90deg,#A78BFA,#8B5CF6)"></div><div class="stat-label">Processing</div><div class="stat-value" id="rt-processing">0</div><div class="stat-icon">🔄</div></div>
        <div class="stat-card"><div class="stat-card-bar" style="background:linear-gradient(90deg,#34D399,#10B981)"></div><div class="stat-label">Completed</div><div class="stat-value" id="rt-completed">0</div><div class="stat-icon">✅</div></div>
        <div class="stat-card"><div class="stat-card-bar" style="background:linear-gradient(90deg,#F87171,#EF4444)"></div><div class="stat-label">Rejected</div><div class="stat-value" id="rt-rejected">0</div><div class="stat-icon">❌</div></div>
      </div>
      <div class="filter-bar">
        <input type="text" id="rt-search" placeholder="🔍  Search return ID, branch, reason…" oninput="filterReturnTable()" style="flex:1;min-width:180px">
        <select id="rt-fstatus" onchange="filterReturnTable()"><option value="">All Status</option><option>Pending</option><option>Processing</option><option>Completed</option><option>Rejected</option></select>
      </div>
      <div class="table-wrap">
        <table>
          <thead><tr><th>#</th><th>Return ID</th><th>Original Branch</th><th>Return To</th><th>Reason</th><th>Receiver Tel</th><th>Status</th><th>Date</th><th>Actions</th></tr></thead>
          <tbody id="return-tbody"></tbody>
        </table>
      </div>
    </div>

  </main>
</div>

<!-- RETURN MODAL -->
<div class="modal-overlay" id="return-modal">
  <div class="modal-box">
    <h2 style="color:#FCD34D">↩ New Return Record</h2>
    <input type="hidden" id="ret-edit-id">
    <div class="modal-field"><label>Original Branch (ផ្ញើពីសាខា)</label><select id="ret-branch"></select></div>
    <div class="modal-field"><label>Return To (ទីតាំងត្រឡប់)</label><select id="ret-dest"></select></div>
    <div class="modal-field">
      <label>Reason for Return (មូលហេតុ)</label>
      <select id="ret-reason">
        <option value="">— ជ្រើសមូលហេតុ —</option>
        <option>Wrong Address</option><option>Recipient Unavailable</option>
        <option>Package Damaged</option><option>Refused by Recipient</option>
        <option>Incorrect Item</option><option>Other</option>
      </select>
    </div>
    <div class="modal-field"><label>Receiver Tel</label><input type="tel" id="ret-tel" placeholder="012 345 678"></div>
    <div class="modal-field"><label>Note (កំណត់សម្គាល់)</label><input type="text" id="ret-note" placeholder="Optional note…"></div>
    <div class="modal-field">
      <label>Status</label>
      <select id="ret-status"><option>Pending</option><option>Processing</option><option>Completed</option><option>Rejected</option></select>
    </div>
    <div class="modal-footer">
      <button class="btn-ghost-sm" onclick="closeReturnModal()">Cancel</button>
      <button class="btn-primary-sm" onclick="saveReturn()" style="background:linear-gradient(135deg,#D97706,#F59E0B)">💾 Save Return</button>
    </div>
  </div>
</div>

<!-- ═══════════════════ PAGE 4: STAFF ═══════════════════ -->
<div id="page-staff" class="page">
  <aside class="sidebar staff-sidebar">
    <div class="sb-brand">
      <div class="sb-logo-icon">BT</div>
      <div>
        <div class="sb-brand-name">Branch<span>Track</span></div>
        <span class="sb-role">Staff Portal</span>
      </div>
    </div>
    <div class="nav-group-label">Main</div>
    <button class="nav-item active"><span class="nav-icon">📦</span> Shipments</button>
    <button class="nav-item" onclick="showPage('page-form')"><span class="nav-icon">＋</span> New Record</button>
    <div class="nav-group-label">Tools</div>
    <button class="nav-item" onclick="exportStaffCSV()"><span class="nav-icon">⬇</span> Export CSV</button>
    <div class="sb-footer">
      <button class="logout-btn" onclick="doLogout()">🚪 Logout</button>
    </div>
  </aside>
  <div class="staff-main">
    <div class="staff-page-head">
      <div><h1>Shipment Records</h1><p>Update status — view access</p></div>
      <button class="export-btn" onclick="exportStaffCSV()">⬇ Export CSV</button>
    </div>
    <div class="staff-stats">
      <div class="staff-stat"><div class="sl">Total</div><div class="sv" id="s-stat-total">0</div><div class="sbar" style="background:linear-gradient(90deg,var(--primary),#818CF8)"></div></div>
      <div class="staff-stat"><div class="sl">Pending</div><div class="sv" id="s-stat-pending">0</div><div class="sbar" style="background:var(--warning)"></div></div>
      <div class="staff-stat"><div class="sl">Transit</div><div class="sv" id="s-stat-transit">0</div><div class="sbar" style="background:var(--transit)"></div></div>
      <div class="staff-stat"><div class="sl">Delivered</div><div class="sv" id="s-stat-delivered">0</div><div class="sbar" style="background:var(--success)"></div></div>
      <div class="staff-stat"><div class="sl">Cancelled</div><div class="sv" id="s-stat-cancelled">0</div><div class="sbar" style="background:var(--danger)"></div></div>
    </div>
    <div class="staff-filter">
      <input type="text" id="s-search" placeholder="🔍  Search branch, destination, telephone…" oninput="filterStaffCards()">
      <select id="s-fstatus" onchange="filterStaffCards()"><option value="">All Status</option><option>Pending</option><option>In Transit</option><option>Delivered</option><option>Cancelled</option></select>
    </div>
    <div class="cards-grid" id="staff-cards"></div>
  </div>
</div>

<!-- EDIT MODAL -->
<div class="modal-overlay" id="edit-modal">
  <div class="modal-box">
    <h2>✏️ Edit Record</h2>
    <input type="hidden" id="edit-id">
    <div class="modal-field"><label>Branch (ផ្ញើពីសាខា)</label><select id="edit-branch"></select></div>
    <div class="modal-field"><label>Destination</label><select id="edit-dest"></select></div>
    <div class="modal-field"><label>Tracking Code</label><input id="edit-tracking" type="text"></div>
    <div class="modal-field"><label>Receiver Tel</label><input id="edit-receiver" type="text"></div>
    <div class="modal-field"><label>Status</label><select id="edit-status"></select></div>
    <div class="modal-footer">
      <button class="btn-ghost-sm" onclick="closeModal()">Cancel</button>
      <button class="btn-primary-sm" onclick="saveEdit()">Save Changes</button>
    </div>
  </div>
</div>

<!-- LIGHTBOX -->
<div id="lightbox" onclick="closeLightbox()">
  <img id="lightbox-img" src="" alt="Receipt">
</div>

<!-- TOASTS -->
<div class="toast-el toast-dark" id="toast-right"><span id="toast-right-msg"></span></div>
<div class="toast-center" id="toast-center"><span class="toast-dot"></span><span id="toast-center-msg">Done!</span></div>

<!-- ── AI SUPPORT CHAT ── -->
<button id="ai-chat-fab" onclick="toggleAiChat()" title="AI Support">🤖</button>

<div id="ai-chat-panel">
  <div class="chat-head">
    <div class="chat-head-icon">🤖</div>
    <div class="chat-head-info">
      <div class="chat-head-title">AI Support Assistant</div>
      <div class="chat-head-sub">Powered by Claude · BranchTrack Admin</div>
    </div>
    <div class="chat-status-dot"></div>
    <button class="chat-close-btn" onclick="toggleAiChat()">✕</button>
  </div>
  <div class="chat-messages" id="chat-messages">
    <div class="chat-msg ai">
      <div class="chat-bubble">👋 សួស្តី Admin! ខ្ញុំជា AI Assistant របស់ BranchTrack។ ខ្ញុំអាចជួយអ្នកវិភាគ records, statistics, ឬឆ្លើយសំណួរអំពី logistics។ តើមានអ្វីអាចជួយបាន?</div>
      <div class="chat-msg-time">Now</div>
    </div>
  </div>
  <div class="chat-suggestions" id="chat-suggestions">
    <button class="chat-sug-btn" onclick="askSuggestion(this)">📊 Summary of records</button>
    <button class="chat-sug-btn" onclick="askSuggestion(this)">⏳ Pending shipments?</button>
    <button class="chat-sug-btn" onclick="askSuggestion(this)">🏆 Top branch today?</button>
    <button class="chat-sug-btn" onclick="askSuggestion(this)">📈 Delivery rate?</button>
  </div>
  <div class="chat-input-row">
    <textarea class="chat-input" id="chat-input" placeholder="សួរ AI អំពី records, statistics…" rows="1" onkeydown="chatKeydown(event)" oninput="autoResizeChat(this)"></textarea>
    <button class="chat-send-btn" id="chat-send-btn" onclick="sendChatMessage()">➤</button>
  </div>
</div>

<script>
// ── DATA ──────────────────────────────────────────────
const BRANCHES = [
  "PP អង្គដូលក្រុងស្រ័រ","PP មណ្ឌលកិច្ច",
  "Siem Reap Central","Battambang Branch",
  "Kampong Cham","Sihanoukville Branch","Kampot Branch"
];
const DESTINATIONS = [
  "Phnom Penh","Siem Reap","Battambang",
  "Kampong Cham","Sihanoukville","Kampot","Kratie","Takeo"
];
const STATUSES = ["Pending","In Transit","Delivered","Cancelled"];
const ADMIN_PWD = "admin1234";
const STAFF_PWD = "staff1234";

let currentRole = null;
let loginRole   = 'admin';
let currentImageBase64 = null;
let aiDetectedBranch   = '';

// ── STORAGE ───────────────────────────────────────────
function getRecords(){ try{return JSON.parse(localStorage.getItem('bt_records')||'[]')}catch{return[]} }
function setRecords(r){ localStorage.setItem('bt_records', JSON.stringify(r)); }
function nextId(recs){ return recs.length ? Math.max(...recs.map(r=>r.id))+1 : 1; }
function getStats(recs){
  return {
    total:recs.length,
    pending:recs.filter(r=>r.status==="Pending").length,
    transit:recs.filter(r=>r.status==="In Transit").length,
    delivered:recs.filter(r=>r.status==="Delivered").length,
    cancelled:recs.filter(r=>r.status==="Cancelled").length,
  };
}

// ── API KEY ───────────────────────────────────────────
function saveApiKey(v){
  localStorage.setItem('bt_apikey', v.trim());
  document.getElementById('apikey-dot').className = v.trim().startsWith('sk-') ? 'apikey-dot connected' : 'apikey-dot';
}
function loadApiKey(){
  const k = localStorage.getItem('bt_apikey')||'';
  if(k){ document.getElementById('apikey-input').value=k; saveApiKey(k); }
}
function toggleApiKeyVis(){
  const inp = document.getElementById('apikey-input');
  inp.type = inp.type==='password' ? 'text' : 'password';
}

// ── MODE TOGGLE ────────────────────────────────────────
function setMode(mode){
  const isChat=mode==='chat', isReturn=mode==='code', isChange=mode==='change';
  document.getElementById('mode-chat').classList.toggle('active',isChat);
  document.getElementById('mode-code').classList.toggle('active',isReturn);
  const mc=document.getElementById('mode-change'); if(mc) mc.classList.toggle('active',isChange);
  document.getElementById('main-form-card').style.display   = isChat   ? '' : 'none';
  document.getElementById('return-form-card').style.display = isReturn ? '' : 'none';
  const cf=document.getElementById('change-form-card'); if(cf) cf.style.display=isChange?'':'none';
  if(isReturn) initReturnFormInline();
  if(isChange) initChangeFormInline();
}

// ── SHARED MAP HELPERS ─────────────────────────────────
function getBranchDB(){ try{ return JSON.parse(localStorage.getItem('branch_locations')||'{}'); }catch{ return {}; } }
function saveBranchDB(db){ localStorage.setItem('branch_locations', JSON.stringify(db)); }

function geocodeBranch(branchName, onSuccess, onFail){
  const db = getBranchDB();
  if(db[branchName]){ onSuccess(db[branchName].lat, db[branchName].lng); return; }
  fetch(`https://nominatim.openstreetmap.org/search?q=${encodeURIComponent(branchName+' Cambodia')}&format=json&limit=1&countrycodes=kh`)
  .then(r=>r.json())
  .then(results=>{
    if(results&&results.length>0){
      const lat=parseFloat(results[0].lat), lng=parseFloat(results[0].lon);
      const db2=getBranchDB(); db2[branchName]={lat,lng}; saveBranchDB(db2);
      onSuccess(lat, lng);
    } else { onFail('notfound'); }
  })
  .catch(()=>onFail('offline'));
}

// ─────────────────────────────────────────────────────
// BRANCH TRANSFER MAP
// ─────────────────────────────────────────────────────
let branchMap = null, branchMarker = null;
function initMap(){
  if(branchMap) return;
  branchMap=L.map('branch-map',{zoomControl:true,attributionControl:false});
  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png').addTo(branchMap);
  branchMap.on('click',function(e){
    const branch=document.getElementById('f-branch').value.trim(); if(!branch) return;
    const db=getBranchDB(); db[branch]={lat:e.latlng.lat,lng:e.latlng.lng}; saveBranchDB(db);
    placePin(e.latlng.lat,e.latlng.lng,branch);
    document.getElementById('map-label-text').textContent='✅ រក្សាទុក: '+branch;
  });
}
function placePin(lat,lng,name){
  if(branchMarker) branchMarker.remove();
  branchMarker=L.marker([lat,lng]).addTo(branchMap).bindPopup(`<b>${name}</b>`).openPopup();
  branchMap.setView([lat,lng],16);
  setTimeout(()=>branchMap.invalidateSize(),100);
}
function showBranchMap(branchName){
  const mapBox=document.getElementById('map-box');
  const mapLabel=document.getElementById('map-label-text');
  if(!branchName){mapBox.style.display='none';return;}
  mapBox.style.display='block'; mapBox.classList.add('show');
  initMap();
  mapLabel.textContent='កំពុងស្វែងរក…';
  geocodeBranch(branchName,
    (lat,lng)=>{ placePin(lat,lng,branchName); mapLabel.textContent='📍 '+branchName; },
    (err)=>{ branchMap.setView([11.5564,104.9282],13); setTimeout(()=>branchMap.invalidateSize(),100);
      mapLabel.textContent = err==='offline' ? '⚠️ offline — ចុចលើ map ដើម្បីដាក់ pin!' : '⚠️ រករកទីតាំងមិនឃើញ — ចុចលើ map ដើម្បីដាក់ pin!'; }
  );
}

// ─────────────────────────────────────────────────────
// RETURN TRANSFER MAP
// ─────────────────────────────────────────────────────
let rBranchMap = null, rBranchMarker = null;
function rInitMap(){
  if(rBranchMap) return;
  rBranchMap=L.map('r-branch-map',{zoomControl:true,attributionControl:false});
  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png').addTo(rBranchMap);
  rBranchMap.on('click',function(e){
    const branch=document.getElementById('rf-branch').value.trim(); if(!branch) return;
    const db=getBranchDB(); db[branch]={lat:e.latlng.lat,lng:e.latlng.lng}; saveBranchDB(db);
    rPlacePin(e.latlng.lat,e.latlng.lng,branch);
    document.getElementById('r-map-label-text').textContent='✅ រក្សាទុក: '+branch;
  });
}
function rPlacePin(lat,lng,name){
  if(rBranchMarker) rBranchMarker.remove();
  rBranchMarker=L.marker([lat,lng]).addTo(rBranchMap).bindPopup(`<b>${name}</b>`).openPopup();
  rBranchMap.setView([lat,lng],16);
  setTimeout(()=>rBranchMap.invalidateSize(),100);
}
function rShowBranchMap(branchName){
  const mapBox=document.getElementById('r-map-box');
  const mapLabel=document.getElementById('r-map-label-text');
  if(!branchName){mapBox.style.display='none';return;}
  mapBox.style.display='block'; mapBox.classList.add('show');
  rInitMap();
  mapLabel.textContent='កំពុងស្វែងរក…';
  geocodeBranch(branchName,
    (lat,lng)=>{ rPlacePin(lat,lng,branchName); mapLabel.textContent='📍 '+branchName; },
    (err)=>{ rBranchMap.setView([11.5564,104.9282],13); setTimeout(()=>rBranchMap.invalidateSize(),100);
      mapLabel.textContent = err==='offline' ? '⚠️ offline — ចុចលើ map ដើម្បីដាក់ pin!' : '⚠️ រករកទីតាំងមិនឃើញ — ចុចលើ map ដើម្បីដាក់ pin!'; }
  );
}

// ─────────────────────────────────────────────────────
// CHANGE NUMBER TRANSFER MAP
// ─────────────────────────────────────────────────────
let cBranchMap = null, cBranchMarker = null;
function cInitMap(){
  if(cBranchMap) return;
  cBranchMap=L.map('c-branch-map',{zoomControl:true,attributionControl:false});
  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png').addTo(cBranchMap);
  cBranchMap.on('click',function(e){
    const branch=document.getElementById('cf-branch').value.trim(); if(!branch) return;
    const db=getBranchDB(); db[branch]={lat:e.latlng.lat,lng:e.latlng.lng}; saveBranchDB(db);
    cPlacePin(e.latlng.lat,e.latlng.lng,branch);
    document.getElementById('c-map-label-text').textContent='✅ រក្សាទុក: '+branch;
  });
}
function cPlacePin(lat,lng,name){
  if(cBranchMarker) cBranchMarker.remove();
  cBranchMarker=L.marker([lat,lng]).addTo(cBranchMap).bindPopup(`<b>${name}</b>`).openPopup();
  cBranchMap.setView([lat,lng],16);
  setTimeout(()=>cBranchMap.invalidateSize(),100);
}
function cShowBranchMap(branchName){
  const mapBox=document.getElementById('c-map-box');
  const mapLabel=document.getElementById('c-map-label-text');
  if(!branchName){mapBox.style.display='none';return;}
  mapBox.style.display='block'; mapBox.classList.add('show');
  cInitMap();
  mapLabel.textContent='កំពុងស្វែងរក…';
  geocodeBranch(branchName,
    (lat,lng)=>{ cPlacePin(lat,lng,branchName); mapLabel.textContent='📍 '+branchName; },
    (err)=>{ cBranchMap.setView([11.5564,104.9282],13); setTimeout(()=>cBranchMap.invalidateSize(),100);
      mapLabel.textContent = err==='offline' ? '⚠️ offline — ចុចលើ map ដើម្បីដាក់ pin!' : '⚠️ រករកទីតាំងមិនឃើញ — ចុចលើ map ដើម្បីដាក់ pin!'; }
  );
}

// ── STEP HELPERS ──────────────────────────────────────
function _setStep(prefix, n){
  for(let i=1;i<=3;i++){
    const el=document.getElementById(prefix+'step'+i+'-ind'); if(!el) continue;
    el.className='step-item'+(i<n?' done':i===n?' active':'');
    const c=el.querySelector('.step-circle'); if(!c) continue;
    if(i<n) c.innerHTML='<svg width="14" height="14" viewBox="0 0 14 14" fill="none"><path d="M2.5 7L5.5 10L11.5 4" stroke="white" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"/></svg>';
    else c.textContent=String(i);
  }
}
function setStep(n){_setStep('',n);}
function rSetStep(n){_setStep('r',n);}
function cSetStep(n){_setStep('c',n);}

// ── AI EXTRACTION (shared logic) ──────────────────────
async function _extractBranch(dataUrl, aiBarId, aiMsgId, branchInputId, branchResultId, phase2Id, setStepFn, onFound, onFail){
  const aiBar=document.getElementById(aiBarId);
  const aiMsg=document.getElementById(aiMsgId);
  aiBar.className='ai-bar scanning'; aiMsg.textContent='AI កំពុងអានតារាង receipt…';
  const apiKey=(localStorage.getItem('bt_apikey')||'').trim();
  if(!apiKey||!apiKey.startsWith('sk-')){
    aiBar.className='ai-bar error'; aiMsg.textContent='⚠️ សូមបញ្ចូល API Key នៅ topbar';
    document.getElementById(branchResultId).className='branch-box show';
    document.getElementById(branchInputId).value='';
    document.getElementById(phase2Id).className='phase2 show'; setStepFn(2); return;
  }
  const [hdr,b64]=dataUrl.split(','); const mt=hdr.match(/:(.*?);/)[1];
  try{
    const res=await fetch('https://api.anthropic.com/v1/messages',{
      method:'POST',
      headers:{'Content-Type':'application/json','x-api-key':apiKey,'anthropic-version':'2023-06-01','anthropic-dangerous-direct-browser-access':'true'},
      body:JSON.stringify({model:'claude-opus-4-5',max_tokens:256,messages:[{role:'user',content:[
        {type:'image',source:{type:'base64',media_type:mt,data:b64}},
        {type:'text',text:'Look at this receipt/parcel image. Find the field labeled "ផ្ញើពីសាខា" (sent from branch) or similar branch/sender name. Reply ONLY with valid JSON: {"found": true, "branch": "branch name here"} or {"found": false, "branch": ""}. No other text.'}
      ]}]})
    });
    if(!res.ok){const eb=await res.json().catch(()=>({}));throw new Error(eb?.error?.message||'API '+res.status);}
    const data=await res.json(); const txt=data.content?.[0]?.text||'';
    let parsed=null;
    try{parsed=JSON.parse(txt.replace(/```json|```/g,'').trim());}catch{const m=txt.match(/\{[\s\S]*?\}/);if(m)try{parsed=JSON.parse(m[0]);}catch{}}
    if(parsed&&parsed.found&&parsed.branch){
      const name=parsed.branch.trim();
      aiBar.className='ai-bar found'; aiMsg.textContent='✅ រកឃើញ "ផ្ញើពីសាខា" ដោយស្វ័យប្រវត្ត';
      document.getElementById(branchResultId).className='branch-box show';
      const inp=document.getElementById(branchInputId); inp.value=name; inp.style.borderColor='var(--success)';
      document.getElementById(phase2Id).className='phase2 show'; setStepFn(2);
      onFound(name);
    } else {
      aiBar.className='ai-bar error'; aiMsg.textContent='⚠️ មិនរកឃើញ — វាយឈ្មោះសាខាដោយដៃ';
      document.getElementById(branchResultId).className='branch-box show';
      const inp=document.getElementById(branchInputId); inp.value=''; inp.style.borderColor='var(--danger)';
      document.getElementById(phase2Id).className='phase2 show'; setStepFn(2);
    }
  }catch(err){
    aiBar.className='ai-bar error'; aiMsg.textContent='⚠️ '+(err.message||'AI error')+' — វាយដោយដៃ';
    document.getElementById(branchResultId).className='branch-box show';
    document.getElementById(branchInputId).value='';
    document.getElementById(phase2Id).className='phase2 show'; setStepFn(2);
  }
}

// ─────────────────────────────────────────────────────
// BRANCH TRANSFER — IMAGE
// ─────────────────────────────────────────────────────
function triggerUpload(e){
  if(e.target===document.getElementById('upload-zone')||e.target.closest('#upload-placeholder'))
    document.getElementById('img-input').click();
}
function handleDrop(e){
  e.preventDefault(); document.getElementById('upload-zone').classList.remove('drag');
  const f=e.dataTransfer.files[0]; if(f&&f.type.startsWith('image/')) processImageFile(f);
}
function handleImageUpload(e){const f=e.target.files[0];if(f)processImageFile(f);}
function processImageFile(file){
  const reader=new FileReader();
  reader.onload=function(ev){
    currentImageBase64=ev.target.result;
    document.getElementById('preview-img').src=currentImageBase64;
    document.getElementById('preview-filename').textContent=file.name;
    document.getElementById('upload-preview').style.display='block';
    document.getElementById('upload-placeholder').style.display='none';
    document.getElementById('upload-zone').style.cssText='padding:0;border:none';
    setStep(2);
    enhanceAndExtract(currentImageBase64);
  };
  reader.readAsDataURL(file);
}
function enhanceAndExtract(dataUrl){
  const img=new Image();
  img.onload=function(){
    const canvas=document.createElement('canvas');
    const scale=Math.min(2000/img.width,2000/img.height,2);
    canvas.width=img.width*scale; canvas.height=img.height*scale;
    const ctx=canvas.getContext('2d'); ctx.drawImage(img,0,0,canvas.width,canvas.height);
    const id=ctx.getImageData(0,0,canvas.width,canvas.height); const d=id.data;
    for(let i=0;i<d.length;i+=4){for(let c=0;c<3;c++){let v=d[i+c];v=((v-128)*1.4)+128;v=v<100?v*0.75:v>180?Math.min(255,v*1.1):v;d[i+c]=Math.max(0,Math.min(255,v));}}
    ctx.putImageData(id,0,0);
    _extractBranch(canvas.toDataURL('image/jpeg',0.95),'ai-bar','ai-msg','f-branch','branch-result','phase2',setStep,
      name=>{ aiDetectedBranch=name; showBranchMap(name); }, ()=>{});
  };
  img.src=dataUrl;
}
function clearImage(e){
  if(e) e.stopPropagation();
  currentImageBase64=null; aiDetectedBranch='';
  document.getElementById('img-input').value='';
  document.getElementById('upload-preview').style.display='none';
  document.getElementById('upload-placeholder').style.display='block';
  document.getElementById('upload-zone').style.cssText='';
  document.getElementById('ai-bar').className='ai-bar';
  document.getElementById('branch-result').className='branch-box';
  document.getElementById('phase2').className='phase2';
  setStep(1);
}

// ─────────────────────────────────────────────────────
// RETURN TRANSFER — IMAGE
// ─────────────────────────────────────────────────────
let rCurrentImage = null;
function rTriggerUpload(e){
  if(e.target===document.getElementById('r-upload-zone')||e.target.closest('#r-upload-placeholder'))
    document.getElementById('r-img-input').click();
}
function rHandleDrop(e){
  e.preventDefault(); document.getElementById('r-upload-zone').classList.remove('drag');
  const f=e.dataTransfer.files[0]; if(f&&f.type.startsWith('image/')) rProcessFile(f);
}
function rHandleImageUpload(e){const f=e.target.files[0];if(f)rProcessFile(f);}
function rProcessFile(file){
  const reader=new FileReader();
  reader.onload=function(ev){
    rCurrentImage=ev.target.result;
    document.getElementById('r-preview-img').src=rCurrentImage;
    document.getElementById('r-preview-filename').textContent=file.name;
    document.getElementById('r-upload-preview').style.display='block';
    document.getElementById('r-upload-placeholder').style.display='none';
    document.getElementById('r-upload-zone').style.cssText='padding:0;border:none';
    rSetStep(2);
    rEnhanceAndExtract(rCurrentImage);
  };
  reader.readAsDataURL(file);
}
function rEnhanceAndExtract(dataUrl){
  const img=new Image();
  img.onload=function(){
    const canvas=document.createElement('canvas');
    const scale=Math.min(2000/img.width,2000/img.height,2);
    canvas.width=img.width*scale; canvas.height=img.height*scale;
    const ctx=canvas.getContext('2d'); ctx.drawImage(img,0,0,canvas.width,canvas.height);
    const id=ctx.getImageData(0,0,canvas.width,canvas.height); const d=id.data;
    for(let i=0;i<d.length;i+=4){for(let c=0;c<3;c++){let v=d[i+c];v=((v-128)*1.4)+128;v=v<100?v*0.75:v>180?Math.min(255,v*1.1):v;d[i+c]=Math.max(0,Math.min(255,v));}}
    ctx.putImageData(id,0,0);
    _extractBranch(canvas.toDataURL('image/jpeg',0.95),'r-ai-bar','r-ai-msg','rf-branch','r-branch-result','r-phase2',rSetStep,
      name=>rShowBranchMap(name), ()=>{});
  };
  img.src=dataUrl;
}
function rClearImage(e){
  if(e) e.stopPropagation(); rCurrentImage=null;
  document.getElementById('r-img-input').value='';
  document.getElementById('r-upload-preview').style.display='none';
  document.getElementById('r-upload-placeholder').style.display='block';
  document.getElementById('r-upload-zone').style.cssText='';
  document.getElementById('r-ai-bar').className='ai-bar';
  document.getElementById('r-branch-result').className='branch-box';
  document.getElementById('r-phase2').className='phase2';
  if(rBranchMap){document.getElementById('r-map-box').style.display='none';}
  rSetStep(1);
}

// ─────────────────────────────────────────────────────
// CHANGE NUMBER — IMAGE
// ─────────────────────────────────────────────────────
let cCurrentImage = null;
function cTriggerUpload(e){
  if(e.target===document.getElementById('c-upload-zone')||e.target.closest('#c-upload-placeholder'))
    document.getElementById('c-img-input').click();
}
function cHandleDrop(e){
  e.preventDefault(); document.getElementById('c-upload-zone').classList.remove('drag');
  const f=e.dataTransfer.files[0]; if(f&&f.type.startsWith('image/')) cProcessFile(f);
}
function cHandleImageUpload(e){const f=e.target.files[0];if(f)cProcessFile(f);}
function cProcessFile(file){
  const reader=new FileReader();
  reader.onload=function(ev){
    cCurrentImage=ev.target.result;
    document.getElementById('c-preview-img').src=cCurrentImage;
    document.getElementById('c-preview-filename').textContent=file.name;
    document.getElementById('c-upload-preview').style.display='block';
    document.getElementById('c-upload-placeholder').style.display='none';
    document.getElementById('c-upload-zone').style.cssText='padding:0;border:none';
    cSetStep(2);
    cEnhanceAndExtract(cCurrentImage);
  };
  reader.readAsDataURL(file);
}
function cEnhanceAndExtract(dataUrl){
  const img=new Image();
  img.onload=function(){
    const canvas=document.createElement('canvas');
    const scale=Math.min(2000/img.width,2000/img.height,2);
    canvas.width=img.width*scale; canvas.height=img.height*scale;
    const ctx=canvas.getContext('2d'); ctx.drawImage(img,0,0,canvas.width,canvas.height);
    const id=ctx.getImageData(0,0,canvas.width,canvas.height); const d=id.data;
    for(let i=0;i<d.length;i+=4){for(let c=0;c<3;c++){let v=d[i+c];v=((v-128)*1.4)+128;v=v<100?v*0.75:v>180?Math.min(255,v*1.1):v;d[i+c]=Math.max(0,Math.min(255,v));}}
    ctx.putImageData(id,0,0);
    _extractBranch(canvas.toDataURL('image/jpeg',0.95),'c-ai-bar','c-ai-msg','cf-branch','c-branch-result','c-phase2',cSetStep,
      name=>cShowBranchMap(name), ()=>{});
  };
  img.src=dataUrl;
}
function cClearImage(e){
  if(e) e.stopPropagation(); cCurrentImage=null;
  document.getElementById('c-img-input').value='';
  document.getElementById('c-upload-preview').style.display='none';
  document.getElementById('c-upload-placeholder').style.display='block';
  document.getElementById('c-upload-zone').style.cssText='';
  document.getElementById('c-ai-bar').className='ai-bar';
  document.getElementById('c-branch-result').className='branch-box';
  document.getElementById('c-phase2').className='phase2';
  if(cBranchMap){document.getElementById('c-map-box').style.display='none';}
  cSetStep(1);
}

// ── RETURN FORM INIT ───────────────────────────────────
function initReturnFormInline(){
  const rd=document.getElementById('rf-dest');
  if(rd.children.length<2) DESTINATIONS.forEach(d=>{const o=document.createElement('option');o.textContent=o.value=d;rd.appendChild(o);});
  rSetStep(1); setTimeout(rRenderPhonePresets,0);
}

// ── CHANGE FORM INIT ───────────────────────────────────
function initChangeFormInline(){
  const cd=document.getElementById('cf-dest');
  if(cd&&cd.children.length<2) DESTINATIONS.forEach(d=>{const o=document.createElement('option');o.textContent=o.value=d;cd.appendChild(o);});
  cSetStep(1); setTimeout(cRenderPhonePresets,0);
}

// ── PHONE PRESETS ──────────────────────────────────────
function getPhonePresets(){ try{ return JSON.parse(localStorage.getItem('bt_phones')||'[]'); }catch{ return []; } }
function savePhonePresets(arr){ localStorage.setItem('bt_phones', JSON.stringify(arr)); }

// Branch Transfer phones
function renderPhonePresets(){
  const presets=getPhonePresets(), container=document.getElementById('phone-presets');
  if(!container) return;
  const selected=document.getElementById('f-receiver-hidden').value;
  container.innerHTML=presets.map(p=>
    `<span class="phone-preset-chip${p===selected?' selected':''}" onclick="selectPhone('${p}')">📱 ${p}<button class="del-chip" onclick="deletePhone(event,'${p}')">✕</button></span>`
  ).join('')+`<button class="add-phone-btn" onclick="showPhoneInput()">＋ បញ្ចូលលេខ</button>`;
}
function selectPhone(tel){document.getElementById('f-receiver-hidden').value=tel;renderPhonePresets();}
function deletePhone(e,tel){e.stopPropagation();const arr=getPhonePresets().filter(p=>p!==tel);savePhonePresets(arr);if(document.getElementById('f-receiver-hidden').value===tel)document.getElementById('f-receiver-hidden').value='';renderPhonePresets();}
function showPhoneInput(){document.getElementById('phone-input-row').style.display='flex';document.getElementById('f-receiver').focus();}
function hidePhoneInput(){document.getElementById('phone-input-row').style.display='none';try{document.getElementById('f-receiver').value='';}catch(e){}}
function syncPhoneDisplay(val){document.getElementById('f-receiver-hidden').value=val;renderPhonePresets();}
function savePhonePreset(){
  const val=document.getElementById('f-receiver').value.trim();
  if(!val){toastCenter('⚠️ វាយលេខទូរស័ព្ទមុន!');return;}
  const arr=getPhonePresets(); if(!arr.includes(val)){arr.unshift(val);savePhonePresets(arr);}
  document.getElementById('f-receiver-hidden').value=val;
  renderPhonePresets(); hidePhoneInput(); toastRight('✅ រក្សាទុក: '+val);
}

// Return phones
function rRenderPhonePresets(){
  const presets=getPhonePresets(), container=document.getElementById('r-phone-presets'); if(!container) return;
  const sel=document.getElementById('rf-tel-hidden').value;
  container.innerHTML=presets.map(p=>
    `<span class="phone-preset-chip${p===sel?' selected':''}" onclick="rSelectPhone('${p}')">📱 ${p}<button class="del-chip" onclick="rDeletePhone(event,'${p}')">✕</button></span>`
  ).join('')+`<button class="add-phone-btn" onclick="rShowPhoneInput()">＋ បញ្ចូលលេខ</button>`;
}
function rSelectPhone(tel){document.getElementById('rf-tel-hidden').value=tel;rRenderPhonePresets();}
function rDeletePhone(e,tel){e.stopPropagation();const arr=getPhonePresets().filter(p=>p!==tel);savePhonePresets(arr);if(document.getElementById('rf-tel-hidden').value===tel)document.getElementById('rf-tel-hidden').value='';rRenderPhonePresets();}
function rShowPhoneInput(){document.getElementById('r-phone-input-row').style.display='flex';document.getElementById('rf-tel').focus();}
function rHidePhoneInput(){document.getElementById('r-phone-input-row').style.display='none';try{document.getElementById('rf-tel').value='';}catch(e){}}
function rSyncPhone(val){document.getElementById('rf-tel-hidden').value=val;rRenderPhonePresets();}
function rSavePhone(){
  const val=document.getElementById('rf-tel').value.trim();
  if(!val){toastCenter('⚠️ វាយលេខទូរស័ព្ទមុន!');return;}
  const arr=getPhonePresets(); if(!arr.includes(val)){arr.unshift(val);savePhonePresets(arr);}
  document.getElementById('rf-tel-hidden').value=val;
  rRenderPhonePresets(); rHidePhoneInput(); toastRight('✅ រក្សាទុក: '+val);
}

// Change phones
function cRenderPhonePresets(){
  const presets=getPhonePresets(), container=document.getElementById('c-phone-presets'); if(!container) return;
  const sel=(document.getElementById('cf-new-tel-hidden')||{}).value||'';
  container.innerHTML=presets.map(p=>
    `<span class="phone-preset-chip${p===sel?' selected':''}" onclick="cSelectPhone('${p}')">📱 ${p}<button class="del-chip" onclick="cDeletePhone(event,'${p}')">✕</button></span>`
  ).join('')+`<button class="add-phone-btn" onclick="cShowPhoneInput()">＋ បញ្ចូលលេខថ្មី</button>`;
}
function cSelectPhone(tel){document.getElementById('cf-new-tel-hidden').value=tel;cRenderPhonePresets();}
function cDeletePhone(e,tel){e.stopPropagation();const arr=getPhonePresets().filter(p=>p!==tel);savePhonePresets(arr);if(document.getElementById('cf-new-tel-hidden').value===tel)document.getElementById('cf-new-tel-hidden').value='';cRenderPhonePresets();}
function cShowPhoneInput(){document.getElementById('c-phone-input-row').style.display='flex';document.getElementById('cf-new-tel').focus();}
function cHidePhoneInput(){document.getElementById('c-phone-input-row').style.display='none';try{document.getElementById('cf-new-tel').value='';}catch(e){}}
function cSyncPhone(val){document.getElementById('cf-new-tel-hidden').value=val;cRenderPhonePresets();}
function cSavePhone(){
  const val=document.getElementById('cf-new-tel').value.trim();
  if(!val){toastCenter('⚠️ វាយលេខទូរស័ព្ទមុន!');return;}
  const arr=getPhonePresets(); if(!arr.includes(val)){arr.unshift(val);savePhonePresets(arr);}
  document.getElementById('cf-new-tel-hidden').value=val;
  cRenderPhonePresets(); cHidePhoneInput(); toastRight('✅ រក្សាទុក: '+val);
}

// ── TELEGRAM ──────────────────────────────────────────
const TG_TOKEN  = '8425611234:AAFYqIbZvPf0rkseRKVqh8tRXnJz3dVrYqk';
const TG_CHATID = '1599431795';

async function _tgSend(caption, imageDataUrl){
  try{
    if(imageDataUrl){
      const [header,b64]=imageDataUrl.split(','); const mime=header.match(/:(.*?);/)[1];
      const binary=atob(b64); const bytes=new Uint8Array(binary.length);
      for(let i=0;i<binary.length;i++) bytes[i]=binary.charCodeAt(i);
      const blob=new Blob([bytes],{type:mime});
      const form=new FormData();
      form.append('chat_id',TG_CHATID); form.append('caption',caption);
      form.append('parse_mode','Markdown'); form.append('photo',blob,'receipt.jpg');
      await fetch(`https://api.telegram.org/bot${TG_TOKEN}/sendPhoto`,{method:'POST',body:form});
    } else {
      await fetch(`https://api.telegram.org/bot${TG_TOKEN}/sendMessage`,{
        method:'POST',headers:{'Content-Type':'application/json'},
        body:JSON.stringify({chat_id:TG_CHATID,text:caption,parse_mode:'Markdown'})
      });
    }
  }catch(e){console.error('Telegram error:',e);}
}
async function sendTelegram(r){
  await _tgSend(
`📦 *BranchTrack — Record ថ្មី #${r.id}*

🏢 *ផ្ញើពីសាខា:* ${r.branch}
📍 *ទីតាំងទៅ:* ${r.destination}
📱 *លេខទូរស័ព្ទ:* ${r.receiver_tel||'—'}
🔖 *Tracking:* ${r.tracking_code||'—'}
📊 *Status:* ${r.status}
🕐 *ពេលវេលា:* ${r.timestamp}`, r.image||null);
}
async function sendTelegramReturn(r){
  await _tgSend(
`↩ *Return Transfer — Record #${r.id}*

🏢 *ផ្ញើពីសាខា:* ${r.branch}
📍 *ត្រឡប់ទៅ:* ${r.returnTo}
⚠️ *មូលហេតុ:* ${r.reason}
📱 *Tel:* ${r.tel||'—'}
📝 *Note:* ${r.note||'—'}
📊 *Status:* ${r.status}
🕐 *ពេលវេលា:* ${r.timestamp}`, r.image||null);
}
async function sendTelegramChange(r){
  await _tgSend(
`🔢 *Change Number Transfer — Record #${r.id}*

🏢 *ផ្ញើពីសាខា:* ${r.branch}
📍 *ទីតាំងទៅ:* ${r.destination}
📱 *លេខចាស់:* ${r.old_tel||'—'}
📱 *លេខថ្មី:* ${r.receiver_tel||'—'}
🔖 *Tracking:* ${r.tracking_code||'—'}
📝 *Note:* ${r.note||'—'}
📊 *Status:* ${r.status}
🕐 *ពេលវេលា:* ${r.timestamp}`, r.image||null);
}

// ── SUBMIT FORMS ──────────────────────────────────────
function submitForm(){
  const branch=document.getElementById('f-branch').value.trim();
  const dest=document.getElementById('f-dest').value;
  const tel=(document.getElementById('f-receiver-hidden')?.value||'').trim();
  if(!branch){toastCenter('⚠️ សូមជ្រើសសាខា (Branch)!');return;}
  if(!dest){toastCenter('⚠️ សូមជ្រើសទីតាំងទៅ (Destination)!');return;}
  if(!tel){toastCenter('⚠️ សូមបញ្ចូលលេខទូរស័ព្ទអ្នកទទួល!');return;}
  const records=getRecords(); const newId=nextId(records);
  const record={id:newId,branch,destination:dest,receiver_tel:tel,
    tracking_code:'BT-'+String(newId).padStart(5,'0'),
    timestamp:new Date().toLocaleString(),status:'Pending',image:currentImageBase64||null};
  records.push(record); setRecords(records);
  setStep(3);
  toastCenter('✅ Record #'+record.id+' submitted! កំពុង send Telegram…');
  sendTelegram(record).then(()=>toastRight('📨 Telegram sent!'));
  setTimeout(resetForm,3000);
}
function resetForm(){
  document.getElementById('f-branch').value='';
  document.getElementById('f-dest').value='';
  try{document.getElementById('f-receiver').value='';document.getElementById('f-receiver-hidden').value='';renderPhonePresets();}catch(e){}
  clearImage(null); setStep(1);
}

function submitReturnForm(){
  const branch=document.getElementById('rf-branch').value.trim();
  const returnTo=document.getElementById('rf-dest').value;
  const reason=document.getElementById('rf-reason').value;
  const tel=(document.getElementById('rf-tel-hidden')?.value||document.getElementById('rf-tel')?.value||'').trim();
  const note=document.getElementById('rf-note').value.trim();
  if(!branch){toastCenter('⚠️ សូមជ្រើសសាខា (Branch)!');return;}
  if(!returnTo){toastCenter('⚠️ សូមជ្រើសទីតាំងត្រឡប់!');return;}
  if(!reason){toastCenter('⚠️ សូមជ្រើសមូលហេតុ!');return;}
  const arr=getReturns();
  const rec={id:nextRetId(arr),branch,returnTo,reason,tel,note,
    status:'Pending',timestamp:new Date().toLocaleString(),image:rCurrentImage||null};
  arr.push(rec); setReturns(arr);
  rSetStep(3);
  toastCenter('✅ Return #'+rec.id+' submitted!');
  sendTelegramReturn(rec).then(()=>toastRight('📨 Telegram sent!'));
  setTimeout(resetReturnForm,3000);
}
function resetReturnForm(){
  document.getElementById('rf-branch').value='';
  document.getElementById('rf-dest').value='';
  document.getElementById('rf-reason').value='';
  document.getElementById('rf-note').value='';
  try{document.getElementById('rf-tel').value='';document.getElementById('rf-tel-hidden').value='';rRenderPhonePresets();}catch(e){}
  rClearImage(null); rSetStep(1);
}

function submitChangeForm(){
  const branch=document.getElementById('cf-branch').value.trim();
  const dest=document.getElementById('cf-dest').value;
  const oldTel=document.getElementById('cf-old-tel').value.trim();
  const newTel=(document.getElementById('cf-new-tel-hidden')?.value||document.getElementById('cf-new-tel')?.value||'').trim();
  const note=document.getElementById('cf-note').value.trim();
  if(!branch){toastCenter('⚠️ សូមបញ្ចូលឈ្មោះសាខា!');return;}
  if(!dest){toastCenter('⚠️ សូមជ្រើសទីតាំង!');return;}
  if(!oldTel){toastCenter('⚠️ សូមបញ្ចូលលេខចាស់!');return;}
  if(!newTel){toastCenter('⚠️ សូមបញ្ចូលលេខថ្មី!');return;}
  const records=getRecords(); const newId=nextId(records);
  const rec={id:newId,branch,destination:dest,receiver_tel:newTel,old_tel:oldTel,note,
    tracking_code:'CN-'+String(newId).padStart(5,'0'),
    timestamp:new Date().toLocaleString(),status:'Pending',image:cCurrentImage||null,type:'change'};
  records.push(rec); setRecords(records);
  cSetStep(3);
  toastCenter('✅ Change #'+rec.id+' submitted!');
  sendTelegramChange(rec).then(()=>toastRight('📨 Telegram sent!'));
  setTimeout(resetChangeForm,3000);
}
function resetChangeForm(){
  ['cf-branch','cf-dest','cf-old-tel','cf-note'].forEach(id=>{const el=document.getElementById(id);if(el)el.value='';});
  try{document.getElementById('cf-new-tel').value='';document.getElementById('cf-new-tel-hidden').value='';cRenderPhonePresets();}catch(e){}
  cClearImage(null); cSetStep(1);
}

// ── ROUTING ───────────────────────────────────────────
function showPage(id){
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  document.getElementById(id).classList.add('active');
  window.scrollTo(0,0);
  if(id==='page-admin') showAiChatFab();
  else hideAiChatFab();
}
function showLogin(role){
  loginRole=role;
  const isAdmin=role==='admin';
  const color=isAdmin?'#1B4FD8':'#0891B2';
  const el=id=>document.getElementById(id);
  if(el('login-dot')) el('login-dot').style.background=color;
  if(el('login-btn')) el('login-btn').style.background=color;
  if(el('login-icon')){el('login-icon').style.background=color;el('login-icon').textContent=isAdmin?'🛡️':'👤';}
  if(el('login-role-label')) el('login-role-label').textContent=isAdmin?'Administrator':'Staff Portal';
  if(el('login-title')) el('login-title').textContent=isAdmin?'Admin Login':'Staff Login';
  if(el('login-err')) el('login-err').classList.remove('show');
  if(el('login-pwd')) el('login-pwd').value='';
  showPage('page-login');
  setTimeout(()=>el('login-pwd')&&el('login-pwd').focus(),200);
}
function doLogin(){
  const pwd=document.getElementById('login-pwd').value;
  const err=document.getElementById('login-err');
  if(loginRole==='admin'&&pwd===ADMIN_PWD){
    currentRole='admin'; err.classList.remove('show');
    showPage('page-admin'); showAdminDashboard(); setActiveNav(document.getElementById('nav-dash-btn'));
  } else if(loginRole==='staff'&&pwd===STAFF_PWD){
    currentRole='staff'; err.classList.remove('show');
    showPage('page-staff'); renderStaffDash();
  } else {
    err.classList.add('show');
    document.getElementById('login-pwd').value='';
    document.getElementById('login-pwd').focus();
  }
}
function doLogout(){currentRole=null;showPage('page-form');hideAiChatFab();}
function setActiveNav(el){
  el.closest('aside').querySelectorAll('.nav-item').forEach(n=>n.classList.remove('active'));
  el.classList.add('active');
}

// ── ADMIN ─────────────────────────────────────────────
const statusClass={'Pending':'s-pending','In Transit':'s-transit','Delivered':'s-delivered','Cancelled':'s-cancelled'};
function renderAdminDash(){
  const records=getRecords(); const s=getStats(records);
  ['total','pending','transit','delivered','cancelled'].forEach(k=>{const el=document.getElementById('a-stat-'+k);if(el)el.textContent=s[k];});
  renderAdminTable(); populateAdminFilters(records);
}
function populateAdminFilters(records){
  const fd=document.getElementById('a-fdest'), fb=document.getElementById('a-fbranch');
  const cd=fd.value, cb=fb.value;
  fd.innerHTML='<option value="">All Destinations</option>';
  fb.innerHTML='<option value="">All Branches</option>';
  [...new Set(records.map(r=>r.destination))].forEach(d=>{const o=document.createElement('option');o.textContent=o.value=d;fd.appendChild(o);});
  [...new Set(records.map(r=>r.branch))].forEach(b=>{const o=document.createElement('option');o.textContent=o.value=b;fb.appendChild(o);});
  fd.value=cd; fb.value=cb;
}
function renderAdminTable(){
  const records=[...getRecords()].reverse();
  const tbody=document.getElementById('admin-tbody');
  if(!records.length){tbody.innerHTML='<tr><td colspan="9" class="empty-row">📭 No records yet.<br><a href="#" onclick="showPage(\'page-form\')" style="color:var(--primary);font-weight:600">Submit one →</a></td></tr>';return;}
  tbody.innerHTML=records.map(r=>{
    const sc=statusClass[r.status]||'s-pending';
    const sopts=STATUSES.map(s=>`<option${r.status===s?' selected':''}>${s}</option>`).join('');
    const imgCell=r.image?`<td class="td-img"><a href="#" onclick="openLightbox(${r.id})">🖼️ View</a></td>`:`<td class="td-img" style="color:var(--dark-muted);font-size:.7rem">—</td>`;
    return `<tr id="arow-${r.id}" data-s="${r.status}" data-d="${r.destination}" data-b="${r.branch}">
      <td class="td-id">#${r.id}</td><td class="td-kh">${r.branch}</td>
      <td style="color:var(--dark-text);font-size:.79rem">${r.destination}</td>
      <td class="td-mono">${r.tracking_code||'—'}</td>
      <td style="color:var(--dark-text);font-size:.79rem">${r.receiver_tel||'—'}</td>
      ${imgCell}
      <td><select class="status-select ${sc}" onchange="adminUpdateStatus(${r.id},this)">${sopts}</select></td>
      <td class="td-ts">${r.timestamp}</td>
      <td><div class="action-group">
        <button class="act-btn" onclick='openEdit(${JSON.stringify(r).replace(/'/g,"&#39;")})' title="Edit">✏️</button>
        <button class="act-btn del" onclick="adminDelete(${r.id})" title="Delete">🗑</button>
      </div></td></tr>`;
  }).join('');
}
function filterAdminTable(){
  const q=document.getElementById('a-search').value.toLowerCase();
  const fs=document.getElementById('a-fstatus').value;
  const fd=document.getElementById('a-fdest').value;
  const fb=document.getElementById('a-fbranch').value;
  document.querySelectorAll('#admin-tbody tr[id]').forEach(r=>{
    r.style.display=(r.textContent.toLowerCase().includes(q)&&(!fs||r.dataset.s===fs)&&(!fd||r.dataset.d===fd)&&(!fb||r.dataset.b===fb))?'':'none';
  });
}
function adminUpdateStatus(id,sel){
  sel.className='status-select '+(statusClass[sel.value]||'s-pending');
  const records=getRecords(); const r=records.find(r=>r.id===id);
  if(r){r.status=sel.value;setRecords(records);}
  const row=document.getElementById('arow-'+id); if(row) row.dataset.s=sel.value;
  toastRight('✅ Status → '+sel.value); renderAdminDash();
}
function adminDelete(id){
  if(!confirm('Delete record #'+id+'?')) return;
  setRecords(getRecords().filter(r=>r.id!==id)); renderAdminDash(); toastRight('🗑 Deleted #'+id);
}
function clearAllRecords(){
  if(!confirm('Delete ALL records?')) return;
  setRecords([]); renderAdminDash(); toastRight('🗑 Cleared');
}
function exportAdminCSV(){
  const rows=[['ID','Branch','Destination','Tracking','Receiver Tel','HasImage','Status','Time']];
  document.querySelectorAll('#admin-tbody tr[id]').forEach(tr=>{
    if(tr.style.display==='none') return;
    const t=[...tr.querySelectorAll('td')];
    rows.push([t[0],t[1],t[2],t[3],t[4],t[5],t[6],t[7]].map(td=>`"${td.textContent.trim()}"`));
  });
  dlCSV(rows,'admin_records.csv');
}

// ── LIGHTBOX ──────────────────────────────────────────
function openLightbox(id){
  const r=getRecords().find(r=>r.id==id);
  if(!r||!r.image) return;
  document.getElementById('lightbox-img').src=r.image;
  document.getElementById('lightbox').classList.add('open');
}
function closeLightbox(){document.getElementById('lightbox').classList.remove('open');}
document.addEventListener('keydown',e=>{if(e.key==='Escape')closeLightbox();});

// ── EDIT MODAL ─────────────────────────────────────────
function initModal(){
  const eb=document.getElementById('edit-branch'), ed=document.getElementById('edit-dest'), es=document.getElementById('edit-status');
  BRANCHES.forEach(b=>{const o=document.createElement('option');o.textContent=o.value=b;eb.appendChild(o);});
  DESTINATIONS.forEach(d=>{const o=document.createElement('option');o.textContent=o.value=d;ed.appendChild(o);});
  STATUSES.forEach(s=>{const o=document.createElement('option');o.textContent=o.value=s;es.appendChild(o);});
}
function openEdit(r){
  document.getElementById('edit-id').value=r.id;
  document.getElementById('edit-branch').value=r.branch;
  document.getElementById('edit-dest').value=r.destination;
  document.getElementById('edit-tracking').value=r.tracking_code||'';
  document.getElementById('edit-receiver').value=r.receiver_tel||'';
  document.getElementById('edit-status').value=r.status;
  document.getElementById('edit-modal').classList.add('open');
}
function closeModal(){document.getElementById('edit-modal').classList.remove('open');}
document.getElementById('edit-modal').addEventListener('click',e=>{if(e.target===e.currentTarget)closeModal();});
function saveEdit(){
  const id=parseInt(document.getElementById('edit-id').value);
  const records=getRecords(); const idx=records.findIndex(r=>r.id===id);
  if(idx>-1){records[idx]={...records[idx],
    branch:document.getElementById('edit-branch').value,
    destination:document.getElementById('edit-dest').value,
    tracking_code:document.getElementById('edit-tracking').value,
    receiver_tel:document.getElementById('edit-receiver').value,
    status:document.getElementById('edit-status').value,
  };setRecords(records);}
  closeModal(); renderAdminDash(); toastRight('✅ Updated');
}

// ── STAFF ─────────────────────────────────────────────
const ssClass={'Pending':'ss-pending','In Transit':'ss-transit','Delivered':'ss-delivered','Cancelled':'ss-cancelled'};
function renderStaffDash(){
  const records=getRecords(); const s=getStats(records);
  document.getElementById('s-stat-total').textContent=s.total;
  document.getElementById('s-stat-pending').textContent=s.pending;
  document.getElementById('s-stat-transit').textContent=s.transit;
  document.getElementById('s-stat-delivered').textContent=s.delivered;
  document.getElementById('s-stat-cancelled').textContent=s.cancelled;
  renderStaffCards(records);
}
function renderStaffCards(records){
  const grid=document.getElementById('staff-cards');
  const list=[...records].reverse();
  if(!list.length){grid.innerHTML='<div style="grid-column:1/-1;text-align:center;padding:50px;color:var(--text-3)">📭 No records yet.</div>';return;}
  grid.innerHTML=list.map(r=>{
    const sc=ssClass[r.status]||'ss-pending';
    const sopts=STATUSES.map(s=>`<option${r.status===s?' selected':''}>${s}</option>`).join('');
    const chips=[r.tracking_code?`<span class="meta-chip">📦 ${r.tracking_code}</span>`:'',r.receiver_tel?`<span class="meta-chip">📱 ${r.receiver_tel}</span>`:''].join('');
    const imgT=r.image?`<img class="rc-img-thumb" src="${r.image}" onclick="openLightbox(${r.id})">`:'' ;
    return `<div class="record-card" id="scard-${r.id}" data-s="${r.status}" data-t="${r.branch} ${r.destination} ${r.receiver_tel||''} ${r.tracking_code||''}">
      ${imgT}
      <div class="rc-top"><span class="rc-id">#${r.id}</span><span class="rc-ts">${r.timestamp}</span></div>
      <div class="rc-branch">${r.branch}</div>
      <div class="rc-dest">→ ${r.destination}</div>
      <div class="rc-meta">${chips}</div>
      <div class="rc-footer"><select class="staff-status ${sc}" onchange="staffUpdateStatus(${r.id},this)">${sopts}</select></div>
    </div>`;
  }).join('');
}
function filterStaffCards(){
  const q=document.getElementById('s-search').value.toLowerCase();
  const fs=document.getElementById('s-fstatus').value;
  document.querySelectorAll('.record-card').forEach(c=>{c.style.display=(c.dataset.t.toLowerCase().includes(q)&&(!fs||c.dataset.s===fs))?'':'none';});
}
function staffUpdateStatus(id,sel){
  sel.className='staff-status '+(ssClass[sel.value]||'ss-pending');
  const records=getRecords(); const r=records.find(r=>r.id===id);
  if(r){r.status=sel.value;setRecords(records);}
  const c=document.getElementById('scard-'+id); if(c) c.dataset.s=sel.value;
  toastRight('✅ Status → '+sel.value); renderStaffDash();
}
function exportStaffCSV(){
  const rows=[['ID','Branch','Dest','Receiver','Tracking','Status','Time']];
  document.querySelectorAll('.record-card').forEach(c=>{
    if(c.style.display==='none') return;
    rows.push([c.querySelector('.rc-id').textContent,c.querySelector('.rc-branch').textContent,c.querySelector('.rc-dest').textContent,'','',c.querySelector('.staff-status').value,c.querySelector('.rc-ts').textContent].map(v=>`"${String(v).trim()}"`));
  });
  dlCSV(rows,'staff_records.csv');
}

// ── DASHBOARD ─────────────────────────────────────────
function showAdminDashboard(){
  document.getElementById('admin-dash-view').style.display='block';
  document.getElementById('admin-rec-view').style.display='none';
  document.getElementById('admin-return-view').style.display='none';
  renderDashboard();
}
function showAdminRecords(){
  document.getElementById('admin-dash-view').style.display='none';
  document.getElementById('admin-rec-view').style.display='block';
  document.getElementById('admin-return-view').style.display='none';
  renderAdminDash();
}
function animateCount(el,target){
  if(!el) return;
  const start=parseInt(el.textContent)||0, diff=target-start;
  if(diff===0){el.textContent=target;return;}
  const dur=600,step=16,steps=dur/step;let i=0;
  const t=setInterval(()=>{i++;el.textContent=Math.round(start+diff*(i/steps));if(i>=steps){el.textContent=target;clearInterval(t);}},step);
}
function renderDashboard(){
  const records=getRecords(); const s=getStats(records);
  animateCount(document.getElementById('a-stat-total'),s.total);
  animateCount(document.getElementById('a-stat-pending'),s.pending);
  animateCount(document.getElementById('a-stat-transit'),s.transit);
  animateCount(document.getElementById('a-stat-delivered'),s.delivered);
  animateCount(document.getElementById('a-stat-cancelled'),s.cancelled);
  const now=new Date();
  document.getElementById('dash-subtitle').textContent=`Last updated ${now.toLocaleTimeString()} · ${records.length} records total`;
  renderDonut(s); renderBarChart(records); renderDestChart(records); renderRecentActivity(records);
}
function renderDonut(s){
  const total=s.total||1; const circ=2*Math.PI*60;
  const slices=[{id:'d-pending',val:s.pending,dl:'dl-pending'},{id:'d-transit',val:s.transit,dl:'dl-transit'},{id:'d-delivered',val:s.delivered,dl:'dl-delivered'},{id:'d-cancelled',val:s.cancelled,dl:'dl-cancelled'}];
  let offset=0;
  slices.forEach(sl=>{
    const pct=sl.val/total, dash=circ*pct;
    const el=document.getElementById(sl.id); if(!el) return;
    el.setAttribute('stroke-dasharray',`${dash} ${circ-dash}`);
    el.setAttribute('stroke-dashoffset',circ-offset);
    offset+=dash;
    const dlv=document.getElementById(sl.dl); if(dlv) dlv.textContent=sl.val;
  });
  const tot=document.getElementById('donut-total'); if(tot) tot.textContent=s.total;
}
function renderBarChart(records){
  const wrap=document.getElementById('bar-chart-wrap'); if(!wrap) return;
  const counts={};
  records.forEach(r=>{counts[r.branch]=(counts[r.branch]||0)+1;});
  const sorted=Object.entries(counts).sort((a,b)=>b[1]-a[1]).slice(0,6);
  const max=sorted[0]?.[1]||1;
  wrap.innerHTML=sorted.length?sorted.map(([name,cnt])=>`<div class="bar-row"><div class="bar-name" title="${name}">${name}</div><div class="bar-track"><div class="bar-fill" style="width:${(cnt/max*100).toFixed(1)}%"></div></div><div class="bar-count">${cnt}</div></div>`).join(''):'<div style="color:#2A3A56;font-size:.75rem;padding:12px">No data yet</div>';
}
function renderDestChart(records){
  const wrap=document.getElementById('dest-chart-wrap'); if(!wrap) return;
  const counts={};
  records.forEach(r=>{counts[r.destination]=(counts[r.destination]||0)+1;});
  const sorted=Object.entries(counts).sort((a,b)=>b[1]-a[1]).slice(0,5);
  const max=sorted[0]?.[1]||1;
  wrap.innerHTML=sorted.length?sorted.map(([name,cnt])=>`<div class="bar-row"><div class="bar-name" title="${name}">${name}</div><div class="bar-track"><div class="bar-fill dest" style="width:${(cnt/max*100).toFixed(1)}%"></div></div><div class="bar-count">${cnt}</div></div>`).join(''):'<div style="color:#2A3A56;font-size:.75rem;padding:12px">No data yet</div>';
}
function renderRecentActivity(records){
  const wrap=document.getElementById('recent-activity'); if(!wrap) return;
  const sColor={'Pending':'#F59E0B','In Transit':'#3B82F6','Delivered':'#10B981','Cancelled':'#EF4444'};
  const sBg={'Pending':'rgba(245,158,11,.1)','In Transit':'rgba(59,130,246,.1)','Delivered':'rgba(16,185,129,.1)','Cancelled':'rgba(239,68,68,.1)'};
  const recent=[...records].reverse().slice(0,10);
  if(!recent.length){wrap.innerHTML='<div style="color:#2A3A56;font-size:.75rem;padding:16px;text-align:center">No records yet</div>';return;}
  wrap.innerHTML=recent.map(r=>`<div class="activity-item">
    <div class="act-dot" style="background:${sColor[r.status]||'#3E4D6A'};box-shadow:0 0 6px ${sColor[r.status]||'#3E4D6A'}66;width:10px;height:10px;border-radius:50%;flex-shrink:0"></div>
    <div class="act-info"><div class="act-title">#${r.id} — <span>${r.branch}</span> → ${r.destination}</div><div class="act-meta">${r.receiver_tel||'—'} · ${r.timestamp}</div></div>
    <div class="act-status" style="background:${sBg[r.status]};color:${sColor[r.status]};font-size:.62rem;font-weight:700;padding:4px 11px;border-radius:20px;flex-shrink:0">${r.status}</div>
  </div>`).join('');
}

// ── RETURN BACK ────────────────────────────────────────
function getReturns(){try{return JSON.parse(localStorage.getItem('bt_returns')||'[]');}catch{return[];}}
function setReturns(r){localStorage.setItem('bt_returns',JSON.stringify(r));}
function nextRetId(arr){return arr.length?Math.max(...arr.map(r=>r.id))+1:1;}

const RET_STATUS_CLASS={'Pending':'rs-pending','Processing':'rs-processing','Completed':'rs-completed','Rejected':'rs-rejected'};

function showAdminReturn(){
  document.getElementById('admin-dash-view').style.display='none';
  document.getElementById('admin-rec-view').style.display='none';
  document.getElementById('admin-return-view').style.display='block';
  renderReturnPage();
}
function renderReturnPage(){
  const arr=getReturns();
  const stats={total:arr.length,pending:0,processing:0,completed:0,rejected:0};
  arr.forEach(r=>{if(r.status==='Pending')stats.pending++;else if(r.status==='Processing')stats.processing++;else if(r.status==='Completed')stats.completed++;else if(r.status==='Rejected')stats.rejected++;});
  document.getElementById('rt-total').textContent=stats.total;
  document.getElementById('rt-pending').textContent=stats.pending;
  document.getElementById('rt-processing').textContent=stats.processing;
  document.getElementById('rt-completed').textContent=stats.completed;
  document.getElementById('rt-rejected').textContent=stats.rejected;
  renderReturnTable(arr);
}
function renderReturnTable(arr){
  const tbody=document.getElementById('return-tbody');
  const list=[...arr].reverse();
  if(!list.length){tbody.innerHTML='<tr><td colspan="9" class="empty-row">📭 No return records yet.<br><a href="#" onclick="openReturnModal()" style="color:#F59E0B;font-weight:600">Create one →</a></td></tr>';return;}
  tbody.innerHTML=list.map(r=>{
    const sc=RET_STATUS_CLASS[r.status]||'rs-pending';
    const sopts=['Pending','Processing','Completed','Rejected'].map(s=>`<option${r.status===s?' selected':''}>${s}</option>`).join('');
    return `<tr id="rrow-${r.id}" data-s="${r.status}" data-t="${r.branch||''} ${r.returnTo||''} ${r.reason||''}">
      <td class="td-id">#${r.id}</td><td class="td-mono">RET-${String(r.id).padStart(4,'0')}</td>
      <td class="td-kh">${r.branch||'—'}</td><td style="color:#C8D6F0;font-size:.79rem">${r.returnTo||'—'}</td>
      <td style="color:#5A6A88;font-size:.75rem">${r.reason||'—'}</td>
      <td style="color:#C8D6F0;font-size:.79rem">${r.tel||'—'}</td>
      <td><select class="ret-status-select ${sc}" onchange="updateReturnStatus(${r.id},this)">${sopts}</select></td>
      <td class="td-ts">${r.timestamp}</td>
      <td><div class="action-group">
        <button class="act-btn" onclick="editReturn(${r.id})" title="Edit">✏️</button>
        <button class="act-btn del" onclick="deleteReturn(${r.id})" title="Delete">🗑</button>
      </div></td></tr>`;
  }).join('');
}
function filterReturnTable(){
  const q=document.getElementById('rt-search').value.toLowerCase();
  const fs=document.getElementById('rt-fstatus').value;
  document.querySelectorAll('#return-tbody tr[id]').forEach(r=>{r.style.display=(r.dataset.t.toLowerCase().includes(q)&&(!fs||r.dataset.s===fs))?'':'none';});
}
function openReturnModal(prefill){
  initReturnModal();
  const fields={id:'',branch:'',dest:'',reason:'',tel:'',note:'',status:'Pending'};
  if(prefill){Object.assign(fields,{id:prefill.id,branch:prefill.branch||'',dest:prefill.returnTo||'',reason:prefill.reason||'',tel:prefill.tel||'',note:prefill.note||'',status:prefill.status||'Pending'});}
  document.getElementById('ret-edit-id').value=fields.id;
  document.getElementById('ret-branch').value=fields.branch;
  document.getElementById('ret-dest').value=fields.dest;
  document.getElementById('ret-reason').value=fields.reason;
  document.getElementById('ret-tel').value=fields.tel;
  document.getElementById('ret-note').value=fields.note;
  document.getElementById('ret-status').value=fields.status;
  document.getElementById('return-modal').classList.add('open');
}
function initReturnModal(){
  const rb=document.getElementById('ret-branch'), rd=document.getElementById('ret-dest');
  if(rb.children.length<2) BRANCHES.forEach(b=>{const o=document.createElement('option');o.textContent=o.value=b;rb.appendChild(o);});
  if(rd.children.length<2) DESTINATIONS.forEach(d=>{const o=document.createElement('option');o.textContent=o.value=d;rd.appendChild(o);});
}
function closeReturnModal(){document.getElementById('return-modal').classList.remove('open');}
document.getElementById('return-modal').addEventListener('click',e=>{if(e.target===e.currentTarget)closeReturnModal();});
function saveReturn(){
  const branch=document.getElementById('ret-branch').value;
  const returnTo=document.getElementById('ret-dest').value;
  const reason=document.getElementById('ret-reason').value;
  const tel=document.getElementById('ret-tel').value.trim();
  const note=document.getElementById('ret-note').value.trim();
  const status=document.getElementById('ret-status').value;
  const editId=document.getElementById('ret-edit-id').value;
  if(!branch){toastCenter('⚠️ សូមជ្រើសសាខា!');return;}
  if(!returnTo){toastCenter('⚠️ សូមជ្រើសទីតាំងត្រឡប់!');return;}
  if(!reason){toastCenter('⚠️ សូមជ្រើសមូលហេតុ!');return;}
  const arr=getReturns();
  if(editId){
    const idx=arr.findIndex(r=>r.id===parseInt(editId));
    if(idx>-1) arr[idx]={...arr[idx],branch,returnTo,reason,tel,note,status};
    toastRight('✅ Updated Return #'+editId);
  } else {
    arr.push({id:nextRetId(arr),branch,returnTo,reason,tel,note,status,timestamp:new Date().toLocaleString()});
    toastRight('↩ Return record saved!');
    sendTelegramReturn(arr[arr.length-1]);
  }
  setReturns(arr); closeReturnModal(); renderReturnPage();
}
function editReturn(id){const r=getReturns().find(r=>r.id===id);if(r)openReturnModal(r);}
function deleteReturn(id){
  if(!confirm('Delete Return #'+id+'?')) return;
  setReturns(getReturns().filter(r=>r.id!==id)); renderReturnPage(); toastRight('🗑 Deleted Return #'+id);
}
function updateReturnStatus(id,sel){
  sel.className='ret-status-select '+(RET_STATUS_CLASS[sel.value]||'rs-pending');
  const arr=getReturns(); const r=arr.find(r=>r.id===id);
  if(r){r.status=sel.value;setReturns(arr);}
  const row=document.getElementById('rrow-'+id); if(row) row.dataset.s=sel.value;
  toastRight('✅ Return status → '+sel.value); renderReturnPage();
}

// ── UTILS ─────────────────────────────────────────────
function dlCSV(rows,filename){
  const a=document.createElement('a');
  a.href=URL.createObjectURL(new Blob([rows.map(r=>r.join(',')).join('\n')],{type:'text/csv'}));
  a.download=filename; a.click();
}
function toastCenter(msg){
  const t=document.getElementById('toast-center');
  document.getElementById('toast-center-msg').textContent=msg;
  t.classList.add('show'); setTimeout(()=>t.classList.remove('show'),3200);
}
function toastRight(msg){
  const t=document.getElementById('toast-right');
  document.getElementById('toast-right-msg').textContent=msg;
  t.classList.add('show'); setTimeout(()=>t.classList.remove('show'),3000);
}


// ── AI SUPPORT CHAT ──────────────────────────────────
let chatHistory = [];
let chatIsOpen = false;

function toggleAiChat(){
  chatIsOpen = !chatIsOpen;
  const panel = document.getElementById('ai-chat-panel');
  const fab = document.getElementById('ai-chat-fab');
  if(chatIsOpen){
    panel.classList.add('open');
    fab.classList.add('open');
    fab.textContent = '✕';
    document.getElementById('chat-input').focus();
  } else {
    panel.classList.remove('open');
    fab.classList.remove('open');
    fab.textContent = '🤖';
  }
}

function showAiChatFab(){
  document.getElementById('ai-chat-fab').style.display = 'flex';
}
function hideAiChatFab(){
  const fab = document.getElementById('ai-chat-fab');
  fab.style.display = 'none';
  const panel = document.getElementById('ai-chat-panel');
  panel.classList.remove('open');
  chatIsOpen = false;
}

function buildDataContext(){
  const records = getRecords();
  const returns = getReturns();
  const stats = getStats(records);
  const branchCount = {};
  records.forEach(r=>{ branchCount[r.branch]=(branchCount[r.branch]||0)+1; });
  const topBranches = Object.entries(branchCount).sort((a,b)=>b[1]-a[1]).slice(0,5);
  const destCount = {};
  records.forEach(r=>{ destCount[r.destination]=(destCount[r.destination]||0)+1; });
  const topDests = Object.entries(destCount).sort((a,b)=>b[1]-a[1]).slice(0,5);
  const deliveryRate = stats.total>0 ? ((stats.delivered/stats.total)*100).toFixed(1) : 0;
  return `You are an AI assistant for BranchTrack, a logistics management system used in Cambodia. Answer in the same language the user asks (Khmer or English). Be concise and helpful. Here is the current system data:

SHIPMENT STATS:
- Total records: ${stats.total}
- Pending: ${stats.pending}
- In Transit: ${stats.transit}
- Delivered: ${stats.delivered}
- Cancelled: ${stats.cancelled}
- Delivery rate: ${deliveryRate}%

TOP BRANCHES (by shipment count):
${topBranches.map(([b,c])=>`- ${b}: ${c} shipments`).join('\n')||'- No data yet'}

TOP DESTINATIONS:
${topDests.map(([d,c])=>`- ${d}: ${c} shipments`).join('\n')||'- No data yet'}

RETURN RECORDS:
- Total returns: ${returns.length}
- Pending returns: ${returns.filter(r=>r.status==='Pending').length}
- Completed returns: ${returns.filter(r=>r.status==='Completed').length}

RECENT 5 RECORDS:
${[...records].reverse().slice(0,5).map(r=>`- #${r.id} | ${r.branch} -> ${r.destination} | ${r.status} | ${r.timestamp}`).join('\n')||'- No records yet'}

Answer the admin question based on this data. Be specific with numbers. If asked for advice, give actionable logistics recommendations.`;
}

function nowTime(){
  return new Date().toLocaleTimeString('en-US',{hour:'2-digit',minute:'2-digit'});
}

function appendMsg(role, text){
  const msgs = document.getElementById('chat-messages');
  const div = document.createElement('div');
  div.className = 'chat-msg ' + role;
  div.innerHTML = '<div class="chat-bubble">' + text.replace(/\n/g,'<br>') + '</div><div class="chat-msg-time">' + nowTime() + '</div>';
  msgs.appendChild(div);
  msgs.scrollTop = msgs.scrollHeight;
}

function showTyping(){
  const msgs = document.getElementById('chat-messages');
  const div = document.createElement('div');
  div.id = 'chat-typing-indicator';
  div.className = 'chat-msg ai';
  div.innerHTML = '<div class="chat-typing"><div class="typing-dot"></div><div class="typing-dot"></div><div class="typing-dot"></div></div>';
  msgs.appendChild(div);
  msgs.scrollTop = msgs.scrollHeight;
}

function removeTyping(){
  const el = document.getElementById('chat-typing-indicator');
  if(el) el.remove();
}

function setSendDisabled(v){
  document.getElementById('chat-send-btn').disabled = v;
  document.getElementById('chat-input').disabled = v;
}

async function sendChatMessage(){
  const input = document.getElementById('chat-input');
  const text = input.value.trim();
  if(!text) return;

  const apiKey = localStorage.getItem('bt_apikey')||'';
  if(!apiKey || !apiKey.startsWith('sk-')){
    appendMsg('ai','⚠️ សូមបញ្ចូល Anthropic API Key នៅក្នុង topbar ដើម្បីប្រើ AI Chat!\n\nPlease enter your Anthropic API Key in the topbar first.');
    return;
  }

  document.getElementById('chat-suggestions').style.display = 'none';

  appendMsg('user', text);
  chatHistory.push({role:'user', content: text});
  input.value = '';
  input.style.height = 'auto';
  setSendDisabled(true);
  showTyping();

  try {
    const systemPrompt = buildDataContext();
    const resp = await fetch('https://api.anthropic.com/v1/messages',{
      method:'POST',
      headers:{
        'Content-Type':'application/json',
        'x-api-key': apiKey,
        'anthropic-version':'2023-06-01',
        'anthropic-dangerous-direct-browser-access':'true'
      },
      body: JSON.stringify({
        model:'claude-sonnet-4-20250514',
        max_tokens:600,
        system: systemPrompt,
        messages: chatHistory
      })
    });
    const data = await resp.json();
    removeTyping();
    if(data.content && data.content[0]){
      const reply = data.content[0].text;
      chatHistory.push({role:'assistant', content: reply});
      if(chatHistory.length > 20) chatHistory = chatHistory.slice(-20);
      appendMsg('ai', reply);
    } else if(data.error){
      appendMsg('ai','⚠️ Error: '+data.error.message);
    }
  } catch(e){
    removeTyping();
    appendMsg('ai','⚠️ មានបញ្ហាក្នុងការភ្ជាប់ AI។ សូមព្យាយាមម្តងទៀត!\n\nConnection error: '+e.message);
  }
  setSendDisabled(false);
  document.getElementById('chat-input').focus();
}

function askSuggestion(btn){
  const txt = btn.textContent.replace(/^[\u{1F300}-\u{1FFFF}\u{2600}-\u{26FF}]\s*/u,'').trim();
  document.getElementById('chat-input').value = txt;
  sendChatMessage();
}

function chatKeydown(e){
  if(e.key==='Enter' && !e.shiftKey){ e.preventDefault(); sendChatMessage(); }
}

function autoResizeChat(el){
  el.style.height = 'auto';
  el.style.height = Math.min(el.scrollHeight, 100)+'px';
}


// ── INIT ──────────────────────────────────────────────
function initForm(){
  const ds=document.getElementById('f-dest');
  DESTINATIONS.forEach(d=>{const o=document.createElement('option');o.value=o.textContent=d;ds.appendChild(o);});
  setTimeout(renderPhonePresets,0);
}
initForm();
initModal();
loadApiKey();
</script>
</body>
</html>
