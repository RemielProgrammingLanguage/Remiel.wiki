<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  
</head>
<body>

  <h1>🤖 Remiel AI & Neural Network Integration</h1>

  <p>The Remiel programming language features a built-in AI system designed for easy creation, training, and use of AI agents and neural networks.</p>

  <h2>🌟 Key Features</h2>
  <ul>
    <li>🧠 Define AI agents with customizable behaviors</li>
    <li>⚙️ Build neural networks with layers and neurons</li>
    <li>📊 Train networks on data sets within Remiel</li>
    <li>🎯 Use trained models for predictions and decisions</li>
    <li>🧩 Manage AI memory and state for complex behavior</li>
  </ul>

  <h2>📋 Core Syntax Overview</h2>

  <h3>Defining an AI Agent</h3>
  <pre><code>ai keep [AgentName]
  // Define properties and behaviors here
end
</code></pre>

  <h3>Creating a Neural Network</h3>
  <pre><code>network keep [NetName]
  layer [input] size 3
  layer [hidden] size 5 activation "relu"
  layer [output] size 1 activation "sigmoid"
end
</code></pre>

  <h3>Training a Neural Network</h3>
  <pre><code>call NetName.train [training_data]
</code></pre>

  <h3>Using AI Agents</h3>
  <pre><code>call AgentName.think []
natural keep [decision] = call AgentName.predict [input_data]
</code></pre>

  <h2>🔍 Example: Simple AI Agent</h2>
  <pre><code>ai keep [SimpleNPC]
  natural keep [mood] = 0

  define think []
    check (mood < 5)
      note: NPC is happy
      mood = math { mood + 1 }
    otherwise
      note: NPC is bored
      mood = math { mood - 1 }
    end
  end
end

start
  call SimpleNPC.think []
  show [ "NPC mood is ", SimpleNPC.mood ]
end
</code></pre>

  <h2>🧠 Example: Neural Network Setup</h2>
  <pre><code>network keep [MyNet]
  layer [input] size 4
  layer [hidden1] size 8 activation "relu"
  layer [hidden2] size 4 activation "relu"
  layer [output] size 2 activation "softmax"
end
</code></pre>

  <h2>⚙️ Notes</h2>
  <ul>
    <li>Training data must be formatted as lists of inputs and expected outputs.</li>
    <li>Activations supported include <code>"relu"</code>, <code>"sigmoid"</code>, <code>"softmax"</code>, and others planned.</li>
    <li>AI agents can hold persistent state as properties, enabling complex behaviors.</li>
  </ul>

  <h2>🚀 Next Steps</h2>
  <p>Combine AI agents with Remiel’s event and entity systems to build interactive, intelligent applications and games.</p>

</body>
</html>