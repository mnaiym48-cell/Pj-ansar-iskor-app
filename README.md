index.html
<!DOCTYPE html>
<html lang="bn">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Unlock Content</title>
  <script src="https://telegram.org/js/telegram-web-app.js"></script>
  <style>
    body { font-family: sans-serif; background: #0f172a; color: #fff; padding: 16px; }
    .card { background: #1e293b; border-radius: 14px; padding: 16px; margin-bottom: 14px; }
    .btn { width: 100%; padding: 12px; border: 0; border-radius: 10px; font-size: 16px; cursor: pointer; background: #0ea5e9; color: #fff; }
    .btn:disabled { opacity: 0.5; }
    video { width: 100%; border-radius: 12px; margin-top: 12px; display: none; }
  </style>
</head>
<body>
  <div class="card">
    <h3>নতুন ভিডিও / কনটেন্ট আনলক</h3>
    <p id="status">ধাপ: 0 / 3 সম্পন্ন</p>index.html
    <button id="unlockBtn" class="btn">🔓 Unlock • Step 1/3</button>
    <video id="rewardVideo" controls>
      <source src="https://commondatastorage.googleapis.com/gtv-videos-bucket/sample/ForBiggerBlazes.mp4" type="video/mp4" />
    </video>
  </div>

  <script>
    const tg = window.Telegram.WebApp;
    tg.expand();

    let step = 0;
    const totalSteps = 3;
    const btn = document.getElementById("unlockBtn");
    const statusEl = document.getElementById("status");
    const videoEl = document.getElementById("rewardVideo");

    async function watchAdPlaceholder() {
      return new Promise((resolve) => {
        setTimeout(() => resolve(true), 2000);
      });
    }

    btn.addEventListener("click", async () => {
      btn.disabled = true;
      const ok = await watchAdPlaceholder();
      if (ok) {
        step += 1;
        if (step < totalSteps) {
          statusEl.textContent = `ধাপ: ${step} / ${totalSteps} সম্পন্ন`;
          btn.textContent = `🔓 Unlock • Step ${step + 1}/${totalSteps}`;
          btn.disabled = false;
        } else {
          statusEl.textContent = "🎉 আনলক সম্পন্ন! ভিডিও দেখতে পারেন।";
          btn.style.display = "none";
          videoEl.style.display = "block";
          tg.sendData(JSON.stringify({ unlocked: true, steps: totalSteps }));
        }
      } else {
        btn.disabled = false;
      }
    });
  </script>
</body>
</html>
