<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>I'm Sorry Reva 💔</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
body {
  margin: 0;
  font-family: 'Segoe UI', sans-serif;
  background: linear-gradient(135deg, #fbd3e9, #cfe9ff);
  overflow: hidden;
}
.container {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
}
.card {
  background: white;
  width: 92%;
  max-width: 520px;
  padding: 30px;
  border-radius: 30px;
  box-shadow: 0 15px 35px rgba(0,0,0,0.15);
  text-align: center;
}
h1 { color: #ff6fa5; }
.message {
  font-size: 16px;
  color: #444;
  line-height: 1.7;
}
.message span { color: #ff6fa5; font-weight: bold; }
.cards {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 12px;
  margin-top: 20px;
}
.note-card {
  background: #fff0f7;
  padding: 18px;
  border-radius: 18px;
  font-size: 14px;
}
.sorry-btn {
  margin-top: 22px;
  padding: 12px 22px;
  border: none;
  border-radius: 20px;
  background: #ff6fa5;
  color: white;
  font-size: 15px;
  cursor: pointer;
}
.popup {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.4);
  display: none;
  justify-content: center;
  align-items: center;
}
.popup-content {
  background: white;
  padding: 25px;
  border-radius: 25px;
  width: 85%;
  max-width: 350px;
  text-align: center;
}
.close {
  margin-top: 15px;
  padding: 8px 16px;
  background: #ffd6e8;
  border: none;
  border-radius: 15px;
}
.heart {
  position: absolute;
  font-size: 18px;
  animation: floatUp 6s linear infinite;
}
@keyframes floatUp {
  0% { transform: translateY(100vh); opacity: 1; }
  100% { transform: translateY(-10vh); opacity: 0; }
}
</style>
</head>

<body>

<div class="container">
  <div class="card">
    <h1>I’m Really Sorry 💔</h1>

    <p class="message">
      Dear <span>Reva</span>,<br><br>
      I know I hurt you, and I truly regret it.
      You mean a lot to me, and hurting you
      was never something I wanted to do.
      <br><br>
      I’m sorry for my mistakes,
      my words, and for not being more careful
      with your feelings.
    </p>

    <div class="cards">
      <div class="note-card">I never wanted to hurt you 🥺</div>
      <div class="note-card">You matter to me deeply 🤍</div>
      <div class="note-card">I promise to do better ✨</div>
      <div class="note-card">Please forgive me 💗</div>
    </div>

    <button class="sorry-btn" onclick="openSorry()">🤍 One Last Message</button>
  </div>
</div>

<div class="popup" id="sorry
