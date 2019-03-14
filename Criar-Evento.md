# Descrição

<table>
  <tr>
    <th>Funcionalidade</th>
    <td>Criar Eventos</td>
  </tr>
  <tr>
    <th>Menu</th>
    <td>Cadastros > Participantes > Botão "Novo Evento"</td>
  </tr>
  <tr>
    <th>Descrição</th>
    <td>Criar um evento</td>
  </tr>
  <tr>
    <th>Atores</th>
    <td>Operadores Cadastrados</td>
  </tr>
  <tr>
    <th>Permissão Requerida</th>
    <td>core|evento|can add evento</td>
  </tr>
</table>

# Visão

<table>
  <tr>
    <th>Tipo de Usuário</th>
    <th>Visão</th>
  </tr>
  <tr>
    <td>Administrador (super usuário)</td>
    <td>Pode criar evento.</td>
  </tr>
  <tr>
    <td>Usuário Autenticado</td>
    <td>Pode criar evento.</td>
  </tr>
  <tr>
    <td>Usuário (Sem autenticação)</td>
    <td>Não pode criar evento (Página 404).</td>
  </tr>
</table>

# Campos

### Cadastro

<table>
  <tr>
    <th>Nome do Campo</th>
    <th>Descrição</th>
    <th>Formato</th>
    <th>Obrigatório?</th>
  </tr>
  <tr>
    <td>Nome</td>
    <td>Nome do evento</td>
    <td>255 caracteres</td>
    <td>:heavy_check_mark:</td>
  </tr>
  <tr>
    <td>Data de início</td>
    <td>Data de início do evento. É um campo que ainda não tem utilidade.</td>
    <td>DD/MM/YYYY</td>
    <td>:heavy_check_mark:</td>
  </tr>
  <tr>
    <td>Data de término</td>
    <td>Data de término do evento. É um campo que ainda não tem utilidade.</td>
    <td>DD/MM/YYYY</td>
    <td>:heavy_check_mark:</td>
  </tr>
  <tr>
    <td>Localização</td>
    <td>Localização que o evento ocorreu. É um campo que ainda não tem utilidade.</td>
    <td>DD/MM/YYYY</td>
    <td>:heavy_check_mark:</td>
  </tr>
</table>

## Para desenvolvedor
### Campos de Controle

<table>
  <tr>
    <th>Nome do Campo</th>
    <th>Descrição</th>
    <th>Formato</th>
    <th>Algoritmo</th>
  </tr>
  <tr>
    <td>slug</td>
    <td>O campo é um slugfield gerado a partir do nome</td>
    <td>300 caracteres</td>
    <td>[generate_unique_slug](https://github.com/vinigracindo/sgce/blob/master/sgce/core/utils/slugify.py)</td>
  </tr>
  <tr>
    <td>Criado por (created_by)</td>
    <td>Grava o usuário logado para registrar quem criou o evento.</td>
    <td>Chave estrangeira para django.contrib.auth.models.User</td>
    <td>request.user</td>
  </tr>
  <tr>
    <td>Criado em (created_at)</td>
    <td>Grava a data e hora que o evento foi criado</td>
    <td>DateTimeField</td>
    <td>auto_now_add=True</td>
  </tr>
</table>

# Printscreen

![Cadastrar-Evento](https://user-images.githubusercontent.com/999040/54385449-68825280-4675-11e9-8894-a81115f23aa1.png)