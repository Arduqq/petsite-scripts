// ==UserScript==
// @name         Dog Online Wiki Links
// @namespace    dogonline-wiki-links
// @version      1.5.0
// @description  Adds a small wiki smiley to every item that opens its page on dogonline.wiki
// @match        *://dogonline.net/*
// @match        *://*.dogonline.net/*
// @run-at       document-start
// @grant        none
// @noframes
// ==/UserScript==

(function () {
  'use strict';

  const PAGES = {
    auction: true,
    cooking: true,
    trading: true,
    doghouse: true,
    shopsAndOthers: true,
  };

  const WIKI_BASE = 'https://dogonline.wiki/wiki/';

  const ICON_SIZE = 16;

  const ITEM_BOXES = [
    'ItemCard_card',
    'cooking_recipeItemIcon',
    'trading_tradeItemIcon',
  ];

  const RENAMES = {};

  const CAPTION = '[class*="ItemCard_name"]';

  const ICON = 'data:image/gif;base64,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';

  const BOX_SELECTOR = ITEM_BOXES.map((name) => `[class*="${name}"]`).join(',');
  const BADGE = 'data-wiki-badge';
  const ANCHOR = 'data-wiki-anchor';

  function currentPage() {
    const isOpen = (page) => document.querySelector(`[class^="${page}_"], [class*=" ${page}_"]`);
    return Object.keys(PAGES).find(isOpen) || 'shopsAndOthers';
  }

  function wikiUrl(itemName) {
    const title = (RENAMES[itemName] || itemName).trim().replace(/\s+/g, '_');
    return WIKI_BASE + encodeURIComponent(title).replace(/%2F/g, '/');
  }

  function updateBox(box) {
    const caption = box.querySelector(CAPTION);
    const img = box.querySelector('img[alt]');
    const name = (caption ? caption.textContent : img ? img.alt : '').trim();
    let badge = box.querySelector(`[${BADGE}]`);

    if (!name) {
      if (badge) badge.remove();
      return;
    }

    if (!badge) {
      badge = document.createElement('a');
      badge.target = '_blank';
      badge.rel = 'noopener';
      badge.tabIndex = -1;
      badge.draggable = false;
      if (caption) {
        badge.setAttribute(BADGE, 'caption');
        caption.appendChild(badge);
      } else {
        badge.setAttribute(BADGE, 'corner');
        if (getComputedStyle(box).position === 'static') box.setAttribute(ANCHOR, '');
        box.appendChild(badge);
      }
    }

    const url = wikiUrl(name);
    if (badge.href !== url) {
      badge.href = url;
      badge.title = `${name} on the Dog Online Wiki`;
    }
  }

  function updateAll() {
    if (!document.head) return;
    if (!style.isConnected) document.head.appendChild(style);
    if (PAGES[currentPage()]) {
      document.querySelectorAll(BOX_SELECTOR).forEach(updateBox);
    } else {
      document.querySelectorAll(`[${BADGE}]`).forEach((badge) => badge.remove());
    }
  }

  function badgeAt(event) {
    const target = event.target;
    if (!(target instanceof Element)) return null;

    const direct = target.closest(`[${BADGE}]`);
    if (direct) return { badge: direct, direct: true };

    const button = target.closest('button');
    if (!button) return null;
    for (const badge of button.querySelectorAll(`[${BADGE}]`)) {
      const r = badge.getBoundingClientRect();
      if (event.clientX >= r.left && event.clientX <= r.right &&
          event.clientY >= r.top && event.clientY <= r.bottom) {
        return { badge, direct: false };
      }
    }
    return null;
  }

  function onPointer(event) {
    const hit = badgeAt(event);
    if (!hit) return;
    event.stopImmediatePropagation();

    const opens = event.type === 'click' || (event.type === 'auxclick' && event.button === 1);
    if (opens && !hit.direct) {
      event.preventDefault();
      window.open(hit.badge.href, '_blank', 'noopener');
    }
  }

  for (const type of ['pointerdown', 'pointerup', 'mousedown', 'mouseup',
                      'touchstart', 'touchend', 'click', 'auxclick']) {
    window.addEventListener(type, onPointer, { capture: true });
  }

  const style = document.createElement('style');
  style.textContent = `
    [${ANCHOR}] { position: relative; }
    a[${BADGE}] {
      width: ${ICON_SIZE}px;
      height: ${ICON_SIZE}px;
      padding: 0;
      background: url("${ICON}") center / contain no-repeat;
      cursor: pointer;
    }
    a[${BADGE}="caption"] {
      display: inline;
      padding: 4px 0 4px ${ICON_SIZE + 7}px;
      font: inherit;
      background-position: right center;
      background-size: ${ICON_SIZE}px ${ICON_SIZE}px;
      text-decoration: none;
    }
    a[${BADGE}="caption"]::before { content: "\\2060"; }
    a[${BADGE}="corner"] {
      position: absolute;
      top: 0;
      right: 0;
      z-index: 5;
      display: block;
      margin: 0;
    }
    a[${BADGE}="corner"]::after { content: ""; position: absolute; inset: -3px; }
    a[${BADGE}]:hover { filter: brightness(1.1); }
  `;

  let queued = false;
  new MutationObserver(() => {
    if (queued) return;
    queued = true;
    requestAnimationFrame(() => {
      queued = false;
      updateAll();
    });
  }).observe(document, {
    childList: true,
    subtree: true,
    characterData: true,
    attributes: true,
    attributeFilter: ['alt'],
  });

  updateAll();
})();
