<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<title>Minha Loja</title>
<style>
body {
  font-family: Arial;
  margin: 0;
  background: #f5f5f5;
}
header {
  background: #ff5722;
  color: white;
  padding: 15px;
  text-align: center;
}
.produtos {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  margin-top: 20px;
}
.produto {
  background: white;
  padding: 15px;
  margin: 10px;
  width: 200px;
  border-radius: 10px;
  text-align: center;
}
.produto img {
  width: 100%;
}
button {
  background: green;
  color: white;
  border: none;
  padding: 10px;
  cursor: pointer;
}
</style>
</head>

<body>

<header>
  <h1>Minha Loja Online</h1>
</header>

<div class="produtos">

  <div class="produto">
    <img src="https://via.placeholder.com/200">
    <h3>Produto 1</h3>
    <p>R$ 49,90</p>
    <button onclick="comprar('Produto 1')">Comprar</button>
  </div>

  <div class="produto">
    <img src="https://via.placeholder.com/200">
    <h3>Produto 2</h3>
    <p>R$ 79,90</p>
    <button onclick="comprar('Produto 2')">Comprar</button>
  </div>

</div>

<script>
function comprar(produto) {
  let numero = "5599999999999"; // COLOQUE SEU WHATSAPP AQUI
  let mensagem = "Olá, quero comprar " + produto;
  let url = "https://wa.me/" + numero + "?text=" + encodeURIComponent(mensagem);
  window.open(url, "_blank");
}
</script>

</body>
</html>
