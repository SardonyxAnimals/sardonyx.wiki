2.1) Usar o javascript para validar os dados do formulário, antes de enviar o formulário para o servidor.

Não colocamos mais mensagens por meio de alerta, pois utilizamos na própria implementação do formulário em HTML, o atributo type(email, tel, submit & text). Além disso, como sabemos apenas o básico de JS, fizemos algo simples, contudo, iremos melhorar o formulário ao decorrer da semana 7. 
Código de implementação em JS(Javascript):
```Javascript

function validacao() {
    var nome = document.getElementById("nome_id")
    var email = document.getElementById("email_id")
    var msg = document.getElementById("msg_id")

    if (nome.value == "") {
        nome.focus();
        return;

    }
    if (email.value == "") {
        email.focus();
        alert("Preencha as informações de forma correta no e-mail, por favor");
        return;

    }
    if (msg.value == "") {
        msg.focus();
        return;
    }
    alert("Obrigado, sr(a) " + nome.value + " por entrar em contato conosco. Responderemos em breve :)");

}

```
Código de implementação com os atributos type, html:
```html
        <div class="formulario">
            <form action="#" class="form-contato" method="post" tabindex="1">
                <input id="nome_id" type="text" class="form-contato-input" name="nome" placeholder="Nome" required />
                <input id="email_id" type="email" class="form-contato-input" name="email" placeholder="Email" required />
                <input type="tel" class="form-contato-input" maxlength="9" name="tel" placeholder="Telefone" />
                <textarea id="msg_id" class="form-contato-area" name="conteudo" placeholder="Mensagem..." required></textarea>
                <button type="submit" class="form-contato-botao" onclick="validacao()">Enviar</button>
            </form>
        </div>


```
