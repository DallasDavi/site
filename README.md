<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Clube de Resenhas — Comunidade de Leitores</title>
  <style>
    :root {
      --bg: #FAF7F2;
      --surface: #FFFFFF;
      --surface-alt: #F3EDE3;
      --border: #E6DDD0;
      --ink: #1F1C18;
      --ink-muted: #62584D;
      --accent: #B44B2A;
      --accent-hover: #963B1E;
      --accent-soft: #FBECE6;
      --mod: #234E47;
      --mod-soft: #E5F1EE;
      --gold: #B87D14;
      --gold-soft: #FEF6E2;
      --danger: #B42318;
      --danger-soft: #FEE4E2;
      --radius: 14px;
      --radius-sm: 9px;
      --shadow: 0 2px 10px rgba(31, 28, 24, 0.05);
      --shadow-lg: 0 12px 32px rgba(31, 28, 24, 0.12);
      --font-serif: Georgia, 'Times New Roman', serif;
      --font-sans: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: var(--font-sans);
      background: var(--bg);
      color: var(--ink);
      line-height: 1.55;
      min-height: 100vh;
      overflow-x: hidden;
    }

    button, input, textarea, select {
      font-family: inherit;
      font-size: 0.95rem;
      color: var(--ink);
    }

    button {
      cursor: pointer;
      border: none;
      background: none;
    }

    /* Header */
    .topbar {
      position: sticky;
      top: 0;
      z-index: 40;
      background: rgba(250, 247, 242, 0.94);
      backdrop-filter: blur(8px);
      border-bottom: 1px solid var(--border);
    }

    .topbar-inner {
      max-width: 1060px;
      margin: 0 auto;
      padding: 0.85rem 1.25rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 0.75rem;
      flex-wrap: wrap;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 0.65rem;
      text-align: left;
    }

    .brand-icon {
      width: 36px;
      height: 36px;
      border-radius: 10px;
      background: var(--accent);
      color: #fff;
      display: grid;
      place-items: center;
      font-family: var(--font-serif);
      font-weight: 700;
      font-size: 1.15rem;
      flex-shrink: 0;
    }

    .brand-title {
      font-family: var(--font-serif);
      font-size: 1.18rem;
      font-weight: 700;
      letter-spacing: -0.01em;
      line-height: 1.15;
    }

    .brand-sub {
      font-size: 0.75rem;
      color: var(--ink-muted);
      display: block;
    }

    .nav-actions {
      display: flex;
      align-items: center;
      gap: 0.5rem;
      flex-wrap: wrap;
    }

    /* Buttons */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.4rem;
      padding: 0.55rem 0.95rem;
      border-radius: var(--radius-sm);
      font-weight: 600;
      font-size: 0.88rem;
      transition: background 0.15s, border-color 0.15s, transform 0.1s;
      min-height: 38px;
    }

    .btn:active {
      transform: scale(0.98);
    }

    .btn-primary {
      background: var(--accent);
      color: #fff;
    }

    .btn-primary:hover {
      background: var(--accent-hover);
    }

    .btn-mod {
      background: var(--mod);
      color: #fff;
    }

    .btn-mod:hover {
      background: #1B3E38;
    }

    .btn-outline {
      background: var(--surface);
      border: 1px solid var(--border);
      color: var(--ink);
    }

    .btn-outline:hover {
      background: var(--surface-alt);
    }

    .btn-ghost {
      color: var(--ink-muted);
      padding: 0.45rem 0.7rem;
    }

    .btn-ghost:hover {
      background: var(--surface-alt);
      color: var(--ink);
    }

    .btn-danger {
      background: var(--danger-soft);
      color: var(--danger);
    }

    .btn-danger:hover {
      background: #FECDCA;
    }

    .btn-sm {
      padding: 0.35rem 0.7rem;
      font-size: 0.82rem;
      min-height: 32px;
    }

    /* Demo mode banner */
    .mode-banner {
      background: var(--mod-soft);
      border-bottom: 1px solid #C8DFD9;
      color: var(--mod);
      font-size: 0.84rem;
    }

    .mode-banner-inner {
      max-width: 1060px;
      margin: 0 auto;
      padding: 0.5rem 1.25rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 0.75rem;
      flex-wrap: wrap;
    }

    .demo-switch {
      display: flex;
      align-items: center;
      gap: 0.4rem;
      flex-wrap: wrap;
    }

    .pill-btn {
      padding: 0.25rem 0.65rem;
      border-radius: 999px;
      font-size: 0.78rem;
      font-weight: 600;
      background: #fff;
      color: var(--mod);
      border: 1px solid #B6D4CC;
    }

    .pill-btn.active {
      background: var(--mod);
      color: #fff;
      border-color: var(--mod);
    }

    /* Main container */
    .container {
      max-width: 1060px;
      margin: 0 auto;
      padding: 1.5rem 1.25rem 4rem;
    }

    /* Catalog hero & filters */
    .catalog-header {
      display: flex;
      align-items: flex-end;
      justify-content: space-between;
      gap: 1rem;
      flex-wrap: wrap;
      margin-bottom: 1.4rem;
    }

    .catalog-header h1 {
      font-family: var(--font-serif);
      font-size: 1.85rem;
      line-height: 1.2;
      margin-bottom: 0.3rem;
    }

    .catalog-header p {
      color: var(--ink-muted);
      max-width: 560px;
      font-size: 0.95rem;
    }

    .filters-bar {
      display: flex;
      gap: 0.65rem;
      flex-wrap: wrap;
      margin-bottom: 1.5rem;
    }

    .input, .textarea, .select {
      width: 100%;
      padding: 0.62rem 0.85rem;
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      background: var(--surface);
      transition: border-color 0.15s;
    }

    .input:focus, .textarea:focus, .select:focus {
      outline: none;
      border-color: var(--accent);
    }

    .search-input {
      flex: 1 1 240px;
    }

    .sort-select {
      flex: 0 1 210px;
    }

    /* Badges superiores de Início da Leitura e Status */
    .book-cover-top-meta {
      position: absolute;
      top: 0.7rem;
      left: 0.85rem;
      right: 0.85rem;
      z-index: 3;
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 0.45rem;
      pointer-events: none;
    }

    .cover-top-pill {
      display: inline-flex;
      align-items: center;
      gap: 0.25rem;
      background: rgba(20, 17, 14, 0.72);
      color: #fff;
      font-size: 0.72rem;
      font-weight: 600;
      padding: 0.22rem 0.58rem;
      border-radius: 999px;
      backdrop-filter: blur(4px);
      -webkit-backdrop-filter: blur(4px);
      max-width: 48%;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .cover-top-pill.status-pill {
      background: rgba(139, 58, 43, 0.88);
      margin-left: auto;
    }

    .detail-top-row {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 0.75rem;
      flex-wrap: wrap;
      margin-bottom: 0.35rem;
    }

    .detail-status-group {
      display: flex;
      align-items: center;
      gap: 0.45rem;
      flex-wrap: wrap;
      justify-content: flex-end;
    }

    .detail-info-pill {
      display: inline-flex;
      align-items: center;
      gap: 0.3rem;
      background: var(--surface-alt);
      border: 1px solid var(--border);
      color: var(--ink);
      font-size: 0.78rem;
      font-weight: 600;
      padding: 0.26rem 0.68rem;
      border-radius: 999px;
    }

    .detail-info-pill.status {
      background: var(--accent-soft);
      border-color: rgba(139, 58, 43, 0.28);
      color: var(--accent);
    }

    /* Aba Cronograma — Calendário Anual Simplificado */
    .schedule-toolbar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 0.75rem;
      flex-wrap: wrap;
      margin-bottom: 1.25rem;
    }

    .year-switcher {
      display: inline-flex;
      align-items: center;
      gap: 0.4rem;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 0.25rem 0.4rem;
    }

    .year-label {
      font-family: var(--font-serif);
      font-size: 1.05rem;
      font-weight: 700;
      min-width: 56px;
      text-align: center;
      color: var(--ink);
    }

    .calendar-months-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(255px, 1fr));
      gap: 1rem;
    }

    .month-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 1rem 1.05rem;
      display: flex;
      flex-direction: column;
      gap: 0.65rem;
      min-height: 150px;
      box-shadow: var(--shadow-sm);
    }

    .month-card.has-items {
      border-color: rgba(139, 58, 43, 0.35);
    }

    .month-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding-bottom: 0.45rem;
      border-bottom: 1px solid var(--border);
    }

    .month-title {
      font-family: var(--font-serif);
      font-size: 1.05rem;
      font-weight: 700;
      color: var(--ink);
    }

    .month-count {
      font-size: 0.74rem;
      color: var(--ink-muted);
      font-weight: 600;
    }

    .schedule-entry {
      background: var(--surface-alt);
      border-left: 3px solid var(--accent);
      border-radius: 6px;
      padding: 0.55rem 0.7rem;
      display: flex;
      flex-direction: column;
      gap: 0.2rem;
    }

    .schedule-book-btn {
      border: 0;
      background: transparent;
      padding: 0;
      text-align: left;
      font-family: var(--font-serif);
      font-size: 0.94rem;
      font-weight: 700;
      color: var(--ink);
      cursor: pointer;
    }

    .schedule-book-btn:hover {
      color: var(--accent);
      text-decoration: underline;
    }

    .schedule-dates {
      font-size: 0.78rem;
      color: var(--ink-muted);
      font-weight: 500;
    }

    .schedule-mod-actions {
      display: flex;
      gap: 0.35rem;
      margin-top: 0.25rem;
    }

    .month-empty {
      font-size: 0.82rem;
      color: var(--ink-muted);
      font-style: italic;
      margin: auto 0;
    }

    /* Seções do Clube 2027 (Destaque / Próximos / Lidos) */
    .club-section {
      margin-top: 1.75rem;
    }

    .club-section.first-section {
      margin-top: 0.35rem;
    }

    .club-section-header {
      display: flex;
      align-items: center;
      gap: 0.85rem;
      margin-bottom: 1rem;
    }

    .club-section-title {
      font-family: var(--font-serif);
      font-size: 1.22rem;
      font-weight: 700;
      color: var(--ink);
      white-space: nowrap;
      margin: 0;
    }

    .club-section-line {
      flex: 1;
      height: 1px;
      background: var(--border-strong);
    }

    .club-section-empty {
      font-size: 0.9rem;
      color: var(--ink-muted);
      padding: 0.85rem 1rem;
      background: var(--surface-alt);
      border: 1px dashed var(--border-strong);
      border-radius: var(--radius-sm);
    }

    /* Destaque do Clube (largura de 3 livros, altura compacta) e Cadeado de Bloqueio */
    .featured-book-banner {
      background: var(--surface);
      border: 1.5px solid var(--accent);
      border-radius: var(--radius);
      box-shadow: var(--shadow-lg);
      overflow: hidden;
      display: grid;
      grid-template-columns: minmax(200px, 240px) 1fr;
      cursor: pointer;
      transition: transform 0.15s, box-shadow 0.15s;
    }

    .featured-book-banner:hover {
      transform: translateY(-2px);
    }

    .featured-book-cover {
      min-height: 195px;
      position: relative;
      display: flex;
      align-items: flex-end;
      padding: 0.95rem;
      color: #fff;
      background-size: cover;
      background-position: center;
    }

    .featured-book-cover::after {
      content: "";
      position: absolute;
      inset: 0;
      background: linear-gradient(to top, rgba(20, 17, 14, 0.78) 0%, rgba(20, 17, 14, 0.14) 65%);
    }

    .featured-book-body {
      padding: 1rem 1.25rem;
      display: flex;
      flex-direction: column;
      gap: 0.4rem;
      min-width: 0;
    }

    .featured-badge-row {
      display: flex;
      align-items: center;
      gap: 0.45rem;
      flex-wrap: wrap;
    }

    .featured-pill {
      display: inline-flex;
      align-items: center;
      gap: 0.3rem;
      background: var(--accent);
      color: #fff;
      font-size: 0.72rem;
      font-weight: 700;
      letter-spacing: 0.03em;
      text-transform: uppercase;
      padding: 0.2rem 0.58rem;
      border-radius: 999px;
    }

    .locked-pill {
      display: inline-flex;
      align-items: center;
      gap: 0.3rem;
      background: rgba(31, 28, 24, 0.1);
      color: var(--ink-soft);
      font-size: 0.72rem;
      font-weight: 600;
      padding: 0.2rem 0.55rem;
      border-radius: 999px;
    }

    .featured-book-title {
      font-family: var(--font-serif);
      font-size: 1.32rem;
      line-height: 1.25;
      color: var(--ink);
    }

    .featured-book-synopsis {
      font-size: 0.89rem;
      color: var(--ink-soft);
      line-height: 1.5;
      margin-top: 0.05rem;
      display: -webkit-box;
      -webkit-line-clamp: 2;
      -webkit-box-orient: vertical;
      overflow: hidden;
    }

    .featured-book-footer {
      margin-top: auto;
      padding-top: 0.65rem;
      border-top: 1px solid var(--border);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 0.65rem;
      flex-wrap: wrap;
    }

    .lock-overlay {
      position: absolute;
      inset: 0;
      z-index: 2;
      background: rgba(24, 20, 16, 0.34);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 0.35rem;
      pointer-events: none;
    }

    .lock-overlay-badge {
      width: 44px;
      height: 44px;
      border-radius: 50%;
      background: rgba(255, 255, 255, 0.22);
      border: 1px solid rgba(255, 255, 255, 0.42);
      backdrop-filter: blur(3px);
      -webkit-backdrop-filter: blur(3px);
      display: flex;
      align-items: center;
      justify-content: center;
      color: rgba(255, 255, 255, 0.92);
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
    }

    .lock-overlay-label {
      font-size: 0.72rem;
      font-weight: 700;
      letter-spacing: 0.04em;
      text-transform: uppercase;
      color: rgba(255, 255, 255, 0.92);
      background: rgba(20, 17, 14, 0.48);
      padding: 0.14rem 0.52rem;
      border-radius: 999px;
    }

    .book-card.is-locked .book-cover-banner {
      filter: saturate(0.75);
    }

    .mod-card-bar {
      display: flex;
      gap: 0.4rem;
      flex-wrap: wrap;
      padding-top: 0.65rem;
      margin-top: 0.55rem;
      border-top: 1px dashed var(--border);
    }

    .locked-notice {
      background: var(--surface-alt);
      border: 1px dashed var(--border);
      border-radius: var(--radius-sm);
      padding: 1rem 1.15rem;
      display: flex;
      align-items: center;
      gap: 0.75rem;
      color: var(--ink-soft);
      font-size: 0.92rem;
    }

    .locked-notice-icon {
      width: 36px;
      height: 36px;
      flex-shrink: 0;
      border-radius: 50%;
      background: rgba(31, 28, 24, 0.08);
      display: flex;
      align-items: center;
      justify-content: center;
      color: var(--ink-muted);
    }

    .checkbox-row {
      display: flex;
      flex-direction: column;
      gap: 0.55rem;
      background: var(--surface-alt);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 0.75rem 0.9rem;
      margin-bottom: 1rem;
    }

    .checkbox-label {
      display: flex;
      align-items: center;
      gap: 0.55rem;
      font-size: 0.88rem;
      color: var(--ink);
      cursor: pointer;
      margin: 0;
    }

    .checkbox-label input {
      width: 16px;
      height: 16px;
      accent-color: var(--accent);
      cursor: pointer;
    }

    @media (max-width: 760px) {
      .featured-book-banner {
        grid-template-columns: 1fr;
      }
      .featured-book-cover {
        min-height: 185px;
      }
      .featured-book-body {
        padding: 1.15rem;
      }
      .featured-book-title {
        font-size: 1.38rem;
      }
    }

    /* Books Grid */
    .books-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(290px, 1fr));
      gap: 1.15rem;
    }

    .book-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      overflow: hidden;
      display: flex;
      flex-direction: column;
      transition: transform 0.15s, box-shadow 0.15s;
      cursor: pointer;
    }

    .book-card:hover {
      transform: translateY(-2px);
      box-shadow: var(--shadow-lg);
    }

    .book-cover-banner {
      height: 150px;
      position: relative;
      display: flex;
      align-items: flex-end;
      padding: 1rem;
      color: #fff;
      background-size: cover;
      background-position: center;
    }

    .book-cover-banner::after {
      content: '';
      position: absolute;
      inset: 0;
      background: linear-gradient(to top, rgba(20, 17, 14, 0.78) 0%, rgba(20, 17, 14, 0.12) 65%);
    }

    .book-cover-meta {
      position: relative;
      z-index: 1;
      width: 100%;
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      gap: 0.5rem;
    }

    .genre-tag {
      display: inline-block;
      padding: 0.2rem 0.55rem;
      border-radius: 999px;
      font-size: 0.72rem;
      font-weight: 600;
      background: rgba(255, 255, 255, 0.22);
      backdrop-filter: blur(4px);
      color: #fff;
    }

    .score-badge {
      display: inline-flex;
      align-items: center;
      gap: 0.25rem;
      padding: 0.25rem 0.6rem;
      border-radius: 999px;
      font-weight: 700;
      font-size: 0.82rem;
      background: #fff;
      color: var(--ink);
    }

    .score-badge.perfect {
      background: var(--gold-soft);
      color: var(--gold);
      border: 1px solid #F0D28A;
    }

    .book-card-body {
      padding: 1.05rem 1.1rem 1.15rem;
      display: flex;
      flex-direction: column;
      flex: 1;
      gap: 0.45rem;
    }

    .book-card-title {
      font-family: var(--font-serif);
      font-size: 1.2rem;
      font-weight: 700;
      line-height: 1.25;
    }

    .book-card-author {
      font-size: 0.86rem;
      color: var(--ink-muted);
    }

    .book-card-synopsis {
      font-size: 0.88rem;
      color: var(--ink-muted);
      display: -webkit-box;
      -webkit-line-clamp: 3;
      -webkit-box-orient: vertical;
      overflow: hidden;
      margin-top: 0.2rem;
    }

    .book-card-footer {
      margin-top: auto;
      padding-top: 0.85rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-size: 0.82rem;
      color: var(--ink-muted);
      border-top: 1px solid var(--surface-alt);
    }

    /* Book detail view */
    .back-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 1.1rem;
      gap: 0.5rem;
      flex-wrap: wrap;
    }

    .detail-hero {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      overflow: hidden;
      display: grid;
      grid-template-columns: 230px 1fr;
      margin-bottom: 1.4rem;
    }

    .detail-cover {
      min-height: 280px;
      background-size: cover;
      background-position: center;
      display: flex;
      align-items: flex-end;
      padding: 1rem;
      position: relative;
    }

    .detail-cover-label {
      background: rgba(20, 17, 14, 0.72);
      color: #fff;
      font-size: 0.75rem;
      font-weight: 600;
      padding: 0.25rem 0.6rem;
      border-radius: 999px;
    }

    .detail-info {
      padding: 1.5rem;
      display: flex;
      flex-direction: column;
      gap: 0.75rem;
    }

    .detail-info h1 {
      font-family: var(--font-serif);
      font-size: 1.9rem;
      line-height: 1.2;
    }

    .detail-meta {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem 1rem;
      font-size: 0.88rem;
      color: var(--ink-muted);
    }

    .mod-tag {
      display: inline-flex;
      align-items: center;
      gap: 0.3rem;
      padding: 0.18rem 0.55rem;
      border-radius: 999px;
      background: var(--mod-soft);
      color: var(--mod);
      font-size: 0.76rem;
      font-weight: 700;
    }

    .detail-stats {
      display: flex;
      flex-wrap: wrap;
      gap: 0.8rem;
      margin-top: auto;
      padding-top: 0.75rem;
      border-top: 1px solid var(--surface-alt);
    }

    .stat-box {
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 0.55rem 0.9rem;
      min-width: 120px;
    }

    .stat-label {
      font-size: 0.74rem;
      color: var(--ink-muted);
      text-transform: uppercase;
      letter-spacing: 0.04em;
    }

    .stat-value {
      font-family: var(--font-serif);
      font-size: 1.35rem;
      font-weight: 700;
    }

    /* Panel cards */
    .panel {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      padding: 1.35rem;
      margin-bottom: 1.35rem;
    }

    .panel-title {
      font-family: var(--font-serif);
      font-size: 1.25rem;
      margin-bottom: 0.35rem;
    }

    .panel-sub {
      font-size: 0.88rem;
      color: var(--ink-muted);
      margin-bottom: 1rem;
    }

    /* Rating 0 to 11 */
    .rating-scale {
      display: grid;
      grid-template-columns: repeat(12, minmax(0, 1fr));
      gap: 0.4rem;
    }

    .rate-btn {
      height: 44px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border);
      background: var(--bg);
      font-weight: 700;
      font-size: 0.95rem;
      transition: all 0.14s;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
    }

    .rate-btn:hover {
      border-color: var(--accent);
      background: var(--accent-soft);
      color: var(--accent);
    }

    .rate-btn.selected {
      background: var(--accent);
      border-color: var(--accent);
      color: #fff;
      box-shadow: 0 3px 10px rgba(180, 75, 42, 0.28);
    }

    .rate-btn.eleven {
      border-color: #E7C981;
      background: var(--gold-soft);
      color: var(--gold);
    }

    .rate-btn.eleven.selected {
      background: var(--gold);
      border-color: var(--gold);
      color: #fff;
      box-shadow: 0 3px 10px rgba(184, 125, 20, 0.35);
    }

    .rating-hint {
      margin-top: 0.7rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 0.5rem;
      flex-wrap: wrap;
      font-size: 0.85rem;
      color: var(--ink-muted);
    }

    /* Comments / Reviews */
    .comment-form {
      display: flex;
      flex-direction: column;
      gap: 0.65rem;
      margin-bottom: 1.4rem;
      padding-bottom: 1.25rem;
      border-bottom: 1px solid var(--surface-alt);
    }

    .comment-list {
      display: flex;
      flex-direction: column;
      gap: 1rem;
    }

    .comment-item {
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 1rem;
      background: var(--bg);
    }

    .comment-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 0.6rem;
      flex-wrap: wrap;
      margin-bottom: 0.55rem;
    }

    .user-chip {
      display: inline-flex;
      align-items: center;
      gap: 0.55rem;
      text-align: left;
      padding: 0.15rem 0.35rem 0.15rem 0.15rem;
      border-radius: 999px;
      transition: background 0.15s;
    }

    .user-chip:hover {
      background: var(--surface-alt);
    }

    .avatar {
      width: 32px;
      height: 32px;
      border-radius: 50%;
      background: var(--accent-soft);
      color: var(--accent);
      font-weight: 700;
      font-size: 0.82rem;
      display: grid;
      place-items: center;
      flex-shrink: 0;
    }

    .avatar.lg {
      width: 64px;
      height: 64px;
      font-size: 1.45rem;
    }

    .user-name {
      font-weight: 700;
      font-size: 0.92rem;
      color: var(--ink);
    }

    .comment-date {
      font-size: 0.78rem;
      color: var(--ink-muted);
    }

    .comment-body {
      font-size: 0.94rem;
      white-space: pre-wrap;
      margin-bottom: 0.65rem;
    }

    .comment-actions {
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }

    .replies-wrap {
      margin-top: 0.85rem;
      margin-left: 1.15rem;
      padding-left: 0.95rem;
      border-left: 2px solid var(--border);
      display: flex;
      flex-direction: column;
      gap: 0.7rem;
    }

    .reply-item {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 0.75rem 0.85rem;
    }

    .reply-box {
      margin-top: 0.75rem;
      display: flex;
      flex-direction: column;
      gap: 0.45rem;
    }

    /* Profile View */
    .profile-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 1.5rem;
      box-shadow: var(--shadow);
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 1.2rem;
      flex-wrap: wrap;
      margin-bottom: 1.4rem;
    }

    .profile-id {
      display: flex;
      align-items: center;
      gap: 1rem;
    }

    .profile-id h1 {
      font-family: var(--font-serif);
      font-size: 1.6rem;
      line-height: 1.2;
    }

    .profile-review-list {
      display: flex;
      flex-direction: column;
      gap: 1rem;
    }

    .profile-review-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 1.15rem 1.25rem;
      box-shadow: var(--shadow);
      display: flex;
      flex-direction: column;
      gap: 0.6rem;
    }

    .profile-review-top {
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 0.75rem;
      flex-wrap: wrap;
    }

    .profile-book-link {
      font-family: var(--font-serif);
      font-size: 1.15rem;
      font-weight: 700;
      color: var(--ink);
      text-align: left;
    }

    .profile-book-link:hover {
      color: var(--accent);
      text-decoration: underline;
    }

    /* Abas principais: Clube e Recomendações */
    .main-tabs-bar {
      background: var(--surface);
      border-bottom: 1px solid var(--border);
    }

    .main-tabs-inner {
      max-width: var(--max-w);
      margin: 0 auto;
      padding: 0 1.25rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 0.75rem;
      flex-wrap: wrap;
    }

    .main-tabs-group {
      display: flex;
      align-items: center;
      gap: 0.35rem;
      flex-wrap: wrap;
    }

    .tabs-filters {
      display: flex;
      align-items: center;
      gap: 0.55rem;
      margin-left: auto;
      padding: 0.4rem 0;
      flex: 1 1 320px;
      max-width: 470px;
      justify-content: flex-end;
    }

    .tabs-search-input {
      flex: 1 1 190px;
      min-width: 150px;
      padding: 0.44rem 0.78rem !important;
      font-size: 0.88rem !important;
    }

    .tabs-sort-select {
      width: auto !important;
      flex: 0 0 auto;
      padding: 0.44rem 0.72rem !important;
      font-size: 0.86rem !important;
    }

    @media (max-width: 820px) {
      .tabs-filters {
        max-width: 100%;
        width: 100%;
        margin-left: 0;
        padding-top: 0.1rem;
        padding-bottom: 0.65rem;
      }
    }

    .main-tab-btn {
      border: 0;
      background: transparent;
      color: var(--ink-muted);
      font-family: var(--font-sans);
      font-size: 0.94rem;
      font-weight: 600;
      padding: 0.78rem 1rem;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 0.45rem;
      border-bottom: 2.5px solid transparent;
      transition: color 0.15s, border-color 0.15s;
    }

    .main-tab-btn:hover {
      color: var(--ink);
    }

    .main-tab-btn.active {
      color: var(--accent);
      border-bottom-color: var(--accent);
    }

    .tab-count {
      font-size: 0.74rem;
      font-weight: 600;
      background: var(--surface-alt);
      color: var(--ink-muted);
      padding: 0.1rem 0.48rem;
      border-radius: 999px;
      border: 1px solid var(--border);
    }

    .main-tab-btn.active .tab-count {
      background: var(--accent-soft);
      color: var(--accent);
      border-color: transparent;
    }

    .rec-author-line {
      font-size: 0.8rem;
      color: var(--ink-muted);
      margin-top: 0.15rem;
    }

    .rec-author-link {
      border: 0;
      background: transparent;
      padding: 0;
      font: inherit;
      font-weight: 600;
      color: var(--accent);
      cursor: pointer;
    }

    .rec-author-link:hover {
      text-decoration: underline;
    }

    .reply-actions {
      display: flex;
      align-items: center;
      gap: 0.5rem;
      margin-top: 0.35rem;
    }

    /* Estante pessoal e detalhes do perfil */
    .profile-meta-pills {
      display: flex;
      flex-wrap: wrap;
      gap: 0.45rem;
      margin-top: 0.65rem;
    }

    .profile-pill {
      display: inline-flex;
      align-items: center;
      gap: 0.35rem;
      background: var(--surface-alt);
      border: 1px solid var(--border);
      color: var(--ink-soft);
      font-size: 0.8rem;
      padding: 0.25rem 0.65rem;
      border-radius: 999px;
    }

    .profile-pill strong {
      color: var(--ink);
      font-weight: 600;
    }

    .section-header-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 0.75rem;
      flex-wrap: wrap;
      margin-bottom: 0.85rem;
    }

    .personal-shelf-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
      gap: 1rem;
      margin-bottom: 2rem;
    }

    .personal-book-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      overflow: hidden;
      display: flex;
      flex-direction: column;
      box-shadow: var(--shadow-sm);
    }

    .personal-book-cover {
      height: 115px;
      position: relative;
      background-size: cover;
      background-position: center;
      display: flex;
      align-items: flex-end;
      justify-content: space-between;
      padding: 0.65rem 0.85rem;
    }

    .personal-book-cover::after {
      content: "";
      position: absolute;
      inset: 0;
      background: linear-gradient(to top, rgba(20, 17, 14, 0.72), rgba(20, 17, 14, 0.08));
    }

    .personal-book-cover > * {
      position: relative;
      z-index: 1;
    }

    .personal-book-body {
      padding: 0.95rem 1.05rem;
      display: flex;
      flex-direction: column;
      gap: 0.35rem;
      flex: 1;
    }

    .personal-book-title {
      font-family: var(--font-serif);
      font-size: 1.08rem;
      font-weight: 700;
      color: var(--ink);
      line-height: 1.25;
    }

    .personal-book-meta {
      font-size: 0.82rem;
      color: var(--ink-muted);
      line-height: 1.4;
    }

    .personal-book-notes {
      font-size: 0.87rem;
      color: var(--ink-soft);
      margin-top: 0.35rem;
      padding-top: 0.55rem;
      border-top: 1px solid var(--border);
      white-space: pre-wrap;
      line-height: 1.5;
    }

    .personal-book-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 0.45rem;
      margin-top: auto;
      padding-top: 0.65rem;
    }

    /* Modal */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      z-index: 60;
      background: rgba(20, 17, 14, 0.55);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 1rem;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal {
      width: 100%;
      max-width: 500px;
      max-height: 90vh;
      overflow-y: auto;
      background: var(--surface);
      border-radius: var(--radius);
      box-shadow: var(--shadow-lg);
      padding: 1.4rem;
      max-height: 92vh;
      overflow-y: auto;
    }

    .modal-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 1rem;
    }

    .modal-header h2 {
      font-family: var(--font-serif);
      font-size: 1.3rem;
    }

    .form-group {
      display: flex;
      flex-direction: column;
      gap: 0.35rem;
      margin-bottom: 0.9rem;
    }

    .form-group label {
      font-size: 0.85rem;
      font-weight: 600;
    }

    .form-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 0.75rem;
    }

    .auth-tabs {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 0.4rem;
      background: var(--surface-alt);
      padding: 0.3rem;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border);
      margin-bottom: 1rem;
    }

    .auth-tab {
      border: 0;
      background: transparent;
      color: var(--ink-muted);
      font-family: var(--font-sans);
      font-size: 0.88rem;
      font-weight: 600;
      padding: 0.5rem 0.75rem;
      border-radius: 6px;
      cursor: pointer;
      transition: background 0.15s, color 0.15s;
    }

    .auth-tab.active {
      background: var(--surface);
      color: var(--ink);
      box-shadow: var(--shadow-sm);
    }

    /* Toast */
    .toast {
      position: fixed;
      bottom: 1.25rem;
      right: 1.25rem;
      z-index: 80;
      background: var(--ink);
      color: #fff;
      padding: 0.75rem 1.05rem;
      border-radius: var(--radius-sm);
      box-shadow: var(--shadow-lg);
      font-size: 0.88rem;
      opacity: 0;
      transform: translateY(10px);
      pointer-events: none;
      transition: opacity 0.2s, transform 0.2s;
      max-width: 340px;
    }

    .toast.show {
      opacity: 1;
      transform: translateY(0);
    }

    .empty-state {
      text-align: center;
      padding: 2.5rem 1rem;
      color: var(--ink-muted);
      background: var(--surface);
      border: 1px dashed var(--border);
      border-radius: var(--radius);
    }

    @media (max-width: 720px) {
      .detail-hero {
        grid-template-columns: 1fr;
      }
      .detail-cover {
        min-height: 190px;
      }
      .rating-scale {
        grid-template-columns: repeat(6, minmax(0, 1fr));
      }
      .form-row {
        grid-template-columns: 1fr;
      }
      .replies-wrap {
        margin-left: 0.5rem;
        padding-left: 0.7rem;
      }
    }
    /* ================= MOEDAS E PARTICIPAÇÃO ================= */
    .participate-banner {
      margin-top: 1rem;
      padding: 0.85rem 1rem;
      background: var(--accent-soft);
      border: 1px solid rgba(180, 83, 42, 0.28);
      border-radius: var(--radius-sm);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 0.85rem;
      flex-wrap: wrap;
    }

    .participate-banner-info {
      display: flex;
      align-items: center;
      gap: 0.7rem;
      min-width: 0;
    }

    .participate-banner-text {
      font-size: 0.86rem;
      color: var(--ink-soft);
      line-height: 1.4;
    }

    .participate-banner-text strong {
      color: var(--ink);
      display: block;
      font-size: 0.92rem;
    }

    .btn-participate {
      background: var(--accent);
      color: #fff;
      border-color: var(--accent);
    }

    .btn-participate:hover {
      background: var(--accent-hover);
      border-color: var(--accent-hover);
    }

    .btn-participate.active {
      background: var(--mod);
      color: #fff;
      border-color: var(--mod);
    }

    .btn-participate.active:hover {
      background: #173a32;
    }

    .inline-primary-coin {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 22px;
      height: 22px;
      border-radius: 999px;
      vertical-align: middle;
      margin-left: 0.32rem;
      position: relative;
      flex-shrink: 0;
    }

    .inline-primary-coin.lg {
      width: 30px;
      height: 30px;
      margin-left: 0.45rem;
    }

    .coin-img {
      display: block;
      width: 100%;
      height: 100%;
      object-fit: contain;
      border-radius: 999px;
    }

    .coin-svg {
      display: block;
      width: 100%;
      height: 100%;
    }

    .profile-coins-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 1.15rem 1.35rem;
      margin-bottom: 1.85rem;
      box-shadow: var(--shadow);
      cursor: pointer;
      transition: border-color 0.15s, box-shadow 0.15s, transform 0.15s;
    }

    .profile-coins-card:hover {
      border-color: var(--accent);
      box-shadow: var(--shadow-lg);
      transform: translateY(-1px);
    }

    .profile-coins-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 0.75rem;
      flex-wrap: wrap;
      margin-bottom: 0.85rem;
    }

    .profile-coins-title-wrap {
      display: flex;
      align-items: center;
      gap: 0.55rem;
      flex-wrap: wrap;
    }

    .profile-coins-title {
      font-family: var(--font-serif);
      font-size: 1.12rem;
      font-weight: 700;
      color: var(--ink);
      margin: 0;
    }

    .profile-coins-count {
      font-size: 0.78rem;
      font-weight: 700;
      color: var(--accent);
      background: var(--accent-soft);
      padding: 0.14rem 0.55rem;
      border-radius: 999px;
    }

    .profile-coins-cta {
      font-size: 0.82rem;
      font-weight: 600;
      color: var(--accent);
    }

    .coins-showcase-row {
      display: flex;
      align-items: center;
      gap: 0.65rem;
      flex-wrap: wrap;
    }

    .coin-showcase-item {
      position: relative;
      width: 48px;
      height: 48px;
      border-radius: 999px;
      background: var(--surface-alt);
      border: 1.5px solid var(--border-strong);
      padding: 4px;
      display: flex;
      align-items: center;
      justify-content: center;
      transition: transform 0.15s, border-color 0.15s;
    }

    .coin-showcase-item.is-primary {
      border-color: var(--gold);
      box-shadow: 0 0 0 2px rgba(217, 155, 38, 0.22);
    }

    .coin-showcase-item:hover {
      transform: translateY(-2px) scale(1.06);
      border-color: var(--accent);
      z-index: 4;
    }

    .coin-tooltip {
      position: absolute;
      bottom: calc(100% + 8px);
      left: 50%;
      transform: translateX(-50%) translateY(4px);
      background: rgba(24, 21, 18, 0.94);
      color: #fff;
      padding: 0.4rem 0.65rem;
      border-radius: 8px;
      font-size: 0.75rem;
      line-height: 1.35;
      white-space: nowrap;
      pointer-events: none;
      opacity: 0;
      transition: opacity 0.14s, transform 0.14s;
      box-shadow: 0 6px 18px rgba(0, 0, 0, 0.22);
      z-index: 20;
      text-align: center;
    }

    .coin-tooltip strong {
      display: block;
      font-weight: 700;
      color: #fde68a;
    }

    .coin-showcase-item:hover .coin-tooltip,
    .inline-primary-coin:hover .coin-tooltip {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }

    .coins-modal-toolbar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 0.75rem;
      flex-wrap: wrap;
      margin-bottom: 1rem;
      padding-bottom: 0.75rem;
      border-bottom: 1px solid var(--border);
    }

    .coins-modal-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(148px, 1fr));
      gap: 0.85rem;
      max-height: 58vh;
      overflow-y: auto;
      padding: 0.2rem 0.1rem;
    }

    .coin-collection-card {
      position: relative;
      background: var(--surface-alt);
      border: 1.5px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 0.85rem 0.7rem;
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
      gap: 0.45rem;
      transition: border-color 0.15s, transform 0.15s, background 0.15s;
    }

    .coin-collection-card.selectable {
      cursor: pointer;
    }

    .coin-collection-card.selectable:hover {
      border-color: var(--accent);
      transform: translateY(-1px);
    }

    .coin-collection-card.selected {
      border-color: var(--accent);
      background: var(--accent-soft);
    }

    .coin-order-badge {
      position: absolute;
      top: 6px;
      right: 6px;
      background: var(--accent);
      color: #fff;
      font-size: 0.68rem;
      font-weight: 700;
      padding: 0.12rem 0.42rem;
      border-radius: 999px;
    }

    .coin-order-badge.primary {
      background: var(--gold);
      color: #1f1c18;
    }

    .coin-collection-art {
      width: 68px;
      height: 68px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .coin-collection-name {
      font-family: var(--font-serif);
      font-size: 0.92rem;
      font-weight: 700;
      color: var(--ink);
      line-height: 1.25;
    }

    .coin-collection-book {
      font-size: 0.78rem;
      color: var(--ink-soft);
      line-height: 1.3;
      background: none;
      border: none;
      padding: 0;
      cursor: pointer;
      font-family: inherit;
    }

    .coin-collection-book:hover {
      color: var(--accent);
      text-decoration: underline;
    }

    .coin-collection-month {
      font-size: 0.72rem;
      font-weight: 600;
      color: var(--ink-muted);
      background: var(--surface);
      border: 1px solid var(--border);
      padding: 0.1rem 0.45rem;
      border-radius: 999px;
    }

    .coin-preview-box {
      display: flex;
      align-items: center;
      gap: 0.85rem;
      padding: 0.75rem;
      background: var(--surface-alt);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      margin-bottom: 1rem;
    }

    .coin-preview-thumb {
      width: 56px;
      height: 56px;
      flex-shrink: 0;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    /* ================= COMUNICADOS DO MODERADOR ================= */
    .announcement-section {
      margin-bottom: 1.35rem;
    }

    .announcement-card {
      background: linear-gradient(135deg, #fffdf9 0%, #f8efe6 100%);
      border: 1.5px solid rgba(180, 83, 42, 0.32);
      border-radius: var(--radius);
      padding: 1.05rem 1.25rem;
      box-shadow: var(--shadow);
    }

    .announcement-top-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 0.65rem;
      flex-wrap: wrap;
      margin-bottom: 0.5rem;
    }

    .announcement-pill {
      display: inline-flex;
      align-items: center;
      gap: 0.35rem;
      background: var(--accent);
      color: #fff;
      font-size: 0.72rem;
      font-weight: 700;
      letter-spacing: 0.03em;
      text-transform: uppercase;
      padding: 0.2rem 0.6rem;
      border-radius: 999px;
    }

    .announcement-timer {
      font-size: 0.78rem;
      font-weight: 600;
      color: var(--ink-muted);
      background: var(--surface);
      border: 1px solid var(--border);
      padding: 0.18rem 0.6rem;
      border-radius: 999px;
    }

    .announcement-title {
      font-family: var(--font-serif);
      font-size: 1.22rem;
      font-weight: 700;
      color: var(--ink);
      margin: 0 0 0.3rem 0;
      line-height: 1.28;
    }

    .announcement-body {
      font-size: 0.92rem;
      color: var(--ink-soft);
      line-height: 1.55;
      white-space: pre-line;
      margin: 0;
    }

    .announcement-coin-bar {
      margin-top: 0.85rem;
      padding: 0.65rem 0.85rem;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 0.75rem;
      flex-wrap: wrap;
    }

    .announcement-coin-info {
      display: flex;
      align-items: center;
      gap: 0.65rem;
      min-width: 0;
    }

    .announcement-coin-art {
      width: 36px;
      height: 36px;
      flex-shrink: 0;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .announcement-mod-bar {
      margin-top: 0.8rem;
      padding-top: 0.65rem;
      border-top: 1px solid var(--border);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 0.5rem;
      flex-wrap: wrap;
    }

    .mod-announcement-empty {
      background: var(--surface);
      border: 1px dashed var(--border-strong);
      border-radius: var(--radius);
      padding: 0.8rem 1.1rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 0.75rem;
      flex-wrap: wrap;
    }

    .duration-presets {
      display: flex;
      gap: 0.4rem;
      flex-wrap: wrap;
      margin-bottom: 0.55rem;
    }

    .history-list {
      display: flex;
      flex-direction: column;
      gap: 0.75rem;
      max-height: 60vh;
      overflow-y: auto;
      padding-right: 0.15rem;
    }

    .history-item {
      background: var(--surface-alt);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 0.85rem 1rem;
    }

    .history-status {
      display: inline-flex;
      align-items: center;
      font-size: 0.72rem;
      font-weight: 700;
      padding: 0.14rem 0.52rem;
      border-radius: 999px;
      text-transform: uppercase;
      letter-spacing: 0.03em;
    }

    .history-status.active {
      background: rgba(31, 78, 67, 0.14);
      color: var(--mod);
    }

    .history-status.expired {
      background: rgba(31, 28, 24, 0.09);
      color: var(--ink-muted);
    }

    .history-status.ended {
      background: rgba(180, 83, 42, 0.14);
      color: var(--accent);
    }

  </style>
</head>
<body>
  <!-- Cabeçalho -->
  <header class="topbar">
    <div class="topbar-inner">
      <button class="brand" id="btnHome" type="button">
        <span class="brand-icon">CR</span>
        <span>
          <span class="brand-title">Clube de Resenhas</span>
          <span class="brand-sub">Gente Lendo Gera Gente Lendo</span>
        </span>
      </button>

      <nav class="nav-actions" id="navActions"></nav>
    </div>
  </header>

  <!-- Abas principais: Clube 2027, Cronograma e Recomendações -->
  <nav class="main-tabs-bar" aria-label="Seções principais">
    <div class="main-tabs-inner" id="mainTabsInner">
      <div class="main-tabs-group">
        <button type="button" class="main-tab-btn active" id="tabClub" data-main-tab="club">
          Clube 2027 <span class="tab-count" id="tabClubCount">0</span>
        </button>
        <button type="button" class="main-tab-btn" id="tabSchedule" data-main-tab="schedule">
          Cronograma <span class="tab-count" id="tabScheduleCount">0</span>
        </button>
        <button type="button" class="main-tab-btn" id="tabRecs" data-main-tab="recommendations">
          Recomendações <span class="tab-count" id="tabRecsCount">0</span>
        </button>
      </div>
      <div class="tabs-filters" id="tabsFilters">
        <input class="input tabs-search-input" type="search" id="searchInput" placeholder="Buscar por título, autor ou gênero..." />
        <select class="select tabs-sort-select" id="sortSelect" aria-label="Ordenar livros">
          <option value="recent">Mais recentes</option>
          <option value="rating">Melhor avaliados (0–11)</option>
          <option value="comments">Mais debatidos</option>
        </select>
      </div>
    </div>
  </nav>

  <!-- Faixa informativa do modo Demo (some automaticamente quando o Supabase estiver configurado) -->
  <div class="mode-banner" id="demoBanner">
    <div class="mode-banner-inner">
      <span><strong>Modo demonstração local:</strong> teste como Moderador ou Leitor. Para publicar no ar, preencha o Supabase no código.</span>
      <div class="demo-switch">
        <button type="button" class="pill-btn" id="btnQuickMod">Entrar como Moderador</button>
        <button type="button" class="pill-btn" id="btnQuickReader">Entrar como Leitor</button>
      </div>
    </div>
  </div>

  <!-- Conteúdo principal -->
  <main class="container" id="app"></main>

  <!-- Modal: Login simples por e-mail -->
  <div class="modal-backdrop" id="loginModal">
    <div class="modal" role="dialog" aria-modal="true" aria-labelledby="loginModalTitle">
      <div class="modal-header">
        <h2 id="loginModalTitle">Acessar sua conta</h2>
        <button type="button" class="btn btn-ghost btn-sm" id="closeLoginModal">Fechar</button>
      </div>
      <div class="auth-tabs" role="tablist">
        <button type="button" class="auth-tab active" id="tabAuthLogin" data-auth-mode="login">Entrar</button>
        <button type="button" class="auth-tab" id="tabAuthSignup" data-auth-mode="signup">Criar conta</button>
      </div>
      <p class="panel-sub" id="loginModalDesc">
        Entre direto com seu e-mail e uma senha curta — sem precisar abrir o e-mail.
      </p>
      <form id="loginForm">
        <div class="form-group">
          <label for="loginEmail">E-mail</label>
          <input class="input" type="email" id="loginEmail" required placeholder="voce@exemplo.com" autocomplete="email" />
        </div>
        <div class="form-group">
          <label for="loginPassword">Senha curta (mínimo 6 caracteres)</label>
          <input class="input" type="password" id="loginPassword" required minlength="6" placeholder="Ex.: 123456 ou uma palavra fácil" autocomplete="current-password" />
        </div>
        <div class="form-group" id="loginNameGroup" style="display:none;">
          <label for="loginName">Nome público no clube (opcional)</label>
          <input class="input" type="text" id="loginName" maxlength="40" placeholder="Como outros leitores vão te ver" />
        </div>
        <button type="submit" class="btn btn-primary" style="width:100%" id="loginSubmitBtn">Entrar</button>
      </form>
    </div>
  </div>

  <!-- Modal: Adicionar / Editar Livro (apenas Moderador) -->
  <div class="modal-backdrop" id="bookModal">
    <div class="modal" role="dialog" aria-modal="true" aria-labelledby="bookModalTitle">
      <div class="modal-header">
        <h2 id="bookModalTitle">Adicionar livro para discussão</h2>
        <button type="button" class="btn btn-ghost btn-sm" id="closeBookModal">Fechar</button>
      </div>
      <form id="bookForm">
        <input type="hidden" id="bookEditId" />
        <div class="form-group">
          <label for="bookTitle">Título do livro</label>
          <input class="input" type="text" id="bookTitle" required placeholder="Ex.: A Hora da Estrela" />
        </div>
        <div class="form-row">
          <div class="form-group">
            <label for="bookAuthor">Autor(a)</label>
            <input class="input" type="text" id="bookAuthor" required placeholder="Ex.: Clarice Lispector" />
          </div>
          <div class="form-group">
            <label for="bookPublisher">Editora</label>
            <input class="input" type="text" id="bookPublisher" placeholder="Ex.: Rocco, Companhia das Letras" />
          </div>
        </div>
        <div class="form-row">
          <div class="form-group">
            <label for="bookPages">Quantidade de páginas</label>
            <input class="input" type="number" id="bookPages" min="1" max="20000" placeholder="Ex.: 256" />
          </div>
          <div class="form-group">
            <label for="bookGenre">Gênero</label>
            <input class="input" type="text" id="bookGenre" required placeholder="Ex.: Ficção, Fantasia, Clássico" />
          </div>
        </div>
        <div class="form-group">
          <label for="bookCoverUrl">URL da capa (opcional)</label>
          <input class="input" type="text" id="bookCoverUrl" placeholder="https://..." />
        </div>
        <div class="form-row">
          <div class="form-group">
            <label for="bookCoinName">Nome da moeda (opcional)</label>
            <input class="input" type="text" id="bookCoinName" placeholder="Ex.: Moeda do Sertão" />
          </div>
          <div class="form-group">
            <label for="bookCoinImageUrl">Imagem da moeda (.png no GitHub)</label>
            <input class="input" type="text" id="bookCoinImageUrl" placeholder="moedas/livro.png" />
          </div>
        </div>
        <div class="form-group">
          <label for="bookSynopsis">Sinopse / texto de abertura do moderador</label>
          <textarea class="textarea" id="bookSynopsis" rows="4" required placeholder="Apresente o livro e convide os leitores para a discussão..."></textarea>
        </div>
        <div class="checkbox-row">
          <label class="checkbox-label">
            <input type="checkbox" id="bookIsLocked" checked />
            <span>Manter livro bloqueado (impede avaliações e comentários até você desbloquear)</span>
          </label>
          <label class="checkbox-label">
            <input type="checkbox" id="bookIsFeatured" />
            <span>Colocar este livro em destaque no topo do Clube 2027</span>
          </label>
          <label class="checkbox-label">
            <input type="checkbox" id="bookIsRead" />
            <span>Marcar livro como já lido (exibir na seção "Lidos")</span>
          </label>
        </div>
        <button type="submit" class="btn btn-mod" style="width:100%" id="bookSubmitBtn">Publicar livro</button>
      </form>
    </div>
  </div>

  <!-- Modal: Editar Perfil -->
  <div class="modal-backdrop" id="profileModal">
    <div class="modal" role="dialog" aria-modal="true" aria-labelledby="profileModalTitle">
      <div class="modal-header">
        <h2 id="profileModalTitle">Editar meu perfil</h2>
        <button type="button" class="btn btn-ghost btn-sm" id="closeProfileModal">Fechar</button>
      </div>
      <form id="profileForm">
        <div class="form-group">
          <label for="profileDisplayName">Nome de exibição</label>
          <input class="input" type="text" id="profileDisplayName" required maxlength="40" />
        </div>
        <div class="form-group">
          <label for="profileBio">Bio literária</label>
          <textarea class="textarea" id="profileBio" rows="3" maxlength="260" placeholder="Conte um pouco sobre você, o que gosta de ler ou suas referências..."></textarea>
        </div>
        <div class="form-row">
          <div class="form-group">
            <label for="profileFavoriteGenre">Gênero favorito (opcional)</label>
            <input class="input" type="text" id="profileFavoriteGenre" maxlength="50" placeholder="Ex.: Ficção Científica, Romance" />
          </div>
          <div class="form-group">
            <label for="profileReadingGoal">Meta de livros no ano (opcional)</label>
            <input class="input" type="number" id="profileReadingGoal" min="1" max="500" placeholder="Ex.: 24" />
          </div>
        </div>
        <div class="form-group">
          <label for="profileCurrentReading">Lendo agora (opcional)</label>
          <input class="input" type="text" id="profileCurrentReading" maxlength="80" placeholder="Ex.: Grande Sertão: Veredas" />
        </div>
        <div class="form-group">
          <label for="profileNewPassword">Definir ou trocar senha (opcional, mín. 6 caracteres)</label>
          <input class="input" type="password" id="profileNewPassword" minlength="6" placeholder="Deixe em branco para manter a atual" autocomplete="new-password" />
        </div>
        <button type="submit" class="btn btn-primary" style="width:100%" id="profileSubmitBtn">Salvar perfil</button>
      </form>
    </div>
  </div>

  <!-- Modal: Adicionar / Editar Leitura Pessoal (apenas no perfil do usuário) -->
  <div class="modal-backdrop" id="userBookModal">
    <div class="modal" role="dialog" aria-modal="true" aria-labelledby="userBookModalTitle">
      <div class="modal-header">
        <h2 id="userBookModalTitle">Adicionar leitura feita</h2>
        <button type="button" class="btn btn-ghost btn-sm" id="closeUserBookModal">Fechar</button>
      </div>
      <p class="panel-sub" style="margin-bottom:0.9rem;">
        Este livro aparece apenas na sua estante pessoal de perfil (visível para quem visitar seu perfil, sem aparecer na aba principal do clube).
      </p>
      <form id="userBookForm">
        <input type="hidden" id="userBookEditId" />
        <div class="form-group">
          <label for="userBookTitle">Título do livro</label>
          <input class="input" type="text" id="userBookTitle" required placeholder="Ex.: Memórias Póstumas de Brás Cubas" />
        </div>
        <div class="form-row">
          <div class="form-group">
            <label for="userBookAuthor">Autor(a)</label>
            <input class="input" type="text" id="userBookAuthor" required placeholder="Ex.: Machado de Assis" />
          </div>
          <div class="form-group">
            <label for="userBookPublisher">Editora</label>
            <input class="input" type="text" id="userBookPublisher" placeholder="Ex.: Antofágica" />
          </div>
        </div>
        <div class="form-row">
          <div class="form-group">
            <label for="userBookPages">Quantidade de páginas</label>
            <input class="input" type="number" id="userBookPages" min="1" max="20000" placeholder="Ex.: 320" />
          </div>
          <div class="form-group">
            <label for="userBookGenre">Gênero (opcional)</label>
            <input class="input" type="text" id="userBookGenre" placeholder="Ex.: Clássico, Fantasia" />
          </div>
        </div>
        <div class="form-row">
          <div class="form-group">
            <label for="userBookScore">Minha nota (0 a 11, opcional)</label>
            <select class="select" id="userBookScore" style="width:100%">
              <option value="">Sem nota</option>
              <option value="11">11 / 11</option>
              <option value="10">10 / 11</option>
              <option value="9">9 / 11</option>
              <option value="8">8 / 11</option>
              <option value="7">7 / 11</option>
              <option value="6">6 / 11</option>
              <option value="5">5 / 11</option>
              <option value="4">4 / 11</option>
              <option value="3">3 / 11</option>
              <option value="2">2 / 11</option>
              <option value="1">1 / 11</option>
              <option value="0">0 / 11</option>
            </select>
          </div>
          <div class="form-group">
            <label for="userBookCoverUrl">URL da capa (opcional)</label>
            <input class="input" type="text" id="userBookCoverUrl" placeholder="https://..." />
          </div>
        </div>
        <div class="form-group">
          <label for="userBookNotes">Minhas impressões / resenha (opcional)</label>
          <textarea class="textarea" id="userBookNotes" rows="3" placeholder="O que você achou desta leitura?"></textarea>
        </div>
        <button type="submit" class="btn btn-primary" style="width:100%" id="userBookSubmitBtn">Salvar na minha estante</button>
      </form>
    </div>
  </div>

  <!-- Modal: Recomendar / Editar Livro na aba Recomendações (qualquer usuário logado) -->
  <div class="modal-backdrop" id="recBookModal">
    <div class="modal" role="dialog" aria-modal="true" aria-labelledby="recBookModalTitle">
      <div class="modal-header">
        <h2 id="recBookModalTitle">Recomendar um livro</h2>
        <button type="button" class="btn btn-ghost btn-sm" id="closeRecBookModal">Fechar</button>
      </div>
      <p class="panel-sub" style="margin-bottom:0.9rem;">
        Compartilhe uma sugestão de leitura na aba <strong>Recomendações</strong>. Outros leitores poderão avaliar e comentar abaixo.
      </p>
      <form id="recBookForm">
        <input type="hidden" id="recBookEditId" />
        <div class="form-group">
          <label for="recBookTitle">Título do livro</label>
          <input class="input" type="text" id="recBookTitle" required placeholder="Ex.: O Nome do Vento" />
        </div>
        <div class="form-row">
          <div class="form-group">
            <label for="recBookAuthor">Autor(a)</label>
            <input class="input" type="text" id="recBookAuthor" required placeholder="Ex.: Patrick Rothfuss" />
          </div>
          <div class="form-group">
            <label for="recBookPublisher">Editora</label>
            <input class="input" type="text" id="recBookPublisher" placeholder="Ex.: Arqueiro" />
          </div>
        </div>
        <div class="form-row">
          <div class="form-group">
            <label for="recBookPages">Quantidade de páginas</label>
            <input class="input" type="number" id="recBookPages" min="1" max="20000" placeholder="Ex.: 656" />
          </div>
          <div class="form-group">
            <label for="recBookGenre">Gênero (opcional)</label>
            <input class="input" type="text" id="recBookGenre" placeholder="Ex.: Fantasia, Romance" />
          </div>
        </div>
        <div class="form-row">
          <div class="form-group">
            <label for="recBookScore">Minha nota (0 a 11, opcional)</label>
            <select class="select" id="recBookScore" style="width:100%">
              <option value="">Sem nota</option>
              <option value="11">11 / 11</option>
              <option value="10">10 / 11</option>
              <option value="9">9 / 11</option>
              <option value="8">8 / 11</option>
              <option value="7">7 / 11</option>
              <option value="6">6 / 11</option>
              <option value="5">5 / 11</option>
              <option value="4">4 / 11</option>
              <option value="3">3 / 11</option>
              <option value="2">2 / 11</option>
              <option value="1">1 / 11</option>
              <option value="0">0 / 11</option>
            </select>
          </div>
          <div class="form-group">
            <label for="recBookCoverUrl">URL da capa (opcional)</label>
            <input class="input" type="text" id="recBookCoverUrl" placeholder="https://..." />
          </div>
        </div>
        <div class="form-group">
          <label for="recBookNotes">Por que você recomenda este livro? / Resenha (opcional)</label>
          <textarea class="textarea" id="recBookNotes" rows="3" placeholder="Conte o que mais gostou e por que vale a leitura..."></textarea>
        </div>
        <button type="submit" class="btn btn-primary" style="width:100%" id="recBookSubmitBtn">Publicar recomendação</button>
      </form>
    </div>
  </div>

  <!-- Modal: Início da Leitura (Moderador) -->
  <div class="modal-backdrop" id="startDateModal">
    <div class="modal" role="dialog" aria-modal="true" aria-labelledby="startDateModalTitle">
      <div class="modal-header">
        <h2 id="startDateModalTitle">Início da leitura</h2>
        <button type="button" class="btn btn-ghost btn-sm" id="closeStartDateModal">Fechar</button>
      </div>
      <p class="panel-sub" style="margin-bottom:0.9rem;">
        Escolha a data de início para este livro do Clube 2027 (exibida no formato brasileiro DD/MM/AAAA).
      </p>
      <form id="startDateForm">
        <input type="hidden" id="startDateBookId" />
        <div class="form-group">
          <button type="button" class="btn btn-outline" style="width:100%" id="btnUseTodayDate">
            1. Usar data atual (hoje)
          </button>
        </div>
        <div class="form-group">
          <label for="startDateInput">2. Ou escolher outra data</label>
          <input class="input" type="date" id="startDateInput" />
        </div>
        <div style="display:flex; gap:0.5rem;">
          <button type="submit" class="btn btn-mod" style="flex:1" id="startDateSubmitBtn">Salvar data</button>
          <button type="button" class="btn btn-ghost" id="btnClearStartDate">Limpar</button>
        </div>
      </form>
    </div>
  </div>

  <!-- Modal: Status da Leitura (Moderador) -->
  <div class="modal-backdrop" id="readingStatusModal">
    <div class="modal" role="dialog" aria-modal="true" aria-labelledby="readingStatusModalTitle">
      <div class="modal-header">
        <h2 id="readingStatusModalTitle">Status da leitura</h2>
        <button type="button" class="btn btn-ghost btn-sm" id="closeReadingStatusModal">Fechar</button>
      </div>
      <p class="panel-sub" style="margin-bottom:0.9rem;">
        Digite o status que deseja exibir no canto superior do livro (ex.: Em andamento, Leitura atual, Finalizado, Próxima leitura...).
      </p>
      <form id="readingStatusForm">
        <input type="hidden" id="readingStatusBookId" />
        <div class="form-group">
          <label for="readingStatusInput">Status da leitura</label>
          <input class="input" type="text" id="readingStatusInput" maxlength="45" placeholder="Digite o status..." />
        </div>
        <div style="display:flex; gap:0.5rem;">
          <button type="submit" class="btn btn-mod" style="flex:1" id="readingStatusSubmitBtn">Salvar status</button>
          <button type="button" class="btn btn-ghost" id="btnClearReadingStatus">Limpar</button>
        </div>
      </form>
    </div>
  </div>

  <!-- Modal: Adicionar / Editar Leitura no Cronograma (Moderador) -->
  <div class="modal-backdrop" id="scheduleModal">
    <div class="modal" role="dialog" aria-modal="true" aria-labelledby="scheduleModalTitle">
      <div class="modal-header">
        <h2 id="scheduleModalTitle">Adicionar leitura ao cronograma</h2>
        <button type="button" class="btn btn-ghost btn-sm" id="closeScheduleModal">Fechar</button>
      </div>
      <form id="scheduleForm">
        <input type="hidden" id="scheduleEditId" />
        <div class="form-group">
          <label for="scheduleBookSelect">Livro (base do Clube 2027)</label>
          <select class="select" id="scheduleBookSelect" required style="width:100%"></select>
        </div>
        <div class="form-row">
          <div class="form-group">
            <label for="scheduleStartDate">Data de início</label>
            <input class="input" type="date" id="scheduleStartDate" required />
          </div>
          <div class="form-group">
            <label for="scheduleEndDate">Data fim</label>
            <input class="input" type="date" id="scheduleEndDate" required />
          </div>
        </div>
        <button type="submit" class="btn btn-mod" style="width:100%" id="scheduleSubmitBtn">Salvar no cronograma</button>
      </form>
    </div>
  </div>

  <div class="toast" id="toast" role="status" aria-live="polite"></div>

  <!-- Modal: Configurar Moeda do Livro (Moderador) -->
  <div class="modal-backdrop" id="coinConfigModal">
    <div class="modal" role="dialog" aria-modal="true" aria-labelledby="coinConfigModalTitle">
      <div class="modal-header">
        <h2 id="coinConfigModalTitle">Moeda do livro</h2>
        <button type="button" class="btn btn-ghost btn-sm" id="closeCoinConfigModal">Fechar</button>
      </div>
      <form id="coinConfigForm">
        <input type="hidden" id="coinConfigBookId" />
        <div class="coin-preview-box">
          <div class="coin-preview-thumb" id="coinConfigPreview"></div>
          <div style="font-size:0.84rem; color:var(--ink-soft); line-height:1.4;">
            <strong id="coinConfigBookTitle" style="color:var(--ink); display:block;"></strong>
            A moeda será entregue automaticamente a quem clicou em <strong>Participar</strong> quando este livro for marcado como <strong>Lido</strong>.
          </div>
        </div>
        <div class="form-group">
          <label for="coinConfigName">Nome da moeda</label>
          <input class="input" type="text" id="coinConfigName" placeholder="Ex.: Moeda do Sertão" />
        </div>
        <div class="form-group">
          <label for="coinConfigImageUrl">Caminho ou URL da imagem (.png)</label>
          <input class="input" type="text" id="coinConfigImageUrl" placeholder="moedas/auto-da-compadecida.png" />
          <div style="font-size:0.78rem; color:var(--ink-muted); margin-top:0.35rem;">
            Apenas arquivos <code>.png</code>. Você pode subir na pasta <code>moedas/</code> do GitHub e digitar <code>moedas/arquivo.png</code>.
          </div>
        </div>
        <div style="display:flex; gap:0.5rem; justify-content:flex-end;">
          <button type="submit" class="btn btn-mod">Salvar moeda</button>
        </div>
      </form>
    </div>
  </div>

  <!-- Modal: Coleção de Moedas do Perfil -->
  <div class="modal-backdrop" id="coinsModal">
    <div class="modal" style="max-width:640px;" role="dialog" aria-modal="true" aria-labelledby="coinsModalTitle">
      <div class="modal-header">
        <h2 id="coinsModalTitle">Moedas conquistadas</h2>
        <button type="button" class="btn btn-ghost btn-sm" id="closeCoinsModal">Fechar</button>
      </div>
      <div id="coinsModalContent"></div>
    </div>
  </div>

  <!-- Modal: Criar / Editar Comunicado (Moderador) -->
  <div class="modal-backdrop" id="announcementModal">
    <div class="modal" style="max-width:560px;" role="dialog" aria-modal="true" aria-labelledby="announcementModalTitle">
      <div class="modal-header">
        <h2 id="announcementModalTitle">Novo comunicado</h2>
        <button type="button" class="btn btn-ghost btn-sm" id="closeAnnouncementModal">Fechar</button>
      </div>
      <form id="announcementForm">
        <input type="hidden" id="announcementEditId" />
        <div class="form-group">
          <label for="announcementTitleInput">Título do comunicado</label>
          <input class="input" type="text" id="announcementTitleInput" required placeholder="Ex.: Encontro de abertura do Clube 2027!" />
        </div>
        <div class="form-group">
          <label for="announcementBodyInput">Texto do comunicado</label>
          <textarea class="textarea" id="announcementBodyInput" rows="4" required placeholder="Escreva seu aviso para os leitores..."></textarea>
        </div>
        <div class="form-group">
          <label for="announcementExpiresInput">Ficar visível até (data e hora)</label>
          <div class="duration-presets">
            <button type="button" class="btn btn-outline btn-sm" data-ann-preset="24">+24 horas</button>
            <button type="button" class="btn btn-outline btn-sm" data-ann-preset="72">+3 dias</button>
            <button type="button" class="btn btn-outline btn-sm" data-ann-preset="168">+7 dias</button>
            <button type="button" class="btn btn-outline btn-sm" data-ann-preset="360">+15 dias</button>
            <button type="button" class="btn btn-outline btn-sm" data-ann-preset="720">+30 dias</button>
          </div>
          <input class="input" type="datetime-local" id="announcementExpiresInput" required />
        </div>
        <div class="checkbox-row" style="margin-bottom:0.85rem;">
          <label class="checkbox-label">
            <input type="checkbox" id="announcementHasCoin" />
            <span>Adicionar moeda resgatável neste comunicado (só pode ser resgatada enquanto estiver visível)</span>
          </label>
        </div>
        <div id="announcementCoinFields" style="display:none;">
          <div class="coin-preview-box">
            <div class="coin-preview-thumb" id="announcementCoinPreview"></div>
            <div style="font-size:0.82rem; color:var(--ink-soft); line-height:1.4;">
              <strong style="color:var(--ink); display:block;">Moeda do comunicado</strong>
              Quem resgatar enquanto o comunicado estiver no ar mantém a moeda permanentemente no perfil.
            </div>
          </div>
          <div class="form-row">
            <div class="form-group">
              <label for="announcementCoinName">Nome da moeda</label>
              <input class="input" type="text" id="announcementCoinName" placeholder="Ex.: Moeda de Abertura 2027" />
            </div>
            <div class="form-group">
              <label for="announcementCoinImage">Imagem da moeda (.png)</label>
              <input class="input" type="text" id="announcementCoinImage" placeholder="moedas/abertura.png" />
            </div>
          </div>
        </div>
        <div style="display:flex; gap:0.5rem; justify-content:flex-end; margin-top:0.5rem;">
          <button type="submit" class="btn btn-mod" id="announcementSubmitBtn">Publicar comunicado</button>
        </div>
      </form>
    </div>
  </div>

  <!-- Modal: Histórico de Comunicados (Apenas Moderador) -->
  <div class="modal-backdrop" id="announcementHistoryModal">
    <div class="modal" style="max-width:640px;" role="dialog" aria-modal="true" aria-labelledby="announcementHistoryTitle">
      <div class="modal-header">
        <h2 id="announcementHistoryTitle">Histórico de comunicados</h2>
        <button type="button" class="btn btn-ghost btn-sm" id="closeAnnouncementHistoryModal">Fechar</button>
      </div>
      <div id="announcementHistoryContent"></div>
    </div>
  </div>

  <script>
    /* =========================================================================
       CONFIGURAÇÃO PARA PUBLICAÇÃO NO GITHUB PAGES + SUPABASE
       -------------------------------------------------------------------------
       1. Crie um projeto gratuito em https://supabase.com
       2. Execute o arquivo supabase_schema.sql no SQL Editor do Supabase
       3. Preencha as 3 linhas abaixo com os dados do seu projeto
       Enquanto SUPABASE_URL ficar vazio (""), o site roda em Modo Demonstração
       local no navegador para você testar tudo livremente.
       ========================================================================= */
    const CONFIG = {
      SUPABASE_URL: "https://ipqqqztupuublfmtnvnx.supabase.co",
      SUPABASE_ANON_KEY: "sb_publishable_M6p1N1WpEleT9KB5Dfw2Cw_ewq4gXoD",
      MODERATOR_EMAIL: "davi.dallastella@gmail.com"
    };

    const USE_SUPABASE = Boolean(CONFIG.SUPABASE_URL && CONFIG.SUPABASE_ANON_KEY);
    const STORAGE_KEY = "clube_resenhas_demo_v1";

    const COVER_GRADIENTS = [
      "linear-gradient(135deg, #2C3E50 0%, #B44B2A 100%)",
      "linear-gradient(135deg, #234E47 0%, #5B8C7A 100%)",
      "linear-gradient(135deg, #4A2545 0%, #9E4770 100%)",
      "linear-gradient(135deg, #3D315B 0%, #70587C 100%)",
      "linear-gradient(135deg, #5C3D2E 0%, #B87D14 100%)"
    ];

    function defaultDemoData() {
      return {
        currentUserId: "u_mod",
        profiles: [
          {
            id: "u_mod",
            email: CONFIG.MODERATOR_EMAIL,
            display_name: "Moderação do Clube",
            bio: "Curadoria oficial das leituras do mês.",
            is_moderator: true
          },
          {
            id: "u_clara",
            email: "clara@leitores.com",
            display_name: "Clara Mendes",
            bio: "Apaixonada por literatura brasileira, ficção especulativa e cafés longos.",
            is_moderator: false
          },
          {
            id: "u_rafael",
            email: "rafael@leitores.com",
            display_name: "Rafael Duarte",
            bio: "Lendo um clássico por mês e dando nota 11 só para livros inesquecíveis.",
            is_moderator: false
          }
        ],
        books: [
          {
            id: "b_1",
            title: "Dom Casmurro",
            author: "Machado de Assis",
            publisher: "Garnier",
            pages: 256,
            genre: "Clássico Brasileiro",
            cover_url: "",
            gradient: COVER_GRADIENTS[0],
            synopsis: "Bentinho narra sua própria história e o ciúme que consome sua relação com Capitu. Um convite para debater narrador não confiável, ironia machadiana e os detalhes que mudam a cada releitura.",
            created_at: "2026-11-28T18:00:00Z"
          },
          {
            id: "b_2",
            title: "Duna",
            author: "Frank Herbert",
            publisher: "Aleph",
            pages: 680,
            genre: "Ficção Científica",
            cover_url: "",
            gradient: COVER_GRADIENTS[4],
            synopsis: "Em Arrakis, o único planeta onde se produz a especiaria melange, política, ecologia e religião colidem na jornada de Paul Atreides. Vale o selo raro de nota 11?",
            created_at: "2026-12-03T15:30:00Z"
          },
          {
            id: "b_3",
            title: "Torto Arado",
            author: "Itamar Vieira Junior",
            publisher: "Todavia",
            pages: 264,
            genre: "Romance Contemporâneo",
            cover_url: "",
            gradient: COVER_GRADIENTS[1],
            synopsis: "Nas profundezas do sertão baiano, as irmãs Bibiana e Belonísia têm suas vidas marcadas por um acidente na infância e pela luta por terra, voz e dignidade.",
            created_at: "2026-12-07T20:10:00Z"
          }
        ],
        ratings: [
          { book_id: "b_1", user_id: "u_clara", score: 11 },
          { book_id: "b_1", user_id: "u_rafael", score: 9 },
          { book_id: "b_2", user_id: "u_rafael", score: 11 },
          { book_id: "b_2", user_id: "u_clara", score: 8 },
          { book_id: "b_3", user_id: "u_clara", score: 10 }
        ],
        userBooks: [],
        schedule: [],
        comments: [
          {
            id: "c_1",
            book_id: "b_1",
            user_id: "u_clara",
            parent_id: null,
            body: "Reler Machado depois de adulta muda tudo: fica evidente o quanto o Bentinho manipula cada cena para convencer o leitor. Dei 11 sem pensar duas vezes!",
            created_at: "2026-11-29T14:20:00Z"
          },
          {
            id: "c_2",
            book_id: "b_1",
            user_id: "u_rafael",
            parent_id: "c_1",
            body: "Concordo demais! A cena do espelho e o jeito como ele interrompe o próprio relato entregam a obsessão dele.",
            created_at: "2026-11-29T19:05:00Z"
          },
          {
            id: "c_3",
            book_id: "b_2",
            user_id: "u_rafael",
            parent_id: null,
            body: "A construção de mundo de Arrakis é absurda. O ritmo no começo exige paciência, mas a partir da metade vira uma obra-prima absoluta.",
            created_at: "2026-12-04T21:15:00Z"
          },
          {
            id: "c_4",
            book_id: "b_3",
            user_id: "u_clara",
            parent_id: null,
            body: "Escrita poética e cortante ao mesmo tempo. A transição das vozes narrativas me prendeu até a última página.",
            created_at: "2026-12-08T11:40:00Z"
          }
        ]
      };
    }

    const state = {
      view: "catalog", // "catalog" | "book" | "profile"
      activeBookId: null,
      activeProfileId: null,
      search: "",
      sort: "recent",
      activeTab: "club", // 'club' | 'schedule' | 'recommendations'
      scheduleYear: 2027,
      replyingToId: null,
      replyingRootId: null,
      replyingToName: "",
      confirmDeleteBookId: null,
      confirmDeleteUserBookId: null,
      confirmDeleteScheduleId: null,
      authMode: "login",
      coinsModalProfileId: null,
      coinsEditMode: false,
      coinsDraftIds: [],
      supabase: null,
      authUser: null,
      data: USE_SUPABASE
        ? { currentUserId: null, profiles: [], books: [], ratings: [], comments: [], userBooks: [], schedule: [], participations: [], announcements: [], announcementClaims: [] }
        : defaultDemoData()
    };

    /* ================= PERSISTÊNCIA DEMO ================= */
    function loadDemoState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          if (parsed && Array.isArray(parsed.books)) {
            state.data = parsed;
          }
        }
      } catch (err) {
        // Segue em memória se localStorage estiver indisponível
      }
    }

    function saveDemoState() {
      if (USE_SUPABASE) return;
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state.data));
      } catch (err) {
        // Ignora silenciosamente
      }
    }

    /* ================= INTEGRAÇÃO SUPABASE ================= */
    function loadScript(src) {
      return new Promise((resolve, reject) => {
        const s = document.createElement("script");
        s.src = src;
        s.onload = resolve;
        s.onerror = reject;
        document.head.appendChild(s);
      });
    }

    async function initSupabase() {
      try {
        await loadScript("https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2");
        const cleanUrl = CONFIG.SUPABASE_URL.trim().replace(/\/rest\/v1\/?$/i, "").replace(/\/+$/, "");
        state.supabase = window.supabase.createClient(cleanUrl, CONFIG.SUPABASE_ANON_KEY.trim());

        const { data: sessionData } = await state.supabase.auth.getSession();
        if (sessionData && sessionData.session && sessionData.session.user) {
          state.authUser = sessionData.session.user;
          state.data.currentUserId = sessionData.session.user.id;
        } else {
          state.authUser = null;
          state.data.currentUserId = null;
        }

        state.supabase.auth.onAuthStateChange(async (_event, session) => {
          state.authUser = session && session.user ? session.user : null;
          state.data.currentUserId = state.authUser ? state.authUser.id : null;
          await fetchSupabaseData();
          render();
        });

        await fetchSupabaseData();
      } catch (err) {
        console.error("Erro ao inicializar Supabase:", err);
        showToast("Erro ao conectar ao Supabase: " + (err && err.message ? err.message : err));
      }
    }

    async function fetchSupabaseData() {
      if (!state.supabase) return;
      const [booksRes, profilesRes, ratingsRes, commentsRes, userBooksRes, scheduleRes, partRes, annRes, annClaimsRes] = await Promise.all([
        state.supabase.from("books").select("*").order("created_at", { ascending: false }),
        state.supabase.from("profiles").select("*"),
        state.supabase.from("ratings").select("*"),
        state.supabase.from("comments").select("*").order("created_at", { ascending: true }),
        state.supabase.from("user_books").select("*").order("created_at", { ascending: false }),
        state.supabase.from("reading_schedule").select("*").order("start_date", { ascending: true }),
        state.supabase.from("book_participations").select("*").order("created_at", { ascending: true }),
        state.supabase.from("announcements").select("*").order("created_at", { ascending: false }),
        state.supabase.from("announcement_claims").select("*").order("claimed_at", { ascending: true })
      ]);

      state.data.books = (booksRes.data || []).map((b, idx) => ({
        ...b,
        gradient: COVER_GRADIENTS[idx % COVER_GRADIENTS.length]
      }));
      state.data.profiles = profilesRes.data || [];
      state.data.ratings = ratingsRes.data || [];
      state.data.comments = commentsRes.data || [];
      state.data.userBooks = (userBooksRes.data || []).map((b, idx) => ({
        ...b,
        gradient: COVER_GRADIENTS[(idx + 2) % COVER_GRADIENTS.length]
      }));
      state.data.schedule = scheduleRes.data || [];
      state.data.participations = partRes.data || [];
      state.data.announcements = annRes.data || [];
      state.data.announcementClaims = annClaimsRes.data || [];
    }

    /* ================= HELPERS ================= */
    function escapeHtml(str) {
      return String(str || "")
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#39;");
    }

    function formatBookMeta(book) {
      const parts = [];
      if (book.author) parts.push(escapeHtml(book.author));
      if (book.publisher) parts.push(escapeHtml(book.publisher));
      if (book.pages) parts.push(`${escapeHtml(book.pages)} págs.`);
      return parts.join(" · ");
    }

    function isBookLocked(book) {
      if (!book) return false;
      if (book.section === "recommendations") return false;
      return Boolean(book.is_locked);
    }

    function lockIconSvg(size = 20) {
      return `<svg width="${size}" height="${size}" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="5" y="11" width="14" height="10" rx="2"></rect><path d="M8 11V7a4 4 0 0 1 8 0v4"></path></svg>`;
    }

    function lockOverlayHtml() {
      return `
        <div class="lock-overlay" title="Livro bloqueado pela moderação">
          <span class="lock-overlay-badge">${lockIconSvg(20)}</span>
          <span class="lock-overlay-label">Bloqueado</span>
        </div>
      `;
    }

    const SHORT_MONTHS_PT = ["Jan", "Fev", "Mar", "Abr", "Mai", "Jun", "Jul", "Ago", "Set", "Out", "Nov", "Dez"];

    function isValidCoinPng(url) {
      const clean = String(url || "").trim();
      if (!clean) return true;
      return /\.png(\?.*)?$/i.test(clean);
    }

    function defaultCoinSvg() {
      return `<svg class="coin-svg" viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
        <circle cx="32" cy="32" r="29" fill="#E8B949" stroke="#B7811A" stroke-width="4"/>
        <circle cx="32" cy="32" r="22" fill="#F6D478" stroke="#C58E22" stroke-width="2" stroke-dasharray="3 2"/>
        <path d="M22 24C22 22.9 22.9 22 24 22H30C31.1 22 32 22.9 32 24V42C32 40.9 31.1 40 30 40H24C22.9 40 22 39.1 22 38V24Z" fill="#9A6612"/>
        <path d="M42 24C42 22.9 41.1 22 40 22H34C32.9 22 32 22.9 32 24V42C32 40.9 32.9 40 34 40H40C41.1 40 42 39.1 42 38V24Z" fill="#B77E1A"/>
      </svg>`;
    }

    function getCoinTitle(book) {
      if (!book) return "Moeda do Clube";
      const custom = (book.coin_name || "").trim();
      return custom || `Moeda — ${book.title}`;
    }

    function getBookScheduleMonthLabel(bookId) {
      const entries = (state.data.schedule || []).filter((s) => s.book_id === bookId && s.start_date);
      if (!entries.length) return "";
      const sorted = [...entries].sort((a, b) => String(a.start_date).localeCompare(String(b.start_date)));
      const parts = String(sorted[0].start_date).slice(0, 10).split("-");
      if (parts.length !== 3) return "";
      const year = Number(parts[0]);
      const monthIdx = Number(parts[1]) - 1;
      if (monthIdx < 0 || monthIdx > 11 || !year) return "";
      return `${SHORT_MONTHS_PT[monthIdx]}/${year}`;
    }

    function renderCoinVisual(book) {
      const url = book && book.coin_image_url ? String(book.coin_image_url).trim() : "";
      if (url) {
        return `<img class="coin-img" src="${escapeHtml(url)}" alt="${escapeHtml(getCoinTitle(book))}" loading="lazy" />`;
      }
      return defaultCoinSvg();
    }

    function formatDateTimeBR(isoStr) {
      if (!isoStr) return "";
      const d = new Date(isoStr);
      if (Number.isNaN(d.getTime())) return "";
      const dd = String(d.getDate()).padStart(2, "0");
      const mm = String(d.getMonth() + 1).padStart(2, "0");
      const yyyy = d.getFullYear();
      const hh = String(d.getHours()).padStart(2, "0");
      const mi = String(d.getMinutes()).padStart(2, "0");
      return `${dd}/${mm}/${yyyy} às ${hh}:${mi}`;
    }

    function toLocalDatetimeInputValue(dateObj) {
      const d = dateObj instanceof Date ? dateObj : new Date(dateObj);
      if (Number.isNaN(d.getTime())) return "";
      const yyyy = d.getFullYear();
      const mm = String(d.getMonth() + 1).padStart(2, "0");
      const dd = String(d.getDate()).padStart(2, "0");
      const hh = String(d.getHours()).padStart(2, "0");
      const mi = String(d.getMinutes()).padStart(2, "0");
      return `${yyyy}-${mm}-${dd}T${hh}:${mi}`;
    }

    function getMonthLabelFromIso(isoStr) {
      if (!isoStr) return "";
      const d = new Date(isoStr);
      if (Number.isNaN(d.getTime())) return "";
      return `${SHORT_MONTHS_PT[d.getMonth()]}/${d.getFullYear()}`;
    }

    function isAnnouncementActive(ann) {
      if (!ann || ann.is_active === false || !ann.expires_at) return false;
      return new Date(ann.expires_at).getTime() > Date.now();
    }

    function getActiveAnnouncements() {
      return (state.data.announcements || []).filter(isAnnouncementActive);
    }

    function hasUserClaimedAnnouncement(annId, userId) {
      if (!annId || !userId) return false;
      return (state.data.announcementClaims || []).some(
        (c) => c.announcement_id === annId && c.user_id === userId
      );
    }

    function getAnnouncementClaimsCount(annId) {
      return (state.data.announcementClaims || []).filter((c) => c.announcement_id === annId).length;
    }

    function getCoinTooltipHtml(item) {
      const coinTitle = getCoinTitle(item);
      const monthLabel = item.monthLabel !== undefined ? item.monthLabel : getBookScheduleMonthLabel(item.id);
      const subBase = item.kind === "announcement" ? `Comunicado: ${item.title}` : item.title;
      const subLine = monthLabel ? `${subBase} · ${monthLabel}` : subBase;
      return `<span class="coin-tooltip"><strong>${escapeHtml(coinTitle)}</strong>${escapeHtml(subLine)}</span>`;
    }

    function getCoinTooltipPlain(item) {
      const coinTitle = getCoinTitle(item);
      const monthLabel = item.monthLabel !== undefined ? item.monthLabel : getBookScheduleMonthLabel(item.id);
      const subBase = item.kind === "announcement" ? `Comunicado: ${item.title}` : item.title;
      return monthLabel ? `${coinTitle} — ${subBase} (${monthLabel})` : `${coinTitle} — ${subBase}`;
    }

    function isUserParticipating(bookId, userId) {
      if (!bookId || !userId) return false;
      return (state.data.participations || []).some((p) => p.book_id === bookId && p.user_id === userId);
    }

    function getBookParticipantsCount(bookId) {
      return (state.data.participations || []).filter((p) => p.book_id === bookId).length;
    }

    function getUserEarnedCoins(userId) {
      if (!userId) return [];
      const earned = [];
      const seen = new Set();

      // 1. Moedas de livros lidos do Clube 2027
      const userParts = (state.data.participations || []).filter((p) => p.user_id === userId);
      for (const p of userParts) {
        if (seen.has(p.book_id)) continue;
        const book = (state.data.books || []).find(
          (b) => b.id === p.book_id && (b.section || "club") === "club" && Boolean(b.is_read)
        );
        if (book) {
          seen.add(p.book_id);
          earned.push({
            coinKey: book.id,
            kind: "book",
            id: book.id,
            title: book.title,
            coin_name: book.coin_name || "",
            coin_image_url: book.coin_image_url || "",
            monthLabel: getBookScheduleMonthLabel(book.id)
          });
        }
      }

      // 2. Moedas resgatadas em comunicados
      const userClaims = (state.data.announcementClaims || []).filter((c) => c.user_id === userId);
      for (const c of userClaims) {
        const key = `ann:${c.announcement_id}`;
        if (seen.has(key)) continue;
        const ann = (state.data.announcements || []).find((a) => a.id === c.announcement_id && Boolean(a.has_coin));
        if (ann) {
          seen.add(key);
          earned.push({
            coinKey: key,
            kind: "announcement",
            id: ann.id,
            title: ann.title,
            coin_name: ann.coin_name || `Moeda — ${ann.title}`,
            coin_image_url: ann.coin_image_url || "",
            monthLabel: getMonthLabelFromIso(ann.created_at || ann.expires_at)
          });
        }
      }

      return earned;
    }

    function getUserFeaturedCoins(userId) {
      const earned = getUserEarnedCoins(userId);
      if (!earned.length) return [];
      const profile = getProfile(userId);
      const savedIds = Array.isArray(profile.featured_coin_ids) ? profile.featured_coin_ids : [];
      const earnedMap = new Map(earned.map((c) => [c.coinKey, c]));
      const chosen = [];
      for (const id of savedIds) {
        if (earnedMap.has(id) && chosen.length < 10) {
          chosen.push(earnedMap.get(id));
          earnedMap.delete(id);
        }
      }
      if (chosen.length > 0) return chosen;
      return earned.slice(0, 10);
    }

    function getUserPrimaryCoin(userId) {
      const featured = getUserFeaturedCoins(userId);
      return featured.length ? featured[0] : null;
    }

    function renderInlinePrimaryCoin(userId, large = false) {
      const coinBook = getUserPrimaryCoin(userId);
      if (!coinBook) return "";
      return `<span class="inline-primary-coin ${large ? "lg" : ""}" title="${escapeHtml(getCoinTooltipPlain(coinBook))}">${renderCoinVisual(coinBook)}${getCoinTooltipHtml(coinBook)}</span>`;
    }

    function formatDateBR(isoDateStr) {
      if (!isoDateStr) return "";
      const m = String(isoDateStr).match(/^(\d{4})-(\d{2})-(\d{2})/);
      if (!m) return escapeHtml(isoDateStr);
      return `${m[3]}/${m[2]}/${m[1]}`;
    }

    function getTodayISO() {
      const now = new Date();
      const y = now.getFullYear();
      const m = String(now.getMonth() + 1).padStart(2, "0");
      const d = String(now.getDate()).padStart(2, "0");
      return `${y}-${m}-${d}`;
    }

    function renderCoverTopMeta(book) {
      if (!book || book.section === "recommendations") return "";
      const hasStart = Boolean(book.reading_start_date);
      const hasStatus = Boolean((book.reading_status || "").trim());
      if (!hasStart && !hasStatus) return "";
      return `
        <div class="book-cover-top-meta">
          ${hasStart ? `<span class="cover-top-pill" title="Início da leitura">Início: ${formatDateBR(book.reading_start_date)}</span>` : "<span></span>"}
          ${hasStatus ? `<span class="cover-top-pill status-pill" title="Status da leitura">${escapeHtml(book.reading_status)}</span>` : ""}
        </div>
      `;
    }

    function getCurrentUser() {
      if (!state.data.currentUserId) return null;
      const found = state.data.profiles.find((p) => p.id === state.data.currentUserId);
      if (found) return found;
      if (state.authUser && state.authUser.id === state.data.currentUserId) {
        const email = state.authUser.email || "";
        const fallbackName = (state.authUser.user_metadata && state.authUser.user_metadata.display_name) ||
          (email ? email.split("@")[0] : "Leitor");
        return {
          id: state.authUser.id,
          email,
          display_name: fallbackName,
          bio: "",
          is_moderator: email.toLowerCase() === CONFIG.MODERATOR_EMAIL.toLowerCase()
        };
      }
      return null;
    }

    function isModerator(user) {
      if (!user) return false;
      return Boolean(user.is_moderator) || (user.email || "").toLowerCase() === CONFIG.MODERATOR_EMAIL.toLowerCase();
    }

    function getProfile(userId) {
      return state.data.profiles.find((p) => p.id === userId) || {
        id: userId,
        display_name: "Leitor",
        email: "",
        bio: "",
        is_moderator: false
      };
    }

    function getInitials(name) {
      const parts = String(name || "L").trim().split(/\s+/);
      return (parts[0][0] + (parts[1] ? parts[1][0] : "")).toUpperCase();
    }

    function formatDate(iso) {
      if (!iso) return "";
      try {
        return new Date(iso).toLocaleDateString("pt-BR", {
          day: "2-digit",
          month: "short",
          year: "numeric"
        });
      } catch (e) {
        return "";
      }
    }

    function getBookStats(bookId) {
      const bookRatings = state.data.ratings.filter((r) => r.book_id === bookId);
      const count = bookRatings.length;
      const avg = count ? bookRatings.reduce((acc, r) => acc + Number(r.score), 0) / count : null;
      const commentsCount = state.data.comments.filter((c) => c.book_id === bookId).length;
      return { count, avg, commentsCount };
    }

    function getUserRating(bookId, userId) {
      if (!userId) return null;
      const found = state.data.ratings.find((r) => r.book_id === bookId && r.user_id === userId);
      return found ? Number(found.score) : null;
    }

    let toastTimer = null;
    function showToast(msg) {
      const el = document.getElementById("toast");
      el.textContent = msg;
      el.classList.add("show");
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => el.classList.remove("show"), 3200);
    }

    function coverStyle(book) {
      if (book.cover_url) {
        return `background-image: url('${escapeHtml(book.cover_url)}'); background-color: #2C3E50;`;
      }
      return `background: ${book.gradient || COVER_GRADIENTS[0]};`;
    }

    /* ================= AÇÕES ================= */
    function setAuthMode(mode) {
      state.authMode = mode === "signup" ? "signup" : "login";
      const isSignup = state.authMode === "signup";
      document.getElementById("tabAuthLogin").classList.toggle("active", !isSignup);
      document.getElementById("tabAuthSignup").classList.toggle("active", isSignup);
      document.getElementById("loginNameGroup").style.display = isSignup ? "block" : "none";
      document.getElementById("loginSubmitBtn").textContent = isSignup ? "Criar conta e entrar" : "Entrar";
      document.getElementById("loginPassword").setAttribute("autocomplete", isSignup ? "new-password" : "current-password");
      document.getElementById("loginModalDesc").textContent = isSignup
        ? "Crie sua conta com e-mail e uma senha curta (mín. 6 caracteres) — entra na hora."
        : "Entre direto com seu e-mail e senha — sem precisar abrir o e-mail.";
    }

    async function handleLoginSubmit(e) {
      e.preventDefault();
      const email = document.getElementById("loginEmail").value.trim().toLowerCase();
      const password = document.getElementById("loginPassword").value;
      const displayNameInput = document.getElementById("loginName").value.trim();
      if (!email || !password) return;

      if (password.length < 6) {
        showToast("A senha precisa ter pelo menos 6 caracteres.");
        return;
      }

      if (USE_SUPABASE) {
        const submitBtn = document.getElementById("loginSubmitBtn");
        const isSignup = state.authMode === "signup";
        submitBtn.disabled = true;
        submitBtn.textContent = isSignup ? "Criando conta..." : "Entrando...";
        try {
          if (isSignup) {
            const { data, error } = await state.supabase.auth.signUp({
              email,
              password,
              options: {
                data: displayNameInput ? { display_name: displayNameInput } : undefined
              }
            });
            if (error) {
              const msg = /already registered/i.test(error.message)
                ? "Este e-mail já tem conta. Troque para a aba Entrar."
                : error.message;
              showToast("Erro ao criar conta: " + msg);
              return;
            }
            if (!data.session) {
              closeModal("loginModal");
              showToast("Conta criada! Desative 'Confirm email' no Supabase para entrar na hora sem confirmar e-mail.");
              return;
            }
            state.authUser = data.session.user;
            state.data.currentUserId = data.session.user.id;
            await fetchSupabaseData();
            closeModal("loginModal");
            document.getElementById("loginForm").reset();
            showToast("Conta criada! Bem-vindo(a) ao clube.");
            render();
            return;
          } else {
            const { data, error } = await state.supabase.auth.signInWithPassword({ email, password });
            if (error) {
              const msg = /invalid login credentials/i.test(error.message)
                ? "E-mail ou senha incorretos (se ainda não tem conta, clique em Criar conta)."
                : error.message;
              showToast(msg);
              return;
            }
            state.authUser = data.session.user;
            state.data.currentUserId = data.session.user.id;
            await fetchSupabaseData();
            closeModal("loginModal");
            document.getElementById("loginForm").reset();
            showToast("Login realizado!");
            render();
            return;
          }
        } catch (err) {
          showToast("Erro ao autenticar: " + (err && err.message ? err.message : err));
          return;
        } finally {
          submitBtn.disabled = false;
          submitBtn.textContent = state.authMode === "signup" ? "Criar conta e entrar" : "Entrar";
        }
      }

      // Modo Demonstração
      let profile = state.data.profiles.find((p) => (p.email || "").toLowerCase() === email);
      if (!profile) {
        const fallbackName = displayNameInput || email.split("@")[0].replace(/[._-]/g, " ");
        profile = {
          id: "u_" + Date.now(),
          email,
          display_name: fallbackName.charAt(0).toUpperCase() + fallbackName.slice(1),
          bio: "",
          is_moderator: email === CONFIG.MODERATOR_EMAIL.toLowerCase()
        };
        state.data.profiles.push(profile);
      } else if (displayNameInput) {
        profile.display_name = displayNameInput;
      }
      state.data.currentUserId = profile.id;
      saveDemoState();
      closeModal("loginModal");
      document.getElementById("loginForm").reset();
      showToast("Bem-vindo(a), " + profile.display_name + "!");
      render();
    }

    async function handleLogout() {
      if (USE_SUPABASE && state.supabase) {
        await state.supabase.auth.signOut();
      }
      state.data.currentUserId = null;
      saveDemoState();
      showToast("Você saiu da sua conta.");
      render();
    }

    async function handleSaveBook(e) {
      e.preventDefault();
      const user = getCurrentUser();
      if (!isModerator(user)) {
        showToast("Apenas o moderador pode gerenciar livros.");
        return;
      }

      const editId = document.getElementById("bookEditId").value;
      const payload = {
        title: document.getElementById("bookTitle").value.trim(),
        author: document.getElementById("bookAuthor").value.trim(),
        publisher: document.getElementById("bookPublisher").value.trim(),
        pages: Number(document.getElementById("bookPages").value) || null,
        genre: document.getElementById("bookGenre").value.trim(),
        cover_url: document.getElementById("bookCoverUrl").value.trim(),
        coin_name: document.getElementById("bookCoinName").value.trim(),
        coin_image_url: document.getElementById("bookCoinImageUrl").value.trim(),
        synopsis: document.getElementById("bookSynopsis").value.trim(),
        is_locked: document.getElementById("bookIsLocked").checked,
        is_featured: document.getElementById("bookIsFeatured").checked,
        is_read: document.getElementById("bookIsFeatured").checked ? false : document.getElementById("bookIsRead").checked
      };

      if (!payload.title || !payload.author || !payload.synopsis) return;
      if (!isValidCoinPng(payload.coin_image_url)) {
        showToast("A imagem da moeda precisa ser um arquivo .png (ex.: moedas/livro.png).");
        return;
      }

      if (USE_SUPABASE) {
        if (!state.supabase) {
          showToast("Conexão com o Supabase não inicializada. Recarregue a página.");
          return;
        }
        const submitBtn = document.getElementById("bookSubmitBtn");
        const prevText = submitBtn.textContent;
        submitBtn.disabled = true;
        submitBtn.textContent = "Publicando...";
        try {
          if (payload.is_featured) {
            await state.supabase
              .from("books")
              .update({ is_featured: false })
              .eq("section", "club")
              .eq("is_featured", true);
          }
          const query = editId
            ? state.supabase.from("books").update(payload).eq("id", editId)
            : state.supabase.from("books").insert([{ ...payload, section: "club", created_by: user.id }]);
          const { error } = await query;
          if (error) {
            showToast("Erro ao salvar livro: " + error.message);
            return;
          }
          await fetchSupabaseData();
        } catch (err) {
          console.error("Erro ao salvar livro:", err);
          showToast("Erro ao salvar livro: " + (err && err.message ? err.message : err));
          return;
        } finally {
          submitBtn.disabled = false;
          submitBtn.textContent = prevText;
        }
      } else {
        if (payload.is_featured) {
          state.data.books.forEach((b) => {
            if ((b.section || "club") === "club") b.is_featured = false;
          });
        }
        if (editId) {
          const idx = state.data.books.findIndex((b) => b.id === editId);
          if (idx !== -1) state.data.books[idx] = { ...state.data.books[idx], ...payload };
        } else {
          const newBook = {
            id: "b_" + Date.now(),
            section: "club",
            created_by: user.id,
            ...payload,
            gradient: COVER_GRADIENTS[state.data.books.length % COVER_GRADIENTS.length],
            created_at: new Date().toISOString()
          };
          state.data.books.unshift(newBook);
          state.view = "book";
          state.activeBookId = newBook.id;
        }
        saveDemoState();
      }

      closeModal("bookModal");
      document.getElementById("bookForm").reset();
      document.getElementById("bookEditId").value = "";
      showToast(editId ? "Livro atualizado!" : "Livro publicado para discussão!");
      render();
    }

    function canManageBook(book, user) {
      if (!user || !book) return false;
      if (isModerator(user)) return true;
      return (book.section === "recommendations") && book.created_by === user.id;
    }

    async function handleSaveRecBook(e) {
      e.preventDefault();
      const user = getCurrentUser();
      if (!user) {
        openModal("loginModal");
        return;
      }

      const editId = document.getElementById("recBookEditId").value;
      const scoreRaw = document.getElementById("recBookScore").value;
      const scoreVal = scoreRaw === "" ? null : Number(scoreRaw);
      const notesText = document.getElementById("recBookNotes").value.trim();

      const payload = {
        title: document.getElementById("recBookTitle").value.trim(),
        author: document.getElementById("recBookAuthor").value.trim(),
        publisher: document.getElementById("recBookPublisher").value.trim(),
        pages: Number(document.getElementById("recBookPages").value) || null,
        genre: document.getElementById("recBookGenre").value.trim() || "Recomendação",
        cover_url: document.getElementById("recBookCoverUrl").value.trim(),
        synopsis: notesText || "Recomendação de leitura compartilhada pela comunidade."
      };

      if (!payload.title || !payload.author) return;

      let targetBookId = editId || null;

      if (USE_SUPABASE) {
        if (!state.supabase) {
          showToast("Conexão com o Supabase não inicializada. Recarregue a página.");
          return;
        }
        const btn = document.getElementById("recBookSubmitBtn");
        const prevText = btn.textContent;
        btn.disabled = true;
        btn.textContent = "Publicando...";
        try {
          if (editId) {
            const { error } = await state.supabase
              .from("books")
              .update(payload)
              .eq("id", editId);
            if (error) {
              showToast("Erro ao atualizar recomendação: " + error.message);
              return;
            }
          } else {
            const { data, error } = await state.supabase
              .from("books")
              .insert([{ ...payload, section: "recommendations", created_by: user.id }])
              .select("id")
              .single();
            if (error) {
              showToast("Erro ao publicar recomendação: " + error.message);
              return;
            }
            targetBookId = data && data.id ? data.id : null;
          }

          if (targetBookId && scoreVal !== null) {
            await state.supabase
              .from("ratings")
              .upsert(
                [{ book_id: targetBookId, user_id: user.id, score: scoreVal, updated_at: new Date().toISOString() }],
                { onConflict: "book_id,user_id" }
              );
          }
          await fetchSupabaseData();
        } catch (err) {
          showToast("Erro ao salvar recomendação: " + (err && err.message ? err.message : err));
          return;
        } finally {
          btn.disabled = false;
          btn.textContent = prevText;
        }
      } else {
        if (editId) {
          const idx = state.data.books.findIndex((b) => b.id === editId);
          if (idx !== -1) state.data.books[idx] = { ...state.data.books[idx], ...payload };
        } else {
          targetBookId = "b_" + Date.now();
          state.data.books.unshift({
            id: targetBookId,
            section: "recommendations",
            created_by: user.id,
            ...payload,
            gradient: COVER_GRADIENTS[state.data.books.length % COVER_GRADIENTS.length],
            created_at: new Date().toISOString()
          });
        }
        if (targetBookId && scoreVal !== null) {
          const existing = state.data.ratings.find((r) => r.book_id === targetBookId && r.user_id === user.id);
          if (existing) existing.score = scoreVal;
          else state.data.ratings.push({ book_id: targetBookId, user_id: user.id, score: scoreVal });
        }
        saveDemoState();
      }

      closeModal("recBookModal");
      document.getElementById("recBookForm").reset();
      document.getElementById("recBookEditId").value = "";
      state.activeTab = "recommendations";
      if (!editId && targetBookId) {
        state.view = "book";
        state.activeBookId = targetBookId;
      }
      showToast(editId ? "Recomendação atualizada!" : "Recomendação publicada!");
      render();
    }

    async function handleDeleteBook(bookId) {
      const user = getCurrentUser();
      const book = state.data.books.find((b) => b.id === bookId);
      if (!canManageBook(book, user)) return;

      if (USE_SUPABASE) {
        const { error } = await state.supabase.from("books").delete().eq("id", bookId);
        if (error) {
          showToast("Erro ao remover livro: " + error.message);
          return;
        }
        await fetchSupabaseData();
      } else {
        state.data.books = state.data.books.filter((b) => b.id !== bookId);
        state.data.ratings = state.data.ratings.filter((r) => r.book_id !== bookId);
        state.data.comments = state.data.comments.filter((c) => c.book_id !== bookId);
        saveDemoState();
      }

      state.confirmDeleteBookId = null;
      state.view = "catalog";
      state.activeBookId = null;
      showToast("Livro removido do clube.");
      render();
    }

    async function handleToggleLock(bookId) {
      const user = getCurrentUser();
      if (!isModerator(user)) return;
      const book = state.data.books.find((b) => b.id === bookId);
      if (!book) return;
      const nextLocked = !Boolean(book.is_locked);

      if (USE_SUPABASE) {
        const { error } = await state.supabase
          .from("books")
          .update({ is_locked: nextLocked })
          .eq("id", bookId);
        if (error) {
          showToast("Erro ao alterar bloqueio: " + error.message);
          return;
        }
        await fetchSupabaseData();
      } else {
        book.is_locked = nextLocked;
        saveDemoState();
      }

      showToast(nextLocked ? "Livro bloqueado para avaliações e comentários." : "Livro desbloqueado! Discussão liberada.");
      render();
    }

    async function handleToggleFeatured(bookId) {
      const user = getCurrentUser();
      if (!isModerator(user)) return;
      const book = state.data.books.find((b) => b.id === bookId);
      if (!book) return;
      const nextFeatured = !Boolean(book.is_featured);

      if (USE_SUPABASE) {
        if (nextFeatured) {
          const { error: clearErr } = await state.supabase
            .from("books")
            .update({ is_featured: false })
            .eq("section", "club")
            .eq("is_featured", true);
          if (clearErr) {
            showToast("Erro ao atualizar destaque: " + clearErr.message);
            return;
          }
        }
        const updateFields = nextFeatured ? { is_featured: true, is_read: false } : { is_featured: false };
        const { error } = await state.supabase
          .from("books")
          .update(updateFields)
          .eq("id", bookId);
        if (error) {
          showToast("Erro ao atualizar destaque: " + error.message);
          return;
        }
        await fetchSupabaseData();
      } else {
        if (nextFeatured) {
          state.data.books.forEach((b) => {
            if ((b.section || "club") === "club") b.is_featured = false;
          });
          book.is_read = false;
        }
        book.is_featured = nextFeatured;
        saveDemoState();
      }

      showToast(nextFeatured ? "Livro colocado em destaque no topo do Clube 2027!" : "Destaque removido.");
      render();
    }

    async function handleToggleRead(bookId) {
      const user = getCurrentUser();
      if (!isModerator(user)) return;
      const book = state.data.books.find((b) => b.id === bookId);
      if (!book) return;
      const nextRead = !Boolean(book.is_read);
      const updateFields = nextRead ? { is_read: true, is_featured: false } : { is_read: false };

      if (USE_SUPABASE) {
        const { error } = await state.supabase
          .from("books")
          .update(updateFields)
          .eq("id", bookId);
        if (error) {
          showToast("Erro ao atualizar status de leitura: " + error.message);
          return;
        }
        await fetchSupabaseData();
      } else {
        book.is_read = nextRead;
        if (nextRead) book.is_featured = false;
        saveDemoState();
      }

      showToast(nextRead ? "Livro movido para a seção Lidos!" : "Livro movido para a seção Próximos.");
      render();
    }

    async function handleToggleParticipation(bookId) {
      const user = getCurrentUser();
      if (!user) {
        showToast("Entre na sua conta para participar desta leitura.");
        openModal("loginModal");
        return;
      }
      const book = state.data.books.find((b) => b.id === bookId);
      if (!book || (book.section || "club") !== "club" || !book.is_featured) {
        showToast("As participações só ficam abertas enquanto o livro está em Destaque.");
        return;
      }

      const participating = isUserParticipating(bookId, user.id);
      if (USE_SUPABASE) {
        if (participating) {
          const { error } = await state.supabase
            .from("book_participations")
            .delete()
            .eq("book_id", bookId)
            .eq("user_id", user.id);
          if (error) {
            showToast("Erro ao sair da leitura: " + error.message);
            return;
          }
        } else {
          const { error } = await state.supabase
            .from("book_participations")
            .insert([{ book_id: bookId, user_id: user.id }]);
          if (error) {
            showToast("Erro ao confirmar participação: " + error.message);
            return;
          }
        }
        await fetchSupabaseData();
      } else {
        if (!Array.isArray(state.data.participations)) state.data.participations = [];
        if (participating) {
          state.data.participations = state.data.participations.filter(
            (p) => !(p.book_id === bookId && p.user_id === user.id)
          );
        } else {
          state.data.participations.push({
            book_id: bookId,
            user_id: user.id,
            created_at: new Date().toISOString()
          });
        }
        saveDemoState();
      }

      showToast(
        participating
          ? "Participação removida desta leitura."
          : "Participação confirmada! Você receberá a moeda quando o livro for marcado como Lido."
      );
      render();
    }

    function openCoinConfigModal(book) {
      if (!book) return;
      document.getElementById("coinConfigBookId").value = book.id;
      document.getElementById("coinConfigBookTitle").textContent = book.title;
      document.getElementById("coinConfigName").value = book.coin_name || "";
      document.getElementById("coinConfigImageUrl").value = book.coin_image_url || "";
      updateCoinConfigPreview();
      openModal("coinConfigModal");
    }

    function updateCoinConfigPreview() {
      const box = document.getElementById("coinConfigPreview");
      if (!box) return;
      const url = document.getElementById("coinConfigImageUrl").value.trim();
      const name = document.getElementById("coinConfigName").value.trim();
      box.innerHTML = renderCoinVisual({ coin_image_url: url, coin_name: name, title: "Moeda" });
    }

    async function handleSaveCoinConfig(e) {
      e.preventDefault();
      const user = getCurrentUser();
      if (!isModerator(user)) return;
      const bookId = document.getElementById("coinConfigBookId").value;
      const coinName = document.getElementById("coinConfigName").value.trim();
      const coinImageUrl = document.getElementById("coinConfigImageUrl").value.trim();

      if (!isValidCoinPng(coinImageUrl)) {
        showToast("A imagem da moeda precisa ser um arquivo .png (ex.: moedas/livro.png).");
        return;
      }

      if (USE_SUPABASE) {
        const { error } = await state.supabase
          .from("books")
          .update({ coin_name: coinName, coin_image_url: coinImageUrl })
          .eq("id", bookId);
        if (error) {
          showToast("Erro ao salvar moeda: " + error.message);
          return;
        }
        await fetchSupabaseData();
      } else {
        const book = state.data.books.find((b) => b.id === bookId);
        if (book) {
          book.coin_name = coinName;
          book.coin_image_url = coinImageUrl;
        }
        saveDemoState();
      }

      closeModal("coinConfigModal");
      showToast("Moeda do livro atualizada!");
      render();
    }

    function openCoinsModal(profileId, startInEditMode = false) {
      state.coinsModalProfileId = profileId;
      const currentUser = getCurrentUser();
      const isOwn = Boolean(currentUser && currentUser.id === profileId);
      state.coinsEditMode = isOwn && startInEditMode;
      if (state.coinsEditMode) {
        state.coinsDraftIds = getUserFeaturedCoins(profileId).map((c) => c.coinKey);
      }
      renderCoinsModal();
      openModal("coinsModal");
    }

    async function handleSaveFeaturedCoins() {
      const currentUser = getCurrentUser();
      if (!currentUser || currentUser.id !== state.coinsModalProfileId) return;
      const cleanIds = state.coinsDraftIds.slice(0, 10);

      if (USE_SUPABASE) {
        const { error } = await state.supabase
          .from("profiles")
          .update({ featured_coin_ids: cleanIds })
          .eq("id", currentUser.id);
        if (error) {
          showToast("Erro ao salvar moedas em destaque: " + error.message);
          return;
        }
        await fetchSupabaseData();
      } else {
        const prof = state.data.profiles.find((p) => p.id === currentUser.id);
        if (prof) prof.featured_coin_ids = cleanIds;
        saveDemoState();
      }

      state.coinsEditMode = false;
      showToast("Destaques de moedas atualizados no seu perfil!");
      renderCoinsModal();
      render();
    }

    function renderCoinsModal() {
      const container = document.getElementById("coinsModalContent");
      const titleEl = document.getElementById("coinsModalTitle");
      if (!container || !state.coinsModalProfileId) return;

      const profile = getProfile(state.coinsModalProfileId);
      const currentUser = getCurrentUser();
      const isOwn = Boolean(currentUser && currentUser.id === profile.id);
      const earned = getUserEarnedCoins(profile.id);

      titleEl.textContent = `Moedas de ${profile.display_name}`;

      if (!earned.length) {
        container.innerHTML = `<div class="empty-state">${
          isOwn
            ? "Você ainda não conquistou nenhuma moeda. Clique em <strong>Participar</strong> no livro em destaque do Clube 2027!"
            : `${escapeHtml(profile.display_name)} ainda não conquistou moedas no clube.`
        }</div>`;
        return;
      }

      const toolbarHtml = isOwn
        ? state.coinsEditMode
          ? `
            <div class="coins-modal-toolbar">
              <div style="font-size:0.84rem; color:var(--ink-soft);">
                Clique nas moedas na ordem desejada (<strong>${state.coinsDraftIds.length}/10</strong>). A <strong>1ª moeda</strong> aparece ao lado do seu nome.
              </div>
              <div style="display:flex; gap:0.45rem;">
                <button type="button" class="btn btn-outline btn-sm" id="btnCancelEditCoins">Cancelar</button>
                <button type="button" class="btn btn-primary btn-sm" id="btnSaveFeaturedCoins">Salvar destaques</button>
              </div>
            </div>
          `
          : `
            <div class="coins-modal-toolbar">
              <div style="font-size:0.84rem; color:var(--ink-soft);">
                Total: <strong>${earned.length} ${earned.length === 1 ? "moeda" : "moedas"}</strong> conquistadas.
              </div>
              <button type="button" class="btn btn-outline btn-sm" id="btnStartEditCoins">Escolher destaques (até 10)</button>
            </div>
          `
        : `
          <div class="coins-modal-toolbar">
            <div style="font-size:0.84rem; color:var(--ink-soft);">
              Total: <strong>${earned.length} ${earned.length === 1 ? "moeda" : "moedas"}</strong> conquistadas no Clube 2027.
            </div>
          </div>
        `;

      const cardsHtml = earned
        .map((coin) => {
          const monthLabel = coin.monthLabel || "";
          const draftIdx = state.coinsEditMode ? state.coinsDraftIds.indexOf(coin.coinKey) : -1;
          const isSelected = draftIdx !== -1;
          const subLabel = coin.kind === "announcement" ? `Comunicado: ${coin.title}` : coin.title;
          return `
            <div class="coin-collection-card ${state.coinsEditMode ? "selectable" : ""} ${isSelected ? "selected" : ""}" ${
              state.coinsEditMode ? `data-toggle-draft-coin="${escapeHtml(coin.coinKey)}"` : ""
            } title="${escapeHtml(getCoinTooltipPlain(coin))}">
              ${
                state.coinsEditMode && isSelected
                  ? `<span class="coin-order-badge ${draftIdx === 0 ? "primary" : ""}">${draftIdx === 0 ? "1ª · Nome" : `${draftIdx + 1}ª`}</span>`
                  : ""
              }
              <div class="coin-collection-art">${renderCoinVisual(coin)}</div>
              <div class="coin-collection-name">${escapeHtml(getCoinTitle(coin))}</div>
              ${
                state.coinsEditMode || coin.kind === "announcement"
                  ? `<span style="font-size:0.78rem; color:var(--ink-soft);">${escapeHtml(subLabel)}</span>`
                  : `<button type="button" class="coin-collection-book" data-coin-go-book="${escapeHtml(coin.id)}">${escapeHtml(coin.title)}</button>`
              }
              ${monthLabel ? `<span class="coin-collection-month">${escapeHtml(monthLabel)}</span>` : ""}
            </div>
          `;
        })
        .join("");

      container.innerHTML = `${toolbarHtml}<div class="coins-modal-grid">${cardsHtml}</div>`;

      const startEdit = document.getElementById("btnStartEditCoins");
      if (startEdit) {
        startEdit.addEventListener("click", () => {
          state.coinsEditMode = true;
          state.coinsDraftIds = getUserFeaturedCoins(profile.id).map((c) => c.coinKey);
          renderCoinsModal();
        });
      }

      const cancelEdit = document.getElementById("btnCancelEditCoins");
      if (cancelEdit) {
        cancelEdit.addEventListener("click", () => {
          state.coinsEditMode = false;
          renderCoinsModal();
        });
      }

      const saveBtn = document.getElementById("btnSaveFeaturedCoins");
      if (saveBtn) {
        saveBtn.addEventListener("click", handleSaveFeaturedCoins);
      }

      container.querySelectorAll("[data-toggle-draft-coin]").forEach((card) => {
        card.addEventListener("click", () => {
          const id = card.dataset.toggleDraftCoin;
          const idx = state.coinsDraftIds.indexOf(id);
          if (idx !== -1) {
            state.coinsDraftIds.splice(idx, 1);
          } else {
            if (state.coinsDraftIds.length >= 10) {
              showToast("Você pode destacar no máximo 10 moedas no perfil.");
              return;
            }
            state.coinsDraftIds.push(id);
          }
          renderCoinsModal();
        });
      });

      container.querySelectorAll("[data-coin-go-book]").forEach((btn) => {
        btn.addEventListener("click", () => {
          closeModal("coinsModal");
          state.view = "book";
          state.activeBookId = btn.dataset.coinGoBook;
          state.replyingToId = null;
          state.confirmDeleteBookId = null;
          render();
          window.scrollTo({ top: 0, behavior: "smooth" });
        });
      });
    }

    /* ================= COMUNICADOS DO MODERADOR ================= */
    function updateAnnouncementCoinPreview() {
      const box = document.getElementById("announcementCoinPreview");
      if (!box) return;
      const url = document.getElementById("announcementCoinImage").value.trim();
      const name = document.getElementById("announcementCoinName").value.trim();
      box.innerHTML = renderCoinVisual({ coin_image_url: url, coin_name: name, title: "Moeda" });
    }

    function openAnnouncementModal(ann = null) {
      const user = getCurrentUser();
      if (!isModerator(user)) return;
      document.getElementById("announcementEditId").value = ann ? ann.id : "";
      document.getElementById("announcementModalTitle").textContent = ann ? "Editar comunicado" : "Novo comunicado";
      document.getElementById("announcementSubmitBtn").textContent = ann ? "Salvar alterações" : "Publicar comunicado";
      document.getElementById("announcementTitleInput").value = ann ? ann.title || "" : "";
      document.getElementById("announcementBodyInput").value = ann ? ann.body || "" : "";

      const defaultEnd = new Date(Date.now() + 7 * 24 * 60 * 60 * 1000);
      const expDate = ann && ann.expires_at ? new Date(ann.expires_at) : defaultEnd;
      document.getElementById("announcementExpiresInput").value = toLocalDatetimeInputValue(expDate);

      const hasCoin = ann ? Boolean(ann.has_coin) : false;
      document.getElementById("announcementHasCoin").checked = hasCoin;
      document.getElementById("announcementCoinFields").style.display = hasCoin ? "block" : "none";
      document.getElementById("announcementCoinName").value = ann ? ann.coin_name || "" : "";
      document.getElementById("announcementCoinImage").value = ann ? ann.coin_image_url || "" : "";
      updateAnnouncementCoinPreview();
      openModal("announcementModal");
    }

    async function handleSaveAnnouncement(e) {
      e.preventDefault();
      const user = getCurrentUser();
      if (!isModerator(user)) return;

      const editId = document.getElementById("announcementEditId").value;
      const title = document.getElementById("announcementTitleInput").value.trim();
      const body = document.getElementById("announcementBodyInput").value.trim();
      const expRaw = document.getElementById("announcementExpiresInput").value;
      const hasCoin = document.getElementById("announcementHasCoin").checked;
      const coinName = hasCoin ? document.getElementById("announcementCoinName").value.trim() : "";
      const coinImage = hasCoin ? document.getElementById("announcementCoinImage").value.trim() : "";

      if (!title || !body || !expRaw) {
        showToast("Preencha título, texto e prazo do comunicado.");
        return;
      }
      const expDate = new Date(expRaw);
      if (Number.isNaN(expDate.getTime())) {
        showToast("Data de validade inválida.");
        return;
      }
      if (hasCoin && !isValidCoinPng(coinImage)) {
        showToast("A imagem da moeda precisa ser um arquivo .png (ex.: moedas/evento.png).");
        return;
      }

      const payload = {
        title,
        body,
        has_coin: hasCoin,
        coin_name: coinName,
        coin_image_url: coinImage,
        expires_at: expDate.toISOString(),
        is_active: true
      };

      if (USE_SUPABASE) {
        const query = editId
          ? state.supabase.from("announcements").update(payload).eq("id", editId)
          : state.supabase.from("announcements").insert([{ ...payload, created_by: user.id }]);
        const { error } = await query;
        if (error) {
          showToast("Erro ao salvar comunicado: " + error.message);
          return;
        }
        await fetchSupabaseData();
      } else {
        if (!Array.isArray(state.data.announcements)) state.data.announcements = [];
        if (editId) {
          const idx = state.data.announcements.findIndex((a) => a.id === editId);
          if (idx !== -1) state.data.announcements[idx] = { ...state.data.announcements[idx], ...payload };
        } else {
          state.data.announcements.unshift({
            id: "ann_" + Date.now(),
            created_by: user.id,
            created_at: new Date().toISOString(),
            ...payload
          });
        }
        saveDemoState();
      }

      closeModal("announcementModal");
      showToast(editId ? "Comunicado atualizado!" : "Comunicado publicado no Clube 2027!");
      render();
    }

    async function handleEndAnnouncement(annId) {
      const user = getCurrentUser();
      if (!isModerator(user) || !annId) return;
      if (USE_SUPABASE) {
        const { error } = await state.supabase
          .from("announcements")
          .update({ is_active: false })
          .eq("id", annId);
        if (error) {
          showToast("Erro ao encerrar comunicado: " + error.message);
          return;
        }
        await fetchSupabaseData();
      } else {
        const ann = (state.data.announcements || []).find((a) => a.id === annId);
        if (ann) ann.is_active = false;
        saveDemoState();
      }
      showToast("Comunicado encerrado e movido para o seu histórico.");
      render();
      if (document.getElementById("announcementHistoryModal").classList.contains("open")) {
        renderAnnouncementHistoryModal();
      }
    }

    async function handleDeleteAnnouncement(annId) {
      const user = getCurrentUser();
      if (!isModerator(user) || !annId) return;
      if (USE_SUPABASE) {
        const { error } = await state.supabase.from("announcements").delete().eq("id", annId);
        if (error) {
          showToast("Erro ao excluir comunicado: " + error.message);
          return;
        }
        await fetchSupabaseData();
      } else {
        state.data.announcements = (state.data.announcements || []).filter((a) => a.id !== annId);
        state.data.announcementClaims = (state.data.announcementClaims || []).filter((c) => c.announcement_id !== annId);
        saveDemoState();
      }
      showToast("Comunicado excluído.");
      render();
      if (document.getElementById("announcementHistoryModal").classList.contains("open")) {
        renderAnnouncementHistoryModal();
      }
    }

    async function handleClaimAnnouncementCoin(annId) {
      const user = getCurrentUser();
      if (!user) {
        showToast("Entre na sua conta para resgatar esta moeda.");
        openModal("loginModal");
        return;
      }
      const ann = (state.data.announcements || []).find((a) => a.id === annId);
      if (!ann || !ann.has_coin || !isAnnouncementActive(ann)) {
        showToast("O prazo para resgatar a moeda deste comunicado já encerrou.");
        render();
        return;
      }
      if (hasUserClaimedAnnouncement(annId, user.id)) {
        showToast("Você já resgatou esta moeda!");
        return;
      }

      if (USE_SUPABASE) {
        const { error } = await state.supabase
          .from("announcement_claims")
          .insert([{ announcement_id: annId, user_id: user.id }]);
        if (error) {
          showToast("Não foi possível resgatar a moeda: " + error.message);
          return;
        }
        await fetchSupabaseData();
      } else {
        if (!Array.isArray(state.data.announcementClaims)) state.data.announcementClaims = [];
        state.data.announcementClaims.push({
          announcement_id: annId,
          user_id: user.id,
          claimed_at: new Date().toISOString()
        });
        saveDemoState();
      }

      showToast("Moeda resgatada! Ela já está disponível no seu perfil.");
      render();
    }

    function openAnnouncementHistoryModal() {
      const user = getCurrentUser();
      if (!isModerator(user)) return;
      renderAnnouncementHistoryModal();
      openModal("announcementHistoryModal");
    }

    function renderAnnouncementHistoryModal() {
      const box = document.getElementById("announcementHistoryContent");
      if (!box) return;
      const all = (state.data.announcements || []).slice().sort((a, b) =>
        new Date(b.created_at || 0) - new Date(a.created_at || 0)
      );

      if (!all.length) {
        box.innerHTML = `<div class="empty-state">Nenhum comunicado criado ainda.</div>`;
        return;
      }

      box.innerHTML = `
        <div class="history-list">
          ${all
            .map((ann) => {
              const active = isAnnouncementActive(ann);
              const statusClass = active ? "active" : ann.is_active === false ? "ended" : "expired";
              const statusLabel = active ? "Ativo" : ann.is_active === false ? "Encerrado" : "Expirado";
              const claimsCount = getAnnouncementClaimsCount(ann.id);
              return `
                <div class="history-item">
                  <div style="display:flex; align-items:center; justify-content:space-between; gap:0.5rem; flex-wrap:wrap; margin-bottom:0.4rem;">
                    <span class="history-status ${statusClass}">${statusLabel}</span>
                    <span style="font-size:0.78rem; color:var(--ink-muted);">
                      Criado: ${formatDateTimeBR(ann.created_at)} · Expira: ${formatDateTimeBR(ann.expires_at)}
                    </span>
                  </div>
                  <div style="font-family:var(--font-serif); font-size:1.05rem; font-weight:700; color:var(--ink); margin-bottom:0.25rem;">
                    ${escapeHtml(ann.title)}
                  </div>
                  <p style="font-size:0.86rem; color:var(--ink-soft); white-space:pre-line; margin:0 0 0.6rem 0;">${escapeHtml(ann.body)}</p>
                  ${
                    ann.has_coin
                      ? `
                        <div style="display:flex; align-items:center; gap:0.5rem; font-size:0.82rem; color:var(--ink-soft); margin-bottom:0.65rem;">
                          <span style="width:24px; height:24px; display:inline-flex;">${renderCoinVisual(ann)}</span>
                          <span><strong>${escapeHtml(getCoinTitle(ann))}</strong> · ${claimsCount} ${claimsCount === 1 ? "resgate" : "resgates"}</span>
                        </div>
                      `
                      : ""
                  }
                  <div style="display:flex; gap:0.45rem; flex-wrap:wrap;">
                    <button type="button" class="btn btn-outline btn-sm" data-hist-edit-ann="${escapeHtml(ann.id)}">Editar / Reativar</button>
                    ${active ? `<button type="button" class="btn btn-ghost btn-sm" data-hist-end-ann="${escapeHtml(ann.id)}">Encerrar agora</button>` : ""}
                    <button type="button" class="btn btn-ghost btn-sm" style="color:var(--danger);" data-hist-del-ann="${escapeHtml(ann.id)}">Excluir</button>
                  </div>
                </div>
              `;
            })
            .join("")}
        </div>
      `;

      box.querySelectorAll("[data-hist-edit-ann]").forEach((btn) => {
        btn.addEventListener("click", () => {
          const found = all.find((a) => a.id === btn.dataset.histEditAnn);
          closeModal("announcementHistoryModal");
          if (found) openAnnouncementModal(found);
        });
      });

      box.querySelectorAll("[data-hist-end-ann]").forEach((btn) => {
        btn.addEventListener("click", () => handleEndAnnouncement(btn.dataset.histEndAnn));
      });

      box.querySelectorAll("[data-hist-del-ann]").forEach((btn) => {
        btn.addEventListener("click", () => handleDeleteAnnouncement(btn.dataset.histDelAnn));
      });
    }

    function openStartDateModal(book) {
      if (!book) return;
      document.getElementById("startDateBookId").value = book.id;
      document.getElementById("startDateInput").value = book.reading_start_date ? String(book.reading_start_date).slice(0, 10) : "";
      openModal("startDateModal");
    }

    async function saveBookStartDate(bookId, isoDateOrNull) {
      const user = getCurrentUser();
      if (!isModerator(user) || !bookId) return;

      if (USE_SUPABASE) {
        const { error } = await state.supabase
          .from("books")
          .update({ reading_start_date: isoDateOrNull })
          .eq("id", bookId);
        if (error) {
          showToast("Erro ao salvar data de início: " + error.message);
          return;
        }
        await fetchSupabaseData();
      } else {
        const book = state.data.books.find((b) => b.id === bookId);
        if (book) book.reading_start_date = isoDateOrNull;
        saveDemoState();
      }

      closeModal("startDateModal");
      showToast(isoDateOrNull ? `Início da leitura definido para ${formatDateBR(isoDateOrNull)}.` : "Data de início removida.");
      render();
    }

    function openReadingStatusModal(book) {
      if (!book) return;
      document.getElementById("readingStatusBookId").value = book.id;
      document.getElementById("readingStatusInput").value = book.reading_status || "";
      openModal("readingStatusModal");
    }

    async function saveBookReadingStatus(bookId, statusText) {
      const user = getCurrentUser();
      if (!isModerator(user) || !bookId) return;
      const clean = (statusText || "").trim();

      if (USE_SUPABASE) {
        const { error } = await state.supabase
          .from("books")
          .update({ reading_status: clean })
          .eq("id", bookId);
        if (error) {
          showToast("Erro ao salvar status: " + error.message);
          return;
        }
        await fetchSupabaseData();
      } else {
        const book = state.data.books.find((b) => b.id === bookId);
        if (book) book.reading_status = clean;
        saveDemoState();
      }

      closeModal("readingStatusModal");
      showToast(clean ? "Status da leitura atualizado!" : "Status da leitura removido.");
      render();
    }

    function openScheduleModal(entry = null) {
      const user = getCurrentUser();
      if (!isModerator(user)) return;
      const clubBooks = state.data.books.filter((b) => (b.section || "club") === "club");
      if (!clubBooks.length) {
        showToast("Adicione primeiro pelo menos um livro na aba Clube 2027.");
        return;
      }

      const select = document.getElementById("scheduleBookSelect");
      select.innerHTML = clubBooks
        .map((b) => `<option value="${escapeHtml(b.id)}">${escapeHtml(b.title)} — ${escapeHtml(b.author)}</option>`)
        .join("");

      document.getElementById("scheduleModalTitle").textContent = entry
        ? "Editar leitura no cronograma"
        : "Adicionar leitura ao cronograma";
      document.getElementById("scheduleSubmitBtn").textContent = entry
        ? "Salvar alterações"
        : "Salvar no cronograma";
      document.getElementById("scheduleEditId").value = entry ? entry.id : "";
      if (entry && entry.book_id) select.value = entry.book_id;
      document.getElementById("scheduleStartDate").value = entry && entry.start_date ? String(entry.start_date).slice(0, 10) : `${state.scheduleYear}-01-01`;
      document.getElementById("scheduleEndDate").value = entry && entry.end_date ? String(entry.end_date).slice(0, 10) : `${state.scheduleYear}-01-31`;
      openModal("scheduleModal");
    }

    async function handleSaveSchedule(e) {
      e.preventDefault();
      const user = getCurrentUser();
      if (!isModerator(user)) return;

      const editId = document.getElementById("scheduleEditId").value;
      const book_id = document.getElementById("scheduleBookSelect").value;
      const start_date = document.getElementById("scheduleStartDate").value;
      const end_date = document.getElementById("scheduleEndDate").value;
      if (!book_id || !start_date || !end_date) return;

      if (end_date < start_date) {
        showToast("A data fim precisa ser igual ou posterior à data de início.");
        return;
      }

      const payload = { book_id, start_date, end_date };

      if (USE_SUPABASE) {
        const btn = document.getElementById("scheduleSubmitBtn");
        const prevText = btn.textContent;
        btn.disabled = true;
        btn.textContent = "Salvando...";
        try {
          const query = editId
            ? state.supabase.from("reading_schedule").update(payload).eq("id", editId)
            : state.supabase.from("reading_schedule").insert([payload]);
          const { error } = await query;
          if (error) {
            showToast("Erro ao salvar no cronograma: " + error.message);
            return;
          }
          await fetchSupabaseData();
        } catch (err) {
          showToast("Erro ao salvar no cronograma: " + (err && err.message ? err.message : err));
          return;
        } finally {
          btn.disabled = false;
          btn.textContent = prevText;
        }
      } else {
        if (!Array.isArray(state.data.schedule)) state.data.schedule = [];
        if (editId) {
          const idx = state.data.schedule.findIndex((s) => s.id === editId);
          if (idx !== -1) state.data.schedule[idx] = { ...state.data.schedule[idx], ...payload };
        } else {
          state.data.schedule.push({ id: "sc_" + Date.now(), ...payload, created_at: new Date().toISOString() });
        }
        saveDemoState();
      }

      const startYear = Number(start_date.slice(0, 4));
      if (startYear) state.scheduleYear = startYear;
      closeModal("scheduleModal");
      document.getElementById("scheduleForm").reset();
      document.getElementById("scheduleEditId").value = "";
      showToast(editId ? "Cronograma atualizado!" : "Leitura adicionada ao cronograma!");
      render();
    }

    async function handleDeleteSchedule(scheduleId) {
      const user = getCurrentUser();
      if (!isModerator(user)) return;

      if (USE_SUPABASE) {
        const { error } = await state.supabase.from("reading_schedule").delete().eq("id", scheduleId);
        if (error) {
          showToast("Erro ao remover do cronograma: " + error.message);
          return;
        }
        await fetchSupabaseData();
      } else {
        state.data.schedule = (state.data.schedule || []).filter((s) => s.id !== scheduleId);
        saveDemoState();
      }

      state.confirmDeleteScheduleId = null;
      showToast("Leitura removida do cronograma.");
      render();
    }

    async function handleRateBook(bookId, score) {
      const book = state.data.books.find((b) => b.id === bookId);
      if (isBookLocked(book)) {
        showToast("Este livro está bloqueado pela moderação.");
        return;
      }
      const user = getCurrentUser();
      if (!user) {
        openModal("loginModal");
        showToast("Entre com seu e-mail para avaliar este livro.");
        return;
      }

      if (USE_SUPABASE) {
        const { error } = await state.supabase
          .from("ratings")
          .upsert({ book_id: bookId, user_id: user.id, score }, { onConflict: "book_id,user_id" });
        if (error) {
          showToast("Erro ao salvar nota: " + error.message);
          return;
        }
        await fetchSupabaseData();
      } else {
        const existing = state.data.ratings.find((r) => r.book_id === bookId && r.user_id === user.id);
        if (existing) {
          existing.score = score;
        } else {
          state.data.ratings.push({ book_id: bookId, user_id: user.id, score });
        }
        saveDemoState();
      }

      showToast(score === 11 ? "Nota máxima 11/11 registrada!" : `Sua nota ${score}/11 foi salva!`);
      render();
    }

    async function handlePostComment(bookId, body, parentId = null) {
      const book = state.data.books.find((b) => b.id === bookId);
      if (isBookLocked(book)) {
        showToast("Este livro está bloqueado pela moderação.");
        return;
      }
      const user = getCurrentUser();
      if (!user) {
        openModal("loginModal");
        showToast("Entre com seu e-mail para comentar.");
        return;
      }

      const clean = body.trim();
      if (!clean) return;

      if (USE_SUPABASE) {
        const { error } = await state.supabase
          .from("comments")
          .insert([{ book_id: bookId, user_id: user.id, parent_id: parentId, body: clean }]);
        if (error) {
          showToast("Erro ao publicar comentário: " + error.message);
          return;
        }
        await fetchSupabaseData();
      } else {
        state.data.comments.push({
          id: "c_" + Date.now(),
          book_id: bookId,
          user_id: user.id,
          parent_id: parentId,
          body: clean,
          created_at: new Date().toISOString()
        });
        saveDemoState();
      }

      state.replyingToId = null;
      state.replyingRootId = null;
      state.replyingToName = "";
      showToast(parentId ? "Resposta publicada!" : "Resenha publicada nos comentários!");
      render();
    }

    async function handleSaveProfile(e) {
      e.preventDefault();
      const user = getCurrentUser();
      if (!user) return;
      const display_name = document.getElementById("profileDisplayName").value.trim();
      const bio = document.getElementById("profileBio").value.trim();
      const favorite_genre = document.getElementById("profileFavoriteGenre").value.trim();
      const current_reading = document.getElementById("profileCurrentReading").value.trim();
      const reading_goal_raw = document.getElementById("profileReadingGoal").value.trim();
      const reading_goal = reading_goal_raw ? Number(reading_goal_raw) : null;
      if (!display_name) return;

      const updateFields = { display_name, bio, favorite_genre, current_reading, reading_goal };

      if (USE_SUPABASE) {
        const btn = document.getElementById("profileSubmitBtn");
        btn.disabled = true;
        btn.textContent = "Salvando...";
        try {
          const { error } = await state.supabase
            .from("profiles")
            .update(updateFields)
            .eq("id", user.id);
          if (error) {
            showToast("Erro ao atualizar perfil: " + error.message);
            return;
          }
          const newPassword = document.getElementById("profileNewPassword").value;
          if (newPassword) {
            if (newPassword.length < 6) {
              showToast("A nova senha precisa ter pelo menos 6 caracteres.");
              return;
            }
            const { error: pwdErr } = await state.supabase.auth.updateUser({ password: newPassword });
            if (pwdErr) {
              showToast("Perfil salvo, mas erro ao salvar senha: " + pwdErr.message);
              return;
            }
          }
          await fetchSupabaseData();
        } catch (err) {
          showToast("Erro ao atualizar perfil: " + (err && err.message ? err.message : err));
          return;
        } finally {
          btn.disabled = false;
          btn.textContent = "Salvar perfil";
        }
      } else {
        Object.assign(user, updateFields);
        saveDemoState();
      }

      closeModal("profileModal");
      showToast("Perfil atualizado!");
      render();
    }

    async function handleSaveUserBook(e) {
      e.preventDefault();
      const user = getCurrentUser();
      if (!user) {
        openModal("loginModal");
        return;
      }

      const editId = document.getElementById("userBookEditId").value;
      const scoreRaw = document.getElementById("userBookScore").value;
      const payload = {
        title: document.getElementById("userBookTitle").value.trim(),
        author: document.getElementById("userBookAuthor").value.trim(),
        publisher: document.getElementById("userBookPublisher").value.trim(),
        pages: Number(document.getElementById("userBookPages").value) || null,
        genre: document.getElementById("userBookGenre").value.trim(),
        cover_url: document.getElementById("userBookCoverUrl").value.trim(),
        score: scoreRaw === "" ? null : Number(scoreRaw),
        notes: document.getElementById("userBookNotes").value.trim()
      };

      if (!payload.title || !payload.author) return;

      if (USE_SUPABASE) {
        const btn = document.getElementById("userBookSubmitBtn");
        const prevText = btn.textContent;
        btn.disabled = true;
        btn.textContent = "Salvando...";
        try {
          const query = editId
            ? state.supabase.from("user_books").update(payload).eq("id", editId).eq("user_id", user.id)
            : state.supabase.from("user_books").insert([{ ...payload, user_id: user.id }]);
          const { error } = await query;
          if (error) {
            showToast("Erro ao salvar leitura: " + error.message);
            return;
          }
          await fetchSupabaseData();
        } catch (err) {
          showToast("Erro ao salvar leitura: " + (err && err.message ? err.message : err));
          return;
        } finally {
          btn.disabled = false;
          btn.textContent = prevText;
        }
      } else {
        if (!Array.isArray(state.data.userBooks)) state.data.userBooks = [];
        if (editId) {
          const idx = state.data.userBooks.findIndex((b) => b.id === editId && b.user_id === user.id);
          if (idx !== -1) state.data.userBooks[idx] = { ...state.data.userBooks[idx], ...payload };
        } else {
          state.data.userBooks.unshift({
            id: "ub_" + Date.now(),
            user_id: user.id,
            ...payload,
            gradient: COVER_GRADIENTS[(state.data.userBooks.length + 2) % COVER_GRADIENTS.length],
            created_at: new Date().toISOString()
          });
        }
        saveDemoState();
      }

      closeModal("userBookModal");
      document.getElementById("userBookForm").reset();
      document.getElementById("userBookEditId").value = "";
      showToast(editId ? "Leitura atualizada!" : "Leitura adicionada ao seu perfil!");
      render();
    }

    async function handleDeleteUserBook(userBookId) {
      const user = getCurrentUser();
      if (!user) return;

      if (USE_SUPABASE) {
        const { error } = await state.supabase
          .from("user_books")
          .delete()
          .eq("id", userBookId)
          .eq("user_id", user.id);
        if (error) {
          showToast("Erro ao remover leitura: " + error.message);
          return;
        }
        await fetchSupabaseData();
      } else {
        state.data.userBooks = (state.data.userBooks || []).filter(
          (b) => !(b.id === userBookId && b.user_id === user.id)
        );
        saveDemoState();
      }

      state.confirmDeleteUserBookId = null;
      showToast("Leitura removida do seu perfil.");
      render();
    }

    async function handleRecommendFromProfile(userBook, triggerBtn = null) {
      const user = getCurrentUser();
      if (!user || !userBook) return;

      const existing = state.data.books.find(
        (b) =>
          b.section === "recommendations" &&
          b.created_by === user.id &&
          (b.title || "").trim().toLowerCase() === (userBook.title || "").trim().toLowerCase() &&
          (b.author || "").trim().toLowerCase() === (userBook.author || "").trim().toLowerCase()
      );
      if (existing) {
        state.activeTab = "recommendations";
        state.view = "book";
        state.activeBookId = existing.id;
        render();
        window.scrollTo({ top: 0, behavior: "smooth" });
        return;
      }

      const payload = {
        title: (userBook.title || "").trim(),
        author: (userBook.author || "").trim(),
        publisher: (userBook.publisher || "").trim(),
        pages: Number(userBook.pages) || null,
        genre: (userBook.genre || "").trim() || "Recomendação",
        cover_url: (userBook.cover_url || "").trim(),
        synopsis: (userBook.notes || "").trim() || "Recomendação de leitura compartilhada pela comunidade."
      };

      const hasScore = userBook.score !== null && userBook.score !== undefined && userBook.score !== "";
      const scoreVal = hasScore ? Number(userBook.score) : null;

      if (USE_SUPABASE) {
        if (!state.supabase) {
          showToast("Conexão com o Supabase não inicializada. Recarregue a página.");
          return;
        }
        if (triggerBtn) {
          triggerBtn.disabled = true;
          triggerBtn.textContent = "Enviando...";
        }
        try {
          const { data, error } = await state.supabase
            .from("books")
            .insert([{ ...payload, section: "recommendations", created_by: user.id }])
            .select("id")
            .single();
          if (error) {
            showToast("Erro ao recomendar livro: " + error.message);
            return;
          }
          const newBookId = data && data.id ? data.id : null;
          if (newBookId && scoreVal !== null) {
            await state.supabase
              .from("ratings")
              .upsert(
                [{ book_id: newBookId, user_id: user.id, score: scoreVal, updated_at: new Date().toISOString() }],
                { onConflict: "book_id,user_id" }
              );
          }
          await fetchSupabaseData();
        } catch (err) {
          showToast("Erro ao recomendar livro: " + (err && err.message ? err.message : err));
          return;
        } finally {
          if (triggerBtn) {
            triggerBtn.disabled = false;
            triggerBtn.textContent = "Recomendar";
          }
        }
      } else {
        const newBookId = "b_" + Date.now();
        state.data.books.unshift({
          id: newBookId,
          section: "recommendations",
          created_by: user.id,
          ...payload,
          gradient: COVER_GRADIENTS[state.data.books.length % COVER_GRADIENTS.length],
          created_at: new Date().toISOString()
        });
        if (scoreVal !== null) {
          state.data.ratings.push({ book_id: newBookId, user_id: user.id, score: scoreVal });
        }
        saveDemoState();
      }

      showToast("Livro enviado para a aba Recomendações!");
      render();
    }

    /* ================= MODAIS ================= */
    function openModal(id) {
      document.getElementById(id).classList.add("open");
    }

    function closeModal(id) {
      document.getElementById(id).classList.remove("open");
    }

    function openAddBookModal(book = null) {
      document.getElementById("bookModalTitle").textContent = book
        ? "Editar livro"
        : "Adicionar livro para discussão";
      document.getElementById("bookSubmitBtn").textContent = book ? "Salvar alterações" : "Publicar livro";
      document.getElementById("bookEditId").value = book ? book.id : "";
      document.getElementById("bookTitle").value = book ? book.title : "";
      document.getElementById("bookAuthor").value = book ? book.author : "";
      document.getElementById("bookPublisher").value = book && book.publisher ? book.publisher : "";
      document.getElementById("bookPages").value = book && book.pages ? book.pages : "";
      document.getElementById("bookGenre").value = book ? book.genre : "";
      document.getElementById("bookCoverUrl").value = book ? book.cover_url || "" : "";
      document.getElementById("bookCoinName").value = book ? book.coin_name || "" : "";
      document.getElementById("bookCoinImageUrl").value = book ? book.coin_image_url || "" : "";
      document.getElementById("bookSynopsis").value = book ? book.synopsis : "";
      document.getElementById("bookIsLocked").checked = book ? Boolean(book.is_locked) : true;
      document.getElementById("bookIsFeatured").checked = book ? Boolean(book.is_featured) : false;
      document.getElementById("bookIsRead").checked = book ? Boolean(book.is_read) : false;
      openModal("bookModal");
    }

    function openEditProfileModal() {
      const user = getCurrentUser();
      if (!user) return;
      document.getElementById("profileDisplayName").value = user.display_name || "";
      document.getElementById("profileBio").value = user.bio || "";
      document.getElementById("profileFavoriteGenre").value = user.favorite_genre || "";
      document.getElementById("profileCurrentReading").value = user.current_reading || "";
      document.getElementById("profileReadingGoal").value = user.reading_goal || "";
      document.getElementById("profileNewPassword").value = "";
      openModal("profileModal");
    }

    function openUserBookModal(userBook = null) {
      document.getElementById("userBookModalTitle").textContent = userBook
        ? "Editar leitura feita"
        : "Adicionar leitura feita";
      document.getElementById("userBookSubmitBtn").textContent = userBook
        ? "Salvar alterações"
        : "Salvar na minha estante";
      document.getElementById("userBookEditId").value = userBook ? userBook.id : "";
      document.getElementById("userBookTitle").value = userBook ? userBook.title || "" : "";
      document.getElementById("userBookAuthor").value = userBook ? userBook.author || "" : "";
      document.getElementById("userBookPublisher").value = userBook ? userBook.publisher || "" : "";
      document.getElementById("userBookPages").value = userBook && userBook.pages ? userBook.pages : "";
      document.getElementById("userBookGenre").value = userBook ? userBook.genre || "" : "";
      document.getElementById("userBookScore").value =
        userBook && userBook.score !== null && userBook.score !== undefined ? String(userBook.score) : "";
      document.getElementById("userBookCoverUrl").value = userBook ? userBook.cover_url || "" : "";
      document.getElementById("userBookNotes").value = userBook ? userBook.notes || "" : "";
      openModal("userBookModal");
    }

    function openRecBookModal(book = null) {
      const user = getCurrentUser();
      if (!user) {
        openModal("loginModal");
        showToast("Entre na sua conta para recomendar um livro.");
        return;
      }
      document.getElementById("recBookModalTitle").textContent = book
        ? "Editar recomendação"
        : "Recomendar um livro";
      document.getElementById("recBookSubmitBtn").textContent = book
        ? "Salvar alterações"
        : "Publicar recomendação";
      document.getElementById("recBookEditId").value = book ? book.id : "";
      document.getElementById("recBookTitle").value = book ? book.title || "" : "";
      document.getElementById("recBookAuthor").value = book ? book.author || "" : "";
      document.getElementById("recBookPublisher").value = book ? book.publisher || "" : "";
      document.getElementById("recBookPages").value = book && book.pages ? book.pages : "";
      document.getElementById("recBookGenre").value = book ? book.genre || "" : "";
      const myScore = book ? getUserRating(book.id, user.id) : null;
      document.getElementById("recBookScore").value =
        myScore !== null && myScore !== undefined ? String(myScore) : "";
      document.getElementById("recBookCoverUrl").value = book ? book.cover_url || "" : "";
      document.getElementById("recBookNotes").value = book ? book.synopsis || "" : "";
      openModal("recBookModal");
    }

    /* ================= RENDERIZAÇÃO ================= */
    function renderHeader() {
      const nav = document.getElementById("navActions");
      const user = getCurrentUser();
      const mod = isModerator(user);

      let html = "";
      if (mod) {
        html += `<button type="button" class="btn btn-mod btn-sm" id="btnAddBook">+ Adicionar livro</button>`;
      }

      if (user) {
        html += `
          <button type="button" class="btn btn-outline btn-sm" id="btnMyProfile">
            <span>${escapeHtml(user.display_name)}</span>
            ${mod ? `<span class="mod-tag">Mod</span>` : ""}
          </button>
          <button type="button" class="btn btn-ghost btn-sm" id="btnLogout">Sair</button>
        `;
      } else {
        html += `<button type="button" class="btn btn-primary btn-sm" id="btnOpenLogin">Entrar com e-mail</button>`;
      }

      nav.innerHTML = html;

      const addBtn = document.getElementById("btnAddBook");
      if (addBtn) addBtn.addEventListener("click", () => openAddBookModal());

      const myProfBtn = document.getElementById("btnMyProfile");
      if (myProfBtn) {
        myProfBtn.addEventListener("click", () => {
          state.view = "profile";
          state.activeProfileId = user.id;
          render();
        });
      }

      const logoutBtn = document.getElementById("btnLogout");
      if (logoutBtn) logoutBtn.addEventListener("click", handleLogout);

      const loginBtn = document.getElementById("btnOpenLogin");
      if (loginBtn) loginBtn.addEventListener("click", () => openModal("loginModal"));

      // Banner demo
      const demoBanner = document.getElementById("demoBanner");
      demoBanner.style.display = USE_SUPABASE ? "none" : "block";
      if (!USE_SUPABASE) {
        document.getElementById("btnQuickMod").classList.toggle("active", Boolean(user && user.id === "u_mod"));
        document.getElementById("btnQuickReader").classList.toggle("active", Boolean(user && user.id === "u_clara"));
      }

      // Atualizar abas principais (Clube 2027 / Cronograma / Recomendações)
      const clubCount = state.data.books.filter((b) => (b.section || "club") === "club").length;
      const scheduleCount = (state.data.schedule || []).length;
      const recsCount = state.data.books.filter((b) => b.section === "recommendations").length;
      const tabClub = document.getElementById("tabClub");
      const tabSchedule = document.getElementById("tabSchedule");
      const tabRecs = document.getElementById("tabRecs");
      if (tabClub && tabSchedule && tabRecs) {
        tabClub.classList.toggle("active", state.view === "catalog" && state.activeTab === "club");
        tabSchedule.classList.toggle("active", state.view === "catalog" && state.activeTab === "schedule");
        tabRecs.classList.toggle("active", state.view === "catalog" && state.activeTab === "recommendations");
        document.getElementById("tabClubCount").textContent = clubCount;
        document.getElementById("tabScheduleCount").textContent = scheduleCount;
        document.getElementById("tabRecsCount").textContent = recsCount;
      }

      const tabsFilters = document.getElementById("tabsFilters");
      if (tabsFilters) {
        const showFilters = state.view === "catalog" && (state.activeTab === "club" || state.activeTab === "recommendations");
        tabsFilters.style.display = showFilters ? "flex" : "none";
        const searchEl = document.getElementById("searchInput");
        const sortEl = document.getElementById("sortSelect");
        if (searchEl && searchEl.value !== state.search) searchEl.value = state.search;
        if (sortEl && sortEl.value !== state.sort) sortEl.value = state.sort;
      }
    }

    function renderSchedule() {
      const app = document.getElementById("app");
      const user = getCurrentUser();
      const mod = isModerator(user);
      const year = state.scheduleYear || 2027;

      const MONTH_NAMES = [
        "Janeiro", "Fevereiro", "Março", "Abril", "Maio", "Junho",
        "Julho", "Agosto", "Setembro", "Outubro", "Novembro", "Dezembro"
      ];

      const scheduleItems = (state.data.schedule || []).slice().sort((a, b) =>
        String(a.start_date || "").localeCompare(String(b.start_date || ""))
      );

      const monthsHtml = MONTH_NAMES.map((monthName, monthIdx) => {
        const monthStart = new Date(year, monthIdx, 1);
        const monthEnd = new Date(year, monthIdx + 1, 0);

        const itemsInMonth = scheduleItems.filter((item) => {
          if (!item.start_date || !item.end_date) return false;
          const [sy, sm, sd] = String(item.start_date).slice(0, 10).split("-").map(Number);
          const [ey, em, ed] = String(item.end_date).slice(0, 10).split("-").map(Number);
          const sDate = new Date(sy, sm - 1, sd);
          const eDate = new Date(ey, em - 1, ed);
          return sDate <= monthEnd && eDate >= monthStart;
        });

        const entriesHtml = itemsInMonth.length
          ? itemsInMonth
              .map((item) => {
                const book = state.data.books.find((b) => b.id === item.book_id);
                const bookTitle = book ? book.title : "Livro removido";
                const bookAuthor = book ? book.author : "";
                const isConfirming = state.confirmDeleteScheduleId === item.id;
                return `
                  <div class="schedule-entry">
                    ${
                      book
                        ? `<button type="button" class="schedule-book-btn" data-open-book="${escapeHtml(book.id)}">${escapeHtml(bookTitle)}</button>`
                        : `<div style="font-weight:700; font-size:0.9rem;">${escapeHtml(bookTitle)}</div>`
                    }
                    ${bookAuthor ? `<div style="font-size:0.78rem; color:var(--ink-soft);">${escapeHtml(bookAuthor)}</div>` : ""}
                    <div class="schedule-dates">${formatDateBR(item.start_date)} até ${formatDateBR(item.end_date)}</div>
                    ${
                      mod
                        ? `
                          <div class="schedule-mod-actions">
                            ${
                              isConfirming
                                ? `
                                  <button type="button" class="btn btn-danger btn-sm" data-confirm-del-sc="${escapeHtml(item.id)}">Confirmar</button>
                                  <button type="button" class="btn btn-outline btn-sm" data-cancel-del-sc>Cancelar</button>
                                `
                                : `
                                  <button type="button" class="btn btn-outline btn-sm" data-edit-sc="${escapeHtml(item.id)}">Editar</button>
                                  <button type="button" class="btn btn-ghost btn-sm" data-ask-del-sc="${escapeHtml(item.id)}">Remover</button>
                                `
                            }
                          </div>
                        `
                        : ""
                    }
                  </div>
                `;
              })
              .join("")
          : `<div class="month-empty">Sem leitura programada</div>`;

        return `
          <article class="month-card ${itemsInMonth.length ? "has-items" : ""}">
            <div class="month-header">
              <span class="month-title">${monthName}</span>
              <span class="month-count">${itemsInMonth.length ? `${itemsInMonth.length} ${itemsInMonth.length === 1 ? "leitura" : "leituras"}` : "—"}</span>
            </div>
            ${entriesHtml}
          </article>
        `;
      }).join("");

      app.innerHTML = `
        <section class="catalog-header">
          <div>
            <h1>Cronograma ${year}</h1>
            <p>Calendário anual das leituras programadas no Clube 2027.</p>
          </div>
          ${mod ? `<button type="button" class="btn btn-mod" id="btnAddSchedule">+ Adicionar leitura</button>` : ""}
        </section>

        <div class="schedule-toolbar">
          <div class="year-switcher">
            <button type="button" class="btn btn-ghost btn-sm" id="btnPrevYear" aria-label="Ano anterior">←</button>
            <span class="year-label">${year}</span>
            <button type="button" class="btn btn-ghost btn-sm" id="btnNextYear" aria-label="Próximo ano">→</button>
          </div>
          <span style="font-size:0.84rem; color:var(--ink-muted);">Clique em qualquer livro do cronograma para abrir a discussão.</span>
        </div>

        <section class="calendar-months-grid">${monthsHtml}</section>
      `;

      const addScBtn = document.getElementById("btnAddSchedule");
      if (addScBtn) addScBtn.addEventListener("click", () => openScheduleModal(null));

      document.getElementById("btnPrevYear").addEventListener("click", () => {
        state.scheduleYear = year - 1;
        renderSchedule();
      });
      document.getElementById("btnNextYear").addEventListener("click", () => {
        state.scheduleYear = year + 1;
        renderSchedule();
      });

      app.querySelectorAll("[data-open-book]").forEach((btn) => {
        btn.addEventListener("click", () => {
          state.view = "book";
          state.activeBookId = btn.dataset.openBook;
          render();
          window.scrollTo({ top: 0, behavior: "smooth" });
        });
      });

      app.querySelectorAll("[data-edit-sc]").forEach((btn) => {
        btn.addEventListener("click", () => {
          const entry = scheduleItems.find((s) => s.id === btn.dataset.editSc);
          if (entry) openScheduleModal(entry);
        });
      });

      app.querySelectorAll("[data-ask-del-sc]").forEach((btn) => {
        btn.addEventListener("click", () => {
          state.confirmDeleteScheduleId = btn.dataset.askDelSc;
          renderSchedule();
        });
      });

      app.querySelectorAll("[data-cancel-del-sc]").forEach((btn) => {
        btn.addEventListener("click", () => {
          state.confirmDeleteScheduleId = null;
          renderSchedule();
        });
      });

      app.querySelectorAll("[data-confirm-del-sc]").forEach((btn) => {
        btn.addEventListener("click", () => handleDeleteSchedule(btn.dataset.confirmDelSc));
      });
    }

    function renderCatalog() {
      if (state.activeTab === "schedule") {
        renderSchedule();
        return;
      }
      const app = document.getElementById("app");
      const user = getCurrentUser();
      const mod = isModerator(user);

      const isRecsTab = state.activeTab === "recommendations";
      const query = state.search.trim().toLowerCase();
      let books = state.data.books.filter((b) => {
        const sec = b.section || "club";
        if (isRecsTab ? sec !== "recommendations" : sec !== "club") return false;
        if (!query) return true;
        return (
          b.title.toLowerCase().includes(query) ||
          b.author.toLowerCase().includes(query) ||
          (b.publisher || "").toLowerCase().includes(query) ||
          (b.genre || "").toLowerCase().includes(query)
        );
      });

      books = [...books].sort((a, b) => {
        if (state.sort === "rating") {
          const sa = getBookStats(a.id).avg ?? -1;
          const sb = getBookStats(b.id).avg ?? -1;
          return sb - sa;
        }
        if (state.sort === "comments") {
          return getBookStats(b.id).commentsCount - getBookStats(a.id).commentsCount;
        }
        return new Date(b.created_at) - new Date(a.created_at);
      });

      const renderBookCard = (book) => {
        const stats = getBookStats(book.id);
        const avgLabel = stats.avg !== null ? `${stats.avg.toFixed(1)} / 11` : "Sem notas";
        const isPerfect = stats.avg !== null && stats.avg >= 10.5;
        const locked = isBookLocked(book);
        const isRead = Boolean(book.is_read);
        return `
          <article class="book-card ${locked ? "is-locked" : ""}" data-open-book="${escapeHtml(book.id)}">
            <div class="book-cover-banner" style="${coverStyle(book)}">
              ${renderCoverTopMeta(book)}
              ${locked ? lockOverlayHtml() : ""}
              <div class="book-cover-meta">
                <span class="genre-tag">${escapeHtml(book.genre || "Literatura")}</span>
                <span class="score-badge ${isPerfect ? "perfect" : ""}">${avgLabel}</span>
              </div>
            </div>
            <div class="book-card-body">
              <h2 class="book-card-title">${escapeHtml(book.title)}</h2>
              <div class="book-card-author">${formatBookMeta(book)}</div>
              ${
                isRecsTab && book.created_by
                  ? `<div class="rec-author-line">Recomendado por <strong>${escapeHtml(getProfile(book.created_by).display_name)}</strong></div>`
                  : ""
              }
              <p class="book-card-synopsis">${escapeHtml(book.synopsis)}</p>
              <div class="book-card-footer">
                <span>${stats.count} ${stats.count === 1 ? "avaliação" : "avaliações"}</span>
                <span>${stats.commentsCount} ${stats.commentsCount === 1 ? "comentário" : "comentários"}</span>
              </div>
              ${
                !isRecsTab && mod
                  ? `
                    <div class="mod-card-bar">
                      <button type="button" class="btn btn-outline btn-sm" data-toggle-lock="${escapeHtml(book.id)}">${locked ? "🔓 Desbloquear" : "🔒 Bloquear"}</button>
                      <button type="button" class="btn btn-ghost btn-sm" data-toggle-featured="${escapeHtml(book.id)}">★ Destacar</button>
                      <button type="button" class="btn btn-ghost btn-sm" data-toggle-read="${escapeHtml(book.id)}">${isRead ? "↩ Próximos" : "✓ Lido"}</button>
                    </div>
                  `
                  : ""
              }
            </div>
          </article>
        `;
      };

      let mainContentHtml = "";
      if (isRecsTab) {
        const recsCardsHtml = books.length
          ? `<section class="books-grid">${books.map(renderBookCard).join("")}</section>`
          : `<div class="empty-state">${
              query
                ? "Nenhum livro encontrado com esse filtro."
                : "Ainda não há recomendações publicadas. Seja o primeiro a recomendar um livro!"
            }</div>`;
        mainContentHtml = recsCardsHtml;
      } else {
        const featuredBook = books.find((b) => Boolean(b.is_featured)) || null;
        const upcomingBooks = books.filter((b) => !b.is_featured && !Boolean(b.is_read));
        const readBooks = books.filter((b) => !b.is_featured && Boolean(b.is_read));

        let featuredInnerHtml = `<div class="club-section-empty">Nenhum livro em destaque no momento.</div>`;
        if (featuredBook) {
          const fStats = getBookStats(featuredBook.id);
          const fAvgLabel = fStats.avg !== null ? `${fStats.avg.toFixed(1)} / 11` : "Sem notas";
          const fPerfect = fStats.avg !== null && fStats.avg >= 10.5;
          const fLocked = isBookLocked(featuredBook);
          featuredInnerHtml = `
            <article class="featured-book-banner ${fLocked ? "is-locked" : ""}" data-open-book="${escapeHtml(featuredBook.id)}">
              <div class="featured-book-cover" style="${coverStyle(featuredBook)}">
                ${renderCoverTopMeta(featuredBook)}
                ${fLocked ? lockOverlayHtml() : ""}
                <div class="book-cover-meta">
                  <span class="genre-tag">${escapeHtml(featuredBook.genre || "Literatura")}</span>
                  <span class="score-badge ${fPerfect ? "perfect" : ""}">${fAvgLabel}</span>
                </div>
              </div>
              <div class="featured-book-body">
                <div class="featured-badge-row">
                  <span class="featured-pill">★ Livro em destaque</span>
                  ${fLocked ? `<span class="locked-pill">🔒 Bloqueado</span>` : ""}
                </div>
                <h2 class="featured-book-title">${escapeHtml(featuredBook.title)}</h2>
                <div class="book-card-author">${formatBookMeta(featuredBook)}</div>
                <p class="featured-book-synopsis">${escapeHtml(featuredBook.synopsis)}</p>
                <div class="featured-book-footer">
                  <div style="display:flex; gap:1rem; font-size:0.83rem; color:var(--ink-muted);">
                    <span>${fStats.count} ${fStats.count === 1 ? "avaliação" : "avaliações"}</span>
                    <span>${fStats.commentsCount} ${fStats.commentsCount === 1 ? "comentário" : "comentários"}</span>
                  </div>
                  <div style="display:flex; gap:0.45rem; flex-wrap:wrap; align-items:center;">
                    ${
                      mod
                        ? `
                          <button type="button" class="btn btn-outline btn-sm" data-toggle-lock="${escapeHtml(featuredBook.id)}">${fLocked ? "🔓 Desbloquear" : "🔒 Bloquear"}</button>
                          <button type="button" class="btn btn-ghost btn-sm" data-toggle-read="${escapeHtml(featuredBook.id)}">✓ Marcar como lido</button>
                          <button type="button" class="btn btn-ghost btn-sm" data-toggle-featured="${escapeHtml(featuredBook.id)}">Remover destaque</button>
                        `
                        : ""
                    }
                    <button type="button" class="btn btn-participate btn-sm ${user && isUserParticipating(featuredBook.id, user.id) ? "active" : ""}" data-participate-book="${escapeHtml(featuredBook.id)}">${user && isUserParticipating(featuredBook.id, user.id) ? "✓ Participando" : "Participar"}</button>
                    <button type="button" class="btn btn-outline btn-sm" data-open-book="${escapeHtml(featuredBook.id)}">${fLocked ? "Ver detalhes" : "Abrir discussão"}</button>
                  </div>
                </div>
              </div>
            </article>
          `;
        }

        const upcomingInnerHtml = upcomingBooks.length
          ? `<div class="books-grid">${upcomingBooks.map(renderBookCard).join("")}</div>`
          : `<div class="club-section-empty">${query ? "Nenhum livro encontrado em Próximos com esse filtro." : "Nenhum livro aguardando leitura em Próximos."}</div>`;

        const readInnerHtml = readBooks.length
          ? `<div class="books-grid">${readBooks.map(renderBookCard).join("")}</div>`
          : `<div class="club-section-empty">${query ? "Nenhum livro encontrado em Lidos com esse filtro." : "Nenhum livro concluído ainda."}</div>`;

        mainContentHtml = `
          <section class="club-section first-section">
            <div class="club-section-header">
              <h2 class="club-section-title">Destaque</h2>
              <span class="club-section-line"></span>
            </div>
            ${featuredInnerHtml}
          </section>

          <section class="club-section">
            <div class="club-section-header">
              <h2 class="club-section-title">Próximos</h2>
              <span class="club-section-line"></span>
            </div>
            ${upcomingInnerHtml}
          </section>

          <section class="club-section">
            <div class="club-section-header">
              <h2 class="club-section-title">Lidos</h2>
              <span class="club-section-line"></span>
            </div>
            ${readInnerHtml}
          </section>
        `;
      }

      app.innerHTML = `
        <section class="catalog-header">
          <div>
            <h1>${isRecsTab ? "Recomendações dos leitores" : "Clube 2027"}</h1>
            ${
              isRecsTab
                ? `<p>Sugestões de leitura enviadas pela comunidade. Recomende um livro, dê sua nota de 0 a 11 e converse nos comentários.</p>`
                : ""
            }
          </div>
          ${
            isRecsTab
              ? `<button type="button" class="btn btn-primary" id="btnAddRecHero">+ Recomendar livro</button>`
              : mod
                ? `<button type="button" class="btn btn-mod" id="btnAddBookHero">+ Publicar novo livro</button>`
                : ""
          }
        </section>

        ${
          !isRecsTab
            ? (() => {
                const activeAnns = getActiveAnnouncements();
                const totalHistory = (state.data.announcements || []).length;
                if (activeAnns.length) {
                  return `
                    <section class="announcement-section">
                      ${activeAnns
                        .map((ann) => {
                          const claimed = user && hasUserClaimedAnnouncement(ann.id, user.id);
                          const claimsCount = getAnnouncementClaimsCount(ann.id);
                          return `
                            <article class="announcement-card" style="margin-bottom:0.75rem;">
                              <div class="announcement-top-row">
                                <span class="announcement-pill">📢 Comunicado</span>
                                <span class="announcement-timer">Visível até ${formatDateTimeBR(ann.expires_at)}</span>
                              </div>
                              <h2 class="announcement-title">${escapeHtml(ann.title)}</h2>
                              <p class="announcement-body">${escapeHtml(ann.body)}</p>
                              ${
                                ann.has_coin
                                  ? `
                                    <div class="announcement-coin-bar">
                                      <div class="announcement-coin-info">
                                        <div class="announcement-coin-art">${renderCoinVisual(ann)}</div>
                                        <div style="font-size:0.84rem; color:var(--ink-soft); line-height:1.35;">
                                          <strong style="color:var(--ink); display:block;">${escapeHtml(getCoinTitle(ann))}</strong>
                                          ${
                                            claimed
                                              ? "Moeda resgatada e salva no seu perfil!"
                                              : "Disponível para resgate somente enquanto este comunicado estiver visível."
                                          }${claimsCount ? ` (${claimsCount} ${claimsCount === 1 ? "resgate" : "resgates"})` : ""}
                                        </div>
                                      </div>
                                      <button type="button" class="btn btn-participate btn-sm ${claimed ? "active" : ""}" data-claim-ann-coin="${escapeHtml(ann.id)}" ${claimed ? "disabled" : ""}>
                                        ${claimed ? "✓ Moeda resgatada" : "Resgatar moeda"}
                                      </button>
                                    </div>
                                  `
                                  : ""
                              }
                              ${
                                mod
                                  ? `
                                    <div class="announcement-mod-bar">
                                      <div style="display:flex; gap:0.45rem; flex-wrap:wrap;">
                                        <button type="button" class="btn btn-outline btn-sm" data-edit-ann="${escapeHtml(ann.id)}">Editar comunicado</button>
                                        <button type="button" class="btn btn-ghost btn-sm" data-end-ann="${escapeHtml(ann.id)}">Encerrar agora</button>
                                      </div>
                                      <div style="display:flex; gap:0.45rem; flex-wrap:wrap;">
                                        <button type="button" class="btn btn-outline btn-sm" data-new-ann>+ Novo comunicado</button>
                                        <button type="button" class="btn btn-ghost btn-sm" data-open-ann-history>📜 Histórico (${totalHistory})</button>
                                      </div>
                                    </div>
                                  `
                                  : ""
                              }
                            </article>
                          `;
                        })
                        .join("")}
                    </section>
                  `;
                }
                if (mod) {
                  return `
                    <section class="announcement-section">
                      <div class="mod-announcement-empty">
                        <span style="font-size:0.88rem; color:var(--ink-soft);">
                          <strong>📢 Área de comunicados:</strong> nenhum aviso ativo no momento.
                        </span>
                        <div style="display:flex; gap:0.45rem; flex-wrap:wrap;">
                          <button type="button" class="btn btn-mod btn-sm" data-new-ann>+ Novo comunicado</button>
                          <button type="button" class="btn btn-outline btn-sm" data-open-ann-history>📜 Histórico (${totalHistory})</button>
                        </div>
                      </div>
                    </section>
                  `;
                }
                return "";
              })()
            : ""
        }

        ${mainContentHtml}
      `;

      const addHero = document.getElementById("btnAddBookHero");
      if (addHero) addHero.addEventListener("click", () => openAddBookModal());

      const addRecHero = document.getElementById("btnAddRecHero");
      if (addRecHero) addRecHero.addEventListener("click", () => openRecBookModal(null));

      app.querySelectorAll("[data-new-ann]").forEach((btn) => {
        btn.addEventListener("click", () => openAnnouncementModal(null));
      });

      app.querySelectorAll("[data-edit-ann]").forEach((btn) => {
        btn.addEventListener("click", () => {
          const found = (state.data.announcements || []).find((a) => a.id === btn.dataset.editAnn);
          if (found) openAnnouncementModal(found);
        });
      });

      app.querySelectorAll("[data-end-ann]").forEach((btn) => {
        btn.addEventListener("click", () => handleEndAnnouncement(btn.dataset.endAnn));
      });

      app.querySelectorAll("[data-open-ann-history]").forEach((btn) => {
        btn.addEventListener("click", openAnnouncementHistoryModal);
      });

      app.querySelectorAll("[data-claim-ann-coin]").forEach((btn) => {
        btn.addEventListener("click", () => handleClaimAnnouncementCoin(btn.dataset.claimAnnCoin));
      });

      app.querySelectorAll("[data-toggle-lock]").forEach((btn) => {
        btn.addEventListener("click", (e) => {
          e.stopPropagation();
          handleToggleLock(btn.dataset.toggleLock);
        });
      });

      app.querySelectorAll("[data-toggle-featured]").forEach((btn) => {
        btn.addEventListener("click", (e) => {
          e.stopPropagation();
          handleToggleFeatured(btn.dataset.toggleFeatured);
        });
      });

      app.querySelectorAll("[data-toggle-read]").forEach((btn) => {
        btn.addEventListener("click", (e) => {
          e.stopPropagation();
          handleToggleRead(btn.dataset.toggleRead);
        });
      });

      app.querySelectorAll("[data-participate-book]").forEach((btn) => {
        btn.addEventListener("click", (e) => {
          e.stopPropagation();
          handleToggleParticipation(btn.dataset.participateBook);
        });
      });

      app.querySelectorAll("[data-open-book]").forEach((card) => {
        card.addEventListener("click", () => {
          state.view = "book";
          state.activeBookId = card.dataset.openBook;
          state.replyingToId = null;
          state.confirmDeleteBookId = null;
          render();
          window.scrollTo({ top: 0, behavior: "smooth" });
        });
      });
    }

    function renderBookDetail() {
      const app = document.getElementById("app");
      const book = state.data.books.find((b) => b.id === state.activeBookId);
      if (!book) {
        state.view = "catalog";
        renderCatalog();
        return;
      }

      const user = getCurrentUser();
      const mod = isModerator(user);
      const locked = isBookLocked(book);
      const stats = getBookStats(book.id);
      const myScore = user ? getUserRating(book.id, user.id) : null;

      const allComments = state.data.comments.filter((c) => c.book_id === book.id);
      const topComments = allComments.filter((c) => !c.parent_id);

      const ratingButtonsHtml = Array.from({ length: 12 }, (_, n) => {
        const selected = myScore === n ? "selected" : "";
        const elevenClass = n === 11 ? "eleven" : "";
        return `<button type="button" class="rate-btn ${selected} ${elevenClass}" data-rate="${n}">${n}</button>`;
      }).join("");

      const commentsHtml = topComments.length
        ? topComments
            .map((c) => {
              const author = getProfile(c.user_id);
              const authorScore = getUserRating(book.id, c.user_id);
              const replies = allComments.filter((r) => r.parent_id === c.id);
              const isReplyingToRoot = state.replyingToId === c.id;

              const renderReplyForm = (rootId, targetName, prefillMention = false) => `
                <form class="reply-box" data-reply-form="${escapeHtml(rootId)}">
                  <textarea class="textarea" rows="2" required placeholder="Escreva sua resposta para ${escapeHtml(targetName)}...">${
                    prefillMention ? `@${escapeHtml(targetName)} ` : ""
                  }</textarea>
                  <div style="display:flex; gap:0.5rem;">
                    <button type="submit" class="btn btn-primary btn-sm">Enviar resposta</button>
                    <button type="button" class="btn btn-ghost btn-sm" data-cancel-reply>Cancelar</button>
                  </div>
                </form>
              `;

              const repliesHtml = replies.length
                ? `<div class="replies-wrap">
                    ${replies
                      .map((rep) => {
                        const repAuthor = getProfile(rep.user_id);
                        const isReplyingToThis = state.replyingToId === rep.id;
                        return `
                          <div class="reply-item">
                            <div class="comment-header">
                              <button type="button" class="user-chip" data-open-profile="${escapeHtml(rep.user_id)}">
                                <span class="avatar">${escapeHtml(getInitials(repAuthor.display_name))}</span>
                                <span class="user-name">${escapeHtml(repAuthor.display_name)}</span>${renderInlinePrimaryCoin(rep.user_id)}
                              </button>
                              <span class="comment-date">${formatDate(rep.created_at)}</span>
                            </div>
                            <div class="comment-body" style="margin-bottom:0">${escapeHtml(rep.body)}</div>
                            <div class="reply-actions">
                              ${!locked ? `<button type="button" class="btn btn-ghost btn-sm" data-start-reply="${escapeHtml(rep.id)}" data-root-id="${escapeHtml(c.id)}" data-reply-name="${escapeHtml(repAuthor.display_name)}">Responder</button>` : ""}
                              <button type="button" class="btn btn-ghost btn-sm" data-open-profile="${escapeHtml(rep.user_id)}">Ver perfil</button>
                            </div>
                            ${isReplyingToThis ? renderReplyForm(c.id, repAuthor.display_name, true) : ""}
                          </div>
                        `;
                      })
                      .join("")}
                  </div>`
                : "";

              const replyBoxHtml = isReplyingToRoot
                ? renderReplyForm(c.id, author.display_name, false)
                : "";

              return `
                <article class="comment-item">
                  <div class="comment-header">
                    <button type="button" class="user-chip" data-open-profile="${escapeHtml(c.user_id)}" title="Ver perfil e resenhas de ${escapeHtml(author.display_name)}">
                      <span class="avatar">${escapeHtml(getInitials(author.display_name))}</span>
                      <span>
                        <span class="user-name">${escapeHtml(author.display_name)}</span>${renderInlinePrimaryCoin(c.user_id)}
                        ${isModerator(author) ? `<span class="mod-tag" style="margin-left:0.35rem">Mod</span>` : ""}
                      </span>
                    </button>
                    <div style="display:flex; align-items:center; gap:0.55rem;">
                      ${
                        authorScore !== null
                          ? `<span class="score-badge ${authorScore === 11 ? "perfect" : ""}">Nota ${authorScore}/11</span>`
                          : ""
                      }
                      <span class="comment-date">${formatDate(c.created_at)}</span>
                    </div>
                  </div>
                  <div class="comment-body">${escapeHtml(c.body)}</div>
                  <div class="comment-actions">
                    ${!locked ? `<button type="button" class="btn btn-ghost btn-sm" data-start-reply="${escapeHtml(c.id)}" data-root-id="${escapeHtml(c.id)}" data-reply-name="${escapeHtml(author.display_name)}">Responder</button>` : ""}
                    <button type="button" class="btn btn-ghost btn-sm" data-open-profile="${escapeHtml(c.user_id)}">Ver perfil</button>
                  </div>
                  ${replyBoxHtml}
                  ${repliesHtml}
                </article>
              `;
            })
            .join("")
        : `<div class="empty-state">Ainda não há resenhas para este livro. Seja o primeiro a comentar!</div>`;

      const isRecBook = book.section === "recommendations";
      const recCreator = isRecBook && book.created_by ? getProfile(book.created_by) : null;
      const canManage = canManageBook(book, user);
      const modControlsHtml = canManage
        ? state.confirmDeleteBookId === book.id
          ? `
            <div style="display:flex; gap:0.45rem; align-items:center; flex-wrap:wrap;">
              <span style="font-size:0.84rem; color:var(--danger); font-weight:600;">Remover este livro?</span>
              <button type="button" class="btn btn-danger btn-sm" id="btnConfirmDeleteBook">Sim, remover</button>
              <button type="button" class="btn btn-outline btn-sm" id="btnCancelDeleteBook">Cancelar</button>
            </div>
          `
          : `
            <div style="display:flex; gap:0.45rem; flex-wrap:wrap;">
              ${
                !isRecBook && mod
                  ? `
                    <button type="button" class="btn btn-outline btn-sm" id="btnStartDateDetail">📅 Início da leitura</button>
                    <button type="button" class="btn btn-outline btn-sm" id="btnReadingStatusDetail">🏷️ Status da leitura</button>
                    <button type="button" class="btn btn-outline btn-sm" id="btnToggleLockDetail">${locked ? "🔓 Desbloquear" : "🔒 Bloquear"}</button>
                    <button type="button" class="btn btn-outline btn-sm" id="btnToggleFeaturedDetail">${book.is_featured ? "★ Remover destaque" : "★ Destacar"}</button>
                    <button type="button" class="btn btn-outline btn-sm" id="btnToggleReadDetail">${book.is_read ? "↩ Mover para Próximos" : "✓ Marcar como lido"}</button>
                    <button type="button" class="btn btn-outline btn-sm" id="btnCoinConfigDetail">🪙 Moeda</button>
                  `
                  : ""
              }
              <button type="button" class="btn btn-outline btn-sm" id="btnEditBook">Editar livro</button>
              <button type="button" class="btn btn-danger btn-sm" id="btnDeleteBook">Excluir</button>
            </div>
          `
        : "";

      app.innerHTML = `
        <div class="back-row">
          <button type="button" class="btn btn-outline btn-sm" id="btnBackCatalog">← Voltar para ${isRecBook ? "Recomendações" : "o Clube 2027"}</button>
          ${modControlsHtml}
        </div>

        <section class="detail-hero">
          <div class="detail-cover" style="${coverStyle(book)}">${locked ? lockOverlayHtml() : ""}
            <span class="detail-cover-label">${escapeHtml(book.genre || "Literatura")}</span>
          </div>
          <div class="detail-info">
            <div class="detail-top-row">
              <span class="mod-tag">${isRecBook ? "Recomendação da comunidade" : "Clube 2027"}</span>
              ${
                !isRecBook && (book.reading_start_date || (book.reading_status || "").trim())
                  ? `
                    <div class="detail-status-group">
                      ${book.reading_start_date ? `<span class="detail-info-pill">Início: ${formatDateBR(book.reading_start_date)}</span>` : ""}
                      ${(book.reading_status || "").trim() ? `<span class="detail-info-pill status">${escapeHtml(book.reading_status)}</span>` : ""}
                    </div>
                  `
                  : ""
              }
            </div>
            <h1>${escapeHtml(book.title)}</h1>
            <div class="detail-meta">
              <span><strong>Autor(a):</strong> ${escapeHtml(book.author)}</span>
              ${book.publisher ? `<span><strong>Editora:</strong> ${escapeHtml(book.publisher)}</span>` : ""}
              ${book.pages ? `<span><strong>Páginas:</strong> ${escapeHtml(book.pages)}</span>` : ""}
              ${
                recCreator
                  ? `<span><strong>Recomendado por:</strong> <button type="button" class="rec-author-link" data-open-profile="${escapeHtml(recCreator.id)}">${escapeHtml(recCreator.display_name)}</button></span>`
                  : ""
              }
              <span><strong>Publicado em:</strong> ${formatDate(book.created_at)}</span>
            </div>
            <p>${escapeHtml(book.synopsis)}</p>
            <div class="detail-stats">
              <div class="stat-box">
                <div class="stat-label">Média geral</div>
                <div class="stat-value">${stats.avg !== null ? `${stats.avg.toFixed(1)} / 11` : "—"}</div>
              </div>
              <div class="stat-box">
                <div class="stat-label">Avaliações</div>
                <div class="stat-value">${stats.count}</div>
              </div>
              <div class="stat-box">
                <div class="stat-label">Comentários</div>
                <div class="stat-value">${stats.commentsCount}</div>
              </div>
            </div>
            ${
              !isRecBook && book.is_featured
                ? (() => {
                    const participating = user && isUserParticipating(book.id, user.id);
                    const pCount = getBookParticipantsCount(book.id);
                    const monthLbl = getBookScheduleMonthLabel(book.id);
                    return `
                      <div class="participate-banner">
                        <div class="participate-banner-info">
                          <div style="width:36px; height:36px; flex-shrink:0;">${renderCoinVisual(book)}</div>
                          <div class="participate-banner-text">
                            <strong>${escapeHtml(getCoinTitle(book))}${monthLbl ? ` · ${escapeHtml(monthLbl)}` : ""}</strong>
                            ${
                              participating
                                ? "Você está participando! A moeda aparecerá no seu perfil quando este livro for para Lidos."
                                : "Clique em Participar enquanto este livro está em Destaque para garantir a moeda ao final da leitura."
                            }${pCount ? ` (${pCount} ${pCount === 1 ? "participante" : "participantes"})` : ""}
                          </div>
                        </div>
                        <button type="button" class="btn btn-participate btn-sm ${participating ? "active" : ""}" id="btnParticipateDetail">
                          ${participating ? "✓ Participando" : "Participar"}
                        </button>
                      </div>
                    `;
                  })()
                : ""
            }
          </div>
        </section>

        <!-- Avaliação 0 a 11 -->
        <section class="panel">
          <h2 class="panel-title">Avalie este livro (0 a 11)</h2>
          ${
            locked
              ? `
                <div class="locked-notice" style="margin-top:0.65rem;">
                  <span class="locked-notice-icon">${lockIconSvg(18)}</span>
                  <div>
                    <strong>Avaliações bloqueadas pela moderação.</strong><br />
                    Assim que o moderador desbloquear este livro, você poderá dar sua nota de 0 a 11.
                  </div>
                </div>
              `
              : `
                <p class="panel-sub">Clique em uma nota de 0 a 10 — ou reserve o raro <strong>11</strong> para leituras inesquecíveis.</p>
                <div class="rating-scale">${ratingButtonsHtml}</div>
                <div class="rating-hint">
                  <span>${
                    myScore !== null
                      ? `Sua nota atual: <strong>${myScore} / 11</strong> (você pode alterar quando quiser).`
                      : user
                      ? "Você ainda não avaliou este livro."
                      : "Faça login com seu e-mail para registrar sua nota."
                  }</span>
                  <span>0 = não recomendo · 11 = obra-prima</span>
                </div>
              `
          }
        </section>

        <!-- Comentários e Resenhas -->
        <section class="panel">
          <h2 class="panel-title">Resenhas e comentários (${allComments.length})</h2>
          ${
            locked
              ? `
                <div class="locked-notice" style="margin-top:0.65rem; margin-bottom:${allComments.length ? "1rem" : "0"};">
                  <span class="locked-notice-icon">${lockIconSvg(18)}</span>
                  <div>
                    <strong>Comentários bloqueados pela moderação.</strong><br />
                    As resenhas e respostas serão liberadas quando o moderador desbloquear este livro.
                  </div>
                </div>
              `
              : `
                <p class="panel-sub">Sua resenha também ficará visível no seu perfil público junto com a nota que você deu. Clique no nome de qualquer leitor para visitar o perfil dele.</p>
                ${
                  user
                    ? `
                      <form class="comment-form" id="newCommentForm">
                        <textarea class="textarea" id="newCommentBody" rows="3" required placeholder="Escreva sua resenha ou opinião sobre ${escapeHtml(book.title)}..."></textarea>
                        <div style="display:flex; justify-content:flex-end;">
                          <button type="submit" class="btn btn-primary">Publicar resenha</button>
                        </div>
                      </form>
                    `
                    : `
                      <div class="comment-form" style="align-items:flex-start;">
                        <p class="panel-sub" style="margin-bottom:0.2rem;">Entre com seu e-mail para publicar sua resenha e interagir nos comentários.</p>
                        <button type="button" class="btn btn-primary btn-sm" id="btnLoginToComment">Entrar com e-mail</button>
                      </div>
                    `
                }
              `
          }

          ${allComments.length || !locked ? `<div class="comment-list">${commentsHtml}</div>` : ""}
        </section>
      `;

      document.getElementById("btnBackCatalog").addEventListener("click", () => {
        state.view = "catalog";
        render();
      });

      const startDateBtn = document.getElementById("btnStartDateDetail");
      if (startDateBtn) startDateBtn.addEventListener("click", () => openStartDateModal(book));

      const statusDetailBtn = document.getElementById("btnReadingStatusDetail");
      if (statusDetailBtn) statusDetailBtn.addEventListener("click", () => openReadingStatusModal(book));

      const lockDetailBtn = document.getElementById("btnToggleLockDetail");
      if (lockDetailBtn) lockDetailBtn.addEventListener("click", () => handleToggleLock(book.id));

      const featDetailBtn = document.getElementById("btnToggleFeaturedDetail");
      if (featDetailBtn) featDetailBtn.addEventListener("click", () => handleToggleFeatured(book.id));

      const readDetailBtn = document.getElementById("btnToggleReadDetail");
      if (readDetailBtn) readDetailBtn.addEventListener("click", () => handleToggleRead(book.id));

      const coinConfigBtn = document.getElementById("btnCoinConfigDetail");
      if (coinConfigBtn) coinConfigBtn.addEventListener("click", () => openCoinConfigModal(book));

      const participateDetailBtn = document.getElementById("btnParticipateDetail");
      if (participateDetailBtn) participateDetailBtn.addEventListener("click", () => handleToggleParticipation(book.id));

      const editBtn = document.getElementById("btnEditBook");
      if (editBtn) {
        editBtn.addEventListener("click", () => {
          if (book.section === "recommendations") openRecBookModal(book);
          else openAddBookModal(book);
        });
      }

      const delBtn = document.getElementById("btnDeleteBook");
      if (delBtn) {
        delBtn.addEventListener("click", () => {
          state.confirmDeleteBookId = book.id;
          renderBookDetail();
        });
      }

      const confirmDel = document.getElementById("btnConfirmDeleteBook");
      if (confirmDel) confirmDel.addEventListener("click", () => handleDeleteBook(book.id));

      const cancelDel = document.getElementById("btnCancelDeleteBook");
      if (cancelDel) {
        cancelDel.addEventListener("click", () => {
          state.confirmDeleteBookId = null;
          renderBookDetail();
        });
      }

      app.querySelectorAll("[data-rate]").forEach((btn) => {
        btn.addEventListener("click", () => handleRateBook(book.id, Number(btn.dataset.rate)));
      });

      const newCommentForm = document.getElementById("newCommentForm");
      if (newCommentForm) {
        newCommentForm.addEventListener("submit", (e) => {
          e.preventDefault();
          const body = document.getElementById("newCommentBody").value;
          handlePostComment(book.id, body, null);
        });
      }

      const loginToComment = document.getElementById("btnLoginToComment");
      if (loginToComment) loginToComment.addEventListener("click", () => openModal("loginModal"));

      app.querySelectorAll("[data-start-reply]").forEach((btn) => {
        btn.addEventListener("click", () => {
          if (!getCurrentUser()) {
            openModal("loginModal");
            showToast("Entre com seu e-mail para responder.");
            return;
          }
          state.replyingToId = btn.dataset.startReply;
          state.replyingRootId = btn.dataset.rootId || btn.dataset.startReply;
          state.replyingToName = btn.dataset.replyName || "";
          renderBookDetail();
          const ta = app.querySelector(".reply-box textarea");
          if (ta) {
            ta.focus();
            ta.setSelectionRange(ta.value.length, ta.value.length);
          }
        });
      });

      app.querySelectorAll("[data-cancel-reply]").forEach((btn) => {
        btn.addEventListener("click", () => {
          state.replyingToId = null;
          state.replyingRootId = null;
          state.replyingToName = "";
          renderBookDetail();
        });
      });

      app.querySelectorAll("[data-reply-form]").forEach((form) => {
        form.addEventListener("submit", (e) => {
          e.preventDefault();
          const textarea = form.querySelector("textarea");
          handlePostComment(book.id, textarea.value, form.dataset.replyForm);
        });
      });

      app.querySelectorAll("[data-open-profile]").forEach((btn) => {
        btn.addEventListener("click", () => {
          state.view = "profile";
          state.activeProfileId = btn.dataset.openProfile;
          render();
          window.scrollTo({ top: 0, behavior: "smooth" });
        });
      });
    }

    function renderProfile() {
      const app = document.getElementById("app");
      const profile = getProfile(state.activeProfileId);
      const currentUser = getCurrentUser();
      const isOwnProfile = Boolean(currentUser && currentUser.id === profile.id);

      const userRatings = state.data.ratings.filter((r) => r.user_id === profile.id);
      const userComments = state.data.comments.filter((c) => c.user_id === profile.id && !c.parent_id);

      // Reúne todos os livros avaliados OU resenhados por esse usuário
      const bookIds = Array.from(
        new Set([...userRatings.map((r) => r.book_id), ...userComments.map((c) => c.book_id)])
      );

      const entries = bookIds
        .map((bookId) => {
          const book = state.data.books.find((b) => b.id === bookId);
          if (!book) return null;
          const rating = userRatings.find((r) => r.book_id === bookId);
          const reviews = userComments.filter((c) => c.book_id === bookId);
          return { book, score: rating ? rating.score : null, reviews };
        })
        .filter(Boolean);

      const avgGiven = userRatings.length
        ? (userRatings.reduce((a, r) => a + Number(r.score), 0) / userRatings.length).toFixed(1)
        : "—";

      const entriesHtml = entries.length
        ? entries
            .map(({ book, score, reviews }) => {
              const reviewsHtml = reviews.length
                ? reviews
                    .map(
                      (rev) => `
                        <div class="comment-item" style="margin-top:0.25rem;">
                          <div class="comment-date" style="margin-bottom:0.3rem;">Resenha publicada em ${formatDate(rev.created_at)}</div>
                          <div class="comment-body" style="margin-bottom:0;">${escapeHtml(rev.body)}</div>
                        </div>
                      `
                    )
                    .join("")
                : `<p style="font-size:0.86rem; color:var(--ink-muted);">Livro avaliado sem resenha escrita nos comentários.</p>`;

              return `
                <article class="profile-review-card">
                  <div class="profile-review-top">
                    <div>
                      <button type="button" class="profile-book-link" data-go-book="${escapeHtml(book.id)}">${escapeHtml(book.title)}</button>
                      <div class="book-card-author">${formatBookMeta(book)}</div>
                    </div>
                    <div style="display:flex; align-items:center; gap:0.5rem;">
                      ${
                        score !== null
                          ? `<span class="score-badge ${score === 11 ? "perfect" : ""}">Nota ${score} / 11</span>`
                          : `<span class="score-badge">Sem nota</span>`
                      }
                      <button type="button" class="btn btn-outline btn-sm" data-go-book="${escapeHtml(book.id)}">Abrir discussão</button>
                    </div>
                  </div>
                  ${reviewsHtml}
                </article>
              `;
            })
            .join("")
        : `<div class="empty-state">${escapeHtml(profile.display_name)} ainda não avaliou nem resenhou nenhum livro.</div>`;

      const personalBooks = (state.data.userBooks || []).filter((b) => b.user_id === profile.id);
      const totalPersonalPages = personalBooks.reduce((sum, b) => sum + (Number(b.pages) || 0), 0);

      const profilePills = [];
      if (profile.current_reading) {
        profilePills.push(`<span class="profile-pill"><strong>Lendo agora:</strong> ${escapeHtml(profile.current_reading)}</span>`);
      }
      if (profile.favorite_genre) {
        profilePills.push(`<span class="profile-pill"><strong>Gênero favorito:</strong> ${escapeHtml(profile.favorite_genre)}</span>`);
      }
      if (profile.reading_goal) {
        profilePills.push(`<span class="profile-pill"><strong>Meta anual:</strong> ${personalBooks.length} / ${escapeHtml(profile.reading_goal)} livros</span>`);
      }

      const personalBooksHtml = personalBooks.length
        ? personalBooks
            .map((ub) => {
              const hasScore = ub.score !== null && ub.score !== undefined && ub.score !== "";
              const isConfirming = state.confirmDeleteUserBookId === ub.id;
              const existingRec = state.data.books.find(
                (b) =>
                  b.section === "recommendations" &&
                  b.created_by === ub.user_id &&
                  (b.title || "").trim().toLowerCase() === (ub.title || "").trim().toLowerCase() &&
                  (b.author || "").trim().toLowerCase() === (ub.author || "").trim().toLowerCase()
              );
              return `
                <article class="personal-book-card">
                  <div class="personal-book-cover" style="${coverStyle(ub)}">
                    <span class="book-genre-pill">${escapeHtml(ub.genre || "Leitura pessoal")}</span>
                    ${
                      hasScore
                        ? `<span class="book-score-pill ${Number(ub.score) === 11 ? "perfect" : ""}">${escapeHtml(ub.score)} / 11</span>`
                        : ""
                    }
                  </div>
                  <div class="personal-book-body">
                    <div class="personal-book-title">${escapeHtml(ub.title)}</div>
                    <div class="personal-book-meta">${formatBookMeta(ub)}</div>
                    ${ub.notes ? `<div class="personal-book-notes">${escapeHtml(ub.notes)}</div>` : ""}
                    ${
                      isOwnProfile
                        ? `
                          <div class="personal-book-actions">
                            ${
                              isConfirming
                                ? `
                                  <button type="button" class="btn btn-danger btn-sm" data-confirm-del-ub="${escapeHtml(ub.id)}">Confirmar exclusão</button>
                                  <button type="button" class="btn btn-outline btn-sm" data-cancel-del-ub>Cancelar</button>
                                `
                                : `
                                  ${
                                    existingRec
                                      ? `<button type="button" class="btn btn-outline btn-sm" data-go-book="${escapeHtml(existingRec.id)}">✓ Recomendado</button>`
                                      : `<button type="button" class="btn btn-primary btn-sm" data-recommend-ub="${escapeHtml(ub.id)}">Recomendar</button>`
                                  }
                                  <button type="button" class="btn btn-outline btn-sm" data-edit-ub="${escapeHtml(ub.id)}">Editar</button>
                                  <button type="button" class="btn btn-ghost btn-sm" data-ask-del-ub="${escapeHtml(ub.id)}">Excluir</button>
                                `
                            }
                          </div>
                        `
                        : ""
                    }
                  </div>
                </article>
              `;
            })
            .join("")
        : `<div class="empty-state" style="margin-bottom:2rem;">${
            isOwnProfile
              ? "Você ainda não adicionou leituras pessoais à sua estante. Clique em <strong>+ Adicionar leitura feita</strong> para registrar seus livros."
              : `${escapeHtml(profile.display_name)} ainda não adicionou leituras pessoais à estante.`
          }</div>`;

      app.innerHTML = `
        <div class="back-row">
          <button type="button" class="btn btn-outline btn-sm" id="btnBackFromProfile">← Voltar à estante do clube</button>
          ${
            isOwnProfile
              ? `
                <div style="display:flex; gap:0.5rem; flex-wrap:wrap;">
                  <button type="button" class="btn btn-outline btn-sm" id="btnEditProfile">Editar meu perfil</button>
                  <button type="button" class="btn btn-primary btn-sm" id="btnAddUserBook">+ Adicionar leitura feita</button>
                </div>
              `
              : ""
          }
        </div>

        <section class="profile-card">
          <div class="profile-id">
            <div class="avatar lg">${escapeHtml(getInitials(profile.display_name))}</div>
            <div>
              <h1 style="display:flex; align-items:center; flex-wrap:wrap; gap:0.25rem;">${escapeHtml(profile.display_name)}${renderInlinePrimaryCoin(profile.id, true)} ${isModerator(profile) ? `<span class="mod-tag">Moderador</span>` : ""}</h1>
              <p style="color:var(--ink-muted); margin-top:0.25rem; max-width:520px;">
                ${profile.bio ? escapeHtml(profile.bio) : "Leitor(a) participante do Clube de Resenhas."}
              </p>
              ${profilePills.length ? `<div class="profile-meta-pills">${profilePills.join("")}</div>` : ""}
            </div>
          </div>
          <div class="detail-stats" style="margin-top:0; padding-top:0; border-top:none;">
            <div class="stat-box">
              <div class="stat-label">Leituras pessoais</div>
              <div class="stat-value">${personalBooks.length}</div>
            </div>
            <div class="stat-box">
              <div class="stat-label">Páginas lidas</div>
              <div class="stat-value">${totalPersonalPages}</div>
            </div>
            <div class="stat-box">
              <div class="stat-label">Avaliações no clube</div>
              <div class="stat-value">${userRatings.length}</div>
            </div>
            <div class="stat-box">
              <div class="stat-label">Média no clube</div>
              <div class="stat-value">${avgGiven}</div>
            </div>
          </div>
        </section>

        ${(() => {
          const earnedCoins = getUserEarnedCoins(profile.id);
          const featuredCoins = getUserFeaturedCoins(profile.id);
          return `
            <section class="profile-coins-card" id="btnOpenCoinsModal" role="button" tabindex="0" aria-label="Abrir todas as moedas conquistadas">
              <div class="profile-coins-header">
                <div class="profile-coins-title-wrap">
                  <h2 class="profile-coins-title">Moedas conquistadas</h2>
                  <span class="profile-coins-count">${earnedCoins.length} ${earnedCoins.length === 1 ? "moeda" : "moedas"}</span>
                </div>
                <div style="display:flex; align-items:center; gap:0.55rem;">
                  ${
                    isOwnProfile && earnedCoins.length
                      ? `<button type="button" class="btn btn-outline btn-sm" id="btnEditCoinsShowcase">Editar destaques</button>`
                      : ""
                  }
                  <span class="profile-coins-cta">Ver todas →</span>
                </div>
              </div>
              ${
                featuredCoins.length
                  ? `
                    <div class="coins-showcase-row">
                      ${featuredCoins
                        .map(
                          (cb, idx) => `
                            <div class="coin-showcase-item ${idx === 0 ? "is-primary" : ""}" title="${escapeHtml(getCoinTooltipPlain(cb))}">
                              ${renderCoinVisual(cb)}
                              ${getCoinTooltipHtml(cb)}
                            </div>
                          `
                        )
                        .join("")}
                    </div>
                  `
                  : `<p style="font-size:0.86rem; color:var(--ink-muted); margin:0;">${
                      isOwnProfile
                        ? "Nenhuma moeda conquistada ainda. Clique em Participar no livro em destaque do Clube 2027!"
                        : `${escapeHtml(profile.display_name)} ainda não conquistou moedas no clube.`
                    }</p>`
              }
            </section>
          `;
        })()}

        <section style="margin-bottom:2rem;">
          <div class="section-header-row">
            <div>
              <h2 class="panel-title">Estante pessoal de ${escapeHtml(profile.display_name)}</h2>
              <p style="font-size:0.86rem; color:var(--ink-muted);">Leituras registradas no perfil (independentes da estante principal do clube).</p>
            </div>
            ${isOwnProfile ? `<button type="button" class="btn btn-primary btn-sm" id="btnAddUserBookInline">+ Adicionar leitura feita</button>` : ""}
          </div>
          ${personalBooks.length ? `<div class="personal-shelf-grid">${personalBooksHtml}</div>` : personalBooksHtml}
        </section>

        <section>
          <h2 class="panel-title" style="margin-bottom:0.85rem;">Avaliações e resenhas no clube</h2>
          <div class="profile-review-list">${entriesHtml}</div>
        </section>
      `;

      document.getElementById("btnBackFromProfile").addEventListener("click", () => {
        state.view = "catalog";
        render();
      });

      const editProfBtn = document.getElementById("btnEditProfile");
      if (editProfBtn) editProfBtn.addEventListener("click", openEditProfileModal);

      const coinsCardBtn = document.getElementById("btnOpenCoinsModal");
      if (coinsCardBtn) {
        coinsCardBtn.addEventListener("click", () => openCoinsModal(profile.id, false));
        coinsCardBtn.addEventListener("keydown", (e) => {
          if (e.key === "Enter" || e.key === " ") {
            e.preventDefault();
            openCoinsModal(profile.id, false);
          }
        });
      }

      const editCoinsBtn = document.getElementById("btnEditCoinsShowcase");
      if (editCoinsBtn) {
        editCoinsBtn.addEventListener("click", (e) => {
          e.stopPropagation();
          openCoinsModal(profile.id, true);
        });
      }

      const addUbBtn = document.getElementById("btnAddUserBook");
      if (addUbBtn) addUbBtn.addEventListener("click", () => openUserBookModal(null));

      const addUbInlineBtn = document.getElementById("btnAddUserBookInline");
      if (addUbInlineBtn) addUbInlineBtn.addEventListener("click", () => openUserBookModal(null));

      app.querySelectorAll("[data-recommend-ub]").forEach((btn) => {
        btn.addEventListener("click", () => {
          const found = personalBooks.find((b) => b.id === btn.dataset.recommendUb);
          if (found) handleRecommendFromProfile(found, btn);
        });
      });

      app.querySelectorAll("[data-edit-ub]").forEach((btn) => {
        btn.addEventListener("click", () => {
          const found = personalBooks.find((b) => b.id === btn.dataset.editUb);
          if (found) openUserBookModal(found);
        });
      });

      app.querySelectorAll("[data-ask-del-ub]").forEach((btn) => {
        btn.addEventListener("click", () => {
          state.confirmDeleteUserBookId = btn.dataset.askDelUb;
          render();
        });
      });

      app.querySelectorAll("[data-cancel-del-ub]").forEach((btn) => {
        btn.addEventListener("click", () => {
          state.confirmDeleteUserBookId = null;
          render();
        });
      });

      app.querySelectorAll("[data-confirm-del-ub]").forEach((btn) => {
        btn.addEventListener("click", () => handleDeleteUserBook(btn.dataset.confirmDelUb));
      });

      app.querySelectorAll("[data-go-book]").forEach((btn) => {
        btn.addEventListener("click", () => {
          state.view = "book";
          state.activeBookId = btn.dataset.goBook;
          render();
          window.scrollTo({ top: 0, behavior: "smooth" });
        });
      });
    }

    function render() {
      renderHeader();
      if (state.view === "book") {
        renderBookDetail();
      } else if (state.view === "profile") {
        renderProfile();
      } else {
        renderCatalog();
      }
    }

    /* ================= EVENTOS GLOBAIS ================= */
    document.getElementById("btnHome").addEventListener("click", () => {
      state.view = "catalog";
      state.activeTab = "club";
      render();
    });

    document.querySelectorAll("[data-main-tab]").forEach((btn) => {
      btn.addEventListener("click", () => {
        state.activeTab = btn.dataset.mainTab;
        state.view = "catalog";
        state.search = "";
        render();
        window.scrollTo({ top: 0, behavior: "smooth" });
      });
    });

    document.getElementById("btnQuickMod").addEventListener("click", () => {
      if (USE_SUPABASE) return;
      state.data.currentUserId = "u_mod";
      saveDemoState();
      showToast("Modo Moderador ativado — você pode adicionar e editar livros.");
      render();
    });

    document.getElementById("btnQuickReader").addEventListener("click", () => {
      if (USE_SUPABASE) return;
      state.data.currentUserId = "u_clara";
      saveDemoState();
      showToast("Logado como Clara Mendes (leitora comum).");
      render();
    });

    document.getElementById("closeLoginModal").addEventListener("click", () => closeModal("loginModal"));
    document.getElementById("closeBookModal").addEventListener("click", () => closeModal("bookModal"));
    document.getElementById("closeProfileModal").addEventListener("click", () => closeModal("profileModal"));
    document.getElementById("closeUserBookModal").addEventListener("click", () => closeModal("userBookModal"));
    document.getElementById("closeRecBookModal").addEventListener("click", () => closeModal("recBookModal"));
    document.getElementById("closeStartDateModal").addEventListener("click", () => closeModal("startDateModal"));
    document.getElementById("closeReadingStatusModal").addEventListener("click", () => closeModal("readingStatusModal"));
    document.getElementById("closeScheduleModal").addEventListener("click", () => closeModal("scheduleModal"));
    document.getElementById("closeCoinConfigModal").addEventListener("click", () => closeModal("coinConfigModal"));
    document.getElementById("closeCoinsModal").addEventListener("click", () => closeModal("coinsModal"));
    document.getElementById("closeAnnouncementModal").addEventListener("click", () => closeModal("announcementModal"));
    document.getElementById("closeAnnouncementHistoryModal").addEventListener("click", () => closeModal("announcementHistoryModal"));

    ["loginModal", "bookModal", "profileModal", "userBookModal", "recBookModal", "startDateModal", "readingStatusModal", "scheduleModal", "coinConfigModal", "coinsModal", "announcementModal", "announcementHistoryModal"].forEach((id) => {
      document.getElementById(id).addEventListener("click", (e) => {
        if (e.target.id === id) closeModal(id);
      });
    });

    document.querySelectorAll("[data-auth-mode]").forEach((btn) => {
      btn.addEventListener("click", () => setAuthMode(btn.dataset.authMode));
    });
    document.getElementById("loginForm").addEventListener("submit", handleLoginSubmit);
    document.getElementById("bookForm").addEventListener("submit", handleSaveBook);
    document.getElementById("profileForm").addEventListener("submit", handleSaveProfile);
    document.getElementById("userBookForm").addEventListener("submit", handleSaveUserBook);
    document.getElementById("recBookForm").addEventListener("submit", handleSaveRecBook);

    document.getElementById("btnUseTodayDate").addEventListener("click", () => {
      const bookId = document.getElementById("startDateBookId").value;
      const today = getTodayISO();
      document.getElementById("startDateInput").value = today;
      saveBookStartDate(bookId, today);
    });

    document.getElementById("btnClearStartDate").addEventListener("click", () => {
      const bookId = document.getElementById("startDateBookId").value;
      saveBookStartDate(bookId, null);
    });

    document.getElementById("startDateForm").addEventListener("submit", (e) => {
      e.preventDefault();
      const bookId = document.getElementById("startDateBookId").value;
      const val = document.getElementById("startDateInput").value || null;
      saveBookStartDate(bookId, val);
    });

    document.getElementById("btnClearReadingStatus").addEventListener("click", () => {
      const bookId = document.getElementById("readingStatusBookId").value;
      saveBookReadingStatus(bookId, "");
    });

    document.getElementById("readingStatusForm").addEventListener("submit", (e) => {
      e.preventDefault();
      const bookId = document.getElementById("readingStatusBookId").value;
      const val = document.getElementById("readingStatusInput").value;
      saveBookReadingStatus(bookId, val);
    });

    document.getElementById("scheduleForm").addEventListener("submit", handleSaveSchedule);
    document.getElementById("coinConfigForm").addEventListener("submit", handleSaveCoinConfig);
    document.getElementById("coinConfigImageUrl").addEventListener("input", updateCoinConfigPreview);
    document.getElementById("coinConfigName").addEventListener("input", updateCoinConfigPreview);

    document.getElementById("searchInput").addEventListener("input", (e) => {
      state.search = e.target.value;
      if (state.view === "catalog") renderCatalog();
    });

    document.getElementById("sortSelect").addEventListener("change", (e) => {
      state.sort = e.target.value;
      if (state.view === "catalog") renderCatalog();
    });

    document.getElementById("announcementForm").addEventListener("submit", handleSaveAnnouncement);
    document.getElementById("announcementHasCoin").addEventListener("change", (e) => {
      document.getElementById("announcementCoinFields").style.display = e.target.checked ? "block" : "none";
      updateAnnouncementCoinPreview();
    });
    document.getElementById("announcementCoinImage").addEventListener("input", updateAnnouncementCoinPreview);
    document.getElementById("announcementCoinName").addEventListener("input", updateAnnouncementCoinPreview);
    document.querySelectorAll("[data-ann-preset]").forEach((btn) => {
      btn.addEventListener("click", () => {
        const hours = Number(btn.dataset.annPreset) || 24;
        const target = new Date(Date.now() + hours * 60 * 60 * 1000);
        document.getElementById("announcementExpiresInput").value = toLocalDatetimeInputValue(target);
      });
    });

    /* ================= INICIALIZAÇÃO ================= */
    async function boot() {
      if (USE_SUPABASE) {
        const banner = document.getElementById("demoBanner");
        if (banner) banner.style.display = "none";
        setAuthMode("login");
        await initSupabase();
      } else {
        loadDemoState();
      }
      render();
    }

    boot();
  </script>
</body>
</html>
