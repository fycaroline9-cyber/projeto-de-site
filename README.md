
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Tabela de Controle de Tarefas</title>

  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 30px;
      background-color: #f4f4f4;
    }

    h1 {
      text-align: center;
    }

    form {
      display: flex;
      gap: 10px;
      margin-bottom: 20px;
      flex-wrap: wrap;
    }

    input, select, button {
      padding: 10px;
      font-size: 14px;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      background: white;
    }

    th, td {
      border: 1px solid #ccc;
      padding: 10px;
      text-align: center;
    }

    th {
      background-color: #007bff;
      color: white;
    }

    .btn-delete {
      background-color: red;
      color: white;
      border: none;
      cursor: pointer;
      padding: 6px 10px;
      border-radius: 5px;
    }

    .btn-delete:hover {
      background-color: darkred;
    }
  </style>
</head>
<body>

  <h1>Tabela de Controle de Tarefas</h1>

  <form id="task-form">
    <input 
      type="text" 
      id="task-name" 
      placeholder="Nome da tarefa"
      required
    >

    <select id="task-status" required>
      <option value="">Selecione o status</option>
      <option value="Pendente">Pendente</option>
      <option value="Em andamento">Em andamento</option>
      <option value="Concluída">Concluída</option>
    </select>

    <button type="submit">Adicionar Tarefa</button>
  </form>

  <table>
    <thead>
      <tr>
        <th>ID</th>
        <th>Tarefa</th>
        <th>Status</th>
        <th>Data de Criação</th>
        <th>Ações</th>
      </tr>
    </thead>

    <tbody id="task-table-body">
    </tbody>
  </table>

  <script>
    const taskForm = document.getElementById('task-form');
    const taskTableBody = document.getElementById('task-table-body');

    let taskId = 1;

    taskForm.addEventListener('submit', function(e) {
      e.preventDefault();

      const taskName = document.getElementById('task-name').value;
      const taskStatus = document.getElementById('task-status').value;
      const creationDate = new Date().toLocaleDateString('pt-BR');

      addTaskToTable(taskId, taskName, taskStatus, creationDate);

      taskId++;

      taskForm.reset();
    });

    function addTaskToTable(id, name, status, date) {

      const row = document.createElement('tr');

      row.innerHTML = `
        <td>${id}</td>
        <td>${name}</td>
        <td>${status}</td>
        <td>${date}</td>
        <td>
          <button class="btn-delete">
            Excluir
          </button>
        </td>
      `;

      const deleteButton = row.querySelector('.btn-delete');

      deleteButton.addEventListener('click', function() {
        row.remove();
      });

      taskTableBody.appendChild(row);
    }
  </script>

<!-- Code injected by live-server -->
<script>
	// <![CDATA[  <-- For SVG support
	if ('WebSocket' in window) {
		(function () {
			function refreshCSS() {
				var sheets = [].slice.call(document.getElementsByTagName("link"));
				var head = document.getElementsByTagName("head")[0];
				for (var i = 0; i < sheets.length; ++i) {
					var elem = sheets[i];
					var parent = elem.parentElement || head;
					parent.removeChild(elem);
					var rel = elem.rel;
					if (elem.href && typeof rel != "string" || rel.length == 0 || rel.toLowerCase() == "stylesheet") {
						var url = elem.href.replace(/(&|\?)_cacheOverride=\d+/, '');
						elem.href = url + (url.indexOf('?') >= 0 ? '&' : '?') + '_cacheOverride=' + (new Date().valueOf());
					}
					parent.appendChild(elem);
				}
			}
			var protocol = window.location.protocol === 'http:' ? 'ws://' : 'wss://';
			var address = protocol + window.location.host + window.location.pathname + '/ws';
			var socket = new WebSocket(address);
			socket.onmessage = function (msg) {
				if (msg.data == 'reload') window.location.reload();
				else if (msg.data == 'refreshcss') refreshCSS();
			};
			if (sessionStorage && !sessionStorage.getItem('IsThisFirstTime_Log_From_LiveServer')) {
				console.log('Live reload enabled.');
				sessionStorage.setItem('IsThisFirstTime_Log_From_LiveServer', true);
			}
		})();
	}
	else {
		console.error('Upgrade your browser. This Browser is NOT supported WebSocket for Live-Reloading.');
	}
	// ]]>
</script>
</body>
</html>
