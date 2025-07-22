<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  
</head>
<body>

  <h1>📦 Remiel Standard Library (RSL)</h1>

  <p>The <strong>Remiel Standard Library</strong> (RSL) provides a collection of built-in modules, functions, and types designed to make programming easier, more expressive, and consistent across all Remiel projects.</p>

  <h2>✨ Core Features of the RSL</h2>
  <ul>
    <li>🧰 <strong>Core Utilities:</strong> Basic functions for math, text, and lists</li>
    <li>🤖 <strong>AI Modules:</strong> Tools for defining and training AI agents and neural networks</li>
    <li>🔗 <strong>Blockchain Integration:</strong> Smart contract helpers, wallet management, and transaction utilities</li>
    <li>🎮 <strong>Game & Event Tools:</strong> Event handling, entity management, and simulation support</li>
    <li>📁 <strong>File System Helpers:</strong> Save/load data, file manipulation, and JSON support</li>
  </ul>

  <h2>📚 RSL Module Highlights</h2>

  <table>
    <thead>
      <tr>
        <th>Module</th>
        <th>Description</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>remiel.core</td>
        <td>Essential language helpers like math operations, system utilities, and flow controls.</td>
      </tr>
      <tr>
        <td>remiel.text</td>
        <td>Text processing functions: trimming, splitting, case conversion, and concatenation.</td>
      </tr>
      <tr>
        <td>remiel.list</td>
        <td>List operations including adding, removing, searching, and iterating over collections.</td>
      </tr>
      <tr>
        <td>remiel.ai</td>
        <td>AI agent creation, neural network definition, training utilities, and prediction APIs.</td>
      </tr>
      <tr>
        <td>remiel.blockchain</td>
        <td>Smart contract deployment, wallet management, and transaction sending functions.</td>
      </tr>
      <tr>
        <td>remiel.event</td>
        <td>Event declaration, triggering, and handling for reactive and game-driven programs.</td>
      </tr>
      <tr>
        <td>remiel.file</td>
        <td>File input/output support for text, JSON, and list data types.</td>
      </tr>
      <tr>
        <td>remiel.tooling</td>
        <td>Compiler helpers, lexer, parser utilities, and code generation functions.</td>
      </tr>
    </tbody>
  </table>

  <h2>💡 Example Usage Snippets</h2>

  <pre><code>show [ "Trimmed Text: ", remiel.text.trim [ "  Hello Remiel  " ] ]</code></pre>

  <pre><code>list of natural keep [numbers] = [1, 2, 3]
add_to (numbers, 4)
show [ "Numbers now: ", numbers ]</code></pre>

  <pre><code>ai keep [npc] = remiel.ai.create_agent []
call npc.learn [training_data]</code></pre>

  <h2>🔧 Why Use the RSL?</h2>
  <ul>
    <li>🚀 Boost productivity with ready-made building blocks</li>
    <li>⚙️ Write less boilerplate and more meaningful logic</li>
    <li>🤝 Ensure consistency across projects and teams</li>
    <li>🧩 Easily extend or customize modules for your domain</li>
  </ul>

  <h2>📌 Notes</h2>
  <p>The RSL is continuously evolving alongside Remiel itself. As new language features arrive, expect the library to grow with more modules and utilities.</p>

  <p>Start exploring by importing these modules into your Remiel programs and building awesome applications!</p>

</body>
</html>