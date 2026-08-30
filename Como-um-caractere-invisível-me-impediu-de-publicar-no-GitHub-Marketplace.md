19 runs de CI. 14 vermelhas. E um vilão que não dá pra ver.

A ferramenta

Eu criei o pii-br: uma ferramenta open source que detecta e mascara dados pessoais brasileiros — CPF, CNPJ, email, CEP, telefone e PIX — em qualquer código ou texto.

Parece simples. Mas o pulo do gato é que ela valida de verdade: CPF e CNPJ passam pelo algoritmo oficial de dígitos verificadores, telefone é conferido contra a tabela de DDDs da ANATEL. Não é regex que aceita qualquer sequência de 11 números — é matemática.

100% offline. Zero dependências. Sem rede, sem IA, sem chamadas externas.

O caso de uso que mais cresce hoje: saber o que está saindo da sua máquina antes de mandar um prompt pra uma IA. Empresas inteiras bloqueiam ChatGPT por medo de vazar LGPD — e a resposta não é bloquear, é anonimizar antes.

A publicação dela no GitHub Marketplace deveria ser o final feliz. Quase virou pesadelo.

O vilão que não dá pra ver

A saga começa com 14 runs de CI vermelhas seguidas. O código parecia perfeito. Os testes passavam localmente. Mas o parser falhava — sempre.

Depois de horas de debug, o diagnóstico veio num comando que imprimia os primeiros bytes de cada arquivo:

[65279, 110, 97, 109, 101, ...]
65279. Em hexadecimal: U+FEFF. O Byte Order Mark — o BOM. Um caractere invisível que o Notepad do Windows insere no início dos arquivos sem perguntar. Meu YAML "estava certo" — para olhos humanos. Para o parser, começava com lixo.

Batizei o vilão. Fiquei dias caçando caracteres invisíveis, byte por byte, com charCodeAt como arma.

Matei o monstro. Ou foi o que eu pensei.

O fantasma na hora da vitória

Semanas depois, com tudo verde, fui publicar no GitHub Marketplace. O checklist exigia uma descrição no action.yml. Eu escrevi. Confirmei. E o checklist ficou vermelho:

"Add a sentence describing your Action in 125 characters or less."

Tentei tudo. Cache do navegador. Recriar a release. Desmarcar e remarcar a checkbox. Reescrever a descrição sem acentos. Nada.

E aí veio a iluminação: meu action.yml tinha sido editado de novo... no Notepad.

O fantasma tinha voltado. O BOM estava lá, invisível, quebrando o parse do YAML — e o GitHub, educadamente, só dizia "está faltando uma descrição".

A ironia perfeita

Repara na piada que o universo contou:

Eu construí uma ferramenta para caçar caracteres invisíveis. E um caractere invisível me impediu de publicá-la.

Frankenstein: o monstro voltou pra casa. E foi abatido com o mesmo método da primeira vez:

if (c.charCodeAt(0) === 0xFEFF) c = c.slice(1)
Atestado de óbito: [110, 97, 109, 101] — "name", puro e limpo. Commit: "fix: remove BOM do action.yml — o fantasma de novo".

Checklist verde. Botão de publish. A action estava no ar.

Morais da história

Nem todo bug está no seu código. Às vezes está no que o seu editor fez com ele.
"Parece certo" não é "é certo". Olhos humanos veem caracteres. Parsers veem bytes.
Se algo invisível te ataca uma vez, ele volta. Troque o Notepad por VS Code — ou aprenda a imprimir code points, vai precisar.
A ironia é o melhor conteúdo que existe: a ferramenta caçadora de monstros, bloqueada por um monstro.
O resultado

pii-br está pública no GitHub Marketplace:
🔗 github.com/marketplace/actions/pii-br

- uses: misspaiva/pii-br@v0.4.0
Uma linha e seu pipeline protege seus usuários contra vazamento de PII brasileira — com validação real, offline e de graça.

Próximo capítulo: a v0.5, que anonimiza prompts inteiros antes de irem pra qualquer IA — placeholders consistentes e reversão 100% local. O dado sensível nunca sai da sua máquina.

E dessa vez, sem Notepad no caminho.

⭐ Deixe uma star: github.com/misspaiva/pii-br