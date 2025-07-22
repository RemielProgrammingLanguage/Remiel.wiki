<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  
</head>
<body>

  <h1>🚀 Building Your First Remiel App</h1>

  <p>Welcome to Remiel! This guide will walk you through creating a simple but complete Remiel program from scratch.</p>

  <h2>🛠️ Step 1: Setup Your Environment</h2>
  <p>Make sure you have the Remiel compiler and tools installed. Refer to your installation guide if you haven’t done so yet.</p>

  <h2>✍️ Step 2: Write Your First Program</h2>
  <p>Create a new file called <code>hello.remiel</code> and add the following code:</p>
  <pre><code>strict_mode

start
  show [ "Hello, Remiel World!" ]
end
</code></pre>

  <h2>📦 Step 3: Compile and Run</h2>
  <p>Use the Remiel compiler to compile your program. For example:</p>
  <pre><code>remielc hello.remiel</code></pre>
  <p>Then run the generated executable or script to see the output:</p>
  <pre><code>./hello</code></pre>

  <h2>💡 Step 4: Add User Interaction</h2>
  <p>Let’s ask the user for their name and greet them personally.</p>
  <pre><code>strict_mode

start
  text keep [Name] = receive()
  show [ "Hello, ", Name, "!" ]
end
</code></pre>

  <h2>📊 Step 5: Add Simple Logic</h2>
  <p>Try adding two numbers input by the user:</p>
  <pre><code>strict_mode

start
  natural keep [a] = math { receive() }
  natural keep [b] = math { receive() }
  natural keep [sum] = math { a + b }
  show [ "Sum: ", sum ]
end
</code></pre>

  <h2>🎉 Congratulations!</h2>
  <p>You just built your first interactive Remiel app. From here, you can explore functions, loops, and events to make more powerful programs.</p>

  <h2>📚 Next Steps</h2>
  <ul>
    <li>Learn Remiel <strong>syntax v0.2</strong> with conditionals and loops</li>
    <li>Explore the <strong>Standard Library (RSL)</strong> for ready-made tools</li>
    <li>Try building simple AI agents with Remiel’s AI system</li>
  </ul>

  <p>Happy coding! 🧑‍💻</p>

</body>
</html>