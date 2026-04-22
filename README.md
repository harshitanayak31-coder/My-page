<!DOCTYPE html>
<html>
<head>
  <title>For You 💌</title>

  <style>
    body {
      text-align: center;
      font-family: Arial, sans-serif;
      background: linear-gradient(to right, #ffe6f0, #fff0f5);
      margin-top: 100px;
      overflow: hidden;
    }

    h2 {
      color: #ff4d88;
      font-size: 24px;
      padding: 0 20px;
    }

    button {
      padding: 12px 24px;
      font-size: 18px;
      margin: 15px;
      cursor: pointer;
      border: none;
      border-radius: 12px;
      transition: 0.3s;
    }

    #yes {
      background-color: #ff4d88;
      color: white;
    }

    #yes:hover {
      transform: scale(1.1);
    }

    #no {
      background-color: #ccc;
      position: absolute;
    }
  </style>
</head>

<body>

<h2>
Can you be my old Gupta again? 🥺<br><br>
Kyuki main toh teri pyaari si chhoti si bacchi hoon na…
</h2>

<button id="yes" onclick="yesClicked()">Yes ❤️</button>
<button id="no" onmouseover="moveNo()">No ❌</button>

<script>

function yesClicked() {
  document.body.innerHTML = `
    <h2 style="color:#ff4d88;">
      Aww… I knew it ❤️<br><br>
      Mujhe mera old Gupta wapas mil gaya 🥹
    </h2>
  `;
}

function moveNo() {
  let x = Math.random() * (window.innerWidth - 100);
  let y = Math.random() * (window.innerHeight - 50);

  let noBtn = document.getElementById("no");
  noBtn.style.left = x + "px";
  noBtn.style.top = y + "px";
}

</script>

</body>
</html>
