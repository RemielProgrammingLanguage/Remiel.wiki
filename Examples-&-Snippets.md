<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  
</head>
<body>

  <h1>📘 Remiel Examples & Snippets</h1>
  <p class="note">Explore practical code snippets to understand Remiel’s structure and power.</p>

  <div class="example">
    <h2>🔹 Hello World</h2>
    <pre><code>strict_mode

start
  show ["Hello, Remiel!"]
end</code></pre>
  </div>

  <div class="example">
    <h2>🔹 Variables & Math</h2>
    <pre><code>strict_mode

start
  natural keep [x] = 10
  natural keep [y] = 5
  natural keep [result] = math { x + y }
  show [result]
end</code></pre>
  </div>

  <div class="example">
    <h2>🔹 List Handling</h2>
    <pre><code>strict_mode

start
  list of text keep [books] = ["1984", "Dune", "Foundation"]
  show [books[1]]
end</code></pre>
  </div>

  <div class="example">
    <h2>🔹 Simple Function</h2>
    <pre><code>strict_mode

define add [a, b]
  natural keep [sum] = math { a + b }
  give sum
end

start
  natural keep [total] = call add [4, 6]
  show [total]
end</code></pre>
  </div>

  <div class="example">
    <h2>🔹 User Input</h2>
    <pre><code>strict_mode

start
  text keep [name] = receive()
  show ["Welcome, " + name]
end</code></pre>
  </div>

</body>
</html>