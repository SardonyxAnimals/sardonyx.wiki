Abaixo pode-se encontrar todo o código utilizado para a criação da header, em todas as pages, com tags e atributos:
```html
<header id="header">
        <div class="container">
            <div class="linha">
                <div id="logo" class="coluna_geral coluna-area-3">
                    <a href="index.html"><img src="img/logo_normal.png" alt="Logo"></a>
                </div>
                <nav class="navegacao">
                    <input type="checkbox" id="check">
                    <label for="check" class="checkbtn">
            <i class="fas fa-bars"></i>
          </label>
                    <ul>
                        <li><a class="active" href="#">Home</a></li>
                        <div class="dropdown">
                            <li><a href="#">Categorias</a></li>
                            <div class="dropdown-content">
                                <a href="anfibios.html">Anfíbios</a>
                                <a href="aves.html">Aves</a>
                                <a href="mamiferos.html">Mamíferos</a>
                                <a href="repteis.html">Répteis</a>
                            </div>
                        </div>

                        <li><a href="sobre.html">Sobre</a></li>
                        <li><a href="contato.html">Contato</a></li>
                    </ul>
                </nav>
                <section></section>
            </div>
        </div>
    </header>



```