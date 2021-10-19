# Lista de Requisitos

## Requisitos Funcionais
<html>
    <table border="1">
        <tr>
            <th> Nº </td>
            <th> Descrição </th>
            <th> Classificação </th>
            <th> Dependências </th>
            <th> Esforço </th>
            <th> Relevância </th>
            <th> Risco </th>
        </tr>
        <tr>
            <td> 01 </td>
            <td> Todas as modificações são salvas automaticamente em Nuvem. </td>
            <td>  RF </td>
            <td> Não </td>
            <td> Médio </td>
            <td> Alta </td>
            <td> Baixo </td>
        </tr>
        <tr>
            <td> 02 </td>
            <td> Um calendário que aparece na tela com informações que podem ser editadas pelo usuário. </td>
            <td> RF </td>
            <td> Não </td>
            <td> Baixo </td>
            <td> Média </td>
            <td> Baixo </td>
        </tr>
        <tr>
            <td> 03 </td>
            <td> Uma nota que é notificada ao usuário no dia em que foi determinada, com um pop-up na tela ao iniciar o software. </td>
            <td> RF </td>
            <td> 02 - Calendário </td>
            <td> Médio </td>
            <td> Média </td>
            <td> Médio </td>
        </tr>
        <tr>
            <td> 04 </td>
            <td> Uma parte das notas que é protegida por uma senha para guardar outras senhas. </td>
            <td> RF </td>
            <td> Não </td>
            <td> Médio </td>
            <td> Alta </td>
            <td> Alto </td>
        </tr>
        <tr>
            <td> 05 </td>
            <td> Uma nota que funciona como Lista de Afazeres, podendo ser descartável ou não ao final das marcações. </td>
            <td> RF </td>
            <td> Não </td>
            <td> Baixo </td>
            <td> Média </td>
            <td> Médio </td>
        </tr>
    </table>
</html>


***

## Requisitos Não Funcionais
<html>
    <table border="1">
        <tr>
            <th> Nº </td>
            <th> Descrição </th>
            <th> Classificação </th>
            <th> Dependências </th>
            <th> Esforço </th>
            <th> Relevância </th>
            <th> Risco </th>
        </tr>
        <tr>
            <td> 01 </td>
            <td> Todas as modificações na nota (qualquer nova ação: caractere, função, etc.) o servidor atualiza e salva o arquivo. </td>
            <td>  RNF </td>
            <td> Não </td>
            <td> Alto </td>
            <td> Alta </td>
            <td> Médio </td>
        </tr>
        <tr>
            <td> 02 </td>
            <td> É verificado a cada novo caractere se ele é a barra (“/”) para que, caso for, abra uma pequena janela com todas as funções disponíveis. </td>
            <td> RNF </td>
            <td> Não </td>
            <td> Médio </td>
            <td> Média </td>
            <td> Baixo </td>
        </tr>
    </table>
</html>


***

## Diagramas de Caso de Uso

![casosdeuso](https://user-images.githubusercontent.com/56848726/135943513-df75d100-8c33-4e2e-b44c-03009af05c31.png)


***

## Refinamento inicial da lista de requisitos

### Requisitos Funcionais

* 01 - Todas as modificações são salvas automaticamente em Nuvem.
* 04 - Uma parte das notas que é protegida por uma senha para guardar outras senhas.

### Requisitos Não Funcionais

* 01 - Todas as modificações na nota (qualquer nova ação: caractere, função, etc.) o servidor atualiza e salva o arquivo. 