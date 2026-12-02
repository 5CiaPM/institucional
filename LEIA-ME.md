# TV Institucional (Firebase)

## 1. Firebase
1. Crie um projeto no console do Firebase e adicione um app Web. Copie o firebaseConfig para `config.js`.
2. Mude para o plano Blaze (exigido pelo Storage) e crie um alerta de orçamento. O alerta avisa, mas não bloqueia cobranças.
3. Authentication > método E-mail/senha > ative e crie o seu usuário em Users.
4. Firestore Database > Criar banco (modo produção) > aba Regras: cole `firestore.rules`, troque o e-mail e publique.
5. Storage > Começar (veja a região com uso sem custo) > aba Regras: cole `storage.rules`, troque o e-mail e publique.
6. Use o e-mail em letras minúsculas nas regras.

## 2. GitHub e Vercel
Envie os arquivos para a raiz do repositório e importe na Vercel (Framework "Other").

## 3. CORS (permite à TV guardar as mídias e economizar tráfego)
Edite `cors.json` com o endereço do site. No Google Cloud Console, abra o Cloud Shell, envie o arquivo e rode:

    gcloud storage buckets update gs://SEU-PROJETO.firebasestorage.app --cors-file=cors.json

## 4. Uso
- TV: https://SEU-SITE.vercel.app (pressione OK para tela cheia e som)
- Painel: https://SEU-SITE.vercel.app/admin.html

## Atenção
As mídias são públicas: não envie material sigiloso ou imagens sem autorização.
