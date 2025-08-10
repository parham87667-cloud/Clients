# Clients
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Client Calendar</title>
  <meta name="apple-mobile-web-app-capable" content="yes">
  <meta name="apple-mobile-web-app-status-bar-style" content="black">
  <link rel="apple-touch-icon" href="icon.png">
  <script type="application/manifest+json">
    {
      "name": "Client Calendar",
      "short_name": "Calendar",
      "start_url": ".",
      "display": "standalone",
      "background_color": "#ffffff",
      "theme_color": "#007aff",
      "icons": [
        {
          "src": "icon.png",
          "sizes": "192x192",
          "type": "image/png"
        }
      ]
    }
  </script>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
      background: #fff;
    }
    .month-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 10px;
      background: #f8f8f8;
    }
    .month-header button {
      font-size: 18px;
      padding: 5px 10px;
      background: none;
      border: none;
    }
    #month-title {
      font-size: 18px;
      font-weight: bold;
    }
    .day-scroller {
      display: flex;
      overflow-x: auto;
      padding: 10px;
      background: #eee;
    }
    .day-button {
      padding: 10px;
      margin-right: 8px;
      border-radius: 10px;
      background: #fff;
      text-align: center;
      min-width: 50px;
    }
    .day-button.selected {
      background: #ff9500;
      color: #fff;
    }
    .day-button.today {
      background: #ff950033;
    }
    .day-text { font-size: 16px; }
    .weekday-text { font-size: 12px; color: #666; }
    .client-list { padding: 10px; }
    .day-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    #day-title { font-size: 20px; font-weight: bold; }
    #client-list { list-style: none; padding: 0; }
    .client-item {
      display: flex;
      justify-content: space-between;
      padding: 10px;
      border-bottom: 1px solid #ddd;
    }
    .client-name { font-weight: bold; }
    .client-request, .client-time { color: #666; }
    .client-price { font-weight: bold; }
    .empty-text { color: #666; text-align: center; margin: 20px 0; }
    .add-button {
      background: #007aff;
      color: #fff;
      padding: 15px;
      border-radius: 10px;
      text-align: center;
      margin: 10px;
      border: none;
    }
    .form { padding: 20px; }
    .form h2 { margin-top: 0; }
    .form label { display: block; margin-top: 10px; }
    .form input {
      width: 100%;
      padding: 10px;
      border: 1px solid #ddd;
      border-radius: 5px;
      margin: 5px 0;
    }
    .suggestions { display: flex; overflow-x: auto; margin: 5px 0; }
    .suggestion-item {
      background: #eee;
      padding: 8px;
      border-radius: 8px;
      margin-right: 8px;
    }
    .form-buttons { display: flex; justify-content: space-between; margin-top: 20px; }
    .form-buttons button { padding: 10px 20px; }
    .hidden { display: none; }
  </style>
</head>
<body>
  <div id="app">
    <div class="month-header">
      <button onclick="changeMonth(-1)">&lt;</button>
      <span id="month-title"></span>
      <button onclick="changeMonth(1)">&gt;</button>
    </div>
    <div class="day-scroller" id="day-scroller"></div>
    <div class="client-list">
      <div class="day-header">
        <span id="day-title"></span>
        <button onclick="setToday()">Today</button>
      </div>
      <ul id="client-list"></ul>
      <button class="add-button" onclick="showAddForm()">+ Add Client</button>
    </div>
    <div id="add-form" class="form hidden">
      <h2>Add Client</h2>
      <label>Name:</label>
      <input id="add-name" type="text" oninput="updateSuggestions()">
      <div id="suggestions" class="suggestions"></div>
      <label>Service:</label>
      <input id="add-request" type="text" placeholder="e.g., Hem pants">
      <label>Time (optional):</label>
      <input id="add-time" type="text" placeholder="e.g., 3:30 PM">
      <label>Price:</label>
      <input id="add-price" type="number" step="0.01" placeholder="e.g., 25.00">
      <div class="form-buttons">
        <button onclick="cancelForm()">Cancel</button>
        <button onclick="saveClient()">Save</button>
      </div>
    </div>
    <div id="edit-form" class="form hidden">
      <h2>Edit Client</h2>
      <input type="hidden" id="edit-id">
      <label>Name:</label>
      <input id="edit-name" type="text">
      <label>Service:</label>
      <input id="edit-request" type="text">
      <label>Time (optional):</label>
      <input id="edit-time" type="text">
      <label>Price:</label>
      <input id="edit-price" type="number" step="0.01">
      <div class="form-buttons">
        <button onclick="cancelForm()">Cancel</button>
        <button onclick="deleteClient()">Delete</button>
        <button onclick="updateClient()">Save</button>
      </div>
    </div>
  </div>
  <script>
    const months = ['January', 'February', 'March', 'April', 'May', 'June', 'July', 'August', 'September', 'October', 'November', 'December'];
    let clients = JSON.parse(localStorage.getItem('clients')) || [];
    let selectedDate = new Date();
    selectedDate.setHours(0, 0, 0, 0);
    let monthOffset = 0;
    let savedNames = [...new Set(clients.map(c => c.name))].sort();

    function saveClients() {
      localStorage.setItem('clients', JSON.stringify(clients));
      savedNames = [...new Set(clients.map(c => c.name))].sort();
    }

    function getMonthStart(offset) {
      const d = new Date();
      d.setMonth(d.getMonth() + offset);
      d.setDate(1);
      d.setHours(0, 0, 0, 0);
      return d;
    }

    function getDaysInMonth(offset) {
      const start = getMonthStart(offset);
      const days = [];
      const daysInMonth = new Date(start.getFullYear(), start.getMonth() + 1, 0).getDate();
      for (let i = 1; i <= daysInMonth; i++) {
        const d = new Date(start);
        d.setDate(i);
        days.push(d);
      }
      return days;
    }

    function renderCalendar() {
      const monthStart = getMonthStart(monthOffset);
      document.getElementById('month-title').textContent = `${months[monthStart.getMonth()]} ${monthStart.getFullYear()}`;
      const days = getDaysInMonth(monthOffset);
      const today = new Date();
      today.setHours(0, 0, 0, 0);
      const scroller = document.getElementById('day-scroller');
      scroller.innerHTML = '';
      days.forEach(date => {
        const isToday = date.toDateString() === today.toDateString();
        const isSelected = date.toDateString() === selectedDate.toDateString();
        const button = document.createElement('div');
        button.className = `day-button ${isSelected ? 'selected' : ''} ${isToday ? 'today' : ''}`;
        button.innerHTML = `<div class="day-text">${date.getDate()}</div><div class="weekday-text">${date.toLocaleDateString('en-US', { weekday: 'short' })}</div>`;
        button.onclick = () => {
          selectedDate = date;
          renderCalendar();
          renderClients();
        };
        scroller.appendChild(button);
      });
    }

    function renderClients() {
      const list = document.getElementById('client-list');
      list.innerHTML = '';
      document.getElementById('day-title').textContent = selectedDate.toLocaleDateString('en-US', { weekday: 'long', month: 'long', day: 'numeric' });
      const clientsForDay = clients.filter(c => new Date(c.date).toDateString() === selectedDate.toDateString()).sort((a, b) => (a.time || '').localeCompare(b.time || ''));
      if (clientsForDay.length === 0) {
        list.innerHTML = '<li class="empty-text">No clients for this day</li>';
      } else {
        clientsForDay.forEach(client => {
          const li = document.createElement('li');
          li.className = 'client-item';
          li.innerHTML = `
            <div>
              <div class="client-name">${client.name}</div>
              <div class="client-request">${client.request}</div>
              ${client.time ? `<div class="client-time">Time: ${client.time}</div>` : ''}
            </div>
            <div class="client-price">$${parseFloat(client.price).toFixed(2)}</div>
          `;
          li.onclick = () => showEditForm(client);
          list.appendChild(li);
        });
      }
    }

    function changeMonth(delta) {
      monthOffset += delta;
      renderCalendar();
      renderClients();
    }

    function setToday() {
      selectedDate = new Date();
      selectedDate.setHours(0, 0, 0, 0);
      monthOffset = 0;
      renderCalendar();
      renderClients();
    }

    function showAddForm() {
      document.getElementById('add-form').classList.remove('hidden');
      document.getElementById('edit-form').classList.add('hidden');
      document.getElementById('add-name').value = '';
      document.getElementById('add-request').value = '';
      document.getElementById('add-time').value = '';
      document.getElementById('add-price').value = '';
      updateSuggestions();
    }

    function showEditForm(client) {
      document.getElementById('add-form').classList.add('hidden');
      document.getElementById('edit-form').classList.remove('hidden');
      document.getElementById('edit-id').value = client.id;
      document.getElementById('edit-name').value = client.name;
      document.getElementById('edit-request').value = client.request;
      document.getElementById('edit-time').value = client.time || '';
      document.getElementById('edit-price').value = client.price;
    }

    function cancelForm() {
      document.getElementById('add-form').classList.add('hidden');
      document.getElementById('edit-form').classList.add('hidden');
    }

    function saveClient() {
      const name = document.getElementById('add-name').value.trim();
      const request = document.getElementById('add-request').value.trim();
      const time = document.getElementById('add-time').value.trim();
      const price = parseFloat(document.getElementById('add-price').value);
      if (!name || !request || isNaN(price)) return;
      clients.push({
        id: Math.random().toString(),
        name,
        request,
        price,
        time: time || null,
        date: selectedDate.toISOString()
      });
      saveClients();
      cancelForm();
      renderClients();
    }

    function updateClient() {
      const id = document.getElementById('edit-id').value;
      const name = document.getElementById('edit-name').value.trim();
      const request = document.getElementById('edit-request').value.trim();
      const time = document.getElementById('edit-time').value.trim();
      const price = parseFloat(document.getElementById('edit-price').value);
      if (!name || !request || isNaN(price)) return;
      clients = clients.map(c => c.id === id ? { ...c, name, request, price, time: time || null } : c);
      saveClients();
      cancelForm();
      renderClients();
    }

    function deleteClient() {
      const id = document.getElementById('edit-id').value;
      clients = clients.filter(c => c.id !== id);
      saveClients();
      cancelForm();
      renderClients();
    }

    function updateSuggestions() {
      const q = document.getElementById('add-name').value.trim().toLowerCase();
      const suggestions = document.getElementById('suggestions');
      suggestions.innerHTML = '';
      if (q) {
        const filtered = savedNames.filter(n => n.toLowerCase().includes(q));
        filtered.forEach(name => {
          const div = document.createElement('div');
          div.className = 'suggestion-item';
          div.textContent = name;
          div.onclick = () => {
            document.getElementById('add-name').value = name;
            suggestions.innerHTML = '';
          };
          suggestions.appendChild(div);
        });
      }
    }

    window.onload = () => {
      renderCalendar();
      renderClients();
    };
  </script>
</body>
</html>
