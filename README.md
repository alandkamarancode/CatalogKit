[index (5).html](https://github.com/user-attachments/files/28751948/index.5.html)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CatalogKit</title>

  <!-- PWA / browser chrome colour (matches --clr-bg) -->
  <meta name="theme-color" content="#F7F4F0" />

  <!-- Open Graph — populated by JS once store name is loaded -->
  <meta property="og:type"        content="website" />
  <meta property="og:title"       content="CatalogKit — Browse Our Collection" id="og-title" />
  <meta property="og:description" content="Browse our latest clothing collection and order directly via WhatsApp." id="og-description" />
  <meta property="og:url"         content="" id="og-url" />

  <!-- Inline SVG favicon — tiny shopping bag in terracotta -->
  <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 32 32'%3E%3Crect width='32' height='32' rx='6' fill='%23F7F4F0'/%3E%3Cpath d='M10 13h12l-1.5 10h-9L10 13z' fill='%23C4593A'/%3E%3Cpath d='M13 13c0-1.66 1.34-3 3-3s3 1.34 3 3' fill='none' stroke='%23C4593A' stroke-width='1.8' stroke-linecap='round'/%3E%3C/svg%3E" />

  <!--
    CatalogKit — single-file clothing catalog
    Phase 8: Polish & Share (+ P2 Accessibility)
    ────────────────────────────────────────────────────────────────────────────
    Phases 1–8 complete.

    Views:   #catalog (default, customer-facing)
             #admin   (owner, PIN-gated)
    Storage: localStorage only
    No frameworks, no CDN JS — Google Fonts only
  -->

  <!-- Google Fonts: Playfair Display (display) + DM Sans (body) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet" />

  <style>
    /* ═══════════════════════════════════════════
       DESIGN TOKENS — edit here to retheme
       ═══════════════════════════════════════════ */
    :root {
      /* Palette — warm editorial neutrals + clay accent */
      --clr-bg:         #F7F4F0;
      --clr-surface:    #FFFFFF;
      --clr-surface-2:  #F0EBE3;
      --clr-border:     #E2D9CE;
      --clr-text:       #1A1510;
      --clr-text-muted: #7A6E64;
      --clr-accent:     #C4593A;   /* clay / terracotta */
      --clr-accent-dk:  #A03A20;
      --clr-accent-lt:  #F5E6E0;
      --clr-admin-bar:  #1A1510;   /* dark bar for admin header */
      --clr-white:      #FFFFFF;
      --clr-success:    #3A7A5C;
      --clr-danger:     #C4593A;

      /* Typography */
      --font-display: 'Playfair Display', Georgia, serif;
      --font-body:    'DM Sans', system-ui, sans-serif;

      /* Spacing scale */
      --sp-1:  4px;
      --sp-2:  8px;
      --sp-3:  12px;
      --sp-4:  16px;
      --sp-5:  20px;
      --sp-6:  24px;
      --sp-8:  32px;
      --sp-10: 40px;
      --sp-12: 48px;

      /* Radii */
      --r-sm: 4px;
      --r-md: 8px;
      --r-lg: 14px;
      --r-xl: 20px;

      /* Shadows */
      --shadow-card: 0 2px 12px rgba(26,21,16,.07), 0 1px 3px rgba(26,21,16,.05);
      --shadow-modal: 0 8px 40px rgba(26,21,16,.18), 0 2px 8px rgba(26,21,16,.08);

      /* Transitions */
      --transition: 200ms ease;
    }

    /* ═══════════════════════════════════════════
       RESET & BASE
       ═══════════════════════════════════════════ */
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    html { font-size: 16px; -webkit-text-size-adjust: 100%; }

    body {
      font-family: var(--font-body);
      font-size: 15px;
      line-height: 1.55;
      color: var(--clr-text);
      background: var(--clr-bg);
      min-height: 100dvh;
    }

    img { display: block; max-width: 100%; }
    button { cursor: pointer; font-family: inherit; }
    input, select, textarea { font-family: inherit; font-size: inherit; }

    /* ═══════════════════════════════════════════
       UTILITY CLASSES
       ═══════════════════════════════════════════ */
    .hidden { display: none !important; }
    .sr-only {
      position: absolute; width: 1px; height: 1px;
      overflow: hidden; clip: rect(0,0,0,0); white-space: nowrap;
    }

    /* ═══════════════════════════════════════════
       TOP-LEVEL VIEWS — only one visible at a time
       ═══════════════════════════════════════════ */
    #view-catalog,
    #view-admin { width: 100%; }

    /* ═══════════════════════════════════════════
       CATALOG HEADER
       ═══════════════════════════════════════════ */
    .catalog-header {
      background: var(--clr-surface);
      border-bottom: 1px solid var(--clr-border);
      padding: var(--sp-4) var(--sp-4);
      display: flex;
      align-items: center;
      justify-content: space-between;
      position: sticky;
      top: 0;
      z-index: 100;
    }

    .catalog-header__logo {
      font-family: var(--font-display);
      font-size: 1.35rem;
      font-weight: 700;
      color: var(--clr-text);
      letter-spacing: -.01em;
      /* will be replaced by js with actual store name */
    }

    .catalog-header__logo em {
      font-style: italic;
      color: var(--clr-accent);
    }

    /* Secret admin link — tiny, unobtrusive */
    .catalog-header__admin-link {
      font-size: 11px;
      color: var(--clr-text-muted);
      text-decoration: none;
      padding: var(--sp-1) var(--sp-2);
      border-radius: var(--r-sm);
      transition: color var(--transition), background var(--transition);
      letter-spacing: .03em;
      text-transform: uppercase;
    }
    .catalog-header__admin-link:hover {
      color: var(--clr-text);
      background: var(--clr-surface-2);
    }

    /* ═══════════════════════════════════════════
       CATALOG BODY (product grid will go here)
       ═══════════════════════════════════════════ */
    .catalog-body {
      padding: var(--sp-6) var(--sp-4);
      max-width: 960px;
      margin: 0 auto;
    }

    /* Empty-state placeholder (Phase 1) */
    .catalog-empty {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: var(--sp-12) var(--sp-4);
      text-align: center;
      gap: var(--sp-4);
      min-height: 40vh;
    }

    .catalog-empty__icon {
      width: 64px;
      height: 64px;
      background: var(--clr-surface-2);
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 28px;
    }

    .catalog-empty__title {
      font-family: var(--font-display);
      font-size: 1.4rem;
      color: var(--clr-text);
    }

    .catalog-empty__sub {
      font-size: 14px;
      color: var(--clr-text-muted);
      max-width: 260px;
      line-height: 1.6;
    }

    /* ═══════════════════════════════════════════
       ADMIN HEADER BAR
       ═══════════════════════════════════════════ */
    .admin-header {
      background: var(--clr-admin-bar);
      color: var(--clr-white);
      padding: var(--sp-4) var(--sp-4);
      display: flex;
      align-items: center;
      justify-content: space-between;
      position: sticky;
      top: 0;
      z-index: 100;
    }

    .admin-header__title {
      font-family: var(--font-display);
      font-size: 1.1rem;
      font-weight: 700;
      letter-spacing: -.01em;
    }

    .admin-header__title span {
      font-style: italic;
      color: var(--clr-accent);
    }

    .admin-header__back {
      background: transparent;
      border: 1px solid rgba(255,255,255,.2);
      color: var(--clr-white);
      font-size: 13px;
      padding: var(--sp-1) var(--sp-3);
      border-radius: var(--r-sm);
      transition: background var(--transition), border-color var(--transition);
      letter-spacing: .02em;
    }
    .admin-header__back:hover {
      background: rgba(255,255,255,.1);
      border-color: rgba(255,255,255,.4);
    }

    /* ═══════════════════════════════════════════
       ADMIN BODY (product list + settings will go here)
       ═══════════════════════════════════════════ */
    .admin-body {
      padding: var(--sp-6) var(--sp-4);
      max-width: 720px;
      margin: 0 auto;
    }

    /* Section headings inside admin */
    .admin-section-title {
      font-family: var(--font-display);
      font-size: 1.15rem;
      font-weight: 700;
      margin-bottom: var(--sp-4);
      padding-bottom: var(--sp-3);
      border-bottom: 1px solid var(--clr-border);
      letter-spacing: -.01em;
    }

    /* Placeholder admin content card */
    .admin-placeholder {
      background: var(--clr-surface);
      border: 1px solid var(--clr-border);
      border-radius: var(--r-lg);
      padding: var(--sp-8);
      text-align: center;
      color: var(--clr-text-muted);
      font-size: 14px;
      line-height: 1.7;
    }
    .admin-placeholder strong { color: var(--clr-text); font-weight: 600; }

    /* ═══════════════════════════════════════════
       PIN GATE OVERLAY
       ═══════════════════════════════════════════ */
    #pin-overlay {
      position: fixed;
      inset: 0;
      background: rgba(26,21,16,.55);
      backdrop-filter: blur(6px);
      -webkit-backdrop-filter: blur(6px);
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 999;
      padding: var(--sp-4);
      animation: fadeIn 160ms ease;
    }

    @keyframes fadeIn {
      from { opacity: 0; }
      to   { opacity: 1; }
    }

    .pin-card {
      background: var(--clr-surface);
      border-radius: var(--r-xl);
      padding: var(--sp-8) var(--sp-6);
      max-width: 340px;
      width: 100%;
      box-shadow: var(--shadow-modal);
      animation: slideUp 200ms cubic-bezier(.22,.68,0,1.2);
      text-align: center;
    }

    @keyframes slideUp {
      from { opacity: 0; transform: translateY(20px) scale(.97); }
      to   { opacity: 1; transform: translateY(0) scale(1); }
    }

    .pin-card__lock {
      width: 52px;
      height: 52px;
      background: var(--clr-surface-2);
      border-radius: 50%;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-size: 24px;
      margin-bottom: var(--sp-5);
    }

    .pin-card__title {
      font-family: var(--font-display);
      font-size: 1.35rem;
      font-weight: 700;
      color: var(--clr-text);
      margin-bottom: var(--sp-2);
    }

    .pin-card__sub {
      font-size: 13px;
      color: var(--clr-text-muted);
      margin-bottom: var(--sp-6);
    }

    /* PIN dots display */
    .pin-dots {
      display: flex;
      justify-content: center;
      gap: var(--sp-3);
      margin-bottom: var(--sp-6);
    }

    .pin-dot {
      width: 14px;
      height: 14px;
      border-radius: 50%;
      border: 2px solid var(--clr-border);
      background: transparent;
      transition: background var(--transition), border-color var(--transition), transform 120ms ease;
    }

    .pin-dot.filled {
      background: var(--clr-accent);
      border-color: var(--clr-accent);
      transform: scale(1.15);
    }

    .pin-dot.error {
      background: transparent;
      border-color: var(--clr-danger);
      animation: shake 300ms ease;
    }

    @keyframes shake {
      0%,100% { transform: translateX(0); }
      20%      { transform: translateX(-5px); }
      40%      { transform: translateX(5px); }
      60%      { transform: translateX(-4px); }
      80%      { transform: translateX(4px); }
    }

    /* PIN numpad */
    .pin-numpad {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: var(--sp-2);
      margin-bottom: var(--sp-4);
    }

    .pin-btn {
      background: var(--clr-surface-2);
      border: 1px solid var(--clr-border);
      border-radius: var(--r-md);
      padding: var(--sp-4);
      font-size: 1.15rem;
      font-weight: 500;
      color: var(--clr-text);
      transition: background var(--transition), transform 80ms ease, border-color var(--transition);
      user-select: none;
      -webkit-tap-highlight-color: transparent;
      min-height: 56px;
    }

    .pin-btn:hover  { background: var(--clr-border); }
    .pin-btn:active { transform: scale(.94); background: var(--clr-border); }

    .pin-btn--clear {
      font-size: 13px;
      color: var(--clr-text-muted);
      font-weight: 400;
    }

    .pin-btn--zero { grid-column: 2; }

    .pin-btn--del {
      font-size: 18px;
      color: var(--clr-text-muted);
    }

    .pin-error-msg {
      font-size: 13px;
      color: var(--clr-danger);
      min-height: 18px;
      margin-top: -8px;  /* literal: CSS cannot negate a custom property with -var() */
    }

    .pin-cancel-link {
      display: inline-block;
      margin-top: var(--sp-5);
      font-size: 13px;
      color: var(--clr-text-muted);
      text-decoration: none;
      transition: color var(--transition);
    }
    .pin-cancel-link:hover { color: var(--clr-text); }

    /* ═══════════════════════════════════════════
       BUTTONS (shared component)
       ═══════════════════════════════════════════ */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: var(--sp-2);
      font-family: var(--font-body);
      font-size: 14px;
      font-weight: 500;
      letter-spacing: .01em;
      border-radius: var(--r-md);
      padding: var(--sp-3) var(--sp-5);
      border: none;
      cursor: pointer;
      transition: background var(--transition), transform 80ms ease, box-shadow var(--transition);
      -webkit-tap-highlight-color: transparent;
      text-decoration: none;
    }
    .btn:active { transform: scale(.97); }

    .btn--primary {
      background: var(--clr-accent);
      color: var(--clr-white);
    }
    .btn--primary:hover { background: var(--clr-accent-dk); }

    .btn--secondary {
      background: var(--clr-surface-2);
      color: var(--clr-text);
      border: 1px solid var(--clr-border);
    }
    .btn--secondary:hover { background: var(--clr-border); }

    .btn--ghost {
      background: transparent;
      color: var(--clr-text-muted);
    }
    .btn--ghost:hover { background: var(--clr-surface-2); color: var(--clr-text); }

    .btn--danger {
      background: #FBE9E4;
      color: var(--clr-danger);
      border: 1px solid #F5CFC4;
    }
    .btn--danger:hover { background: #F5CFC4; }

    .btn--full { width: 100%; }

    /* ═══════════════════════════════════════════
       FORM INPUTS (shared)
       ═══════════════════════════════════════════ */
    .field {
      display: flex;
      flex-direction: column;
      gap: var(--sp-1);
      margin-bottom: var(--sp-4);
    }

    .field label {
      font-size: 12px;
      font-weight: 600;
      letter-spacing: .06em;
      text-transform: uppercase;
      color: var(--clr-text-muted);
    }

    .field input,
    .field textarea {
      background: var(--clr-surface);
      border: 1px solid var(--clr-border);
      border-radius: var(--r-md);
      padding: var(--sp-3) var(--sp-4);
      font-size: 15px;
      color: var(--clr-text);
      transition: border-color var(--transition), box-shadow var(--transition);
      width: 100%;
      outline: none;
    }
    .field input:focus,
    .field textarea:focus {
      border-color: var(--clr-accent);
      box-shadow: 0 0 0 3px var(--clr-accent-lt);
    }
    .field textarea { resize: vertical; min-height: 80px; }
    .field .field-hint {
      font-size: 12px;
      color: var(--clr-text-muted);
      line-height: 1.4;
    }

    /* ═══════════════════════════════════════════
       IMAGE UPLOAD AREA
       ═══════════════════════════════════════════ */
    .img-upload {
      border: 2px dashed var(--clr-border);
      border-radius: var(--r-lg);
      padding: var(--sp-6);
      text-align: center;
      cursor: pointer;
      transition: border-color var(--transition), background var(--transition);
      position: relative;
      overflow: hidden;
      min-height: 120px;
      display: flex;
      align-items: center;
      justify-content: center;
      background: var(--clr-surface);
    }
    .img-upload:hover { border-color: var(--clr-accent); background: var(--clr-accent-lt); }

    .img-upload input[type="file"] {
      position: absolute;
      inset: 0;
      opacity: 0;
      cursor: pointer;
      font-size: 0;
    }

    .img-upload__placeholder {
      pointer-events: none;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: var(--sp-2);
    }
    .img-upload__placeholder .icon { font-size: 28px; }
    .img-upload__placeholder p {
      font-size: 13px;
      color: var(--clr-text-muted);
      line-height: 1.4;
    }

    .img-upload__preview {
      width: 100%;
      max-height: 200px;
      object-fit: contain;
      border-radius: var(--r-md);
      pointer-events: none;
    }

    /* ═══════════════════════════════════════════
       ADMIN: ADD / EDIT PRODUCT FORM CARD
       ═══════════════════════════════════════════ */
    .product-form-card {
      background: var(--clr-surface);
      border: 1px solid var(--clr-border);
      border-radius: var(--r-lg);
      padding: var(--sp-6);
      margin-bottom: var(--sp-8);
    }

    .product-form-card__title {
      font-family: var(--font-display);
      font-size: 1.05rem;
      font-weight: 700;
      margin-bottom: var(--sp-5);
      color: var(--clr-text);
    }

    .form-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: var(--sp-4);
    }

    .form-actions {
      display: flex;
      gap: var(--sp-3);
      flex-wrap: wrap;
      margin-top: var(--sp-2);
    }

    /* ═══════════════════════════════════════════
       ADMIN: PRODUCT LIST ROWS
       ═══════════════════════════════════════════ */
    .admin-product-list {
      display: flex;
      flex-direction: column;
      gap: var(--sp-3);
      margin-top: var(--sp-2);
    }

    .admin-product-row {
      background: var(--clr-surface);
      border: 1px solid var(--clr-border);
      border-radius: var(--r-lg);
      padding: var(--sp-4);
      display: flex;
      align-items: center;
      gap: var(--sp-4);
      transition: box-shadow var(--transition);
    }
    .admin-product-row:hover { box-shadow: var(--shadow-card); }

    .admin-product-row__thumb {
      width: 56px;
      height: 56px;
      border-radius: var(--r-md);
      object-fit: cover;
      background: var(--clr-surface-2);
      flex-shrink: 0;
    }
    .admin-product-row__thumb--empty {
      width: 56px;
      height: 56px;
      border-radius: var(--r-md);
      background: var(--clr-surface-2);
      flex-shrink: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 22px;
    }

    .admin-product-row__info {
      flex: 1;
      min-width: 0;
    }
    .admin-product-row__title {
      font-weight: 600;
      font-size: 14px;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
      color: var(--clr-text);
    }
    .admin-product-row__price {
      font-size: 13px;
      color: var(--clr-accent);
      font-weight: 600;
      margin-top: 2px;
    }
    .admin-product-row__sizes {
      font-size: 11px;
      color: var(--clr-text-muted);
      margin-top: 2px;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .admin-product-row__actions {
      display: flex;
      gap: var(--sp-2);
      flex-shrink: 0;
    }

    .admin-product-row__actions .btn {
      padding: var(--sp-2) var(--sp-3);
      font-size: 12px;
    }

    /* Empty state for admin list */
    .admin-empty {
      background: var(--clr-surface);
      border: 1px dashed var(--clr-border);
      border-radius: var(--r-lg);
      padding: var(--sp-8) var(--sp-6);
      text-align: center;
      color: var(--clr-text-muted);
      font-size: 14px;
      line-height: 1.7;
    }
    .admin-empty .icon { font-size: 32px; margin-bottom: var(--sp-3); }

    /* ═══════════════════════════════════════════
       ADMIN: SETTINGS SECTION
       ═══════════════════════════════════════════ */
    .settings-card {
      background: var(--clr-surface);
      border: 1px solid var(--clr-border);
      border-radius: var(--r-lg);
      padding: var(--sp-6);
      margin-top: var(--sp-8);
    }

    .settings-card__title {
      font-family: var(--font-display);
      font-size: 1.05rem;
      font-weight: 700;
      margin-bottom: var(--sp-5);
      padding-bottom: var(--sp-3);
      border-bottom: 1px solid var(--clr-border);
    }

    .settings-save-msg {
      font-size: 13px;
      color: var(--clr-success);
      min-height: 20px;
      margin-top: var(--sp-2);
      font-weight: 500;
    }

    /* ═══════════════════════════════════════════
       CATALOG: PRODUCT GRID
       ═══════════════════════════════════════════ */
    .product-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: var(--sp-4);
    }

    @media (min-width: 640px) {
      .product-grid { grid-template-columns: repeat(3, 1fr); gap: var(--sp-6); }
    }

    @media (min-width: 960px) {
      .product-grid { grid-template-columns: repeat(4, 1fr); }
    }

    /* ═══════════════════════════════════════════
       CATALOG: PRODUCT CARD
       ═══════════════════════════════════════════ */
    .product-card {
      background: var(--clr-surface);
      border-radius: var(--r-lg);
      overflow: hidden;
      box-shadow: var(--shadow-card);
      transition: transform var(--transition), box-shadow var(--transition);
      display: flex;
      flex-direction: column;
    }
    .product-card:hover {
      transform: translateY(-2px);
      box-shadow: 0 6px 24px rgba(26,21,16,.1), 0 2px 6px rgba(26,21,16,.06);
    }

    .product-card__img-wrap {
      aspect-ratio: 3 / 4;
      overflow: hidden;
      background: var(--clr-surface-2);
      position: relative;
    }

    .product-card__img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform 400ms ease;
    }
    .product-card:hover .product-card__img { transform: scale(1.04); }

    .product-card__img-placeholder {
      width: 100%;
      height: 100%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 40px;
      color: var(--clr-border);
    }

    .product-card__body {
      padding: var(--sp-4);
      display: flex;
      flex-direction: column;
      gap: var(--sp-3);
      flex: 1;
    }

    .product-card__title {
      font-family: var(--font-display);
      font-size: 1rem;
      font-weight: 700;
      line-height: 1.3;
      color: var(--clr-text);
    }

    .product-card__price {
      font-size: 1rem;
      font-weight: 600;
      color: var(--clr-accent);
    }

    /* Size chips row */
    .size-chips {
      display: flex;
      flex-wrap: wrap;
      gap: var(--sp-1);
    }

    .size-chip {
      font-size: 11px;
      font-weight: 600;
      letter-spacing: .04em;
      background: var(--clr-surface-2);
      border: 1px solid var(--clr-border);
      border-radius: var(--r-sm);
      padding: 2px var(--sp-2);
      color: var(--clr-text-muted);
      cursor: pointer;
      transition: background var(--transition), border-color var(--transition), color var(--transition);
      user-select: none;
      -webkit-tap-highlight-color: transparent;
    }
    .size-chip:hover, .size-chip.selected {
      background: var(--clr-accent-lt);
      border-color: var(--clr-accent);
      color: var(--clr-accent);
    }
    .size-chip.selected {
      background: var(--clr-accent);
      color: var(--clr-white);
      border-color: var(--clr-accent);
    }

    /* WhatsApp buy button */
    .btn--whatsapp {
      background: #25D366;
      color: #fff;
      font-size: 13px;
      padding: var(--sp-3) var(--sp-4);
      margin-top: auto;
    }
    .btn--whatsapp:hover { background: #1ebe5d; }
    .btn--whatsapp:disabled {
      background: var(--clr-border);
      color: var(--clr-text-muted);
      cursor: not-allowed;
      transform: none;
    }
    .btn--whatsapp .wa-icon { font-size: 16px; }

    /* ═══════════════════════════════════════════
       MODAL OVERLAY (for edit form)
       ═══════════════════════════════════════════ */
    #modal-overlay {
      position: fixed;
      inset: 0;
      background: rgba(26,21,16,.55);
      backdrop-filter: blur(5px);
      -webkit-backdrop-filter: blur(5px);
      display: flex;
      align-items: flex-end;
      justify-content: center;
      z-index: 800;
      padding: 0;
      animation: fadeIn 160ms ease;
    }

    .modal-sheet {
      background: var(--clr-surface);
      border-radius: var(--r-xl) var(--r-xl) 0 0;
      padding: var(--sp-6) var(--sp-6) var(--sp-8);
      width: 100%;
      max-width: 560px;
      max-height: 90dvh;
      overflow-y: auto;
      animation: slideUp 220ms cubic-bezier(.22,.68,0,1.2);
      box-shadow: var(--shadow-modal);
    }

    .modal-sheet__handle {
      width: 40px;
      height: 4px;
      background: var(--clr-border);
      border-radius: 2px;
      margin: 0 auto var(--sp-5);
    }

    .modal-sheet__title {
      font-family: var(--font-display);
      font-size: 1.2rem;
      font-weight: 700;
      margin-bottom: var(--sp-5);
    }

    @media (min-width: 640px) {
      #modal-overlay { align-items: center; padding: var(--sp-4); }
      .modal-sheet {
        border-radius: var(--r-xl);
        max-height: 85dvh;
      }
    }

    /* ═══════════════════════════════════════════
       TOAST NOTIFICATION
       ═══════════════════════════════════════════ */
    #toast {
      position: fixed;
      bottom: var(--sp-6);
      left: 50%;
      transform: translateX(-50%) translateY(20px);
      background: var(--clr-text);
      color: var(--clr-white);
      padding: var(--sp-3) var(--sp-5);
      border-radius: var(--r-xl);
      font-size: 13px;
      font-weight: 500;
      opacity: 0;
      pointer-events: none;
      transition: opacity 200ms ease, transform 200ms ease;
      z-index: 2000;
      white-space: nowrap;
      max-width: 90vw;
      text-align: center;
    }
    #toast.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }

    /* ═══════════════════════════════════════════
       RESPONSIVE
       ═══════════════════════════════════════════ */

    /* ═══════════════════════════════════════════
       VIEW TRANSITIONS — lightweight CSS fade
       Views fade in/out instead of snapping.
       Class .view-fade-out added by JS before
       hiding; .view-fade-in added when showing.
       ═══════════════════════════════════════════ */
    #view-catalog,
    #view-admin {
      animation: none;  /* baseline reset */
    }

    .view-entering {
      animation: viewFadeIn 200ms ease both;
    }

    @keyframes viewFadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to   { opacity: 1; transform: translateY(0); }
    }

    /* ═══════════════════════════════════════════
       IMAGE SHIMMER — loading placeholder
       Applied to .product-card__img-wrap while
       the image is loading; removed via onload.
       ═══════════════════════════════════════════ */
    @keyframes shimmer {
      0%   { background-position: -200% center; }
      100% { background-position:  200% center; }
    }

    .img-shimmer {
      background: linear-gradient(
        90deg,
        var(--clr-surface-2) 25%,
        var(--clr-border)    50%,
        var(--clr-surface-2) 75%
      );
      background-size: 200% 100%;
      animation: shimmer 1.4s ease infinite;
    }

    /* ═══════════════════════════════════════════
       SHARE CATALOG BUTTON (in admin header area)
       ═══════════════════════════════════════════ */
    .share-catalog-btn {
      display: inline-flex;
      align-items: center;
      gap: var(--sp-2);
      background: transparent;
      border: 1px solid rgba(255,255,255,.25);
      color: var(--clr-white);
      font-family: var(--font-body);
      font-size: 13px;
      font-weight: 500;
      padding: var(--sp-1) var(--sp-3);
      border-radius: var(--r-sm);
      cursor: pointer;
      letter-spacing: .02em;
      transition: background var(--transition), border-color var(--transition);
      -webkit-tap-highlight-color: transparent;
    }
    .share-catalog-btn:hover {
      background: rgba(255,255,255,.1);
      border-color: rgba(255,255,255,.45);
    }
    .share-catalog-btn:active { transform: scale(.96); }
    .share-catalog-btn .share-icon { font-size: 14px; }

    /* ═══════════════════════════════════════════
       CATALOG EMPTY STATE — owner vs customer
       ═══════════════════════════════════════════ */
    .catalog-empty__cta {
      display: inline-flex;
      align-items: center;
      gap: var(--sp-2);
      background: var(--clr-accent);
      color: var(--clr-white);
      font-size: 14px;
      font-weight: 600;
      padding: var(--sp-3) var(--sp-5);
      border-radius: var(--r-md);
      text-decoration: none;
      margin-top: var(--sp-2);
      transition: background var(--transition), transform 80ms ease;
      -webkit-tap-highlight-color: transparent;
    }
    .catalog-empty__cta:hover  { background: var(--clr-accent-dk); }
    .catalog-empty__cta:active { transform: scale(.97); }

    @media (min-width: 640px) {
      .admin-header { gap: var(--sp-3); }
    }
  </style>
</head>
<body>

  <!-- ═══════════════════════════════════════════
       PIN GATE OVERLAY
       Shown when navigating to #admin without a session
       ═══════════════════════════════════════════ -->
  <div id="pin-overlay" class="hidden" role="dialog" aria-modal="true" aria-labelledby="pin-title">
    <div class="pin-card">
      <div class="pin-card__lock" aria-hidden="true">🔒</div>
      <h2 class="pin-card__title" id="pin-title">Admin Access</h2>
      <p class="pin-card__sub">Enter your 4-digit PIN to continue</p>

      <!-- Four filled/unfilled dots that track input -->
      <div class="pin-dots" aria-hidden="true" id="pin-dots">
        <div class="pin-dot" id="dot-0"></div>
        <div class="pin-dot" id="dot-1"></div>
        <div class="pin-dot" id="dot-2"></div>
        <div class="pin-dot" id="dot-3"></div>
      </div>

      <!-- Error message (shown on wrong PIN) -->
      <p class="pin-error-msg" id="pin-error" role="alert" aria-live="polite"></p>

      <!-- Numeric keypad -->
      <div class="pin-numpad" role="group" aria-label="PIN keypad">
        <button class="pin-btn" onclick="pinKey('1')">1</button>
        <button class="pin-btn" onclick="pinKey('2')">2</button>
        <button class="pin-btn" onclick="pinKey('3')">3</button>
        <button class="pin-btn" onclick="pinKey('4')">4</button>
        <button class="pin-btn" onclick="pinKey('5')">5</button>
        <button class="pin-btn" onclick="pinKey('6')">6</button>
        <button class="pin-btn" onclick="pinKey('7')">7</button>
        <button class="pin-btn" onclick="pinKey('8')">8</button>
        <button class="pin-btn" onclick="pinKey('9')">9</button>
        <button class="pin-btn pin-btn--clear" onclick="pinClear()">Clear</button>
        <button class="pin-btn pin-btn--zero"  onclick="pinKey('0')">0</button>
        <button class="pin-btn pin-btn--del"   onclick="pinDelete()" aria-label="Delete">⌫</button>
      </div>

      <button type="button" class="pin-cancel-link" id="pin-cancel">Cancel</button>
    </div>
  </div>


  <!-- ═══════════════════════════════════════════
       VIEW: CATALOG  (default, customer-facing)
       ═══════════════════════════════════════════ -->
  <div id="view-catalog">

    <header class="catalog-header">
      <!-- Store name — filled by JS from localStorage -->
      <div class="catalog-header__logo" id="catalog-store-name">
        <em>My</em> Store
      </div>
      <!-- Subtle link to admin — hidden in plain sight -->
      <a href="#admin" class="catalog-header__admin-link" aria-label="Admin login">Admin</a>
    </header>

    <main class="catalog-body" id="catalog-body">
      <!-- Product grid injected here by renderCatalog() -->
    </main>

  </div><!-- /view-catalog -->


  <!-- ═══════════════════════════════════════════
       VIEW: ADMIN  (owner-facing, PIN-gated)
       ═══════════════════════════════════════════ -->
  <div id="view-admin" class="hidden">

    <header class="admin-header">
      <div class="admin-header__title">
        Catalog<span>Kit</span> — Admin
      </div>
      <div style="display:flex;gap:var(--sp-2);align-items:center;">
        <button class="share-catalog-btn" onclick="shareCatalog()" aria-label="Share catalog link">
          <span class="share-icon" aria-hidden="true">🔗</span> Share
        </button>
        <button class="admin-header__back" onclick="goTo('catalog')">
          ← View Store
        </button>
      </div>
    </header>

    <main class="admin-body" id="admin-body">
      <!-- ── ADD PRODUCT FORM ── -->
      <div class="product-form-card" id="add-form-card">
        <div class="product-form-card__title">Add New Product</div>

        <!-- Image upload -->
        <div class="field">
          <label>Product Image</label>
          <div class="img-upload" id="add-img-upload">
            <input type="file" accept="image/*" id="add-img-input"
                   onchange="handleImageSelect(this, 'add-img-preview', 'add-img-data')" />
            <div class="img-upload__placeholder" id="add-img-placeholder">
              <span class="icon">🖼️</span>
              <p>Tap to upload an image<br><small>JPG, PNG, WEBP</small></p>
            </div>
            <!-- Preview shown after file selected -->
          </div>
          <!-- Hidden field stores base64 string -->
          <input type="hidden" id="add-img-data" />
        </div>

        <!-- Title + Price in a row on wider screens -->
        <div class="form-row">
          <div class="field">
            <label for="add-title">Product Name</label>
            <input type="text" id="add-title" placeholder="e.g. Linen Summer Dress" maxlength="80" />
          </div>
          <div class="field">
            <label for="add-price">Price</label>
            <input type="number" id="add-price" placeholder="0" min="0" step="0.01" />
          </div>
        </div>

        <!-- Sizes -->
        <div class="field">
          <label for="add-sizes">Available Sizes</label>
          <input type="text" id="add-sizes" placeholder="XS, S, M, L, XL" />
          <span class="field-hint">Comma-separated, e.g. S, M, L, XL, XXL</span>
        </div>

        <div class="form-actions">
          <button class="btn btn--primary" onclick="addProduct()">+ Add Product</button>
        </div>
      </div>

      <!-- ── PRODUCT LIST ── -->
      <h2 class="admin-section-title">Your Products</h2>
      <div class="admin-product-list" id="admin-product-list">
        <!-- Rows injected by renderAdminList() -->
      </div>

      <!-- ── SETTINGS ── -->
      <div class="settings-card">
        <div class="settings-card__title">Store Settings</div>

        <div class="field">
          <label for="set-store-name">Store Name</label>
          <input type="text" id="set-store-name" placeholder="My Boutique" maxlength="60" />
        </div>
        <div class="field">
          <label for="set-wa-number">WhatsApp Number</label>
          <input type="tel" id="set-wa-number" placeholder="9647501234567" />
          <span class="field-hint">Full number with country code. E.g. 9647501234567 — we'll strip any +, spaces, or dashes automatically.</span>
        </div>
        <div class="field">
          <label for="set-pin">Admin PIN</label>
          <input type="text" id="set-pin" placeholder="4-digit PIN" maxlength="4" pattern="\d{4}"
                 inputmode="numeric" />
          <span class="field-hint">Default is 0000. Keep it somewhere safe!</span>
        </div>

        <div class="form-actions">
          <button class="btn btn--primary" onclick="saveSettings()">Save Settings</button>
        </div>
        <p class="settings-save-msg" id="settings-save-msg"></p>
      </div>

    </main>

    <!-- ── EDIT PRODUCT MODAL (injected / shown by editProduct()) ── -->
    <div id="modal-overlay" class="hidden" role="dialog" aria-modal="true" aria-labelledby="modal-title">
      <div class="modal-sheet">
        <div class="modal-sheet__handle" aria-hidden="true"></div>
        <div class="modal-sheet__title" id="modal-title">Edit Product</div>

        <div class="field">
          <label>Product Image</label>
          <div class="img-upload" id="edit-img-upload">
            <input type="file" accept="image/*" id="edit-img-input"
                   onchange="handleImageSelect(this, 'edit-img-preview', 'edit-img-data')" />
            <div class="img-upload__placeholder" id="edit-img-placeholder">
              <span class="icon">🖼️</span>
              <p>Tap to change image</p>
            </div>
          </div>
          <input type="hidden" id="edit-img-data" />
        </div>

        <div class="form-row">
          <div class="field">
            <label for="edit-title">Product Name</label>
            <input type="text" id="edit-title" maxlength="80" />
          </div>
          <div class="field">
            <label for="edit-price">Price</label>
            <input type="number" id="edit-price" min="0" step="0.01" />
          </div>
        </div>

        <div class="field">
          <label for="edit-sizes">Available Sizes</label>
          <input type="text" id="edit-sizes" />
          <span class="field-hint">Comma-separated</span>
        </div>

        <div class="form-actions">
          <button class="btn btn--primary" onclick="saveEdit()">Save Changes</button>
          <button class="btn btn--ghost" onclick="closeModal()">Cancel</button>
        </div>
      </div>
    </div>

  </div><!-- /view-admin -->

  <!-- Toast notification -->
  <div id="toast" role="status" aria-live="polite"></div>

  <!-- ═══════════════════════════════════════════
       SCRIPT
       ═══════════════════════════════════════════ -->
  <script>
    /* ──────────────────────────────────────────
       STORAGE HELPERS
       Thin wrappers so all localStorage access
       goes through one place — easy to extend.
    ────────────────────────────────────────── */
    const Storage = {
      get(key) {
        try {
          const raw = localStorage.getItem(key);
          return raw === null ? null : JSON.parse(raw);
        } catch { return null; }
      },
      set(key, value) {
        try {
          localStorage.setItem(key, JSON.stringify(value));
        } catch (e) {
          console.warn('[CatalogKit] localStorage write failed:', e);
        }
      },
    };

    /* Default settings — written once if not yet present */
    function initDefaults() {
      if (Storage.get('ck_pin')        === null) Storage.set('ck_pin',        '0000');
      if (Storage.get('ck_wa_number')  === null) Storage.set('ck_wa_number',  '');
      if (Storage.get('ck_store_name') === null) Storage.set('ck_store_name', 'My Store');

      // Seed two demo products on first run so the catalog isn't empty
      if (Storage.get('ck_products') === null) {
        const now = Date.now();
        Storage.set('ck_products', [
          {
            id:        'demo-001',
            title:     'Linen Summer Dress',
            price:     45000,
            sizes:     ['XS', 'S', 'M', 'L', 'XL'],
            image:     '',
            createdAt: now - 2000,
          },
          {
            id:        'demo-002',
            title:     'Classic Cotton Shirt',
            price:     28000,
            sizes:     ['S', 'M', 'L', 'XL', 'XXL'],
            image:     '',
            createdAt: now - 1000,
          },
        ]);
      }
    }

    /* ──────────────────────────────────────────
       PRODUCT CRUD — all reads/writes go here
    ────────────────────────────────────────── */

    /* Return all products, sorted newest-first */
    function getProducts() {
      return (Storage.get('ck_products') || [])
        .sort((a, b) => b.createdAt - a.createdAt);
    }

    /* Save a brand new product */
    function saveNewProduct(data) {
      const products = Storage.get('ck_products') || [];
      const product = {
        id:        crypto.randomUUID(),
        title:     data.title.trim(),
        price:     parseFloat(data.price) || 0,
        sizes:     parseSizes(data.sizes),
        image:     data.image || '',
        createdAt: Date.now(),
      };
      products.push(product);
      Storage.set('ck_products', products);
      return product;
    }

    /* Update an existing product by id */
    function updateProduct(id, data) {
      const products = Storage.get('ck_products') || [];
      const idx = products.findIndex(p => p.id === id);
      if (idx === -1) return false;
      products[idx] = {
        ...products[idx],
        title: data.title.trim(),
        price: parseFloat(data.price) || 0,
        sizes: parseSizes(data.sizes),
        // Only replace image if a new one was selected
        image: data.image || products[idx].image,
      };
      Storage.set('ck_products', products);
      return true;
    }

    /* Delete a product by id */
    function deleteProduct(id) {
      const products = (Storage.get('ck_products') || []).filter(p => p.id !== id);
      Storage.set('ck_products', products);
    }

    /* Parse comma-separated size string → trimmed array (deduped, non-empty) */
    function parseSizes(str) {
      return [...new Set(
        String(str || '').split(',').map(s => s.trim()).filter(Boolean)
      )];
    }

    /* Format a price number → display string */
    function formatPrice(num) {
      // Pinned to 'en-US' so output is consistent across all device locales.
      // IQD prices are whole numbers; show decimals only when present.
      const n = parseFloat(num) || 0;
      return n % 1 === 0
        ? n.toLocaleString('en-US')
        : n.toLocaleString('en-US', { minimumFractionDigits: 2, maximumFractionDigits: 2 });
    }

    /* ──────────────────────────────────────────
       IMAGE HANDLING
       FileReader converts the selected file to a
       base64 dataURL stored in a hidden input.
    ────────────────────────────────────────── */
    function handleImageSelect(inputEl, previewId, dataInputId) {
      const file = inputEl.files[0];
      if (!file) return;

      // Validate it's an image
      if (!file.type.startsWith('image/')) {
        showToast('Please select an image file.');
        return;
      }

      // Guard against localStorage quota exhaustion.
      // A 1.5 MB file becomes ~2 MB as base64 — safe headroom for several products.
      const MAX_BYTES = 1.5 * 1024 * 1024;   // 1.5 MB
      if (file.size > MAX_BYTES) {
        showToast('Image too large. Please use a photo under 1.5 MB.');
        inputEl.value = '';   // reset so the same file isn't re-submitted
        return;
      }

      const reader = new FileReader();
      reader.onload = function(e) {
        const dataUrl = e.target.result;

        // Store in hidden input
        document.getElementById(dataInputId).value = dataUrl;

        // Show preview — swap placeholder for <img>
        const uploadEl  = inputEl.closest('.img-upload');
        const placeholder = uploadEl.querySelector('.img-upload__placeholder');

        // Remove any existing preview
        const existingPreview = uploadEl.querySelector('.img-upload__preview');
        if (existingPreview) existingPreview.remove();

        // Create and insert the preview image
        const img = document.createElement('img');
        img.src       = dataUrl;
        img.className = 'img-upload__preview';
        img.alt       = 'Product preview';
        uploadEl.appendChild(img);

        // Hide the placeholder text
        if (placeholder) placeholder.style.display = 'none';
      };
      reader.readAsDataURL(file);
    }

    /* ──────────────────────────────────────────
       RENDER: ADMIN PRODUCT LIST
       Full re-render on every change.
    ────────────────────────────────────────── */
    function renderAdminList() {
      const list     = document.getElementById('admin-product-list');
      const products = getProducts();

      if (products.length === 0) {
        list.innerHTML = `
          <div class="admin-empty">
            <div class="icon">📦</div>
            No products yet. Add your first one above!
          </div>`;
        return;
      }

      list.innerHTML = '';   // clear

      products.forEach(function(p) {
        const row = document.createElement('div');
        row.className = 'admin-product-row';

        // Thumbnail
        const thumbHtml = p.image
          ? `<img class="admin-product-row__thumb" src="${escHtml(p.image)}" alt="${escHtml(p.title)}" loading="lazy" />`
          : `<div class="admin-product-row__thumb--empty" aria-hidden="true">🛍️</div>`;

        // Sizes summary
        const sizesText = p.sizes.length > 0 ? p.sizes.join(', ') : 'No sizes listed';

        row.innerHTML = `
          ${thumbHtml}
          <div class="admin-product-row__info">
            <div class="admin-product-row__title">${escHtml(p.title)}</div>
            <div class="admin-product-row__price">${formatPrice(p.price)}</div>
            <div class="admin-product-row__sizes">${escHtml(sizesText)}</div>
          </div>
          <div class="admin-product-row__actions">
            <button class="btn btn--secondary" aria-label="Edit ${escHtml(p.title)}">Edit</button>
            <button class="btn btn--danger"    aria-label="Delete ${escHtml(p.title)}">Delete</button>
          </div>`;

        // Attach listeners after building DOM (per project pattern)
        const btns = row.querySelectorAll('button');
        btns[0].addEventListener('click', function() { openEditModal(p.id); });
        btns[1].addEventListener('click', function() { confirmDelete(p.id, p.title); });

        list.appendChild(row);
      });
    }

    /* ──────────────────────────────────────────
       RENDER: CATALOG PRODUCT GRID
       Full re-render on every change.
    ────────────────────────────────────────── */
    function renderCatalog() {
      const body     = document.getElementById('catalog-body');
      const products = getProducts();

      if (products.length === 0) {
        // Owner sees a CTA to add their first product;
        // customers see the "check back soon" message.
        if (adminUnlocked) {
          body.innerHTML = `
            <div class="catalog-empty">
              <div class="catalog-empty__icon" aria-hidden="true">🛍️</div>
              <h2 class="catalog-empty__title">Your catalog is empty</h2>
              <p class="catalog-empty__sub">
                Add your first product from the admin panel to start selling.
              </p>
              <a href="#admin" class="catalog-empty__cta">
                + Add your first product
              </a>
            </div>`;
        } else {
          body.innerHTML = `
            <div class="catalog-empty">
              <div class="catalog-empty__icon" aria-hidden="true">🛍️</div>
              <h2 class="catalog-empty__title">No products yet</h2>
              <p class="catalog-empty__sub">
                The store owner hasn't added any items yet.<br>Check back soon!
              </p>
            </div>`;
        }
        return;
      }

      const grid = document.createElement('div');
      grid.className = 'product-grid';

      products.forEach(function(p) {
        const card = document.createElement('div');
        card.className = 'product-card';

        // Image area — shimmer applied to wrapper, cleared when image loads
        let imgHtml;
        if (p.image) {
          imgHtml = `<img class="product-card__img" src="${escHtml(p.image)}" alt="${escHtml(p.title)}" loading="lazy" />`;
        } else {
          imgHtml = `<div class="product-card__img-placeholder" aria-hidden="true">🛍️</div>`;
        }

        // Size chips HTML — with aria-pressed for accessibility
        const chipsHtml = p.sizes.map(function(size) {
          return `<button class="size-chip" data-size="${escHtml(size)}" data-product-id="${escHtml(p.id)}" type="button" aria-pressed="false">${escHtml(size)}</button>`;
        }).join('');

        const sizesSection = p.sizes.length > 0
          ? `<div class="size-chips" id="chips-${p.id}" role="group" aria-label="Select size for ${escHtml(p.title)}">${chipsHtml}</div>`
          : `<p style="font-size:12px;color:var(--clr-text-muted)">One size</p>`;

        // WhatsApp button — disabled until size selected (or no sizes)
        const needsSize = p.sizes.length > 0;
        const btnDisabled = needsSize ? 'disabled' : '';
        const btnTitle    = needsSize ? 'Select a size first' : '';

        card.innerHTML = `
          <div class="product-card__img-wrap${p.image ? ' img-shimmer' : ''}" id="img-wrap-${escHtml(p.id)}">${imgHtml}</div>
          <div class="product-card__body">
            <div class="product-card__title">${escHtml(p.title)}</div>
            <div class="product-card__price">${formatPrice(p.price)}</div>
            ${sizesSection}
            <button class="btn btn--whatsapp btn--full" id="wa-btn-${p.id}"
                    ${btnDisabled} title="${btnTitle}" aria-label="Buy ${escHtml(p.title)} via WhatsApp">
              <span class="wa-icon" aria-hidden="true">💬</span> Buy via WhatsApp
            </button>
          </div>`;

        // Remove shimmer once image has loaded
        if (p.image) {
          const imgEl   = card.querySelector('.product-card__img');
          const wrapEl  = card.querySelector('.product-card__img-wrap');
          imgEl.addEventListener('load', function() {
            wrapEl.classList.remove('img-shimmer');
          });
          // Also handle cached images (load may have already fired)
          if (imgEl.complete) wrapEl.classList.remove('img-shimmer');
        }

        // Size chip click — select/deselect, update WA button
        card.querySelectorAll('.size-chip').forEach(function(chip) {
          chip.addEventListener('click', function() {
            // Deselect all chips for this product, update aria-pressed
            card.querySelectorAll('.size-chip').forEach(function(c) {
              c.classList.remove('selected');
              c.setAttribute('aria-pressed', 'false');
            });
            // Select clicked chip
            chip.classList.add('selected');
            chip.setAttribute('aria-pressed', 'true');
            // Enable the WA button
            const waBtn = document.getElementById('wa-btn-' + p.id);
            waBtn.disabled = false;
            waBtn.title    = '';
          });
        });

        // WhatsApp button click — open wa.me link
        const waBtn = card.querySelector('#wa-btn-' + p.id);
        waBtn.addEventListener('click', function() {
          const selectedChip = card.querySelector('.size-chip.selected');
          const size = selectedChip ? selectedChip.dataset.size : 'One Size';
          openWhatsApp(p.title, p.price, size);
        });

        grid.appendChild(card);
      });

      body.innerHTML = '';
      body.appendChild(grid);
    }

    /* ──────────────────────────────────────────
       WHATSAPP ORDERING
    ────────────────────────────────────────── */
    function openWhatsApp(title, price, size) {
      const phone = Storage.get('ck_wa_number') || '';

      if (!phone) {
        showToast('WhatsApp number not configured yet.');
        return;
      }

      // Build the pre-filled message (matches template in PROJECT.md)
      const msg = [
        'Hi! I\'d like to order:',
        '*' + title + '*',
        'Size: ' + size,
        'Price: ' + formatPrice(price),
      ].join('\n');

      const url = 'https://wa.me/' + phone + '?text=' + encodeURIComponent(msg);
      window.open(url, '_blank', 'noopener,noreferrer');
    }

    /* ──────────────────────────────────────────
       ADD PRODUCT (from the admin form)
    ────────────────────────────────────────── */
    function addProduct() {
      const title = document.getElementById('add-title').value.trim();
      const price = document.getElementById('add-price').value;
      const sizes = document.getElementById('add-sizes').value;
      const image = document.getElementById('add-img-data').value;

      if (!title) {
        showToast('Please enter a product name.');
        document.getElementById('add-title').focus();
        return;
      }

      saveNewProduct({ title, price, sizes, image });

      // Reset the add form
      document.getElementById('add-title').value  = '';
      document.getElementById('add-price').value  = '';
      document.getElementById('add-sizes').value  = '';
      document.getElementById('add-img-data').value = '';

      // Reset image upload area back to placeholder
      resetImageUpload('add-img-upload', 'add-img-input', 'add-img-placeholder');

      renderAdminList();
      showToast('Product added! ✓');
    }

    /* Reset an image upload area to its placeholder state */
    function resetImageUpload(uploadId, inputId, placeholderId) {
      const uploadEl = document.getElementById(uploadId);
      const existingPreview = uploadEl.querySelector('.img-upload__preview');
      if (existingPreview) existingPreview.remove();

      const placeholder = document.getElementById(placeholderId);
      if (placeholder) placeholder.style.display = '';

      // Reset the file input so the same file can be re-selected
      const input = document.getElementById(inputId);
      if (input) input.value = '';
    }

    /* ──────────────────────────────────────────
       EDIT PRODUCT MODAL
    ────────────────────────────────────────── */
    let currentEditId = null;   // tracks which product is being edited

    function openEditModal(id) {
      const products = getProducts();
      const p = products.find(function(x) { return x.id === id; });
      if (!p) return;

      currentEditId = id;

      // Pre-fill edit form
      document.getElementById('edit-title').value = p.title;
      document.getElementById('edit-price').value = p.price;
      document.getElementById('edit-sizes').value = p.sizes.join(', ');
      document.getElementById('edit-img-data').value = '';   // blank = keep existing

      // Show existing image preview if any
      const uploadEl = document.getElementById('edit-img-upload');
      const existingPreview = uploadEl.querySelector('.img-upload__preview');
      if (existingPreview) existingPreview.remove();
      const placeholder = uploadEl.querySelector('.img-upload__placeholder');

      if (p.image) {
        const img    = document.createElement('img');
        img.src       = p.image;
        img.className = 'img-upload__preview';
        img.alt       = p.title;
        uploadEl.appendChild(img);
        if (placeholder) placeholder.style.display = 'none';
      } else {
        if (placeholder) placeholder.style.display = '';
      }

      // Reset the file input
      document.getElementById('edit-img-input').value = '';

      // Show the modal and focus the first field
      document.getElementById('modal-overlay').classList.remove('hidden');
      document.body.style.overflow = 'hidden';   // prevent scroll behind modal

      // Focus the title field after the animation frame so it's visible
      requestAnimationFrame(function() {
        document.getElementById('edit-title').focus();
      });
    }

    function closeModal() {
      document.getElementById('modal-overlay').classList.add('hidden');
      document.body.style.overflow = '';
      currentEditId = null;
    }

    function saveEdit() {
      if (!currentEditId) return;

      const title = document.getElementById('edit-title').value.trim();
      const price = document.getElementById('edit-price').value;
      const sizes = document.getElementById('edit-sizes').value;
      const image = document.getElementById('edit-img-data').value;

      if (!title) {
        showToast('Please enter a product name.');
        document.getElementById('edit-title').focus();
        return;
      }

      updateProduct(currentEditId, { title, price, sizes, image });
      closeModal();
      renderAdminList();
      showToast('Product updated ✓');
    }

    /* Close modal when clicking the backdrop */
    document.getElementById('modal-overlay').addEventListener('click', function(e) {
      if (e.target === this) closeModal();
    });

    /* Escape key closes modal; Tab key traps focus inside modal */
    document.addEventListener('keydown', function(e) {
      const overlay = document.getElementById('modal-overlay');
      if (overlay.classList.contains('hidden')) return;

      if (e.key === 'Escape') {
        closeModal();
        return;
      }

      // Tab trap — keep focus cycling inside the modal sheet
      if (e.key === 'Tab') {
        const sheet      = overlay.querySelector('.modal-sheet');
        const focusable  = Array.from(sheet.querySelectorAll(
          'button:not([disabled]), input:not([disabled]), textarea:not([disabled]), [tabindex]:not([tabindex="-1"])'
        )).filter(function(el) { return el.offsetParent !== null; });

        if (focusable.length === 0) { e.preventDefault(); return; }

        const first = focusable[0];
        const last  = focusable[focusable.length - 1];

        if (e.shiftKey) {
          if (document.activeElement === first) {
            e.preventDefault();
            last.focus();
          }
        } else {
          if (document.activeElement === last) {
            e.preventDefault();
            first.focus();
          }
        }
      }
    });

    /* ──────────────────────────────────────────
       DELETE PRODUCT
    ────────────────────────────────────────── */
    function confirmDelete(id, title) {
      // Use the browser's native confirm — keeps things simple & no extra UI
      const ok = confirm('Delete "' + title + '"?\n\nThis cannot be undone.');
      if (!ok) return;

      deleteProduct(id);
      renderAdminList();
      showToast('Product deleted.');
    }

    /* ──────────────────────────────────────────
       SETTINGS — load, save
    ────────────────────────────────────────── */

    /* Pre-fill settings fields when admin view becomes active */
    function loadSettingsForm() {
      document.getElementById('set-store-name').value = Storage.get('ck_store_name') || '';
      document.getElementById('set-wa-number').value  = Storage.get('ck_wa_number')  || '';
      document.getElementById('set-pin').value        = Storage.get('ck_pin')        || '0000';
    }

    function saveSettings() {
      const storeName = document.getElementById('set-store-name').value.trim();
      const waNumber  = document.getElementById('set-wa-number').value.trim().replace(/\D/g, '');
      const pin       = document.getElementById('set-pin').value.trim();

      // Validate PIN: must be exactly 4 digits
      if (pin && !/^\d{4}$/.test(pin)) {
        showToast('PIN must be exactly 4 digits (0–9).');
        document.getElementById('set-pin').focus();
        return;
      }

      // Always write store name and WA number — even empty — so owners can clear them.
      // PIN is the exception: a blank field means "leave my PIN unchanged".
      Storage.set('ck_store_name', storeName);
      Storage.set('ck_wa_number',  waNumber);
      if (pin) Storage.set('ck_pin', pin);

      // Refresh the store name in the catalog header
      renderStoreName();

      // Show inline confirmation
      const msg = document.getElementById('settings-save-msg');
      msg.textContent = 'Settings saved ✓';
      setTimeout(function() { msg.textContent = ''; }, 2500);
    }

    /* ──────────────────────────────────────────
       TOAST NOTIFICATION
       A small ephemeral message at the bottom of
       the screen, auto-dismisses after 2s.
    ────────────────────────────────────────── */
    let toastTimer = null;

    function showToast(message) {
      const el = document.getElementById('toast');
      el.textContent = message;
      el.classList.add('show');

      clearTimeout(toastTimer);
      toastTimer = setTimeout(function() {
        el.classList.remove('show');
      }, 2200);
    }

    /* ──────────────────────────────────────────
       VIEW ROUTER
       Uses location.hash: '' or '#catalog' → catalog
                           '#admin'          → admin (PIN-gated)
    ────────────────────────────────────────── */
    let adminUnlocked = false;   // session flag — lasts until page reload

    function goTo(view) {
      location.hash = view === 'admin' ? '#admin' : '#catalog';
    }

    function route() {
      const hash = location.hash;

      if (hash === '#admin') {
        if (adminUnlocked) {
          showView('admin');
          renderAdminList();
          loadSettingsForm();
        } else {
          showPinOverlay();   // overlay first — prevents catalog flashing before gate
          showView('catalog');
        }
      } else {
        hidePinOverlay();
        showView('catalog');
        renderCatalog();    // always refresh catalog on navigation
      }
    }

    function showView(name) {
      const catalogEl = document.getElementById('view-catalog');
      const adminEl   = document.getElementById('view-admin');

      // Hide both cleanly first
      catalogEl.classList.add('hidden');
      adminEl.classList.add('hidden');
      catalogEl.classList.remove('view-entering');
      adminEl.classList.remove('view-entering');

      // Show the target with a fade-in animation
      const target = name === 'admin' ? adminEl : catalogEl;
      target.classList.remove('hidden');

      // Trigger reflow so the animation fires even if same frame
      void target.offsetWidth;
      target.classList.add('view-entering');
    }

    /* ──────────────────────────────────────────
       PIN GATE
    ────────────────────────────────────────── */
    let pinBuffer = '';

    function showPinOverlay() {
      pinBuffer = '';
      renderDots();
      document.getElementById('pin-error').textContent = '';
      document.getElementById('pin-overlay').classList.remove('hidden');
    }

    function hidePinOverlay() {
      document.getElementById('pin-overlay').classList.add('hidden');
      pinBuffer = '';
      renderDots();
    }

    function pinKey(digit) {
      if (pinBuffer.length >= 4) return;
      pinBuffer += digit;
      renderDots();
      if (pinBuffer.length === 4) checkPin();
    }

    function pinDelete() {
      pinBuffer = pinBuffer.slice(0, -1);
      renderDots();
      document.getElementById('pin-error').textContent = '';
    }

    function pinClear() {
      pinBuffer = '';
      renderDots();
      document.getElementById('pin-error').textContent = '';
    }

    function renderDots() {
      for (let i = 0; i < 4; i++) {
        const dot = document.getElementById('dot-' + i);
        dot.classList.toggle('filled', i < pinBuffer.length);
        dot.classList.remove('error');
      }
    }

    function checkPin() {
      const stored = Storage.get('ck_pin') || '0000';
      if (pinBuffer === stored) {
        adminUnlocked = true;
        hidePinOverlay();
        showView('admin');
        renderAdminList();
        loadSettingsForm();
      } else {
        for (let i = 0; i < 4; i++) {
          document.getElementById('dot-' + i).classList.add('error');
        }
        document.getElementById('pin-error').textContent = 'Incorrect PIN. Try again.';
        setTimeout(function() {
          pinBuffer = '';
          renderDots();
        }, 320);   // matches the 300ms shake animation duration + 20ms buffer
      }
    }

    /* Physical keyboard on PIN overlay */
    document.addEventListener('keydown', function(e) {
      const overlay = document.getElementById('pin-overlay');
      if (overlay.classList.contains('hidden')) return;

      if (e.key >= '0' && e.key <= '9') {
        pinKey(e.key);
      } else if (e.key === 'Backspace') {
        pinDelete();
      } else if (e.key === 'Escape') {
        hidePinOverlay();
        goTo('catalog');
      }
    });

    /* Pin cancel button */
    document.getElementById('pin-cancel').addEventListener('click', function(e) {
      e.preventDefault();
      adminUnlocked = false;
      hidePinOverlay();
      showView('catalog');
      history.replaceState(null, '', location.pathname + '#catalog');
    });

    /* ──────────────────────────────────────────
       SHARE CATALOG
       Copies the catalog URL (#catalog) to the
       clipboard and shows a toast confirmation.
    ────────────────────────────────────────── */
    function shareCatalog() {
      // Build the catalog URL — always points to #catalog (the customer view)
      const url = location.origin + location.pathname + '#catalog';

      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(url).then(function() {
          showToast('Catalog link copied! 🔗');
        }).catch(function() {
          // Clipboard permission denied — fall back to prompt
          promptCopyFallback(url);
        });
      } else {
        // Older browsers — use execCommand fallback
        promptCopyFallback(url);
      }
    }

    function promptCopyFallback(url) {
      // Create a temporary textarea, select all, execCommand copy
      const ta = document.createElement('textarea');
      ta.value = url;
      ta.style.cssText = 'position:fixed;opacity:0;top:0;left:0;';
      document.body.appendChild(ta);
      ta.focus();
      ta.select();
      try {
        const ok = document.execCommand('copy');
        showToast(ok ? 'Catalog link copied! 🔗' : 'Copy failed — select the URL manually.');
      } catch {
        showToast('Copy failed — select the URL manually.');
      }
      document.body.removeChild(ta);
    }

    /* ──────────────────────────────────────────
       STORE NAME — update the catalog header logo
    ────────────────────────────────────────── */
    function renderStoreName() {
      const name = Storage.get('ck_store_name') || 'My Store';
      const el   = document.getElementById('catalog-store-name');
      // Italicise the first word for a boutique editorial feel
      const words = name.trim().split(' ');
      if (words.length > 1) {
        el.innerHTML = '<em>' + escHtml(words[0]) + '</em> ' + escHtml(words.slice(1).join(' '));
      } else {
        el.textContent = name;
      }
      document.title = name + ' — CatalogKit';

      // Keep OG meta tags in sync so the catalog link has a good preview
      const ogTitle = document.getElementById('og-title');
      const ogDesc  = document.getElementById('og-description');
      const ogUrl   = document.getElementById('og-url');
      if (ogTitle) ogTitle.setAttribute('content', name + ' — Browse Our Collection');
      if (ogDesc)  ogDesc.setAttribute('content',  'Browse ' + name + '\'s latest clothing collection and order directly via WhatsApp.');
      if (ogUrl)   ogUrl.setAttribute('content',   location.origin + location.pathname + '#catalog');
    }

    /* Simple HTML escape helper — prevents XSS in injected content */
    function escHtml(str) {
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    /* ──────────────────────────────────────────
       BOOT
    ────────────────────────────────────────── */
    function boot() {
      initDefaults();
      renderStoreName();
      route();
    }

    window.addEventListener('hashchange', route);
    boot();
  </script>

</body>
</html>

