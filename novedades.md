---
layout: default
title: Novedades
permalink: /novedades/
---
{%- capture icon_default -%}<svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M14 3H7a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h10a2 2 0 0 0 2-2V8z"/><path d="M14 3v5h5"/><path d="M9 13h6M9 17h6"/></svg>{%- endcapture -%}
{%- capture icon_cap -%}<svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M22 10 12 5 2 10l10 5 10-5z"/><path d="M6 12v5c0 1 3 3 6 3s6-2 6-3v-5"/></svg>{%- endcapture -%}
{%- capture icon_book -%}<svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M2 4h6a4 4 0 0 1 4 4v13a3 3 0 0 0-3-3H2z"/><path d="M22 4h-6a4 4 0 0 0-4 4v13a3 3 0 0 1 3-3h7z"/></svg>{%- endcapture -%}
{%- capture icon_swap -%}<svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M17 3l4 4-4 4"/><path d="M3 7h18"/><path d="M7 21l-4-4 4-4"/><path d="M21 17H3"/></svg>{%- endcapture -%}
{%- capture icon_cal -%}<svg class="me-1" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="4" width="18" height="18" rx="2"/><path d="M16 2v4M8 2v4M3 10h18"/></svg>{%- endcapture -%}
<style>
  .novedades-page {
    --nv-accent: var(--brand-primary, #3c932f);
    --nv-accent-dark: var(--brand-primary-dark, #3c932f);
    --nv-ink: var(--brand-ink, #172b4d);
    --nv-text: var(--text, #2d3436);
  }
  /* Mismo borde, sombra y hover que .cl-card-vigente de Carreras */
  .novedades-page .nv-card {
    background-color: #fff;
    border: 1px solid rgba(60,147,47,0.35);
    box-shadow: 0 2px 10px rgba(60,147,47,0.1);
    transition: box-shadow .2s ease, transform .2s ease;
  }
  .novedades-page .nv-card:hover {
    box-shadow: 0 6px 20px rgba(60,147,47,0.25);
    transform: translateY(-2px);
  }
  .novedades-page .nv-title-link {
    color: var(--nv-ink);
    text-decoration: none;
  }
  .novedades-page .nv-title-link:hover,
  .novedades-page .nv-title-link:focus {
    color: var(--nv-accent);
    text-decoration: underline;
  }
  .novedades-page .nv-badge {
    background: linear-gradient(135deg, var(--nv-accent) 0%, var(--nv-accent-dark) 100%);
    font-size: .75rem;
    letter-spacing: .5px;
  }
  .novedades-page .nv-excerpt {
    font-family: "Poppins", sans-serif;
    font-size: 0.875rem;
    line-height: 1.7;
    color: var(--nv-text);
  }
  .novedades-page .nv-link {
    font-size: .9rem;
    color: var(--nv-accent-dark);
    font-weight: 600;
  }
  .novedades-page .nv-card-col[hidden] { display: none !important; }
  /* Paginado: botones separados, mismo estilo que site-botones.css */
  .novedades-page .pagination {
    align-items: center;
    gap: .5rem;
  }
  .novedades-page .pagination .page-link {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: .5rem;
    min-width: 40px;
    height: 40px;
    margin: 0;
    padding: 0 .75rem;
    color: var(--nv-accent);
    background-color: #fff;
    border: 1px solid transparent;
    border-radius: var(--radius-sm, 8px);
    font-size: .9rem;
    font-weight: 600;
    white-space: nowrap;
    transition: background-color .2s ease, color .2s ease;
  }
  .novedades-page .pagination .nv-page-nav .page-link {
    padding: 0 1.25rem;
    border-color: var(--nv-accent);
  }
  .novedades-page .pagination button.page-link:hover {
    background-color: var(--brand-primary-soft, #eaf7e8);
  }
  .novedades-page .pagination .page-link:focus { box-shadow: none; }
  .novedades-page .pagination .page-link:focus-visible {
    outline: 3px solid rgba(60,147,47,0.45);
    outline-offset: 2px;
  }
  .novedades-page .pagination .page-item.active .page-link,
  .novedades-page .pagination .nv-page-nav:not(.disabled) .page-link:hover {
    color: #fff;
    background-color: var(--nv-accent);
  }
  .novedades-page .pagination .page-item.disabled .page-link { color: #9aa3a8; }
  .novedades-page .pagination .nv-page-nav.disabled .page-link { border-color: var(--border, #e3ece2); }
  .novedades-page .nv-page-summary { display: none; }
  /* En mobile: flecha, "Página X de Y", flecha */
  @media (max-width: 575.98px) {
    .novedades-page .nv-page-number-item,
    .novedades-page .nv-page-ellipsis,
    .novedades-page .nv-page-nav-text { display: none !important; }
    .novedades-page .nv-page-summary { display: list-item; }
    .novedades-page .pagination .nv-page-nav .page-link { padding: 0; }
  }
</style>
{%- assign novedades = site.novedades | sort: "date" | reverse -%}
<div class="novedades-page">
<!-- Hero (cabecera común: _sass/_page-hero.scss) -->
<div class="page-hero px-3 px-md-5">
<div class="container-fluid">
<h1 class="page-hero__titulo">Novedades <span class="page-hero__acento">UNAHUR</span></h1>
<div class="page-hero__linea"></div>
<p class="page-hero__bajada">Enterate de las últimas noticias, eventos, inscripciones y todo lo que pasa en la comunidad de informática.</p>
</div>
</div>
<!-- Contenido -->
<div class="py-5 px-3 px-md-5">
<div class="container-fluid">
{%- if novedades.size > 0 -%}
{%- assign destacada = novedades.first -%}
<div class="nv-card card rounded-3 p-3 mb-4">
<div class="row g-4 align-items-center">
<div class="col-lg-7">
{%- if destacada.imagen -%}
<a href="{{ destacada.url | relative_url }}"><img src="{{ destacada.imagen | relative_url }}" alt="{{ destacada.title }}" class="w-100 d-block rounded-3" style="height:320px; object-fit:cover;"></a>
{%- else -%}
<a href="{{ destacada.url | relative_url }}" class="d-flex align-items-center justify-content-center rounded-3" style="height:320px; background:rgba(60,147,47,0.12);"><span class="d-flex align-items-center justify-content-center rounded-circle text-white" style="width:80px; height:80px; background:#3c932f;">{{ icon_default }}</span></a>
{%- endif -%}
</div>
<div class="col-lg-5 pe-lg-4">
<div class="d-flex align-items-center flex-wrap gap-3">
{%- if destacada.categoria -%}
<span class="badge rounded-pill px-3 py-2 text-uppercase fw-semibold text-white nv-badge">{{ destacada.categoria }}</span>
{%- endif -%}
<span class="small text-muted d-inline-flex align-items-center">{{ icon_cal }}{{ destacada.date | date: "%d/%m/%Y" }}</span>
</div>
<h2 class="h3 fw-bolder mt-3 mb-3"><a href="{{ destacada.url | relative_url }}" class="nv-title-link">{{ destacada.title }}</a></h2>
<p class="nv-excerpt">{{ destacada.descripcion | default: destacada.excerpt | strip_html | strip | truncate: 220 }}</p>
<a href="{{ destacada.url | relative_url }}" class="nv-link text-decoration-none d-block text-end mt-3">Leer más →</a>
</div>
</div>
</div>
<div class="row row-cols-1 row-cols-md-2 row-cols-lg-3 g-4" id="novedades-grid">
{%- for novedad in novedades offset:1 -%}
{%- assign cat = novedad.categoria | downcase -%}
<div class="col nv-card-col">
<div class="nv-card card rounded-3 h-100 p-2">
{%- if novedad.imagen -%}
<a href="{{ novedad.url | relative_url }}"><img src="{{ novedad.imagen | relative_url }}" alt="{{ novedad.title }}" class="w-100 d-block rounded-3" style="height:150px; object-fit:cover;"></a>
{%- else -%}
<a href="{{ novedad.url | relative_url }}" class="d-flex align-items-center justify-content-center rounded-3" style="height:150px; background:rgba(60,147,47,0.12);"><span class="d-flex align-items-center justify-content-center rounded-circle text-white" style="width:56px; height:56px; background:#3c932f;">
{%- if cat contains "inscrip" -%}{{ icon_cap }}{%- elsif cat contains "plan" -%}{{ icon_book }}{%- elsif cat contains "carrera" -%}{{ icon_swap }}{%- else -%}{{ icon_default }}{%- endif -%}
</span></a>
{%- endif -%}
<div class="card-body d-flex flex-column px-2 pb-2">
{%- if novedad.categoria -%}
<span class="badge rounded-pill px-3 py-2 text-uppercase fw-semibold text-white nv-badge align-self-start">{{ novedad.categoria }}</span>
{%- endif -%}
<span class="small text-muted d-inline-flex align-items-center mt-2">{{ icon_cal }}{{ novedad.date | date: "%d/%m/%Y" }}</span>
<h5 class="fs-6 fw-bold mt-2 mb-2"><a href="{{ novedad.url | relative_url }}" class="nv-title-link">{{ novedad.title }}</a></h5>
<p class="nv-excerpt flex-grow-1">{{ novedad.descripcion | default: novedad.excerpt | strip_html | strip | truncate: 100 }}</p>
<a href="{{ novedad.url | relative_url }}" class="nv-link text-decoration-none mt-auto pt-2 align-self-end">Leer más →</a>
</div>
</div>
</div>
{%- endfor -%}
</div>
<nav class="d-flex justify-content-center mt-5" id="novedades-pagination" aria-label="Paginación de novedades"><ul class="pagination flex-wrap justify-content-center mb-0"></ul></nav>
{%- else -%}
<div class="text-center text-muted py-5"><p>No hay novedades publicadas aún.</p></div>
{%- endif -%}
</div>
</div>
</div>
<script>
(() => {
  const grid = document.getElementById("novedades-grid");
  const pagination = document.getElementById("novedades-pagination");
  const list = pagination.querySelector("ul");
  if (!grid || !list) return;

  const cards = [...grid.querySelectorAll(".nv-card-col")];
  const pageSize = 6;
  const pageCount = Math.ceil(cards.length / pageSize);
  if (pageCount <= 1) return;

  let currentPage = 1;

  const createItem = (text, options = {}) => {
    const { ariaLabel, onClick, className = "", active = false, disabled = false, arrow = "" } = options;
    const item = document.createElement("li");
    item.className = `page-item ${className}`.trim();
    if (active) {
      item.classList.add("active");
      item.setAttribute("aria-current", "page");
    }
    if (disabled) item.classList.add("disabled");
    const link = document.createElement("button");
    link.type = "button";
    link.className = "page-link";
    if (arrow) {
      const label = document.createElement("span");
      label.className = "nv-page-nav-text";
      label.textContent = text;
      const icon = document.createElement("span");
      icon.textContent = arrow;
      icon.setAttribute("aria-hidden", "true");
      link.append(...(arrow === "←" ? [icon, label] : [label, icon]));
    } else {
      link.textContent = text;
    }
    if (ariaLabel) link.setAttribute("aria-label", ariaLabel);
    if (disabled) link.disabled = true;
    if (onClick && !disabled) link.addEventListener("click", onClick);
    item.appendChild(link);
    return item;
  };

  const createEllipsis = () => {
    const item = document.createElement("li");
    item.className = "page-item disabled nv-page-ellipsis";
    const span = document.createElement("span");
    span.className = "page-link";
    span.textContent = "…";
    span.setAttribute("aria-hidden", "true");
    item.appendChild(span);
    return item;
  };

  const summary = document.createElement("li");
  summary.className = "page-item nv-page-summary";
  summary.tabIndex = -1;
  const summaryLink = document.createElement("span");
  summaryLink.className = "page-link";
  summaryLink.setAttribute("aria-live", "polite");
  summary.appendChild(summaryLink);

  const visiblePages = () => {
    const pages = new Set([1, pageCount]);
    const addRange = (start, end) => {
      for (let page = start; page <= end; page++) {
        if (page >= 1 && page <= pageCount) pages.add(page);
      }
    };
    addRange(currentPage - 1, currentPage + 1);
    if (currentPage <= 4) addRange(2, 5);
    if (currentPage >= pageCount - 3) addRange(pageCount - 4, pageCount - 1);
    const sorted = [...pages].sort((a, b) => a - b);
    const result = [];
    sorted.forEach((page, index) => {
      if (index > 0 && page - sorted[index - 1] > 1) result.push("…");
      result.push(page);
    });
    return result;
  };

  const renderPages = () => {
    list.replaceChildren();
    list.appendChild(createItem("Anterior", {
      ariaLabel: "Página anterior",
      arrow: "←",
      className: "nv-page-nav",
      disabled: currentPage === 1,
      onClick: () => goTo(currentPage - 1)
    }));
    list.appendChild(summary);
    visiblePages().forEach((page) => {
      if (page === "…") {
        list.appendChild(createEllipsis());
        return;
      }
      list.appendChild(createItem(String(page), {
        ariaLabel: `Página ${page}`,
        className: "nv-page-number-item",
        active: page === currentPage,
        onClick: () => goTo(page)
      }));
    });
    list.appendChild(createItem("Siguiente", {
      ariaLabel: "Página siguiente",
      arrow: "→",
      className: "nv-page-nav",
      disabled: currentPage === pageCount,
      onClick: () => goTo(currentPage + 1)
    }));
  };

  const render = () => {
    summaryLink.textContent = `Página ${currentPage} de ${pageCount}`;
    cards.forEach((card, index) => {
      card.hidden = index < (currentPage - 1) * pageSize || index >= currentPage * pageSize;
    });
    renderPages();
  };

  const goTo = (page) => {
    currentPage = page;
    render();
    const active = list.querySelector(".active .page-link");
    if (active && active.getClientRects().length) active.focus();
    else summary.focus();
  };

  render();
})();
</script>
