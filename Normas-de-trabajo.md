<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Normas de trabajo</h1>
<p>Nadie sube nada directamente a <code>main</code>. Todo entra por una pull request pequeña, revisada por otra persona y con el CI en verde. El jurado puntúa el uso de git, así que el historial tiene que mostrar el trabajo de los cinco.</p>
<h2>Ramas</h2>
<ul>
<li><code>main</code> siempre funciona y está protegida: 1 aprobación + CI en verde para unir.</li>
<li><strong>Una rama por tarea.</strong> El nombre de la rama está en su issue.</li>
<li>Crea la rama justo al empezar la tarea, desde un <code>main</code> actualizado:
<pre><code class="language-bash">git switch maingit pullgit switch -c feature/api-auth
</code></pre>Si la rama ya existe en GitHub: <code>git switch feature/api-auth</code> y después <code>git merge main</code>.</li>
<li>Ramas cortas: como mucho una semana abiertas. Si la tarea es grande, varias PR pequeñas.</li>
<li>Errores que aparezcan por el camino: rama <code>fix/&lt;tema&gt;</code>, por ejemplo <code>fix/alertas-duplicadas</code>.</li>
</ul>

Prefijo | Para qué
-- | --
feature/ | Funcionalidad nueva
fix/ | Corregir un error
test/ | Tests
docs/ | Documentación
chore/ | Configuración, CI, dependencias, Docker


<p>Si la PR toca un archivo de otra persona, <code>CODEOWNERS</code> añade también a su dueño como revisor.</p>
<h2>Si necesitas tocar un archivo de otra persona</h2>
<ol>
<li>Abre una issue y avisa al dueño en el grupo. Muchas veces lo hace él en minutos.</li>
<li><strong>Cambio pequeño y urgente</strong> (una línea, un import): hazlo en tu rama. El dueño tiene que aprobar la PR.</li>
<li><strong>Cambio de contrato</strong> (un campo de la base de datos, la forma de un JSON, la firma de una función del repositorio): issue con la etiqueta <code>contrato</code>. Se decide en la siguiente reunión y lo implementa el dueño.</li>
<li>Si el dueño no responde en 48 h, decide quien revisa sus PR.</li>
<li><strong>Dependencias nuevas:</strong> PR a <code>requirements.txt</code>, revisada por Mario Hernández.</li>
</ol>
<h2>Reuniones y seguimiento</h2>
<ul>
<li><strong>Reunión semanal</strong>, domingo a las 20:00, 30 min por videollamada: demo de lo unido esa semana, se actualiza el tablero y Mario Luna escribe la entrada de <code>docs/bitacora.md</code>.</li>
<li><strong>Puesta al día por el grupo</strong>, lunes y jueves: hice / voy a hacer / estoy bloqueado.</li>
<li><strong>Tablero de Projects</strong> con columnas Pendiente · En curso · En revisión · Hecho. Mueve tu issue cuando cambie de estado.</li>
<li><strong>Bloqueado más de un día:</strong> se dice en el grupo ese mismo día, no se espera al domingo.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>