# Name-style-pro
Ayush name style generator 

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Name Style Generator Pro</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;padding:20px;
 background:#080d18;color:white;
 font-family:Arial,sans-serif;
 text-align:center
}
h1{color:#00eaff}
.container{
 max-width:500px;margin:25px auto;
 padding:22px;background:#131e30;
 border:1px solid #00d9ff;
 border-radius:18px;
 box-shadow:0 0 20px #00cfff33
}
input{
 width:100%;padding:15px;
 border-radius:10px;border:1px solid #00d9ff;
 background:#081321;color:white;font-size:18px;
 margin:12px 0
}
button{
 padding:12px 16px;margin:5px;
 border:0;border-radius:9px;
 background:#00d9ff;color:#001018;
 font-weight:bold;cursor:pointer
}
button:active{transform:scale(.96)}
.result{
 background:#081321;padding:13px;
 border-radius:10px;margin:10px 0;
 display:flex;justify-content:space-between;
 align-items:center;gap:8px;overflow-wrap:anywhere
}
.result span{font-size:17px;overflow-wrap:anywhere}
.result button{flex-shrink:0}
</style>
</head>
<body>
<h1>✨ Name Style Generator</h1>
<p>Create Your Stylish Name Instantly</p>

<div class="container">
<h2>Enter Your Name</h2>
<input id="name" placeholder="Type your name here">

<button onclick="generate()">Generate Styles</button>
<button onclick="clearAll()">Clear</button>

<h3>Stylish Results</h3>
<div id="results"></div>
</div>

<script>
const styles=[
 n=>n,
 n=>n.split("").join(" "),
 n=>n.toUpperCase(),
 n=>n.toLowerCase(),
 n=>"꧁༺ "+n+" ༻꧂",
 n=>"『 "+n+" 』",
 n=>"★彡 "+n+" 彡★",
 n=>"亗 "+n+" 亗",
 n=>"ツ "+n+" ツ",
 n=>"♛ "+n+" ♛",
 n=>"꧁ "+n+" ꧂",
 n=>"♡ "+n+" ♡",
 n=>"⚡ "+n+" ⚡",
 n=>"༒ "+n+" ༒",
 n=>"『ᴳᵒᵈ』"+n
];

function generate(){
 const name=document.getElementById("name").value.trim();
 const results=document.getElementById("results");
 if(!name){
  alert("Please enter your name!");
  return;
 }
 results.innerHTML="";
 styles.forEach((style,i)=>{
  const value=style(name);
  const div=document.createElement("div");
  div.className="result";
  const span=document.createElement("span");
  span.textContent=value;
  const btn=document.createElement("button");
  btn.textContent="Copy";
  btn.onclick=async()=>{
   try{
    await navigator.clipboard.writeText(value);
    btn.textContent="Copied!";
    setTimeout(()=>btn.textContent="Copy",1200);
   }catch(e){
    const area=document.createElement("textarea");
    area.value=value;
    document.body.appendChild(area);
    area.select();
    document.execCommand("copy");
    area.remove();
    btn.textContent="Copied!";
    setTimeout(()=>btn.textContent="Copy",1200);
   }
  };
  div.append(span,btn);
  results.appendChild(div);
 });
}
function clearAll(){
 document.getElementById("name").value="";
 document.getElementById("results").innerHTML="";
}
</script>
</body>
</html>
