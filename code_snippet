/**
 * ============================================================
 * ATHENA CRM — JOB BOARD / CAREERS SHORTCODE
 * ============================================================
 * HOW TO INSTALL (No code knowledge needed):
 * 1. Install "Code Snippets" plugin from WordPress dashboard
 *    -> Plugins -> Add New -> Search "Code Snippets" -> Install & Activate
 * 2. Go to Snippets -> Add New
 * 3. Give it a title: "Athena Careers Page"
 * 4. Paste ALL the code below into the code box
 * 5. REPLACE the two values marked with <-- YOUR VALUE HERE
 * 6. Click "Save Changes and Activate"
 * 7. Create a WordPress page and add this shortcode: [athena_careers]
 * ============================================================
 */

// ============================================================
//  CONFIGURATION - EDIT THESE TWO VALUES ONLY
// ============================================================
define('ATHENA_API_KEY', 'c1cf3e67-b774-509e-9e69-090b4afe4ea6'); // <-- YOUR API KEY HERE
define('ATHENA_TENANT',  'athena-crm');                           // <-- YOUR TENANT/ORG HANDLE HERE
// ============================================================

add_shortcode('athena_careers', 'athena_render_careers_page');

function athena_render_careers_page() {
    ob_start();
    ?>


<!-- ============ B. JOBS ============ -->
<section class="jobs-section">
  <div class="container">
    <div class="jobs-header">
      <h2 class="sub-title">CAREERS</h2>
      <h2 class="title">All Opportunities</h2>
      <p class="result-count" id="result-count" style="display:none"></p>
    </div>

    <div id="jobs-root">
      <div class="state-box" id="loading-state">
        <svg class="spinner" viewBox="0 0 50 50"><circle cx="25" cy="25" r="20" fill="none" stroke-width="5" stroke-dasharray="80 50"/></svg>
        <span>Loading jobs...</span>
      </div>
    </div>

    <div class="pagination" id="pagination" style="display:none"></div>
  </div>
</section>

<!-- ============ DETAILS MODAL ============ -->
<div class="overlay" id="details-overlay">
  <div class="modal modal-details">
    <div class="accent-bar"></div>
    <div class="modal-head">
      <div class="modal-icon-sq">
        <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="7" width="20" height="14" rx="2"/><path d="M16 21V5a2 2 0 0 0-2-2h-4a2 2 0 0 0-2 2v16"/></svg>
      </div>
      <div class="modal-head-text">
        <h2 id="d-title"></h2>
        <p class="addr" id="d-addr"></p>
      </div>
      <button class="modal-close" data-close="details" aria-label="Close">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></svg>
      </button>
    </div>
    <div class="modal-body" id="d-body"></div>
    <div class="modal-foot">
      <button class="btn-outline" data-close="details">Close</button>
      <button class="btn-navy" id="d-apply-btn">Apply Now</button>
    </div>
  </div>
</div>

<!-- ============ APPLY MODAL ============ -->
<div class="overlay" id="apply-overlay">
  <div class="modal modal-apply">
    <div class="accent-bar"></div>

    <div class="apply-head">
      <span class="sub-title">Apply Now</span>
      <h2 id="a-title"></h2>
      <p class="company" id="a-company"></p>
      <button class="modal-close" data-close="apply" aria-label="Close">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></svg>
      </button>
    </div>

    <div class="apply-body" id="a-form-wrap">
      <div class="err-banner" id="a-error">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="12"/><line x1="12" y1="16" x2="12.01" y2="16"/></svg>
        <span id="a-error-text"></span>
      </div>

      <!-- Personal -->
      <fieldset class="fieldset">
        <div class="legend">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>
          Personal Information
        </div>
        <div class="grid-2">
          <div class="field"><label>First Name <span class="req">*</span></label><input type="text" id="f-fname" placeholder="John"></div>
          <div class="field"><label>Last Name</label><input type="text" id="f-lname" placeholder="Doe"></div>
          <div class="field"><label>Email <span class="req">*</span></label><input type="email" id="f-email" placeholder="john@example.com"></div>
          <div class="field"><label>Phone</label><input type="tel" id="f-phone" placeholder="+1234567890"></div>
        </div>
      </fieldset>

      <!-- Professional -->
      <fieldset class="fieldset">
        <div class="legend">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="7" width="20" height="14" rx="2"/><path d="M16 21V5a2 2 0 0 0-2-2h-4a2 2 0 0 0-2 2v16"/></svg>
          Professional Details
        </div>
        <div class="grid-2">
          <div class="field"><label>Current Job Title</label><input type="text" id="f-jobtitle" placeholder="Software Engineer"></div>
          <div class="field"><label>Current Company</label><input type="text" id="f-company" placeholder="Acme Inc."></div>
        </div>
        <div class="field full" style="margin-top:1rem"><label>Professional Summary</label><textarea id="f-summary" rows="3" placeholder="Brief bio or summary…"></textarea></div>
        <div class="grid-2" style="margin-top:1rem">
          <div class="field"><label>Key Skills <span class="hint">(Comma-separated)</span></label><input type="text" id="f-skills" placeholder="JavaScript, React, Node"></div>
          <div class="field"><label>Industries <span class="hint">(Comma-separated)</span></label><input type="text" id="f-industries" placeholder="SaaS, Fintech"></div>
        </div>
      </fieldset>

      <!-- Resume -->
      <fieldset class="fieldset">
        <div class="legend">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/></svg>
          Resume
        </div>
        <div class="file-drop" id="file-drop">
          <svg id="fd-icon-upload" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="17 8 12 3 7 8"/><line x1="12" y1="3" x2="12" y2="15"/></svg>
          <div class="fd-main" id="fd-main">Drag &amp; drop your resume or browse</div>
          <div class="fd-sub" id="fd-sub">PDF, DOC, DOCX, TXT — Max 10MB</div>
          <input type="file" id="f-resume" accept=".pdf,.doc,.docx,.txt,.jpeg,.jpg,.png,.gif,.webp">
        </div>
      </fieldset>

      <!-- Preferences -->
      <fieldset class="fieldset">
        <div class="legend">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"/><polyline points="22 4 12 14.01 9 11.01"/></svg>
          Preferences
        </div>
        <div class="pref-grid">
          <label class="pref-card" id="pref-relocate"><input type="checkbox" id="f-relocate"> Willing to relocate</label>
          <label class="pref-card" id="pref-immediate"><input type="checkbox" id="f-immediate"> Available immediately</label>
        </div>
      </fieldset>
    </div>

    <!-- success -->
    <div class="success-state" id="a-success">
      <div class="success-check">
        <svg width="40" height="40" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"/></svg>
      </div>
      <h2>Application Submitted!</h2>
      <p id="a-success-msg"></p>
      <button class="btn-navy" data-close="apply" style="margin-top:.5rem">Close</button>
    </div>

    <div class="modal-foot" id="a-foot">
      <button class="btn-outline" data-close="apply">Cancel</button>
      <button class="btn-navy" id="a-submit">Submit Application</button>
    </div>
  </div>
</div>

    <style>
/* ============================================================
   DESIGN TOKENS  —  #00aeef (cyan)  /  #1c3f95 (navy)  /  #fff
   ============================================================ */
:root{
  --rlh-purpal:#00aeef;          /* accent — cyan */
  --rlh-light-purpal:#e6f6fe;    /* light tint of cyan */
  --rlh-light-nave-blue:#16306f; /* darker navy (hover) */
  --rlh-nave-blue:#1c3f95;       /* primary navy text/buttons */
  --container:1240px;
}

*{box-sizing:border-box;margin:0;padding:0;}
html{scroll-behavior:smooth;}
body{
  font-family:'Assistant',system-ui,-apple-system,'Segoe UI',sans-serif;
  color:var(--rlh-nave-blue);
  background:#fff;
  line-height:1.5;
}
img{display:block;max-width:100%;}
button{font-family:inherit;cursor:pointer;}

.container{
  width:100%;
  max-width:var(--container);
  margin:0 auto;
  padding-left:2rem;
  padding-right:2rem;
}

.sub-title{
  text-transform:uppercase;
  letter-spacing:.3em;
  color:var(--rlh-purpal);
  font-weight:600;
  font-size:1rem;
}

/* ============================================================
   A. HERO
   ============================================================ */
.hero{
  position:relative;
  height:500px;
  display:flex;
  align-items:center;
  justify-content:center;
  overflow:hidden;
  background:var(--rlh-nave-blue);
}
.hero-bg{
  position:absolute;
  inset:0;
  background-image:url('https://picsum.photos/seed/careershero/1600/800');
  background-size:cover;
  background-position:center;
  filter:brightness(.45);
}
.hero-box{
  position:relative;
  z-index:2;
  background:var(--rlh-nave-blue);
  padding:1.5rem 2.5rem;
  border-radius:.75rem;
  text-align:center;
}
.hero-box h1{
  font-size:2rem;
  text-transform:uppercase;
  letter-spacing:.3em;
  color:var(--rlh-purpal);
  font-weight:700;
}
@media(min-width:768px){ .hero-box h1{font-size:3rem;} }
@media(min-width:1280px){ .hero-box h1{font-size:60px;} }
@media(max-width:767px){
  .hero-bg{display:none;}
  .hero{background:var(--rlh-nave-blue);}
}

/* ============================================================
   B. JOBS SECTION
   ============================================================ */
.jobs-section{
  padding-top:6rem;
  padding-bottom:5rem;
  background:#fff;
  min-height:100vh;
}
.jobs-header{margin-bottom:3rem;}
.jobs-header .sub-title{margin-bottom:.75rem;}
.jobs-header h2.title{
  font-weight:800;
  font-size:2.25rem;
  color:var(--rlh-nave-blue);
  line-height:1.1;
}
@media(min-width:984px){ .jobs-header h2.title{font-size:3.75rem;} }
.result-count{
  margin-top:1rem;
  color:rgba(28,63,149,.55);
  font-weight:500;
  font-size:1rem;
}

/* loading + empty */
.state-box{
  display:flex;
  flex-direction:column;
  align-items:center;
  justify-content:center;
  gap:1rem;
  height:16rem;
  color:rgba(28,63,149,.55);
  font-weight:500;
}
.spinner{
  width:42px;height:42px;
  animation:rot 1s linear infinite;
}
.spinner circle{
  stroke:var(--rlh-purpal);
  stroke-linecap:round;
}
@keyframes rot{to{transform:rotate(360deg);}}
.error-box{
  background:#fef2f2;border:1px solid #fecaca;color:#991b1b;
  padding:1rem 1.25rem;border-radius:.5rem;font-size:.95rem;
}

/* ============================================================
   3. JOB LIST (row layout — matches screenshot)
   ============================================================ */
.jobs-list{
  display:flex;
  flex-direction:column;
}
.job-row{
  display:flex;
  align-items:center;
  gap:1.5rem;
  padding:1.75rem 0;
  border-bottom:1px solid #e9ecf2;
  cursor:pointer;
  transition:background .15s;
}
.job-row:first-child{border-top:1px solid #e9ecf2;}
.job-row:hover{background:#fafbfd;}

/* left: title + location (flexible, takes remaining space) */
.job-row-main{flex:1 1 auto;min-width:0;}
.job-row-title{
  font-size:1.6rem;
  font-weight:700;
  color:var(--rlh-nave-blue);
  line-height:1.2;
  margin-bottom:.25rem;
}
.job-row-loc{
  color:#8b93a7;
  font-weight:400;
  font-size:1.05rem;
}

/* middle: labeled columns */
.job-row-cols{
  display:flex;
  gap:2.5rem;
  flex:0 0 auto;
}
.job-col{min-width:90px;}
.job-col .col-label{
  font-size:.9rem;
  color:#9aa1b2;
  font-weight:400;
  margin-bottom:.2rem;
}
.job-col .col-value{
  font-size:1rem;
  font-weight:600;
  color:var(--rlh-nave-blue);
}

/* right: apply pill button */
.job-row-action{flex:0 0 auto;}
.btn-apply{
  background:var(--rlh-nave-blue);
  color:#fff;
  border:none;
  padding:.85rem 2.4rem;
  border-radius:999px;
  font-size:.95rem;
  font-weight:700;
  letter-spacing:.02em;
  transition:background .2s,transform .15s;
}
.btn-apply:hover{background:var(--rlh-purpal);transform:translateY(-1px);}

/* responsive: stack the row on small screens */
@media(max-width:880px){
  .job-row{
    flex-wrap:wrap;
    gap:1rem;
    align-items:flex-start;
  }
  .job-row-main{flex:1 1 100%;}
  .job-row-cols{gap:1.75rem;flex:1 1 auto;}
  .job-row-action{flex:0 0 auto;margin-left:auto;}
}
@media(max-width:520px){
  .job-row-title{font-size:1.3rem;}
  .job-row-cols{gap:1.25rem;}
  .job-row-action{flex:1 1 100%;}
  .btn-apply{width:100%;}
}

/* ============================================================
   PAGINATION
   ============================================================ */
.pagination{
  display:flex;
  align-items:center;
  justify-content:center;
  gap:.5rem;
  margin-top:3rem;
  flex-wrap:wrap;
}
.page-btn{
  min-width:40px;height:40px;
  border:1.5px solid #e9ecf2;
  border-radius:.5rem;
  background:#fff;
  color:var(--rlh-nave-blue);
  font-weight:600;font-size:.95rem;
  display:flex;align-items:center;justify-content:center;
  padding:0 .75rem;
  transition:all .15s;
}
.page-btn:hover:not(:disabled):not(.active){background:var(--rlh-purpal);color:#fff;border-color:var(--rlh-purpal);}
.page-btn.active{background:var(--rlh-nave-blue);color:#fff;border-color:var(--rlh-nave-blue);}
.page-btn:disabled{opacity:.4;cursor:not-allowed;}
.page-ellipsis{
  min-width:40px;height:40px;
  display:flex;align-items:center;justify-content:center;
  color:rgba(28,63,149,.5);
}

/* ============================================================
   MODALS (shared)
   ============================================================ */
.overlay{
  position:fixed;inset:0;
  background:rgba(28,63,149,.55);
  backdrop-filter:blur(4px);
  -webkit-backdrop-filter:blur(4px);
  z-index:9999;
  display:none;
  justify-content:center;
  align-items:flex-start;
  padding:2rem 1rem;
  overflow-y:auto;
  animation:fadeIn .2s ease-out;
}
.overlay.open{display:flex;}
.modal{
  background:#fff;
  border-radius:.5rem;
  width:100%;
  display:flex;
  flex-direction:column;
  box-shadow:0 24px 60px rgba(28,63,149,.35);
  animation:slideUp .3s ease-out;
  overflow:hidden;
  margin:auto 0;
}
.modal-details{max-width:48rem;max-height:85vh;}
.modal-apply{max-width:42rem;max-height:700px;}
.accent-bar{
  height:6px;
  background:linear-gradient(to right,var(--rlh-purpal),var(--rlh-nave-blue));
  flex-shrink:0;
}
@keyframes fadeIn{from{opacity:0}to{opacity:1}}
@keyframes slideUp{from{opacity:0;transform:translateY(20px) scale(.98)}to{opacity:1;transform:translateY(0) scale(1)}}

/* details modal header */
.modal-head{
  display:flex;
  align-items:flex-start;
  gap:1rem;
  padding:1.75rem 1.75rem 1.25rem;
  flex-shrink:0;
}
.modal-icon-sq{
  flex-shrink:0;
  width:48px;height:48px;
  background:var(--rlh-light-purpal);
  border-radius:.75rem;
  display:flex;align-items:center;justify-content:center;
  color:var(--rlh-purpal);
}
.modal-head-text{flex:1;min-width:0;}
.modal-head-text h2{
  font-size:1.5rem;font-weight:700;color:var(--rlh-nave-blue);line-height:1.2;
}
.modal-head-text .addr{color:var(--rlh-purpal);font-weight:500;margin-top:.25rem;}
.modal-close{
  flex-shrink:0;
  width:36px;height:36px;border-radius:50%;
  border:none;background:transparent;
  display:flex;align-items:center;justify-content:center;
  color:var(--rlh-nave-blue);
  transition:background .2s;
}
.modal-close:hover{background:var(--rlh-light-purpal);}

.modal-body{
  padding:0 1.75rem 1.5rem;
  overflow-y:auto;
  flex:1;
}

/* key details grid */
.key-grid{
  display:grid;
  grid-template-columns:repeat(2,1fr);
  gap:.75rem;
  margin-bottom:1.75rem;
}
@media(min-width:600px){ .key-grid{grid-template-columns:repeat(4,1fr);} }
.key-card{
  background:var(--rlh-light-purpal);
  border-radius:.5rem;
  padding:1rem .5rem;
  text-align:center;
  display:flex;flex-direction:column;align-items:center;gap:.4rem;
}
.key-card svg{color:var(--rlh-purpal);}
.key-card .lbl{
  text-transform:uppercase;letter-spacing:.1em;
  font-size:.7rem;font-weight:600;color:rgba(28,63,149,.55);
}
.key-card .val{font-weight:700;font-size:.9rem;color:var(--rlh-nave-blue);}

.section-h{
  font-size:1.15rem;font-weight:700;color:var(--rlh-nave-blue);
  margin:1.5rem 0 .75rem;
}
.rich-text{color:rgba(28,63,149,.8);font-size:.95rem;line-height:1.7;}
.rich-text h1,.rich-text h2,.rich-text h3{color:var(--rlh-nave-blue);font-weight:700;margin:.75rem 0 .4rem;}
.rich-text p{color:rgba(28,63,149,.8);margin:.5rem 0;}
.rich-text ul,.rich-text ol{margin:.5rem 0 .5rem 1.5rem;}
.rich-text li{margin:.25rem 0;}
.rich-text a{color:var(--rlh-purpal);text-decoration:underline;}

.pill-wrap{display:flex;flex-wrap:wrap;gap:.5rem;}
.pill{
  padding:.35rem .85rem;border-radius:999px;font-size:.8rem;font-weight:600;
}
.pill-skill{background:rgba(28,63,149,.08);color:var(--rlh-nave-blue);}
.pill-industry{background:var(--rlh-light-purpal);color:var(--rlh-nave-blue);}

.benefits-list{list-style:none;margin:0;}
.benefits-list li{
  position:relative;padding-left:1.25rem;margin:.4rem 0;color:rgba(28,63,149,.8);font-size:.95rem;
}
.benefits-list li::before{
  content:'';position:absolute;left:0;top:.55em;
  width:7px;height:7px;border-radius:50%;background:var(--rlh-purpal);
}

/* details footer */
.modal-foot{
  display:flex;
  justify-content:flex-end;
  gap:.75rem;
  padding:1rem 1.75rem;
  background:#f6f8fc;
  border-top:1px solid #e9ecf2;
  flex-shrink:0;
}
.btn-outline{
  background:#fff;border:1.5px solid #cdd5e5;color:var(--rlh-nave-blue);
  padding:.7rem 1.5rem;border-radius:.5rem;font-weight:600;transition:background .2s;
}
.btn-outline:hover{background:#eef2f9;}
.btn-navy{
  background:var(--rlh-nave-blue);color:#fff;border:none;
  padding:.7rem 1.75rem;border-radius:.5rem;font-weight:700;transition:background .2s;
}
.btn-navy:hover{background:var(--rlh-purpal);}
.btn-navy:disabled{opacity:.6;cursor:not-allowed;}

/* ============================================================
   5. APPLY MODAL FORM
   ============================================================ */
.apply-head{padding:1.75rem 1.75rem 0;flex-shrink:0;position:relative;}
.apply-head .sub-title{font-size:.8rem;}
.apply-head h2{font-size:1.5rem;font-weight:700;color:var(--rlh-nave-blue);margin-top:.4rem;line-height:1.2;}
.apply-head .company{color:var(--rlh-purpal);font-weight:500;margin-top:.2rem;}
.apply-head .modal-close{position:absolute;top:1.25rem;right:1.25rem;}

.apply-body{padding:1.5rem 1.75rem;overflow-y:auto;flex:1;}

.fieldset{border:none;margin-bottom:1.75rem;}
.legend{
  display:flex;align-items:center;gap:.5rem;
  text-transform:uppercase;letter-spacing:.15em;
  font-size:.78rem;font-weight:700;color:var(--rlh-nave-blue);
  margin-bottom:.9rem;
}
.legend svg{color:var(--rlh-purpal);}

.grid-2{display:grid;grid-template-columns:1fr;gap:1rem;}
@media(min-width:600px){ .grid-2{grid-template-columns:repeat(2,1fr);} }

.field{display:flex;flex-direction:column;gap:.35rem;}
.field.full{grid-column:1/-1;}
.field label{font-size:.82rem;font-weight:600;color:var(--rlh-nave-blue);}
.field label .req{color:#ef4444;}
.field .hint{font-weight:400;color:rgba(28,63,149,.5);font-size:.72rem;}
.field input,.field textarea{
  background:#f8fafc;
  border:1.5px solid #e3e8f0;
  border-radius:.5rem;
  padding:.75rem 1rem;
  font-size:.95rem;
  font-family:inherit;
  color:var(--rlh-nave-blue);
  outline:none;
  transition:border .2s,box-shadow .2s,background .2s;
  width:100%;
}
.field input:focus,.field textarea:focus{
  background:#fff;
  border-color:var(--rlh-purpal);
  box-shadow:0 0 0 3px rgba(0,174,239,.25);
}
.field textarea{resize:vertical;}

/* file drop */
.file-drop{
  position:relative;
  border:2px dashed #c4cde0;
  border-radius:.75rem;
  padding:1.75rem 1rem;
  text-align:center;
  color:rgba(28,63,149,.6);
  transition:border-color .2s,background .2s;
}
.file-drop.dragover{border-color:var(--rlh-purpal);background:var(--rlh-light-purpal);}
.file-drop.has-file{border-color:#16a34a;border-style:solid;}
.file-drop svg{width:30px;height:30px;margin:0 auto .5rem;display:block;color:var(--rlh-purpal);}
.file-drop.has-file svg{color:#16a34a;}
.file-drop .fd-main{font-weight:600;color:var(--rlh-nave-blue);font-size:.95rem;}
.file-drop .fd-sub{font-size:.78rem;margin-top:.25rem;}
.file-drop input[type=file]{position:absolute;inset:0;opacity:0;cursor:pointer;}

/* preferences */
.pref-grid{display:grid;grid-template-columns:1fr;gap:1rem;}
@media(min-width:600px){ .pref-grid{grid-template-columns:repeat(2,1fr);} }
.pref-card{
  display:flex;align-items:center;gap:.65rem;
  border:1.5px solid #e3e8f0;border-radius:.5rem;
  padding:.9rem 1rem;cursor:pointer;
  background:#f8fafc;font-weight:600;font-size:.9rem;color:var(--rlh-nave-blue);
  transition:all .2s;
}
.pref-card input{width:18px;height:18px;accent-color:var(--rlh-purpal);cursor:pointer;}
.pref-card.checked{background:var(--rlh-light-purpal);border-color:var(--rlh-purpal);}

/* error banner */
.err-banner{
  display:none;
  align-items:center;gap:.6rem;
  background:#fef2f2;border:1px solid #fecaca;color:#991b1b;
  padding:.85rem 1rem;border-radius:.5rem;font-size:.9rem;
  margin-bottom:1.25rem;
}
.err-banner.show{display:flex;}
.err-banner svg{flex-shrink:0;}

/* success state */
.success-state{
  display:none;
  flex-direction:column;align-items:center;justify-content:center;text-align:center;
  padding:3rem 2rem;gap:1rem;
}
.success-state.show{display:flex;}
.success-check{
  width:72px;height:72px;border-radius:50%;
  background:#dcfce7;color:#16a34a;
  display:flex;align-items:center;justify-content:center;
}
.success-state h2{font-size:1.5rem;font-weight:700;color:var(--rlh-nave-blue);}
.success-state p{color:rgba(28,63,149,.65);max-width:30rem;}

.btn-spin{
  width:16px;height:16px;border:2px solid rgba(255,255,255,.4);
  border-top-color:#fff;border-radius:50%;display:inline-block;
  animation:rot .7s linear infinite;vertical-align:middle;margin-right:.5rem;
}
</style>

    <script>
(function(){
  'use strict';

  /* ============================================================
     CONFIG — Athena CRM live endpoint.
     ============================================================ */
  const API_BASE  = 'https://dev.api.athenacrm.io';
  const API_KEY   = '<?php echo esc_js(ATHENA_API_KEY); ?>';
  const TENANT    = '<?php echo esc_js(ATHENA_TENANT); ?>';
  const HEADERS   = { 'x-api-key':API_KEY, 'x-tenant':TENANT, 'Content-Type':'application/json' };
  const PER_PAGE  = 10;

  /* ── State ── */
  let currentPage = 1;
  let totalPages  = 1;
  let totalItems  = 0;
  let jobsOnPage  = [];
  let activeJob   = null;
  let selectedFile = null;

  /* ── DOM ── */
  const root        = document.getElementById('jobs-root');
  const pagEl       = document.getElementById('pagination');
  const countEl     = document.getElementById('result-count');
  const detailsOv   = document.getElementById('details-overlay');
  const applyOv     = document.getElementById('apply-overlay');

  /* ── Helpers ── */
  function removeTags(str){ return (str||'').replace(/(<([^>]+)>|&#?\w+;)/gi,''); }
  function esc(s){ const d=document.createElement('div'); d.textContent=s==null?'':String(s); return d.innerHTML; }
  function salaryStr(j){
    const cur=j.currency||'';
    const fmt=n=>n.toLocaleString();
    if(j.minSalary&&j.maxSalary) return `${fmt(j.minSalary)} - ${fmt(j.maxSalary)} ${cur}`.trim();
    if(j.minSalary) return `From ${fmt(j.minSalary)} ${cur}`.trim();
    if(j.maxSalary) return `Up to ${fmt(j.maxSalary)} ${cur}`.trim();
    return 'Competitive';
  }
  function dateStr(d){
    if(!d) return '';
    const dt=new Date(d);
    if(isNaN(dt)) return '';
    const dd=String(dt.getDate()).padStart(2,'0');
    const mm=String(dt.getMonth()+1).padStart(2,'0');
    return `${dd}/${mm}/${dt.getFullYear()}`;
  }
  function locStr(j){
    if(j.address && j.address.title) return j.address.title;
    if(j.workingLocation) return j.workingLocation;
    return '';
  }

  /* ============================================================
     DATA LAYER
     ============================================================ */
  async function fetchJobs(page=1, limit=PER_PAGE){
    let url=`${API_BASE}/public/jobs?page=${page}&limit=${limit}&isOpen=true`;
    const res=await fetch(url,{headers:HEADERS});
    const data=await res.json();
    if(!res.ok||data.status!=='success') throw new Error(data.message||'Failed to load jobs');
    return {
      jobs:data.data||[],
      pages:data.pagination?.counts?.pages||1,
      items:data.pagination?.counts?.items||(data.data||[]).length
    };
  }

  async function applyToJob(jobId, formData, resumeFile){
    // Single call: creates candidate + adds to job pipeline (Applied stage)
    const candidateData={
      firstName:formData.firstName,
      lastName:formData.lastName||undefined,
      email:formData.email||undefined,
      phone:formData.phone||undefined,
      currentJobTitle:formData.currentJobTitle||undefined,
      currentCompany:formData.currentCompany||undefined,
      summary:formData.summary||undefined,
      skills:formData.skills,
      industries:formData.industries,
      willingToRelocate:formData.willingToRelocate,
      immediateStart:formData.immediateStart
    };

    const url=`${API_BASE}/public/candidates/apply-to-job/${jobId}`;
    let res;
    if(resumeFile){
      // multipart/form-data — do NOT set Content-Type, the browser sets the boundary
      const fd=new FormData();
      fd.append('data',JSON.stringify(candidateData));
      fd.append('resume',resumeFile);
      res=await fetch(url,{method:'POST',headers:{'x-api-key':API_KEY,'x-tenant':TENANT},body:fd});
    } else {
      res=await fetch(url,{method:'POST',headers:{...HEADERS},body:JSON.stringify(candidateData)});
    }
    const data=await res.json();
    if(!res.ok||data.status!=='success') throw new Error(data.message||'Application submission failed.');
    return data;
  }

  /* ============================================================
     RENDER JOBS  (row list — matches screenshot)
     ============================================================ */
  async function loadJobs(page=1){
    currentPage=page;
    window.scrollTo({top:0,behavior:'smooth'});
    root.innerHTML=`<div class="state-box"><svg class="spinner" viewBox="0 0 50 50"><circle cx="25" cy="25" r="20" fill="none" stroke-width="5" stroke-dasharray="80 50"/></svg><span>Loading jobs...</span></div>`;
    pagEl.style.display='none';
    countEl.style.display='none';

    try{
      const {jobs,pages,items}=await fetchJobs(page,PER_PAGE);
      jobsOnPage=jobs; totalPages=pages; totalItems=items;

      if(!jobs.length){
        root.innerHTML=`<div class="state-box">No jobs available at the moment.</div>`;
        return;
      }

      const from=(page-1)*PER_PAGE+1;
      const to=Math.min(page*PER_PAGE,items);
      countEl.textContent=`Showing ${from}–${to} of ${items} jobs`;
      countEl.style.display='block';

      root.innerHTML=`<div class="jobs-list">${jobs.map(rowHTML).join('')}</div>`;

      // bind rows
      root.querySelectorAll('.job-row').forEach(rowEl=>{
        const job=jobs.find(j=>String(j.id)===rowEl.dataset.id);
        rowEl.addEventListener('click',e=>{
          if(e.target.closest('.btn-apply')){ openApply(job); }
          else { openDetails(job); }
        });
      });

      renderPagination();
    }catch(err){
      root.innerHTML=`<div class="error-box">⚠️ ${esc(err.message)}</div>`;
    }
  }

  function rowHTML(job){
    const loc=locStr(job);
    const type=job.employmentType?.name || '';
    const salary=(job.minSalary||job.maxSalary||job.currency)?salaryStr(job):'';
    const posted=dateStr(job.createdAt);
    return `
      <div class="job-row" data-id="${esc(job.id)}">
        <div class="job-row-main">
          <div class="job-row-title">${esc(job.title)}</div>
          ${loc?`<div class="job-row-loc">${esc(loc)}</div>`:''}
        </div>
        <div class="job-row-cols">
          ${type?`<div class="job-col"><div class="col-label">Job Type</div><div class="col-value">${esc(type)}</div></div>`:''}
          ${salary?`<div class="job-col"><div class="col-label">Salary</div><div class="col-value">${esc(salary)}</div></div>`:''}
          ${posted?`<div class="job-col"><div class="col-label">Posted</div><div class="col-value">${esc(posted)}</div></div>`:''}
        </div>
        <div class="job-row-action">
          <button class="btn-apply">APPLY</button>
        </div>
      </div>`;
  }

  /* ============================================================
     PAGINATION (with ellipsis)
     ============================================================ */
  function pageNumbers(cur,total){
    const out=[]; const add=v=>out.push(v);
    if(total<=7){ for(let i=1;i<=total;i++) add(i); return out; }
    add(1);
    const left=Math.max(2,cur-1), right=Math.min(total-1,cur+1);
    if(left>2) add('...');
    for(let i=left;i<=right;i++) add(i);
    if(right<total-1) add('...');
    add(total);
    return out;
  }

  function renderPagination(){
    if(totalPages<=1){ pagEl.style.display='none'; return; }
    pagEl.style.display='flex';
    let html='';
    html+=`<button class="page-btn" data-page="${currentPage-1}" ${currentPage===1?'disabled':''}>Previous</button>`;
    pageNumbers(currentPage,totalPages).forEach(p=>{
      if(p==='...') html+=`<span class="page-ellipsis">…</span>`;
      else html+=`<button class="page-btn${p===currentPage?' active':''}" data-page="${p}">${p}</button>`;
    });
    html+=`<button class="page-btn" data-page="${currentPage+1}" ${currentPage===totalPages?'disabled':''}>Next</button>`;
    pagEl.innerHTML=html;
    pagEl.querySelectorAll('.page-btn[data-page]').forEach(btn=>{
      if(btn.disabled) return;
      btn.addEventListener('click',()=>loadJobs(Number(btn.dataset.page)));
    });
  }

  /* ============================================================
     DETAILS MODAL
     ============================================================ */
  const ic={
    map:'<svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/><circle cx="12" cy="10" r="3"/></svg>',
    brief:'<svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="7" width="20" height="14" rx="2"/><path d="M16 21V5a2 2 0 0 0-2-2h-4a2 2 0 0 0-2 2v16"/></svg>',
    dollar:'<svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="12" y1="1" x2="12" y2="23"/><path d="M17 5H9.5a3.5 3.5 0 0 0 0 7h5a3.5 3.5 0 0 1 0 7H6"/></svg>',
    award:'<svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="8" r="7"/><polyline points="8.21 13.89 7 23 12 20 17 23 15.79 13.88"/></svg>'
  };

  function keyCard(icon,lbl,val){
    return `<div class="key-card">${icon}<span class="lbl">${lbl}</span><span class="val">${esc(val)}</span></div>`;
  }

  function openDetails(job){
    activeJob=job;
    document.getElementById('d-title').textContent=job.title;
    const addrEl=document.getElementById('d-addr');
    const loc=locStr(job);
    if(loc){ addrEl.textContent=loc; addrEl.style.display='block'; }
    else addrEl.style.display='none';

    let cards='';
    if(job.workingLocation) cards+=keyCard(ic.map,'Location',job.workingLocation);
    if(job.employmentType?.name) cards+=keyCard(ic.brief,'Type',job.employmentType.name);
    if(job.minSalary||job.maxSalary||job.currency) cards+=keyCard(ic.dollar,'Salary',salaryStr(job));
    if(job.requiredYearsOfExperience) cards+=keyCard(ic.award,'Experience',job.requiredYearsOfExperience+'+ years');

    let body='';
    if(cards) body+=`<div class="key-grid">${cards}</div>`;
    if(job.description) body+=`<h3 class="section-h">Job Description</h3><div class="rich-text">${job.description}</div>`;
    if(job.skills?.length) body+=`<h3 class="section-h">Required Skills</h3><div class="pill-wrap">${job.skills.map(s=>`<span class="pill pill-skill">${esc(s)}</span>`).join('')}</div>`;
    if(job.industries?.length) body+=`<h3 class="section-h">Industries</h3><div class="pill-wrap">${job.industries.map(s=>`<span class="pill pill-industry">${esc(s)}</span>`).join('')}</div>`;
    if(job.benefits?.length) body+=`<h3 class="section-h">Benefits</h3><ul class="benefits-list">${job.benefits.map(b=>`<li>${esc(b)}</li>`).join('')}</ul>`;
    document.getElementById('d-body').innerHTML=body;

    openOverlay(detailsOv);
  }

  document.getElementById('d-apply-btn').addEventListener('click',()=>{
    closeOverlay(detailsOv);
    openApply(activeJob);
  });

  /* ============================================================
     APPLY MODAL
     ============================================================ */
  function resetApplyForm(){
    ['f-fname','f-lname','f-email','f-phone','f-jobtitle','f-company','f-summary','f-skills','f-industries']
      .forEach(id=>document.getElementById(id).value='');
    document.getElementById('f-relocate').checked=false;
    document.getElementById('f-immediate').checked=false;
    document.getElementById('pref-relocate').classList.remove('checked');
    document.getElementById('pref-immediate').classList.remove('checked');
    selectedFile=null;
    resetFileDrop();
    hideError();
    document.getElementById('a-form-wrap').style.display='block';
    document.getElementById('a-foot').style.display='flex';
    document.getElementById('a-success').classList.remove('show');
    const sb=document.getElementById('a-submit');
    sb.disabled=false; sb.textContent='Submit Application';
  }

  function openApply(job){
    activeJob=job;
    document.getElementById('a-title').textContent=job.title;
    const co=document.getElementById('a-company');
    if(job.company?.name){ co.textContent=job.company.name; co.style.display='block'; }
    else co.style.display='none';
    resetApplyForm();
    openOverlay(applyOv);
  }

  /* file drop */
  const fileDrop=document.getElementById('file-drop');
  const fileInput=document.getElementById('f-resume');
  function resetFileDrop(){
    fileDrop.classList.remove('has-file','dragover');
    document.getElementById('fd-main').textContent='Drag & drop your resume or browse';
    document.getElementById('fd-sub').textContent='PDF, DOC, DOCX, TXT — Max 10MB';
  }
  function handleFile(file){
    if(!file) return;
    if(file.size>10*1024*1024){ showError('File exceeds the 10MB limit.'); fileInput.value=''; return; }
    selectedFile=file;
    fileDrop.classList.add('has-file');
    document.getElementById('fd-main').textContent=file.name;
    document.getElementById('fd-sub').textContent='Click or drag to replace';
    hideError();
  }
  fileInput.addEventListener('change',()=>handleFile(fileInput.files[0]));
  ['dragenter','dragover'].forEach(ev=>fileDrop.addEventListener(ev,e=>{e.preventDefault();fileDrop.classList.add('dragover');}));
  ['dragleave','drop'].forEach(ev=>fileDrop.addEventListener(ev,e=>{e.preventDefault();fileDrop.classList.remove('dragover');}));
  fileDrop.addEventListener('drop',e=>{ if(e.dataTransfer.files[0]) handleFile(e.dataTransfer.files[0]); });

  /* preference toggles */
  function bindPref(cardId,inputId){
    const card=document.getElementById(cardId), input=document.getElementById(inputId);
    input.addEventListener('change',()=>card.classList.toggle('checked',input.checked));
  }
  bindPref('pref-relocate','f-relocate');
  bindPref('pref-immediate','f-immediate');

  /* error */
  function showError(msg){
    const b=document.getElementById('a-error');
    document.getElementById('a-error-text').textContent=msg;
    b.classList.add('show');
    document.getElementById('a-form-wrap').scrollTop=0;
  }
  function hideError(){ document.getElementById('a-error').classList.remove('show'); }

  /* submit */
  document.getElementById('a-submit').addEventListener('click',async ()=>{
    const fname=document.getElementById('f-fname').value.trim();
    const email=document.getElementById('f-email').value.trim();
    if(!fname){ showError('First name is required.'); return; }
    if(!email){ showError('Email is required.'); return; }
    if(!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)){ showError('Please enter a valid email address.'); return; }

    const sb=document.getElementById('a-submit');
    sb.disabled=true;
    sb.innerHTML='<span class="btn-spin"></span>Submitting...';
    hideError();

    const splitCSV=v=>v.split(',').map(s=>s.trim()).filter(Boolean);
    const payload={
      firstName:fname,
      lastName:document.getElementById('f-lname').value.trim(),
      email,
      phone:document.getElementById('f-phone').value.trim(),
      currentJobTitle:document.getElementById('f-jobtitle').value.trim(),
      currentCompany:document.getElementById('f-company').value.trim(),
      summary:document.getElementById('f-summary').value.trim(),
      skills:splitCSV(document.getElementById('f-skills').value),
      industries:splitCSV(document.getElementById('f-industries').value),
      willingToRelocate:document.getElementById('f-relocate').checked,
      immediateStart:document.getElementById('f-immediate').checked
    };

    try{
      await applyToJob(activeJob.id,payload,selectedFile);
      document.getElementById('a-form-wrap').style.display='none';
      document.getElementById('a-foot').style.display='none';
      document.getElementById('a-success-msg').textContent=`Your application for ${activeJob.title} has been submitted successfully. We'll be in touch soon.`;
      document.getElementById('a-success').classList.add('show');
    }catch(err){
      showError(err.message);
      sb.disabled=false;
      sb.textContent='Submit Application';
    }
  });

  /* ============================================================
     OVERLAY CONTROLS
     ============================================================ */
  function openOverlay(ov){ ov.classList.add('open'); document.body.style.overflow='hidden'; }
  function closeOverlay(ov){ ov.classList.remove('open'); if(!detailsOv.classList.contains('open')&&!applyOv.classList.contains('open')) document.body.style.overflow=''; }

  document.querySelectorAll('[data-close]').forEach(btn=>{
    btn.addEventListener('click',()=>closeOverlay(btn.dataset.close==='details'?detailsOv:applyOv));
  });
  [detailsOv,applyOv].forEach(ov=>{
    ov.addEventListener('click',e=>{ if(e.target===ov) closeOverlay(ov); });
  });
  document.addEventListener('keydown',e=>{
    if(e.key==='Escape'){
      if(applyOv.classList.contains('open')) closeOverlay(applyOv);
      else if(detailsOv.classList.contains('open')) closeOverlay(detailsOv);
    }
  });

  /* ── INIT ── */
  loadJobs(1);
})();
</script>
    <?php
    return ob_get_clean();
}


