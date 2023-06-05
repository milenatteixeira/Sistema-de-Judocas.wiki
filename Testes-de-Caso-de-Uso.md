# Caso de uso: E1 - Adicionar Aluno

## Cenário e Tabela de Decisão

| **Tabela de Cenários** |                 |                       |
|-----------------------------------------------|-----------------|-----------------------|
| **Cenário 1**                                 | Fluxo Principal |                       |
| **Cenário 2**                                 | Fluxo Principal | Fluxo Alternativo 6.a |
| **Cenário 3**                                 | Fluxo Principal | Fluxo Alternativo 6.b |

<table>
<thead>
  <tr>
    <th colspan="4">Tabela de Decisão</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><b>Cenário</b></td>
    <td>01</td>
    <td>02</td>
    <td>03</td>
  </tr>
  <tr>
    <td>Dados do Aluno</td>
    <td>Válidos</td>
    <td>Faltando</td>
    <td>Inválidos</td>
  </tr>
<tr>
    <td>Botão Cadastrar</td>
    <td>Pressionado</td>
    <td>Pressionado</td>
    <td>Pressionado</td>
  </tr>
  <tr>
    <td><b>Pós-condição</b></td>
    <td>O sistema emite a carteira de filiado</td>
    <td>O Sistema informa que dados obrigatórios não foram fornecidos e solicita inserção.</td>
    <td>O Sistema informa que dados inválidos foram fornecidos e solicita correção.</td>
  </tr>
</tbody>
</table>

# Caso de uso: E2 - Buscar Aluno

## Cenário e Tabela de Decisão

| **Tabela de Cenários** |                 |                       |
|-----------------------------------------------|-----------------|-----------------------|
| **Cenário 1**                                 | Fluxo Principal |                       |
| **Cenário 2**                                 | Fluxo Principal | Fluxo Alternativo 4.a |


<table>
<thead>
  <tr>
    <th colspan="4">Tabela de Decisão</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><b>Cenário</b></td>
    <td>01</td>
    <td>02</td>
  </tr>
  <tr>
    <td>Dados do Aluno</td>
    <td>Válidos</td>
    <td>Inválidos</td>
  </tr>
<tr>
    <td>Botão Cadastrar</td>
    <td>Pressionado</td>
    <td>Pressionado</td>
  </tr>
  <tr>
    <td><b>Pós-condição</b></td>
    <td>O Sistema retorna uma lista de alunos</td>
    <td>O Sistema informa que nenhum aluno foi encontrado</td>
  </tr>
</tbody>
</table>

# Caso de uso: E3 - Atualizar Aluno

## Cenário e Tabela de Decisão

| **Tabela de Cenários** |                 |                       |
|-----------------------------------------------|-----------------|-----------------------|
| **Cenário 1**                                 | Fluxo Principal |                       |
| **Cenário 2**                                 | Fluxo Principal | Fluxo Alternativo 3.a |
| **Cenário 3**                                 | Fluxo Principal | Fluxo Alternativo 6.a |
| **Cenário 4**                                 | Fluxo Principal | Fluxo Alternativo 6.b |

<table>
<thead>
  <tr>
    <th colspan="5">Tabela de Decisão</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><b>Cenário</b></td>
    <td>01</td>
    <td>02</td>
    <td>03</td>
    <td>04</td>
  </tr>
  <tr>
    <td>N° de Registro do Aluno</td>
    <td>Informado</td>
    <td>Não-informado</td>
    <td>Qualquer</td>
    <td>Qualquer</td>
  </tr>
  <tr>
    <td>Dados do Aluno</td>
    <td>Válido</td>
    <td>Válido</td>
    <td>Inválido</td>
    <td>Faltando</td>
  </tr>
  <tr>
    <td><b>Pós-condição</b></td>
    <td>Mensagem "Aluno alterado com<br>sucesso"</td>
    <td>Mensagem "Aluno alterado com<br>sucesso"</td>
    <td>O Sistema informa que dados obrigatórios não foram fornecidos</td>
    <td>Erro: faltando dados<br>Solicita preenchimento dos campos obrigatórios.</td>
  </tr>
</tbody>
</table>

# Caso de uso: E4 - Adicionar Professor

## Cenário e Tabela de Decisão

| **Tabela de Cenários** |                 |                       |
|-----------------------------------------------|-----------------|-----------------------|
| **Cenário 1**                                 | Fluxo Principal |                       |
| **Cenário 2**                                 | Fluxo Principal | Fluxo Alternativo 3.a |
| **Cenário 2**                                 | Fluxo Principal | Fluxo Alternativo 6.a |
| **Cenário 3**                                 | Fluxo Principal | Fluxo Alternativo 6.b |

<table>
<thead>
  <tr>
    <th colspan="4">Tabela de Decisão</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><b>Cenário</b></td>
    <td>01</td>
    <td>02</td>
    <td>03</td>
  </tr>
  <tr>
    <td>Dados do Professor</td>
    <td>Válidos</td>
    <td>Inválidos</td>
    <td>Faltando</td>
  </tr>
  <tr>
    <td><b>Pós-condição</b></td>
    <td>Cadastrado</td>
    <td>Erro: Dados inseridos são inválidos<br>Solicita correção.</td>
    <td>Erro: faltando dados<br>Solicita preenchimento dos campos obrigatórios.</td>
  </tr>
</tbody>
</table>

# Caso de uso: E5 - Buscar Professor

## Cenário e Tabela de Decisão

| **Tabela de Cenários** |                 |                       |
|-----------------------------------------------|-----------------|-----------------------|
| **Cenário 1**                                 | Fluxo Principal |                       |
| **Cenário 2**                                 | Fluxo Principal | Fluxo Alternativo 4.a |

<table>
<thead>
  <tr>
    <th colspan="3">Tabela de Decisão</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><b>Cenário</b></td>
    <td>01</td>
    <td>02</td>
  </tr>
  <tr>
    <td>Dados informados</td>
    <td>Encontrados</td>
    <td>Não encontrados</td>
  </tr>
  <tr>
    <td><b>Pós-condição</b></td>
    <td>Recebe uma lista de professores.</td>
    <td>Erro: Não foi encontrado nenhum aluno<br>O sistema retorna à tela de busca de professor.</td>
  </tr>
</tbody>
</table>

# Caso de uso: E6 - Atualizar Professor

## Cenário e Tabela de Decisão

| **Tabela de Cenários** |                 |                       |
|-----------------------------------------------|-----------------|-----------------------|
| **Cenário 1**                                 | Fluxo Principal |                       |
| **Cenário 2**                                 | Fluxo Principal | Fluxo Alternativo 3.a |
| **Cenário 3**                                 | Fluxo Principal | Fluxo Alternativo 6.a |
| **Cenário 4**                                 | Fluxo Principal | Fluxo Alternativo 6.b |

<table>
<thead>
  <tr>
    <th colspan="5">Tabela de Decisão</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><b>Cenário</b></td>
    <td>01</td>
    <td>02</td>
    <td>03</td>
    <td>04</td>
  </tr>
  <tr>
    <td>N° de Registro do Professor</td>
    <td>Informado</td>
    <td>Não-informado</td>
    <td>Qualquer</td>
    <td>Qualquer</td>
  </tr>
  <tr>
    <td>Dados do Professor</td>
    <td>Válido</td>
    <td>Válido</td>
    <td>Inválido</td>
    <td>Faltando</td>
  </tr>
  <tr>
    <td><b>Pós-condição</b></td>
    <td>Atualizado</td>
    <td>O secretário busca pelo professor em uma lista.<br>Atualizado. <br></td>
    <td>Erro: Dados inseridos são inválidos<br>Solicita correção.</td>
    <td>Erro: faltando dados<br>Solicita preenchimento dos campos obrigatórios.</td>
  </tr>
</tbody>
</table>

# Caso de uso: E7 - Adicionar Entidade

## Cenário e Tabela de Decisão

| **Tabela de Cenários** |                 |                       |
|-----------------------------------------------|-----------------|-----------------------|
| **Cenário 1**                                 | Fluxo Principal |                       |
| **Cenário 2**                                 | Fluxo Principal | Fluxo Alternativo 5.a |
| **Cenário 3**                                 | Fluxo Principal | Fluxo Alternativo 5.b |

<table>
<thead>
  <tr>
    <th colspan="4">Tabela de Decisão</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><b>Cenário</b></td>
    <td>01</td>
    <td>02</td>
    <td>03</td>
  </tr>
  <tr>
    <td>Dados da Entidade</td>
    <td>Válidos</td>
    <td>Inválidos</td>
    <td>Faltando</td>
  </tr>
  <tr>
    <td><b>Pós-condição</b></td>
    <td>Cadastrado</td>
    <td>Erro: Dados inseridos são inválidos<br>O sistema solicita correção.</td>
    <td>Erro: faltando dados<br>O sistema solicita preenchimento dos campos obrigatórios.</td>
  </tr>
</tbody>
</table>

# Caso de uso: E8 - Buscar Entidade

## Cenário e Tabela de Decisão

| **Tabela de Cenários** |                 |                       |
|-----------------------------------------------|-----------------|-----------------------|
| **Cenário 1**                                 | Fluxo Principal |                       |
| **Cenário 2**                                 | Fluxo Principal | Fluxo Alternativo 4.a |

<table>
<thead>
  <tr>
    <th colspan="3">Tabela de Decisão</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><b>Cenário</b></td>
    <td>01</td>
    <td>02</td>
  </tr>
  <tr>
    <td>Dados informados</td>
    <td>Encontrados</td>
    <td>Não encontrados</td>
  </tr>
  <tr>
    <td><b>Pós-condição</b></td>
    <td>Recebe uma lista de entidades.</td>
    <td>Erro: Não foi encontrada nenhuma entidade<br>O sistema retorna à tela de busca de entidades.</td>
  </tr>
</tbody>
</table>

# Caso de uso: E9 - Atualizar Entidade

## Cenário e Tabela de Decisão

| **Tabela de Cenários** |                 |                       |
|-----------------------------------------------|-----------------|-----------------------|
| **Cenário 1**                                 | Fluxo Principal |                       |
| **Cenário 2**                                 | Fluxo Principal | Fluxo Alternativo 6.a |
| **Cenário 3**                                 | Fluxo Principal | Fluxo Alternativo 6.b |

<table>
<thead>
  <tr>
    <th colspan="5">Tabela de Decisão</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><b>Cenário</b></td>
    <td>01</td>
    <td>02</td>
    <td>03</td>
    <td>04</td>
  </tr>
  <tr>
    <td>N° de Registro da Entidade</td>
    <td>Informado</td>
    <td>Não-informado</td>
    <td>Qualquer</td>
    <td>Qualquer</td>
  </tr>
  <tr>
    <td>Dados da Entidade</td>
    <td>Válido</td>
    <td>Válido</td>
    <td>Inválido</td>
    <td>Faltando</td>
  </tr>
  <tr>
    <td><b>Pós-condição</b></td>
    <td>Atualizada</td>
    <td>O secretário busca pela entidade em uma lista.<br>Atualizada. <br></td>
    <td>Erro: Dados inseridos são inválidos<br>O sistema solicita correção.</td>
    <td>Erro: faltando dados<br>O sistema solicita preenchimento dos campos obrigatórios.</td>
  </tr>
</tbody>
</table>
