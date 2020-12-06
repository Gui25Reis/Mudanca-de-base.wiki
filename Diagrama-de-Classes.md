# Diagrama
![diagrama de classes](https://github.com/Gui25Reis/Mudanca-de-base/blob/main/arquivos/_documentacao/_diagrama-de-classe/diagrama_05.png)

# Dicionário
## Classe Mundan_Base
**Objetivo:** Classe responsável por fazer a conversão de bases

<table>
    <tr>
        <th colspan="3">Entidade: Mudan_Base</th>
    </tr>
    <tr>
        <th></th>
        <th>Nome</th>
        <th>Definição</th>
    </tr>
    <tr>
        <td rowspan="4">Atributos</td>
        <td>num_str</td>
        <td>Recebe o número que vai ser convertido.</td>
    </tr>
    <tr>
        <td>bi</td>
        <td>Base inicial do número.</td>
    </tr>
    <tr>
        <td>bf</td>
        <td>Base (final) que vai ser convertida.</td>
    </tr>
    <tr>
        <td>res</td>
        <td>Número convertido.</td>
    </tr>
    <tr>
        <td rowspan="4">Métodos</td>
        <td>to_decimal</td>
        <td>Faz a conversão pra decimal.</td>
    </tr>
    <tr>
        <td>to_baseFinal</td>
        <td>Faz a conversão pra base final.</td>
    </tr>
    <tr>
        <td>is_possible</td>
        <td>Verifica se é possível fazer a conversão.</td>
    </tr>
    <tr>
        <td>result</td>
        <td>Cria o resultado.</td>
    </tr>
</table>


## Classe Gui
**Objetivo:** Classe responsável pela criação da Interface Gráfica (GUI).

<table>
    <tr>
        <th colspan="3">Entidade: Gui</th>
    </tr>
    <tr>
        <th></th>
        <th>Nome</th>
        <th>Definição</th>
    </tr>
    <tr>
        <td rowspan="5">Atributos</td>
        <td>lb_Resposta</td>
        <td>Espaço onde mostra a resposta e a mensagem de erro.</td>
    </tr>
    <tr>
        <td>ent_Inical</td>
        <td>Entrada da base inicial do número.</td>
    </tr>
    <tr>
        <td>ent_Final</td>
        <td>Entrada da base (final) que vai ser convertida.</td>
    </tr>
    <tr>
        <td>ent_Entrada</td>
        <td>Entrada do número que vai ser convertido.</td>
    </tr>
    <tr>
        <td>res</td>
        <td>Número convertido.</td>
    </tr>
    <tr>
        <td rowspan="5">Métodos</td>
        <td>cal_pressed</td>
        <td>Ação do botão, onde faz o cálculo.</td>
    </tr>
    <tr>
        <td>error</td>
        <td>Em caso de erro é chamado esse método.</td>
    </tr>
    <tr>
        <td>ent</td>
        <td>Cria as entradas da interface gráfica.</td>
    </tr>
    <tr>
        <td>lbl</td>
        <td>Cria as labels da interface gráfica.</td>
    </tr>
    <tr>
        <td>gui_Ui</td>
        <td>Cria a interface gráfica.</td>
    </tr>
</table>


