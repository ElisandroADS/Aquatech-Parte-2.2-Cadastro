# Aquatech-Parte-2.2-Cadastro

# cadastro 

 

# HTML 

 

<!DOCTYPE html> 

<html lang="pt-br"> 

 

<head> 

  <meta charset="UTF-8" /> 

  <meta http-equiv="X-UA-Compatible" content="IE=edge" /> 

  <meta name="viewport" content="width=device-width, initial-scale=1.0" /> 

 

  <title>AquaTech | Cadastro</title> 

 

  <link rel="stylesheet" href="styles/style.css" /> 

  <link rel="icon" href="assets/icon/favicon2.ico" /> 

  <link rel="preconnect" href="https://fonts.gstatic.com" /> 

</head> 

 

<body> 

  <!--header inicio--> 

  <div class="header"> 

    <div class="container"> 

      <h1 class="titulo">AquaTech</h1> 

      <ul class="navbar"> 

        <li> 

          <a href="index.html">Inicial</a> 

        </li> 

        <li> 

          <a href="simulador.html">Simulador</a> 

        </li> 

        <li>|</li> 

        <li> 

          <a href="login.html">Login</a> 

        </li> 

        <li class="agora"> 

          <a href="#">Cadastro</a> 

        </li> 

      </ul> 

    </div> 

  </div> 

  <!--header fim--> 

 

  <div class="login"> 

 

    <div class="container"> 

      <div class="card card-cadastro"> 

        <h2>Bem-vindo!</h2> 

        <div class="formulario"> 

          <div class="campo"> 

            <span>Código de ativação:</span> 

            <input id="codigo_input" type="text" placeholder="Insira aqui seu código" /> 

          </div> 

          <div class="campo"> 

            <span>Nome:</span> 

            <input id="nome_input" type="text" placeholder="Seu nome" /> 

          </div> 

          <div class="campo"> 

            <span>E-mail:</span> 

            <input id="email_input" type="text" placeholder="meuemail@provedor.com" /> 

          </div> 

          <div class="campo"> 

            <span>Senha:</span> 

            <input id="senha_input" type="password" placeholder="******" /> 

          </div> 

          <div class="campo"> 

            <span>Confirmação da Senha:</span> 

            <input id="confirmacao_senha_input" type="password" placeholder="******" /> 

          </div> 

          <button class="botao">Cadastrar</button> 

        </div> 

      </div> 

    </div> 

  </div> 

 

  <!--footer inicio--> 

  <div class="footer"> 

    <div class="container"> 

      <h4>Feito com amor por aluno &hearts; SPTech &copy; 2024</h4> 

      <span class="version">v1.0.0</span> 

    </div> 

  </div> 

  <!--footer fim--> 

</body> 

 

</html> 

 

 

# css 

 

/* Adicionar aqui toda a estilização criada para sua aplicação. */ 

.header{ 

    background-color: black; 

    border: solid, 1px, cyan; 

} 

 

 

 

.banner { 

    background-image: url("../assets/imgs/bg-jelly-fish-para_outras_pags.png"); 

    height: 550px; 

} 

 

.banner .container { 

    color: white; 

    margin-left: 450px; 

    display: flex; 

    height: 500px; 

    align-items: center; 

    font-size: 30px; 

    width: 10px; 

    font-family: system-ui; 

} 

 

.bold{ 

    font-weight: bold; 

} 

 

.social { 

    background-color: #e5e5e5; 

    font-family: system-ui; 

} 

 

.social .container{ 

    display: flex; 

    justify-content: center; 

    flex-direction: row; 

} 

 

.boxes{ 

    display: flex; 

    padding: 50px; 

    text-align: center; 

} 

 

.boxes h4{ 

    font-size: larger; 

    color: #e35086; 

} 

 

.box{ 

    width: 200px; 

    margin-inline: 150px; 

} 

 

.box, img{ 

    width: 50%; 

} 

 

.footer{ 

    background-color: #41b2bb; 

    color: white; 

    text-align: center; 

    font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif; 

} 

 

.login { 

    display: flex; 

    justify-content: center; 

    background-image: url(../assets/imgs/bg-jelly-fish-para_outras_pags.png); 

    padding: 100px; 

} 

 

.login .container { 

    background-color: #e5e5e5; 

    display: flex; 

    justify-content: center; 

    align-items: center; 

    font-family: Arial, Helvetica, sans-serif; 

    width: 700px; 

    height: auto; 

    border-radius: 10px; 

} 

 

.login h2{ 

    color: #FF1493; 

    text-align: center; 

} 

 

.formulario { 

    display: flex; 

    color: #FF1493; 

    font-weight: bold; 

    gap: 10px; 

    flex-direction: column; 

} 

 

.formulario .campo{ 

    display: flex; 

    flex-direction: column; 

} 

 

.campo { 

    display: flex; 

    flex-direction: column; 

} 

 

.formulario input{ 

    height: 30px; 

    border: solid, 2px, #41b2bb; 

    border-radius: 6%; 

    width: 500px; 

} 

 

.botao{ 

    background-color: #FF1493; 

    color: white; 

    font-size: 20px; 

    border: none; 

    height: 40px; 

    width: 200px; 

    border-radius: 10px; 

} 

 

.botao { 

    margin: auto; 

    margin-top: 20px; 

    margin-bottom: 30px; 

} 

 

 

.header .titulo { 

    color: cyan; 

    margin-left: 100px; 

    font-family: system-ui; 

} 

 

.header .navbar, a { 

    display: flex; 

    list-style: none; 

    text-decoration: none; 

    color: yellow; 

    font-family: system-ui; 

    font-weight: bold; 

    flex-direction: row; 

    justify-content: flex-end; 

    margin-inline: 50px; 

    align-items: center; 

} 

 

.header .container{ 

    display: flex; 

    justify-content: space-between; 

} 

 

.header a{ 

    text-decoration: none; 

} 

 

 

 

 
