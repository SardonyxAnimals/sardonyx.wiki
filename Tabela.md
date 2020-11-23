Abaixo pode-se encontrar todo o código utilizado para a criação da tabela na página ```index.html```, com tags e atributos.<br>
Implementação da tabela em ```html```:
```html
 <div>
        <table>
            <caption>
                Conheça algumas das leis que protejem nossos animais!

            </caption>

            <thead>
                <tr>
                    <th id="nametable" colspan="4">Leis vigentes de proteção animal</th>
                </tr>
                <tr>
                    <th scope="coluna">Nº de lei</th>
                    <th scope="coluna">art</th>
                    <th scope="coluna">Texto</th>
                    <th scope="coluna">Pena</th>
                </tr>
                </tr>
                </tr>
            </thead>

            <tbody>
                <tr>
                    <td>Lei nº 9.605/89 contra crimes Ambientais</td>
                    <td>Art.32</td>
                    <td> Praticar ato de abuso, maus-tratos, ferir ou mutilar animais silvestres, domésticos ou domesticados, nativos ou exóticos.</td>
                    <td> A pena será de 3 meses a 1 ano de prisão e multa, aumentada de 1/6 a 1/3 se ocorrer a morte do animal</td>
                    
                </tr>
                <tr>
                    <tr>
                        <tr>
                            <td>Projeto de Lei 236/12</td>
                            <td> - </td>
                            <td> Projeto de lei que visa o aumento da pena para maus tratos contra animais.</td>
                            <td> A pena será passará a ser de 1 a 4 anos de prisão, com agravantes no caso de lesões permanentes ou morte do animal, que podem chegar a 6 anos de prisão</td>
                        </tr>
                        <tr>
                            <tr>
                                <tr>
                                    <td>Constituição Federal</td>
                                    <td>Art.225 inciso VII </td>
                                    <td> [...] proteger a fauna e a flora, vedadas, na forma da lei, as práticas que coloquem em risco sua função ecológica, provoquem a extinção de espécies ou submetam os animais a crueldade.(...)</td>
                                    <td> - </td>
                                    
                                </tr>
                            </tr>
                        </tr>
            </tbody>
            <tfoot>
            </tfoot>
        </table>
    </div>
```
Implementação da tabela em ```css```:
```css
/* tabela (nao responsiva)*/
        
        table {
            margin: 50px;
            width: 850px;
            border: 2px solid black;
            border-collapse: collapse;
            padding: 10px;
        }
        
        caption {
            font-weight: bold;
            color: black;
            font-size: 25px;
            background-color: #7dc9e0;
            padding: 5px;
            border: 1px solid black;
            border-bottom: 0px;
        }
        
        th,
        td {
            border: 2px solid black;
            text-align: center;
            font-size: 18px;
        }
        
        tr {
            color: black;
        }
        
        thead {
            font-size: 15px;
            color: black;
            background-color: #7dc9e0;
        }
        
        tbody>tr:nth-child(even) {
            background-color: #7dc9e0;
        }



```