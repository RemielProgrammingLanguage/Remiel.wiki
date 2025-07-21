<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Remiel Syntax v0.1</title>
  
</head>
<body>

  <h1>📘 Remiel Syntax v0.1 — Foundations</h1>
  <p>This is the foundational version of the <strong>Remiel Programming Language</strong>, introducing the core building blocks for readable, expressive, and powerful code.</p>

  <blockquote>
    🔖 Version: <code>v0.1</code><br>
    🧠 Designed by: Remiel Halliday<br>
    📅 Released: 2025
  </blockquote>

  <h2>🌱 What’s Included in v0.1</h2>
  <ul>
    <li>✅ Mode declaration (<code>strict_mode</code>, etc.)</li>
    <li>✅ Program structure (<code>start</code> ... <code>end</code>)</li>
    <li>✅ Output: <code>show [ ... ]</code></li>
    <li>✅ Input: <code>keep = receive()</code></li>
    <li>✅ Variable declaration: <code>keep</code>, types, and assignments</li>
    <li>✅ Primitive types: <code>natural</code>, <code>point</code>, <code>text</code>, <code>flip</code></li>
    <li>✅ Math expressions: <code>math { ... }</code></li>
    <li>✅ Comments: <code>note:</code> and <code>explain:! ... !</code></li>
    <li>✅ Lists & arrays with access and manipulation</li>
  </ul>

  <h2>🔑 Keywords Introduced</h2>
  <table>
    <thead>
      <tr>
        <th>Keyword</th>
        <th>Description</th>
      </tr>
    </thead>
    <tbody>
      <tr><td><code>strict_mode</code></td><td>Declares the language mode</td></tr>
      <tr><td><code>start</code> / <code>end</code></td><td>Marks the program block</td></tr>
      <tr><td><code>show</code></td><td>Displays output</td></tr>
      <tr><td><code>keep</code></td><td>Stores a variable</td></tr>
      <tr><td><code>receive()</code></td><td>Accepts user input</td></tr>
      <tr><td><code>natural</code>, <code>point</code>, <code>text</code>, <code>flip</code></td><td>Primitive types</td></tr>
      <tr><td><code>math {}</code></td><td>Wraps math expressions</td></tr>
      <tr><td><code>note:</code></td><td>Single-line comment</td></tr>
      <tr><td><code>explain:! ... !</code></td><td>Multi-line comment</td></tr>
    </tbody>
  </table>

  <h2>🧪 Example: Hello World</h2>
  <pre><code>strict_mode

start
  show [ "Hello, Remiel World!" ]
end</code></pre>

  <h2>🧠 Example: User Input</h2>
  <pre><code>strict_mode

start
  text keep [Name] = receive()
  show [ "Hello ", Name ]
end</code></pre>

  <h2>🔢 Example: Math & Variables</h2>
  <pre><code>strict_mode

start
  natural keep [a] = 5
  natural keep [b] = 10
  natural keep [sum] = math { a + b }

  show [ "Sum is: ", sum ]
end</code></pre>

  <h2>📋 Comments in Remiel</h2>
  <pre><code>note: This is a single-line comment

explain:!
  This is a
  multi-line comment block
  used for larger notes
!</code></pre>

  <h2>🧰 Lists (Arrays)</h2>
  <pre><code>strict_mode

start
  list of natural keep [scores] = [12, 18, 20]
  natural keep [firstScore] = scores[0]

  show [ "First score: ", firstScore ]
end</code></pre>

  <h2>🛠️ Next Steps</h2>
  <p>Once you've mastered v0.1, future versions (<code>v0.2</code> and beyond) will introduce:</p>
  <ul>
    <li>Conditionals (<code>check</code>, <code>elsecheck</code>, <code>otherwise</code>)</li>
    <li>Loops (<code>repeat</code>, <code>until</code>, <code>loop</code>)</li>
    <li>Functions</li>
    <li>Events</li>
    <li>Entities</li>
    <li>Files</li>
    <li>AI and more...</li>
  </ul>

  <h2>📌 Final Note</h2>
  <blockquote>
    Remiel v0.1 is the clean slate — minimal, elegant, and readable.  
    It sets the foundation for a language that grows with you.
  </blockquote>

  <p><strong>“Write less. Express more. Think in Remiel.”</strong></p>

  <p><a href="./rsl.html">Next → Standard Library (RSL)</a></p>

</body>
</html>