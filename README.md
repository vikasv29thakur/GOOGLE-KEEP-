# GOOGLE-KEEP-
"A simple and responsive Google Keep clone built with [React/Firebase/Node/etc.]. Supports note creation, editing, pinning, archiving, and color customization. Designed for clean UI and smooth user experience."
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Google Keep Clone with Sliding Take Note & Dark/Light Toggle</title>
<style>
  /* Root variables */
  :root {
    --yellow: #f9ab00;
    --blue: #4285f4;
    --red: #ea4335;
    --green: #34a853;
    --purple: #9c27b0;
    --orange: #f57c00;

    --background-light: #fffbea;
    --text-light: #202124;
    --sidebar-bg-light: #fff8e1;

    --background-dark: #202124;
    --text-dark: #e8eaed;
    --sidebar-bg-dark: #1e1e1e;

    --sidebar-highlight-light: #fbc02d;
    --sidebar-highlight-dark: #5f4b0f;

    --header-bg-light: #fff;
    --header-bg-dark: #202124;
  }

  /* Global reset */
  * {
    box-sizing: border-box;
  }
body {
  margin: 0;
  font-family: 'Roboto', sans-serif;
  background-color: var(--background-light);
  color: var(--text-light);
  transition: background-color 0.3s, color 0.3s;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

body.dark {
    background-color: var(--background-dark);
    color: var(--text-dark);
  }

  /* ===== HEADER ===== */
  header {
    position: fixed;
    top: 0; left: 0;
    width: 100%;
    height: 56px;
    background-color: var(--header-bg-light);
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 0 12px;
    border-bottom: 1px solid #ddd;
    user-select: none;
    z-index: 400;
    transition: background-color 0.3s ease;
  }
  body.dark header {
    background-color: var(--header-bg-dark);
    border-color: #333;
  }

  /* Sidebar toggle button */
  #sidebarToggle {
    font-size: 24px;
    background: transparent;
    border: none;
    cursor: pointer;
    width: 38px; height: 38px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    color: var(--yellow);
    transition: color 0.3s ease;
  }
  #sidebarToggle:hover {
    background-color: rgba(249,171,0,0.2);
  }
  body.dark #sidebarToggle {
    color: var(--sidebar-highlight-dark);
  }
  body.dark #sidebarToggle:hover {
    background-color: rgba(95,75,15,0.2);
  }

  /* Search icon button */
  #searchIconBtn {
    font-size: 22px;
    background: transparent;
    border: none;
    cursor: pointer;
    width: 38px; height: 38px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    color: var(--text-light);
    transition: color 0.3s ease;
  }
  #searchIconBtn:hover {
    background-color: rgba(0,0,0,0.1);
  }
  body.dark #searchIconBtn {
    color: var(--text-dark);
  }
  body.dark #searchIconBtn:hover {
    background-color: rgba(255,255,255,0.15);
  }

  /* Refresh, Settings, Grid & Dark/Light toggle button */
  .headerBtn {
    font-size: 20px;
    background: transparent;
    border: none;
    cursor: pointer;
    width: 38px; height: 38px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    color: var(--text-light);
    transition: background-color 0.3s ease, color 0.3s ease;
  }
  .headerBtn:hover {
    background-color: rgba(0,0,0,0.1);
  }
  body.dark .headerBtn {
    color: var(--text-dark);
  }
  body.dark .headerBtn:hover {
    background-color: rgba(255,255,255,0.15);
  }

  /* Profile photo */
  #profilePhoto {
    height: 36px;
    width: 36px;
    border-radius: 50%;
    cursor: pointer;
    object-fit: cover;
    border: 2px solid var(--yellow);
    transition: border-color 0.3s ease;
  }
  #profilePhoto:hover {
    border-color: #fbc02d;
  }
  body.dark #profilePhoto {
    border-color: var(--sidebar-highlight-dark);
  }

  /* Dark/Light mode icon button style */
  #darkModeToggle {
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 22px;
    cursor: pointer;
    border-radius: 50%;
    border: none;
    background: transparent;
    color: var(--text-light);
    padding: 0;
    margin-left: 8px;
    transition: color 0.3s ease;
  }
  #darkModeToggle:hover {
    background-color: rgba(0,0,0,0.1);
  }
  body.dark #darkModeToggle {
    color: var(--text-dark);
  }
  body.dark #darkModeToggle:hover {
    background-color: rgba(255,255,255,0.15);
  }

  /* ===== SIDEBAR ===== */
  #sidebar {
    background-color: var(--sidebar-bg-light);
    color: var(--text-light);
    width: 250px;
    height: calc(100vh - 56px);
    position: fixed;
    top: 56px;
    left: 0;
    border-right: 1px solid #ddd;
    overflow-y: auto;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    /* Hide initially on mobile */
    transform: translateX(0);
    transition: transform 0.3s ease;
    z-index: 300;
  }
  body.dark #sidebar {
    background-color: var(--sidebar-bg-dark);
    color: var(--text-dark);
    border-color: #333;
  }
  #sidebar.hide {
    transform: translateX(-260px);
  }

  #sidebar nav ul {
    list-style: none;
    padding: 0;
    margin: 0;
  }
  #sidebar nav ul li {
    padding: 12px 24px;
    font-weight: 500;
    cursor: pointer;
    display: flex;
    align-items: center;
    gap: 15px;
    border-radius: 8px;
    transition: background-color 0.2s ease;
  }
  #sidebar nav ul li.active,
  #sidebar nav ul li:hover {
    background-color: var(--sidebar-highlight-light);
    color: var(--text-light);
  }
  body.dark #sidebar nav ul li.active,
  body.dark #sidebar nav ul li:hover {
    background-color: var(--sidebar-highlight-dark);
    color: var(--text-dark);
  }
  .icon {
    font-size: 20px;
    user-select: none;
  }
  .icon-notes {
    color: var(--yellow);
  }
  .icon-reminders {
    color: var(--red);
  }
  .icon-labels {
    color: var(--blue);
  }
  .icon-archive {
    color: var(--green);
  }
  .icon-trash {
    color: var(--purple);
  }

  /* Sidebar footer */
  #sidebarFooter {
    padding: 10px 10px 20px 10px;
    border-top: 1px solid #ddd;
    display: flex;
    flex-direction: column;
    gap: 10px;
    user-select: none;
  }
  body.dark #sidebarFooter {
    border-color: #333;
  }
  #sidebarFooter button {
    background: none;
    border: none;
    color: inherit;
    cursor: pointer;
    font-size: 16px;
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 10px 24px;
    border-radius: 8px;
    transition: background-color 0.2s ease;
    width: 100%;
    text-align: left;
  }
  #sidebarFooter button:hover {
    background-color: var(--sidebar-highlight-light);
    color: var(--text-light);
  }
  body.dark #sidebarFooter button:hover {
    background-color: var(--sidebar-highlight-dark);
    color: var(--text-dark);
  }
  #sidebarFooter button .icon {
    font-size: 20px;
  }

  /* ===== MAIN CONTENT ===== */
  #main {
    margin-left: 250px;
    padding: 20px;
    flex-grow: 1;
    overflow-y: auto;
    transition: margin-left 0.3s ease;
    margin-top: 144px; /* space for fixed header + take note expanded */
    min-height: calc(100vh - 56px);
  }
  @media (max-width: 768px) {
    #sidebar {
      transform: translateX(-260px);
      z-index: 600;
    }
    #sidebar.show {
      transform: translateX(0);
      box-shadow: 4px 0 8px rgba(0,0,0,0.3);
    }
    #main {
      margin-left: 0 !important;
      margin-top: 160px;
    }
  }

  /* ===== TAKE NOTE SECTION below HEADER ===== */
  #takeNoteSection {
    position: fixed;
    top: 56px;
    left: 250px;
    right: 0;
    background-color: var(--sidebar-bg-light);
    padding: 12px 20px;
    box-shadow: 0 1px 3px rgba(0,0,0,0.1);
    transition: background-color 0.3s ease, left 0.3s ease;
    z-index: 350;
  }
  body.dark #takeNoteSection {
    background-color: var(--sidebar-bg-dark);
  }
  @media (max-width: 768px) {
    #takeNoteSection {
      left: 0;
      padding: 8px 12px;
    }
  }

  /* Collapsed preview bar */
  #notePreview {
    border: 2px solid var(--yellow);
    border-radius: 20px;
    padding: 14px 16px;
    font-size: 16px;
    cursor: text;
    background-color: var(--sidebar-bg-light);
    color: var(--text-light);
    user-select: none;
    display: flex;
    align-items: center;
    justify-content: space-between;
    transition: background-color 0.3s ease, color 0.3s ease;
  }
  body.dark #notePreview {
    background-color: #333;
    color: var(--text-dark);
    border-color: var(--sidebar-highlight-dark);
  }

  /* Expanded form */
  #expandedForm {
    display: none;
    flex-direction: column;
    background-color: var(--sidebar-bg-light);
    padding: 10px 20px;
    border-radius: 10px;
    box-shadow: 0 2px 4px rgba(0,0,0,0.1);
    color: var(--text-light);
  }
  body.dark #expandedForm {
    background-color: #333333;
    color: var(--text-dark);
    box-shadow: 0 2px 5px rgba(0,0,0,0.9);
  }

  #taskInputExpanded {
    width: 100%;
    min-height: 64px;
    padding: 12px 14px;
    font-size: 16px;
    border: none;
    resize: vertical;
    border-radius: 8px;
    outline: none;
    background-color: inherit;
    color: inherit;
    font-family: 'Roboto', sans-serif;
    margin-bottom: 12px;
  }

  /* Toolbar with icons and buttons */
  #toolbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
  }
  #iconsContainer {
    display: flex;
    gap: 22px;
    align-items: center;
  }
  .toolIcon {
    cursor: pointer;
    font-size: 20px;
    user-select: none;
    transition: color 0.3s ease;
    color: var(--yellow);
  }
  .toolIcon.archiveIcon {
    color: var(--orange);
  }
  body.dark .toolIcon {
    color: var(--sidebar-highlight-dark);
  }
  .toolIcon:hover {
    filter: brightness(1.3);
  }

  /* Buttons in toolbar */
  #closeBtn, #addBtn {
    cursor: pointer;
    font-weight: 600;
    border-radius: 24px;
    font-size: 14px;
    padding: 6px 18px;
    margin-left: 10px;
    transition: background-color 0.3s ease;
    user-select: none;
    border: none;
  }
  #closeBtn {
    background: transparent;
    color: var(--red);
  }
  #closeBtn:hover {
    background-color: #fddede;
  }
  body.dark #closeBtn:hover {
    background-color: #631f1f;
  }
  #addBtn {
    background-color: var(--yellow);
    color: #202124;
  }
  #addBtn:hover {
    background-color: #fbc02d;
  }
  body.dark #addBtn {
    background-color: var(--sidebar-highlight-dark);
    color: var(--text-dark);
  }
  body.dark #addBtn:hover {
    background-color: #846d1f;
  }

  /* Task List Styling */
  #taskList {
    list-style: none;
    padding: 0;
    margin: 0;
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: 16px;
  }
  .taskCard {
    background-color: var(--sidebar-bg-light);
    border-radius: 10px;
    padding: 14px 18px;
    box-shadow: 0 2px 4px rgba(0,0,0,0.1);
    color: var(--text-light);
    display: flex;
    align-items: center;
    gap: 12px;
    font-size: 16px;
    word-break: break-word;
    transition: background-color 0.3s ease;
  }
  body.dark .taskCard {
    background-color: #333333;
    color: var(--text-dark);
    box-shadow: 0 2px 5px rgba(0,0,0,0.8);
  }
  .taskCard.completed {
    text-decoration: line-through;
    opacity: 0.6;
    background-color: #d1ffd6;
    color: #2e7d32;
  }
  body.dark .taskCard.completed {
    background-color: #26532b;
    color: #a5d6a7;
  }
  .taskCard input[type="checkbox"] {
    width: 22px;
    height: 22px;
    cursor: pointer;
    accent-color: var(--yellow);
  }
  .taskText {
    flex-grow: 1;
  }
  .deleteBtn {
    background: transparent;
    border: none;
    cursor: pointer;
    font-size: 20px;
    color: var(--red);
    transition: color 0.3s ease;
  }
  .deleteBtn:hover {
    color: #b71c1c;
  }
</style>
</head>
<body>
  <!-- HEADER -->
  <header role="banner" aria-label="Application header">
    <!-- Sidebar toggle hamburger -->
    <button id="sidebarToggle" aria-label="Toggle sidebar">☰</button>
    <!-- Search button -->
    <button id="searchIconBtn" aria-label="Open search">🔍</button>
    <!-- Search input -->
    <input id="headerSearch" type="search" placeholder="Search notes..." aria-label="Search notes" autocomplete="off" spellcheck="false" />
    <!-- Refresh button -->
    <button id="refreshBtn" class="headerBtn" aria-label="Refresh notes">⟳</button>
    <!-- Settings button -->
    <button id="settingsBtn" class="headerBtn" aria-label="Open settings">⚙</button>
    <!-- Apps grid button -->
    <button id="gridBtn" class="headerBtn" aria-label="Apps grid">☰</button>
    <!-- Dark/Light mode toggle button -->
    <button id="darkModeToggle" title="Toggle Dark/Light mode" aria-label="Toggle Dark/Light mode">🌙</button>
    <!-- Profile photo -->
    <img id="profilePhoto" src="https://i.pravatar.cc/36" alt="User profile photo" tabindex="0" aria-haspopup="true" aria-label="User profile options" />
  </header>

  <!-- TAKE NOTE section sliding from header -->
  <section id="takeNoteSection" aria-label="Take a note">
    <!-- Collapsed preview -->
    <div id="notePreview" tabindex="0" aria-label="Take a note">Take a note...</div>
    <!-- Expanded form -->
    <form id="expandedForm" autocomplete="off">
      <textarea id="taskInputExpanded" placeholder="Take a note..." aria-label="Note text"></textarea>
      <div id="toolbar" role="toolbar" aria-label="Note options">
        <div id="iconsContainer">
          <span class="toolIcon icon-text" title="Text color" aria-label="Text color">🎨</span>
          <span class="toolIcon archiveIcon" title="Archive" aria-label="Archive">📥</span>
        </div>
        <div>
          <button type="button" id="closeBtn" aria-label="Close note input">Close</button>
          <button type="submit" id="addBtn" aria-label="Add note">Add</button>
        </div>
      </div>
    </form>
  </section>

  <!-- SIDEBAR -->
  <aside id="sidebar" aria-label="Sidebar menu" class="hide">
    <nav>
      <ul>
        <li class="active" data-section="notes"><span class="icon icon-notes">💡</span>Notes</li>
        <li data-section="reminders"><span class="icon icon-reminders">🔔</span>Reminders</li>
        <li data-section="labels"><span class="icon icon-labels">✏️</span>Edit labels</li>
        <li data-section="archive"><span class="icon icon-archive">📥</span>Archive</li>
        <li data-section="trash"><span class="icon icon-trash">🗑️</span>Trash</li>
      </ul>
    </nav>

    <div id="sidebarFooter" role="region" aria-label="Additional options">
      <button id="sidebarRefreshBtn" aria-label="Refresh notes"><span class="icon">⟳</span> Refresh</button>
      <button id="sidebarSettingsBtn" aria-label="Open settings"><span class="icon">⚙</span> Settings</button>
    </div>
  </aside>

  <!-- MAIN CONTENT -->
  <main id="main" tabindex="0" aria-label="Main content area">
    <ul id="taskList"></ul>
  </main>

<script>
  // Elements references
  const body = document.body;
  const sidebar = document.getElementById('sidebar');
  const sidebarToggle = document.getElementById('sidebarToggle');
  const searchIconBtn = document.getElementById('searchIconBtn');
  const headerSearch = document.getElementById('headerSearch');
  const refreshBtn = document.getElementById('refreshBtn');
  const settingsBtn = document.getElementById('settingsBtn');
  const gridBtn = document.getElementById('gridBtn');
  const profilePhoto = document.getElementById('profilePhoto');
  const sidebarRefreshBtn = document.getElementById('sidebarRefreshBtn');
  const sidebarSettingsBtn = document.getElementById('sidebarSettingsBtn');
  const sidebarItems = sidebar.querySelectorAll('nav ul li');
  const takeNoteSection = document.getElementById('takeNoteSection');
  const notePreview = document.getElementById('notePreview');
  const expandedForm = document.getElementById('expandedForm');
  const taskInputExpanded = document.getElementById('taskInputExpanded');
  const closeBtn = document.getElementById('closeBtn');
  const addBtn = document.getElementById('addBtn');
  const taskList = document.getElementById('taskList');
  const darkModeToggle = document.getElementById('darkModeToggle');

  // Tasks array, load saved tasks or empty
  let tasks = JSON.parse(localStorage.getItem('tasks')) || [];

  // =========== SIDEBAR TOGGLE =============
  function toggleSidebar() {
    if(window.innerWidth <= 768) {
      if(sidebar.classList.contains('show')) sidebar.classList.remove('show');
      else sidebar.classList.add('show');
    } else {
      if(sidebar.classList.contains('hide')) {
        sidebar.classList.remove('hide');
        document.getElementById('main').style.marginLeft = '250px';
        takeNoteSection.style.left = '250px';
      } else {
        sidebar.classList.add('hide');
        document.getElementById('main').style.marginLeft = '0';
        takeNoteSection.style.left = '0';
      }
    }
  }
  sidebarToggle.addEventListener('click', toggleSidebar);

  // Close sidebar on click outside (mobile)
  document.addEventListener('click', e => {
    if(window.innerWidth <= 768) {
      if(!sidebar.contains(e.target) && !sidebarToggle.contains(e.target)) {
        sidebar.classList.remove('show');
      }
    }
  });

  // ===== SEARCH BAR TOGGLE =====
  function showSearch() {
    headerSearch.classList.add('show');
    headerSearch.focus();
    if(window.innerWidth <= 768) sidebar.classList.remove('show');
  }
  function hideSearch() {
    headerSearch.classList.remove('show');
    headerSearch.value = '';
    renderTasks('');
  }
  searchIconBtn.addEventListener('click', () => {
    if(headerSearch.classList.contains('show')) hideSearch();
    else showSearch();
  });

  // Hide search on ESC
  headerSearch.addEventListener('keydown', e => {
    if(e.key === 'Escape') hideSearch();
  });

  // ===== DARK/LIGHT MODE TOGGLE =====
  function toggleDarkLightMode() {
    const isDark = body.classList.toggle('dark');
    darkModeToggle.textContent = isDark ? '☀️' : '🌙';
    updateSidebarToggleIcon(isDark);
  }
  darkModeToggle.addEventListener('click', toggleDarkLightMode);

  // Update sidebar toggle icon color by mode
  function updateSidebarToggleIcon(isDark) {
    if(isDark) {
      sidebarToggle.style.color = 'var(--sidebar-highlight-dark)';
    } else {
      sidebarToggle.style.color = 'var(--yellow)';
    }
  }
  // Initial icon color
  updateSidebarToggleIcon(body.classList.contains('dark'));

  // ===== TAKE NOTE: OPEN / CLOSE =====
  function openTakeNote() {
    notePreview.style.display = 'none';
    expandedForm.style.display = 'flex';
    taskInputExpanded.focus();
  }
  function closeTakeNote() {
    expandedForm.style.display = 'none';
    taskInputExpanded.value = '';
    notePreview.style.display = 'flex';
  }

  notePreview.addEventListener('click', openTakeNote);
  notePreview.addEventListener('keydown', e => {
    if(e.key === 'Enter' || e.key === ' ') {
      e.preventDefault();
      openTakeNote();
    }
  });
  closeBtn.addEventListener('click', closeTakeNote);

  // ===== ADD TASK LOGIC =====
  function saveTasks() {
    localStorage.setItem('tasks', JSON.stringify(tasks));
  }

  function renderTasks(filter = '') {
    taskList.innerHTML = '';
    const filteredTasks = tasks.filter(t => t.text.toLowerCase().includes(filter.toLowerCase()));
    if(filteredTasks.length === 0) {
      taskList.innerHTML = '<p>No notes to show.</p>';
      return;
    }
    filteredTasks.forEach((task, idx) => {
      const li = document.createElement('li');
      li.className = 'taskCard';
      if(task.completed) li.classList.add('completed');
      const checkbox = document.createElement('input');
      checkbox.type = 'checkbox';
      checkbox.checked = task.completed;
      checkbox.setAttribute('aria-label', 'Mark note as completed');
      checkbox.addEventListener('change', () => {
        tasks[idx].completed = checkbox.checked;
        saveTasks();
        renderTasks(headerSearch.value);
      });
      const span = document.createElement('span');
      span.className = 'taskText';
      span.textContent = task.text;
      const deleteBtn = document.createElement('button');
      deleteBtn.className = 'deleteBtn';
      deleteBtn.setAttribute('aria-label', 'Delete note');
      deleteBtn.innerHTML = '&times;';
      deleteBtn.addEventListener('click', () => {
        tasks.splice(idx, 1);
        saveTasks();
        renderTasks(headerSearch.value);
      });
      li.appendChild(checkbox);
      li.appendChild(span);
      li.appendChild(deleteBtn);
      taskList.appendChild(li);
    });
  }

  // Add task on form submit or add button click
  function addTask() {
    const text = taskInputExpanded.value.trim();
    if(!text) return;
    tasks.push({text, completed: false});
    saveTasks();
    renderTasks(headerSearch.value);
    closeTakeNote();
  }
  expandedForm.addEventListener('submit', e => {
    e.preventDefault();
    addTask();
  });
  addBtn.addEventListener('click', addTask);

  // ===== SIDEBAR NAV ITEMS =====
  sidebarItems.forEach(item => {
    item.addEventListener('click', () => {
      sidebarItems.forEach(i => i.classList.remove('active'));
      item.classList.add('active');
      renderTasks(headerSearch.value);
      if(window.innerWidth <= 768) sidebar.classList.remove('show'); // close sidebar mobile after click
    });
  });

  // Refresh buttons
  refreshBtn.addEventListener('click', () => renderTasks(headerSearch.value));
  sidebarRefreshBtn.addEventListener('click', () => {
    renderTasks(headerSearch.value);
    if(window.innerWidth <= 768) sidebar.classList.remove('show');
  });

  // Settings button (placeholder)
  settingsBtn.addEventListener('click', () => alert('Settings panel not implemented.'));
  sidebarSettingsBtn.addEventListener('click', () => {
    alert('Settings panel not implemented.');
    if(window.innerWidth <= 768) sidebar.classList.remove('show');
  });

  // Apps grid button (placeholder)
  gridBtn.addEventListener('click', () => alert('Apps grid not implemented.'));

  // Profile photo click (placeholder)
  profilePhoto.addEventListener('click', () => alert('Profile menu not implemented.'));
  profilePhoto.addEventListener('keydown', e => {
    if(e.key === 'Enter' || e.key === ' ') {
      e.preventDefault();
      profilePhoto.click();
    }
  });

  // Initial render tasks
  renderTasks();

  // Handle window resize to reset sidebar & take note left
  window.addEventListener('resize', () => {
    if(window.innerWidth > 768){
      sidebar.classList.remove('show');
      sidebar.classList.remove('hide');
      document.getElementById('main').style.marginLeft = '250px';
      takeNoteSection.style.left = '250px';
    } else {
      sidebar.classList.add('hide');
      document.getElementById('main').style.marginLeft = '0';
      takeNoteSection.style.left = '0';
    }
  });

  // Initial setup on load
  window.addEventListener('load', () => {
    if(window.innerWidth > 768){
      document.getElementById('main').style.marginLeft = '250px';
      takeNoteSection.style.left = '250px';
      sidebar.classList.remove('hide');
    } else {
      document.getElementById('main').style.marginLeft = '0';
      takeNoteSection.style.left = '0';
      sidebar.classList.add('hide');
    }
  });
</script>
</body>
</html>
