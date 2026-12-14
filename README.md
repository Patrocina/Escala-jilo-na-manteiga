# Escala 5x2 · Jiló na Manteiga

Site da escala de folgas, com login e senha da administradora, que pode ser instalado no celular como aplicativo.

## Como funciona
- Qualquer pessoa com o link vê o calendário e os relatórios.
- Só a administradora (Patrocina de Azevedo) entra com e-mail e senha e altera equipe, trocas, revezamentos e ausências.
- As alterações aparecem na hora para quem estiver com o app aberto.
- Ausências (atestado, férias, licença, banco de horas) só a administradora vê.

## Configuração (uma vez)
1. Firebase (console.firebase.google.com): crie o projeto, ative Authentication > E-mail/senha, crie o usuário da administradora, crie o Firestore Database.
2. Em Firestore > Regras, cole o conteúdo de `firestore.rules`, trocando EMAIL_DA_ADMINISTRADORA pelo e-mail criado.
3. Preencha `firebase-config.js` com o bloco firebaseConfig e o e-mail da administradora.
4. Em Authentication > Configurações > Domínios autorizados, adicione o endereço do GitHub Pages (ex.: seu-usuario.github.io).
5. No GitHub, ative Settings > Pages (branch main, pasta raiz). O repositório precisa estar público para o Pages gratuito.
6. Abra o site, entre como administradora, vá em Equipe e toque em "Importar equipe inicial".

## Instalar no celular
Abra o link no celular e use "Adicionar à tela inicial" (Android: menu do Chrome; iPhone: botão Compartilhar no Safari).
