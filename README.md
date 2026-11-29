
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>TikTok Tracker</title>
<style>
* { box-sizing: border-box; }
body {
  margin: 0;
  padding: 22px;
  background: #10121b;
  color: white;
  font-family: Arial, sans-serif;
}
h1 { color: #ff315b; }
.card {
  background: #202434;
  padding: 20px;
  border-radius: 15px;
  margin: 18px 0;
}
input, button {
  width: 100%;
  padding: 14px;
  margin-top: 12px;
  border: none;
  border-radius: 9px;
  font-size: 16px;

  }
  return {
    username: a.username || "",
    followers: Number(a.followers) || 0,
    likes: Number(a.likes) || 0,
    views: Number(a.views) || 0,
    updated: a.updated || ""
  };
}).filter(a => a.username);

let accounts = JSON.parse(localStorage.getItem("ttAccounts") || "[]");

accounts = accounts.map(a => {
  if (typeof a === "string") {
    return {
      username: a,
      followers: 0,
      likes: 0,
      views: 0,
      updated: ""
    };
  }
  return {
    username: a.username || "",
    followers: Number(a.followers) || 0,
    likes: Number(a.likes) || 0,
    views: Number(a.views) || 0,
    updated: a.updated || ""
  };
}).filter(a => a.username);
background: #ff315b;
  color: white;
  font-weight: bold;
}
.account {
  padding: 12px;
  background: #30384d;
  margin-top: 10px;
  border-radius: 8px;
}
</style>
</head>
<body>

<h1>🎵 TIKTOK TRACKER</h1>
<p>Account Performance Dashboard</p>

<div class="card">
<h3>Add TikTok Username</h3>
<input id="username" placeholder="@username">
<button onclick="addAccount()">Add Account</button>
</div>

<div class="card">
<h3>Tracked Accounts</h3>
<div id="accounts">No accounts yet</div>
</div>

<script>
function addAccount() {
  const input = document.getElementById("username");
  const name = input.value.trim();

  if (!name) {
    alert("Please enter username");
    return;
  }

  let list = JSON.parse(
    localStorage.getItem("accounts") || "[]"
  );

  if (!list.includes(name)) {
    list.push(name);
  }

  localStorage.setItem("accounts", JSON.stringify(list));
  input.value = "";
  showAccounts();
}

function showAccounts() {
  const list = JSON.parse(
    localStorage.getItem("accounts") || "[]"
  );

  const area = document.getElementById("accounts");
  area.innerHTML = "";

  if (list.length === 0) {
    area.textContent = "No accounts yet";
    return;
  }

  list.forEach(name => {
    const item = document.createElement("div");
    item.className = "account";
    item.textContent = name;
    area.appendChild(item);
  });
}

showAccounts();
</script>

</body>
</html>
# tiktok-tracker-app1
