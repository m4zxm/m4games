/**
 * M4 GAMES — Interactive Gaming Platform Controller
 * Pure Vanilla JS • Zero External Dependencies • Pre-Launch Showcase Edition
 */

(() => {
  'use strict';

  /* ==========================================================================
     1. CATEGORIES & CATALOG DATA (EVERY TITLE CLEARLY MARKED COMING SOON)
     ========================================================================== */
  const CATEGORIES = [
    { name: 'Action', icon: '⚡', tagline: 'High-velocity combat' },
    { name: 'Adventure', icon: '🧭', tagline: 'Uncharted worlds' },
    { name: 'Arcade', icon: '🕹️', tagline: 'Pure reflex mastery' },
    { name: 'Board', icon: '♟️', tagline: 'Tactical tabletop' },
    { name: 'Card', icon: '🃏', tagline: 'Deck-building duels' },
    { name: 'Clicker', icon: '🖱️', tagline: 'Incremental empires' },
    { name: 'Driving', icon: '🚘', tagline: 'Precision asphalt' },
    { name: 'Puzzle', icon: '❖', tagline: 'Spatial logic' },
    { name: 'Shooting', icon: '⌖', tagline: 'Tactical aim' },
    { name: 'Simulation', icon: '⚙', tagline: 'Deep systems' },
    { name: 'Sports', icon: '🏆', tagline: 'Stadium glory' },
    { name: 'Strategy', icon: '♛', tagline: 'Grand command' },
    { name: 'Racing', icon: '🏁', tagline: 'Apex speed' },
    { name: 'Horror', icon: '👁', tagline: 'Atmospheric dread' },
    { name: 'Survival', icon: '🔥', tagline: 'Endure the wild' },
    { name: 'RPG', icon: '⚔️', tagline: 'Epic progression' },
    { name: 'Casual', icon: '✦', tagline: 'Instant sessions' },
    { name: 'Multiplayer', icon: '◈', tagline: 'Squad arenas' }
  ];

  /* High-reliability Unsplash monochrome/cyber/gaming photography */
  const IMG = {
    cyber1: 'https://images.unsplash.com/photo-1542751371-adc38448a05e?auto=format&fit=crop&w=900&q=80',
    cyber2: 'https://images.unsplash.com/photo-1511512578047-dfb367046420?auto=format&fit=crop&w=900&q=80',
    racing1: 'https://images.unsplash.com/photo-1511919884226-fd3cad34687c?auto=format&fit=crop&w=900&q=80',
    chess1: 'https://images.unsplash.com/photo-1529699211952-734e80c4d42b?auto=format&fit=crop&w=900&q=80',
    space1: 'https://images.unsplash.com/photo-1451187580459-43490279c0fa?auto=format&fit=crop&w=900&q=80',
    controller: 'https://images.unsplash.com/photo-1550745165-9bc0b252726f?auto=format&fit=crop&w=900&q=80',
    neonDark: 'https://images.unsplash.com/photo-1518709268805-4e9042af9f23?auto=format&fit=crop&w=900&q=80',
    stadium: 'https://images.unsplash.com/photo-1574629810360-7efbbe195018?auto=format&fit=crop&w=900&q=80',
    cards: 'https://images.unsplash.com/photo-1541278107931-e006523892df?auto=format&fit=crop&w=900&q=80',
    forest: 'https://images.unsplash.com/photo-1509198397868-475647b2a1e5?auto=format&fit=crop&w=900&q=80',
    mech: 'https://images.unsplash.com/photo-1535223289827-42f1e9919769?auto=format&fit=crop&w=900&q=80',
    gridBg: 'https://images.unsplash.com/photo-1526374965328-7f61d4dc18c5?auto=format&fit=crop&w=900&q=80'
  };

  const HERO_SLIDES = [
    {
      eyebrow: 'M4 GAMES • OFFICIAL PRE-LAUNCH',
      title: 'Precision Browser Gaming, Reimagined in Monochrome.',
      desc: 'Zero downloads. Instant WebGL performance. Explore our inaugural slate of M4 Originals and partner titles currently in final studio polish.',
      ctaPrimary: 'Explore M4 Originals',
      actionType: 'nav',
      actionTarget: 'originals',
      image: IMG.cyber1
    },
    {
      eyebrow: 'COMING SOON • FLAGSHIP ARENA',
      title: 'OBSIDIAN PROTOCOL: Tactical 5v5 Extraction',
      desc: 'Built exclusively by M4 Studios. Outsmart rival squads in brutalist concrete megastructures where sound and shadow decide every round.',
      ctaPrimary: 'Inspect Game Details',
      actionType: 'game',
      actionTarget: 'obsidian-protocol',
      image: IMG.mech
    },
    {
      eyebrow: 'EARLY ACCESS WISHLIST OPEN',
      title: 'Reserve Your Gamertag Before Season 0 Launch',
      desc: 'Create a local founder profile today, bookmark the titles you want first, and get priority alerts when playable builds unlock.',
      ctaPrimary: 'Open Founder Account',
      actionType: 'auth',
      actionTarget: '',
      image: IMG.space1
    }
  ];

  const GAMES = [
    {
      id: 'obsidian-protocol',
      title: 'Obsidian Protocol',
      category: 'Shooting',
      tags: ['top', 'originals', 'hot', 'multiplayer', 'featured'],
      popularity: 99,
      image: IMG.mech,
      desc: 'High-stakes tactical squad shooter set inside brutalist orbital vaults. Features destructible cover, zero-UI minimalist HUD, and ranked 5v5 extraction.'
    },
    {
      id: 'apex-zero-drift',
      title: 'Apex Zero: Night Drift',
      category: 'Racing',
      tags: ['top', 'featured', 'hot', 'driving'],
      popularity: 96,
      image: IMG.racing1,
      desc: 'Midnight touge and wet-asphalt street racing engineered with realistic weight transfer and custom monochrome aero tuning.'
    },
    {
      id: 'monolith-chess',
      title: 'Monolith Grandmaster',
      category: 'Board',
      tags: ['top', 'originals', 'strategy', 'multiplayer'],
      popularity: 92,
      image: IMG.chess1,
      desc: 'Ultra-clean competitive chess and blitz tournaments with real-time ELO matchmaking and post-match neural analysis.'
    },
    {
      id: 'void-runner-m4',
      title: 'Void Runner M4',
      category: 'Action',
      tags: ['top', 'originals', 'hot', 'new', 'featured'],
      popularity: 98,
      image: IMG.cyber1,
      desc: 'Breakneck cyber-parkour across collapsing megastructures. Chain wall-runs, kinetic dashes, and grapple hooks against global ghost records.'
    },
    {
      id: 'eclipse-syndicate',
      title: 'Eclipse Syndicate',
      category: 'Strategy',
      tags: ['top', 'featured', 'new', 'recommended'],
      popularity: 90,
      image: IMG.gridBg,
      desc: 'Command covert intelligence networks across a shadowy metropolis. Balance resources, hack rival grids, and control every district.'
    },
    {
      id: 'chrome-colosseum',
      title: 'Chrome Colosseum',
      category: 'Multiplayer',
      tags: ['top', 'multiplayer', 'hot', 'action'],
      popularity: 94,
      image: IMG.cyber2,
      desc: 'Fast-paced 16-player arena combat with physics-driven melee weapons and dynamic shrinking stages.'
    },
    {
      id: 'cipher-deck',
      title: 'Cipher Deck',
      category: 'Card',
      tags: ['featured', 'new', 'strategy', 'recommended'],
      popularity: 88,
      image: IMG.cards,
      desc: 'Roguelike tactical card battler where every card alters the arena geometry. Build unstoppable monochrome combos.'
    },
    {
      id: 'nocturne-ward',
      title: 'Nocturne Ward 09',
      category: 'Horror',
      tags: ['featured', 'new', 'adventure'],
      popularity: 91,
      image: IMG.forest,
      desc: 'First-person psychological survival horror. Armed only with a directional acoustic scanner, navigate an abandoned research facility.'
    },
    {
      id: 'vector-circuit',
      title: 'Vector Circuit',
      category: 'Arcade',
      tags: ['originals', 'trending', 'casual', 'new'],
      popularity: 87,
      image: IMG.controller,
      desc: 'Hypnotic retro-futuristic arcade reflex challenge synced to reactive minimalist synth pulses.'
    },
    {
      id: 'ashfall-outpost',
      title: 'Ashfall Outpost',
      category: 'Survival',
      tags: ['trending', 'updated', 'multiplayer', 'popular'],
      popularity: 93,
      image: IMG.space1,
      desc: 'Endure perpetual winter on a desolate exoplanet. Manage thermal generators, fortify shelters, and scavenge ancient relays.'
    },
    {
      id: 'striker-eleven',
      title: 'Striker Eleven Pro',
      category: 'Sports',
      tags: ['trending', 'multiplayer', 'popular'],
      popularity: 89,
      image: IMG.stadium,
      desc: 'Responsive 5v5 street and stadium football with skill-based curved shots, manual passes, and club leagues.'
    },
    {
      id: 'quantum-forge',
      title: 'Quantum Forge Idle',
      category: 'Clicker',
      tags: ['trending', 'casual', 'updated', 'recommended'],
      popularity: 85,
      image: IMG.neonDark,
      desc: 'Automate sub-atomic reactors, unlock prestige dimensions, and optimize exponential production trees.'
    },
    {
      id: 'shadow-chronicles',
      title: 'Shadow Chronicles',
      category: 'RPG',
      tags: ['trending', 'popular', 'adventure', 'recommended'],
      popularity: 95,
      image: IMG.forest,
      desc: 'Isometric dark-fantasy action RPG featuring deep skill constellations, craftable obsidian relics, and boss raids.'
    },
    {
      id: 'metro-architect',
      title: 'Metro Architect',
      category: 'Simulation',
      tags: ['updated', 'puzzle', 'strategy'],
      popularity: 84,
      image: IMG.gridBg,
      desc: 'Design hyper-efficient underground transit networks for millions of commuters under strict budget and terrain constraints.'
    },
    {
      id: 'prism-shift',
      title: 'Prism Shift',
      category: 'Puzzle',
      tags: ['updated', 'casual', 'new'],
      popularity: 86,
      image: IMG.chess1,
      desc: 'Bend light beams and manipulate perspective illusions across 120 handcrafted architectural chambers.'
    },
    {
      id: 'nightline-courier',
      title: 'Nightline Courier',
      category: 'Driving',
      tags: ['updated', 'popular', 'new'],
      popularity: 90,
      image: IMG.racing1,
      desc: 'Deliver high-priority cargo across rain-slicked expressways while evading interceptors before dawn.'
    },
    {
      id: 'orbital-siege',
      title: 'Orbital Siege',
      category: 'Strategy',
      tags: ['multiplayer', 'popular', 'hot'],
      popularity: 91,
      image: IMG.space1,
      desc: 'Real-time fleet tactics in zero gravity. Position dreadnoughts, launch interceptor wings, and control asteroid choke points.'
    },
    {
      id: 'iron-odyssey',
      title: 'Iron Odyssey',
      category: 'Adventure',
      tags: ['popular', 'recommended', 'rpg'],
      popularity: 89,
      image: IMG.mech,
      desc: 'Pilot a customizable walker across ancient mechanical ruins to uncover the truth behind the Great Silence.'
    }
  ];

  const LEADERBOARD_PREVIEW = [
    { rank: '#01', player: 'Kairo_M4', division: 'Obsidian Elite', title: 'Obsidian Protocol', points: '14,850 FP' },
    { rank: '#02', player: 'VexNull', division: 'Obsidian Elite', title: 'Void Runner M4', points: '13,920 FP' },
    { rank: '#03', player: 'Silversmith', division: 'Platinum I', title: 'Monolith Grandmaster', points: '12,410 FP' },
    { rank: '#04', player: 'Nyx_09', division: 'Platinum I', title: 'Apex Zero: Night Drift', points: '11,780 FP' },
    { rank: '#05', player: 'ZeroLatency', division: 'Platinum II', title: 'Chrome Colosseum', points: '10,940 FP' }
  ];

  const DEMO_FRIENDS = [
    { name: 'Kairo_M4', tag: '#0001', status: 'Wishlisted Obsidian Protocol' },
    { name: 'VexNull', tag: '#0412', status: 'Exploring M4 Originals' },
    { name: 'Nyx_09', tag: '#0889', status: 'Offline • Ready for Launch' }
  ];

  const INFO_MODAL_CONTENT = {
    about: {
      title: 'About M4 GAMES',
      body: `<p><strong>M4 GAMES</strong> is an independent next-generation gaming platform crafted with a minimalist black-and-white visual philosophy.</p>
             <p>Our mission is to eliminate bloated launchers, noisy interfaces, and intrusive clutter—delivering instant, high-frame-rate browser and cloud titles directly to desktop and mobile devices.</p>
             <p>We are currently in our <strong>Pre-Launch Showcase Phase</strong>. Every title listed on the platform is actively undergoing development and quality assurance.</p>`
    },
    submit: {
      title: 'Submit a Game to M4 GAMES',
      body: `<p>Are you building a standout WebGL, HTML5, or cloud-ready game? Partner with M4 GAMES for our inaugural launch wave.</p>
             <p><strong>Developer Benefits:</strong></p>
             <ul>
               <li>• Featured placement on our monochrome storefront</li>
               <li>• Zero-friction instant browser loading</li>
               <li>• Built-in cloud saves, leaderboards, and creator revenue share</li>
             </ul>
             <p>Send build demos and studio decks to: <strong>developers@m4games.io</strong></p>`
    },
    faq: {
      title: 'Frequently Asked Questions',
      body: `<p><strong>When can I play the games listed on M4 GAMES?</strong><br/>All titles currently display a <em>COMING SOON</em> badge while our studio and partner teams finalize playable builds. Wishlist any game to receive launch alerts.</p>
             <p><strong>Will M4 GAMES work on phones and tablets?</strong><br/>Yes. M4 GAMES is engineered from the ground up for PCs, laptops, iOS, and Android browsers.</p>
             <p><strong>Are accounts live yet?</strong><br/>Right now you can create a local demo profile stored safely in your browser to save your favourites and preferences ahead of full cloud account rollout.</p>`
    },
    contact: {
      title: 'Contact M4 GAMES',
      body: `<p>Have press inquiries, partnership proposals, or platform feedback?</p>
             <p>• General & Support: <strong>support@m4games.io</strong><br/>
                • Studio Partnerships: <strong>developers@m4games.io</strong><br/>
                • Press & Media Kit: <strong>press@m4games.io</strong></p>`
    },
    privacy: {
      title: 'Privacy Policy',
      body: `<p>M4 GAMES respects player privacy. During our Pre-Launch Showcase, your wishlist, recently viewed games, and theme preferences are stored strictly locally on your device via browser <code>localStorage</code>.</p>
             <p>No personal data is sold or shared with third-party advertising networks.</p>`
    },
    terms: {
      title: 'Terms of Service',
      body: `<p>Welcome to M4 GAMES. By accessing this preview platform, you acknowledge that all game titles, artwork, and features are pre-release showcases subject to refinement prior to public launch.</p>
             <p>The M4 GAMES brand, mascot logo, and platform interface are proprietary intellectual property of M4 GAMES.</p>`
    },
    safety: {
      title: 'Safe Gaming Guidelines',
      body: `<p>M4 GAMES is committed to building a fair, respectful, and inclusive competitive environment:</p>
             <ul>
               <li>• Zero tolerance for cheating, exploits, or automated bots.</li>
               <li>• Respect fellow players in squads and community spaces.</li>
               <li>• Balanced session reminders to support healthy gaming habits.</li>
             </ul>`
    },
    social: {
      title: 'Official M4 GAMES Channels',
      body: `<p>Follow official development updates, behind-the-scenes M4 Originals previews, and exact launch countdowns across our verified channels:</p>
             <p><strong>@M4GamesOfficial</strong> on X, Discord, YouTube, and Instagram.</p>`
    }
  };

  /* ==========================================================================
     2. STATE MANAGEMENT (LOCALSTORAGE PERSISTENCE)
     ========================================================================== */
  const STORAGE_KEY = 'm4_games_state_v1';

  const defaultState = {
    favourites: ['obsidian-protocol', 'void-runner-m4'],
    recentlyViewed: ['obsidian-protocol'],
    user: null,
    theme: 'obsidian',
    language: 'EN',
    notificationsRead: false,
    sentInvites: []
  };

  let state = loadState();
  let currentHeroIndex = 0;
  let heroTimer = null;
  let activeModalGameId = null;
  let currentFilter = {
    search: '',
    category: 'ALL',
    tag: 'ALL',
    sort: 'featured'
  };

  function loadState() {
    try {
      const saved = JSON.parse(localStorage.getItem(STORAGE_KEY));
      return saved ? { ...defaultState, ...saved } : { ...defaultState };
    } catch {
      return { ...defaultState };
    }
  }

  function saveState() {
    try {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
    } catch {
      /* Ignore storage quota errors */
    }
  }

  /* ==========================================================================
     3. INITIALIZATION & BOOT LOADER
     ========================================================================== */
  document.addEventListener('DOMContentLoaded', () => {
    applyTheme(state.theme);
    document.getElementById('language-select').value = state.language;

    renderSidebarCategories();
    renderCategoryCarousel();
    renderHeroCarousel();
    renderHomepageGrids();
    renderLeaderboards();
    renderNotifications();
    renderFriendsList();
    updateFavBadge();
    updateAuthUI();

    bindEvents();
    initScrollReveal();

    // Smooth dismiss of M4 GAMES loading screen
    setTimeout(() => {
      const loader = document.getElementById('loader-screen');
      if (loader) {
        loader.classList.add('fade-out');
        setTimeout(() => loader.remove(), 600);
      }
    }, 950);
  });

  /* ==========================================================================
     4. RENDERING FUNCTIONS
     ========================================================================== */
  function createGameCardHTML(game) {
    const isFav = state.favourites.includes(game.id);
    return `
      <article class="game-card" data-game-id="${game.id}" tabindex="0" role="button" aria-label="${game.title} - ${game.category} - Coming Soon">
        <div class="game-card-thumb-wrap">
          <span class="coming-soon-pill">COMING SOON</span>
          <button
            type="button"
            class="card-fav-btn ${isFav ? 'active' : ''}"
            data-fav-toggle="${game.id}"
            aria-label="${isFav ? 'Remove from favourites' : 'Add to favourites'}"
            title="${isFav ? 'Wishlisted' : 'Add to Wishlist'}"
          >
            ${isFav ? '♥' : '♡'}
          </button>
          <img src="${game.image}" alt="${game.title}" class="game-card-img" loading="lazy" />
          <div class="game-card-gradient"></div>
          <div class="game-card-info">
            <h3 class="game-card-title">${game.title}</h3>
            <div class="game-card-meta-row">
              <span>${game.category}</span>
              <span class="game-card-hover-cta">Details ›</span>
            </div>
          </div>
        </div>
      </article>
    `;
  }

  function renderSidebarCategories() {
    const list = document.getElementById('category-nav-list');
    const select = document.getElementById('filter-category-select');

    list.innerHTML = CATEGORIES.map(
      (cat) => `
      <li>
        <button class="nav-item" data-category="${cat.name}">
          <span class="nav-ico">${cat.icon}</span>
          <span class="nav-text">${cat.name}</span>
        </button>
      </li>
    `
    ).join('');

    CATEGORIES.forEach((cat) => {
      const opt = document.createElement('option');
      opt.value = cat.name;
      opt.textContent = cat.name;
      select.appendChild(opt);
    });
  }

  function renderCategoryCarousel() {
    const track = document.getElementById('category-carousel-track');
    track.innerHTML = CATEGORIES.slice(0, 12)
      .map(
        (cat) => `
      <button class="cat-pill-card" data-category-card="${cat.name}">
        <span class="cat-pill-icon">${cat.icon}</span>
        <div>
          <div class="cat-pill-title">${cat.name}</div>
          <div style="font-size:0.72rem;color:var(--text-secondary)">${cat.tagline}</div>
        </div>
      </button>
    `
      )
      .join('');
  }

  function renderHeroCarousel() {
    const slidesEl = document.getElementById('hero-slides');
    const dotsEl = document.getElementById('hero-dots');

    slidesEl.innerHTML = HERO_SLIDES.map(
      (slide, idx) => `
      <div class="hero-slide ${idx === 0 ? 'active' : ''}" data-slide-idx="${idx}">
        <div class="hero-slide-content">
          <span class="hero-eyebrow">${slide.eyebrow}</span>
          <h1 class="hero-title">${slide.title}</h1>
          <p class="hero-desc">${slide.desc}</p>
          <div class="hero-cta-group">
            <button class="btn-primary-pill" data-hero-action="${slide.actionType}" data-hero-target="${slide.actionTarget}">
              ${slide.ctaPrimary}
            </button>
            <button class="btn-outline-pill" id="hero-browse-btn-${idx}" data-hero-action="browse" data-hero-target="ALL">
              Browse Catalog
            </button>
          </div>
        </div>
        <div class="hero-slide-visual">
          <img src="${slide.image}" alt="${slide.title}" />
        </div>
      </div>
    `
    ).join('');

    dotsEl.innerHTML = HERO_SLIDES.map(
      (_, idx) => `
      <button class="hero-dot ${idx === 0 ? 'active' : ''}" data-hero-dot="${idx}" aria-label="Slide ${idx + 1}"></button>
    `
    ).join('');

    startHeroAutoplay();
  }

  function goToHeroSlide(index) {
    currentHeroIndex = (index + HERO_SLIDES.length) % HERO_SLIDES.length;
    document.querySelectorAll('.hero-slide').forEach((el, i) => {
      el.classList.toggle('active', i === currentHeroIndex);
    });
    document.querySelectorAll('.hero-dot').forEach((dot, i) => {
      dot.classList.toggle('active', i === currentHeroIndex);
    });
  }

  function startHeroAutoplay() {
    clearInterval(heroTimer);
    heroTimer = setInterval(() => {
      goToHeroSlide(currentHeroIndex + 1);
    }, 5500);
  }

  function renderHomepageGrids() {
    const byTag = (tag, limit) => GAMES.filter((g) => g.tags.includes(tag)).slice(0, limit);

    document.getElementById('grid-top-games').innerHTML = byTag('top', 6).map(createGameCardHTML).join('');
    document.getElementById('grid-featured-games').innerHTML = byTag('featured', 6).map(createGameCardHTML).join('');
    document.getElementById('grid-originals-games').innerHTML = byTag('originals', 4).map(createGameCardHTML).join('');
    document.getElementById('grid-trending-games').innerHTML = byTag('trending', 6).map(createGameCardHTML).join('');
    document.getElementById('grid-new-games').innerHTML = byTag('new', 6).map(createGameCardHTML).join('');
    document.getElementById('grid-recently-added').innerHTML = [...GAMES].reverse().slice(0, 6).map(createGameCardHTML).join('');
    document.getElementById('grid-multiplayer-games').innerHTML = byTag('multiplayer', 6).map(createGameCardHTML).join('');
    document.getElementById('grid-popular-games').innerHTML = [...GAMES]
      .sort((a, b) => b.popularity - a.popularity)
      .slice(0, 6)
      .map(createGameCardHTML)
      .join('');
    document.getElementById('grid-recommended-games').innerHTML = byTag('recommended', 6).map(createGameCardHTML).join('');
    document.getElementById('grid-browse-all').innerHTML = GAMES.map(createGameCardHTML).join('');
    document.getElementById('total-catalog-pill').textContent = `${GAMES.length} Titles • Coming Soon`;
  }

  function renderLeaderboards() {
    const tbody = document.getElementById('leaderboard-tbody');
    tbody.innerHTML = LEADERBOARD_PREVIEW.map(
      (row) => `
      <tr>
        <td><strong>${row.rank}</strong></td>
        <td>${row.player}</td>
        <td><span class="meta-pill outline">${row.division}</span></td>
        <td>${row.title} <small style="color:var(--text-muted)">(Coming Soon)</small></td>
        <td><strong>${row.points}</strong></td>
      </tr>
    `
    ).join('');
  }

  function renderNotifications() {
    const list = document.getElementById('notifications-list');
    const dot = document.getElementById('notif-dot');
    dot.classList.toggle('read', state.notificationsRead);

    const items = [
      { text: 'Welcome to M4 GAMES! All inaugural titles are in final pre-launch polish.', time: 'Just now' },
      { text: 'Obsidian Protocol & Void Runner M4 added to M4 Originals showcase.', time: '2 hours ago' },
      { text: 'Wishlist any Coming Soon title to receive early access alerts.', time: '1 day ago' }
    ];

    list.innerHTML = items
      .map(
        (n) => `
      <div class="notif-item ${state.notificationsRead ? '' : 'unread'}">
        <div>${n.text}</div>
        <span class="notif-time">${n.time}</span>
      </div>
    `
      )
      .join('');
  }

  function renderFriendsList() {
    const container = document.getElementById('friends-list-container');
    const allFriends = [
      ...DEMO_FRIENDS,
      ...state.sentInvites.map((name) => ({
        name,
        tag: '#NEW',
        status: 'Invite Pending (Demo)'
      }))
    ];

    container.innerHTML = allFriends
      .map(
        (f) => `
      <div class="friend-row">
        <div class="friend-info">
          <div class="friend-avatar">${f.name.slice(0, 2).toUpperCase()}</div>
          <div>
            <strong>${f.name}</strong> <span style="color:var(--text-muted);font-size:0.78rem">${f.tag}</span>
            <div class="friend-status">${f.status}</div>
          </div>
        </div>
        <span class="status-pill-preview">QUEUED</span>
      </div>
    `
      )
      .join('');
  }

  /* ==========================================================================
     5. NAVIGATION, SEARCH, & FILTERING ENGINE
     ========================================================================== */
  function showHomepage() {
    document.getElementById('homepage-view').classList.remove('hidden');
    document.getElementById('filter-view').classList.add('hidden');
    document.getElementById('leaderboards-view').classList.add('hidden');
    setActiveSidebarItem('home', null);
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }

  function showLeaderboards() {
    document.getElementById('homepage-view').classList.add('hidden');
    document.getElementById('filter-view').classList.add('hidden');
    document.getElementById('leaderboards-view').classList.remove('hidden');
    setActiveSidebarItem('leaderboards', null);
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }

  function applyFiltersAndRender(customTitle = null) {
    const homeView = document.getElementById('homepage-view');
    const filterView = document.getElementById('filter-view');
    const lbView = document.getElementById('leaderboards-view');

    homeView.classList.add('hidden');
    lbView.classList.add('hidden');
    filterView.classList.remove('hidden');

    document.getElementById('filter-category-select').value = currentFilter.category;
    document.getElementById('filter-tag-select').value = currentFilter.tag;
    document.getElementById('sort-select').value = currentFilter.sort;

    let results = [...GAMES];

    // Special tag: Recently Viewed
    if (currentFilter.tag === 'recent') {
      results = state.recentlyViewed
        .map((id) => GAMES.find((g) => g.id === id))
        .filter(Boolean);
    } else if (currentFilter.tag !== 'ALL') {
      results = results.filter((g) => g.tags.includes(currentFilter.tag));
    }

    if (currentFilter.category !== 'ALL') {
      results = results.filter(
        (g) => g.category.toLowerCase() === currentFilter.category.toLowerCase()
      );
    }

    if (currentFilter.search.trim() !== '') {
      const q = currentFilter.search.trim().toLowerCase();
      results = results.filter(
        (g) =>
          g.title.toLowerCase().includes(q) ||
          g.category.toLowerCase().includes(q) ||
          g.desc.toLowerCase().includes(q)
      );
    }

    // Sorting
    if (currentFilter.sort === 'popular') {
      results.sort((a, b) => b.popularity - a.popularity);
    } else if (currentFilter.sort === 'az') {
      results.sort((a, b) => a.title.localeCompare(b.title));
    } else if (currentFilter.sort === 'za') {
      results.sort((a, b) => b.title.localeCompare(a.title));
    }

    const headingEl = document.getElementById('filter-heading');
    if (customTitle) {
      headingEl.textContent = customTitle;
    } else if (currentFilter.search) {
      headingEl.textContent = `Search: "${currentFilter.search}"`;
    } else if (currentFilter.category !== 'ALL') {
      headingEl.textContent = `${currentFilter.category} Games`;
    } else if (currentFilter.tag !== 'ALL') {
      const labels = {
        originals: 'M4 Originals',
        hot: 'Hot Games',
        new: 'New Releases',
        updated: 'Recently Updated',
        multiplayer: 'Multiplayer Games',
        recent: 'Recently Viewed Titles'
      };
      headingEl.textContent = labels[currentFilter.tag] || 'Filtered Games';
    } else {
      headingEl.textContent = 'All Upcoming Games';
    }

    document.getElementById('filter-count-pill').textContent = `${results.length} Title${results.length === 1 ? '' : 's'}`;

    const grid = document.getElementById('filtered-games-grid');
    const noResults = document.getElementById('no-results-panel');

    if (results.length === 0) {
      grid.innerHTML = '';
      noResults.classList.remove('hidden');
    } else {
      noResults.classList.add('hidden');
      grid.innerHTML = results.map(createGameCardHTML).join('');
    }
  }

  function setActiveSidebarItem(navKey, categoryName) {
    document.querySelectorAll('.left-sidebar .nav-item').forEach((btn) => {
      btn.classList.remove('active');
      if (navKey && btn.dataset.nav === navKey) btn.classList.add('active');
      if (categoryName && btn.dataset.category === categoryName) btn.classList.add('active');
    });
  }

  /* ==========================================================================
     6. GAME DETAILS MODAL (COMING SOON) & FAVOURITES
     ========================================================================== */
  function openGameModal(gameId) {
    const game = GAMES.find((g) => g.id === gameId);
    if (!game) return;

    activeModalGameId = game.id;

    // Track in Recently Viewed
    state.recentlyViewed = [game.id, ...state.recentlyViewed.filter((id) => id !== game.id)].slice(0, 12);
    saveState();

    document.getElementById('modal-game-img').src = game.image;
    document.getElementById('modal-game-img').alt = game.title;
    document.getElementById('modal-game-title').textContent = game.title;
    document.getElementById('modal-game-category').textContent = game.category;
    document.getElementById('modal-game-tag').textContent = game.tags.includes('originals')
      ? 'M4 Original'
      : 'M4 Partner Showcase';
    document.getElementById('modal-game-desc').textContent = game.desc;

    updateModalFavButton();
    document.getElementById('game-detail-modal').classList.remove('hidden');
  }

  function updateModalFavButton() {
    if (!activeModalGameId) return;
    const isFav = state.favourites.includes(activeModalGameId);
    document.getElementById('modal-fav-icon').textContent = isFav ? '♥' : '♡';
    document.getElementById('modal-fav-label').textContent = isFav ? 'Wishlisted' : 'Add to Wishlist';
  }

  function toggleFavourite(gameId) {
    const idx = state.favourites.indexOf(gameId);
    const game = GAMES.find((g) => g.id === gameId);
    if (idx > -1) {
      state.favourites.splice(idx, 1);
      showToast(`Removed ${game ? game.title : 'game'} from Wishlist`);
    } else {
      state.favourites.push(gameId);
      showToast(`Added ${game ? game.title : 'game'} to Wishlist`);
    }
    saveState();
    updateFavBadge();
    syncHeartButtons(gameId);
    updateModalFavButton();
  }

  function syncHeartButtons(gameId) {
    const isFav = state.favourites.includes(gameId);
    document.querySelectorAll(`[data-fav-toggle="${gameId}"]`).forEach((btn) => {
      btn.classList.toggle('active', isFav);
      btn.textContent = isFav ? '♥' : '♡';
    });
  }

  function updateFavBadge() {
    document.getElementById('fav-badge-count').textContent = state.favourites.length;
  }

  function openMyGamesModal(activeTab = 'favourites') {
    document.getElementById('tab-fav-count').textContent = state.favourites.length;
    document.getElementById('tab-rec-count').textContent = state.recentlyViewed.length;

    document.querySelectorAll('#mygames-tabs .seg-btn').forEach((btn) => {
      btn.classList.toggle('active', btn.dataset.tab === activeTab);
    });

    const ids = activeTab === 'favourites' ? state.favourites : state.recentlyViewed;
    const games = ids.map((id) => GAMES.find((g) => g.id === id)).filter(Boolean);
    const container = document.getElementById('mygames-content');

    if (games.length === 0) {
      container.innerHTML = `<p style="color:var(--text-secondary);grid-column:1/-1;padding:24px 0;text-align:center;">
        ${activeTab === 'favourites' ? 'No wishlisted games yet. Click the heart icon on any game card.' : 'No games inspected yet.'}
      </p>`;
    } else {
      container.innerHTML = games.map(createGameCardHTML).join('');
    }

    document.getElementById('my-games-modal').classList.remove('hidden');
  }

  /* ==========================================================================
     7. THEME, AUTH & EVENT BINDINGS
     ========================================================================== */
  function applyTheme(themeName) {
    state.theme = themeName;
    document.documentElement.setAttribute('data-theme', themeName);
    document.querySelectorAll('#theme-selector .seg-btn').forEach((btn) => {
      btn.classList.toggle('active', btn.dataset.themeVal === themeName);
    });
    saveState();
  }

  function updateAuthUI() {
    const btnText = document.getElementById('auth-btn-text');
    const loggedOutView = document.getElementById('auth-logged-out-view');
    const loggedInView = document.getElementById('auth-logged-in-view');

    if (state.user) {
      btnText.textContent = state.user.username;
      loggedOutView.classList.add('hidden');
      loggedInView.classList.remove('hidden');
      document.getElementById('profile-display-name').textContent = state.user.username;
      document.getElementById('profile-display-email').textContent = state.user.email;
      document.getElementById('profile-avatar-initial').textContent = state.user.username.slice(0, 2).toUpperCase();
      document.getElementById('profile-fav-stat').textContent = state.favourites.length;
      document.getElementById('profile-rec-stat').textContent = state.recentlyViewed.length;
    } else {
      btnText.textContent = 'Log In';
      loggedOutView.classList.remove('hidden');
      loggedInView.classList.add('hidden');
    }
  }

  function closeAllPopovers() {
    document.getElementById('notifications-popover').classList.add('hidden');
    document.getElementById('settings-popover').classList.add('hidden');
  }

  function closeMobileSidebar() {
    document.getElementById('left-sidebar').classList.remove('mobile-open');
    document.getElementById('sidebar-backdrop').classList.add('hidden');
  }

  function showToast(message) {
    const container = document.getElementById('toast-container');
    const toast = document.createElement('div');
    toast.className = 'toast-msg';
    toast.textContent = message;
    container.appendChild(toast);
    setTimeout(() => {
      toast.style.opacity = '0';
      toast.style.transition = 'opacity 0.25s ease';
      setTimeout(() => toast.remove(), 260);
    }, 2400);
  }

  function initScrollReveal() {
    const observer = new IntersectionObserver(
      (entries) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            entry.target.classList.add('revealed');
            observer.unobserve(entry.target);
          }
        });
      },
      { threshold: 0.08 }
    );

    document.querySelectorAll('.reveal-section').forEach((sec) => observer.observe(sec));
  }

  function bindEvents() {
    // Sidebar Toggle (Desktop collapse + Mobile drawer)
    const sidebar = document.getElementById('left-sidebar');
    const mainViewport = document.getElementById('main-viewport');
    const backdrop = document.getElementById('sidebar-backdrop');
    const toggleBtn = document.getElementById('sidebar-toggle');

    toggleBtn.addEventListener('click', () => {
      if (window.innerWidth <= 768) {
        const isOpen = sidebar.classList.toggle('mobile-open');
        backdrop.classList.toggle('hidden', !isOpen);
      } else {
        const isCollapsed = sidebar.classList.toggle('collapsed');
        mainViewport.classList.toggle('expanded', isCollapsed);
        toggleBtn.setAttribute('aria-expanded', String(!isCollapsed));
      }
    });

    backdrop.addEventListener('click', closeMobileSidebar);

    // Brand Logo Home Click
    document.getElementById('brand-home-btn').addEventListener('click', (e) => {
      e.preventDefault();
      currentFilter = { search: '', category: 'ALL', tag: 'ALL', sort: 'featured' };
      document.getElementById('global-search-input').value = '';
      document.getElementById('search-clear-btn').classList.add('hidden');
      showHomepage();
      closeMobileSidebar();
    });

    // Main Sidebar Navigation
    document.getElementById('main-nav-list').addEventListener('click', (e) => {
      const btn = e.target.closest('.nav-item');
      if (!btn) return;
      const nav = btn.dataset.nav;
      closeMobileSidebar();

      if (nav === 'home') {
        showHomepage();
      } else if (nav === 'leaderboards') {
        showLeaderboards();
      } else {
        currentFilter = { search: '', category: 'ALL', tag: nav, sort: 'featured' };
        setActiveSidebarItem(nav, null);
        applyFiltersAndRender();
      }
    });

    // Category Sidebar Navigation
    document.getElementById('category-nav-list').addEventListener('click', (e) => {
      const btn = e.target.closest('.nav-item');
      if (!btn) return;
      const cat = btn.dataset.category;
      closeMobileSidebar();
      currentFilter = { search: '', category: cat, tag: 'ALL', sort: 'featured' };
      setActiveSidebarItem(null, cat);
      applyFiltersAndRender(`${cat} Games`);
    });

    // Category Top Pill Carousel
    const catTrack = document.getElementById('category-carousel-track');
    catTrack.addEventListener('click', (e) => {
      const card = e.target.closest('.cat-pill-card');
      if (!card) return;
      const cat = card.dataset.categoryCard;
      currentFilter = { search: '', category: cat, tag: 'ALL', sort: 'featured' };
      setActiveSidebarItem(null, cat);
      applyFiltersAndRender(`${cat} Games`);
    });

    document.getElementById('cat-prev').addEventListener('click', () => {
      catTrack.scrollBy({ left: -420, behavior: 'smooth' });
    });
    document.getElementById('cat-next').addEventListener('click', () => {
      catTrack.scrollBy({ left: 420, behavior: 'smooth' });
    });

    // Hero Carousel Controls
    document.getElementById('hero-prev').addEventListener('click', () => {
      goToHeroSlide(currentHeroIndex - 1);
      startHeroAutoplay();
    });
    document.getElementById('hero-next').addEventListener('click', () => {
      goToHeroSlide(currentHeroIndex + 1);
      startHeroAutoplay();
    });
    document.getElementById('hero-dots').addEventListener('click', (e) => {
      const dot = e.target.closest('.hero-dot');
      if (!dot) return;
      goToHeroSlide(Number(dot.dataset.heroDot));
      startHeroAutoplay();
    });
    document.getElementById('hero-slides').addEventListener('click', (e) => {
      const btn = e.target.closest('[data-hero-action]');
      if (!btn) return;
      const type = btn.dataset.heroAction;
      const target = btn.dataset.heroTarget;
      if (type === 'nav') {
        currentFilter = { search: '', category: 'ALL', tag: target, sort: 'featured' };
        setActiveSidebarItem(target, null);
        applyFiltersAndRender();
      } else if (type === 'game') {
        openGameModal(target);
      } else if (type === 'auth') {
        updateAuthUI();
        document.getElementById('auth-modal').classList.remove('hidden');
      } else if (type === 'browse') {
        currentFilter = { search: '', category: 'ALL', tag: 'ALL', sort: 'featured' };
        applyFiltersAndRender('Browse All Games');
      }
    });

    // Section "View all" & "Filter & Sort Catalog" buttons
    document.addEventListener('click', (e) => {
      const viewAllBtn = e.target.closest('[data-viewall]');
      if (viewAllBtn) {
        const tag = viewAllBtn.dataset.viewall;
        currentFilter = { search: '', category: 'ALL', tag, sort: 'featured' };
        applyFiltersAndRender();
      }
    });

    document.getElementById('btn-open-full-catalog').addEventListener('click', () => {
      currentFilter = { search: '', category: 'ALL', tag: 'ALL', sort: 'featured' };
      applyFiltersAndRender('Browse All Games');
    });

    // Global Search Bar + Keyboard Shortcut '/'
    const searchInput = document.getElementById('global-search-input');
    const searchClear = document.getElementById('search-clear-btn');

    searchInput.addEventListener('input', (e) => {
      const val = e.target.value;
      searchClear.classList.toggle('hidden', val.length === 0);
      currentFilter.search = val;
      if (val.trim() === '' && currentFilter.category === 'ALL' && currentFilter.tag === 'ALL') {
        showHomepage();
      } else {
        applyFiltersAndRender();
      }
    });

    searchClear.addEventListener('click', () => {
      searchInput.value = '';
      searchClear.classList.add('hidden');
      currentFilter.search = '';
      if (currentFilter.category === 'ALL' && currentFilter.tag === 'ALL') {
        showHomepage();
      } else {
        applyFiltersAndRender();
      }
      searchInput.focus();
    });

    document.addEventListener('keydown', (e) => {
      if (e.key === '/' && document.activeElement !== searchInput && !['INPUT', 'TEXTAREA'].includes(document.activeElement.tagName)) {
        e.preventDefault();
        searchInput.focus();
      } else if (e.key === 'Escape') {
        closeAllPopovers();
        document.querySelectorAll('.modal-overlay').forEach((m) => m.classList.add('hidden'));
      }
    });

    // Filter Toolbar Controls
    document.getElementById('filter-category-select').addEventListener('change', (e) => {
      currentFilter.category = e.target.value;
      applyFiltersAndRender();
    });
    document.getElementById('filter-tag-select').addEventListener('change', (e) => {
      currentFilter.tag = e.target.value;
      applyFiltersAndRender();
    });
    document.getElementById('sort-select').addEventListener('change', (e) => {
      currentFilter.sort = e.target.value;
      applyFiltersAndRender();
    });

    const resetAllFilters = () => {
      currentFilter = { search: '', category: 'ALL', tag: 'ALL', sort: 'featured' };
      searchInput.value = '';
      searchClear.classList.add('hidden');
      applyFiltersAndRender('All Upcoming Games');
    };

    document.getElementById('btn-reset-filters').addEventListener('click', resetAllFilters);
    document.getElementById('btn-clear-empty-search').addEventListener('click', resetAllFilters);
    document.getElementById('btn-back-home-filter').addEventListener('click', showHomepage);
    document.getElementById('btn-back-home-lb').addEventListener('click', showHomepage);

    // Delegated Game Card Click & Favourite Heart Click
    document.addEventListener('click', (e) => {
      const favBtn = e.target.closest('[data-fav-toggle]');
      if (favBtn) {
        e.stopPropagation();
        toggleFavourite(favBtn.dataset.favToggle);
        return;
      }

      const card = e.target.closest('.game-card');
      if (card) {
        openGameModal(card.dataset.gameId);
      }
    });

    document.addEventListener('keydown', (e) => {
      if (e.key === 'Enter' && document.activeElement.classList.contains('game-card')) {
        openGameModal(document.activeElement.dataset.gameId);
      }
    });

    // Game Details Modal Controls
    document.getElementById('close-game-modal').addEventListener('click', () => {
      document.getElementById('game-detail-modal').classList.add('hidden');
    });
    document.getElementById('modal-back-btn').addEventListener('click', () => {
      document.getElementById('game-detail-modal').classList.add('hidden');
    });
    document.getElementById('modal-fav-btn').addEventListener('click', () => {
      if (activeModalGameId) toggleFavourite(activeModalGameId);
    });

    // Header Popovers (Notifications & Settings)
    document.getElementById('btn-notifications').addEventListener('click', (e) => {
      e.stopPropagation();
      const pop = document.getElementById('notifications-popover');
      const wasHidden = pop.classList.contains('hidden');
      closeAllPopovers();
      if (wasHidden) pop.classList.remove('hidden');
    });

    document.getElementById('mark-all-read-btn').addEventListener('click', () => {
      state.notificationsRead = true;
      saveState();
      renderNotifications();
    });

    document.getElementById('btn-settings').addEventListener('click', (e) => {
      e.stopPropagation();
      const pop = document.getElementById('settings-popover');
      const wasHidden = pop.classList.contains('hidden');
      closeAllPopovers();
      if (wasHidden) pop.classList.remove('hidden');
    });

    document.getElementById('theme-selector').addEventListener('click', (e) => {
      const btn = e.target.closest('.seg-btn');
      if (!btn) return;
      applyTheme(btn.dataset.themeVal);
      showToast(`Theme set to ${btn.textContent}`);
    });

    document.getElementById('language-select').addEventListener('change', (e) => {
      state.language = e.target.value;
      saveState();
      showToast(`Language preference saved: ${e.target.options[e.target.selectedIndex].text}`);
    });

    document.addEventListener('click', (e) => {
      if (!e.target.closest('.dropdown-anchor')) closeAllPopovers();
    });

    // Header Modals: Friends, My Games, Auth/Profile
    document.getElementById('btn-friends').addEventListener('click', () => {
      closeAllPopovers();
      document.getElementById('friends-modal').classList.remove('hidden');
    });

    document.getElementById('btn-send-friend-req').addEventListener('click', () => {
      const input = document.getElementById('friend-search-input');
      const val = input.value.trim();
      if (!val) return;
      state.sentInvites.push(val);
      saveState();
      renderFriendsList();
      input.value = '';
      showToast(`Demo squad invite queued for ${val}`);
    });

    document.getElementById('btn-my-games').addEventListener('click', () => {
      closeAllPopovers();
      openMyGamesModal('favourites');
    });

    document.getElementById('mygames-tabs').addEventListener('click', (e) => {
      const btn = e.target.closest('.seg-btn');
      if (!btn) return;
      openMyGamesModal(btn.dataset.tab);
    });

    document.getElementById('btn-auth-profile').addEventListener('click', () => {
      closeAllPopovers();
      updateAuthUI();
      document.getElementById('auth-modal').classList.remove('hidden');
    });

    // Auth Login / Register Tabs & Form
    document.getElementById('auth-mode-tabs').addEventListener('click', (e) => {
      const btn = e.target.closest('.seg-btn');
      if (!btn) return;
      document.querySelectorAll('#auth-mode-tabs .seg-btn').forEach((b) => b.classList.remove('active'));
      btn.classList.add('active');
      const isRegister = btn.dataset.authMode === 'register';
      document.getElementById('auth-submit-btn').textContent = isRegister
        ? 'Create Local Founder Profile'
        : 'Continue to M4 GAMES';
    });

    document.getElementById('auth-form').addEventListener('submit', (e) => {
      e.preventDefault();
      const username = document.getElementById('auth-username').value.trim() || 'M4_Player';
      const email = document.getElementById('auth-email').value.trim() || 'player@m4games.io';
      state.user = { username, email };
      saveState();
      updateAuthUI();
      showToast(`Signed in as ${username}`);
    });

    document.getElementById('btn-logout').addEventListener('click', () => {
      state.user = null;
      saveState();
      updateAuthUI();
      showToast('Signed out of local profile');
    });

    // Footer Legal & Info Modals
    document.addEventListener('click', (e) => {
      const infoTrigger = e.target.closest('[data-info-modal]');
      if (!infoTrigger) return;
      e.preventDefault();
      const key = infoTrigger.dataset.infoModal;
      const content = INFO_MODAL_CONTENT[key];
      if (!content) return;
      document.getElementById('info-modal-title').textContent = content.title;
      document.getElementById('info-modal-body').innerHTML = content.body;
      document.getElementById('info-modal').classList.remove('hidden');
    });

    // Generic Modal Close Buttons & Backdrop Clicks
    document.querySelectorAll('[data-close-modal]').forEach((btn) => {
      btn.addEventListener('click', () => {
        document.getElementById(btn.dataset.closeModal).classList.add('hidden');
      });
    });

    document.querySelectorAll('.modal-overlay').forEach((overlay) => {
      overlay.addEventListener('click', (e) => {
        if (e.target === overlay) overlay.classList.add('hidden');
      });
    });
  }
})();
