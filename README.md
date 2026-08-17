<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta
    name="viewport"
    content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no, viewport-fit=cover"
  />
  <meta name="theme-color" content="#020617" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="Finales Ingeniería" />
  <meta name="mobile-web-app-capable" content="yes" />

  <title>Finales Ingeniería · Plan de Estudio</title>

  <link id="manifest-link" rel="manifest" />
  <link id="apple-icon" rel="apple-touch-icon" />

  <script>
    (() => {
      const iconSvg = `
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512">
          <rect width="512" height="512" rx="110" fill="#020617"/>
          <path d="M100 190 256 112l156 78-156 78-156-78Z" fill="#38bdf8"/>
          <path d="M156 237v88c0 38 200 38 200 0v-88l-100 50-100-50Z" fill="#0ea5e9"/>
          <circle cx="386" cy="285" r="18" fill="#34d399"/>
        </svg>
      `;

      const iconData = "data:image/svg+xml;charset=utf-8," + encodeURIComponent(iconSvg);
      const manifest = {
        name: "Finales Ingeniería",
        short_name: "Finales",
        start_url: "./",
        display: "standalone",
        background_color: "#020617",
        theme_color: "#020617",
        orientation: "portrait-primary",
        icons: [
          {
            src: iconData,
            sizes: "512x512",
            type: "image/svg+xml",
            purpose: "any maskable"
          }
        ]
      };

      document.getElementById("manifest-link").href =
        "data:application/manifest+json;charset=utf-8," +
        encodeURIComponent(JSON.stringify(manifest));
      document.getElementById("apple-icon").href = iconData;
    })();
  </script>

  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <script src="https://unpkg.com/lucide@latest"></script>

  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            ink: "#020617",
            panel: "#0f172a",
            skysoft: "#38bdf8",
            mint: "#34d399"
          },
          boxShadow: {
            glow: "0 0 35px rgba(14, 165, 233, .14)"
          }
        }
      }
    };
  </script>

  <style>
    * {
      -webkit-tap-highlight-color: transparent;
      scrollbar-width: thin;
      scrollbar-color: #334155 #0f172a;
    }

    html {
      background: #020617;
    }

    body {
      min-height: 100vh;
      background:
        radial-gradient(circle at top right, rgba(14, 165, 233, 0.10), transparent 28rem),
        #020617;
      color: #e2e8f0;
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
    }

    input,
    select,
    textarea {
      font-size: 16px;
    }

    input[type="checkbox"] {
      accent-color: #38bdf8;
    }

    .nav-btn.active {
      background: rgba(14, 165, 233, 0.14);
      border-color: rgba(56, 189, 248, 0.45);
      color: #7dd3fc;
    }

    .nav-btn.active svg {
      color: #38bdf8;
    }

    .tab-btn.active {
      background: #0ea5e9;
      border-color: #38bdf8;
      color: white;
    }

    .mode-btn.active {
      background: #0ea5e9;
      border-color: #38bdf8;
      color: white;
    }

    .friction-btn.active {
      border-color: #38bdf8;
      background: rgba(14, 165, 233, 0.15);
      color: #bae6fd;
    }

    .star-btn.active {
      color: #fbbf24;
      transform: scale(1.08);
    }

    .heat-0 { background: #172033; }
    .heat-1 { background: #164e63; }
    .heat-2 { background: #0e7490; }
    .heat-3 { background: #0891b2; }
    .heat-4 { background: #22d3ee; }

    .bottom-safe {
      padding-bottom: calc(1rem + env(safe-area-inset-bottom));
    }

    .modal-open {
      overflow: hidden;
    }

    @media (max-width: 767px) {
      .desktop-sidebar {
        display: none;
      }
    }

    @media (min-width: 768px) {
      .mobile-nav {
        display: none;
      }
    }
  </style>
</head>

<body>
  <div class="min-h-screen md:flex">
    <aside class="desktop-sidebar fixed inset-y-0 left-0 z-30 w-64 border-r border-slate-800 bg-slate-950/90 p-5 backdrop-blur-xl">
      <div class="mb-9 flex items-center gap-3 px-2">
        <div class="grid h-11 w-11 place-items-center rounded-2xl bg-sky-500 text-slate-950 shadow-glow">
          <i data-lucide="graduation-cap" class="h-6 w-6"></i>
        </div>
        <div>
          <p class="text-sm font-black tracking-wide text-white">FINALTRACK</p>
          <p class="text-xs text-slate-500">Ingeniería Industrial</p>
        </div>
      </div>

      <nav class="space-y-2">
        <button onclick="switchView('dashboard')" data-nav="dashboard" class="nav-btn active flex w-full items-center gap-3 rounded-xl border border-transparent px-4 py-3 text-left text-sm font-semibold text-slate-400 transition hover:bg-slate-900 hover:text-white">
          <i data-lucide="layout-dashboard" class="h-5 w-5"></i>
          Dashboard
        </button>

        <button onclick="switchView('focus')" data-nav="focus" class="nav-btn flex w-full items-center gap-3 rounded-xl border border-transparent px-4 py-3 text-left text-sm font-semibold text-slate-400 transition hover:bg-slate-900 hover:text-white">
          <i data-lucide="timer" class="h-5 w-5"></i>
          Sesión de enfoque
        </button>

        <button onclick="switchView('subjects')" data-nav="subjects" class="nav-btn flex w-full items-center gap-3 rounded-xl border border-transparent px-4 py-3 text-left text-sm font-semibold text-slate-400 transition hover:bg-slate-900 hover:text-white">
          <i data-lucide="book-open-check" class="h-5 w-5"></i>
          Materias
        </button>

        <button onclick="switchView('sessions')" data-nav="sessions" class="nav-btn flex w-full items-center gap-3 rounded-xl border border-transparent px-4 py-3 text-left text-sm font-semibold text-slate-400 transition hover:bg-slate-900 hover:text-white">
          <i data-lucide="history" class="h-5 w-5"></i>
          Registro
        </button>
      </nav>

      <div class="absolute bottom-5 left-5 right-5 rounded-2xl border border-slate-800 bg-slate-900/80 p-4">
        <div class="mb-2 flex items-center gap-2 text-sky-300">
          <i data-lucide="shield-check" class="h-4 w-4"></i>
          <span class="text-xs font-bold">Guardado automático</span>
        </div>
        <p class="text-xs leading-relaxed text-slate-500">Tus cambios quedan almacenados localmente en este navegador.</p>
      </div>
    </aside>

    <div class="min-w-0 flex-1 md:ml-64">
      <header class="sticky top-0 z-20 border-b border-slate-800 bg-slate-950/85 px-4 py-4 backdrop-blur-xl md:px-8">
        <div class="mx-auto flex max-w-7xl items-center justify-between gap-4">
          <div>
            <p id="pageKicker" class="text-xs font-bold uppercase tracking-[0.18em] text-sky-400">Plan intensivo</p>
            <h1 id="pageTitle" class="mt-1 text-xl font-black tracking-tight text-white md:text-2xl">Dashboard de preparación</h1>
          </div>

          <div class="flex items-center gap-2">
            <button onclick="exportData()" title="Exportar backup" class="grid h-10 w-10 place-items-center rounded-xl border border-slate-700 bg-slate-900 text-slate-300 transition hover:border-sky-500 hover:text-sky-300">
              <i data-lucide="download" class="h-4 w-4"></i>
            </button>

            <label title="Importar backup" class="grid h-10 w-10 cursor-pointer place-items-center rounded-xl border border-slate-700 bg-slate-900 text-slate-300 transition hover:border-sky-500 hover:text-sky-300">
              <i data-lucide="upload" class="h-4 w-4"></i>
              <input id="importInput" type="file" accept=".json,application/json" class="hidden" onchange="importData(event)" />
            </label>

            <button onclick="openResetModal()" title="Resetear aplicación" class="grid h-10 w-10 place-items-center rounded-xl border border-rose-900/70 bg-rose-950/30 text-rose-300 transition hover:bg-rose-950">
              <i data-lucide="rotate-ccw" class="h-4 w-4"></i>
            </button>
          </div>
        </div>
      </header>

      <main id="mainContent" class="mx-auto max-w-7xl px-4 pb-28 pt-6 md:px-8 md:pb-10">
        <section id="dashboardView" class="view-section"></section>

        <section id="focusView" class="view-section hidden">
          <div class="grid gap-6 xl:grid-cols-5">
            <div class="rounded-3xl border border-slate-800 bg-slate-900/85 p-5 shadow-glow md:p-8 xl:col-span-3">
              <div class="mb-6 flex items-start justify-between gap-4">
                <div>
                  <div id="timerPhaseBadge" class="mb-2 inline-flex items-center gap-2 rounded-full border border-sky-900 bg-sky-950/60 px-3 py-1 text-xs font-bold text-sky-300">
                    <i data-lucide="brain" class="h-3.5 w-3.5"></i>
                    BLOQUE DE FOCO
                  </div>
                  <h2 class="text-2xl font-black text-white">Sesión inteligente</h2>
                  <p id="timerStatus" class="mt-1 text-sm text-slate-400">Elegí materia y empezá cuando estés lista.</p>
                </div>

                <div class="grid h-12 w-12 place-items-center rounded-2xl bg-sky-500/10 text-sky-300">
                  <i data-lucide="timer-reset" class="h-6 w-6"></i>
                </div>
              </div>

              <div class="mb-6 grid grid-cols-3 gap-2">
                <button onclick="setTimerMode('pomodoro')" id="timerModePomodoro" class="mode-btn active rounded-xl border border-slate-700 bg-slate-800 px-2 py-3 text-xs font-bold sm:text-sm">
                  Pomodoro
                </button>
                <button onclick="setTimerMode('free')" id="timerModeFree" class="mode-btn rounded-xl border border-slate-700 bg-slate-800 px-2 py-3 text-xs font-bold sm:text-sm">
                  Cronómetro
                </button>
                <button onclick="setLongBreak()" id="timerModeLongBreak" class="mode-btn rounded-xl border border-slate-700 bg-slate-800 px-2 py-3 text-xs font-bold sm:text-sm">
                  Descanso largo
                </button>
              </div>

              <div class="mb-7 text-center">
                <div id="timerDisplay" class="font-mono text-6xl font-black tracking-tight text-sky-300 sm:text-8xl">25:00</div>
                <p id="timerSubtitle" class="mt-3 text-sm font-medium text-slate-500">25 minutos para una sola tarea.</p>
              </div>

              <div class="mx-auto mb-6 grid max-w-xl gap-4 sm:grid-cols-2">
                <label class="block">
                  <span class="mb-2 block text-xs font-bold uppercase tracking-wider text-slate-500">Materia activa <span class="text-rose-400">*</span></span>
                  <select id="timerSubject" onchange="updateTimerSelection()" class="w-full rounded-xl border border-slate-700 bg-slate-950 px-3 py-3 text-sm font-semibold text-white outline-none transition focus:border-sky-500"></select>
                </label>

                <label class="block">
                  <span class="mb-2 block text-xs font-bold uppercase tracking-wider text-slate-500">Tipo de sesión</span>
                  <select id="timerType" onchange="updateTimerSelection()" class="w-full rounded-xl border border-slate-700 bg-slate-950 px-3 py-3 text-sm font-semibold text-white outline-none transition focus:border-sky-500">
                    <option value="theory">Teoría</option>
                    <option value="practice">Práctica</option>
                    <option value="final">Examen final</option>
                  </select>
                </label>
              </div>

              <div id="timerCriticalBanner" class="mx-auto mb-6 hidden max-w-xl"></div>

              <div class="mx-auto flex max-w-xl gap-3">
                <button id="timerActionButton" onclick="toggleMainTimer()" class="flex flex-1 items-center justify-center gap-2 rounded-xl bg-sky-500 px-5 py-4 font-black text-slate-950 transition hover:bg-sky-400">
                  <i data-lucide="play" class="h-5 w-5"></i>
                  Iniciar
                </button>

                <button onclick="resetMainTimer()" title="Reiniciar temporizador" class="grid h-14 w-14 place-items-center rounded-xl border border-slate-700 text-slate-300 transition hover:border-sky-500 hover:text-sky-300">
                  <i data-lucide="rotate-ccw" class="h-5 w-5"></i>
                </button>
              </div>
            </div>

            <aside class="rounded-3xl border border-slate-800 bg-slate-900/85 p-5 md:p-6 xl:col-span-2">
              <div class="mb-5 flex items-center gap-2">
                <i data-lucide="settings-2" class="h-5 w-5 text-sky-400"></i>
                <h3 class="font-black text-white">Configuración</h3>
              </div>

              <div class="space-y-4">
                <label class="block">
                  <span class="mb-2 block text-sm font-medium text-slate-400">Foco (minutos)</span>
                  <input id="focusMinutes" onchange="saveTimerSettings()" type="number" min="1" max="240" class="w-full rounded-xl border border-slate-700 bg-slate-950 px-3 py-3 font-semibold text-white outline-none focus:border-sky-500" />
                </label>

                <label class="block">
                  <span class="mb-2 block text-sm font-medium text-slate-400">Descanso corto (minutos)</span>
                  <input id="shortBreakMinutes" onchange="saveTimerSettings()" type="number" min="1" max="120" class="w-full rounded-xl border border-slate-700 bg-slate-950 px-3 py-3 font-semibold text-white outline-none focus:border-sky-500" />
                </label>

                <label class="block">
                  <span class="mb-2 block text-sm font-medium text-slate-400">Descanso largo (minutos)</span>
                  <input id="longBreakMinutes" onchange="saveTimerSettings()" type="number" min="1" max="180" class="w-full rounded-xl border border-slate-700 bg-slate-950 px-3 py-3 font-semibold text-white outline-none focus:border-sky-500" />
                </label>
              </div>

              <div class="mt-6 rounded-2xl border border-slate-800 bg-slate-950/60 p-4">
                <div class="mb-2 flex items-center gap-2 text-mint">
                  <i data-lucide="sparkles" class="h-4 w-4"></i>
                  <span class="text-xs font-bold">Estudio activo</span>
                </div>
                <p class="text-xs leading-relaxed text-slate-400">
                  Al pausar o terminar, registrás foco, fricción y una nota breve de la sesión.
                </p>
              </div>
            </aside>
          </div>
        </section>

        <section id="subjectsView" class="view-section hidden">
          <div id="subjectTabs" class="mb-5 flex gap-2 overflow-x-auto pb-2"></div>
          <div id="subjectDetail"></div>
        </section>

        <section id="sessionsView" class="view-section hidden">
          <div class="grid gap-6 xl:grid-cols-5">
            <div class="rounded-3xl border border-slate-800 bg-slate-900/85 p-5 md:p-6 xl:col-span-2">
              <div class="mb-5">
                <p class="text-xs font-bold uppercase tracking-[0.16em] text-sky-400">Carga retroactiva</p>
                <h2 class="mt-1 text-xl font-black text-white">Registrar sesión manual</h2>
              </div>

              <form onsubmit="addManualSession(event)" class="space-y-4">
                <label class="block">
                  <span class="mb-2 block text-sm font-medium text-slate-400">Fecha</span>
                  <input id="manualDate" type="date" required class="w-full rounded-xl border border-slate-700 bg-slate-950 px-3 py-3 text-white outline-none focus:border-sky-500" />
                </label>

                <label class="block">
                  <span class="mb-2 block text-sm font-medium text-slate-400">Materia</span>
                  <select id="manualSubject" required class="w-full rounded-xl border border-slate-700 bg-slate-950 px-3 py-3 text-white outline-none focus:border-sky-500"></select>
                </label>

                <div class="grid grid-cols-2 gap-3">
                  <label class="block">
                    <span class="mb-2 block text-sm font-medium text-slate-400">Tipo</span>
                    <select id="manualType" class="w-full rounded-xl border border-slate-700 bg-slate-950 px-3 py-3 text-white outline-none focus:border-sky-500">
                      <option value="theory">Teoría</option>
                      <option value="practice">Práctica</option>
                      <option value="final">Final</option>
                    </select>
                  </label>

                  <label class="block">
                    <span class="mb-2 block text-sm font-medium text-slate-400">Minutos</span>
                    <input id="manualMinutes" type="number" min="1" max="1440" required placeholder="90" class="w-full rounded-xl border border-slate-700 bg-slate-950 px-3 py-3 text-white outline-none focus:border-sky-500" />
                  </label>
                </div>

                <div class="grid grid-cols-2 gap-3">
                  <label class="block">
                    <span class="mb-2 block text-sm font-medium text-slate-400">Foco</span>
                    <select id="manualFocus" class="w-full rounded-xl border border-slate-700 bg-slate-950 px-3 py-3 text-white outline-none focus:border-sky-500">
                      <option value="5">★★★★★</option>
                      <option value="4" selected>★★★★☆</option>
                      <option value="3">★★★☆☆</option>
                      <option value="2">★★☆☆☆</option>
                      <option value="1">★☆☆☆☆</option>
                    </select>
                  </label>

                  <label class="block">
                    <span class="mb-2 block text-sm font-medium text-slate-400">Fricción</span>
                    <select id="manualFriction" class="w-full rounded-xl border border-slate-700 bg-slate-950 px-3 py-3 text-white outline-none focus:border-sky-500">
                      <option value="fluid">Fluido</option>
                      <option value="doubts">Con dudas</option>
                      <option value="blocked">Bloqueado</option>
                    </select>
                  </label>
                </div>

                <label class="block">
                  <span class="mb-2 block text-sm font-medium text-slate-400">Notas</span>
                  <textarea id="manualNotes" rows="3" placeholder="Ej.: Resolví ejercicios de equilibrio de vigas." class="w-full resize-none rounded-xl border border-slate-700 bg-slate-950 px-3 py-3 text-white outline-none focus:border-sky-500"></textarea>
                </label>

                <button class="flex w-full items-center justify-center gap-2 rounded-xl bg-mint px-4 py-3.5 font-black text-slate-950 transition hover:bg-emerald-300">
                  <i data-lucide="plus" class="h-5 w-5"></i>
                  Guardar sesión
                </button>
              </form>
            </div>

            <div class="rounded-3xl border border-slate-800 bg-slate-900/85 p-5 md:p-6 xl:col-span-3">
              <div class="mb-5 flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between">
                <div>
                  <p class="text-xs font-bold uppercase tracking-[0.16em] text-sky-400">Bitácora</p>
                  <h2 class="mt-1 text-xl font-black text-white">Historial de estudio</h2>
                </div>

                <select id="sessionFilter" onchange="renderSessions()" class="rounded-xl border border-slate-700 bg-slate-950 px-3 py-2 text-sm text-white outline-none focus:border-sky-500">
                  <option value="all">Todas las materias</option>
                </select>
              </div>

              <div id="sessionsList" class="space-y-3"></div>
            </div>
          </div>
        </section>
      </main>
    </div>
  </div>

  <nav class="mobile-nav bottom-safe fixed inset-x-0 bottom-0 z-40 border-t border-slate-800 bg-slate-950/95 px-2 pt-2 backdrop-blur-xl">
    <div class="grid grid-cols-4 gap-1">
      <button onclick="switchView('dashboard')" data-nav="dashboard" class="nav-btn active flex flex-col items-center gap-1 rounded-xl border border-transparent px-2 py-2 text-[10px] font-bold text-slate-400">
        <i data-lucide="layout-dashboard" class="h-5 w-5"></i>
        Inicio
      </button>
      <button onclick="switchView('focus')" data-nav="focus" class="nav-btn flex flex-col items-center gap-1 rounded-xl border border-transparent px-2 py-2 text-[10px] font-bold text-slate-400">
        <i data-lucide="timer" class="h-5 w-5"></i>
        Enfoque
      </button>
      <button onclick="switchView('subjects')" data-nav="subjects" class="nav-btn flex flex-col items-center gap-1 rounded-xl border border-transparent px-2 py-2 text-[10px] font-bold text-slate-400">
        <i data-lucide="book-open-check" class="h-5 w-5"></i>
        Materias
      </button>
      <button onclick="switchView('sessions')" data-nav="sessions" class="nav-btn flex flex-col items-center gap-1 rounded-xl border border-transparent px-2 py-2 text-[10px] font-bold text-slate-400">
        <i data-lucide="history" class="h-5 w-5"></i>
        Registro
      </button>
    </div>
  </nav>

  <div id="qualityModal" class="fixed inset-0 z-50 hidden items-end bg-slate-950/80 p-4 backdrop-blur-sm sm:items-center sm:justify-center">
    <div class="w-full max-w-md rounded-3xl border border-slate-700 bg-slate-900 p-6 shadow-2xl">
      <div class="mb-5 flex items-start justify-between gap-3">
        <div>
          <p class="text-xs font-bold uppercase tracking-[0.16em] text-mint">Registro de calidad</p>
          <h2 class="mt-1 text-xl font-black text-white">Cerrá tu sesión</h2>
        </div>
        <i data-lucide="clipboard-check" class="h-7 w-7 text-mint"></i>
      </div>

      <p id="qualityContext" class="mb-5 rounded-xl border border-slate-800 bg-slate-950/60 p-3 text-sm text-slate-300"></p>

      <div class="mb-5">
        <p class="mb-2 text-sm font-bold text-slate-300">¿Cómo estuvo tu foco?</p>
        <div id="qualityStars" class="flex gap-2"></div>
      </div>

      <div class="mb-5">
        <p class="mb-2 text-sm font-bold text-slate-300">Nivel de fricción</p>
        <div class="grid grid-cols-3 gap-2">
          <button onclick="setQualityFriction('fluid')" id="friction-fluid" class="friction-btn active rounded-xl border border-slate-700 px-2 py-2.5 text-xs font-bold text-slate-300">Fluido</button>
          <button onclick="setQualityFriction('doubts')" id="friction-doubts" class="friction-btn rounded-xl border border-slate-700 px-2 py-2.5 text-xs font-bold text-slate-300">Con dudas</button>
          <button onclick="setQualityFriction('blocked')" id="friction-blocked" class="friction-btn rounded-xl border border-slate-700 px-2 py-2.5 text-xs font-bold text-slate-300">Bloqueado</button>
        </div>
      </div>

      <label class="block">
        <span class="mb-2 block text-sm font-bold text-slate-300">Nota rápida <span class="font-normal text-slate-500">(opcional)</span></span>
        <textarea id="qualityNotes" rows="3" placeholder="¿Qué resolviste, entendiste o te trabó?" class="w-full resize-none rounded-xl border border-slate-700 bg-slate-950 px-3 py-3 text-white outline-none focus:border-sky-500"></textarea>
      </label>

      <div class="mt-6 flex gap-3">
        <button onclick="discardQualitySession()" class="rounded-xl px-3 py-3 text-sm font-bold text-slate-400 hover:bg-slate-800">Descartar</button>
        <button onclick="saveQualitySession()" class="flex flex-1 items-center justify-center gap-2 rounded-xl bg-mint px-4 py-3 font-black text-slate-950 hover:bg-emerald-300">
          <i data-lucide="save" class="h-4 w-4"></i>
          Guardar sesión
        </button>
      </div>
    </div>
  </div>

  <div id="feynmanModal" class="fixed inset-0 z-50 hidden items-end bg-slate-950/80 p-4 backdrop-blur-sm sm:items-center sm:justify-center">
    <div class="w-full max-w-lg rounded-3xl border border-emerald-900/70 bg-slate-900 p-6 shadow-2xl">
      <div class="mb-5 flex items-start gap-3">
        <div class="grid h-11 w-11 shrink-0 place-items-center rounded-2xl bg-emerald-500/15 text-mint">
          <i data-lucide="brain-circuit" class="h-6 w-6"></i>
        </div>
        <div>
          <p class="text-xs font-bold uppercase tracking-[0.16em] text-mint">Feynman Check</p>
          <h2 class="mt-1 text-xl font-black text-white">¿Realmente lo dominás?</h2>
        </div>
      </div>

      <p id="feynmanQuestion" class="mb-4 text-sm leading-relaxed text-slate-300"></p>

      <label class="block">
        <span class="mb-2 block text-sm font-bold text-slate-300">Escribí tu explicación breve</span>
        <textarea id="feynmanAnswer" rows="4" placeholder="Explicalo como si se lo enseñaras a alguien que recién conoce el tema..." class="w-full resize-none rounded-xl border border-slate-700 bg-slate-950 px-3 py-3 text-white outline-none focus:border-mint"></textarea>
      </label>

      <p class="mt-2 text-xs text-slate-500">No es un examen perfecto: es una evidencia honesta de comprensión.</p>

      <div class="mt-6 flex gap-3">
        <button onclick="cancelFeynman()" class="rounded-xl px-3 py-3 text-sm font-bold text-slate-400 hover:bg-slate-800">Todavía no</button>
        <button onclick="confirmFeynman()" class="flex flex-1 items-center justify-center gap-2 rounded-xl bg-mint px-4 py-3 font-black text-slate-950 hover:bg-emerald-300">
          <i data-lucide="check-circle-2" class="h-4 w-4"></i>
          Sí, lo domino
        </button>
      </div>
    </div>
  </div>

  <div id="resetModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-950/80 p-4 backdrop-blur-sm">
    <div class="w-full max-w-md rounded-3xl border border-rose-900/70 bg-slate-900 p-6 shadow-2xl">
      <div class="mb-4 flex items-center gap-3">
        <div class="grid h-11 w-11 place-items-center rounded-2xl bg-rose-500/15 text-rose-300">
          <i data-lucide="triangle-alert" class="h-6 w-6"></i>
        </div>
        <h2 class="text-xl font-black text-white">¿Resetear todo?</h2>
      </div>

      <p class="text-sm leading-relaxed text-slate-300">
        Se borrarán sesiones, fechas, recursos, progreso, errores y notas guardadas en este navegador. Esta acción no se puede deshacer.
      </p>

      <div class="mt-6 flex justify-end gap-3">
        <button onclick="closeResetModal()" class="rounded-xl px-4 py-3 text-sm font-bold text-slate-400 hover:bg-slate-800">Cancelar</button>
        <button onclick="resetData()" class="rounded-xl bg-rose-500 px-4 py-3 text-sm font-black text-white hover:bg-rose-400">Sí, resetear</button>
      </div>
    </div>
  </div>

  <div id="toast" class="pointer-events-none fixed left-1/2 top-5 z-[70] hidden w-[calc(100%-2rem)] max-w-md -translate-x-1/2 rounded-2xl border border-slate-700 bg-slate-900 px-4 py-3 text-sm font-semibold text-white shadow-2xl"></div>

  <script>
    const STORAGE_KEY = "finaltrack_ingenieria_v2";
    const DAY_MS = 24 * 60 * 60 * 1000;

    const SUBJECT_PRESETS = [
      { name: "Costos y Presupuesto", year: "3er Año" },
      { name: "Estática y Resistencia de Materiales", year: "3er Año" },
      { name: "Investigación Operativa", year: "4to Año" },
      { name: "Manejo de Materiales y Distribución de Planta", year: "5to Año" }
    ];

    let state;
    let activeView = "dashboard";
    let activeSubjectId = "";
    let heatmapMonth = localDateKey(new Date()).slice(0, 7);

    let studyChart;
    let comparisonChart;
    let timerInterval;
    let finalTimerInterval;
    let rouletteInterval;

    let pendingQualitySession = null;
    let pendingFeynman = null;
    let qualityDraft = { focus: 4, friction: "fluid" };

    function uid() {
      if (window.crypto && typeof window.crypto.randomUUID === "function") {
        return window.crypto.randomUUID();
      }
      return "id-" + Date.now().toString(36) + "-" + Math.random().toString(36).slice(2);
    }

    function localDateKey(date) {
      const offset = date.getTimezoneOffset();
      return new Date(date.getTime() - offset * 60000).toISOString().slice(0, 10);
    }

    function parseLocalDate(dateString) {
      return new Date(dateString + "T12:00:00");
    }

    function createUnits(count, prefix = "Unidad") {
      return Array.from({ length: count }, (_, index) => ({
        id: uid(),
        title: `${prefix} ${index + 1}`,
        completed: false,
        mastery: "review",
        priority: "medium",
        feynmanNote: ""
      }));
    }

    function createFinals() {
      return Array.from({ length: 5 }, (_, index) => ({
        id: uid(),
        title: `Final ${index + 1}`,
        completed: false,
        grade: "",
        errorCause: "",
        elapsedSeconds: 0,
        timerRunning: false,
        timerStartedAt: null
      }));
    }

    function createDefaultState() {
      const subjects = SUBJECT_PRESETS.map((preset) => ({
        id: uid(),
        name: preset.name,
        year: preset.year,
        examDate: "",
        targetHours: 60,
        theory: createUnits(15),
        practice: createUnits(15),
        finals: createFinals(),
        resources: [],
        criticalErrors: [],
        notes: ""
      }));

      return {
        version: 2,
        subjects,
        sessions: [],
        settings: {
          focus: 25,
          shortBreak: 5,
          longBreak: 15
        },
        timer: {
          mode: "pomodoro",
          phase: "focus",
          selectedSubjectId: subjects[0].id,
          selectedType: "theory",
          running: false,
          runStartedAt: null,
          remainingSeconds: 25 * 60,
          elapsedSeconds: 0,
          sessionInitialSeconds: 25 * 60
        },
        roulette: {
          subjectId: null,
          itemId: null,
          itemType: null,
          title: "",
          prompt: "",
          running: false,
          startedAt: null,
          remainingSeconds: 300
        }
      };
    }

    function normalizeUnit(raw, fallbackTitle) {
      return {
        id: raw?.id || uid(),
        title: String(raw?.title || fallbackTitle),
        completed: Boolean(raw?.completed),
        mastery: ["review", "process", "mastered"].includes(raw?.mastery) ? raw.mastery : "review",
        priority: ["high", "medium", "low"].includes(raw?.priority) ? raw.priority : "medium",
        feynmanNote: String(raw?.feynmanNote || "")
      };
    }

    function normalizeFinal(raw, fallbackTitle) {
      return {
        id: raw?.id || uid(),
        title: String(raw?.title || fallbackTitle),
        completed: Boolean(raw?.completed),
        grade: raw?.grade === undefined || raw?.grade === null ? "" : String(raw.grade),
        errorCause: ["concept", "calculation", "time"].includes(raw?.errorCause) ? raw.errorCause : "",
        elapsedSeconds: Math.max(0, Number(raw?.elapsedSeconds) || 0),
        timerRunning: Boolean(raw?.timerRunning),
        timerStartedAt: Number(raw?.timerStartedAt) || null
      };
    }

    function normalizeState(raw) {
      const fallback = createDefaultState();

      if (!raw || !Array.isArray(raw.subjects) || raw.subjects.length === 0) {
        return fallback;
      }

      const subjects = raw.subjects.map((subject, subjectIndex) => {
        const preset = SUBJECT_PRESETS[subjectIndex] || {
          name: `Materia ${subjectIndex + 1}`,
          year: "Ingeniería"
        };

        return {
          id: subject.id || uid(),
          name: String(subject.name || preset.name),
          year: String(subject.year || preset.year),
          examDate: /^\d{4}-\d{2}-\d{2}$/.test(subject.examDate || "") ? subject.examDate : "",
          targetHours: Math.max(1, Number(subject.targetHours) || 60),
          theory: Array.isArray(subject.theory) && subject.theory.length
            ? subject.theory.map((unit, index) => normalizeUnit(unit, `Unidad ${index + 1}`))
            : createUnits(15),
          practice: Array.isArray(subject.practice) && subject.practice.length
            ? subject.practice.map((unit, index) => normalizeUnit(unit, `Unidad ${index + 1}`))
            : createUnits(15),
          finals: Array.isArray(subject.finals) && subject.finals.length
            ? subject.finals.map((finalItem, index) => normalizeFinal(finalItem, `Final ${index + 1}`))
            : createFinals(),
          resources: Array.isArray(subject.resources)
            ? subject.resources.map((resource) => ({
                id: resource.id || uid(),
                name: String(resource.name || "Recurso"),
                url: String(resource.url || "")
              }))
            : [],
          criticalErrors: Array.isArray(subject.criticalErrors)
            ? subject.criticalErrors.map((error) => ({
                id: error.id || uid(),
                text: String(error.text || "")
              })).filter((error) => error.text.trim())
            : [],
          notes: String(subject.notes || "")
        };
      });

      const validSubjectIds = new Set(subjects.map((subject) => subject.id));
      const settings = {
        focus: Math.max(1, Number(raw.settings?.focus) || 25),
        shortBreak: Math.max(1, Number(raw.settings?.shortBreak) || 5),
        longBreak: Math.max(1, Number(raw.settings?.longBreak) || 15)
      };

      const timerMode = raw.timer?.mode === "free" ? "free" : "pomodoro";
      const timerPhase = raw.timer?.phase === "break" ? "break" : "focus";
      const selectedSubjectId = validSubjectIds.has(raw.timer?.selectedSubjectId)
        ? raw.timer.selectedSubjectId
        : subjects[0].id;

      return {
        version: 2,
        subjects,
        sessions: Array.isArray(raw.sessions)
          ? raw.sessions
              .filter((session) => validSubjectIds.has(session.subjectId))
              .map((session) => ({
                id: session.id || uid(),
                date: /^\d{4}-\d{2}-\d{2}$/.test(session.date || "") ? session.date : localDateKey(new Date()),
                subjectId: session.subjectId,
                type: ["theory", "practice", "final"].includes(session.type) ? session.type : "theory",
                minutes: Math.max(1, Number(session.minutes) || 1),
                focus: Math.min(5, Math.max(1, Number(session.focus) || 3)),
                friction: ["fluid", "doubts", "blocked"].includes(session.friction) ? session.friction : "doubts",
                notes: String(session.notes || ""),
                source: String(session.source || "Manual"),
                createdAt: Number(session.createdAt) || Date.now()
              }))
          : [],
        settings,
        timer: {
          mode: timerMode,
          phase: timerPhase,
          selectedSubjectId,
          selectedType: ["theory", "practice", "final"].includes(raw.timer?.selectedType) ? raw.timer.selectedType : "theory",
          running: Boolean(raw.timer?.running),
          runStartedAt: Number(raw.timer?.runStartedAt) || null,
          remainingSeconds: Math.max(0, Number(raw.timer?.remainingSeconds) || settings.focus * 60),
          elapsedSeconds: Math.max(0, Number(raw.timer?.elapsedSeconds) || 0),
          sessionInitialSeconds: Math.max(0, Number(raw.timer?.sessionInitialSeconds) || settings.focus * 60)
        },
        roulette: {
          subjectId: validSubjectIds.has(raw.roulette?.subjectId) ? raw.roulette.subjectId : null,
          itemId: raw.roulette?.itemId || null,
          itemType: ["theory", "practice"].includes(raw.roulette?.itemType) ? raw.roulette.itemType : null,
          title: String(raw.roulette?.title || ""),
          prompt: String(raw.roulette?.prompt || ""),
          running: Boolean(raw.roulette?.running),
          startedAt: Number(raw.roulette?.startedAt) || null,
          remainingSeconds: Math.max(0, Number(raw.roulette?.remainingSeconds) || 300)
        }
      };
    }

    function loadState() {
      try {
        const saved = JSON.parse(localStorage.getItem(STORAGE_KEY));
        return normalizeState(saved);
      } catch (_) {
        return createDefaultState();
      }
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (_) {
        toast("No se pudo guardar localmente en este navegador.", "error");
      }
    }

    function escapeHtml(value = "") {
      const node = document.createElement("div");
      node.textContent = value;
      return node.innerHTML;
    }

    function escapeAttribute(value = "") {
      return String(value)
        .replaceAll("&", "&amp;")
        .replaceAll('"', "&quot;")
        .replaceAll("<", "&lt;")
        .replaceAll(">", "&gt;");
    }

    function safeUrl(value) {
      try {
        const url = new URL(value);
        return ["http:", "https:"].includes(url.protocol) ? url.href : "";
      } catch (_) {
        return "";
      }
    }

    function formatMinutes(minutes) {
      const total = Math.round(Number(minutes) || 0);
      const hours = Math.floor(total / 60);
      const mins = total % 60;

      if (hours && mins) return `${hours} h ${mins} min`;
      if (hours) return `${hours} h`;
      return `${mins} min`;
    }

    function formatHoursDecimal(minutes) {
      const value = (Number(minutes) || 0) / 60;
      return value % 1 === 0 ? `${value} h` : `${value.toFixed(1).replace(".", ",")} h`;
    }

    function formatClock(seconds) {
      const safeSeconds = Math.max(0, Math.floor(seconds || 0));
      const minutes = Math.floor(safeSeconds / 60).toString().padStart(2, "0");
      const rest = (safeSeconds % 60).toString().padStart(2, "0");
      return `${minutes}:${rest}`;
    }

    function formatDate(dateString) {
      if (!dateString) return "Sin fecha";
      return parseLocalDate(dateString).toLocaleDateString("es-AR", {
        weekday: "short",
        day: "numeric",
        month: "short",
        year: "numeric"
      });
    }

    function typeLabel(type) {
      return {
        theory: "Teoría",
        practice: "Práctica",
        final: "Examen final"
      }[type] || "Estudio";
    }

    function frictionLabel(friction) {
      return {
        fluid: "Fluido",
        doubts: "Con dudas",
        blocked: "Bloqueado"
      }[friction] || "Con dudas";
    }

    function frictionColor(friction) {
      return {
        fluid: "text-emerald-300 bg-emerald-950/50 border-emerald-900/70",
        doubts: "text-amber-300 bg-amber-950/40 border-amber-900/70",
        blocked: "text-rose-300 bg-rose-950/40 border-rose-900/70"
      }[friction] || "text-slate-300 bg-slate-800 border-slate-700";
    }

    function getSubject(subjectId) {
      return state.subjects.find((subject) => subject.id === subjectId);
    }

    function activeSubject() {
      return getSubject(activeSubjectId) || state.subjects[0];
    }

    function getUnit(subjectId, type, itemId) {
      const subject = getSubject(subjectId);
      if (!subject || !["theory", "practice"].includes(type)) return null;
      return subject[type].find((unit) => unit.id === itemId) || null;
    }

    function getFinal(subjectId, finalId) {
      const subject = getSubject(subjectId);
      if (!subject) return null;
      return subject.finals.find((finalItem) => finalItem.id === finalId) || null;
    }

    function subjectMinutes(subjectId, type = null) {
      return state.sessions
        .filter((session) => session.subjectId === subjectId && (!type || session.type === type))
        .reduce((sum, session) => sum + Number(session.minutes), 0);
    }

    function totalMinutes() {
      return state.sessions.reduce((sum, session) => sum + Number(session.minutes), 0);
    }

    function todayMinutes() {
      const today = localDateKey(new Date());
      return state.sessions
        .filter((session) => session.date === today)
        .reduce((sum, session) => sum + Number(session.minutes), 0);
    }

    function weekMinutes() {
      const now = new Date();
      const monday = new Date(now);
      const weekday = now.getDay() || 7;
      monday.setDate(now.getDate() - weekday + 1);
      monday.setHours(0, 0, 0, 0);

      return state.sessions
        .filter((session) => parseLocalDate(session.date) >= monday)
        .reduce((sum, session) => sum + Number(session.minutes), 0);
    }

    function nominalProgress(subject) {
      const items = [...subject.theory, ...subject.practice, ...subject.finals];
      if (!items.length) return 0;
      return Math.round((items.filter((item) => item.completed).length / items.length) * 100);
    }

    function weightedProgress(subject) {
      const units = [...subject.theory, ...subject.practice];
      if (!units.length) return 0;

      const weights = { high: 3, medium: 2, low: 1 };
      const totalWeight = units.reduce((sum, unit) => sum + weights[unit.priority], 0);
      const completeWeight = units
        .filter((unit) => unit.completed)
        .reduce((sum, unit) => sum + weights[unit.priority], 0);

      return Math.round((completeWeight / totalWeight) * 100);
    }

    function remainingTasks(subject) {
      return [...subject.theory, ...subject.practice, ...subject.finals].filter((item) => !item.completed).length;
    }

    function examPlan(subject) {
      if (!subject.examDate) {
        return {
          days: null,
          label: "Definí una fecha",
          hoursDay: null,
          unitsDay: null
        };
      }

      const today = new Date();
      today.setHours(0, 0, 0, 0);

      const target = parseLocalDate(subject.examDate);
      target.setHours(0, 0, 0, 0);

      const rawDays = Math.ceil((target - today) / DAY_MS);

      if (rawDays < 0) {
        return {
          days: rawDays,
          label: "Fecha pasada",
          hoursDay: null,
          unitsDay: null
        };
      }

      const availableDays = Math.max(1, rawDays);
      const remainingMinutes = Math.max(0, subject.targetHours * 60 - subjectMinutes(subject.id));
      const pendingTasks = remainingTasks(subject);

      return {
        days: rawDays,
        label: rawDays === 0 ? "Es hoy" : `${rawDays} día${rawDays === 1 ? "" : "s"}`,
        hoursDay: remainingMinutes / 60 / availableDays,
        unitsDay: pendingTasks / availableDays
      };
    }

    function masteryMeta(mastery) {
      return {
        review: { label: "🔴 Por repasar", color: "text-rose-300", dot: "bg-rose-400" },
        process: { label: "🟡 En proceso", color: "text-amber-300", dot: "bg-amber-400" },
        mastered: { label: "🟢 Dominado", color: "text-emerald-300", dot: "bg-emerald-400" }
      }[mastery] || { label: "🔴 Por repasar", color: "text-rose-300", dot: "bg-rose-400" };
    }

    function priorityMeta(priority) {
      return {
        high: { label: "Alta", color: "text-rose-300" },
        medium: { label: "Media", color: "text-amber-300" },
        low: { label: "Baja", color: "text-sky-300" }
      }[priority] || { label: "Media", color: "text-amber-300" };
    }

    function renderIcons() {
      lucide.createIcons();
    }

    function toast(message, type = "info") {
      const toastNode = document.getElementById("toast");
      toastNode.textContent = message;
      toastNode.className =
        "pointer-events-none fixed left-1/2 top-5 z-[70] w-[calc(100%-2rem)] max-w-md -translate-x-1/2 rounded-2xl border px-4 py-3 text-sm font-semibold text-white shadow-2xl " +
        (type === "error"
          ? "border-rose-800 bg-rose-950"
          : type === "success"
            ? "border-emerald-800 bg-emerald-950"
            : "border-sky-800 bg-slate-900");

      clearTimeout(window.toastTimeout);
      window.toastTimeout = setTimeout(() => {
        toastNode.classList.add("hidden");
      }, 3200);
    }

    function renderSubjectSelects() {
      const timerSelect = document.getElementById("timerSubject");
      const manualSelect = document.getElementById("manualSubject");
      const filterSelect = document.getElementById("sessionFilter");

      const options = state.subjects
        .map((subject) => `<option value="${subject.id}">${escapeHtml(subject.name)}</option>`)
        .join("");

      timerSelect.innerHTML = options;
      manualSelect.innerHTML = options;

      if (!getSubject(state.timer.selectedSubjectId)) {
        state.timer.selectedSubjectId = state.subjects[0].id;
      }

      timerSelect.value = state.timer.selectedSubjectId;
      document.getElementById("timerType").value = state.timer.selectedType;
      manualSelect.value = state.timer.selectedSubjectId;

      const currentFilter = filterSelect.value || "all";
      filterSelect.innerHTML = `<option value="all">Todas las materias</option>${options}`;
      filterSelect.value = currentFilter === "all" || getSubject(currentFilter) ? currentFilter : "all";
    }

    function switchView(view) {
      activeView = view;

      const titles = {
        dashboard: ["Plan intensivo", "Dashboard de preparación"],
        focus: ["Concentración", "Sesión de enfoque"],
        subjects: ["Control temático", "Materias y simulacros"],
        sessions: ["Registro de tiempo", "Bitácora de estudio"]
      };

      document.getElementById("pageKicker").textContent = titles[view][0];
      document.getElementById("pageTitle").textContent = titles[view][1];

      document.querySelectorAll(".view-section").forEach((section) => {
        section.classList.add("hidden");
      });
      document.getElementById(`${view}View`).classList.remove("hidden");

      document.querySelectorAll("[data-nav]").forEach((button) => {
        button.classList.toggle("active", button.dataset.nav === view);
      });

      if (view === "dashboard") renderDashboard();
      if (view === "subjects") renderSubjects();
      if (view === "sessions") renderSessions();
      if (view === "focus") renderTimerUI();

      renderIcons();
    }

    function openSubject(subjectId) {
      activeSubjectId = subjectId;
      switchView("subjects");
    }

    function renderDashboard() {
      const topSubjects = state.subjects.map((subject) => {
        const plan = examPlan(subject);
        const progress = nominalProgress(subject);
        const weighted = weightedProgress(subject);

        return `
          <button onclick="openSubject('${subject.id}')" class="group rounded-2xl border border-slate-800 bg-slate-900/80 p-4 text-left transition hover:-translate-y-0.5 hover:border-sky-800 hover:bg-slate-900">
            <div class="mb-3 flex items-start justify-between gap-3">
              <div class="min-w-0">
                <p class="truncate text-sm font-black text-white">${escapeHtml(subject.name)}</p>
                <p class="mt-1 text-xs text-slate-500">${subject.year} · ${formatHoursDecimal(subjectMinutes(subject.id))}</p>
              </div>
              <span class="rounded-lg bg-sky-500/10 px-2 py-1 text-xs font-black text-sky-300">${progress}%</span>
            </div>

            <div class="mb-3 h-2 overflow-hidden rounded-full bg-slate-800">
              <div class="h-full rounded-full bg-gradient-to-r from-sky-500 to-cyan-300" style="width:${progress}%"></div>
            </div>

            <div class="flex items-center justify-between text-xs">
              <span class="text-slate-500">Ponderado: <strong class="text-amber-300">${weighted}%</strong></span>
              <span class="${plan.days === null ? "text-slate-500" : plan.days < 0 ? "text-rose-300" : "text-mint"}">${plan.label}</span>
            </div>
          </button>
        `;
      }).join("");

      const recentSessions = [...state.sessions]
        .sort((a, b) => b.createdAt - a.createdAt)
        .slice(0, 5);

      document.getElementById("dashboardView").innerHTML = `
        <div class="mb-6 grid gap-3 sm:grid-cols-3">
          ${metricCard("Hoy", formatMinutes(todayMinutes()), "sun", "text-amber-300")}
          ${metricCard("Esta semana", formatMinutes(weekMinutes()), "calendar-days", "text-sky-300")}
          ${metricCard("Histórico", formatMinutes(totalMinutes()), "clock-3", "text-mint")}
        </div>

        <div class="mb-6 grid gap-3 sm:grid-cols-2 xl:grid-cols-4">
          ${topSubjects}
        </div>

        <div class="mb-6 grid gap-6 xl:grid-cols-5">
          <div class="rounded-3xl border border-slate-800 bg-slate-900/85 p-5 md:p-6 xl:col-span-2">
            <div class="mb-5 flex items-center justify-between">
              <div>
                <p class="text-xs font-bold uppercase tracking-[0.16em] text-sky-400">Distribución</p>
                <h2 class="mt-1 text-lg font-black text-white">Horas por materia</h2>
              </div>
              <i data-lucide="pie-chart" class="h-5 w-5 text-slate-500"></i>
            </div>
            <div class="h-64"><canvas id="studyChart"></canvas></div>
          </div>

          <div class="rounded-3xl border border-slate-800 bg-slate-900/85 p-5 md:p-6 xl:col-span-3">
            <div class="mb-5 flex items-center justify-between">
              <div>
                <p class="text-xs font-bold uppercase tracking-[0.16em] text-sky-400">Comparador</p>
                <h2 class="mt-1 text-lg font-black text-white">Teoría vs. práctica</h2>
              </div>
              <i data-lucide="bar-chart-3" class="h-5 w-5 text-slate-500"></i>
            </div>
            <div class="h-64"><canvas id="comparisonChart"></canvas></div>
          </div>
        </div>

        <div class="mb-6 grid gap-6 xl:grid-cols-5">
          <div class="rounded-3xl border border-slate-800 bg-slate-900/85 p-5 md:p-6 xl:col-span-3">
            <div class="mb-5 flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between">
              <div>
                <p class="text-xs font-bold uppercase tracking-[0.16em] text-sky-400">Consistencia</p>
                <h2 class="mt-1 text-lg font-black text-white">Mapa de calor mensual</h2>
              </div>
              <input id="heatmapMonth" type="month" value="${heatmapMonth}" onchange="changeHeatmapMonth(this.value)" class="rounded-xl border border-slate-700 bg-slate-950 px-3 py-2 text-sm text-white outline-none focus:border-sky-500" />
            </div>
            <div id="heatmap" class="overflow-x-auto"></div>
          </div>

          <div class="rounded-3xl border border-slate-800 bg-slate-900/85 p-5 md:p-6 xl:col-span-2">
            <div class="mb-5 flex items-center justify-between">
              <div>
                <p class="text-xs font-bold uppercase tracking-[0.16em] text-sky-400">Próximo paso</p>
                <h2 class="mt-1 text-lg font-black text-white">Ritmo de examen</h2>
              </div>
              <i data-lucide="flag" class="h-5 w-5 text-slate-500"></i>
            </div>
            <div class="space-y-3">
              ${state.subjects.map((subject) => {
                const plan = examPlan(subject);
                return `
                  <button onclick="openSubject('${subject.id}')" class="block w-full rounded-2xl border border-slate-800 bg-slate-950/60 p-3 text-left hover:border-sky-700">
                    <div class="flex items-center justify-between gap-3">
                      <span class="truncate text-sm font-bold text-slate-200">${escapeHtml(subject.name)}</span>
                      <span class="shrink-0 text-xs font-black ${plan.days === null ? "text-slate-500" : plan.days < 0 ? "text-rose-300" : "text-mint"}">${plan.label}</span>
                    </div>
                    <div class="mt-2 flex gap-4 text-xs text-slate-500">
                      <span>${plan.hoursDay === null ? "Sin ritmo definido" : `${plan.hoursDay.toFixed(1).replace(".", ",")} h/día`}</span>
                      <span>${plan.unitsDay === null ? "" : `${plan.unitsDay.toFixed(1).replace(".", ",")} tareas/día`}</span>
                    </div>
                  </button>
                `;
              }).join("")}
            </div>
          </div>
        </div>

        <div class="grid gap-6 xl:grid-cols-5">
          <div class="rounded-3xl border border-slate-800 bg-slate-900/85 p-5 md:p-6 xl:col-span-3">
            <div class="mb-5 flex items-center justify-between">
              <div>
                <p class="text-xs font-bold uppercase tracking-[0.16em] text-sky-400">Reciente</p>
                <h2 class="mt-1 text-lg font-black text-white">Últimas sesiones</h2>
              </div>
              <button onclick="switchView('sessions')" class="text-sm font-bold text-sky-300 hover:text-sky-200">Ver historial</button>
            </div>

            <div class="space-y-3">
              ${recentSessions.length ? recentSessions.map(renderRecentSession).join("") : emptyState("Todavía no registraste sesiones.", "timer")}
            </div>
          </div>

          <div class="rounded-3xl border border-sky-900/70 bg-gradient-to-br from-sky-950/60 to-slate-900 p-5 md:p-6 xl:col-span-2">
            <div class="mb-4 flex h-11 w-11 items-center justify-center rounded-2xl bg-sky-500/15 text-sky-300">
              <i data-lucide="zap" class="h-6 w-6"></i>
            </div>
            <h2 class="text-xl font-black text-white">¿Qué estudiás ahora?</h2>
            <p class="mt-2 text-sm leading-relaxed text-slate-400">Elegí una materia, bloqueá distractores y registrá tu calidad al terminar.</p>
            <button onclick="switchView('focus')" class="mt-5 flex w-full items-center justify-center gap-2 rounded-xl bg-sky-500 px-4 py-3 font-black text-slate-950 hover:bg-sky-400">
              <i data-lucide="play" class="h-4 w-4"></i>
              Iniciar sesión
            </button>
          </div>
        </div>
      `;

      renderHeatmap();
      renderCharts();
      renderIcons();
    }

    function metricCard(label, value, icon, color) {
      return `
        <div class="rounded-2xl border border-slate-800 bg-slate-900/85 p-4 md:p-5">
          <div class="flex items-start justify-between">
            <div>
              <p class="text-sm font-medium text-slate-500">${label}</p>
              <p class="mt-2 text-2xl font-black text-white md:text-3xl">${value}</p>
            </div>
            <i data-lucide="${icon}" class="h-5 w-5 ${color}"></i>
          </div>
        </div>
      `;
    }

    function renderRecentSession(session) {
      const subject = getSubject(session.subjectId);
      return `
        <div class="flex items-center justify-between gap-3 rounded-2xl border border-slate-800 bg-slate-950/55 px-4 py-3">
          <div class="min-w-0">
            <p class="truncate text-sm font-bold text-slate-200">${escapeHtml(subject?.name || "Materia")}</p>
            <p class="mt-1 truncate text-xs text-slate-500">${formatDate(session.date)} · ${typeLabel(session.type)}${session.notes ? ` · ${escapeHtml(session.notes)}` : ""}</p>
          </div>
          <div class="shrink-0 text-right">
            <p class="font-black text-mint">${formatMinutes(session.minutes)}</p>
            <p class="mt-1 text-xs text-amber-300">${"★".repeat(session.focus)}${"☆".repeat(5 - session.focus)}</p>
          </div>
        </div>
      `;
    }

    function emptyState(text, icon) {
      return `
        <div class="rounded-2xl border border-dashed border-slate-700 p-6 text-center">
          <i data-lucide="${icon}" class="mx-auto mb-3 h-6 w-6 text-slate-600"></i>
          <p class="text-sm text-slate-500">${text}</p>
        </div>
      `;
    }

    function renderCharts() {
      const studyCanvas = document.getElementById("studyChart");
      const comparisonCanvas = document.getElementById("comparisonChart");

      if (!studyCanvas || !comparisonCanvas) return;

      if (studyChart) studyChart.destroy();
      if (comparisonChart) comparisonChart.destroy();

      const labels = state.subjects.map((subject) => subject.name);
      const palette = ["#38bdf8", "#818cf8", "#34d399", "#fbbf24"];

      studyChart = new Chart(studyCanvas, {
        type: "doughnut",
        data: {
          labels,
          datasets: [{
            data: state.subjects.map((subject) => +(subjectMinutes(subject.id) / 60).toFixed(2)),
            backgroundColor: palette,
            borderColor: "#0f172a",
            borderWidth: 4,
            hoverOffset: 6
          }]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          cutout: "64%",
          plugins: {
            legend: {
              position: "bottom",
              labels: {
                color: "#94a3b8",
                boxWidth: 10,
                boxHeight: 10,
                padding: 14,
                font: { size: 11 }
              }
            },
            tooltip: {
              callbacks: {
                label: (context) => `${context.label}: ${context.raw.toFixed(1).replace(".", ",")} h`
              }
            }
          }
        }
      });

      comparisonChart = new Chart(comparisonCanvas, {
        type: "bar",
        data: {
          labels: state.subjects.map((subject) => subject.name.replace(" y ", " y\n")),
          datasets: [
            {
              label: "Teoría",
              data: state.subjects.map((subject) => +(subjectMinutes(subject.id, "theory") / 60).toFixed(2)),
              backgroundColor: "#38bdf8",
              borderRadius: 7,
              borderSkipped: false
            },
            {
              label: "Práctica",
              data: state.subjects.map((subject) => +(subjectMinutes(subject.id, "practice") / 60).toFixed(2)),
              backgroundColor: "#34d399",
              borderRadius: 7,
              borderSkipped: false
            },
            {
              label: "Final",
              data: state.subjects.map((subject) => +(subjectMinutes(subject.id, "final") / 60).toFixed(2)),
              backgroundColor: "#fbbf24",
              borderRadius: 7,
              borderSkipped: false
            }
          ]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: {
            legend: {
              labels: {
                color: "#94a3b8",
                boxWidth: 10,
                boxHeight: 10,
                font: { size: 11 }
              }
            },
            tooltip: {
              callbacks: {
                label: (context) => `${context.dataset.label}: ${context.raw.toFixed(1).replace(".", ",")} h`
              }
            }
          },
          scales: {
            x: {
              stacked: true,
              ticks: { color: "#94a3b8", font: { size: 10 } },
              grid: { display: false }
            },
            y: {
              stacked: true,
              beginAtZero: true,
              ticks: {
                color: "#94a3b8",
                callback: (value) => `${value} h`
              },
              grid: { color: "#1e293b" }
            }
          }
        }
      });
    }

    function changeHeatmapMonth(month) {
      heatmapMonth = month;
      renderHeatmap();
    }

    function renderHeatmap() {
      const container = document.getElementById("heatmap");
      if (!container) return;

      const [year, month] = heatmapMonth.split("-").map(Number);
      if (!year || !month) return;

      const first = new Date(year, month - 1, 1);
      const daysInMonth = new Date(year, month, 0).getDate();
      const firstOffset = (first.getDay() + 6) % 7;

      const minutesByDate = {};
      state.sessions.forEach((session) => {
        if (session.date.startsWith(heatmapMonth)) {
          minutesByDate[session.date] = (minutesByDate[session.date] || 0) + Number(session.minutes);
        }
      });

      const maxMinutes = Math.max(...Object.values(minutesByDate), 1);
      const weekdayLabels = ["L", "M", "X", "J", "V", "S", "D"];

      let cells = "";
      for (let index = 0; index < firstOffset; index++) {
        cells += `<div></div>`;
      }

      for (let day = 1; day <= daysInMonth; day++) {
        const key = `${year}-${String(month).padStart(2, "0")}-${String(day).padStart(2, "0")}`;
        const minutes = minutesByDate[key] || 0;
        const ratio = minutes / maxMinutes;
        const level = minutes === 0 ? 0 : ratio > 0.75 ? 4 : ratio > 0.45 ? 3 : ratio > 0.20 ? 2 : 1;

        cells += `
          <div title="${formatDate(key)} · ${formatMinutes(minutes)}" class="heat-${level} grid aspect-square min-h-8 place-items-center rounded-md text-[10px] font-bold ${minutes ? "text-slate-950" : "text-slate-500"}">
            ${day}
          </div>
        `;
      }

      container.innerHTML = `
        <div class="min-w-[340px]">
          <div class="mb-2 grid grid-cols-7 gap-1 text-center text-[10px] font-bold text-slate-500">
            ${weekdayLabels.map((day) => `<div>${day}</div>`).join("")}
          </div>
          <div class="grid grid-cols-7 gap-1">${cells}</div>
          <div class="mt-4 flex items-center justify-end gap-2 text-[10px] text-slate-500">
            <span>Menos</span>
            <span class="heat-0 h-3 w-3 rounded-sm"></span>
            <span class="heat-1 h-3 w-3 rounded-sm"></span>
            <span class="heat-2 h-3 w-3 rounded-sm"></span>
            <span class="heat-3 h-3 w-3 rounded-sm"></span>
            <span class="heat-4 h-3 w-3 rounded-sm"></span>
            <span>Más</span>
          </div>
        </div>
      `;
    }

    function renderSubjects() {
      if (!getSubject(activeSubjectId)) activeSubjectId = state.subjects[0].id;

      document.getElementById("subjectTabs").innerHTML = state.subjects.map((subject) => `
        <button onclick="selectSubject('${subject.id}')" class="tab-btn ${subject.id === activeSubjectId ? "active" : ""} shrink-0 rounded-xl border border-slate-700 bg-slate-900 px-4 py-2.5 text-sm font-bold text-slate-300 transition hover:border-sky-600">
          ${escapeHtml(subject.name)}
        </button>
      `).join("");

      renderSubjectDetail();
      renderIcons();
    }

    function selectSubject(subjectId) {
      activeSubjectId = subjectId;
      renderSubjects();
    }

    function renderSubjectDetail() {
      const subject = activeSubject();
      if (!subject) return;

      const progress = nominalProgress(subject);
      const weighted = weightedProgress(subject);
      const plan = examPlan(subject);

      document.getElementById("subjectDetail").innerHTML = `
        <div class="mb-6 rounded-3xl border border-sky-900/70 bg-gradient-to-br from-sky-950/60 to-slate-900 p-5 md:p-7">
          <div class="flex flex-col gap-5 lg:flex-row lg:items-start lg:justify-between">
            <div>
              <p class="text-xs font-bold uppercase tracking-[0.18em] text-sky-400">${subject.year}</p>
              <h2 class="mt-2 text-2xl font-black tracking-tight text-white md:text-3xl">${escapeHtml(subject.name)}</h2>
              <p class="mt-2 text-sm text-slate-400">${formatHoursDecimal(subjectMinutes(subject.id))} registradas · ${remainingTasks(subject)} tareas pendientes</p>
            </div>

            <div class="w-full rounded-2xl border border-sky-900/70 bg-slate-950/50 p-4 lg:max-w-sm">
              <div class="mb-2 flex items-center justify-between gap-3 text-sm">
                <span class="font-bold text-slate-300">Avance nominal</span>
                <span class="font-black text-sky-300">${progress}%</span>
              </div>
              <div class="h-3 overflow-hidden rounded-full bg-slate-800">
                <div class="h-full rounded-full bg-gradient-to-r from-sky-500 to-cyan-300" style="width:${progress}%"></div>
              </div>
              <div class="mt-3 flex justify-between text-xs">
                <span class="text-slate-500">Avance ponderado de examen</span>
                <span class="font-black text-amber-300">${weighted}%</span>
              </div>
            </div>
          </div>
        </div>

        <div class="mb-6 grid gap-6 xl:grid-cols-5">
          <div class="rounded-3xl border border-slate-800 bg-slate-900/85 p-5 xl:col-span-3">
            <div class="mb-5 flex items-center gap-2">
              <i data-lucide="calendar-clock" class="h-5 w-5 text-sky-400"></i>
              <h3 class="font-black text-white">Objetivo de examen</h3>
            </div>

            <div class="grid gap-4 sm:grid-cols-2">
              <label class="block">
                <span class="mb-2 block text-xs font-bold uppercase tracking-wider text-slate-500">Fecha del examen</span>
                <input type="date" value="${subject.examDate}" onchange="updateExamDate('${subject.id}', this.value)" class="w-full rounded-xl border border-slate-700 bg-slate-950 px-3 py-3 text-white outline-none focus:border-sky-500" />
              </label>

              <label class="block">
                <span class="mb-2 block text-xs font-bold uppercase tracking-wider text-slate-500">Meta total de horas</span>
                <input type="number" min="1" max="1000" value="${subject.targetHours}" onchange="updateTargetHours('${subject.id}', this.value)" class="w-full rounded-xl border border-slate-700 bg-slate-950 px-3 py-3 text-white outline-none focus:border-sky-500" />
              </label>
            </div>

            <div class="mt-5 grid grid-cols-3 gap-3">
              ${planMetric("Cuenta regresiva", plan.label, "calendar")}
              ${planMetric("Ritmo necesario", plan.hoursDay === null ? "—" : `${plan.hoursDay.toFixed(1).replace(".", ",")} h/día`, "clock-3")}
              ${planMetric("Temas diarios", plan.unitsDay === null ? "—" : `${plan.unitsDay.toFixed(1).replace(".", ",")} / día`, "list-todo")}
            </div>
          </div>

          <div class="rounded-3xl border border-rose-900/70 bg-gradient-to-br from-rose-950/45 to-slate-900 p-5 xl:col-span-2">
            <div class="mb-4 flex items-center gap-2 text-rose-300">
              <i data-lucide="siren" class="h-5 w-5"></i>
              <h3 class="font-black">Lista negra de errores</h3>
            </div>
            <p class="mb-4 text-xs leading-relaxed text-slate-400">Leela antes de prácticos, finales y simulacros. Tu error frecuente no puede ser automático.</p>

            <form onsubmit="addCriticalError(event, '${subject.id}')" class="mb-3 flex gap-2">
              <input name="criticalError" required placeholder="Ej.: Olvido convertir kN a N" class="min-w-0 flex-1 rounded-xl border border-rose-900/70 bg-slate-950 px-3 py-2 text-sm text-white outline-none focus:border-rose-400" />
              <button class="grid h-10 w-10 shrink-0 place-items-center rounded-xl bg-rose-500 text-white hover:bg-rose-400">
                <i data-lucide="plus" class="h-4 w-4"></i>
              </button>
            </form>

            <div class="max-h-36 space-y-2 overflow-y-auto pr-1">
              ${subject.criticalErrors.length
                ? subject.criticalErrors.map((error) => `
                  <div class="flex items-start justify-between gap-2 rounded-xl border border-rose-900/50 bg-slate-950/60 px-3 py-2 text-xs text-rose-100">
                    <span class="leading-relaxed">${escapeHtml(error.text)}</span>
                    <button onclick="deleteCriticalError('${subject.id}', '${error.id}')" class="shrink-0 text-rose-400 hover:text-rose-200">
                      <i data-lucide="x" class="h-4 w-4"></i>
                    </button>
                  </div>
                `).join("")
                : `<p class="rounded-xl border border-dashed border-rose-900/60 p-3 text-center text-xs text-slate-500">Todavía no agregaste errores críticos.</p>`}
            </div>
          </div>
        </div>

        <div class="mb-6 grid gap-6 xl:grid-cols-2">
          ${renderUnitSection(subject, "theory", "Teoría", "book-open")}
          ${renderUnitSection(subject, "practice", "Práctica", "calculator")}
        </div>

        <div class="mb-6 rounded-3xl border border-slate-800 bg-slate-900/85 p-5 md:p-6">
          <div class="mb-5 flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between">
            <div>
              <div class="flex items-center gap-2">
                <i data-lucide="file-check-2" class="h-5 w-5 text-amber-300"></i>
                <h3 class="text-lg font-black text-white">Exámenes finales y diagnóstico</h3>
              </div>
              <p class="mt-1 text-sm text-slate-500">Cronometrá, calificá y detectá el error predominante de cada simulacro.</p>
            </div>
            <span class="rounded-full border border-amber-900/70 bg-amber-950/30 px-3 py-1 text-xs font-bold text-amber-300">
              ${subject.finals.filter((finalItem) => finalItem.completed).length}/${subject.finals.length} resueltos
            </span>
          </div>

          <div class="grid gap-4 md:grid-cols-2 xl:grid-cols-5">
            ${subject.finals.map((finalItem, index) => renderFinalCard(subject, finalItem, index)).join("")}
          </div>
        </div>

        <div class="mb-6 grid gap-6 xl:grid-cols-5">
          <div class="rounded-3xl border border-sky-900/70 bg-gradient-to-br from-sky-950/50 to-slate-900 p-5 md:p-6 xl:col-span-3">
            ${renderRoulette(subject)}
          </div>

          <div class="rounded-3xl border border-slate-800 bg-slate-900/85 p-5 md:p-6 xl:col-span-2">
            <div class="mb-4 flex items-center gap-2">
              <i data-lucide="notebook-pen" class="h-5 w-5 text-sky-400"></i>
              <h3 class="font-black text-white">Notas de la materia</h3>
            </div>
            <textarea oninput="saveSubjectNotes('${subject.id}', this.value)" rows="8" placeholder="Ideas clave, dudas, estrategia para el final, temas que no querés olvidar..." class="w-full resize-none rounded-2xl border border-slate-700 bg-slate-950 px-3 py-3 text-sm text-white outline-none focus:border-sky-500">${escapeHtml(subject.notes)}</textarea>
          </div>
        </div>

        <div class="rounded-3xl border border-slate-800 bg-slate-900/85 p-5 md:p-6">
          <div class="mb-5">
            <div class="flex items-center gap-2">
              <i data-lucide="link" class="h-5 w-5 text-sky-400"></i>
              <h3 class="text-lg font-black text-white">Recursos y enlaces</h3>
            </div>
            <p class="mt-1 text-sm text-slate-500">Drive, PDFs, Notion, carpetas de finales o cualquier acceso rápido.</p>
          </div>

          <form onsubmit="addResource(event, '${subject.id}')" class="mb-5 grid gap-3 md:grid-cols-5">
            <input name="resourceName" required placeholder="Nombre del recurso" class="rounded-xl border border-slate-700 bg-slate-950 px-3 py-3 text-sm text-white outline-none focus:border-sky-500 md:col-span-2" />
            <input name="resourceUrl" type="url" required placeholder="https://..." class="rounded-xl border border-slate-700 bg-slate-950 px-3 py-3 text-sm text-white outline-none focus:border-sky-500 md:col-span-2" />
            <button class="rounded-xl bg-sky-500 px-4 py-3 text-sm font-black text-slate-950 hover:bg-sky-400">Agregar</button>
          </form>

          <div class="grid gap-3 md:grid-cols-2 xl:grid-cols-3">
            ${subject.resources.length
              ? subject.resources.map((resource) => renderResource(subject, resource)).join("")
              : `<div class="rounded-2xl border border-dashed border-slate-700 p-5 text-center text-sm text-slate-500 md:col-span-2 xl:col-span-3">Todavía no agregaste recursos para esta materia.</div>`}
          </div>
        </div>
      `;

      updateFinalClocks();
      updateRouletteUI();
      renderIcons();
    }

    function planMetric(label, value, icon) {
      return `
        <div class="rounded-xl border border-slate-800 bg-slate-950/60 p-3">
          <i data-lucide="${icon}" class="mb-2 h-4 w-4 text-sky-400"></i>
          <p class="text-[11px] font-bold uppercase tracking-wide text-slate-500">${label}</p>
          <p class="mt-1 text-sm font-black text-white">${value}</p>
        </div>
      `;
    }

    function renderUnitSection(subject, type, label, icon) {
      const units = subject[type];
      const complete = units.filter((unit) => unit.completed).length;

      return `
        <section class="rounded-3xl border border-slate-800 bg-slate-900/85 p-5">
          <div class="mb-5 flex items-center justify-between gap-3">
            <div class="flex items-center gap-2">
              <i data-lucide="${icon}" class="h-5 w-5 text-sky-400"></i>
              <h3 class="text-lg font-black text-white">${label}</h3>
            </div>
            <span class="rounded-full border border-slate-700 bg-slate-950 px-3 py-1 text-xs font-black text-slate-300">${complete}/${units.length}</span>
          </div>

          <div class="max-h-[560px] space-y-3 overflow-y-auto pr-1">
            ${units.map((unit) => renderUnit(subject, type, unit)).join("")}
          </div>

          <button onclick="addUnit('${subject.id}', '${type}')" class="mt-4 flex w-full items-center justify-center gap-2 rounded-xl border border-dashed border-slate-700 px-3 py-3 text-sm font-bold text-slate-400 transition hover:border-sky-500 hover:text-sky-300">
            <i data-lucide="plus" class="h-4 w-4"></i>
            Agregar unidad
          </button>
        </section>
      `;
    }

    function renderUnit(subject, type, unit) {
      const mastery = masteryMeta(unit.mastery);
      const priority = priorityMeta(unit.priority);

      return `
        <div class="rounded-2xl border border-slate-800 bg-slate-950/55 p-3">
          <div class="mb-3 flex items-start gap-3">
            <input aria-label="Marcar unidad completada" type="checkbox" ${unit.completed ? "checked" : ""} onchange="setUnitCompleted('${subject.id}', '${type}', '${unit.id}', this.checked)" class="mt-1 h-4 w-4 shrink-0 cursor-pointer" />

            <div class="min-w-0 flex-1">
              <input value="${escapeAttribute(unit.title)}" onchange="renameUnit('${subject.id}', '${type}', '${unit.id}', this.value)" class="w-full bg-transparent text-sm font-bold text-slate-200 outline-none ${unit.completed ? "line-through opacity-60" : ""}" />
              <div class="mt-1 flex items-center gap-1.5 text-[11px] ${mastery.color}">
                <span class="h-1.5 w-1.5 rounded-full ${mastery.dot}"></span>
                ${mastery.label}
              </div>
            </div>

            <button onclick="deleteUnit('${subject.id}', '${type}', '${unit.id}')" title="Eliminar unidad" class="rounded-lg p-1.5 text-slate-600 transition hover:bg-rose-950 hover:text-rose-300">
              <i data-lucide="trash-2" class="h-4 w-4"></i>
            </button>
          </div>

          <div class="grid grid-cols-2 gap-2">
            <label class="min-w-0">
              <span class="mb-1 block text-[10px] font-bold uppercase tracking-wide text-slate-600">Dominio</span>
              <select onchange="requestMastery('${subject.id}', '${type}', '${unit.id}', this.value)" class="w-full rounded-lg border border-slate-700 bg-slate-900 px-2 py-2 text-xs font-bold ${mastery.color} outline-none focus:border-sky-500">
                <option value="review" ${unit.mastery === "review" ? "selected" : ""}>🔴 Repasar</option>
                <option value="process" ${unit.mastery === "process" ? "selected" : ""}>🟡 Proceso</option>
                <option value="mastered" ${unit.mastery === "mastered" ? "selected" : ""}>🟢 Dominado</option>
              </select>
            </label>

            <label class="min-w-0">
              <span class="mb-1 block text-[10px] font-bold uppercase tracking-wide text-slate-600">Prioridad</span>
              <select onchange="setUnitPriority('${subject.id}', '${type}', '${unit.id}', this.value)" class="w-full rounded-lg border border-slate-700 bg-slate-900 px-2 py-2 text-xs font-bold ${priority.color} outline-none focus:border-sky-500">
                <option value="high" ${unit.priority === "high" ? "selected" : ""}>Alta</option>
                <option value="medium" ${unit.priority === "medium" ? "selected" : ""}>Media</option>
                <option value="low" ${unit.priority === "low" ? "selected" : ""}>Baja</option>
              </select>
            </label>
          </div>

          ${unit.feynmanNote ? `
            <p class="mt-3 rounded-lg border border-emerald-900/60 bg-emerald-950/25 p-2 text-xs leading-relaxed text-emerald-100">
              <span class="font-bold text-mint">Feynman:</span> ${escapeHtml(unit.feynmanNote)}
            </p>
          ` : ""}
        </div>
      `;
    }

    function renderFinalCard(subject, finalItem, index) {
      const elapsed = getFinalElapsed(finalItem);

      return `
        <div class="rounded-2xl border ${finalItem.completed ? "border-emerald-800/70 bg-emerald-950/20" : "border-slate-800 bg-slate-950/55"} p-3">
          <div class="mb-3 flex items-start justify-between gap-2">
            <label class="flex min-w-0 items-center gap-2">
              <input type="checkbox" ${finalItem.completed ? "checked" : ""} onchange="setFinalCompleted('${subject.id}', '${finalItem.id}', this.checked)" class="h-4 w-4 shrink-0 cursor-pointer" />
              <input value="${escapeAttribute(finalItem.title)}" onchange="renameFinal('${subject.id}', '${finalItem.id}', this.value)" class="min-w-0 w-full bg-transparent text-sm font-black text-white outline-none ${finalItem.completed ? "line-through opacity-60" : ""}" />
            </label>
            <span class="rounded-lg bg-slate-900 px-2 py-1 text-[10px] text-slate-500">#${index + 1}</span>
          </div>

          <div class="mb-3 rounded-xl border border-slate-800 bg-slate-900 p-3 text-center">
            <div data-final-clock="${finalItem.id}" class="font-mono text-2xl font-black text-amber-300">${formatClock(elapsed)}</div>
            <div class="mt-2 flex gap-2">
              <button onclick="toggleFinalTimer('${subject.id}', '${finalItem.id}')" class="flex flex-1 items-center justify-center gap-1 rounded-lg ${finalItem.timerRunning ? "bg-amber-400 text-slate-950" : "bg-slate-800 text-slate-200"} px-2 py-2 text-xs font-black hover:bg-amber-300">
                <i data-lucide="${finalItem.timerRunning ? "pause" : "play"}" class="h-3.5 w-3.5"></i>
                ${finalItem.timerRunning ? "Pausar" : "Cronómetro"}
              </button>
              <button onclick="resetFinalTimer('${subject.id}', '${finalItem.id}')" title="Reiniciar cronómetro" class="grid w-9 place-items-center rounded-lg border border-slate-700 text-slate-400 hover:border-amber-500 hover:text-amber-300">
                <i data-lucide="rotate-ccw" class="h-3.5 w-3.5"></i>
              </button>
            </div>
          </div>

          <label class="mb-2 block">
            <span class="mb-1 block text-[10px] font-bold uppercase tracking-wide text-slate-600">Nota obtenida</span>
            <input type="number" min="0" max="10" step="0.1" value="${escapeAttribute(finalItem.grade)}" onchange="updateFinalField('${subject.id}', '${finalItem.id}', 'grade', this.value)" placeholder="/10" class="w-full rounded-lg border border-slate-700 bg-slate-900 px-2 py-2 text-center text-sm font-black text-white outline-none focus:border-amber-400" />
          </label>

          <label class="block">
            <span class="mb-1 block text-[10px] font-bold uppercase tracking-wide text-slate-600">Error predominante</span>
            <select onchange="updateFinalField('${subject.id}', '${finalItem.id}', 'errorCause', this.value)" class="w-full rounded-lg border border-slate-700 bg-slate-900 px-2 py-2 text-xs text-slate-300 outline-none focus:border-amber-400">
              <option value="" ${!finalItem.errorCause ? "selected" : ""}>Sin registrar</option>
              <option value="concept" ${finalItem.errorCause === "concept" ? "selected" : ""}>Error de concepto</option>
              <option value="calculation" ${finalItem.errorCause === "calculation" ? "selected" : ""}>Falla de cálculo</option>
              <option value="time" ${finalItem.errorCause === "time" ? "selected" : ""}>Falta de tiempo</option>
            </select>
          </label>
        </div>
      `;
    }

    function renderRoulette(subject) {
      const roulette = state.roulette;
      const belongsToSubject = roulette.subjectId === subject.id && roulette.title;

      return `
        <div class="mb-4 flex flex-col gap-3 sm:flex-row sm:items-start sm:justify-between">
          <div>
            <div class="flex items-center gap-2 text-sky-300">
              <i data-lucide="dices" class="h-5 w-5"></i>
              <h3 class="font-black">Ruleta de examen</h3>
            </div>
            <p class="mt-1 text-sm leading-relaxed text-slate-400">Elegí una unidad al azar y planteá el problema sin mirar apuntes durante 5 minutos.</p>
          </div>
          <button onclick="startRoulette('${subject.id}')" class="flex shrink-0 items-center justify-center gap-2 rounded-xl bg-sky-500 px-4 py-3 text-sm font-black text-slate-950 hover:bg-sky-400">
            <i data-lucide="shuffle" class="h-4 w-4"></i>
            Girar ruleta
          </button>
        </div>

        ${subject.criticalErrors.length ? `
          <div class="mb-4 rounded-2xl border border-rose-900/70 bg-rose-950/35 p-3">
            <div class="mb-1 flex items-center gap-2 text-xs font-black text-rose-300">
              <i data-lucide="triangle-alert" class="h-4 w-4"></i>
              RECORDATORIO ANTES DEL SIMULACRO
            </div>
            <p class="text-xs leading-relaxed text-rose-100">${subject.criticalErrors.slice(0, 3).map((error) => escapeHtml(error.text)).join(" · ")}</p>
          </div>
        ` : ""}

        <div id="roulettePanel">
          ${belongsToSubject ? `
            <div class="rounded-2xl border border-sky-800/80 bg-slate-950/65 p-4">
              <div class="mb-3 flex items-center justify-between gap-3">
                <span class="rounded-full bg-sky-500/15 px-3 py-1 text-xs font-black text-sky-300">${roulette.itemType === "practice" ? "EJERCICIO PRÁCTICO" : "UNIDAD TEÓRICA"}</span>
                <span id="rouletteClock" class="font-mono text-2xl font-black text-sky-300">${formatClock(getRouletteSeconds())}</span>
              </div>
              <h4 class="text-lg font-black text-white">${escapeHtml(roulette.title)}</h4>
              <p class="mt-2 text-sm leading-relaxed text-slate-300">${escapeHtml(roulette.prompt)}</p>

              <div class="mt-4 flex gap-2">
                <button onclick="toggleRoulette()" class="flex flex-1 items-center justify-center gap-2 rounded-xl ${roulette.running ? "bg-amber-400 text-slate-950" : "bg-sky-500 text-slate-950"} px-4 py-3 text-sm font-black hover:bg-sky-400">
                  <i data-lucide="${roulette.running ? "pause" : "play"}" class="h-4 w-4"></i>
                  ${roulette.running ? "Pausar" : "Continuar"}
                </button>
                <button onclick="resetRoulette()" title="Descartar simulacro" class="grid w-12 place-items-center rounded-xl border border-slate-700 text-slate-400 hover:border-rose-500 hover:text-rose-300">
                  <i data-lucide="x" class="h-5 w-5"></i>
                </button>
              </div>
            </div>
          ` : `
            <div class="rounded-2xl border border-dashed border-sky-900 bg-slate-950/45 p-5 text-center">
              <i data-lucide="circle-play" class="mx-auto mb-3 h-7 w-7 text-sky-400"></i>
              <p class="text-sm font-bold text-slate-300">Todavía no hay desafío activo.</p>
              <p class="mt-1 text-xs text-slate-500">La ruleta seleccionará una unidad teórica o práctica de esta materia.</p>
            </div>
          `}
        </div>
      `;
    }

    function renderResource(subject, resource) {
      const validUrl = safeUrl(resource.url);

      return `
        <div class="flex items-center justify-between gap-3 rounded-2xl border border-slate-800 bg-slate-950/55 p-3">
          <div class="min-w-0">
            <p class="truncate text-sm font-bold text-slate-200">${escapeHtml(resource.name)}</p>
            <p class="mt-1 truncate text-xs text-slate-500">${escapeHtml(resource.url)}</p>
          </div>
          <div class="flex shrink-0 gap-1">
            ${validUrl ? `
              <a href="${escapeAttribute(validUrl)}" target="_blank" rel="noopener noreferrer" title="Abrir recurso" class="grid h-9 w-9 place-items-center rounded-lg text-sky-300 hover:bg-sky-950">
                <i data-lucide="external-link" class="h-4 w-4"></i>
              </a>
            ` : ""}
            <button onclick="editResource('${subject.id}', '${resource.id}')" title="Editar recurso" class="grid h-9 w-9 place-items-center rounded-lg text-slate-400 hover:bg-slate-800 hover:text-white">
              <i data-lucide="pencil" class="h-4 w-4"></i>
            </button>
            <button onclick="deleteResource('${subject.id}', '${resource.id}')" title="Eliminar recurso" class="grid h-9 w-9 place-items-center rounded-lg text-slate-400 hover:bg-rose-950 hover:text-rose-300">
              <i data-lucide="trash-2" class="h-4 w-4"></i>
            </button>
          </div>
        </div>
      `;
    }

    function updateExamDate(subjectId, value) {
      const subject = getSubject(subjectId);
      if (!subject) return;
      subject.examDate = value;
      saveState();
      renderSubjectDetail();
      renderDashboard();
    }

    function updateTargetHours(subjectId, value) {
      const subject = getSubject(subjectId);
      if (!subject) return;
      subject.targetHours = Math.max(1, Number(value) || 1);
      saveState();
      renderSubjectDetail();
      renderDashboard();
    }

    function saveSubjectNotes(subjectId, value) {
      const subject = getSubject(subjectId);
      if (!subject) return;
      subject.notes = value;
      saveState();
    }

    function addCriticalError(event, subjectId) {
      event.preventDefault();
      const subject = getSubject(subjectId);
      const input = event.currentTarget.elements.criticalError;
      const text = input.value.trim();

      if (!subject || !text) return;

      subject.criticalErrors.push({ id: uid(), text });
      saveState();
      renderSubjectDetail();
      renderTimerCriticalBanner();
    }

    function deleteCriticalError(subjectId, errorId) {
      const subject = getSubject(subjectId);
      if (!subject) return;

      subject.criticalErrors = subject.criticalErrors.filter((error) => error.id !== errorId);
      saveState();
      renderSubjectDetail();
      renderTimerCriticalBanner();
    }

    function addUnit(subjectId, type) {
      const subject = getSubject(subjectId);
      if (!subject || !["theory", "practice"].includes(type)) return;

      const label = type === "theory" ? "Unidad teórica" : "Unidad práctica";
      subject[type].push({
        id: uid(),
        title: `${label} ${subject[type].length + 1}`,
        completed: false,
        mastery: "review",
        priority: "medium",
        feynmanNote: ""
      });

      saveState();
      renderSubjectDetail();
      renderDashboard();
    }

    function deleteUnit(subjectId, type, unitId) {
      const subject = getSubject(subjectId);
      if (!subject) return;

      subject[type] = subject[type].filter((unit) => unit.id !== unitId);
      saveState();
      renderSubjectDetail();
      renderDashboard();
    }

    function renameUnit(subjectId, type, unitId, value) {
      const unit = getUnit(subjectId, type, unitId);
      const cleanValue = value.trim();

      if (!unit || !cleanValue) {
        renderSubjectDetail();
        return;
      }

      unit.title = cleanValue;
      saveState();
    }

    function setUnitCompleted(subjectId, type, unitId, completed) {
      const unit = getUnit(subjectId, type, unitId);
      if (!unit) return;

      unit.completed = completed;
      if (!completed && unit.mastery === "mastered") {
        unit.mastery = "process";
      }

      saveState();
      renderSubjectDetail();
      renderDashboard();
    }

    function setUnitPriority(subjectId, type, unitId, priority) {
      const unit = getUnit(subjectId, type, unitId);
      if (!unit) return;

      unit.priority = priority;
      saveState();
      renderSubjectDetail();
      renderDashboard();
    }

    function requestMastery(subjectId, type, unitId, mastery) {
      const unit = getUnit(subjectId, type, unitId);
      if (!unit) return;

      if (mastery !== "mastered") {
        unit.mastery = mastery;
        saveState();
        renderSubjectDetail();
        return;
      }

      if (unit.mastery === "mastered") return;

      pendingFeynman = { subjectId, type, unitId };
      document.getElementById("feynmanQuestion").textContent =
        `Antes de marcar “${unit.title}” como dominado: ¿podés explicar el principio central en dos oraciones, sin mirar apuntes?`;

      document.getElementById("feynmanAnswer").value = "";
      openModal("feynmanModal");
      renderIcons();
    }

    function cancelFeynman() {
      if (pendingFeynman) {
        const unit = getUnit(pendingFeynman.subjectId, pendingFeynman.type, pendingFeynman.unitId);
        if (unit) unit.mastery = "process";
      }

      pendingFeynman = null;
      closeModal("feynmanModal");
      saveState();
      renderSubjectDetail();
    }

    function confirmFeynman() {
      const answer = document.getElementById("feynmanAnswer").value.trim();

      if (answer.length < 12) {
        toast("Escribí una explicación breve antes de validarlo.", "error");
        return;
      }

      if (!pendingFeynman) return;

      const unit = getUnit(pendingFeynman.subjectId, pendingFeynman.type, pendingFeynman.unitId);
      if (unit) {
        unit.mastery = "mastered";
        unit.completed = true;
        unit.feynmanNote = answer;
      }

      pendingFeynman = null;
      closeModal("feynmanModal");
      saveState();
      renderSubjectDetail();
      renderDashboard();
      toast("Unidad validada como dominada.", "success");
    }

    function setFinalCompleted(subjectId, finalId, completed) {
      const finalItem = getFinal(subjectId, finalId);
      if (!finalItem) return;

      finalItem.completed = completed;
      saveState();
      renderSubjectDetail();
      renderDashboard();
    }

    function renameFinal(subjectId, finalId, value) {
      const finalItem = getFinal(subjectId, finalId);
      const cleanValue = value.trim();

      if (!finalItem || !cleanValue) {
        renderSubjectDetail();
        return;
      }

      finalItem.title = cleanValue;
      saveState();
    }

    function updateFinalField(subjectId, finalId, field, value) {
      const finalItem = getFinal(subjectId, finalId);
      if (!finalItem) return;

      if (field === "grade") {
        const grade = Number(value);
        finalItem.grade = value === "" ? "" : Math.min(10, Math.max(0, grade));
      }

      if (field === "errorCause") {
        finalItem.errorCause = value;
      }

      saveState();
    }

    function getFinalElapsed(finalItem) {
      if (!finalItem.timerRunning || !finalItem.timerStartedAt) {
        return finalItem.elapsedSeconds;
      }

      return finalItem.elapsedSeconds + Math.floor((Date.now() - finalItem.timerStartedAt) / 1000);
    }

    function toggleFinalTimer(subjectId, finalId) {
      const finalItem = getFinal(subjectId, finalId);
      if (!finalItem) return;

      if (finalItem.timerRunning) {
        finalItem.elapsedSeconds = getFinalElapsed(finalItem);
        finalItem.timerRunning = false;
        finalItem.timerStartedAt = null;
      } else {
        finalItem.timerRunning = true;
        finalItem.timerStartedAt = Date.now();
      }

      saveState();
      renderSubjectDetail();
    }

    function resetFinalTimer(subjectId, finalId) {
      const finalItem = getFinal(subjectId, finalId);
      if (!finalItem) return;

      finalItem.elapsedSeconds = 0;
      finalItem.timerRunning = false;
      finalItem.timerStartedAt = null;

      saveState();
      renderSubjectDetail();
    }

    function updateFinalClocks() {
      document.querySelectorAll("[data-final-clock]").forEach((clock) => {
        const finalId = clock.dataset.finalClock;

        for (const subject of state.subjects) {
          const finalItem = subject.finals.find((item) => item.id === finalId);
          if (finalItem) {
            clock.textContent = formatClock(getFinalElapsed(finalItem));
            break;
          }
        }
      });
    }

    function addResource(event, subjectId) {
      event.preventDefault();
      const subject = getSubject(subjectId);
      if (!subject) return;

      const name = event.currentTarget.elements.resourceName.value.trim();
      const url = safeUrl(event.currentTarget.elements.resourceUrl.value.trim());

      if (!name || !url) {
        toast("Ingresá un nombre y una URL válida que empiece con http:// o https://", "error");
        return;
      }

      subject.resources.push({ id: uid(), name, url });
      saveState();
      renderSubjectDetail();
      toast("Recurso agregado.", "success");
    }

    function editResource(subjectId, resourceId) {
      const subject = getSubject(subjectId);
      const resource = subject?.resources.find((item) => item.id === resourceId);
      if (!resource) return;

      const name = prompt("Nombre del recurso:", resource.name);
      if (name === null || !name.trim()) return;

      const urlInput = prompt("URL del recurso:", resource.url);
      if (urlInput === null) return;

      const url = safeUrl(urlInput.trim());
      if (!url) {
        toast("La URL debe comenzar con http:// o https://", "error");
        return;
      }

      resource.name = name.trim();
      resource.url = url;

      saveState();
      renderSubjectDetail();
    }

    function deleteResource(subjectId, resourceId) {
      const subject = getSubject(subjectId);
      if (!subject) return;

      subject.resources = subject.resources.filter((resource) => resource.id !== resourceId);
      saveState();
      renderSubjectDetail();
    }

    function startRoulette(subjectId) {
      const subject = getSubject(subjectId);
      if (!subject) return;

      if (state.roulette.running && state.roulette.subjectId !== subjectId) {
        toast("Terminá o descartá el simulacro activo antes de iniciar otro.", "error");
        return;
      }

      const pool = [
        ...subject.theory.map((unit) => ({ ...unit, type: "theory" })),
        ...subject.practice.map((unit) => ({ ...unit, type: "practice" }))
      ];

      if (!pool.length) {
        toast("Agregá al menos una unidad para usar la ruleta.", "error");
        return;
      }

      const priorityWeight = { high: 4, medium: 2, low: 1 };
      const weightedPool = pool.flatMap((unit) =>
        Array.from({ length: priorityWeight[unit.priority] || 1 }, () => unit)
      );

      const chosen = weightedPool[Math.floor(Math.random() * weightedPool.length)];
      const prompt = chosen.type === "practice"
        ? `Planteá un ejercicio representativo de ${chosen.title}: datos, incógnitas, hipótesis, ecuaciones y secuencia de resolución. No busques la respuesta todavía.`
        : `Explicá el principio central de ${chosen.title}, su aplicación y un error frecuente que podrías cometer en un examen.`;

      state.roulette = {
        subjectId,
        itemId: chosen.id,
        itemType: chosen.type,
        title: chosen.title,
        prompt,
        running: true,
        startedAt: Date.now(),
        remainingSeconds: 300
      };

      saveState();
      renderSubjectDetail();
      toast("Ruleta activada: 5 minutos de presión.", "success");
    }

    function getRouletteSeconds() {
      const roulette = state.roulette;
      if (!roulette.running || !roulette.startedAt) return roulette.remainingSeconds;

      return Math.max(
        0,
        roulette.remainingSeconds - Math.floor((Date.now() - roulette.startedAt) / 1000)
      );
    }

    function toggleRoulette() {
      const roulette = state.roulette;
      if (!roulette.title) return;

      if (roulette.running) {
        roulette.remainingSeconds = getRouletteSeconds();
        roulette.running = false;
        roulette.startedAt = null;
      } else {
        if (roulette.remainingSeconds <= 0) roulette.remainingSeconds = 300;
        roulette.running = true;
        roulette.startedAt = Date.now();
      }

      saveState();
      renderSubjectDetail();
    }

    function resetRoulette() {
      state.roulette = {
        subjectId: null,
        itemId: null,
        itemType: null,
        title: "",
        prompt: "",
        running: false,
        startedAt: null,
        remainingSeconds: 300
      };

      saveState();
      renderSubjectDetail();
    }

    function completeRoulette() {
      const roulette = state.roulette;
      if (!roulette.title) return;

      roulette.running = false;
      roulette.startedAt = null;
      roulette.remainingSeconds = 0;
      saveState();

      openQualityModal({
        subjectId: roulette.subjectId,
        type: "practice",
        seconds: 300,
        source: "Simulacro de presión",
        after: "rouletteComplete"
      });

      toast("Tiempo terminado. Registrá cómo te fue.", "success");
    }

    function updateRouletteUI() {
      const clock = document.getElementById("rouletteClock");
      if (clock) clock.textContent = formatClock(getRouletteSeconds());
    }

    function rouletteTick() {
      if (state.roulette.running && getRouletteSeconds() <= 0) {
        completeRoulette();
      } else {
        updateRouletteUI();
      }
    }

    function getTimerSeconds() {
      const timer = state.timer;

      if (!timer.running || !timer.runStartedAt) {
        return timer.mode === "free" ? timer.elapsedSeconds : timer.remainingSeconds;
      }

      const elapsed = Math.floor((Date.now() - timer.runStartedAt) / 1000);

      if (timer.mode === "free") {
        return timer.elapsedSeconds + elapsed;
      }

      return Math.max(0, timer.remainingSeconds - elapsed);
    }

    function freezeTimer() {
      const timer = state.timer;
      const value = getTimerSeconds();

      if (timer.mode === "free") {
        timer.elapsedSeconds = value;
      } else {
        timer.remainingSeconds = value;
      }

      timer.running = false;
      timer.runStartedAt = null;
    }

    function timerDurationForPhase() {
      return state.timer.phase === "break"
        ? state.settings.shortBreak * 60
        : state.settings.focus * 60;
    }

    function updateTimerSelection() {
      state.timer.selectedSubjectId = document.getElementById("timerSubject").value;
      state.timer.selectedType = document.getElementById("timerType").value;
      saveState();
      renderTimerCriticalBanner();
    }

    function saveTimerSettings() {
      state.settings.focus = Math.max(1, Number(document.getElementById("focusMinutes").value) || 25);
      state.settings.shortBreak = Math.max(1, Number(document.getElementById("shortBreakMinutes").value) || 5);
      state.settings.longBreak = Math.max(1, Number(document.getElementById("longBreakMinutes").value) || 15);

      if (!state.timer.running && state.timer.mode === "pomodoro") {
        state.timer.remainingSeconds = timerDurationForPhase();
        state.timer.sessionInitialSeconds = state.timer.remainingSeconds;
      }

      saveState();
      renderTimerUI();
    }

    function setTimerMode(mode) {
      if (state.timer.running) {
        toast("Pausá y registrá la sesión antes de cambiar de modo.", "error");
        return;
      }

      state.timer.mode = mode;
      state.timer.phase = "focus";
      state.timer.elapsedSeconds = 0;
      state.timer.remainingSeconds = mode === "free" ? 0 : state.settings.focus * 60;
      state.timer.sessionInitialSeconds = state.timer.remainingSeconds;
      state.timer.runStartedAt = null;

      saveState();
      renderTimerUI();
    }

    function setLongBreak() {
      if (state.timer.running) {
        toast("Pausá el temporizador antes de cambiar de fase.", "error");
        return;
      }

      state.timer.mode = "pomodoro";
      state.timer.phase = "break";
      state.timer.remainingSeconds = state.settings.longBreak * 60;
      state.timer.sessionInitialSeconds = state.timer.remainingSeconds;
      state.timer.elapsedSeconds = 0;
      state.timer.runStartedAt = null;

      saveState();
      renderTimerUI();
    }

    function resetMainTimer() {
      if (state.timer.running) {
        toast("Pausá y registrá la sesión antes de reiniciar.", "error");
        return;
      }

      if (state.timer.mode === "free") {
        state.timer.elapsedSeconds = 0;
      } else {
        state.timer.remainingSeconds = timerDurationForPhase();
        state.timer.sessionInitialSeconds = state.timer.remainingSeconds;
      }

      saveState();
      renderTimerUI();
    }

    function toggleMainTimer() {
      const timer = state.timer;

      if (!timer.running) {
        const needsSubject = timer.mode === "free" || timer.phase === "focus";

        if (needsSubject && !getSubject(timer.selectedSubjectId)) {
          toast("Seleccioná una materia antes de iniciar.", "error");
          return;
        }

        timer.running = true;
        timer.runStartedAt = Date.now();

        if (timer.mode === "pomodoro") {
          timer.sessionInitialSeconds = timer.remainingSeconds;
        }

        saveState();
        renderTimerUI();
        return;
      }

      pauseMainTimer();
    }

    function pauseMainTimer() {
      const timer = state.timer;
      const beforePause = getTimerSeconds();

      if (timer.mode === "free") {
        freezeTimer();

        if (beforePause > 0) {
          openQualityModal({
            subjectId: timer.selectedSubjectId,
            type: timer.selectedType,
            seconds: beforePause,
            source: "Cronómetro libre",
            after: "resetFree"
          });
        } else {
          renderTimerUI();
        }

        saveState();
        return;
      }

      const elapsed = Math.max(0, timer.sessionInitialSeconds - beforePause);
      freezeTimer();

      if (timer.phase === "focus" && elapsed > 0) {
        openQualityModal({
          subjectId: timer.selectedSubjectId,
          type: timer.selectedType,
          seconds: elapsed,
          source: "Pomodoro",
          after: "resetFocus"
        });
      } else {
        saveState();
        renderTimerUI();
      }
    }

    function completePomodoro() {
      const timer = state.timer;
      const duration = timer.sessionInitialSeconds || timerDurationForPhase();

      timer.running = false;
      timer.runStartedAt = null;
      timer.remainingSeconds = 0;
      saveState();

      if (timer.phase === "focus") {
        openQualityModal({
          subjectId: timer.selectedSubjectId,
          type: timer.selectedType,
          seconds: duration,
          source: "Pomodoro completado",
          after: "switchToBreak"
        });
      } else {
        timer.phase = "focus";
        timer.remainingSeconds = state.settings.focus * 60;
        timer.sessionInitialSeconds = state.settings.focus * 60;
        saveState();
        toast("Descanso terminado. Cuando quieras, volvemos al foco.", "success");
        renderTimerUI();
      }
    }

    function timerTick() {
      if (state.timer.running && state.timer.mode === "pomodoro" && getTimerSeconds() <= 0) {
        completePomodoro();
      } else {
        updateTimerDisplay();
      }
    }

    function renderTimerUI() {
      const timer = state.timer;
      const isPomodoro = timer.mode === "pomodoro";
      const isBreak = isPomodoro && timer.phase === "break";
      const seconds = getTimerSeconds();

      document.getElementById("focusMinutes").value = state.settings.focus;
      document.getElementById("shortBreakMinutes").value = state.settings.shortBreak;
      document.getElementById("longBreakMinutes").value = state.settings.longBreak;

      document.getElementById("timerSubject").value = timer.selectedSubjectId;
      document.getElementById("timerType").value = timer.selectedType;

      document.getElementById("timerModePomodoro").classList.toggle("active", timer.mode === "pomodoro" && timer.phase === "focus");
      document.getElementById("timerModeFree").classList.toggle("active", timer.mode === "free");
      document.getElementById("timerModeLongBreak").classList.toggle("active", timer.mode === "pomodoro" && timer.phase === "break");

      document.getElementById("timerPhaseBadge").innerHTML = isBreak
        ? `<i data-lucide="coffee" class="h-3.5 w-3.5"></i> DESCANSO`
        : timer.mode === "free"
          ? `<i data-lucide="timer" class="h-3.5 w-3.5"></i> CRONÓMETRO LIBRE`
          : `<i data-lucide="brain" class="h-3.5 w-3.5"></i> BLOQUE DE FOCO`;

      document.getElementById("timerStatus").textContent = timer.running
        ? isBreak ? "Descansá sin culpa: tu cerebro también estudia." : "Enfocada. Una tarea, sin negociar con distractores."
        : isBreak ? "Descanso pausado." : "Elegí materia y empezá cuando estés lista.";

      document.getElementById("timerSubtitle").textContent = timer.mode === "free"
        ? "Medí una sesión sin límite de tiempo."
        : isBreak
          ? "El descanso no suma horas de estudio."
          : `${state.settings.focus} minutos para una sola tarea.`;

      document.getElementById("timerActionButton").innerHTML = timer.running
        ? `<i data-lucide="pause" class="h-5 w-5"></i> ${isBreak ? "Pausar descanso" : "Pausar y registrar"}`
        : `<i data-lucide="play" class="h-5 w-5"></i> ${seconds > 0 && (timer.mode === "free" || seconds !== timerDurationForPhase()) ? "Continuar" : "Iniciar"}`;

      updateTimerDisplay();
      renderTimerCriticalBanner();
      renderIcons();
    }

    function updateTimerDisplay() {
      const display = document.getElementById("timerDisplay");
      if (display) display.textContent = formatClock(getTimerSeconds());
    }

    function renderTimerCriticalBanner() {
      const container = document.getElementById("timerCriticalBanner");
      if (!container) return;

      const subject = getSubject(state.timer.selectedSubjectId);
      const isPractical = ["practice", "final"].includes(state.timer.selectedType);

      if (!subject || !isPractical || !subject.criticalErrors.length) {
        container.classList.add("hidden");
        container.innerHTML = "";
        return;
      }

      container.classList.remove("hidden");
      container.innerHTML = `
        <div class="rounded-2xl border border-rose-900/70 bg-rose-950/35 p-3">
          <div class="mb-1 flex items-center gap-2 text-xs font-black text-rose-300">
            <i data-lucide="triangle-alert" class="h-4 w-4"></i>
            ANTES DE EMPEZAR: REVISÁ TU LISTA NEGRA
          </div>
          <p class="text-xs leading-relaxed text-rose-100">${subject.criticalErrors.slice(0, 3).map((error) => escapeHtml(error.text)).join(" · ")}</p>
        </div>
      `;

      renderIcons();
    }

    function openQualityModal(payload) {
      pendingQualitySession = payload;
      qualityDraft = { focus: 4, friction: "fluid" };

      const subject = getSubject(payload.subjectId);
      document.getElementById("qualityContext").innerHTML = `
        <strong class="text-white">${formatMinutes(payload.seconds)}</strong> de ${escapeHtml(typeLabel(payload.type))} en
        <strong class="text-sky-300">${escapeHtml(subject?.name || "Materia")}</strong>.
      `;
      document.getElementById("qualityNotes").value = "";

      renderQualityStars();
      setQualityFriction("fluid");
      openModal("qualityModal");
      renderIcons();
    }

    function renderQualityStars() {
      const stars = document.getElementById("qualityStars");
      stars.innerHTML = Array.from({ length: 5 }, (_, index) => {
        const rating = index + 1;
        return `
          <button onclick="setQualityFocus(${rating})" class="star-btn ${rating <= qualityDraft.focus ? "active" : ""} grid h-10 w-10 place-items-center rounded-xl border border-slate-700 bg-slate-950 text-slate-600 transition hover:border-amber-400 hover:text-amber-300">
            <i data-lucide="star" class="h-5 w-5 ${rating <= qualityDraft.focus ? "fill-current" : ""}"></i>
          </button>
        `;
      }).join("");

      renderIcons();
    }

    function setQualityFocus(value) {
      qualityDraft.focus = value;
      renderQualityStars();
    }

    function setQualityFriction(value) {
      qualityDraft.friction = value;
      document.querySelectorAll(".friction-btn").forEach((button) => {
        button.classList.toggle("active", button.id === `friction-${value}`);
      });
    }

    function saveQualitySession() {
      if (!pendingQualitySession) return;

      const notes = document.getElementById("qualityNotes").value.trim();
      const payload = pendingQualitySession;

      state.sessions.push({
        id: uid(),
        date: localDateKey(new Date()),
        subjectId: payload.subjectId,
        type: payload.type,
        minutes: Math.max(1, Math.round(payload.seconds / 60)),
        focus: qualityDraft.focus,
        friction: qualityDraft.friction,
        notes,
        source: payload.source,
        createdAt: Date.now()
      });

      closeModal("qualityModal");
      pendingQualitySession = null;
      afterQualitySession(payload.after);

      saveState();
      renderDashboard();
      renderSessions();
      toast("Sesión registrada con éxito.", "success");
    }

    function discardQualitySession() {
      if (!pendingQualitySession) {
        closeModal("qualityModal");
        return;
      }

      const after = pendingQualitySession.after;
      pendingQualitySession = null;
      closeModal("qualityModal");
      afterQualitySession(after);
      saveState();
    }

    function afterQualitySession(action) {
      const timer = state.timer;

      if (action === "switchToBreak") {
        timer.mode = "pomodoro";
        timer.phase = "break";
        timer.remainingSeconds = state.settings.shortBreak * 60;
        timer.sessionInitialSeconds = timer.remainingSeconds;
        timer.elapsedSeconds = 0;
      }

      if (action === "resetFocus") {
        timer.mode = "pomodoro";
        timer.phase = "focus";
        timer.remainingSeconds = state.settings.focus * 60;
        timer.sessionInitialSeconds = timer.remainingSeconds;
        timer.elapsedSeconds = 0;
      }

      if (action === "resetFree") {
        timer.mode = "free";
        timer.elapsedSeconds = 0;
      }

      if (action === "rouletteComplete") {
        resetRoulette();
      }

      timer.running = false;
      timer.runStartedAt = null;

      saveState();
      renderTimerUI();

      if (activeView === "subjects") renderSubjectDetail();
    }

    function addManualSession(event) {
      event.preventDefault();

      const subjectId = document.getElementById("manualSubject").value;
      const date = document.getElementById("manualDate").value;
      const minutes = Math.max(1, Number(document.getElementById("manualMinutes").value) || 1);

      state.sessions.push({
        id: uid(),
        date,
        subjectId,
        type: document.getElementById("manualType").value,
        minutes,
        focus: Number(document.getElementById("manualFocus").value),
        friction: document.getElementById("manualFriction").value,
        notes: document.getElementById("manualNotes").value.trim(),
        source: "Manual",
        createdAt: Date.now()
      });

      saveState();
      event.currentTarget.reset();

      document.getElementById("manualDate").value = localDateKey(new Date());
      document.getElementById("manualSubject").value = state.timer.selectedSubjectId;
      document.getElementById("manualFocus").value = "4";
      document.getElementById("manualFriction").value = "fluid";

      renderSessions();
      renderDashboard();
      toast("Sesión manual guardada.", "success");
    }

    function renderSessions() {
      const filter = document.getElementById("sessionFilter").value || "all";
      const sessions = [...state.sessions]
        .filter((session) => filter === "all" || session.subjectId === filter)
        .sort((a, b) => b.createdAt - a.createdAt);

      document.getElementById("sessionsList").innerHTML = sessions.length
        ? sessions.map((session) => {
            const subject = getSubject(session.subjectId);
            return `
              <article class="rounded-2xl border border-slate-800 bg-slate-950/55 p-4">
                <div class="flex items-start justify-between gap-3">
                  <div class="min-w-0">
                    <div class="flex flex-wrap items-center gap-2">
                      <p class="truncate text-sm font-black text-white">${escapeHtml(subject?.name || "Materia")}</p>
                      <span class="rounded-full border border-slate-700 bg-slate-900 px-2 py-0.5 text-[10px] font-bold text-slate-400">${typeLabel(session.type)}</span>
                    </div>
                    <p class="mt-1 text-xs text-slate-500">${formatDate(session.date)} · ${escapeHtml(session.source)}</p>
                    ${session.notes ? `<p class="mt-3 text-sm leading-relaxed text-slate-300">${escapeHtml(session.notes)}</p>` : ""}
                  </div>

                  <div class="flex shrink-0 items-start gap-1">
                    <div class="mr-1 text-right">
                      <p class="font-black text-mint">${formatMinutes(session.minutes)}</p>
                      <p class="mt-1 text-xs text-amber-300">${"★".repeat(session.focus)}${"☆".repeat(5 - session.focus)}</p>
                    </div>
                    <button onclick="deleteSession('${session.id}')" title="Eliminar sesión" class="grid h-8 w-8 place-items-center rounded-lg text-slate-600 hover:bg-rose-950 hover:text-rose-300">
                      <i data-lucide="trash-2" class="h-4 w-4"></i>
                    </button>
                  </div>
                </div>

                <div class="mt-3 inline-flex rounded-full border px-2.5 py-1 text-[10px] font-bold ${frictionColor(session.friction)}">
                  ${frictionLabel(session.friction)}
                </div>
              </article>
            `;
          }).join("")
        : emptyState("No hay sesiones para este filtro.", "history");

      renderIcons();
    }

    function deleteSession(sessionId) {
      state.sessions = state.sessions.filter((session) => session.id !== sessionId);
      saveState();
      renderSessions();
      renderDashboard();
    }

    function openModal(id) {
      document.getElementById(id).classList.remove("hidden");
      document.getElementById(id).classList.add("flex");
      document.body.classList.add("modal-open");
    }

    function closeModal(id) {
      document.getElementById(id).classList.add("hidden");
      document.getElementById(id).classList.remove("flex");

      const anyOpen = [...document.querySelectorAll('[id$="Modal"]')]
        .some((modal) => !modal.classList.contains("hidden"));

      if (!anyOpen) document.body.classList.remove("modal-open");
    }

    function openResetModal() {
      openModal("resetModal");
      renderIcons();
    }

    function closeResetModal() {
      closeModal("resetModal");
    }

    function resetData() {
      clearInterval(timerInterval);
      state = createDefaultState();
      activeSubjectId = state.subjects[0].id;
      saveState();

      closeResetModal();
      initialize();
      toast("Aplicación restablecida a valores iniciales.", "success");
    }

    function exportData() {
      const blob = new Blob([JSON.stringify(state, null, 2)], { type: "application/json" });
      const url = URL.createObjectURL(blob);
      const anchor = document.createElement("a");

      anchor.href = url;
      anchor.download = `finaltrack-backup-${localDateKey(new Date())}.json`;
      document.body.appendChild(anchor);
      anchor.click();
      anchor.remove();

      URL.revokeObjectURL(url);
      toast("Backup exportado.", "success");
    }

    function importData(event) {
      const file = event.target.files?.[0];
      if (!file) return;

      const reader = new FileReader();

      reader.onload = ({ target }) => {
        try {
          const imported = JSON.parse(target.result);

          if (!imported || !Array.isArray(imported.subjects)) {
            throw new Error("Formato inválido");
          }

          state = normalizeState(imported);
          activeSubjectId = state.subjects[0].id;
          saveState();
          initialize();
          toast("Backup importado correctamente.", "success");
        } catch (_) {
          toast("No se pudo importar ese archivo JSON.", "error");
        }
      };

      reader.readAsText(file);
      event.target.value = "";
    }

    function setupTouchNavigation() {
      const content = document.getElementById("mainContent");
      let startX = 0;
      let startY = 0;

      const order = ["dashboard", "focus", "subjects", "sessions"];

      content.addEventListener("touchstart", (event) => {
        const touch = event.changedTouches[0];
        startX = touch.clientX;
        startY = touch.clientY;
      }, { passive: true });

      content.addEventListener("touchend", (event) => {
        const touch = event.changedTouches[0];
        const deltaX = touch.clientX - startX;
        const deltaY = touch.clientY - startY;

        if (Math.abs(deltaX) < 110 || Math.abs(deltaX) < Math.abs(deltaY) * 1.5) return;

        const index = order.indexOf(activeView);
        const nextIndex = deltaX < 0 ? index + 1 : index - 1;

        if (nextIndex >= 0 && nextIndex < order.length) {
          switchView(order[nextIndex]);
        }
      }, { passive: true });
    }

    function initialize() {
      state = normalizeState(state);

      activeSubjectId = getSubject(activeSubjectId) ? activeSubjectId : state.subjects[0].id;

      renderSubjectSelects();
      document.getElementById("manualDate").value = localDateKey(new Date());

      renderDashboard();
      renderSubjects();
      renderSessions();
      renderTimerUI();
      switchView(activeView);

      clearInterval(timerInterval);
      clearInterval(finalTimerInterval);
      clearInterval(rouletteInterval);

      timerInterval = setInterval(timerTick, 1000);
      finalTimerInterval = setInterval(updateFinalClocks, 1000);
      rouletteInterval = setInterval(rouletteTick, 1000);

      renderIcons();
    }

    state = loadState();
    activeSubjectId = state.subjects[0].id;

    setupTouchNavigation();
    initialize();
  </script>
</body>
</html>
