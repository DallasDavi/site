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

    /* Destaque do Clube (linha inteira) e Cadeado de Bloqueio */
    .featured-book-banner {
      background: var(--surface);
      border: 1.5px solid var(--accent);
      border-radius: var(--radius);
      box-shadow: var(--shadow-lg);
      overflow: hidden;
      display: grid;
      grid-template-columns: minmax(260px, 340px) 1fr;
      margin-bottom: 1.5rem;
      cursor: pointer;
      transition: transform 0.15s, box-shadow 0.15s;
    }

    .featured-book-banner:hover {
      transform: translateY(-2px);
    }

    .featured-book-cover {
      min-height: 250px;
      position: relative;
      display: flex;
      align-items: flex-end;
      padding: 1.1rem;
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
      padding: 1.45rem 1.65rem;
      display: flex;
      flex-direction: column;
      gap: 0.6rem;
    }

    .featured-badge-row {
      display: flex;
      align-items: center;
      gap: 0.5rem;
      flex-wrap: wrap;
    }

    .featured-pill {
      display: inline-flex;
      align-items: center;
      gap: 0.35rem;
      background: var(--accent);
      color: #fff;
      font-size: 0.76rem;
      font-weight: 700;
      letter-spacing: 0.03em;
      text-transform: uppercase;
      padding: 0.25rem 0.65rem;
      border-radius: 999px;
    }

    .locked-pill {
      display: inline-flex;
      align-items: center;
      gap: 0.3rem;
      background: rgba(31, 28, 24, 0.1);
      color: var(--ink-soft);
      font-size: 0.76rem;
      font-weight: 600;
      padding: 0.24rem 0.6rem;
      border-radius: 999px;
    }

    .featured-book-title {
      font-family: var(--font-serif);
      font-size: 1.7rem;
      line-height: 1.2;
      color: var(--ink);
    }

    .featured-book-synopsis {
      font-size: 0.96rem;
      color: var(--ink-soft);
      line-height: 1.6;
      margin-top: 0.15rem;
    }

    .featured-book-footer {
      margin-top: auto;
      padding-top: 0.85rem;
      border-top: 1px solid var(--border);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 0.75rem;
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
      gap: 0.35rem;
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
          <span class="brand-sub">Avaliações de 0 a 11 e debates literários</span>
        </span>
      </button>

      <nav class="nav-actions" id="navActions"></nav>
    </div>
  </header>

  <!-- Abas principais: Clube e Recomendações -->
  <nav class="main-tabs-bar" aria-label="Seções principais">
    <div class="main-tabs-inner" id="mainTabsInner">
      <button type="button" class="main-tab-btn active" id="tabClub" data-main-tab="club">
        Clube <span class="tab-count" id="tabClubCount">0</span>
      </button>
      <button type="button" class="main-tab-btn" id="tabRecs" data-main-tab="recommendations">
        Recomendações <span class="tab-count" id="tabRecsCount">0</span>
      </button>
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
            <span>Colocar este livro em destaque no topo do Clube</span>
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

  <div class="toast" id="toast" role="status" aria-live="polite"></div>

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
      activeTab: "club", // 'club' | 'recommendations'
      replyingToId: null,
      replyingRootId: null,
      replyingToName: "",
      confirmDeleteBookId: null,
      confirmDeleteUserBookId: null,
      authMode: "login",
      supabase: null,
      authUser: null,
      data: USE_SUPABASE
        ? { currentUserId: null, profiles: [], books: [], ratings: [], comments: [], userBooks: [] }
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
      const [booksRes, profilesRes, ratingsRes, commentsRes, userBooksRes] = await Promise.all([
        state.supabase.from("books").select("*").order("created_at", { ascending: false }),
        state.supabase.from("profiles").select("*"),
        state.supabase.from("ratings").select("*"),
        state.supabase.from("comments").select("*").order("created_at", { ascending: true }),
        state.supabase.from("user_books").select("*").order("created_at", { ascending: false })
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
        synopsis: document.getElementById("bookSynopsis").value.trim(),
        is_locked: document.getElementById("bookIsLocked").checked,
        is_featured: document.getElementById("bookIsFeatured").checked
      };

      if (!payload.title || !payload.author || !payload.synopsis) return;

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
        const { error } = await state.supabase
          .from("books")
          .update({ is_featured: nextFeatured })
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
        }
        book.is_featured = nextFeatured;
        saveDemoState();
      }

      showToast(nextFeatured ? "Livro colocado em destaque no topo do Clube!" : "Destaque removido.");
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
      document.getElementById("bookSynopsis").value = book ? book.synopsis : "";
      document.getElementById("bookIsLocked").checked = book ? Boolean(book.is_locked) : true;
      document.getElementById("bookIsFeatured").checked = book ? Boolean(book.is_featured) : false;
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

      // Atualizar abas principais (Clube / Recomendações)
      const clubCount = state.data.books.filter((b) => (b.section || "club") === "club").length;
      const recsCount = state.data.books.filter((b) => b.section === "recommendations").length;
      const tabClub = document.getElementById("tabClub");
      const tabRecs = document.getElementById("tabRecs");
      if (tabClub && tabRecs) {
        tabClub.classList.toggle("active", state.view === "catalog" && state.activeTab === "club");
        tabRecs.classList.toggle("active", state.view === "catalog" && state.activeTab === "recommendations");
        document.getElementById("tabClubCount").textContent = clubCount;
        document.getElementById("tabRecsCount").textContent = recsCount;
      }
    }

    function renderCatalog() {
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

      const featuredBook = !isRecsTab ? books.find((b) => Boolean(b.is_featured)) : null;
      const gridBooks = featuredBook ? books.filter((b) => b.id !== featuredBook.id) : books;

      let featuredHtml = "";
      if (featuredBook) {
        const fStats = getBookStats(featuredBook.id);
        const fAvgLabel = fStats.avg !== null ? `${fStats.avg.toFixed(1)} / 11` : "Sem notas";
        const fPerfect = fStats.avg !== null && fStats.avg >= 10.5;
        const fLocked = isBookLocked(featuredBook);
        featuredHtml = `
          <article class="featured-book-banner ${fLocked ? "is-locked" : ""}" data-open-book="${escapeHtml(featuredBook.id)}">
            <div class="featured-book-cover" style="${coverStyle(featuredBook)}">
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
                <div style="display:flex; gap:1rem; font-size:0.85rem; color:var(--ink-muted);">
                  <span>${fStats.count} ${fStats.count === 1 ? "avaliação" : "avaliações"}</span>
                  <span>${fStats.commentsCount} ${fStats.commentsCount === 1 ? "comentário" : "comentários"}</span>
                </div>
                <div style="display:flex; gap:0.45rem; flex-wrap:wrap; align-items:center;">
                  ${
                    mod
                      ? `
                        <button type="button" class="btn btn-outline btn-sm" data-toggle-lock="${escapeHtml(featuredBook.id)}">${fLocked ? "🔓 Desbloquear" : "🔒 Bloquear"}</button>
                        <button type="button" class="btn btn-ghost btn-sm" data-toggle-featured="${escapeHtml(featuredBook.id)}">Remover destaque</button>
                      `
                      : ""
                  }
                  <button type="button" class="btn btn-primary btn-sm" data-open-book="${escapeHtml(featuredBook.id)}">${fLocked ? "Ver detalhes" : "Abrir discussão"}</button>
                </div>
              </div>
            </div>
          </article>
        `;
      }

      const cardsHtml = gridBooks.length
        ? gridBooks
            .map((book) => {
              const stats = getBookStats(book.id);
              const avgLabel = stats.avg !== null ? `${stats.avg.toFixed(1)} / 11` : "Sem notas";
              const isPerfect = stats.avg !== null && stats.avg >= 10.5;
              const locked = isBookLocked(book);
              return `
                <article class="book-card ${locked ? "is-locked" : ""}" data-open-book="${escapeHtml(book.id)}">
                  <div class="book-cover-banner" style="${coverStyle(book)}">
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
                          </div>
                        `
                        : ""
                    }
                  </div>
                </article>
              `;
            })
            .join("")
        : featuredBook
          ? ""
          : `<div class="empty-state">${
              query
                ? "Nenhum livro encontrado com esse filtro."
                : isRecsTab
                  ? "Ainda não há recomendações publicadas. Seja o primeiro a recomendar um livro!"
                  : "Nenhum livro publicado no Clube ainda."
            }</div>`;

      app.innerHTML = `
        <section class="catalog-header">
          <div>
            <h1>${isRecsTab ? "Recomendações dos leitores" : "Clube — Estante em discussão"}</h1>
            <p>${
              isRecsTab
                ? "Sugestões de leitura enviadas pela comunidade. Recomende um livro, dê sua nota de 0 a 11 e converse nos comentários."
                : "Escolha um livro publicado pela moderação, dê sua nota de 0 a 11 e compartilhe sua resenha com outros leitores."
            }</p>
          </div>
          ${
            isRecsTab
              ? `<button type="button" class="btn btn-primary" id="btnAddRecHero">+ Recomendar livro</button>`
              : mod
                ? `<button type="button" class="btn btn-mod" id="btnAddBookHero">+ Publicar novo livro</button>`
                : ""
          }
        </section>

        <section class="filters-bar">
          <input class="input search-input" type="search" id="searchInput" placeholder="Buscar por título, autor ou gênero..." value="${escapeHtml(state.search)}" />
          <select class="select sort-select" id="sortSelect" aria-label="Ordenar livros">
            <option value="recent" ${state.sort === "recent" ? "selected" : ""}>Mais recentes</option>
            <option value="rating" ${state.sort === "rating" ? "selected" : ""}>Melhor avaliados (0–11)</option>
            <option value="comments" ${state.sort === "comments" ? "selected" : ""}>Mais debatidos</option>
          </select>
        </section>

        ${featuredHtml}
        ${cardsHtml ? `<section class="books-grid">${cardsHtml}</section>` : ""}
      `;

      const addHero = document.getElementById("btnAddBookHero");
      if (addHero) addHero.addEventListener("click", () => openAddBookModal());

      const addRecHero = document.getElementById("btnAddRecHero");
      if (addRecHero) addRecHero.addEventListener("click", () => openRecBookModal(null));

      const searchInput = document.getElementById("searchInput");
      searchInput.addEventListener("input", (e) => {
        state.search = e.target.value;
        renderCatalog();
        const fresh = document.getElementById("searchInput");
        fresh.focus();
        fresh.setSelectionRange(fresh.value.length, fresh.value.length);
      });

      document.getElementById("sortSelect").addEventListener("change", (e) => {
        state.sort = e.target.value;
        renderCatalog();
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
                                <span class="user-name">${escapeHtml(repAuthor.display_name)}</span>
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
                        <span class="user-name">${escapeHtml(author.display_name)}</span>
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
                    <button type="button" class="btn btn-outline btn-sm" id="btnToggleLockDetail">${locked ? "🔓 Desbloquear" : "🔒 Bloquear"}</button>
                    <button type="button" class="btn btn-outline btn-sm" id="btnToggleFeaturedDetail">${book.is_featured ? "★ Remover destaque" : "★ Destacar"}</button>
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
          <button type="button" class="btn btn-outline btn-sm" id="btnBackCatalog">← Voltar para ${isRecBook ? "Recomendações" : "o Clube"}</button>
          ${modControlsHtml}
        </div>

        <section class="detail-hero">
          <div class="detail-cover" style="${coverStyle(book)}">${locked ? lockOverlayHtml() : ""}
            <span class="detail-cover-label">${escapeHtml(book.genre || "Literatura")}</span>
          </div>
          <div class="detail-info">
            <div>
              <span class="mod-tag">Publicado pela moderação</span>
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

      const lockDetailBtn = document.getElementById("btnToggleLockDetail");
      if (lockDetailBtn) lockDetailBtn.addEventListener("click", () => handleToggleLock(book.id));

      const featDetailBtn = document.getElementById("btnToggleFeaturedDetail");
      if (featDetailBtn) featDetailBtn.addEventListener("click", () => handleToggleFeatured(book.id));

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
              <h1>${escapeHtml(profile.display_name)} ${isModerator(profile) ? `<span class="mod-tag">Moderador</span>` : ""}</h1>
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

    ["loginModal", "bookModal", "profileModal", "userBookModal", "recBookModal"].forEach((id) => {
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
