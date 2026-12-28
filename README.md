```html
<!DOCTYPE html>
<html lang="pt-PT" class="dark scroll-smooth">
<head>
  <!-- Meta tags essenciais -->
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Pixel Creatives | Inteligência Artificial, Software à Medida e SEO/GEO</title>
  <meta name="description" content="Agência de Inteligência Artificial, software à medida e SEO/GEO em Portimão, Algarve, Portugal." />

  <!-- Tipografia Inter e JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', '-apple-system', 'BlinkMacSystemFont', 'sans-serif'],
            mono: ['JetBrains Mono', 'ui-monospace', 'SFMono-Regular', 'monospace'],
          },
          colors: {
            void: '#040807',
            surface: '#060B0A',
            mint: '#00F5C4',
            teal: '#00C9A7',
            emeraldDeep: '#064E3B',
          }
        }
      }
    };
  </script>

  <style>
    /* Base escura refinada com a paleta extraída do logótipo */
    body {
      background-color: #040807;
      color: #f0fdfa;
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
    }

    /* Grelha subtil de fundo */
    .subtle-grid {
      background-image:
        linear-gradient(to right, rgba(0, 245, 196, 0.04) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(0, 245, 196, 0.04) 1px, transparent 1px);
      background-size: 56px 56px;
      mask-image: radial-gradient(ellipse 75% 55% at 50% 0%, #000 35%, transparent 100%);
      -webkit-mask-image: radial-gradient(ellipse 75% 55% at 50% 0%, #000 35%, transparent 100%);
    }

    /* Brilho ambiente neon mint no topo */
    .ambient-glow {
      background: radial-gradient(circle at 50% 0%, rgba(0, 245, 196, 0.16), rgba(6, 78, 59, 0.12) 40%, transparent 72%);
    }

    /* Brilho subtil no logótipo de 4 losangos */
    .logo-glow {
      filter: drop-shadow(0 0 8px rgba(0, 245, 196, 0.5));
    }

    /* Cartões minimalistas com hairline border e iluminação no hover */
    .card-surface {
      background-color: #060B0A;
      border: 1px solid rgba(0, 245, 196, 0.12);
      transition: border-color 0.25s ease, background-color 0.25s ease, box-shadow 0.25s ease, transform 0.25s ease;
    }
    .card-surface:hover {
      border-color: rgba(0, 245, 196, 0.55);
      background-color: #08110F;
      box-shadow: 0 0 0 1px rgba(0, 245, 196, 0.18), 0 14px 34px -14px rgba(0, 245, 196, 0.28);
      transform: translateY(-2px);
    }

    /* Botão primário com gradiente mint para cyber-teal */
    .btn-mint {
      background: linear-gradient(135deg, #00F5C4 0%, #00C9A7 100%);
      color: #040807;
      transition: filter 0.2s ease, box-shadow 0.2s ease, transform 0.2s ease;
    }
    .btn-mint:hover {
      filter: brightness(1.06);
      box-shadow: 0 0 26px -4px rgba(0, 245, 196, 0.55);
      transform: translateY(-1px);
    }
  </style>
</head>
<body class="font-sans overflow-x-hidden selection:bg-[#00F5C4]/25 selection:text-white">

  <!-- Camadas de fundo: brilho ambiente e grelha -->
  <div class="pointer-events-none fixed inset-x-0 top-0 h-[560px] ambient-glow z-0"></div>
  <div class="pointer-events-none fixed inset-x-0 top-0 h-[560px] subtle-grid z-0"></div>

  <!-- Cabeçalho Minimalista -->
  <header class="sticky top-0 z-50 border-b border-[#00F5C4]/10 bg-[#040807]/80 backdrop-blur-md">
    <div class="mx-auto flex max-w-5xl items-center justify-between px-6 py-4">
      <a href="#" class="group flex items-center gap-3 text-sm font-semibold tracking-tight text-white transition-opacity hover:opacity-90">
        <!-- SVG Logo Mark: 4 losangos em cruz inspirados na imagem enviada -->
        <svg class="h-7 w-7 shrink-0 logo-glow" viewBox="0 0 36 36" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
          <!-- Losango Superior -->
          <path d="M18 3L23.5 8.5L18 14L12.5 8.5L18 3Z" fill="#060B0A" stroke="#00F5C4" stroke-width="1.6" stroke-linejoin="round" />
          <circle cx="18" cy="8.5" r="1.2" fill="#00F5C4" />
          <!-- Losango Esquerdo -->
          <path d="M8.5 12.5L14 18L8.5 23.5L3 18L8.5 12.5Z" fill="#060B0A" stroke="#00F5C4" stroke-width="1.6" stroke-linejoin="round" />
          <circle cx="8.5" cy="18" r="1.2" fill="#00C9A7" />
          <!-- Losango Direito -->
          <path d="M27.5 12.5L33 18L27.5 23.5L22 18L27.5 12.5Z" fill="#060B0A" stroke="#00F5C4" stroke-width="1.6" stroke-linejoin="round" />
          <circle cx="27.5" cy="18" r="1.2" fill="#00C9A7" />
          <!-- Losango Inferior -->
          <path d="M18 22L23.5 27.5L18 33L12.5 27.5L18 22Z" fill="#060B0A" stroke="#00F5C4" stroke-width="1.6" stroke-linejoin="round" />
          <circle cx="18" cy="27.5" r="1.2" fill="#00F5C4" />
        </svg>
        <span class="tracking-tight">Pixel Creatives</span>
      </a>

      <!-- Badge de localização no cabeçalho -->
      <div class="inline-flex items-center gap-2 rounded-full border border-[#00F5C4]/20 bg-[#00F5C4]/[0.05] px-3 py-1.5 font-mono text-[11px] uppercase tracking-[0.12em] text-[#00F5C4]">
        <span class="h-1.5 w-1.5 rounded-full bg-[#00F5C4] shadow-[0_0_8px_#00F5C4]"></span>
        <span>Portimão, Algarve</span>
      </div>
    </div>
  </header>

  <main class="relative z-10">

    <!-- Secção Hero -->
    <section class="mx-auto max-w-5xl px-6 pt-20 pb-20 sm:pt-28 sm:pb-24">
      <div class="max-w-3xl">
        <h1 class="text-4xl sm:text-6xl font-semibold tracking-[-0.035em] leading-[1.08] text-white mb-6">
          Inteligência Artificial,
          <span class="bg-gradient-to-r from-[#00F5C4] via-[#00E5B8] to-[#00C9A7] bg-clip-text text-transparent">Software à Medida</span>
          e SEO/GEO
        </h1>

        <p class="text-base sm:text-lg leading-relaxed text-zinc-400 max-w-2xl mb-6">
          Ajudamos empresas em Portugal e no estrangeiro a ganhar visibilidade no Google e nas respostas de IA, automatizar processos e reduzir trabalho manual. Tudo construído linha a linha, sem templates.
        </p>

        <blockquote class="mb-9 flex items-center gap-2.5 border-l-2 border-[#00F5C4]/70 pl-4 font-mono text-xs sm:text-sm text-zinc-200">
          <span>Nós escrevemos o código. A IA faz o resto.</span>
        </blockquote>

        <!-- Botões de ação -->
        <div class="flex flex-wrap items-center gap-3.5">
          <a href="https://pixelcreatives.pt" target="_blank" rel="noopener noreferrer"
             class="btn-mint inline-flex items-center justify-center gap-2 rounded-lg px-5 py-2.5 text-sm font-semibold">
            <span>Visitar Website</span>
            <svg class="h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path d="M5 12h14" />
              <path d="m12 5 7 7-7 7" />
            </svg>
          </a>
          <a href="https://wa.me/351910908608" target="_blank" rel="noopener noreferrer"
             class="inline-flex items-center justify-center gap-2 rounded-lg border border-[#00F5C4]/20 bg-[#060B0A] px-5 py-2.5 text-sm font-medium text-zinc-200 transition-colors hover:border-[#00F5C4]/60 hover:bg-[#08110F] hover:text-white">
            <svg class="h-4 w-4 text-[#00F5C4]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z" />
            </svg>
            <span>WhatsApp</span>
          </a>
        </div>
      </div>
    </section>

    <!-- Secção de Serviços -->
    <section id="servicos" class="mx-auto max-w-5xl px-6 py-16 sm:py-20 border-t border-[#00F5C4]/10">
      <div class="mb-10">
        <p class="font-mono text-xs uppercase tracking-[0.14em] text-[#00F5C4] mb-2">Serviços</p>
        <h2 class="text-2xl sm:text-3xl font-semibold tracking-tight text-white">O que fazemos</h2>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-5">
        <!-- Card 1: IA e Automações -->
        <article class="card-surface rounded-xl p-6 flex flex-col justify-between">
          <div>
            <div class="mb-5 flex items-center justify-between">
              <div class="flex h-10 w-10 items-center justify-center rounded-lg border border-[#00F5C4]/25 bg-[#00F5C4]/[0.07] text-[#00F5C4]">
                <!-- SVG Icon: Rede / Circuito IA -->
                <svg class="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                  <path d="M12 2v4m0 12v4M2 12h4m12 0h4" />
                  <rect x="8" y="8" width="8" height="8" rx="2" />
                  <path d="M12 11v2" />
                </svg>
              </div>
              <span class="font-mono text-xs text-zinc-500">01</span>
            </div>
            <h3 class="text-lg font-medium text-white tracking-tight">IA e Automações</h3>
            <p class="mt-2.5 text-sm leading-relaxed text-zinc-400">
              Agentes e fluxos ligados a WhatsApp, site ou Instagram para atendimento 24/7 e qualificação de leads.
            </p>
          </div>
        </article>

        <!-- Card 2: Websites Premium -->
        <article class="card-surface rounded-xl p-6 flex flex-col justify-between">
          <div>
            <div class="mb-5 flex items-center justify-between">
              <div class="flex h-10 w-10 items-center justify-center rounded-lg border border-[#00F5C4]/25 bg-[#00F5C4]/[0.07] text-[#00F5C4]">
                <!-- SVG Icon: Performance / SEO & GEO -->
                <svg class="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                  <rect x="3" y="4" width="18" height="16" rx="2" />
                  <path d="M3 9h18" />
                  <path d="M7.5 6.5h.01M10.5 6.5h.01" />
                  <path d="m9 14.5 2 2 4-4" />
                </svg>
              </div>
              <span class="font-mono text-xs text-zinc-500">02</span>
            </div>
            <h3 class="text-lg font-medium text-white tracking-tight">Websites Premium</h3>
            <p class="mt-2.5 text-sm leading-relaxed text-zinc-400">
              Sites rápidos e claros, preparados desde o início para SEO e GEO.
            </p>
          </div>
        </article>

        <!-- Card 3: Software e Gestão -->
        <article class="card-surface rounded-xl p-6 flex flex-col justify-between">
          <div>
            <div class="mb-5 flex items-center justify-between">
              <div class="flex h-10 w-10 items-center justify-center rounded-lg border border-[#00F5C4]/25 bg-[#00F5C4]/[0.07] text-[#00F5C4]">
                <!-- SVG Icon: Camadas / Sistemas à Medida -->
                <svg class="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                  <polygon points="12 2 2 7 12 12 22 7 12 2" />
                  <polyline points="2 12 12 17 22 12" />
                  <polyline points="2 17 12 22 22 17" />
                </svg>
              </div>
              <span class="font-mono text-xs text-zinc-500">03</span>
            </div>
            <h3 class="text-lg font-medium text-white tracking-tight">Software e Gestão</h3>
            <p class="mt-2.5 text-sm leading-relaxed text-zinc-400">
              Backoffices e sistemas à medida para reservas, clientes, tarefas e relatórios.
            </p>
          </div>
        </article>
      </div>
    </section>

  </main>

  <!-- Rodapé Minimalista -->
  <footer id="contactos" class="border-t border-[#00F5C4]/10 bg-[#040807]">
    <div class="mx-auto max-w-5xl px-6 py-12 sm:py-14">
      <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-8">
        <div class="flex items-center gap-3">
          <svg class="h-5 w-5 shrink-0 opacity-90" viewBox="0 0 36 36" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
            <path d="M18 3L23.5 8.5L18 14L12.5 8.5L18 3Z" stroke="#00F5C4" stroke-width="1.8" stroke-linejoin="round" />
            <path d="M8.5 12.5L14 18L8.5 23.5L3 18L8.5 12.5Z" stroke="#00F5C4" stroke-width="1.8" stroke-linejoin="round" />
            <path d="M27.5 12.5L33 18L27.5 23.5L22 18L27.5 12.5Z" stroke="#00F5C4" stroke-width="1.8" stroke-linejoin="round" />
            <path d="M18 22L23.5 27.5L18 33L12.5 27.5L18 22Z" stroke="#00F5C4" stroke-width="1.8" stroke-linejoin="round" />
          </svg>
          <div>
            <p class="text-sm font-semibold text-white">Pixel Creatives</p>
            <p class="text-xs text-zinc-500">Portimão, Portugal</p>
          </div>
        </div>

        <div class="flex flex-col sm:flex-row sm:flex-wrap sm:items-center gap-4 sm:gap-7 text-sm text-zinc-400">
          <a href="https://pixelcreatives.pt" target="_blank" rel="noopener noreferrer"
             class="inline-flex items-center gap-2 transition-colors hover:text-[#00F5C4]">
            <svg class="h-4 w-4 text-[#00F5C4]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <circle cx="12" cy="12" r="10" />
              <line x1="2" y1="12" x2="22" y2="12" />
              <path d="M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z" />
            </svg>
            <span>pixelcreatives.pt</span>
          </a>

          <a href="https://wa.me/351910908608" target="_blank" rel="noopener noreferrer"
             class="inline-flex items-center gap-2 transition-colors hover:text-[#00F5C4]">
            <svg class="h-4 w-4 text-[#00F5C4]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z" />
            </svg>
            <span>+351 910 908 608</span>
          </a>

          <a href="mailto:pixelcreatives.pt@gmail.com"
             class="inline-flex items-center gap-2 transition-colors hover:text-[#00F5C4]">
            <svg class="h-4 w-4 text-[#00F5C4]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <rect x="2" y="4" width="20" height="16" rx="2" />
              <path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7" />
            </svg>
            <span>pixelcreatives.pt@gmail.com</span>
          </a>
        </div>
      </div>

      <div class="mt-10 pt-6 border-t border-white/[0.06] flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2 text-xs text-zinc-500">
        <p>© 2026 Pixel Creatives. Todos os direitos reservados.</p>
        <p class="font-mono text-zinc-400">Portimão, Portugal</p>
      </div>
    </div>
  </footer>

</body>
</html>
```
