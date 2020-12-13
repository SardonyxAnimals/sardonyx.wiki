Então, para que fosse aplicado a usabilidade do bootstrap, utilizamos, incialmente, a pasta ```node_modules```, pois contém várias ferramentas e informações necessárias para o proveito de tal questão. Contudo, o servidor acabou não encontrando essas informações, e criamos o "nosso" bootstrap, assim, ele pode ser encontrado em ```css/bootstrap.css```. Nesse sentido, os scripts e css que utilizamos foram estes:

```html
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Home | Sardonyx</title>
    <link rel="stylesheet" type="text/css" href="css/index.css">
    <!--Bootstrap-->
    <link rel="stylesheet" type="text/css" href="css/bootstrap.css">
    <link rel="stylesheet" type="text/css" media="screen"
        href="https://stackpath.bootstrapcdn.com/bootstrap/4.2.1/css/bootstrap.min.css">
    <link rel="stylesheet" type="text/css" media="screen"
        href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.8.2/css/all.min.css">
    <script src="https://code.jquery.com/jquery-3.2.1.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.12.9/umd/popper.min.js"></script>
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.2.1/js/bootstrap.min.js"></script>
    <!-- fim -->
```
Dessa forma, por meio dessas linhas de códigos, fizemos três modificações, em quase todo o site, utilizando bootstrap.
Sendo eles:

<ul>
<li>Navbar(menu de navegação):</li>
</ul>

```html
   <header id="header">
        <nav class="navbar navbar-expand-lg navbar-light bg-light">
            <div class="container">
                <a class="navbar-brand" href="index.html">
                    <img src="img/logo_normal.png" width="120" height="70" alt="Logo">
                </a>
                <button class="navbar-toggler" type="button" data-toggle="collapse"
                    data-target="#navbarSupportedContent" aria-controls="navbarSupportedContent" aria-expanded="false"
                    aria-label="Toggle navigation">
                    <span class="navbar-toggler-icon"></span>
                </button>

                <div class="collapse navbar-collapse d-lg-flex justify-content-end" id="navbarSupportedContent">
                    <ul class="navbar-nav">
                        <li class="active"><a class="nav-link" href="index.html">Home</a></li>
                        <div class="dropdown">
                            <li class="nav-item active"><a class="nav-link">Categorias</a></li>
                            <div class="dropdown-content">
                                <a class="dropdown-item" href="anfibios.html">Anfíbios</a>
                                <a class="dropdown-item">Aves</a>
                                <a class="dropdown-item" href="mamiferos.html">Mamíferos</a>
                                <a class="dropdown-item" href="repteis.html">Répteis</a>
                            </div>
                        </div>
                        <li class="nav-item active"><a class="nav-link">Sobre</a></li>
                        <li class="nav-item active"><a class="nav-link" href="contato.html">Contato</a></li>
                    </ul>
                </div>
            </div>
        </nav>
    </header>

```
<ul>
<li>Botão de enviar(submit) - página contato.html</li>
</ul>

```html
        <div class="formulario">
            <form action="#" class="form-contato" method="post" tabindex="1">
                <input id="nome_id" type="text" class="form-contato-input" name="nome" placeholder="Nome" required />
                <input id="email_id" type="email" class="form-contato-input" name="email" placeholder="Email"
                    required />
                <input type="tel" class="form-contato-input" maxlength="9" name="tel" placeholder="Telefone" />
                <textarea id="msg_id" class="form-contato-area" name="conteudo" placeholder="Mensagem..."
                    required></textarea>
                <!--Botão personalizado com Bootstrap-->
                <button type="submit" class="btn btn-secondary btn-lg" onclick="validacao()">Enviar</button>
            </form>
        </div>

```

<ul>
<li>Alteração dos cards nas páginas de categorias(Anfibios, Aves, Mamiferos & Repteis), utilizando três conceitos: container, row(linha) e col(colunas)</li>
</ul>

    Exemplo de uma das páginas, pois é muito código:

```html

        <div class="nomes">

            <!--Lista de animais de A a Z-->
            <!--LEMBRETE: TIRAR TODOS OS <hr>-->

            <ul>A
                <section class="cards">
                    <div class="container">
                        <div class="row">
                            <div class="col">
                                <div class="card">
                                    <div class="card__image"> <img src="img/imgs_categorias/aves/Azulao.jpg"
                                            alt="Azulao"></div>
                                    <div class="card__content">
                                        <div class="card__title">Azulão</div>
                                        <div class="card__sinppet"></div>
                                        <div class="card__button">
                                            <button class="button"> <i onclick="Clica()" id="favbtn"
                                                    class="far fa-star"></i> </button>
                                            <button class="button"> <i onclick="Click()" id="heartbtn"
                                                    class="far fa-heart"></i></button>
                                        </div>
                                    </div>
                                </div>

                            </div>

                            <div class="col">
                                <div class="card">

                                    <div class="card__image"> <img src="img/imgs_categorias/aves/Arara_azul.jpg"
                                            alt="Arara azul"></div>
                                    <div class="card__content">
                                        <div class="card__title">Arara azul</div>
                                        <div class="card__sinppet"></div>
                                        <div class="card__button">
                                            <button class="button"> <i onclick="Clica()" id="favbtn"
                                                    class="far fa-star"></i> </button>
                                            <button class="button"> <i onclick="Click()" id="heartbtn"
                                                    class="far fa-heart"></i></button>
                                        </div>
                                    </div>


                                </div>
                            </div>
                        </div>
                    </div>
                    <!-- mudança de card clicavel. utilizaçao de divs -->
                    <!--Card-->

                </section>
            </ul>

            <ul>B
                <section class="cards">
                    <div class="container">
                        <div class="row">
                            <div class="col ">
                                <div class="card">
                                    <div class="card__image"> <img src="img/imgs_categorias/aves/Bacurau.jpeg"
                                            alt="Bacurau-de-rabo-maculado"></div>
                                    <div class="card__content">
                                        <div class="card__title">Bacurau-de-rabo-maculado</div>
                                        <div class="card__sinppet"></div>
                                        <div class="card__button">
                                            <button class="button"> <i onclick="Clica()" id="favbtn"
                                                    class="far fa-star"></i>
                                            </button>
                                            <button class="button"> <i onclick="Click()" id="heartbtn"
                                                    class="far fa-heart"></i></button>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </section>
            </ul>

            <ul>C

                <section class="cards">
                    <div class="container">
                        <div class="row">
                            <!--Card-->
                            <div class="col ">
                                <div class="card">
                                    <div class="card__image"> <img src="img/imgs_categorias/aves/Corvo.jpg" alt="Corvo">
                                    </div>
                                    <div class="card__content">
                                        <div class="card__title">Corvo</div>
                                        <div class="card__sinppet"></div>
                                        <div class="card__button">
                                            <button class="button"> <i onclick="Clica()" id="favbtn"
                                                    class="far fa-star"></i>
                                            </button>
                                            <button class="button"> <i onclick="Click()" id="heartbtn"
                                                    class="far fa-heart"></i></button>
                                        </div>
                                    </div>
                                </div>
                            </div>

```
