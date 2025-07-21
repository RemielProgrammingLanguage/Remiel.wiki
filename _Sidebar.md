<style>
  body {
    display: flex;
    margin: 0;
    font-family: "Segoe UI", sans-serif;
  }

  .sidebar {
    width: 250px;
    background-color: #f7f9fb;
    border-right: 1px solid #ddd;
    height: 100vh;
    padding: 1.5em 1em;
    box-sizing: border-box;
    position: fixed;
    top: 0;
    left: 0;
    overflow-y: auto;
  }

  .sidebar h2 {
    font-size: 1.2em;
    margin-top: 0;
    color: #2c3e50;
    border-bottom: 1px solid #ddd;
    padding-bottom: 0.5em;
  }

  .sidebar a {
    display: block;
    margin: 0.5em 0;
    color: #3498db;
    text-decoration: none;
    font-weight: 500;
  }

  .sidebar a:hover {
    text-decoration: underline;
  }

  .main-content {
    margin-left: 260px;
    padding: 2em;
    flex-grow: 1;
  }
</style>

<div class="sidebar">
  <h2>📚 Remiel Docs</h2>
  <a href="index.html">🏠 Home</a>
  <a href="Language-Overview.html">🧠 Language Overview</a>
  <a href="Syntax-v0.1.html">📘 Syntax v0.1</a>
  <a href="RSL.html">📦 Standard Library (RSL)</a>
  <a href="AI.html">🤖 AI System</a>
  <a href="Blockchain.html">🔗 Blockchain & Identity</a>
  <a href="Events.html">🎮 Event & Game System</a>
  <a href="FileSystem.html">📁 File & Data System</a>
  <a href="Tooling.html">🛠️ Tooling & Compiler</a>
  <a href="Contributing.html">💬 Contribute</a>
</div>

<div class="main-content">
  <!-- Your main page content here -->
</div>