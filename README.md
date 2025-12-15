<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>System Breach</title>
<style>
body {
  background:black;
  color:#00ff00;
  font-family:monospace;
  padding:20px;
}
</style>
</head>
<body>

<pre id="t">Initializing connection...</pre>

<script>
let msgs = [
  "Scanning device...",
  "Bypassing firewall...",
  "WARNING: High latency detected",
  "Syncing modules...",
  "ACCESS GRANTED"
];

let i = 0;
setInterval(() => {
  if (i < msgs.length) {
    document.getElementById("t").textContent += "\n" + msgs[i];
    i++;
  }
}, 900);
</script>

</body>
</html>
