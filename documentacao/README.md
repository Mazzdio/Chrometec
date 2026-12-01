# Chrometec — organização do projeto

## Estrutura

- `assets/css/`: folhas de estilo.
- `assets/js/`: scripts JavaScript externos/legados.
- `assets/img/`: imagens utilizadas pela interface.
- `documentacao/`: documentação do projeto.
- `vendor/`: dependências instaladas pelo Composer (PHPMailer).
- Arquivos PHP e páginas HTML na raiz: mantidos intencionalmente para preservar
  as URLs atuais, os `fetch()` relativos, os `require_once` e os redirecionamentos
  entre páginas e APIs.

## Correção aplicada — CORS no login

As páginas `login_adm.html`, `Cadastro.html` e `Cadastro_adm.html` apontavam
requisições para `http://10.0.11.217`. Quando abertas por
`http://chrometec.ceep.plg`, isso criava uma origem diferente e o navegador
bloqueava a chamada por CORS.

As chamadas agora usam caminhos relativos (`login.php`, `cadastro_usuario.php`
e `cadastro_adm.php`), de modo que a requisição vai para a mesma origem em que
a página foi aberta. Isso deve funcionar tanto quando o site é acessado pelo
hostname quanto pelo IP, desde que os arquivos estejam servidos pelo mesmo
virtual host/aplicação.

## Implantação

1. Faça backup da pasta atual do site no servidor.
2. Publique o conteúdo desta pasta `Site` no diretório web que já atende
   `chrometec.ceep.plg`.
3. Não altere a configuração do banco de dados nem as credenciais durante esta
   atualização.
4. Limpe o cache do navegador ou teste em janela anônima.
5. Teste login de administrador, aluno e professor; cadastro de aluno e
   cadastro administrativo; e as operações de painel que usam APIs PHP.

## Observação de segurança

O projeto contém credenciais de banco de dados diretamente em arquivos PHP.
Elas não foram modificadas nesta manutenção para evitar interromper a conexão
com o banco. Em uma próxima etapa, mova essas credenciais para variáveis de
ambiente ou um arquivo de configuração fora da pasta pública e troque as
senhas caso este ZIP tenha sido compartilhado fora da equipe autorizada.
