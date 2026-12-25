/* script.js — Interactions du CV (Vanilla JS commenté en français) */
document.addEventListener('DOMContentLoaded', function () {
  // 1. Animation fluide des barres de progression
  var bars = document.querySelectorAll('.fill');
  function animateBars() {
    bars.forEach(function (bar) { bar.style.width = (bar.getAttribute('data-level') || '0') + '%'; });
  }
  requestAnimationFrame(function () { setTimeout(animateBars, 80); });
  window.addEventListener('beforeprint', animateBars);

  // 2. Notification Toast
  var toast = document.getElementById('toast');
  var timer = null;
  function showToast(msg) {
    if (!toast) return;
    toast.textContent = msg; toast.hidden = false;
    clearTimeout(timer); timer = setTimeout(function () { toast.hidden = true; }, 2200);
  }

  // 3. Bouton Copier l'email
  var copyBtn = document.getElementById('copy-email-btn');
  var emailEl = document.getElementById('cv-email');
  if (copyBtn && emailEl) {
    copyBtn.addEventListener('click', function () {
      var email = emailEl.textContent.trim();
      if (navigator.clipboard) navigator.clipboard.writeText(email).catch(function () {});
      copyBtn.textContent = 'Copié !';
      showToast('Email copié : ' + email);
      setTimeout(function () { copyBtn.textContent = 'Copier'; }, 1800);
    });
  }

  // 4. Filtre interactif des projets / TP
  var btns = document.querySelectorAll('.filter-btn');
  var cards = document.querySelectorAll('.project-card');
  btns.forEach(function (btn) {
    btn.addEventListener('click', function () {
      var cat = btn.getAttribute('data-filter');
      btns.forEach(function (b) { b.classList.remove('is-active'); });
      btn.classList.add('is-active');
      cards.forEach(function (c) {
        c.hidden = !(cat === 'Tous' || c.getAttribute('data-category') === cat);
      });
    });
  });

  // 5. Bouton Imprimer / PDF
  var printBtn = document.getElementById('print-cv-btn');
  if (printBtn) printBtn.addEventListener('click', function () { animateBars(); window.print(); });
});