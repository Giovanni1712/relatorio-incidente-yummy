RELATORIO DE INCIDENTE DE SEGURANÇA CIBERNETICA

---

## 1. Protocolo de Rede

Durante a analise do que aconteceu no site, a gente uso a ferramenta tcpdump pra ver o que tava rolando na rede. Foram vistos esses protocolos:

- DNS: usado pra descobrir o ip do site yummyrecipesforme.com e depois o greatrecipesforme.com
- HTTP: usado pra carregar a pagina e baixar o arquivo .exe
- TCP: serve pra fazer a conexão entre o computador e o site

Todos eles são da parte que chama camada de aplicação e transporte no modelo tcp ip.

---

## 2. Resumo do Incidente

O site yummyrecipesforme.com foi invadido por um ex funcionario que tava bravo com a empresa. Ele tentou um monte de senha e conseguiu acertar porque a senha do admin era fraca e tava igual a padrão. Quando entrou, ele colocou um codigo ruim no site.

Esse codigo fazia aparecer uma mensagem pro usuario baixar um arquivo .exe dizendo que era atualização do navegador. Quando a pessoa clicava e instalava, o site mudava pro greatrecipesforme.com que é um site falso com virus.

A gente descobriu isso porque:

- varios usuarios mandaram email reclamando que o site pedia download
- usamos sandbox e vimos que ao acessar o site o arquivo era baixado
- o log do tcpdump mostrou as conexoes com os dois sites e os acessos http

---

## 3. Recomendação

Usar verificação em dois passos (2FA)

Se a empresa tivesse 2FA, mesmo que o ex funcionario acertasse a senha ele nao ia conseguir entrar sem o segundo codigo. Isso ia evitar esse problema. É muito importante usar isso, principalmente pra quem tem acesso ao painel do site.

---

## 4. Feito por

Analista de segurança: Giovanni  
Nivel: Iniciante

---

Aviso

Esse relatório foi feito para aprendizado, não é real. Serve pra mostrar como funciona a analise de um problema de segurança em site.